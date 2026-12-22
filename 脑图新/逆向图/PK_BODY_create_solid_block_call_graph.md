# `PK_BODY_create_solid_block` 详细调用图

## 图例

- 矩形：实际函数。
- 圆角矩形/普通标签节点：算法阶段或内存操作。
- `@0x...`：当前 `libpskernel.so` 内的地址。
- `EUL_*`：实际改变 B-Rep 拓扑的欧拉操作。
- `EUL_g_*`：EUL 通用底层实现。
- `MOD_*`、`DS_*`、`PKU_*`：事务、日志、内存、错误和公共 API 基础设施。

---

## 1. 公共 API 总调用图

```mermaid
flowchart TD
    PK["PK_BODY_create_solid_block<br/>@0x003c124c"]
    INIT["初始化线程上下文、函数元数据、错误栈"]
    ENTRY["PKU_normal_entry_actions<br/>@0x021ea924"]
    CHECK["PKU_initial_checks<br/>@0x021d8dc4"]
    VALID["参数验证<br/>NaN 检查<br/>PKU_check_AXIS2_sf_array0<br/>最小线性尺寸检查"]
    DEFER["PKU_defer_error<br/>@0x021e9218"]
    RAISE["PKU_raise_error_fn<br/>@0x021e8e0c"]
    RECOVER["setjmp / PKU_error_recover<br/>@0x021e8308"]
    BEGIN["PKU_protect_begin_actions<br/>@0x021eb528"]
    PRI["PRI_create_solid_block<br/>@0x02214f68"]
    TAG["DS_tag_of_node<br/>@0x00705c68"]
    OUT["写入输出 body tag"]
    END["PKU_protect_end_actions<br/>@0x021eb5ec"]
    FREE["ERR_free_mark / 清理错误栈"]
    EXIT["PKU_normal_exit_actions<br/>@0x021eb0b0"]
    RET["返回 PK_ERROR_code_t"]

    PK --> INIT
    INIT --> ENTRY
    ENTRY --> CHECK
    CHECK --> VALID
    VALID -->|"通过"| BEGIN
    VALID -->|"NaN 参数"| DEFER
    VALID -->|"检查不通过"| RAISE
    DEFER --> RECOVER
    RAISE --> RECOVER
    BEGIN --> PRI
    PRI -->|"body 节点"| TAG
    PRI -->|"NULL"| RAISE
    TAG --> OUT
    OUT --> END
    END --> FREE
    FREE --> EXIT
    EXIT --> RET
    RECOVER --> RET

    PK -.-> JOURNAL["journal / debug / watch 记录"]
    PK -.-> VERSION["DS_validate_versioning<br/>DS_session_switch_is_set"]
```

### 这一层的实现重点

`PK_BODY_create_solid_block` 不创建任何拓扑节点。它负责：

1. 建立线程、错误栈和 PK 调用上下文。
2. 验证尺寸、轴系参数和最小容差。
3. 建立 `setjmp` 错误恢复点和事务保护。
4. 调用 `PRI_create_solid_block`。
5. 把返回的内部 body 节点转换成外部 tag。
6. 退出事务、清理错误栈并返回 PK 错误码。

---

## 2. `PRI_create_solid_block` 与 EUL 主构造链

```mermaid
flowchart TD
    PRI["PRI_create_solid_block<br/>@0x02214f68"]

    CS["EUL_create_solid<br/>@0x01361994"]
    ARF["EUL_add_ring_face<br/>@0x013735d0"]
    SR["EUL_split_ring<br/>@0x0136f50c"]
    SE1["EUL_split_edge<br/>@0x0136f464"]
    SE2["EUL_split_edge<br/>#2"]
    SE3["EUL_split_edge<br/>#3"]
    AEV1["EUL_add_edge_vertex #1"]
    AEV2["EUL_add_edge_vertex #2"]
    AEV3["EUL_add_edge_vertex #3"]
    AEV4["EUL_add_edge_vertex #4"]
    AEF1["EUL_add_edge_face #1"]
    AEF2["EUL_add_edge_face #2"]
    AEF3["EUL_add_edge_face #3"]
    AEF4["EUL_add_edge_face #4"]

    INIT["最小骨架<br/>body + region + 两个 shell 侧节点 + seed face"]
    QUAD["单边种子环扩展成四段边环"]
    BOT["4 个底环顶点"]
    TOP["4 个新顶点和 4 条连接边"]
    CLOSE["4 条闭合边 + 4 个新 face/loop"]
    GEO["几何附加<br/>6 plane + 12 line + 8 point"]
    FINAL["最终块体<br/>V=8, E=12, F=6, L=6, Fin=24"]

    PRI --> CS
    CS --> INIT
    INIT --> ARF
    ARF -->|"返回 fin0"| SR
    ARF -->|"fin0"| SE1
    ARF -->|"fin0"| SE2
    ARF -->|"fin0"| SE3
    SR -->|"返回 vertex0"| BOT
    SE1 --> QUAD
    SE2 --> QUAD
    SE3 --> QUAD
    QUAD --> BOT

    BOT -->|"fin1"| AEV1
    BOT -->|"fin0"| AEV2
    BOT -->|"fin3"| AEV3
    BOT -->|"fin2"| AEV4
    AEV1 --> TOP
    AEV2 --> TOP
    AEV3 --> TOP
    AEV4 --> TOP

    TOP -->|"top1.first_fin, top0.first_fin"| AEF1
    AEF1 -->|"返回 finA；finA+0x30 是另一侧"| AEF2
    AEF2 -->|"返回 finB；finB+0x30"| AEF3
    AEF3 -->|"返回 finC；finC+0x30"| AEF4
    AEF4 --> CLOSE
    CLOSE --> GEO
    GEO --> FINAL
```

### 构造顺序为什么这样安排

1. `EUL_add_ring_face` 必须先把一个零环面的种子面变成一条有两侧 `fin` 的边。
2. `EUL_split_ring` 在这条边上创建第一个顶点。
3. 对同一个 `fin0` 连续拆边三次，把一条边变成四段边；`split_ring` 创建的第一顶点加上三次拆边产生的三个顶点，组成四个底环顶点。
4. 四次 `EUL_add_edge_vertex` 从底环四个位置各引出一个新顶点和一条边，得到四个顶顶点及四条纵向/连接边。
5. 四次 `EUL_add_edge_face` 依次连接顶顶点并闭合四个面；每次使用上次返回 `fin` 的 `fin+0x30` 作为下一次另一侧连接点。
6. 拓扑闭合后再创建 plane、line、point 几何并附着到 face、edge、vertex。

---

## 3. 每个 EUL 操作的内部展开

```mermaid
flowchart LR
    subgraph CS["EUL_create_solid"]
        CS0["入口 partition"] --> CS1["EUL_g_create_body_region"]
        CS1 --> CS1A["DS_alloc_node 0x0c: body"]
        CS1 --> CS1B["DS_alloc_node 0x13: region"]
        CS1 --> CS1C["EUL__init_body<br/>body+0x100 = region"]
        CS1 --> CS1D["DS_roll_data / MOD_attach_to_partition"]

        CS0 --> CS2["EUL_g_create_region_shells_face"]
        CS2 --> CS2A["分配两个 0x0d shell"]
        CS2 --> CS2B["分配一个 0x0e seed face"]
        CS2A --> CS2C["face+0x60 / face+0xb8<br/>连接 shell 两侧"]

        CS0 --> CS3["EUL_g_set_region_type<br/>region 类型 = S"]
        CS0 --> CS4["MOD_set_body_type(body, 1)"]
    end

    subgraph ARF["EUL_add_ring_face"]
        A0["输入 seed face"] --> A1["分配 edge 0x10"]
        A0 --> A2["分配 fin 0x11 ×2"]
        A0 --> A3["分配 loop 0x0f ×2"]
        A0 --> A4["分配 face 0x0e"]
        A2 --> A5["'+' fin 与 '-' fin<br/>组成 edge 径向环"]
        A3 --> A6["loop+0x10 指向 fin<br/>loop+0x18 指向所属 face"]
        A4 --> A7["新 loop 接入新 face"]
        A5 --> A8["两枚 fin 分别接入两侧 shell"]
        A7 --> A9["返回 '+' 侧 fin"]
    end

    subgraph SR["EUL_split_ring"]
        S0["输入 fin"] --> S1["fin+0x38 取 edge<br/>尾调用 EUL_g_split_ring"]
        S1 --> S2["分配 vertex 0x12"]
        S2 --> S3["vertex+0x10 = edge->first_fin"]
        S3 --> S4["EUL__z_prepend_vertex<br/>插入 body+0x110"]
        S4 --> S5["遍历 edge 的径向 fin 环"]
        S5 --> S6["每个 fin+0x28 = new vertex"]
        S6 --> S7["first_fin+0x50 = first_fin->radial_next"]
        S7 --> S8["logger/tolerance 更新"]
        S8 --> S9["返回 new vertex"]
    end

    subgraph SE["EUL_split_edge"]
        E0["输入 fin"] --> E1["fin+0x38 取 edge<br/>fin+0x60 决定方向和返回侧"]
        E1 --> E2["EUL_g_split_edge"]
        E2 --> E3["分配 vertex + edge"]
        E3 --> E4["新顶点/新边插入 body 链"]
        E4 --> E5["为原 edge 的每个径向 fin<br/>克隆一个 new edge fin"]
        E5 --> E6["EUL__unhook_edge<br/>旧顶点环摘除"]
        E6 --> E7["EUL__hookup_edge ×4<br/>旧/新 edge 与旧/新 vertex 重连"]
        E7 --> E8["可选 MDU_edge_inherit_geometry"]
        E8 --> E9["返回与输入方向一致的新 fin"]
    end

    subgraph AEV["EUL_add_edge_vertex"]
        V0["输入 fin"] --> V1["读取 loop、vertex、edge"]
        V1 --> V2["分配 vertex + edge"]
        V2 --> V3{"fin->edge 是否为空"}
        V3 -->|"空"| V4["分配 1 枚 fin<br/>退化分支"]
        V3 -->|"非空"| V5["分配 2 枚 fin"]
        V5 --> V6["新 edge 连接新 vertex<br/>与输入 fin 原 vertex"]
        V6 --> V7["新 fin 插入 loop 邻接链"]
        V7 --> V8["建立新 edge 两侧径向 fin"]
        V8 --> V9["返回 new vertex"]
    end

    subgraph AEF["EUL_add_edge_face"]
        F0["输入 fin1, fin2"] --> F1["读取 loop、vertex"]
        F1 --> F2["分配 edge + loop + face<br/>通常分配 2 枚 fin"]
        F2 --> F3{"fin1/fin2 关系"}
        F3 -->|"同一 fin 且无边"| F4["退化闭合<br/>只分配 1 枚 fin"]
        F3 -->|"同一 fin 已有边"| F5["在现有边周围建立两枚 fin"]
        F3 -->|"不同 fin、不同 vertex"| F6["新 edge 连接两个不同顶点"]
        F3 -->|"不同 fin、相同 vertex"| F7["在同一顶点闭合 loop"]
        F6 --> F8["新 fin 插入两个原 loop"]
        F8 --> F9["新 loop 属于新 face"]
        F9 --> F10["更新 shell 链和 vertex ring"]
        F10 --> F11["返回一枚新 fin<br/>fin+0x30 为另一侧"]
    end
```

---

## 4. 拓扑实体和字段关系图

```mermaid
flowchart LR
    BODY["body<br/>0x0c<br/>+0x100 region<br/>+0x108 edge head<br/>+0x110 vertex head"]
    REGION["region<br/>0x13<br/>+0x28 shell head"]
    SHELL["shell<br/>0x0d<br/>+0x20/+0x40 face 侧链"]
    FACE["face<br/>0x0e<br/>+0x58 loop head<br/>+0x60/+0xb8 shell 两侧"]
    LOOP["loop<br/>0x0f<br/>+0x10 first fin<br/>+0x18 face<br/>+0x20 next loop"]
    FIN["fin<br/>0x11<br/>+0x10 loop<br/>+0x28 vertex<br/>+0x30 绕 edge 下一 fin<br/>+0x38 edge<br/>+0x50 绕 vertex 下一 fin<br/>+0x60 '+'/'-'"]
    EDGE["edge<br/>0x10<br/>+0x50 first radial fin"]
    VERTEX["vertex<br/>0x12<br/>+0x10 first vertex-ring fin"]

    BODY -->|"+0x100"| REGION
    REGION -->|"+0x28"| SHELL
    SHELL -->|"face 侧链"| FACE
    FACE -->|"+0x58"| LOOP
    LOOP -->|"+0x10"| FIN
    FIN -->|"+0x10 所属"| LOOP
    FIN -->|"+0x38 所属"| EDGE
    EDGE -->|"+0x50 径向首 fin"| FIN
    FIN -->|"+0x28 对应"| VERTEX
    VERTEX -->|"+0x10 顶点环首 fin"| FIN
    FIN -->|"+0x30 绕 edge"| FIN
    FIN -->|"+0x50 绕 vertex"| FIN
```

这里有两套不同的 `fin` 链：

1. `fin+0x30`：绕 edge 的径向环。把同一几何边上、不同面侧的 `fin` 串起来。
2. `fin+0x50`：绕 vertex 的顶点环。把同一顶点周围不同边的 `fin` 按拓扑顺序串起来。

`EUL_split_edge` 同时重建这两套关系，因此比单纯“多一个点”复杂得多。

---

## 5. 关键函数逐项说明

| 函数 | 地址 | 作用 | 内部怎么实现 |
|---|---:|---|---|
| `PK_BODY_create_solid_block` | `0x003c124c` | 公共 API | 初始化上下文、参数检查、事务保护、调用 `PRI_create_solid_block`、转换并输出 tag、清理错误栈 |
| `PRI_create_solid_block` | `0x02214f68` | 块体内部构造器 | 建立 initial solid；执行全部 EUL 操作；计算 8 个角点；创建并附着 6 plane、12 line、8 point |
| `EUL_create_solid` | `0x01361994` | 创建 solid 的最小骨架 | 依次调用 `EUL_g_create_body_region`、`EUL_g_create_region_shells_face`、`EUL_g_set_region_type`、`MOD_set_body_type` |
| `EUL_g_create_body_region` | `0x013759b0` | 分配 body 和 region | `DS_alloc_node(0x0c)`、`DS_alloc_node(0x13)`、`EUL__init_body`、`body+0x100=region` |
| `EUL_g_create_region_shells_face` | `0x01378a08` | 分配两个 shell 和 seed face | 分配 `0x0d×2`、`0x13`、`0x0e`；连接 face 两侧 shell，再把 shell 接入 region |
| `EUL_g_set_region_type` | `0x01378dd8` | 设置 region 类型 | 第二参数为真时把 `region+0x38` 设为 `'S'`，否则设为 `'V'`；必要时更新 logger |
| `EUL_add_ring_face` | `0x013735d0` | 创建初始双面边环 | 分配 1 edge、2 fin、2 loop、1 face；分别连接两个 loop/face、两侧 shell，返回 `'+'` 侧 `fin` |
| `EUL_split_ring` | `0x0136f50c` | 顶点环拆分包装 | 取 `fin+0x38` 的 edge，尾调用 `EUL_g_split_ring(edge)` 并返回新 vertex |
| `EUL_g_split_ring` | `0x0138cf90` | 创建新顶点并重挂径向 fin | 分配 vertex；`vertex+0x10=edge->first_fin`；插入 body vertex 链；把径向环全部 `fin+0x28` 改到新 vertex；设 `first_fin+0x50=radial_next` |
| `EUL_split_edge` | `0x0136f464` | 拆边包装 | 读取 `fin->edge` 和 `fin+0x60` 方向；调用 `EUL_g_split_edge`；可选继承曲线几何；返回新 edge 上方向匹配的 fin |
| `EUL_g_split_edge` | `0x0138d184` | 边和径向环的实际拆分 | 分配新 vertex、新 edge；为新 edge 克隆原径向环的每个 fin；调用 `EUL__unhook_edge`/`EUL__hookup_edge` 重建顶点环 |
| `EUL__unhook_edge` | `0x013a6574` | 从旧 vertex ring 摘除边侧 fin | 根据 edge 和方向找径向头 fin，在 vertex ring 中找到并移除；把匹配侧的 `fin+0x28` 清为 0 |
| `EUL__hookup_edge` | `0x013a6728` | 把边侧 fin 接入 vertex ring | 根据方向选径向 fin；将 `fin+0x50` 指向原 vertex 首 fin；更新 `vertex+0x10`；给匹配径向 fin 设置 vertex 指针 |
| `EUL_add_edge_vertex` | `0x0136f518` | 从已有 fin 增加一个顶点和连接边 | 分配新 vertex、edge；正常分支分配 2 fin；使新 edge 连接新旧顶点；插入 loop/radial/vertex 链；返回新 vertex |
| `EUL_add_edge_face` | `0x01372184` | 在两枚 fin 之间建边、loop、face | 按四类 fin/vertex 关系分支；分配 edge、新 fin、loop、face；连接 loop、local face、shell、vertex ring；返回一枚新 fin |
| `EUL__z_prepend_edge` | `0x013a7028` | 新 edge 头插 body 链 | 更新 `edge+0x60`、`edge+0x58`、`edge+0x80=body`、`body+0x108=edge` |
| `EUL__z_prepend_vertex` | `0x013a71d4` | 新 vertex 头插 body 链 | 更新 `vertex+0x20`、`vertex+0x18`、`vertex+0x38=body`、`body+0x110=vertex` |
| `EUL__z_insert_edge_after` | `0x013a70ec` | 把新 edge 插入指定 edge 后 | 维护 body edge 双向链；用于原 edge 已有环结构时 |
| `EUL__mark_originator` | `0x013a4830` | 记录新实体来源 | 将新节点与拆分前的 originator 节点建立历史关系 |

---

## 6. 基础设施函数分组

### 公共 API 与错误

| 函数 | 作用 |
|---|---|
| `PKU_normal_entry_actions` | 初始化正常调用入口状态 |
| `PKU_initial_checks` | 执行 checking/journaling 模式下的初始检查 |
| `PKU_check_AXIS2_sf_array0` | 检查可选 AXIS2 参数 |
| `PKU_defer_error` | 记录延迟错误，随后统一恢复 |
| `PKU_raise_error_fn` | 抛出 PK 错误 |
| `PKU_error_recover` | 从 `setjmp` 恢复并整理错误状态 |
| `PKU_protect_begin_actions` / `PKU_protect_end_actions` | 建立和结束受保护事务动作 |
| `PKU_normal_exit_actions` | 正常退出清理 |

### 内存和拓扑节点

| 函数 | 作用 |
|---|---|
| `DS_alloc_node` | 分配带类型码的 DS 拓扑/几何节点 |
| `DS_tag_of_node` | 内部节点转外部 tag |
| `DS_roll_data` | 获取默认 roll/model 数据 |
| `DS_free_any_ephemeral` | 清除 shell/face 链中的临时标记 |
| `DS_find_ephemeral` / `DS_alloc_ephemeral` | 查找或分配临时拓扑缓存 |

### 几何

| 函数 | 作用 |
|---|---|
| `MAK_point` | 创建 point 几何 |
| `MAK_line` | 创建直线/边曲线几何 |
| `MAK_plane` | 创建平面几何 |
| `MOD_attach_geometry` | 将几何对象挂到 vertex、edge 或 face |

### 日志和事务

| 函数 | 作用 |
|---|---|
| `MOD_create_logger` | 为新节点创建建模历史记录 |
| `MOD_split_logger` | 记录一次拆分操作 |
| `MOD_change_logger` | 把一个节点关联到指定 logger/动作 |
| `MOD_log_edge_change` | 记录 edge 变化 |
| `MOD_set_vertex_limit` | 设置新顶点的线性公差/limit 状态 |

这些函数不改变块体拓扑；但它们遍布 EUL 代码，阅读时要按语义过滤。

---

## 7. 整套构造的数量闭包

| 函数 | Body | Region | Vertex | Edge | Face | Loop | Fin |
|---|---:|---:|---:|---:|---:|---:|---:|
| `EUL_create_solid` | +1 | +1 | 0 | 0 | +1 | 0 | 0 |
| `EUL_add_ring_face` | 0 | 0 | 0 | +1 | +1 | +2 | +2 |
| `EUL_split_ring` | 0 | 0 | +1 | 0 | 0 | 0 | 0 |
| `EUL_split_edge ×3` | 0 | 0 | +3 | +3 | 0 | 0 | +6 |
| `EUL_add_edge_vertex ×4` | 0 | 0 | +4 | +4 | 0 | 0 | +8 |
| `EUL_add_edge_face ×4` | 0 | 0 | 0 | +4 | +4 | +4 | +8 |
| **总计** | **1** | **1** | **8** | **12** | **6** | **6** | **24** |

最终块体满足：

```text
V - E + F = 8 - 12 + 6 = 2
12 edges × 2 fins/edge = 24 fins
6 faces × 4 fins/loop = 24 fins
```
