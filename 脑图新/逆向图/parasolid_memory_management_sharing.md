# Parasolid 如何管理内存

## 一个几何内核如何把数百万个对象放在一起

在 CAD 几何内核里，“创建一个 Vertex”看起来像只是一个普通对象分配，但实际远没有这么简单。

一个 Vertex 不只保存坐标，它还要同时具备：

- 稳定的实体标识和 tag；
- 生命周期与删除状态；
- 所属 Body、Edge、Fin 等拓扑关系；
- 所在的 Partition；
- 是否参与日志、回滚或临时计算；
- 类型信息和类型特有的 payload；
- 可预测的分配、释放和并发访问方式；
- 在线程和不同功能模块之间保持稳定的内存地址。

如果这些能力分散在 `new Vertex()`、多个哈希表、裸指针和独立日志系统里，规模稍大之后，内存管理就会变成整个内核最难维护的部分之一。

Parasolid 的处理方式是：它不把拓扑对象当成孤立的 C++ 对象，而是把所有数据对象统一放进一套 **DS node / hunk / chunk / tag** 体系中。

这份分享基于对 `libpskernel.so` 的逆向结果。下面描述的是该版本 Parasolid 的内部机制，不是 Parasolid 的公开 ABI。

## 一、最重要的结论：一个 node 不是一次 malloc

Parasolid 创建拓扑或几何对象时，通常会走：

```text
类构造函数或创建函数
    ↓
DS_alloc_node
    ↓
DS__pm_alloc / DS__tm_alloc_node
    ↓
DS__SA_alloc
    ↓
DS__HA hunk
    ↓
FMALLO
```

调用者最终拿到的指针称为 payload：

```text
payload = raw_node + 0x28
```

但在 payload 之前，还有两部分内存：

```text
                  chunk 数据起点
                        │
                        ▼
            ┌───────────┬───────────┬────────────────────────────┐
            │ chunk     │ DS node   │     type-specific payload  │
            │ metadata  │ header    │                            │
            └───────────┴───────────┴────────────────────────────┘
               4 bytes      40 bytes       Vertex / Edge / Face...
```

从 payload 往回看：

```text
payload - 0x2c  → chunk allocator metadata
payload - 0x28  → DS node header
payload - 0x08  → 32 位 tag
payload         → 类型特有数据
```

所以从系统角度看，一个 Vertex、Edge、Face 甚至 Point，都具有共同的“外壳”：

```text
一个受管内存块
+ 通用 node header
+ 类型相关的 payload
```

这一步是整个设计的起点：内存块本身携带了足够的信息，后续不再需要依赖一大堆外部辅助表才能理解它。

## 二、底层入口：FMALLO 和 FMFREE

Parasolid 没有把大量小对象的生命周期完全交给系统的 `malloc/free`。

最底层可观察到的分配边界是：

```text
FMALLO / FMFREE
```

可以把它理解为宿主机提供给 Parasolid 的大块内存接口。不同产品集成 Parasolid 时，可以通过这一层接入自己的内存池、内存统计、内存审计或平台相关的分配器。

Parasolid 在内核内部再做自己的管理。也就是说：

```text
上层对象数量很多
        ↓
Parasolid 自己管理大小、复用、回收和并发
        ↓
只有 hunk 这一级才向宿主申请或归还大块内存
```

这与许多应用“每个对象调用一次 operator new”的方式有本质区别：几何内核把分配策略掌握在自己手里。

## 三、第一级：hunk

### 3.1 一个大块，多种 node 共用

`DS__HA_new_hunk` 负责取得大块内存。默认初始化中可以看到：

```text
hunk 头部                0x30 字节
hunk 内部 grain 数量     0x3fd8
hunk 内部数据区大小      0x1fec0 字节
标准 hunk 总大小         0x1fef0 字节
```

grain 的大小是 8 字节，因此默认标准 hunk 主体大约 128 KB。

这不是每创建一个 Vertex 就申请 128 KB，而是：

```text
申请一个 hunk
    ↓
把 hunk 切成很多小 chunk
    ↓
再从 chunk 中分配 node
```

当 hunk 内的空闲 chunk 不足时，Parasolid 会切块、合并，必要时再申请新的 hunk。

### 3.2 为什么要有 hunk

从 CAD 内核的角度看，hunk 带来几个直接好处：

1. **减少系统调用。** 大量 node 共享少量 hunk。
2. **方便统计和控制。** 内存以 hunk 为单位申请和归还。
3. **有利于局部性。** 同一时间段创建的拓扑和几何对象可能相邻。
4. **容易实现自己的碎片管理。** 上层不需要依赖通用堆对小对象的处理细节。
5. **便于平台适配。** 宿主只需要提供大块 `FMALLO/FMFREE`，不需要接管每一种对象。

## 四、第二级：chunk allocator

### 4.1 8 字节 grain

一个 node 请求的大小会先按 8 字节对齐：

```text
rounded_bytes = ceil(requested_bytes / 8) × 8
```

allocator 以 grain 为单位记录 chunk 大小，其 metadata 位于 chunk 数据的负偏移处：

```text
chunk_data - 4:
    bits 0..29   chunk 占用的 grain 数
    bits 30..31  allocator 内部状态
```

size 使用 30 bit，所以内部对单块大小也有明确上限。

### 4.2 两种 size class

小请求以准确的 grain 数进入桶：

- 少于 64 grain；
- 对应 0 到 63 号桶；
- 对同一大小反复创建和销毁时，可以直接复用。

较大的请求进入对数桶：

```text
bucket = 64 + floor(log2(grain_count / 64))
```

最终可观察到 85 个桶。

这种结构是常见 slab / size-class allocator 的内核化版本：

- 小对象走精确桶，命中快；
- 大对象走稀疏的对数桶，减少桶数量；
- 空闲 chunk 可以合并；
- 不足时可以申请新 hunk。

### 4.3 线程缓存和 domain

Parasolid 还实现 per-thread cache。较小桶中的空闲 chunk 可以保留在线程本地，每个线程、每个桶最多观察到 32 个缓存块。

此外，allocator 还划分了 domain。已观察到的 domain 范围为 1 到 36：

- 永久 DS node 使用 domain 1；
- 临时对象会根据 allocation kind 和线程选择其他 domain；
- 每个 domain 都有自己的 bin、free list、统计和并发保护。

domain 的存在意味着 allocator 不是只有一种用途。它同时服务于：

- 长期保存的模型数据；
- 临时构造和数值计算；
- 不同线程或不同功能区域的对象；
- 可能反复清空的工作区。

这比单一全局 free list 更复杂，但也更符合几何内核多线程、多职责的真实情况。

## 五、第三级：DS node

### 5.1 40 字节通用 header

真正让 Parasolid 从“通用内存池”变成“对象系统”的，是每个 chunk 后面的 DS node header。

该 header 恰好 40 字节：

| 偏移 | 内容 |
|---:|---|
| `+0x00` | 生命周期状态、类型和 flags |
| `+0x08` | self / frame pointer |
| `+0x10` | 链表 previous |
| `+0x18` | 链表 next |
| `+0x20` | 32 位 tag |
| `+0x24` | Partition 编号 |
| `+0x28` | payload 起点 |

一个重要细节是：`+0x00` 的低字节不是 node type。

它表示状态，例如正常新建节点会使用 live 状态 `0x0b`。真正的类型码位于 `+0x02`，也就是第一个 64 位字的 bits 16 到 31。

所以：

```c
node_type = *(uint16_t *)(raw + 0x02);
tag       = *(uint32_t *)(raw + 0x20);
partition = *(uint32_t *)(raw + 0x24);
payload   = raw + 0x28;
```

而拥有 payload 的代码想反向查找 header，只需要：

```c
raw = payload - 0x28;
```

### 5.2 node header 解决什么问题

如果没有通用 header，每个模块就需要自己回答这些问题：

- 这个地址是不是合法对象？
- 它是否已经删除？
- 它是什么类型？
- 它的 tag 是什么？
- 它在哪个 Partition？
- 它应该在哪个链表里？
- 它是否需要日志或参与回滚？

现在，这些问题只要拿到 payload 指针就能通过固定负偏移回答。

这就是为什么 Parasolid 的 node 不只是“存储数据的结构”，同时也是内核统一对象协议的一部分。

## 六、payload 不是固定大小

### 6.1 descriptor 决定类型布局

不同类型有不同 payload。例如：

- Vertex、Edge、Face 保存拓扑关系；
- Point、Line、Plane 保存几何数据；
- Branch、Leaf 保存 tag tree；
- 其他 node 可能保存日志、属性或内部临时数据。

payload 大小不是写死在 allocator 中的，而是通过类型 descriptor 计算：

$$
\operatorname{payloadSize}
=
\operatorname{baseSize}
+
\operatorname{stride}
\times
\operatorname{extraCount}
+
\operatorname{userFieldSize}
$$

其中：

```text
baseSize     = DS_node_map[type] 描述符中的基础大小
stride       = 可变数量节点的单元素步长
extraCount   = DS_alloc_node 的参数
userFieldSize = 可选的 user field
```

如果请求启用 user field，Parasolid 还会在 payload 尾部预留并清零相应空间。

### 6.2 类型初始化函数

DS allocator 完成通用 header 初始化后，会调用：

```c
node_init_fn[type](payload, extraCount);
```

这意味着每种类型并不只是“拿到一块内存”就结束。Parasolid 还会：

1. 根据 type 找到 descriptor；
2. 算出 payload 大小；
3. 初始化 DS header；
4. 调用该类型的初始化函数；
5. 再由具体创建函数填写业务字段。

例如 Point 的类型码是 `0x1d`。`MAK_point` 的流程可以概括为：

```c
point = DS_alloc_node(0x1d, 0, allocationKind, 0);
point[+0x28] = x;
point[+0x30] = y;
point[+0x38] = z;
```

这里坐标没有从 `point + 0x00` 开始，而是从 `point + 0x28` 开始。原因是 Point 的 payload 自身还有固定的公共前缀，这部分由类型 init callback 建立。

这说明 Parasolid 的 node 创建是一个“三层初始化”过程：

```text
allocator：给内存、建 header
类型 callback：建类型公共字段
具体构造函数：填业务字段
```

### 6.3 几何 payload 不是只有 Point

Point 只是最简单的几何 node。通过各类 `MAK_*` 可以继续观察到，公开几何 node 的 payload 通常包含一段公共前缀，随后才是一组连续向量、标量和节点指针。

| 几何节点 | type code | 已恢复的主要 payload 内容 |
|---|---:|---|
| Point | `0x1d` | `+0x28`、`+0x30`、`+0x38` 三坐标 |
| Line | `0x1e` | `+0x38` 起两个三坐标向量 |
| Circle | `0x1f` | 圆心、轴向量、参考方向和标量参数，覆盖到 `+0x80` |
| Ellipse | `0x20` | 中心、轴、主方向和两个标量，覆盖到 `+0x88` |
| Plane | `0x32` | `+0x38` 起三个三坐标向量 |
| Cylinder | `0x33` | 一字节标志、位置、轴、标量和参考方向 |
| Cone | `0x34` | 位置、轴、多个标量和参考方向 |
| Sphere | `0x35` | 球心、半径、轴向基和参考方向 |
| Torus | `0x36` | 中心、轴、两个标量和参考方向 |
| Sp-curve | `0x89` | 范围字段和两个对象指针 |

例如 Plane 的三个向量连续排列：

```text
Plane payload:
    +0x38 ... +0x4f   location / reference point
    +0x50 ... +0x67   axis / normal
    +0x68 ... +0x7f   reference direction
```

Sphere 在没有显式轴向时，会写入默认单位轴：

```text
0.0, 0.0, 1.0
```

Circle 和旋转曲面在参考方向缺失时，则调用 `VEC_perpendicular` 从轴向计算垂直方向。这说明这些字段不是简单预留，而是构造过程中真正参与几何坐标系的建立。

几何 node 也不全是固定大小。例如：

- `0x67` Bezier curve 使用 `extra_count` 表示元素数量，变长数组从 `+0x10` 开始；
- `0x68` Bezier surface 在 `+0x18` 保存一个指向附加数据节点的指针；
- 附加数据使用 type `0x6c`；
- `0x2a` basic segment 和 `0x40` basic patch 也把固定前缀与变长数组放在同一个 DS node 中。

所以几何 payload 至少有两种组织方式：

```text
固定几何结构
    Point / Line / Circle / Plane / Cylinder / Sphere...

带变长数据的结构
    Basic segment / Basic patch / Bezier curve / Bezier surface
```

完整偏移表、证据和置信度见：

[Parasolid 几何 node 的 payload](parasolid_geometry_node_payloads.md)

## 七、node 身份：tag tree

### 7.1 tag 同时存在于两个地方

每个公开对象有 32 位 tag。tag 不是只在外部表里存在，而是：

```text
node header + 0x20
tag tree leaf 槽位
```

两处都保存同一个值。

因此可以快速双向转换：

```text
tag     -> payload
payload -> tag
```

`DS_tag_of_node(payload)` 只需要做一次负偏移读取。

`DS_node_of_tag(tag)` 则通过 tag tree 找到 payload。

### 7.2 14 / 10 / 8 位三级表

tag 被拆成三部分：

```text
rootIndex   = tag >> 18
branchIndex = (tag >> 8) & 0x3ff
leafIndex   = tag & 0xff
```

查找路径是：

```text
root
  └─ branch[1024]
       └─ leaf[256]
            └─ payload pointer
```

其中：

- branch 数据区为 0x2000 字节；
- leaf 数据区为 0x800 字节；
- branch 和 leaf 自己也是 DS node；
- branch 类型码为 6，leaf 类型码为 7。

这一点很能说明 Parasolid 的设计一致性：连 tag tree 本身也使用同一套 allocator 和 node header，而不是使用 `std::map`、哈希表等独立机制。

### 7.3 为什么是三级数组，而不是哈希表

对于几何内核来说，tag 查询有几个典型特征：

- 查询非常频繁；
- tag 是整数值；
- 对象数量巨大；
- 低 tag 段很密集，但高 tag 段可能非常稀疏；
- 删除后还要能快速识别失效对象。

三级表把空间切成不同粒度：

- root 负责大范围；
- branch 负责中等范围；
- leaf 负责小范围；
- 实际分配时按需创建 branch 和 leaf。

这避免了为整个 32 位 tag 空间准备一张完全展开的连续表，同时保持了整数索引的直接性。

### 7.4 从 tag 查到 payload 后还要检查状态

在 leaf 中查到指针还不算结束。

`DS_node_of_tag` 还会检查 payload 前方的 header 状态。如果对象已经处于删除或不可见状态，即使槽位里还保留着旧指针，也会返回空。

这说明 tag table 不是单独的“ID 数据库”，而是 node 生命周期协议的一部分。

## 八、永久、无日志和临时 node

`DS_alloc_node` 的 allocation kind 决定对象属于哪一种类别。

| kind | 路径 | 是否分配公开 tag | 典型用途 |
|---:|---|---|---|
| `2` | permanent | 是 | EUL 拓扑、实体几何 |
| `6` | permanent no-log | 否 | 不应进入常规记录的永久节点 |
| 其他 | temporary | 否 | 中间几何、临时辅助对象 |

永久 node 通常会：

1. 从 domain 1 分配；
2. 写入 live 状态；
3. 分配 tag；
4. 插入 tag tree；
5. 挂到对应的永久链表或 Partition。

临时 node 则：

1. 走 `DS__tm_alloc_node`；
2. 按 kind 选择临时 domain；
3. 不分配公开 tag；
4. 生命周期和释放由调用上下文控制。

这个区分非常重要。

因为几何内核会产生大量“只为当前计算存在”的对象：

- 求交过程中的辅助曲线；
- 布尔运算中的临时面片；
- 局部坐标中的中间直线；
- 解析计算中的临时节点。

如果所有临时对象都像正式实体一样分配 tag、占用永久表和参与日志，系统的空间和时间开销会显著增加。

Parasolid 把它们拆成 permanent、no-log 和 temporary 三类，是用 allocation kind 来表达对象语义。

## 九、一次真实的分配：创建 Vertex

在 EUL 中创建 Vertex 时，可以看到：

```c
vertex = DS_alloc_node(0x12, 0, 2, 0);
```

整个流程可以还原为：

```text
1. 根据 type 0x12 查询 descriptor
2. 计算 payload 大小
3. 从 domain 1 的 hunk/chunk 中取得空间
4. 设置 header 类型和状态
5. 为 Vertex 分配 32 位 tag
6. 把 payload 插入 tag tree
7. 调用 Vertex 类型初始化函数
8. 把返回值作为 Vertex payload
9. EUL 再把 Vertex 插入 Fin、Edge、Body 链
```

最终得到的关系大概是：

```text
vertex + 0x10 -> first fin
vertex + 0x18 -> previous vertex
vertex + 0x20 -> next vertex
vertex + 0x28 -> Point
vertex + 0x30 -> tolerance
vertex + 0x38 -> owning Body 或 acorn Shell
```

这里同时存在三种层次的“管理”：

```text
allocator 管内存块
DS header 管对象身份和状态
EUL 负责建立拓扑关系
```

三者没有混成一件事。

## 十、释放时发生了什么

释放一个 node 时，调用方拿到的仍然是 payload。

第一步：

```text
raw = payload - 0x28
```

随后大致执行：

```text
状态检查
→ 从生命周期链断开
→ 从 tag tree 移除
→ 处理 ephemeral、回调和关联数据
→ 调试模式下写入 poison
→ DS__SA_free(raw)
```

`DS__SA_free` 再从：

```text
chunk_data - 4
```

读取 allocator metadata。

然后：

```text
归还 thread cache
或
插入 domain free list
→ 与前后空闲 chunk 合并
→ 必要时释放整个 hunk
→ FMFREE
```

所以一次释放会同时穿过：

```text
对象系统：tag、状态、回调
分配系统：chunk 合并、缓存、hunk 回收
平台层：FMFREE
```

但上层不需要分别调用三个不同的释放器。上层仍然只是 `delete` 或调用对应的 node free。

## 十一、Parasolid 为什么选择这种设计

### 1. 地址稳定

一个拓扑或几何 node 在生命周期中地址保持稳定。

这对几何内核很重要，因为节点之间大量使用直接指针：

```text
fin -> edge
fin -> vertex
face -> surface
shell -> face chain
```

如果底层频繁 move、重排或把数据搬到不同容器中，这些关系维护会复杂很多。

### 2. tag 是稳定身份

内部关系使用指针，外部 API 使用 tag。

这种分工很实用：

- 指针适合高频内部遍历；
- tag 适合外部调用、日志、持久化和崩溃恢复；
- node header 保存两者之间的对应关系。

### 3. 分配策略可以独立进化

拓扑算法不需要知道：

- 内存来自哪个平台；
- 使用哪种 size class；
- 是否经过 thread cache；
- 是否需要重新申请 hunk。

allocator 也可以独立优化：

- 调大 hunk；
- 调整 cache；
- 增加 domain；
- 改变碎片合并；
- 接入审计和统计。

只要 DS node 接口保持稳定，上层逻辑不需要重写。

### 4. 类型系统是数据系统的一部分

Parasolid 的类型信息不是只靠虚函数或 `typeid` 存在。

type code 写在 node header 中，node map 根据 type 找到：

- payload 大小；
- 可变长度步长；
- 初始化函数；
- 类型类别；
- 其他策略。

因此即使只有一个通用指针，也能：

- 判断是否合法；
- 判断生命周期；
- 判断类型；
- 找到 tag；
- 找到 partition；
- 找到分配块大小和释放方式。

这对一个需要序列化、恢复、复制、日志和检查的 CAD 内核很有价值。

### 5. 并发粒度可以按 domain 控制

如果把所有临时计算和永久模型放在一个全局锁或一个全局 free list 中，多线程行为会很难预测。

Parasolid 通过 domain、free list 和 thread cache 把不同用途的内存隔离开，为后续的线程级并发和内存统计提供了基础。

### 6. 生命周期策略由分配入口决定

永久、无日志和临时对象的差别，不是等到很久以后由某个 `if` 分支判断，而是在第一次调用 `DS_alloc_node` 时就已经进入不同路径。

这让每一种对象的系统语义从创建那一刻起就确定下来。

## 十二、这种设计的代价

这套机制不是免费的。

### 1. 实现复杂度高

至少要维护：

- hunk；
- chunk metadata；
- size class；
- thread cache；
- domain；
- node header；
- type descriptor；
- init callback；
- tag tree；
- partition；
- 状态、日志和释放回调。

这比 `new/delete` 复杂一个数量级。

### 2. 对象布局和版本耦合更强

offset、size、type code 和 header flags 都是内核内部协议。

它们能带来很高的效率，但也意味着修改类型布局时必须非常谨慎。

### 3. 调试难度更高

一个“坏对象”可能同时涉及：

- payload 字段错误；
- header 状态错误；
- tag table 残留；
- 链表断开；
- chunk 被重复释放；
- hunk 统计异常。

错误可能直到很远之后才暴露。

因此成熟内核必须配合：

- tag 校验；
- node state 检查；
- poison；
- 构建检查；
- 调试断言；
- 结构不变量测试。

### 4. 不适合直接照搬到所有项目

如果只是小型应用、短生命周期对象或普通业务数据结构，全局 DS node 系统很可能性能足够但维护成本过高。

它尤其适合以下场景：

- 实体数量大；
- 对象之间有复杂双向关系；
- 需要稳定 ID；
- 需要撤销、重做、回滚；
- 需要宿主自定义内存；
- 需要精细统计和并发管理。

## 十三、和普通 C++ 对象模型的对比

| 能力 | 普通对象模型 | Parasolid DS node 模型 |
|---|---|---|
| 分配单位 | C++ object | node = header + payload |
| 内存来源 | operator new | hunk + chunk + 平台回调 |
| 类型信息 | RTTI / virtual | header type code + node map |
| 查找 | map / smart pointer | tag tree |
| 生命周期 | 构造和析构 | state + node free |
| 拓扑关系 | 外部容器或指针 | payload 内侵入式链 |
| 临时对象 | 独立策略 | allocation kind + domain |
| 统计和审计 | 依赖全局替换 | 可集中在 allocator 与 header |

普通 C++ 对象模型并不是错误。它更容易写、更容易测试，代码更直观。

Parasolid 的选择来自它的约束：它不是一个普通业务库，而是一个需要长期保存大量相互连接拓扑对象、支持日志回滚、且要被多个宿主嵌入的几何内核。

## 十四、对我们自己几何内核的启发

这并不意味着自研内核必须复制 Parasolid 的全部实现，但有几个设计原则值得借鉴：

### 1. 把“对象身份”和“业务字段”分层

节点身份、状态、tag、partition 不应该分散在各业务类里。

### 2. 把类型布局集中描述

类型码、payload 大小、初始化方式、tag 策略应该由统一表管理。

### 3. 把分配策略放在接口后面

上层只调用 `DS_alloc_node`，不要直接依赖底层 hunk、桶或线程缓存。

### 4. 为临时对象建立单独路径

临时几何和正式实体不应用同一种生命周期策略。

### 5. 用结构测试验证关系

只测试“能创建成功”不够。还应该验证：

- radial fin ring 是否闭合；
- vertex fin ring 是否闭合；
- shell 的 positive/negative face 链是否完整；
- Body edge/vertex 全局链是否覆盖全部对象；
- 删除时相邻节点的反向指针是否正确。

## 十五、总结

Parasolid 的内存管理可以概括为一句话：

> 它不是为每一种 C++ 类型实现一个独立的内存分配器，而是把所有类型统一成“带身份、状态和类型的 payload node”，再让这些 node 共用同一套 hunk/chunk/tag 系统。

核心层次是：

```text
宿主内存接口
    FMALLO / FMFREE

大块分配器
    DS__HA hunk

小对象分配器
    DS__SA 8-byte grain / size class / domain / thread cache

通用对象系统
    DS header + type + state + tag + partition

上层建模对象
    Vertex / Edge / Face / Region / Point / Curve / Surface
```

这种设计的重点不只是“少调用几次 malloc”，而是把大型几何内核最难的几个问题放在同一个边界下解决：

- 对象身份；
- 生命周期；
- 类型布局；
- 关系存储；
- 日志和回滚；
- 并发隔离；
- 平台内存适配；
- 诊断和统计。

理解了这一点，再回头看 Parasolid 的各种 `DS_*`、`EUL_*` 和 `MAK_*` 函数，就不会把它们看成孤立接口，而会看到它们分别对应：

```text
DS_*  管理内存、身份和状态
EUL_* 管理拓扑关系
MAK_* 创建并初始化具体几何
```

这也正是大型工业软件和普通 C++ 库之间，最典型的一类工程差异。

## 证据与进一步阅读

本文事实均来自对以下二进制的逆向：

```text
libpskernel.so
SHA-256:
AFBAF908D17C02E2D73FCAE8FE84E11D21BDCBE9EDA99C2C2F532172B3C1B8D6
```

详细函数级分析：

- [Parasolid node 内存分配机制](parasolid_node_memory_allocation.md)
- [Parasolid 拓扑节点结构对齐](parasolid_topology_node_structure.md)
- [myGeometryKernel 统一 DS node 分配实现](mygeometry_kernel_ds_node_allocator.md)

原始证据目录：

```text
analysis/raw/
```

需要强调的是，文中 offset、type code、state 和 hunk 默认值都针对上述版本。它们适合用于理解设计和验证行为，不应直接当成 Parasolid 所有版本的固定 ABI。
