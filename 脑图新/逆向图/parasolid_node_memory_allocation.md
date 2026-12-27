# Parasolid node 内存分配机制

## 1. 分析范围和证据

本文分析的对象是：

- 二进制：`D:\work\ps\libpskernel.so`
- SHA-256：`AFBAF908D17C02E2D73FCAE8FE84E11D21BDCBE9EDA99C2C2F532172B3C1B8D6`
- 架构：AArch64 ELF
- Ghidra 工程：`D:\work\ps\DCPK`
- Ghidra 程序：`libpskernel.so`

主要逆向证据位于：

- [parasolid_ds_node_alloc_decomp.c](../../analysis/raw/parasolid_ds_node_alloc_decomp.c)
- [parasolid_ds_alloc_ws_decomp.c](../../analysis/raw/parasolid_ds_alloc_ws_decomp.c)
- [parasolid_ds_sa_alloc_decomp.c](../../analysis/raw/parasolid_ds_sa_alloc_decomp.c)
- [parasolid_node_alloc_more_decomp.c](../../analysis/raw/parasolid_node_alloc_more_decomp.c)
- [parasolid_ds_sa_chunk_detail_decomp.c](../../analysis/raw/parasolid_ds_sa_chunk_detail_decomp.c)
- [parasolid_ds_ha_hunk_decomp.c](../../analysis/raw/parasolid_ds_ha_hunk_decomp.c)
- [parasolid_ds_ha_vm_decomp.c](../../analysis/raw/parasolid_ds_ha_vm_decomp.c)
- [parasolid_ds_alloc_node.asm](../../analysis/raw/parasolid_ds_alloc_node.asm)
- [parasolid_ds_node_map_refs.txt](../../analysis/raw/parasolid_ds_node_map_refs.txt)

本文把结论分为三种：

- **直接证据**：反编译或汇编中可以直接看到调用、偏移、写入和返回值。
- **强推断**：多个调用者、字段使用和分配上下文相互一致，但二进制中没有类型名可供核对。
- **未恢复部分**：运行时 schema 数据、部分状态位含义和没有被调用到的内部路径。

下面的偏移只适用于本文分析的这份二进制，不能当成 Parasolid 的公开 ABI。

## 2. 一句话结论

Parasolid 的一个拓扑或几何 node 不是一次独立的 `malloc(sizeof(T))`。它包含三层：

```text
FMALLO / FMFREE
    |
    v
DS__HA hunk：大块虚拟内存区
    |
    v
DS__SA chunk：从 hunk 中切出的 8 字节粒度块
    |
    +-- chunk 前的 allocator metadata（4 字节）
    |
    +-- 40 字节 DS node header
    |
    +-- type-specific payload
```

调用者拿到的指针是：

```text
returned_payload = chunk_data_base + 0x28
```

所以所有顶层构造函数把返回指针称为 node，但从内存上看，返回的是 node payload 的起点；通用 DS header 位于它前面的 40 字节。

一个 node 的类型、生命周期、链表位置、32 位 tag 和 partition 号都放在这 40 字节 header 里。不同 node 类型的数据大小、字段布局和初始化函数则由运行时 `DS_node_map` 与 `DS__node_init_fn` 表决定。

## 3. 分配调用链

### 3.1 顶层构造流程

典型调用链是：

```text
MAK_point / MAK_line / MAK_plane
    -> DS_alloc_node(type_code, extra_count, allocation_kind, temp_context)
        -> alloc_node(...)
            -> DS__pm_alloc(...)          kind = 2 或 6
            -> DS__tm_alloc_node(...)    其他 kind
        -> DS__node_init_fn[type](payload, extra_count)
        -> return raw_node + 0x28
```

`DS_alloc_node` 先通过 `alloc_node` 得到 raw node 起点，再直接设置 node header 标志，调用该类型的初始化函数，最后返回 `raw_node + 0x28`。汇编中可以明确看到：

```asm
0071f350  bl   0x0071f50c        ; alloc_node
0071f360  add  x20,x0,#0x28     ; returned payload = raw node + 0x28
```

因此调用者不应该把构造过程理解为：

```text
malloc(sizeof(Node))
memset(...)
```

实际过程是：

```text
allocator 选择 hunk 和 chunk
-> 取得 raw node
-> 写入 DS header
-> 首次分配时分配 tag
-> 按 type 调用 init callback
-> 构造器填写 type-specific 字段
-> 返回 payload 指针
```

### 3.2 `DS_alloc_node` 的四个参数

以本二进制中的调用形式可写为：

```c
void *DS_alloc_node(
    uint32_t node_type,
    uint32_t extra_count,
    int      allocation_kind,
    void    *temporary_context);
```

字段含义和证据如下：

| 参数 | 恢复出的含义 | 证据 |
|---|---|---|
| `node_type` | 节点类型 code | 会索引 `DS_node_map[node_type]` 和 `DS__node_init_fn[node_type]` |
| `extra_count` | 可变元素数量或交给类型初始化函数的计数 | `DS__node_size(type, count)` 按固定大小加步长乘计数计算，并传给 init callback |
| `allocation_kind` | 永久、无日志或临时分配策略 | `2` 和 `6` 走永久路径，其他走 `DS__tm_alloc_node` |
| `temporary_context` | 临时对象路径使用的上下文 | 只有临时路径把它传给 `DS__tm_alloc_node`；永久路径不传递它 |

目前没有足够证据为最后一个参数恢复更具体的业务名称，本文不把它强行称为 owner 或 partition。

### 3.3 allocation kind

`alloc_node` 的关键条件是：

```c
if ((allocation_kind | 4) == 6) {
    // allocation_kind == 2 或 6
}
else {
    // temporary path
}
```

已恢复的行为如下：

| allocation kind | 路径 | 是否进入 tag 表 | 已观察到的用途 |
|---:|---|---:|---|
| `2` | `DS__pm_alloc` 或 `DS__alloc_permanent_node` | 是 | EUL 拓扑构造、实体块构造中的 Point/Line/Plane |
| `6` | `DS__pm_alloc` 后设置无日志位，或 `DS__alloc_permanent_nolog_node` | 否 | permanent no-log |
| 其他值 | `DS__tm_alloc_node` | 否 | 临时构造；例如某些求交辅助曲线使用 `4` |

在 `PK_BODY_create_solid_block` 的直接调用链中，EUL 的 Vertex/Edge/Fin 全用 kind `2`；块体的 Point、Line、Plane 也用 kind `2`。因此用户可见实体走的是“永久且拥有 tag”的路径。

临时 node 与永久 node 最大的区别不只是生命周期：

1. 永久 kind `2` 会在创建时调用 `DS__alloc_tag`，把 node 放入 tag 树。
2. 临时路径调用 `DS__tm_alloc_node`，没有调用 `DS__alloc_tag`。
3. 临时路径会按 kind 选择不同 allocator domain；永久 DS node 在 `DS__pm_alloc` 中明确使用 domain `1`。
4. 临时路径的 header 初始状态和链表归属不同。源码中可以看到 kind `3`、`5`、`7` 还会改变 domain 或 flags，但其完整语义尚未全部恢复。

## 4. DS node 的 40 字节 header

设 `raw` 是 `DS__SA_alloc` 返回的 node 起始地址，那么 `DS_alloc_node` 返回：

```text
payload = raw + 0x28
```

反过来，从任意 node payload 恢复 raw node 的方法是：

```c
raw = (uint8_t *)payload - 0x28;
```

`DS_free`、`DS_tag_of_node`、`DS_node_of_tag` 和 EUL 中的状态访问都采用这个换算。

### 4.1 字段布局

以下偏移以 `raw` 为基准：

| 偏移 | 宽度 | 已恢复含义 | 置信度 |
|---:|---:|---|---|
| `+0x00` | 8 | 状态、类型和一堆内部标志组合在一个 64 位字中 | 直接证据 |
| `+0x02` | 2 | `node_type`，与 `+0x00` 的 bits 16..31 重叠 | 直接证据 |
| `+0x08` | 8 | 自指针或 frame pointer；初始化时写入 `raw` | 直接证据 |
| `+0x10` | 8 | 侵入式双链表的 previous 指针相关字段 | 直接证据、强推断 |
| `+0x18` | 8 | 侵入式双链表的 next 指针相关字段 | 直接证据、强推断 |
| `+0x20` | 4 | 公开的 32 位 tag | 直接证据 |
| `+0x24` | 4 | partition 编号 | 直接证据 |
| `+0x28` | 变长 | type-specific payload | 直接证据 |

因此 header 恰好为：

```text
8 + 8 + 8 + 8 + 4 + 4 = 40 = 0x28 bytes
```

### 4.2 状态和类型共用第一个 64 位字

`DS__pm_alloc` 中可以看到：

```c
*(uint16_t *)(raw + 2) = (uint16_t)node_type;
*(uint32_t *)(raw + 0x20) = 0;
*(uint32_t *)(raw + 0x24) = 0;
*(uint64_t *)(raw + 0x08) = (uint64_t)raw;
*(uint64_t *)(raw + 0x10) = 0;
```

随后 header 被整理成低字节状态合法、类型仍在 bits 16..31 的形式。正常 live node 的初始低字节写成了 `0x0b`。

这里要特别避免一个错误：

```text
raw[0] 不是 node type。
```

`raw[0]` 是生命周期或记录状态；真正的 node type 位于 `raw + 0x02`。`DS__alloc_tag` 正是用 `*(uint16_t *)(payload - 0x26)` 判断当前 node type，因为：

```text
(payload + -0x26)
= (raw + 0x28) - 0x26
= raw + 0x02
```

同一个 64 位字还带有日志、临时状态和类型标志。由于部分高位没有经过完整语义验证，本文只恢复为“内部 flags”，不复述猜测名称。

### 4.3 链表字段

`alloc_ws` 把 `raw + 0x08` 初始化为 `raw`。在将节点插入 contemporary list 时，它修改：

```text
raw + 0x10
raw + 0x18
相邻节点的 +0x10 或 +0x18
```

这符合侵入式双链表：

```text
node + 0x10 = previous
node + 0x18 = next
```

永久 node 在进入 universe 或 partition 相关链时也复用这两个字段。`raw + 0x08` 始终扮演 self/frame pointer 一类角色，但它是否在所有节点类别中都有完全相同的 frame 语义，目前没有证据，因此不作更细命名。

### 4.4 partition 编号

`DS__set_partition_of_frame(raw, partition)` 只有两条路径：

```c
if (partition != NULL) {
    *(uint32_t *)(raw + 0x24) = *(uint32_t *)(partition - 8);
} else {
    *(uint32_t *)(raw + 0x24) = 0;
}
```

这说明 partition 不是另挂在一个每次分配的临时结构里，而是直接写进 node header。这样知道 node payload 后，只做一次负偏移即可取得 partition。

### 4.5 tag 字段

tag 位于：

```text
raw + 0x20
payload - 0x08
```

`DS_tag_of_node(payload)` 在检查状态后直接返回：

```c
return *(uint32_t *)(payload - 8);
```

`DS_node_of_tag(tag)` 则返回 tag 树叶节点中保存的 payload 指针，而不是 raw header 指针。

## 5. payload 大小和类型初始化

### 5.1 运行时 node descriptor

`DS__node_size(type, count)` 的公式可以从反编译直接恢复：

$$
\operatorname{payloadSize}=
\operatorname{descriptor.baseSize}
+\operatorname{descriptor.stride}\times count
+\operatorname{userFieldSize}
$$

其中：

```text
descriptor = DS_node_map[type]
baseSize   = *(int *)(descriptor + 0x18)
stride     = *(int *)(descriptor + 0x1c)
```

如果启用了 user field，并且该节点类型被 schema 选中，则再加上按 4 字节对齐的 user field：

```text
userFieldSize = align4(user_field_length * 4)
```

`DS__clear_user_field` 在已分配块末尾执行 `memset`，进一步证明 user field 放在 type-specific payload 的尾部。

节点描述符 `+0x10` 还有一个布尔值。`DS_alloc_node` 会用它设置 header 的 bits 57；该字段的准确业务名称尚未恢复。

### 5.2 为什么不能直接从二进制列出所有 payload 大小

Ghidra 中可以看到 `DS_node_map` 位于 `.bss`：

```text
DS_node_map @ 0x03a054b0
block: .bss initialized=false
```

也就是说，这张描述符表不是在静态镜像中固定展开的全部常量；它由运行时 schema/node-map 初始化路径填充。没有可执行会话或完整 schema 数据时，只能确定取大小的方法、少数构造函数的直接调用与字段写入范围，不能可靠地给整个类型表编造一组 `sizeof`。

### 5.3 type init callback

`DS_alloc_node` 在取得 raw node 后执行：

```c
node_init_fn[node_type](raw + 0x28, extra_count);
```

因此每种类型都有两部分初始化：

1. DS 层的 header 初始化。
2. type callback 对 payload 基础字段的初始化。

调用 `MAK_point`、`MAK_line`、`MAK_plane` 时，字段没有从 payload 的 `+0x00` 开始直接写入坐标，而是从 `payload + 0x28` 或更后开始。这是 type-specific payload 自带前导公共字段的直接证据，不能简单把整个 payload 当成 `double xyz[3]`。

## 6. tag 树

### 6.1 32 位 tag 的三层索引

对于非负 32 位 tag，`DS_node_of_tag` 和 `DS__alloc_tag` 使用相同的 14/10/8 位拆分：

```text
rootIndex  = tag >> 18
branchIndex = (tag >> 8) & 0x3ff
leafIndex  = tag & 0xff
```

查找过程是：

```text
root = rootTagTable[rootIndex]
branch = root[branchIndex]
payload = branch[leafIndex]
```

等价于：

$$
\operatorname{payload}
=
\mathrm{root}[\mathrm{tag}\gg 18]
[\mathrm{(tag\gg 8)\&0x3ff}]
[\mathrm{tag\&0xff}]
$$

各层容量：

- root 索引为 14 bit。
- branch 有 1024 个指针槽位，数据区为 `0x2000` 字节，计数在 `+0x2000`。
- leaf 有 256 个指针槽位，数据区为 `0x800` 字节，计数在 `+0x800`。

当需要的 branch 或 leaf 不存在时，`DS__alloc_tag` 调用 `allocate_branch` 或 `allocate_leaf`。它们本身也通过 `DS__pm_alloc` 分配 DS node：

```text
branch node type = 6
leaf node type   = 7
```

这说明 tag 树节点本身也在统一的 DS 内存模型中，而不是直接调用 C++ `new`。

### 6.2 tag 的合法状态

`DS_node_of_tag` 查到指针后还会检查 header 的生命周期字节。删除或不可见状态的 node 会返回空指针，即使叶槽位尚未立即清空。

`DS_tag_of_node` 则反向检查：

1. 不能处于某些带标志状态。
2. 生命周期字节不能在删除范围内。
3. 返回 `payload - 8` 中的 32 位值。

所以 tag 并不是独立哈希表里只存 ID；它同时存在于：

```text
node header + 0x20
tag 树 leaf 槽位
```

两者在正常 live 状态下互相对应。

### 6.3 低 tag 和高 tag

`DS__alloc_tag` 支持从两端分配：

```text
tagged_node_g[type] == 0  -> 从高 tag 端递减
tagged_node_g[type] != 0  -> 从低 tag 端递增
```

代码还维护 `tag_limit_g`，并在低端与高端即将交叉时通过 `ERR__report` 报错。具体哪些节点类型被 `tagged_node_g` 标记为使用低端或高端，来自运行时 schema，本文没有恢复整张布尔表。

## 7. 底层 `DS__SA_alloc`

### 7.1 DS node 请求的字节数

`DS__pm_alloc` 先执行：

```c
payload_size = DS__node_size(type, extra_count);
raw = DS__SA_alloc(payload_size + 0x28, 1, thread_id);
```

其中：

```text
0x28 = DS node header
1    = allocator domain
```

随后 `DS_alloc_node` 返回：

```text
raw + 0x28
```

因此最小请求大小就是 `payload_size + 40`。节点 header 的 40 字节已经包含在这次请求中，不再是 allocator 额外加的独立对象。

`DS__pm_alloc` 还会拒绝大于 `0x3fffffb8` 的 payload，防止 `payload_size + 0x28` 溢出或超过 30 位 allocator 长度字段。

### 7.2 hunk 和 chunk

`DS__SA_alloc` 不是每分配一个 node 就调用一次系统内存接口。它使用两级结构：

1. `DS__HA` 获得大块 hunk。
2. `DS__CP`/`DS__SA` 从 hunk 内切出 chunk，并管理空闲块、合并和大小等级。

`DS__HA_new_hunk` 请求：

```text
requested_size + 0x30
```

它会把这个大块记入受管 hunk，然后返回 hunk 数据区起点。默认初始化值中可以看到：

```text
hunk_n_grains       = 0x3fd8
interior_bytes      = 0x1fec0
hunk_overhead       = 0x30
standard_hunk_size  = 0x1fef0
```

即默认标准 hunk 数据区有 `16344` 个 8 字节 grain，加上 48 字节 hunk 管理区。实际大小可由 `DS__HA_set_hunk_size` 调整。

`alloc_virtual_memory` 对底层大块调用 `FMALLO`，释放路径调用 `FMFREE`。在这份二进制中没有证据表明 node 分配直接走一次 libc `malloc`；至少 `DS__HA` 这一层使用的是 Parasolid memory interface 的 `FMALLO`/`FMFREE`。

### 7.3 8 字节粒度

`DS__SA_alloc` 对请求大小做：

```c
rounded_bytes = ((requested_bytes + 7) / 8) * 8;
```

grain 大小为 8。allocator 把块大小记为“8 字节 grain 的数量”。

每个已分配 chunk 的起始地址前面还有一个 32 位 allocator metadata word：

```text
chunk_data - 4:
    bits 0..29  = chunk length in 8-byte grains
    bits 30..31 = allocator internal state flags
```

`DS__SA_free`、`chunk_free` 和 `DS__CP_chop_off` 都读取这个负偏移字。注意这个 `chunk_data - 4` 与 DS node header 的 `raw + 0x00` 不是同一层：

```text
chunk_data - 4     allocator metadata
chunk_data + 0x00  DS node header
chunk_data + 0x28  payload returned by DS_alloc_node
```

### 7.4 大小等级

从 `DS__SA_alloc` 和 `chunk_free` 可以看到两类桶：

1. 小于 512 字节的请求，即少于 64 个 8 字节 grain，按准确的 grain 数进入 `0..63` 桶。
2. 大于等于 64 grain 的请求，进入以 `floor(log2(grain_count / 64))` 扩展的对数桶，桶号从 64 继续增长，最大观察到 `0x54`。

容量表共有 85 个桶，因为代码以 `0x55` 为边界。

较小桶还会使用 per-thread cache：

- 只缓存桶号小于 `0x40` 的块。
- 每个线程、每个桶最多观察到 32 个缓存块。
- 缓存未命中后回到 domain 的全局空闲链。

大块仍会尝试切块、合并，必要时申请新 hunk。

### 7.5 domain 和线程

`DS__SA_alloc` 支持 domain `1..36`，每个 domain 有自己的：

- 大小桶；
- free list；
- 统计值；
- 锁；
- 线程 cache。

永久 DS node 使用 domain `1`。临时 node 会依据 allocation kind 和线程选择其他 domain。在多线程模式中，可见线程号大于等于零时使用 per-thread bucket cache，并通过 domain lock 保护共享 free list。

## 8. 一个拓扑 node 的实际分配过程

以 Vertex 为例。EUL 中出现：

```c
vertex = DS_alloc_node(0x12, 0, 2, 0);
```

完整过程可以整理为：

```c
payload_size = DS__node_size(0x12, 0);
raw = DS__pm_alloc(0x12, 0, NULL, thread);
// raw = DS__SA_alloc(payload_size + 0x28, 1, thread)

raw[+0x02] = 0x12;
raw[+0x08] = raw;
raw[+0x10] = 0;
raw[+0x18] = list_context;
raw[+0x20] = allocated_tag;
raw[+0x24] = partition_id;

DS__node_init_fn[0x12](raw + 0x28, 0);
return raw + 0x28;
```

EUL 随后把返回的 payload 指针放入 Edge、Fin、Loop、Shell 等字段，例如：

```text
fin + 0x28 -> vertex
loop + 0x50 -> first fin
edge + 0x38 -> first fin
```

这些拓扑字段存的是 payload 指针。只有当代码需要检查生命周期、类型、tag 或释放内存时，才会再从 payload 退回 raw header。

## 9. 一个几何 node 的实际分配过程

三个直接恢复的几何构造器是：

| 构造器 | node type | 直接证据 |
|---|---:|---|
| `MAK_point` | `0x1d` | `DS_alloc_node(0x1d, 0, kind, 0)` |
| `MAK_line` | `0x1e` | `DS_alloc_node(0x1e, 0, kind, 0)` |
| `MAK_plane` | `0x32` | `DS_alloc_node(0x32, 0, kind, 0)` |

`MAK_point` 的主体可以压缩成：

```c
point = DS_alloc_node(0x1d, 0, allocation_kind, 0);
point[+0x28] = x;
point[+0x30] = y;
point[+0x38] = z;
```

这里最值得注意的是坐标从 `point + 0x28` 开始，而不是从 `point` 开始。这说明 type `0x1d` 的 payload 前面已经有固定的几何公共字段，node 初始化函数负责建立它。仅凭 `MAK_point` 的写入还不能安全地给该前缀恢复完整字段名，但可以确定：

```text
point payload size >= 0x40
```

同理：

- `MAK_line` 最后一个 8 字节字段写在 `payload + 0x60`，覆盖到 `payload + 0x67`，因此 payload 至少需要 `0x68` 字节。
- `MAK_plane` 写 `payload + 0x38` 到 `payload + 0x78`，因此 payload 至少需要 `0x80` 字节。

这些是构造函数直接访问给出的下限，不一定是 `DS_node_map` 中的最终 descriptor size；descriptor 还可能包含 user field 或尾部保留字段。

从实体块创建路径可以看到，正式的 Point/Line/Plane 都传 allocation kind `2`。部分数值构造中间几何会传 `4`，走临时路径。因此“几何 node 是否拥有公开 tag”取决于创建它的 allocation kind，而不是只看类型是 Point、Line 还是 Plane。

进一步的 `MAK_circle`、`MAK_ellipse`、`MAK_cylinder`、`MAK_cone`、
`MAK_sphere`、`MAK_torus`、`MAK_sp_curve`、basic segment、basic patch 和
Bezier curve/surface 的字段偏移，已整理在：

[Parasolid 几何 node 的 payload](parasolid_geometry_node_payloads.md)

其中也区分了固定大小的公开几何 node 和从 payload 起点直接开始的变长内部
数据 node。

## 10. 不同类型的 type code

下面是从对应 EUL 分配函数以及紧接着的字段连接关系恢复出的拓扑类型 code：

| 类型 | type code | 证据 |
|---|---:|---|
| Body | `0x0c` | `EUL_g_create_body_region` 首先分配 `0x0c` 并作为 region 的 body |
| Shell | `0x0d` | region/face 创建函数中的 shell 链节点 |
| Face | `0x0e` | 创建函数分配后连接 loop、shell 和 surface |
| Loop | `0x0f` | `EUL_add_ring_face` 一类函数将其连接到 fins |
| Edge | `0x10` | `EUL_add_edge_vertex` 将其连接到 fins 和 vertices |
| Fin | `0x11` | `EUL_add_edge_vertex` 分配多个 fin 并连接 loop、edge、vertex |
| Vertex | `0x12` | `EUL_add_edge_vertex` 分配后作为 edge 端点 |
| Region | `0x13` | `EUL_g_create_body_region` 分配并连接到 body |

这组映射在数值上连续，并与 Body、Shell、Face、Loop、Edge、Fin、Vertex、Region 的字段角色一致。不过本二进制没有可直接读取的“type code -> 名称”字符串表，因此仍把它标为**强推断**，而不是 schema 字面证据。

拓扑 node 与几何 node 使用同一套 DS header 和 `DS_alloc_node`：

```text
Vertex/Edge/Fin/... type code  0x0c..0x13
Point/Line/Plane type code     0x1d、0x1e、0x32
```

区别只在 `DS_node_map` 所指向的 payload descriptor、init callback、tag 策略和构造器。

## 11. 释放时如何找回 raw node

对任意 DS node payload，释放路径先做：

```text
raw = payload - 0x28
```

然后进行状态检查、从链表和 tag 树断开、处理 ephemeral/关联数据、调用回调并执行调试 poison，最后把 raw 交回 `DS__SA_free`。

`DS__SA_free` 再用：

```text
metadata = raw - 4
```

读取 chunk 长度，归还 thread cache 或 domain free list，并与相邻空闲 chunk 合并。若整个 hunk 都空了，再通过 `DS__HA_free_hunk` 和 `FMFREE` 归还 hunk。

所以释放一个 node 时，有两套不同的负偏移：

```text
payload - 0x28  找到 DS node header
payload - 0x2c  找到 allocator chunk metadata
```

这两个偏移相差 4 字节，不能混用。

## 12. 与 myGeometryKernel 接入后的对照

myGeometryKernel 现在通过 class-specific `operator new/delete` 接入了本文机制：

| 项目 | Parasolid 逆向结果 | myGeometryKernel 接入后 |
|---|---|---|
| 分配单位 | raw chunk 内嵌 40 字节 header 和 payload | 相同，C++ `this` 是 payload |
| 内存来源 | 统一 DS hunk/chunk allocator | 相同，底层调用本地 `FMALLO/FMFREE` |
| 类型信息 | 16 位 type code | header 保存 16 位 code，descriptor 保存 C++ 大小 |
| tag 尺寸 | 32 位，存于 header `+0x20` | DS 对象使用相同 32 位值；公共 ABI 仍保留 64 位字段 |
| tag 生成 | 高低两端 | 实现双端计数，当前 C++ 对象从低端分配 |
| tag 查找 | 14/10/8 位三级指针表 | 相同；另保留原 registry 兼容 stack 对象 |
| partition | 32 位编号写入 header `+0x24` | Session 登记时同步写入同一位置 |
| topology 和 geometry | 同一 DS allocator、header 和 tag 树 | 已统一使用同一套实现 |
| 临时对象 | allocation kind、临时 domain、无公开 tag | `DS_alloc_node` 支持 kind 和临时路径 |
| no-log node | 永久 no-log 路径 | `DS_ALLOCATION_PERMANENT_NOLOG` 支持 |

动态对象和原有实现的区别是：

1. `new Vertex`、`new Point`、`std::make_unique<LineCurve>` 均进入 DS allocator。
2. `delete` 经派生类或基类指针均会移除 tag 并归还 chunk。
3. `Topology::findByTag` 和 `GeometryObject::findByTag` 首先查询 DS tag tree。
4. `Session` 会把 partition 同时写入 node header。
5. stack 对象没有 DS header，继续由原 registry 和 `ObjectTagGenerator` 兼容。

完整实现说明、类型 code 表和测试位于：

[mygeometry_kernel_ds_node_allocator.md](mygeometry_kernel_ds_node_allocator.md)

## 14. 关键地址

| 函数 | 地址 | 作用 |
|---|---:|---|
| `DS_alloc_node` | `0x0071f2ac` | 顶层 node 分配入口，返回 payload |
| `alloc_node` | `0x0071f50c` | permanent/temporary 分支 |
| `DS__pm_alloc` | `0x006a8cf8` | 永久 node raw block 创建 |
| `DS__tm_alloc_node` | `0x00707ae0` | 临时 node 创建 |
| `DS__node_size` | `0x006d9b78` | 从 descriptor 计算 payload 大小 |
| `DS__alloc_tag` | `0x00704244` | 分配 tag 并插入三级树 |
| `DS_node_of_tag` | `0x00705bc8` | tag 到 payload 的查找 |
| `DS_tag_of_node` | `0x00705c68` | payload 到 tag 的反向读取 |
| `DS__SA_alloc` | `0x006d3940` | chunk allocator |
| `DS__SA_free` | `0x006d6050` | 根据负偏移 metadata 归还 chunk |
| `DS__HA_new_hunk` | `0x02a026a8` | 取得大块 hunk |
| `DS__HA_free_hunk` | `0x02a02c9c` | 回收 hunk |
| `MAK_point` | `0x0073d1b8` | 分配 `0x1d` 并写 Point payload |
| `MAK_line` | `0x007361f8` | 分配 `0x1e` 并写 Line payload |
| `MAK_plane` | `0x007396cc` | 分配 `0x32` 并写 Plane payload |

## 15. 尚未恢复的部分

以下内容本次没有下结论：

1. 运行时 `DS_node_map` 的完整 type descriptor 表及其所有 payload 大小。
2. 每种 type code 的完整字面名称表。
3. header 第一个 64 位字内所有 flags 的逐位名称。
4. allocation kind `3`、`4`、`5`、`7` 的全部业务语义。
5. `FMALLO` 注册函数的最终实现；这份 `.so` 中只能看到调用边界和 allocator 行为。
6. rollback/rollforward 模式下所有 permanent node 链表的完整状态机。
7. `DS_node_map` 中每个 descriptor 业务字段的完整结构名。

这些限制不影响本文对以下核心事实的判断：

```text
DS_alloc_node 返回 payload；
payload 前面是 40 字节 DS header；
node 的 tag 在 header 的 +0x20；
partition 在 header 的 +0x24；
node 的总块从 DS__SA hunk/chunk allocator 取得；
type-specific payload 大小和初始化由 node map 与 init callback 决定；
拓扑和几何都走同一套 DS node 分配框架。
```
