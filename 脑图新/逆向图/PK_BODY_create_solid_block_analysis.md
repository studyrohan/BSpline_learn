# `PK_BODY_create_solid_block` 子函数与欧拉操作分析

## 结论摘要

`PK_BODY_create_solid_block` 本身是 Parasolid 的公共 API 包装层，不直接构造拓扑。它完成参数检查、事务保护、日志/检查模式处理，然后调用内部函数 `PRI_create_solid_block`。

真正生成块体的核心 EUL 调用顺序是：

```c
body    = EUL_create_solid(0);
fin0    = EUL_add_ring_face(seed_face);
vertex0 = EUL_split_ring(fin0);
fin1    = EUL_split_edge(fin0);
fin2    = EUL_split_edge(fin0);
fin3    = EUL_split_edge(fin0);

top0 = EUL_add_edge_vertex(fin1);
top1 = EUL_add_edge_vertex(fin0);
top2 = EUL_add_edge_vertex(fin3);
top3 = EUL_add_edge_vertex(fin2);

face0 = EUL_add_edge_face(vertex_fin(top1), vertex_fin(top0));
face1 = EUL_add_edge_face(vertex_fin(top2), twin_fin(face0));
face2 = EUL_add_edge_face(vertex_fin(top3), twin_fin(face1));
face3 = EUL_add_edge_face(vertex_fin(top0), twin_fin(face2));
```

这里的 `fin` 是 Parasolid 中“面环对某条边的一次使用”。普通闭合流形边有多个按径向环相连的 `fin`；块体中每条边最终有两个 `fin`。

该序列的实体增量最终得到：

| 实体 | 最终数量 |
|---|---:|
| body | 1 |
| region | 1 |
| vertex | 8 |
| edge | 12 |
| face | 6 |
| loop | 6 |
| fin | 24 |

与块体 B-Rep 完全一致。

## 关键地址

| 符号 | 地址 | 作用 |
|---|---:|---|
| `PK_BODY_create_solid_block` | `0x003c124c` | 公共 API/检查/事务包装 |
| `PRI_create_solid_block` | `0x02214f68` | 块体内部构造器 |
| `EUL_create_solid` | `0x01361994` | 创建实体初始拓扑 |
| `EUL_add_ring_face` | `0x013735d0` | 增加一条边环及相对面 |
| `EUL_split_ring` | `0x0136f50c` | 在边处拆分顶点环 |
| `EUL_split_edge` | `0x0136f464` | 拆分边及径向 `fin` 环 |
| `EUL_add_edge_vertex` | `0x0136f518` | 新顶点、连接边及相邻 `fin` |
| `EUL_add_edge_face` | `0x01372184` | 两 `fin` 间建边、建 loop、建面 |
| `EUL_g_create_body_region` | `0x013759b0` | 分配 body/region |
| `EUL_g_create_region_shells_face` | `0x01378a08` | 分配 shell 和种子 face |
| `EUL_g_set_region_type` | `0x01378dd8` | 设置 region 类型 |
| `EUL_g_split_ring` | `0x0138cf90` | `EUL_split_ring` 的通用实现 |
| `EUL_g_split_edge` | `0x0138d184` | `EUL_split_edge` 的通用实现 |
| `EUL__unhook_edge` | `0x013a6574` | 从旧顶点环摘下边侧 `fin` |
| `EUL__hookup_edge` | `0x013a6728` | 把边侧 `fin` 接入新顶点环 |
| `EUL__z_prepend_edge` | `0x013a7028` | 头插 body 边链表 |
| `EUL__z_prepend_vertex` | `0x013a71d4` | 头插 body 顶点链表 |

## 调用图

```mermaid
flowchart TD
    PK["PK_BODY_create_solid_block"] --> PKU["PKU 检查、异常和事务包装"]
    PK --> PRI["PRI_create_solid_block"]

    PRI --> CS["EUL_create_solid"]
    CS --> GBR["EUL_g_create_body_region"]
    CS --> GRSF["EUL_g_create_region_shells_face"]
    CS --> GSRT["EUL_g_set_region_type"]

    PRI --> ARF["EUL_add_ring_face"]
    PRI --> SR["EUL_split_ring"]
    PRI --> SE["EUL_split_edge x3"]
    PRI --> AEV["EUL_add_edge_vertex x4"]
    PRI --> AEF["EUL_add_edge_face x4"]

    SR --> GSR["EUL_g_split_ring"]
    SE --> GSE["EUL_g_split_edge"]
    GSE --> UH["EUL__unhook_edge"]
    GSE --> H["EUL__hookup_edge"]

    PRI --> GEO["MAK_point / MAK_line / MAK_plane + MOD_attach_geometry"]
```

## 1. 公共入口 `PK_BODY_create_solid_block`

从反编译代码看，入口执行以下工作：

1. 初始化 PK 函数描述、入口动作、线程上下文和错误栈。
2. 调用 `PKU_normal_entry_actions`、`PKU_initial_checks`，处理检查模式、调试报告、轨迹记录。
3. 检查三个尺寸参数是否为 `NaN`。
4. 调用 `PKU_check_AXIS2_sf_array0` 验证可选的轴系参数。
5. 在 check 模式下把尺寸与当前 `RES_linear_g` 最小值/容差比较。
6. 调用 `PRI_create_solid_block`。
7. `PRI_create_solid_block` 返回 body 节点后，通过 `DS_tag_of_node` 取得外部可见 tag，写入输出参数。
8. 处理 journal、watch、debug、错误恢复和事务退出。
9. `PRI_create_solid_block` 返回空指针时，以错误码 `900`、参数位置 `2` 走错误路径。

因此，这一层主要做 ABIs、错误语义、日志、检查模式和 tag 转换；拓扑构造不在这一层发生。

## 2. `PRI_create_solid_block`

`PRI_create_solid_block` 是实际块体生成器。Ghidra 因缺少完整函数原型，显示的参数数量不可靠；从实际运算可看出它使用一个中心点以及三个带长度和方向的半轴向量。

处理顺序如下。

### 2.1 建立最小拓扑骨架

```c
body = EUL_create_solid(0);
```

随后从 `body->region->shell` 找到种子面，开始 EUL 构造序列。

### 2.2 构造 8 顶点立方体拓扑

先做：

```c
fin0 = EUL_add_ring_face(seed_face);  // 1 edge, 2 fins, 2 loops, +1 face
vertex0 = EUL_split_ring(fin0);       // +1 vertex
fin1 = EUL_split_edge(fin0);          // +1 edge, +1 vertex, +2 fins
fin2 = EUL_split_edge(fin0);
fin3 = EUL_split_edge(fin0);          // 此时初始边变为 4 段
```

三次拆边后，初始环成为四边环，四个角点已经出现。

接着在四个 `fin` 上分别调用 `EUL_add_edge_vertex`：

```c
top0 = EUL_add_edge_vertex(fin1);
top1 = EUL_add_edge_vertex(fin0);
top2 = EUL_add_edge_vertex(fin3);
top3 = EUL_add_edge_vertex(fin2);
```

每个调用生成一个新顶点、一条连接边和一对 `fin`，得到块体另外四个顶点和新的一圈边。

最后用四次 `EUL_add_edge_face` 闭合环：

```c
f0 = EUL_add_edge_face(top1->first_fin, top0->first_fin);
f1 = EUL_add_edge_face(top2->first_fin, f0->next_radial_fin);
f2 = EUL_add_edge_face(top3->first_fin, f1->next_radial_fin);
f3 = EUL_add_edge_face(top0->first_fin, f2->next_radial_fin);
```

这里 `f0->next_radial_fin` 是 `fin+0x30`。最后一次调用利用前一次生成的另一侧 `fin` 把环闭合。

### 2.3 附加几何

拓扑完成后，共出现 26 次 `MOD_attach_geometry`：

- 6 个 `MAK_plane` 附着到 face；
- 12 个 `MAK_line` 附着到 edge；
- 8 个 `MAK_point` 附着到 vertex。

这些几何对象由中心点和三个半轴向量计算得到。最后函数返回 `EUL_create_solid` 创建的 body。

## 3. 从代码恢复出的拓扑节点布局

`DS_alloc_node(type, ...)` 的类型码可由各分配点和后续字段访问交叉确认：

| 类型码 | 拓扑实体 |
|---:|---|
| `0x0c` | body |
| `0x0d` | shell |
| `0x0e` | face |
| `0x0f` | loop |
| `0x10` | edge |
| `0x11` | fin |
| `0x12` | vertex |
| `0x13` | region |

常用字段如下。偏移来自 `libpskernel.so` 当前版本。

### body

- `+0x100`：region 链。
- `+0x108`：edge 链。
- `+0x110`：vertex 链。

### region / shell / face

- `region+0x28`：shell 链。
- `shell+0x20`、`shell+0x40`：两侧的 face 链。
- `face+0x58`：loop 链。
- `face+0x60`、`face+0xb8`：face 两侧所属的 shell。

### loop / fin / edge / vertex

- `loop+0x10`：loop 的首个 `fin`。
- `loop+0x18`：所属 face。
- `loop+0x20`：下一 loop。
- `fin+0x10`：所属 loop。
- `fin+0x18`、`fin+0x20`：loop 邻接链。
- `fin+0x28`：`fin` 对应的 vertex。
- `fin+0x30`：绕 edge 的下一个径向 `fin`。
- `fin+0x38`：所属 edge。
- `fin+0x50`：绕 vertex 的下一个 `fin`。
- `fin+0x60`：边侧符号，`'+'` 或 `'-'`。
- `edge+0x50`：绕该 edge 的首个 `fin`。
- `vertex+0x10`：绕该 vertex 的首个 `fin`。

## 4. `EUL_*` 函数逐个解析

### 4.1 `EUL_create_solid`

执行：

```c
body   = EUL_g_create_body_region(partition);
region = body->first_region;
EUL_g_create_region_shells_face(region);
EUL_g_set_region_type(region, true, false, false, 4);
MOD_set_body_type(body, 1);
return body;
```

`EUL_g_create_body_region`：

- 分配 type `0x0c` 的 body。
- 分配 type `0x13` 的 region。
- `EUL__init_body` 从全局容差状态初始化 body。
- `body+0x100 = region`。
- 若传入 partition 为 0，则调用 `DS_roll_data()` 取默认值。
- 调用 `MOD_attach_to_partition`，建立 body 与 partition 的关系。

`EUL_g_create_region_shells_face`：

- 分配两个 shell 节点。
- 分配一个新 region。
- 分配一个种子 face。
- 将该 face 接到两个 shell 的两侧。
- 把首个 shell 接到 region 的 shell 链。
- 该阶段尚无 loop、edge、fin、vertex。

`EUL_g_set_region_type` 中，第二个参数非零时把 `region+0x38` 设为 `'S'`，否则设为 `'V'`。本调用传入真值，所以这里建立的是 solid region。

拓扑增量：

- body `+1`
- region `+1`
- shell 节点 `+2`
- seed face `+1`

### 4.2 `EUL_add_ring_face(face)`

输入是种子 face，输出是新建边的一侧 `fin`。

函数分配：

- edge `+1`
- fin `+2`
- loop `+2`
- face `+1`

关键连接：

1. 新 edge 的径向环有两枚 `fin`，符号分别为 `'+'`、`'-'`。
2. 两个新 `fin` 分别属于两个新 loop。
3. 第一个 loop 插入原 face 的 loop 链，`loop+0x18 = 原 face`。
4. 第二个 loop 属于新分配的 face，`new_face+0x58 = second_loop`。
5. 新 face 与原 face 共享两个 shell 侧链；函数把两枚 `fin`/loop 分别挂到对应的 shell。
6. 返回 `'+'` 侧 `fin`，块体构造后续所有操作都从它展开。

拓扑增量：`E+1, Fin+2, Loop+2, Face+1`。

### 4.3 `EUL_split_ring(fin)`

反编译器把该函数显示成“无参数、void”，这是函数原型缺失造成的显示问题。实际汇编为：

```asm
0136f50c  ldr x0,[x0,#0x38]     ; x0 = fin->edge
0136f510  b   0x0138cf90        ; tail-call EUL_g_split_ring(edge)
```

调用方随后直接使用 `x0`，因此真实接口应理解为：

```c
vertex = EUL_split_ring(fin);
```

`EUL_g_split_ring(edge)` 的逻辑：

1. 通过 `EDGE_body(edge)` 找所属 body。
2. 分配一个新 vertex。
3. 用 `EUL__z_prepend_vertex` 把新顶点插入 body 顶点链。
4. 遍历该 edge 的径向 `fin` 环，把环上 `fin+0x28` 的顶点引用改为新 vertex。
5. 改写 vertex 环连接，使该边从旧顶点环拆出。
6. 调用 `MOD_set_vertex_limit`、`MOD_create_logger`、日志切换函数。
7. 返回新 vertex。

拓扑增量：`V+1`；edge、face、loop、fin 数不变。

### 4.4 `EUL_split_edge(fin)`

输入是某个 `fin`。包装层：

1. 从 `fin+0x38` 取原 edge。
2. 根据 `fin+0x60` 是否为 `'+'` 选择拆分方向。
3. 调用 `EUL_g_split_edge(edge, direction)`。
4. 若版本开关和 `QTP_edge_is_polygonal` 成立，调用 `MDU_edge_inherit_geometry` 继承分段曲线几何。
5. 从新 edge 的径向 `fin` 环选择与方向一致的 `fin` 并返回。

`EUL_g_split_edge(edge, direction)` 的核心步骤：

1. 根据方向选择原边某一侧的 `fin`，取得旧顶点。
2. 分配一个新 vertex。
3. 分配一条新 edge。
4. 将新顶点、新边分别头插 body 的 vertex/edge 链。
5. 遍历原 edge 的全部径向 `fin`：
   - 为每条原 `fin` 在新 edge 上分配对应 `fin`；
   - 复制 loop 引用和 `'+'`/`'-'` 符号；
   - 重建新 edge 的径向环。
6. 调用 `EUL__unhook_edge`，把原 edge 指定方向的 `fin` 从旧顶点环摘除。
7. 调用四次 `EUL__hookup_edge`：
   - 原 edge 的一侧接旧顶点；
   - 原 edge 的另一侧接新顶点；
   - 新 edge 的两侧分别接旧顶点和新顶点。
8. 更新 logger 和 vertex tolerance。
9. 返回新 edge。

`EUL__unhook_edge` / `EUL__hookup_edge` 只处理给定方向的一串径向 `fin`。它们通过 `fin+0x50` 维护绕顶点环，因此拆边后仍保持流形顶点环。

拓扑增量：

- `V+1`
- `E+1`
- `Fin+deg(edge)`；普通流形边 `deg=2`，即 `Fin+2`

### 4.5 `EUL_add_edge_vertex(fin)`

输入一个 `fin`，输出新建 vertex。

它总是分配：

- vertex `+1`
- edge `+1`

然后分两种情况：

- 若输入 `fin->edge == NULL`：只分配一个新 `fin`，用于无边的退化/初始状态。
- 若输入 `fin` 已有 edge：分配两枚新 `fin`，保持边两侧配对。

正常分支中：

1. 新 edge 连接“新 vertex”和输入 `fin` 原来的 vertex。
2. 新 `fin` 插入输入 `fin` 所在 loop 的邻接链。
3. 另一侧 `fin` 接到相邻 loop/face 侧。
4. 两枚新 `fin` 构成新 edge 的径向环。
5. 更新 body/face 对应的 logger。
6. 返回新 vertex。

块体构造中四次调用都走正常双 `fin` 分支。

拓扑增量（正常分支）：

- `V+1`
- `E+1`
- `Fin+2`

### 4.6 `EUL_add_edge_face(fin1, fin2)`

输入两枚 `fin`，用于在两枚 `fin` 对应位置之间创建一条边和一个新面环。它分配：

- edge `+1`
- loop `+1`
- face `+1`
- 通常 fin `+2`；退化分支可能只分配 fin `+1`

函数包含四种情况：

1. `fin1 == fin2 && fin1->edge == NULL`：无边的退化闭合，只分配一个新 `fin`。
2. `fin1 == fin2` 但已有 edge：在同一 `fin` 的现有边周围建立两枚新 `fin`。
3. `fin1 != fin2` 且两 `fin` 的 vertex 不同：新 edge 连接两个不同顶点。
4. `fin1 != fin2` 但 vertex 相同：在当前顶点闭合 loop。

正常分支的主要动作：

1. 取 `fin1+0x28` 和 `fin2+0x28` 的两个顶点。
2. 分配新 edge 和两侧新 `fin`。
3. 把新 `fin` 分别插入 `fin1`、`fin2` 所在 loop 的邻接链。
4. 新 edge 的径向环连接两枚新 `fin`。
5. 分配新 loop，将它接到一枚新 `fin`。
6. 分配新 face，把新 loop 放入该 face 的 loop 链。
7. 更新 face 两侧 shell 链。
8. 调用 `EUL__z_prepend_edge` 把新 edge 加入 body。
9. 重写相关 `fin+0x50` 顶点环，并更新 logger/shell 标记。
10. 返回其中一枚新 `fin`；调用方可从返回值的 `fin+0x30` 取得另一枚新 `fin`。

块体中四次调用形成连续的边闭合过程，因此最后一次可以接回起始顶点/边环。

拓扑增量（正常分支）：`E+1, Fin+2, Loop+1, Face+1`。

## 5. 块体构造中的增量核对

### 初始骨架

| 操作 | Body | Region | Vertex | Edge | Face | Loop | Fin |
|---|---:|---:|---:|---:|---:|---:|---:|
| `EUL_create_solid` | +1 | +1 | 0 | 0 | +1 | 0 | 0 |
| `EUL_add_ring_face` | 0 | 0 | 0 | +1 | +1 | +2 | +2 |
| `EUL_split_ring` | 0 | 0 | +1 | 0 | 0 | 0 | 0 |
| `EUL_split_edge` ×3 | 0 | 0 | +3 | +3 | 0 | 0 | +6 |
| `EUL_add_edge_vertex` ×4 | 0 | 0 | +4 | +4 | 0 | 0 | +8 |
| `EUL_add_edge_face` ×4 | 0 | 0 | 0 | +4 | +4 | +4 | +8 |
| **合计** | **1** | **1** | **8** | **12** | **6** | **6** | **24** |

其中 `EUL_split_edge` 和 `EUL_add_edge_face` 按普通流形分支计算。

## 6. 与欧拉公式的关系

最终核心拓扑满足：

```text
V - E + F = 8 - 12 + 6 = 2
```

这是单连通闭合块体的 Euler-Poincare 值。`loop` 和 `fin` 属于 B-Rep 面边界编码：

```text
6 faces × 4 fin/loop = 24 fins
12 edges × 2 fin/edge = 24 fins
```

两套计数一致，说明 `EUL_add_edge_vertex` 正常分支必须生成两枚 `fin`，而 `EUL_add_edge_face` 也必须生成两枚新 `fin`。

## 7. 调试与版本兼容代码

这些函数中同时夹杂大量与几何逻辑无关的 Parasolid 内部维护：

- `MOD_create_logger`
- `MOD_split_logger`
- `MOD_change_logger`
- `MOD_log_edge_change`
- `MOD_set_vertex_limit`
- `EUL__mark_originator`
- `DS__log`
- `DS_alloc_node` 返回前的类型/allocator 检查

它们服务于事务回滚、建模历史、调试和内存管理。阅读拓扑逻辑时可以先把这些调用过滤掉。

`EUL_split_edge` 还包含版本门控：

```text
VER_301_pid61546()
QTP_edge_is_polygonal()
MDU_edge_inherit_geometry()
```

它用于在与旧版本兼容的情况下，把多段线/多边形曲线几何继承给拆出的另一条边。

## 8. 反编译证据与注意事项

原始输出位于：

- `analysis/raw/create_solid_block_decomp.c`
- `analysis/raw/pri_create_solid_block_decomp.c`
- `analysis/raw/block_eul_decomp.c`
- `analysis/raw/block_eul_helpers.c`
- `analysis/raw/pri_eul_callsites.asm`
- `analysis/raw/split_ring_callsite.asm`
- `analysis/raw/create_solid_callsites.asm`

注意：

1. Ghidra 工程中大量函数没有完整原型，因此反编译参数名、返回类型可能是 `undefined`。
2. `EUL_split_ring` 的反编译显示为无参数 `void`，但汇编和调用点都证明它实际接收 `fin`、返回新 `vertex`。
3. `MAK_point`、`MAK_line`、`MAK_plane` 的参数显示也不完整，应以计算过程为准。
4. `*(byte *)(ptr - 0x28)` 分支是 DS 节点的类型/合法性检查，不是块体算法本身。
5. 以上字段名和实体名是根据分配类型码、函数名、指针图以及最终拓扑数量联合恢复的；地址和调用关系来自当前 `libpskernel.so`。
