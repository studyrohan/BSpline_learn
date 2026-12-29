# `PK_BODY_make_lofted_body` 逆向分析与实现

## 1. 范围与证据基线

| 项目 | 值 |
|---|---|
| 目标函数 | `PK_BODY_make_lofted_body` |
| 二进制 | `D:\work\ps\libpskernel.so` |
| SHA-256 | `AFBAF908D17C02E2D73FCAE8FE84E11D21BDCBE9EDA99C2C2F532172B3C1B8D6` |
| Ghidra 工程 | `D:\work\ps\DCPK.gpr` |
| Ghidra program | `/libpskernel.so` |
| 公共函数地址 | `0x003ebe58` |
| 核心控制器地址 | `0x0225f300` |

原始证据：

- [公共函数反编译](../../analysis/raw/pk_body_make_lofted_body_decomp.c)
- [PRI_create_lofted_body 反编译](../../analysis/raw/pk_body_make_lofted_body_pri_core_decomp.c)
- [参数名证据](../../analysis/raw/pk_body_make_lofted_body_argnames.txt)

## 2. 公开接口

```c
PK_ERROR_code_t PK_BODY_make_lofted_body(
    int n_profiles,
    const PK_BODY_t profiles[],
    const PK_VERTEX_t start_vertices[],
    const PK_BODY_make_lofted_body_o_t *options,
    PK_BODY_tracked_loft_r_t *const lofted_body);
```

输入是 profile Body 数组，不是单独曲线数组：

- wire Body 的边链作为开放或封闭 profile；
- sheet Body 的外边界环作为封闭 profile；
- minimum Body 在二进制中表示点 profile。

`start_vertices[i]` 用于指示第 $i$ 个 profile 的起始顶点，从而确定各 profile 的匹配起点和绕行方向。

返回结构：

```text
PK_BODY_tracked_loft_r_t
├── status
│   ├── fault
│   ├── fault_location
│   └── fault_topol
├── body
└── tracking_info
```

成功时 `body` 是新生成的 Body tag，输入 profiles 不会被替换。

## 3. 调用图

```text
PK_BODY_make_lofted_body                           [public wrapper]
├── 校验 profiles / start_vertices / options
├── make_pri_deriv_conditions                      [公开端条件转换为内部端条件]
├── PRI_create_lofted_body                         [核心控制器]
│   ├── PRI__profile_body_types_ok                 [profile Body 类型检查]
│   ├── PRI__get_edge_trains_of_body               [提取 profile 边列]
│   ├── PRI__profiles_compatible                   [检查段数/拓扑兼容]
│   ├── PRI__build_cellular_loft_map               [构造 loft 单元映射]
│   ├── PRI__generate_loft_matches                 [对应点/边匹配]
│   ├── PRI__make_quilt                            [构造放样曲面和面]
│   ├── PRI__close_open_end_profiles               [闭合开放端]
│   ├── PRI__add_caps                              [添加端盖]
│   ├── PRI__solidify_bodies                       [片体封闭为实体]
│   └── PRI__check_bodies                          [最终拓扑/几何检查]
└── PRI_tracked_body_status_value                  [内部结果转换为公开 status]
```

恢复出的关键地址：

| 函数 | 地址 |
|---|---:|
| `PK_BODY_make_lofted_body` | `0x003ebe58` |
| `PRI_create_lofted_body` | `0x0225f300` |
| `PRI_free_loft_options` | `0x022e5e24` |
| `PRI_tracked_body_status_value` | `0x022e7218` |

## 4. 公共选项

`PK_BODY_make_lofted_body_o_t` 中与默认 loft 直接相关的字段：

| 字段 | 默认值 | 含义 |
|---|---|---|
| `o_t_version` | 15 | 当前 options layout |
| `end_conditions` | natural | 两端 natural，非周期 |
| `n_guide_wires` | 0 | 无 guide wire |
| `simplify` | analytic | 允许解析曲面简化和重构 |
| `topology_form` | minimal | 尽量生成最小合法拓扑 |
| `matches` | 自动 | 自动匹配 profile 顶点 |
| `tolerance` | `1e-5` | 几何检查容差 |
| `minimise_tolerance` | false | 不主动压缩容差 |
| `update` | default | 默认更新策略 |
| `deriv_mag` | single | 默认导数幅值 |
| `want_edge_tracking` | false | 默认不要求边级 tracking |
| `profile_smoothness` | exact | profile 保持精确 |
| `create_construction_topol` | false | 不创建辅助构造拓扑 |
| `label_profiles` | false | 不标记 profile |

公共 wrapper 还处理端条件 derivative data、中间 profile derivative data、guide wire、vertex matching mappings、版本兼容和 tracking 映射。

## 5. 核心阶段

### 5.1 Profile 类型和互异性

二进制首先调用 `PRI__profile_body_types_ok`。可接受 sheet、wire、minimum profile 及其合法组合。

同一 Body 不能在一次操作中重复作为两个 profile 使用，除非符合二进制对退化端和内部共享的特定规则。

### 5.2 提取 edge train

`PRI__get_edge_trains_of_body` 把每个 profile Body 展开为按顺序排列的边列。

对 wire profile：

1. 选择 `start_vertices[i]` 指定的顶点；
2. 选择与该顶点相连、尚未使用的边；
3. 沿边走到下一个顶点；
4. 重复，直到回到起点或到达开放链终点。

对 sheet profile：

1. 读取 face 的外环 Loop；
2. 根据 start vertex 旋转 Loop 起点；
3. 按 next fin 顺序提取每条边界边。

### 5.3 Profile 匹配

所有 profile 的边列必须形成对应的纵向 train。核心比较：

- 每条 train 的边数；
- 每条对应边的拓扑类型；
- 开放或封闭状态；
- start vertex 和方向；
- guide，若存在；
- 端条件和 derivative。

默认情况下，每个对应边位置生成一张放样侧面。

### 5.4 生成 loft 曲面

对对应 edge train：

$$
C_0(u),C_1(u),\ldots,C_{N-1}(u)
$$

调用与曲线 loft 相同的几何构造：

- 两次 profile 默认使用 degree-1 ruled surface；
- 三次及以上 profile 默认使用三次 `v` 向插值；
- `v` 参数按相邻 profile 的平均弦长确定；
- natural、clamped 和 periodic 端条件随后加入。

对于两个正方形 wire profile，每个 side train 只有两条曲线：

$$
S_i(u,v)=(1-v)C_{0,i}(u)+vC_{1,i}(u)
$$

对于三个 profile：

$$
S_i(u,v)=
\sum_{j=0}^{4}N_{j,3}(v)H_{i,j}(u)
$$

### 5.5 创建侧面拓扑

每个 side face 的 Loop 包含：

```text
底部 profile 边
下一条 train 上的 lateral 边
顶部 profile 边的反向 Fin
上一条 train 上的 lateral 边
```

矩形的四个侧面共享四条角点 lateral edge，形成闭合侧壁。

### 5.6 端盖

封闭 profile：

- 第一组 profile 形成底盖边界；
- 最后一组 profile 形成顶盖边界；
- 默认 natural 端添加端盖。

开放 profile：

- 不添加端盖；
- 结果保持 sheet Body。

封闭且端盖生成成功时，Region 和 Body 升级为 solid。

## 6. 拓扑升级示例

### 6.1 两个闭合正方形 wire profile

放样前每个 profile：

```text
edges    = 4
vertices = 4
faces    = 0
```

放样结果：

```text
faces    = 6
loops    = 6
edges    = 12
vertices = 8
```

组成：

- 侧面 4 张；
- 底面 1 张；
- 顶面 1 张；
- 底部边 4 条；
- 顶部边 4 条；
- 四条角点 lateral edge。

### 6.2 两个开放两段 wire profile

结果为 sheet：

```text
faces    = 2
loops    = 2
edges    = 7
vertices = 6
```

其中底部边 2 条、顶部边 2 条、三个 profile 顶点位置各生成一条 lateral edge。

## 7. 输出 Body 与输入 Body 的关系

与 `PK_BODY_sweep` 不同，`PK_BODY_make_lofted_body` 创建新的结果 Body：

```text
profiles[]  -> 输入引用，不转换为输出 Body
lofted_body -> 新 Body
```

输出 Body 自己包含 Region、Shell、Face、Loop、Fin、Edge、Vertex、Surface 和 Curve。

输入 profile 的几何会被读取和转换，但输入 Bodies 保留。

## 8. 状态和错误

本轮实现的主要映射：

| 情况 | 返回 |
|---|---|
| 输出结构为空 | `PK_ERROR_bad_value` |
| profile 少于 2 个 | `PK_ERROR_insufficient_curves` |
| profiles 数组为空 | `PK_ERROR_bad_value` |
| 相同 Body 被重复使用 | `PK_ERROR_bad_value` |
| profile tag 无效 | `PK_ERROR_wrong_entity` |
| profile 是 solid 或当前不支持的 minimum | `PK_ERROR_unsuitable_entity` |
| guide wires 非空 | `PK_ERROR_request_not_supported` |
| profile 段数或开放/封闭状态不一致 | `PK_ERROR_incompatible_curves` |
| 曲面或拓扑无法生成 | `PK_ERROR_bad_geom_topol` |

成功：

```text
lofted_body.status.fault = PK_BODY_loft_ok_c
lofted_body.body         = 新 Body tag
```

失败时 `lofted_body.body` 保持 `PK_ENTITY_null`。

## 9. 仓库实现映射

| 逆向阶段 | 本地实现 |
|---|---|
| 公共入口和 options | `src/api/parasolid_kernel_functions_body.cpp` |
| 核心控制器 | `PRI_create_lofted_body` |
| profile 提取 | `extractWireProfile`、`extractSheetProfile` |
| 边曲线定向和转换 | `edgeCurveAsNurbs` |
| 侧面 loft | `SPL_prepare_loft_curves`、`SPL_loft_curves` |
| lateral edge | `NurbsCurve::interpolate` + Boundary edge |
| 端盖 | `makePlanarCap` |
| 类型结果 | `src/body_lofting.cpp` |
| 内部声明 | `include/topology/body_lofting.h` |
| 测试 | `apitest/test_PK_BODY_make_lofted_body.cpp` |

## 10. 当前实现覆盖范围

已实现并测试：

1. wire profile 的外环提取和 start vertex 旋转；
2. sheet profile 的外环提取；
3. profile 段数和封闭状态兼容检查；
4. 两个 profile 的 degree-1 侧面；
5. 三个及以上 profile 的三次 `v` 向插值；
6. side face 边界 Loop；
7. 角点 lateral edge；
8. 开放 profile 的 sheet 输出；
9. 封闭 profile 的 solid 输出和平面端盖；
10. 输入 profile 不被修改；
11. 输出结构、fault 字段和错误状态。

## 11. 直接证据与当前限制

### 直接观察

- 公共入口调用 `PRI_create_lofted_body`；
- profile 输入是 Body 而不是裸曲线；
- `start_vertices` 决定边链起始角；
- 核心依次提取 edge trains、检查兼容性、生成 loft map、quilt、caps 和 solid；
- 调用链中存在 `PRI__add_caps`、`PRI__solidify_bodies` 和最终 `PRI__check_bodies`；
- 结果通过 `PK_BODY_tracked_loft_r_t` 返回；
- `want_edge_tracking` 控制 tracking 详细程度。

### 当前本地实现边界

以下高级二进制分支尚未完整展开：

- guide wire 及 guide derivatives；
- intermediate profile derivative constraints；
- explicit vertex matching mappings；
- minimum point profile；
- 非平面端盖；
- 多内环带孔 profile；
- sheet profile 内共享边拆分；
- 自交修复、sliver face 删除和自动拓扑修复；
- 完整边级 tracking records；
- general topology form。

本地目前对 guide wires 返回 `PK_ERROR_request_not_supported`，不会静默忽略。

## 12. 测试覆盖

聚焦测试覆盖：

1. 两个闭合正方形 wire profile 生成 6 面 solid；
2. 输入 profile 保持独立且完整；
3. 三个 profile 的侧面具有三次 `v` degree；
4. 两个开放 wire profile 生成 sheet；
5. profile 数量不足；
6. 空输出；
7. solid profile 拒绝。

