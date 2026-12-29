# Parasolid DS Allocator Domain 说明

## 1. 结论

Parasolid 内部提到的 `domain` 是 **DS allocator 的内存分配域**，可以理解为一组独立的
arena-like 内存池。

它不表示：

- 几何空间区域；
- Body 或 Part 的业务分类；
- `Partition`；
- `TopoTag`；
- 线程号。

`domain` 决定一次 `DS__SA_alloc` 或 `DS__SA_free` 使用哪一组 size-class bins、
free chunks、hunks、缓存和统计信息。

```text
DS_alloc_node(type, extra_count, allocation_kind, context)
        |
        v
根据 permanent/temporary 路径选择 domain
        |
        v
DS__SA_alloc(size, domain, thread_id)
        |
        v
domain[domain_id]
    +-- size-class bins
    +-- free chunks
    +-- hunks owned by this domain
    +-- statistics and maintenance state
    +-- synchronization and thread cache state
```

## 2. 与其它概念的区别

| 概念 | 所属层次 | 作用 |
|---|---|---|
| `DS allocator domain` | 内存分配层 | 选择独立的 free list、size class、hunk 和缓存 |
| `allocation kind` | 节点生命周期层 | 选择 permanent、permanent no-log 或 temporary 路径 |
| `thread_id` | 线程执行层 | 选择线程上下文及 per-thread chunk cache |
| `Partition` | 模型管理层 | 表示实体属于哪个 Session Partition，写入 header `+0x24` |
| `TopoTag` | 对象身份层 | 表示实体身份，写入 header `+0x20` 并保存在 tag tree |

这些概念彼此正交：

- 同一个线程可以访问多个 domain。
- 同一个 domain 可以由多个线程分配和释放。
- 同一个 Partition 中的对象可以来自不同 domain。
- 不同 Partition 的永久对象通常都使用 domain 1。
- temporary node 不一定进入独立 domain，原始实现中很多 temporary node 仍使用 domain 1。

## 3. 逆向证据

主要直接证据：

- [parasolid_ds_sa_alloc_decomp.c](../../analysis/raw/parasolid_ds_sa_alloc_decomp.c)
- [parasolid_ds_alloc_ws_decomp.c](../../analysis/raw/parasolid_ds_alloc_ws_decomp.c)
- [parasolid_ds_node_alloc_decomp.c](../../analysis/raw/parasolid_ds_node_alloc_decomp.c)
- [parasolid_ds_ha_hunk_decomp.c](../../analysis/raw/parasolid_ds_ha_hunk_decomp.c)

本地实现：

- [ds_allocator.cpp](../../src/common/ds_allocator.cpp)
- [ds_node.cpp](../../src/common/ds_node.cpp)

`DS__SA_alloc` 的第二参数是 domain。原始实现按固定步长
`0x3b28` 字节访问全局 domain 数组，`DS__SA_free` 同样要求调用方传回同一个 domain。
可见的合法范围是：

```text
domain = 1 ... 36
domain = 0 不是合法分配域
```

每个 domain 都有独立的一系列分配器状态。反编译结果中可以直接看到：

- 独立的 85 个全局 size-class 链表；
- 独立的 hunk 链；
- 独立的空闲块统计与维护状态；
- 独立的锁或线程保护上下文；
- 按 thread、domain、bucket 三个维度组织的本地缓存访问。

## 4. 分配路径中的 domain 选择

### 4.1 Permanent node

`DS__pm_alloc` 明确执行：

```c
raw = DS__SA_alloc(payload_size + 0x28, 1, thread_id);
```

因此永久拓扑和永久几何 node 使用：

```text
domain = 1
```

这使长期保留的模型数据集中到主分配域。部分普通临时节点也会使用 domain 1，
但专用临时域和工作区域可以避免与永久模型池完全混用。

### 4.2 Temporary node

`DS__tm_alloc_node` 的 `allocation_kind` 会影响 domain：

| allocation kind | 原始行为 | 当前可确认程度 |
|---:|---|---|
| `3` | 使用 domain `2` | 直接确认 |
| `5` | 使用线程上下文 `+4` 处的值再加 `4` | 公式确认，字段业务名未完全恢复 |
| 其它 temporary kind | 使用 domain `1` | 直接确认 |

可以把当前确认到的选择逻辑整理为：

```c
if (kind == 3) {
    domain = 2;
} else if (kind == 5) {
    domain = thread_context.value_at_4 + 4;
} else {
    domain = 1;
}

raw = DS__SA_alloc(payload_size + 0x28, domain, thread_id);
```

这里要特别避免一个误解：

```text
temporary != 一定使用独立 domain
permanent != 一定使用巨大的独立 hunk
```

真正的决定因素是进入哪条 allocator 路径，以及最终传给 `DS__SA_alloc` 的 domain。

## 5. 为什么要有多个 domain

### 5.1 隔离永久模型和临时计算

CAD kernel 会同时产生：

- Body、Face、Edge 等长期模型节点；
- 求交中的临时曲线和辅助几何；
- Boolean 过程中的中间面；
- 线程局部数值计算对象；
- 可反复清空的工作区。

如果全部使用同一个全局 free list，临时计算会不断污染永久池的块分布，使永久模型内存
产生碎片，也不便于单独清理临时工作区。

### 5.2 支持域级整理和回收

反编译结果中存在按 domain 操作的维护入口，例如：

```text
DS__SA_tidy_domain
DS__SA_reset_domain
merge_domain
```

domain 是这些操作的边界。整理某个临时 domain 时，不需要遍历永久模型所在 domain。

### 5.3 降低碎片和锁竞争

每个 domain 拥有自己的 size classes、bins 和 hunks。线程缓存也按 domain 分开，因此：

- 不同用途的 chunk 不会错误复用；
- 不同工作区的空闲块更容易聚在一起；
- 高低频访问可以分开；
- 后续版本更容易把同步细化到 domain 级。

### 5.4 统计和策略隔离

不同 domain 可以分别统计：

- 当前空闲 chunk 数；
- hunk 数量；
- 可回收空间；
- 容量和碎片程度；
- 是否需要触发合并或回收。

这比只有一个全局内存统计更适合大型几何内核。

## 6. 释放路径

释放 node 时，allocator 必须把 chunk 归还给原来的 domain：

```text
DS_free_node
    -> 读取 node 的分配域信息
    -> DS__SA_free(chunk_data, domain, thread_id)
         -> 尝试放入 thread cache[thread][domain][bucket]
         -> 或放入 domain[domain].bins
         -> 合并相邻空闲 chunk
         -> 整个 hunk 为空时调用 DS__HA_free_hunk
```

不能把 domain 1 的 chunk 当成 domain 5 的 free chunk 使用。否则会造成：

- 对应 domain 的统计错误；
- 空闲块无法被正确复用；
- chunk/hunk 归属不一致；
- 后续合并或回收时出现非法访问。

## 7. 1..36 是否都有固定业务含义

目前没有完整恢复 1..36 的公开名称。已经可以确定的是：

- domain 1 是 permanent node 的主分配域；
- domain 2 被 allocation kind 3 使用；
- kind 5 使用线程上下文中动态计算的 domain；
- 不同 domain 拥有独立分配器状态。

不能仅凭编号推断每个 domain 都对应某种固定业务类型。它们更可能是：

- 主注册域；
- 指定临时域；
- 线程或工作区域；
- 保留域；
- 尚未恢复的专用域。

准确的业务命名、所有权及生命周期策略仍需结合线程初始化、workspace reset 和 maintenance
调用链继续逆向。

## 8. myGeometryKernel 当前实现

当前 [ds_allocator.cpp](../../src/common/ds_allocator.cpp) 定义：

```cpp
constexpr int DS_DOMAIN_COUNT = 37; // 使用 1..36，0 保留为无效域
```

每个 `DomainState` 当前维护：

```text
bins[85]
hunks
```

线程本地缓存按以下维度组织：

```text
entries[domain][bucket][depth]
counts[domain][bucket]
```

`ds_node.cpp` 当前使用：

- permanent node -> domain 1；
- temporary kind 3 -> domain 2；
- temporary kind 5 -> domain 5；
- 其它 temporary kind -> domain 1。

当前实现与逆向结果有两个已知简化：

1. 原始 kind 5 使用线程上下文字段动态计算 domain，当前代码为了方便先固定为 domain 5。
   这覆盖了常见默认情形，但没有覆盖线程自定义 domain。
2. 原始 allocator 包含按 domain 和线程保护的细化结构，当前实现主要使用统一递归 mutex。
   domain 的 bins、hunks 和 thread cache 已经分开，但锁竞争特性尚未完全一致。

因此当前实现可以正确表达 domain 的数据隔离和分配语义，但还不能声称已经完全复刻原始
domain 的动态调度和并发粒度。

## 9. 开发约束

后续修改 DS allocator 时，应遵守：

1. 分配和释放必须使用同一个 domain。
2. 不要用 `Partition` 代替 domain。
3. 不要用 `thread_id` 代替 domain。
4. Domain 0 保持无效；合法范围为 1..36。
5. 修改 allocation kind 的 domain 映射前，必须先核对原始 `DS__tm_alloc_node` 证据。
6. 不要把 domain 描述成几何区域、业务分区或 DAG domain。
7. 线程缓存、domain bins 和 hunk 列表必须维持一致的 domain 归属。

## 10. 一句话总结

> Parasolid 的 DS domain 是 allocator 用来隔离和管理不同内存用途的分配域；
> 它管理的是 chunk、bin、hunk、缓存、统计和锁，而不是模型拓扑或业务分类。
