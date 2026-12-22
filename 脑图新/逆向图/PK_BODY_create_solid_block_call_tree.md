# `PK_BODY_create_solid_block` 纯文本调用树与逐步拆解

## 一、总调用树

```text
PK_BODY_create_solid_block
│
├─ [A] 公共 API 包装
│  ├─ PKU_normal_entry_actions
│  ├─ PKU_initial_checks
│  ├─ 参数检查
│  │  ├─ NAN(size1 / size2 / size3)
│  │  ├─ PKU_check_AXIS2_sf_array0
│  │  └─ RES_linear_g 最小尺寸检查
│  ├─ PKU_protect_begin_actions
│  ├─ PRI_create_solid_block
│  ├─ DS_tag_of_node
│  ├─ PKU_protect_end_actions
│  ├─ PKU_normal_exit_actions
│  └─ 错误路径
│     ├─ PKU_defer_error
│     ├─ PKU_raise_error_fn
│     └─ PKU_error_recover
│
└─ [B] PRI_create_solid_block
   │
   ├─ [B1] 创建最小 solid 骨架
   │  ├─ EUL_create_solid
   │  │  ├─ EUL_g_create_body_region
   │  │  │  ├─ DS_alloc_node(0x0c)       -> body
   │  │  │  ├─ DS_alloc_node(0x13)       -> region
   │  │  │  ├─ EUL__init_body
   │  │  │  └─ MOD_attach_to_partition
   │  │  │
   │  │  ├─ EUL_g_create_region_shells_face
   │  │  │  ├─ DS_alloc_node(0x0d) ×2    -> 两个 shell 侧节点
   │  │  │  ├─ DS_alloc_node(0x13)       -> region
   │  │  │  └─ DS_alloc_node(0x0e)       -> seed face
   │  │  │
   │  │  ├─ EUL_g_set_region_type        -> region 类型 'S'
   │  │  └─ MOD_set_body_type(body, 1)
   │  │
   │  ├─ EUL_add_ring_face(seed face)
   │  │  ├─ DS_alloc_node(0x10)          -> edge
   │  │  ├─ DS_alloc_node(0x11) ×2       -> fin '+' / fin '-'
   │  │  ├─ DS_alloc_node(0x0f) ×2       -> 两个 loop
   │  │  ├─ DS_alloc_node(0x0e)          -> 相对 face
   │  │  ├─ EUL__z_prepend_edge
   │  │  └─ 连接 face / loop / fin / shell
   │  │
   │  ├─ EUL_split_ring(fin0)
   │  │  └─ 尾调用 EUL_g_split_ring(fin0->edge)
   │  │     ├─ 分配 vertex
   │  │     ├─ EUL__z_prepend_vertex
   │  │     ├─ 径向 fin 的 vertex 全部改到新顶点
   │  │     └─ 改写 first_fin->vertex_next
   │  │
   │  ├─ EUL_split_edge(fin0) ×3
   │  │  └─ EUL_g_split_edge(edge, direction)
   │  │     ├─ 分配新 vertex、新 edge
   │  │     ├─ 为原径向 fin 环克隆 fin
   │  │     ├─ EUL__unhook_edge
   │  │     └─ EUL__hookup_edge ×4
   │  │
   │  ├─ EUL_add_edge_vertex(fin) ×4
   │  │  ├─ 分配 vertex + edge
   │  │  ├─ 普通边分支分配 fin ×2
   │  │  ├─ 新 edge 连接新/旧 vertex
   │  │  └─ 插入 loop、radial、vertex 环
   │  │
   │  ├─ EUL_add_edge_face(fin1, fin2) ×4
   │  │  ├─ 分配 edge、fin、loop、face
   │  │  ├─ 用新 edge 连接两个 fin 的 vertex
   │  │  ├─ 新 loop 属于新 face
   │  │  └─ 返回一枚新 fin；另一侧在 returned_fin+0x30
   │  │
   │  └─ [B2] 创建并附着几何
   │     ├─ MAK_plane ×6  -> MOD_attach_geometry(face)
   │     ├─ MAK_line ×12  -> MOD_attach_geometry(edge)
   │     └─ MAK_point ×8  -> MOD_attach_geometry(vertex)
   │
   └─ 返回 body 节点
```

---

## 二、一次运行时的准确执行顺序

下面不是抽象调用关系，而是 `PRI_create_solid_block` 当前的执行顺序。

```text
01  body = EUL_create_solid(0)

02  fin0 = EUL_add_ring_face(seed_face)

03  vertex0 = EUL_split_ring(fin0)

04  fin1 = EUL_split_edge(fin0)
05  fin2 = EUL_split_edge(fin0)
06  fin3 = EUL_split_edge(fin0)

07  top0 = EUL_add_edge_vertex(fin1)
08  top1 = EUL_add_edge_vertex(fin0)
09  top2 = EUL_add_edge_vertex(fin3)
10  top3 = EUL_add_edge_vertex(fin2)

11  f0 = EUL_add_edge_face(
        top1->first_fin,
        top0->first_fin
    )

12  f1 = EUL_add_edge_face(
        top2->first_fin,
        f0->radial_next
    )

13  f2 = EUL_add_edge_face(
        top3->first_fin,
        f1->radial_next
    )

14  f3 = EUL_add_edge_face(
        top0->first_fin,
        f2->radial_next
    )

15  附着 6 个平面、12 条线、8 个点
16  返回 body
```

其中：

- `vertex->first_fin` 对应 `vertex+0x10`
- `fin->radial_next` 对应 `fin+0x30`

---

## 三、每一步之后的拓扑数量

| 阶段 | 操作 | V | E | F | Loop | Fin |
|---|---|---:|---:|---:|---:|---:|
| 0 | `EUL_create_solid` | 0 | 0 | 1 | 0 | 0 |
| 1 | `EUL_add_ring_face` | 0 | 1 | 2 | 2 | 2 |
| 2 | `EUL_split_ring` | 1 | 1 | 2 | 2 | 2 |
| 3 | `EUL_split_edge ×3` | 4 | 4 | 2 | 2 | 8 |
| 4 | `EUL_add_edge_vertex ×4` | 8 | 8 | 2 | 2 | 16 |
| 5 | `EUL_add_edge_face ×4` | 8 | 12 | 6 | 6 | 24 |

最终结果：

```text
V - E + F = 8 - 12 + 6 = 2
12 条边 × 2 枚 fin/边 = 24
6 个面 × 4 枚 fin/loop = 24
```

---

## 四、函数卡片

### 卡片 1：`PK_BODY_create_solid_block`

```text
输入:
  三个尺寸参数
  可选 AXIS2
  输出 tag 指针

处理:
  1. 建立线程/错误栈/函数上下文
  2. 做 NAN、AXIS2、最小尺寸检查
  3. 建立事务保护
  4. 调用 PRI_create_solid_block
  5. 把 body 节点转换成 tag
  6. 写输出参数
  7. 清理错误栈和事务状态

输出:
  PK 错误码
  body tag
```

不创建任何拓扑节点。

---

### 卡片 2：`EUL_create_solid`

```text
输入:
  partition，可为 0

输出:
  body 节点

实现:
  body   = EUL_g_create_body_region(partition)
  region = body->region              // body+0x100

  EUL_g_create_region_shells_face(region)
  EUL_g_set_region_type(region, ...) // 设为 'S'
  MOD_set_body_type(body, 1)

  return body
```

结果：body、region、shell 侧节点、一个没有 loop 的 seed face。

---

### 卡片 3：`EUL_add_ring_face`

```text
输入:
  seed face

新分配:
  edge = 1
  fin  = 2
  loop = 2
  face = 1

连接:
  fin0 标为 '+'
  fin1 标为 '-'
  fin0、fin1 共用新 edge，并各自属于一个 loop
  loop0 接入原 face
  loop1 接入新 face
  face 两枚 fin 分别挂到两个 shell 侧链

输出:
  fin0
```

后续所有拆分都从返回的 `fin0` 开始。

---

### 卡片 4：`EUL_split_ring`

包装层：

```c
edge = fin->edge;                  // fin+0x38
return EUL_g_split_ring(edge);
```

实际实现：

```text
first_fin = edge->first_fin        // edge+0x50
body      = EDGE_body(edge)

new_vertex = DS_alloc_node(0x12)
new_vertex->first_fin = first_fin  // new_vertex+0x10

EUL__z_prepend_vertex(new_vertex, body)

对 edge 的每一个径向 fin:
    fin->vertex = new_vertex       // fin+0x28

first_fin->vertex_next = first_fin->radial_next
// first_fin+0x50 = first_fin+0x30

return new_vertex
```

在这个块体调用现场，拆分前初始边的两个 `fin` 都没有顶点，因此这一步实质上是“创建第一个顶点”，还不是拆分一个已闭合的顶点环。

---

### 卡片 5：`EUL_split_edge`

包装层：

```text
edge      = fin->edge
direction = fin->sign == '+'
new_edge  = EUL_g_split_edge(edge, direction)

可能继承多段曲线几何

return new_edge 上方向匹配的 fin
```

`EUL_g_split_edge`：

```text
old_vertex = 按 direction 从径向 fin 取出的旧顶点

新分配:
  new_vertex = 1
  new_edge   = 1

把 new_vertex 头插 body vertex 链
把 new_edge 头插 body edge 链

对原 edge 的每一个径向 fin:
    new_fin = 分配 fin
    复制 old_fin 的 loop 和符号
    new_fin->edge = new_edge
    把 new_fin 接入 new_edge 的径向环

EUL__unhook_edge(old_edge, direction, old_vertex)

EUL__hookup_edge(old_edge, direction, new_vertex)
EUL__hookup_edge(new_edge, direction, old_vertex)
EUL__hookup_edge(new_edge, !direction, new_vertex)

return new_edge
```

它同时修改两类环：

1. 绕 edge 的径向 `fin` 环。
2. 绕 vertex 的顶点 `fin` 环。

---

### 卡片 6：`EUL_add_edge_vertex`

```text
输入:
  fin

新分配:
  new_vertex = 1
  new_edge   = 1
  fin        = 1，若 fin->edge == NULL
  fin        = 2，若 fin->edge != NULL

普通分支:
  old_vertex = fin->vertex

  new_edge 连接 new_vertex 和 old_vertex
  两枚新 fin 构成 new_edge 的径向环
  新 fin 插入原 fin 所在 loop 邻接链
  对应的另一侧 fin 接入相邻 loop/face 侧

输出:
  new_vertex
```

它增加的是：

```text
V + 1
E + 1
Fin + 2
```

不增加 face 和 loop。

---

### 卡片 7：`EUL_add_edge_face`

```text
输入:
  fin1
  fin2

新分配:
  edge = 1
  fin  = 通常 2
  loop = 1
  face = 1

普通分支:
  vertex1 = fin1->vertex
  vertex2 = fin2->vertex

  新 edge 连接 vertex1 和 vertex2
  新 fin1 插入 fin1 所在 loop
  新 fin2 插入 fin2 所在 loop
  新 loop 接到新 face
  更新 shell 侧链
  更新 vertex ring

输出:
  一侧新 fin
```

返回的 `fin+0x30` 是同一新 edge 的另一侧 `fin`，所以块体构造可以把它作为下一次调用的连接点。

---

## 五、节点类型码

```text
0x0c = body
0x0d = shell
0x0e = face
0x0f = loop
0x10 = edge
0x11 = fin
0x12 = vertex
0x13 = region
```

---

## 六、`fin` 的两个“next”不要混淆

```text
fin+0x30 = radial_next
           绕同一条 edge，在相邻 face 侧之间移动

fin+0x50 = vertex_next
           绕同一个 vertex，在相邻 edge 之间移动
```

`EUL_split_edge`、`EUL__unhook_edge`、`EUL__hookup_edge` 主要维护这两套环。

`EUL_split_ring` 同时设置：

```text
fin+0x28 = vertex
first_fin+0x50 = first_fin+0x30
```

所以它不是单纯增加一个顶点，而是把径向 `fin` 的顶点归属和 vertex ring 指针一起重接。
