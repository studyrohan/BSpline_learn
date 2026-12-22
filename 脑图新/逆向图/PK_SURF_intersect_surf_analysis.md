# `PK_SURF_intersect_surf` 逆向分析

## 1. 函数结论

`PK_SURF_intersect_surf` 位于 `0x0062ab08`，大小约 6.9 KB。

它不是某一种固定曲面求交算法，而是一个总调度入口：

1. 验证两个曲面、owner、partition、options 和 bounding boxes。
2. 根据 options 选择：
   - 从一个已知空间点开始求交；
   - 在给定 UV 区域和 3D box 中求交；
   - 在完整曲面上求交。
3. 对一般曲面进入 `ISS_intersect*`。
4. 对代码类型 `0xc9` 的专用曲面进入 `UTL_IMM_intersect*`。
5. 对离散/混合曲面进入 `IMS_intersect*`。
6. 对普通 B-Spline/解析曲面进入 `ISS__intersect`。
7. 将结果整理为：
   - 点数量及点坐标数组；
   - 曲线数量及曲线 tag 数组；
   - 每条曲线的参数区间数组；
   - 每条曲线的整数分类数组。

---

## 2. 公开参数

二进制中的输入参数名为：

```text
surf_1
surf_2
options
```

其余参数是输出参数。根据最终写回代码可恢复为：

```c
PK_SURF_intersect_surf(
    PK_SURF_t surf_1,
    PK_SURF_t surf_2,
    const PK_SURF_intersect_surf_o_t *options,

    int *n_points,
    PK_VECTOR_t **points,

    int *n_curves,
    PK_CURVE_t **curves,
    PK_INTERVAL_t **curve_ranges,
    int **curve_types
);
```

其中 `curve_types` 在二进制里按整数数组写回；当前实现给每条曲线写入 `1` 或 `2`。

### options 版本

代码允许：

```text
o_t_version = 1
o_t_version = 2
o_t_version = 3
```

`version 3` 直接使用调用者结构；`version 1/2` 会复制到本地新结构并补默认字段。

`options == NULL` 时：

```text
o_t_version            = 3
mixed_curve_category   = 0x681a
tolerance              = 1e-5
其他 have_*            = 0
```

当前结构可对应为：

```c
struct PK_SURF_intersect_surf_o_s {
    int o_t_version;

    PK_LOGICAL_t have_box;
    PK_BOX_t box;

    PK_LOGICAL_t have_uvbox_1;
    PK_UVBOX_t uvbox_1;

    PK_LOGICAL_t have_uvbox_2;
    PK_UVBOX_t uvbox_2;

    PK_LOGICAL_t have_vector;
    PK_VECTOR_t vector;

    PK_mixed_intersection_t mixed_curve_category;
    double tolerance;
};
```

---

## 3. 总调用树

```text
PK_SURF_intersect_surf
│
├─ [A] PK API 包装
│  ├─ PKU_normal_entry_actions
│  ├─ PKU_initial_checks
│  ├─ 校验 surf_1 / surf_2 tag
│  ├─ 解析/升级 options
│  ├─ PKU_protect_begin_actions
│  ├─ PKU_normal_exit_actions
│  └─ 错误路径
│     ├─ PKU_defer_error
│     ├─ PKU_raise_deferred_error
│     └─ PKU_error_recover
│
├─ [B] 曲面归属和区域检查
│  ├─ DS_node_of_tag(surf_1)
│  ├─ DS_node_of_tag(surf_2)
│  ├─ MOD_owner_of_geometry ×2
│  ├─ MOD_partition_of_node ×2
│  ├─ PKU_change_u_v_box_to_internal ×2
│  ├─ QSU_reg_box ×2
│  ├─ QSU_box ×2
│  └─ BOX_intersect_boxes
│
├─ [C] 求交入口选择
│  ├─ have_vector == 1
│  │  ├─ REL_prepare_su_ests_from_pvec(surface 1)
│  │  ├─ REL_prepare_su_ests_from_pvec(surface 2)
│  │  ├─ REL_to_two_surfaces
│  │  └─ ISS_intersect_at_pvec
│  │
│  ├─ UV region 限制
│  │  └─ ISS_intersect_regions
│  │
│  └─ 普通曲面求交
│     └─ ISS_intersect
│
├─ [D] ISS_intersect 内部引擎选择
│  ├─ 两个 type 0xc9
│  │  ├─ UTL_IMM_intersect
│  │  └─ imm_to_iss_result
│  │
│  ├─ 混合曲面
│  │  ├─ IMS_intersect
│  │  ├─ IMS_intersect_at_seeds
│  │  └─ ims_to_iss_result
│  │
│  └─ 普通曲面
│     ├─ ISS__initialise_stack
│     ├─ ISS__intersect
│     ├─ 可选 MAR_extend_beyond_branch
│     └─ QCU_parameterise_cvec
│
├─ [E] 结果筛选和后处理
│  ├─ 若提供 seed vector
│  │  ├─ REL_prepare_cu_ests_from_pvec
│  │  └─ REL_to_curve
│  ├─ MDU_write_trimmed_curve
│  ├─ MDU_write_point
│  ├─ PKU_TRCURVE_untrim
│  └─ PKU_alloc 输出数组
│
└─ [F] 输出
   ├─ *n_points
   ├─ *points
   ├─ *n_curves
   ├─ *curves
   ├─ *curve_ranges
   └─ *curve_types
```

---

## 4. 公共入口的具体实现

### 4.1 options 规范化

入口首先读取 `options->o_t_version`。

版本不合法时报错；版本 1/2 被复制到本地 version 3 结构。

这一步决定后面的行为：

```text
have_box           -> 是否限制交线所在 3D box
have_uvbox_1/2     -> 是否限制两个曲面的参数域
have_vector        -> 是否从一个已知交点/交线点开始搜索
mixed_curve_category -> 混合曲面求交类别
tolerance          -> 求交精度
```

### 4.2 曲面标签和 owner

```c
surface1 = DS_node_of_tag(surf_1);
surface2 = DS_node_of_tag(surf_2);
```

然后调用：

```c
owner1 = MOD_owner_of_geometry(surface1);
owner2 = MOD_owner_of_geometry(surface2);
```

若曲面被某个 face 使用，owner 解析链会从 face 继续回溯：

```text
surface -> face -> shell -> region/body owner
```

函数会记录该曲面是：

- 孤立几何；
- 还是属于某个 body 的几何。

后续要求：

1. 两个曲面位于同一 partition。
2. 两者必须同时为孤立几何，或者归属到同一个 owner。
3. classic/facet 混合组合必须满足当前版本和选项约束。

### 4.3 UVBOX 转内部参数盒

每侧曲面若有 `have_uvbox`：

```c
PKU_change_u_v_box_to_internal(
    &uvbox,
    &u_min,
    &u_max,
    &v_range,
    surface
);
```

该函数处理：

- 外部 UVBOX 字段顺序；
- 曲面周期；
- 曲面参数方向；
- 内部 u/v 参数区间表示。

`VER_300_from_p7` 分支会交换两个参数值，属于版本兼容处理。

### 4.4 计算 3D 区域盒

参数盒不能直接用于三维裁剪，因此调用：

```c
QSU_reg_box(
    uvbox,
    u_min,
    u_max,
    v_range,
    &region_box,
    ...,
    surface,
    ...
);
```

`QSU_reg_box` 计算给定曲面参数区域对应的三维包围盒。

若有用户 `have_box`，再与用户 box 做交集：

```c
BOX_intersect_boxes(&work_box, &work_box, &region_box);
```

### 4.5 全曲面包围盒快速排除

调用：

```c
QSU_box(&box1, surface1);
QSU_box(&box2, surface2);
BOX_intersect_boxes(&work_box, &work_box, &box1);
BOX_intersect_boxes(&work_box, &work_box, &box2);
```

任何一次不相交都直接返回空结果，不再启动昂贵的求交器。

---

## 5. 三个主求交入口

### 5.1 `ISS_intersect`

```text
地址: 0x016bd42c
功能: 在完整曲面上求交
```

主要步骤：

1. 初始化结果链表。
2. `POL_apply_block_geom_2_mixed` 处理 block geometry。
3. 如果两个曲面都属于 type `0xc9`：
   - `UTL_IMM_intersect`
   - `imm_to_iss_result`
4. 如果属于另一类混合曲面路径：
   - `IMS_intersect`
   - 若有 seeds：`IMS_intersect_at_seeds`
   - `ims_to_iss_result`
5. 普通曲面：
   - `ISS__initialise_stack`
   - `ISS__intersect`
6. 对结果执行：
   - `MAR_extend_beyond_branch`
   - `QCU_parameterise_cvec`

### 5.2 `ISS_intersect_regions`

```text
地址: 0x016bde34
功能: 在两侧受限 UV 参数区域内求交
```

比 `ISS_intersect` 多出的工作：

1. `tweak_work_ranges` 调整两个工作参数区间。
2. 将 UV 区间的 3D box 传入求交器。
3. 优先执行 `ISS__intersect`。
4. 特殊情况下回退到：
   - `ISS__partial_coi`
   - `COI_pvec_bounded_curve`
   - `COI_pvec_bounded_curve_apprx`
5. 对区域边界附近的点和曲线做重新筛选、合并和删除。

它用于避免在整个无限/大曲面上求解，只在给定 `uvbox_1`、`uvbox_2` 和 `box` 内找交线。

### 5.3 `ISS_intersect_at_pvec`

```text
地址: 0x016bc3f8
功能: 从 options->vector 指定的已知空间点开始求交
```

主要步骤：

1. 为两个曲面分别调用 `REL_prepare_su_ests_from_pvec`。
2. `REL_to_two_surfaces` 为两个曲面建立局部关系方程。
3. 根据曲面类型选择：
   - `UTL_IMM_intersect_at_pvec`
   - `IMS_intersect_at_pvec`
   - `ISS__seek_intersections`
   - `ISS__oversee_search`
4. 判断是否必须使用旧方法：
   - `ISS__must_use_old_method`
   - `ISS__is_v5_surface`
5. 对结果调用：
   - `ISS__make_bounded_curves`
   - `COI_pvec_curve`
   - `MAR_extend_beyond_branch`

这个入口不是直接“从点生成一条线”，而是以该点为 seed，决定从哪条已有交线分支开始追踪。

---

## 6. 普通曲面的内部引擎

### 6.1 `ISS__intersect`

```text
地址: 0x02f38104
大小: 9572 bytes
功能: 普通曲面求交的大入口和快速路径集合
```

它先识别曲面类型、表示方式、参数范围、helix/pipe/planar 等特殊情况。

内部步骤：

1. 判断是否为特殊 B-Spline、helix、extracted curve、planar 曲面。
2. 用 `COI_clash_surfaces`、`COI_surface_box` 做快速排除。
3. 用 `COI_surface_surface` 分类两张曲面的相对关系。
4. 对 planar/planar 等情况走解析快速路径。
5. 对 pipe 调用：
   - `PWL_approximate_pipe`
   - `PWL_ipp_intersect`
6. 对可以从曲面提取的边界/等参曲线，提取后调用：
   - `CNS_extracted_curve`
   - `CNS_bound_whole_curve`
   - `ICS_intersect`
7. 其余情况调用下游 `intersect`。

### 6.2 `intersect`

```text
地址: 0x02f3a668
功能: 一般曲面求交的统一调度器
```

它先调用：

```c
ISS__push_global_info(...)
```

把曲面、范围、box、seed、精度和 solver 状态写入全局 ISS 工作区。

之后有两条路线。

#### 旧方法

```c
status = ISS__seek_intersections(...);
status = ISS__make_bounded_curves(...);
```

#### 新方法

先检查：

```c
ISS2__special_case_will_work(...)
```

满足新方法条件时调用：

```c
ISS__oversee_search(...);
```

否则退回旧方法。

---

## 7. `ISS__seek_intersections`：专用曲面组合分派

```text
地址: 0x016cddcc
```

该函数是整个 ISS 中最大的类型分派器之一。

### 第一层

先调用：

```c
COI_surface_surface(surface1, surface2);
```

判断两张曲面的基本空间关系。

必要时尝试：

```text
COI_b_surf_extension
COI_cps_extension
```

### 第二层：解析组合专用函数

根据两张曲面的类型直接调用专用几何公式，例如：

```text
plane x plane       -> ISS__two_planes
plane x cylinder    -> ISS__plane_cylinder
plane x cone        -> ISS__plane_cone
plane x sphere      -> ISS__plane_sphere
plane x torus       -> ISS__plane_torus

cylinder x cylinder -> ISS__two_cylinders
cylinder x cone     -> ISS__cylinder_cone
cylinder x sphere   -> ISS__cylinder_sphere
cylinder x torus    -> ISS__cylinder_torus

cone x cone         -> ISS__two_cones
cone x sphere       -> ISS__cone_sphere
cone x torus        -> ISS__cone_torus

sphere x sphere     -> ISS__two_spheres
sphere x torus      -> ISS__torus_sphere
torus x torus       -> ISS__two_tori
```

还覆盖：

- pipe；
- offset surface；
- swept surface；
- spun surface；
- silhouette curve；
- B-Spline boundary/edge；
- pipe x pipe；
- B-Spline edge x B-Spline edge；
- 部分 mixed/parametric curve 组合。

### 第三层：通用回退

没有专门解析公式时调用：

```c
ISS__general(...);
```

`ISS__general` 进入通用隐式/参数树追踪引擎。其内部关键调用包括：

```text
ISS__implicit_tree_build
ISS__initial_pursuit
ISS__make_and_add_x
ISS__make_between
ISS__marching_required
ISS__shake_the_tree
ISS__simplify_tree
ISS__thin_out_curves
ISS__merge_possible_duplicates
```

它负责没有解析闭式结果的普通曲面组合。

### 结果整理

专用求解器返回后，`ISS__seek_intersections` 还会：

```text
ISS__switch_solutions
MAK_reverse_curve
ISS__reverse_bounded_implicit
```

用于：

- 切换多项式解分支；
- 交换起终点；
- 反转曲线方向；
- 统一返回给上层的结果方向。

### 示例：`ISS__two_planes`

```text
地址: 0x016dd5a0
```

实现方式：

1. 把两张平面的 basis/normal 转成二次精度向量：
   `ALG_quad_qvec_from_vec`。
2. 两个法向量叉乘：
   `ALG_quad_qvec_cross_prod`。
3. 归一化得到交线方向：
   `ALG_quad_qvec_normalise`。
4. 通过两个平面方程的 dot/div 求交线上一点。
5. 用 `MAK_line` 创建解析直线。
6. 平行/重合/不相交时返回对应状态，而不创建直线。

这里使用 `ALG_quad_*` 二次精度运算，而不是普通 double，用于减少平面求交的精度损失。

---

## 8. `ISS__oversee_search`：新方法的整体搜索

```text
地址: 0x016c09f0
大小: 5576 bytes
```

它是新数值搜索器的主控函数，负责从 seeds 扩展成完整交线。

主要阶段：

```text
1. COI_surface_surface 预判
2. ISS__seek_intersections 获取 seeds / 初始曲线段
3. ISS__make_bounded_curves 将 seed 变成有界曲线
4. ISS__between_bound 在两个 boundary 之间补齐中间曲线
5. ISS1__postprocess_seeds 后处理 seeds
6. ISS__process_sings 处理奇异点
7. ISS__phase2 处理 surface tree、参数空间、边界与不连续
8. ISS__phase3 追踪剩余分支、terminator、闭合链
9. ISS__make_bounded_curves 做最终边界化
```

### `ISS__phase2`

```text
地址: 0x016c2654
```

主要调用：

```text
CNS_build_surface_tree
CNS_do_to_all_leaves
ISS2__preprocess_seeds
ISS2__special_case_help
QSU_2normals
QSU_parameterise_svec
curvature_singular
add_internal_pvecs
ISS1__special_discont_sings
ISS2_pursue_bdry_data
DO_bdry_curve
```

作用：

- 建立曲面空间树；
- 预处理 seed；
- 找参数空间极值、间断和曲率奇异点；
- 将 surface-space 数据参数化；
- 增加内部 pvec；
- 追踪边界曲线。

### `ISS__phase3`

```text
地址: 0x016c76c8
```

主要调用：

```text
ISS3_parm_tree_build
ISS3_parm_tree_simplify
ISS3_parm_tree_shake
ISS3_pursue_relaxed_svecs
ISS3_pursue_terminator
ISS__phase3_at_pvec
ISS__phase3_between_pvecs
ISS__phase3_curve_chain
QSU_init_region
QSU_delete_region
QSU_global_scale
QSU_scale_in_box
```

作用：

- 建立参数空间树；
- 追踪 relaxed surface vector；
- 追踪 terminators；
- 从 pvec 或两个 pvec 之间继续扩展交线；
- 处理已存在的 curve chain；
- 简化/清理参数空间树。

### `ISS__process_sings`

```text
地址: 0x016c8158
```

它处理：

- 普通奇异点；
- 非流形奇异点；
- cusp；
- 边界奇异；
- 面/边奇异。

调用：

```text
QSU_classify_sing
QSU_topol_sings
ISS__p_sings_hvecs
ISS__pe_sings_hvecs
ISS__two_sings_hvecs
ISS__analyse_n_sing
ISS__purge_sings
```

目标是在追踪主线前先识别 touch、tangent、branch、cusp 等特殊位置，避免普通 marching 直接穿过奇异点。

---

## 9. 混合曲面 IMS 子系统

`IMS_*` 是另一套独立求交引擎，入口有：

```text
IMS_intersect              @ 0x02ed21c4
IMS_intersect_region       @ 0x02ed28a4
IMS_intersect_at_pvec      @ 0x02ed29bc
IMS_intersect_at_seeds     @ 0x02ed3818
```

主要内部函数：

```text
IMS__intersect_facet_surface
IMS__intersect_facet_analytic
IMS__intersect_facet_generic
IMS__intersect_facet_plane
IMS__intersect_plane_surface
IMS__mesh_plane
IMS__mesh_analytic
IMS__mesh_generic

IMS__march_seeds
IMS__march_from_sgmt
IMS__find_sgmt_on_plane
IMS__chains_to_outputs

IMS__create_ipt
IMS__store_seed
IMS__process_seeds
IMS__coi_pvec_surface
```

从函数名和调用结构看，它的流程是：

```text
离散 facet + 另一张曲面
  -> 建立 facet/surface 交点线段
  -> 找 seeds
  -> 沿 facet 邻接区域 marching
  -> 把 segment chain 连接成完整曲线
  -> 转换为 ISS 统一结果
```

随后调用：

```c
ims_to_iss_result(...)
```

把 IMS 的结果转换成上层 `PK_SURF_intersect_surf` 能处理的 ISS 结构。

---

## 10. `REL_*`：关系方程和 seed 参数准备

### `REL_prepare_su_ests_from_pvec`

```text
地址: 0x0262a318
```

根据一个空间点 `pvec` 和某张曲面，估计该点在曲面上的参数 `(u,v)` 及局部关系数据。

针对不同曲面类型调用不同估计器：

```text
patch             -> REL_est_parms_on_patch
swept surface     -> REL__parms_for_pvec_by_swept
spun surface      -> REL__parms_for_pvec_by_spun
cps               -> REL_est_parms_on_cps
B-Spline surface  -> REL__estimate_surface_gpm
approximation     -> REL_est_parms_pe_approx
implicit surface  -> REL_put_su_ests
```

它写入的是曲面在 pvec 附近的局部关系描述，而不是直接产生最终交线。

### `REL_prepare_cu_ests_from_pvec`

```text
地址: 0x0261cfc8
```

对一条交线曲线和空间点 pvec 估计：

- 曲线参数；
- 一阶局部信息；
- 曲线局部关系。

针对 line/segment、circle、ellipse、B-Spline、polyline、parametric curve 等分别调用对应估计器。

### `REL_to_two_surfaces`

```text
地址: 0x02670b58
```

调用：

```c
REL__gen_two_su(...);
```

它把两张曲面的局部关系组合成“surface-surface relation”，供 `REL_to_curve` 或数值求交使用。

### `REL_to_curve`

```text
地址: 0x0266dd80
```

根据关系对象生成一条局部曲线，根据对象类型分派：

```text
line       -> VEC_drop_on_line + MAK_cvec
circle     -> REL__cl_pvec_on_circle
ellipse    -> REL__cl_pvec_on_ellipse
general    -> REL__gen_cu
intersection -> REL_intersection
mixed      -> REL__mintersection
```

PK 入口在 `have_vector` 模式下使用它判断交线是否经过或贴近用户给定的 vector。

---

## 11. 结果构造

### 11.1 离散点

内部把点坐标按 `x, y, z` 连续写入一个 list：

```c
MDU_write_point(x, y, z, &point_list, &point_count);
```

最终：

```text
*n_points = point_list 中坐标三元组数量
*points   = 每个点 24 bytes 的 PK_VECTOR_t 数组
```

### 11.2 交线

每个内部曲线记录调用：

```c
MDU_write_trimmed_curve(
    &curve_list,
    &curve_type_list,
    &curve_count,
    base_curve,
    interval,
    flag,
    owner_part
);
```

`MDU_write_trimmed_curve`：

1. `QCU_b_curve_to_trimmed` 将基础曲线和区间变成 trimmed curve。
2. `MOD_attach_geometry` 把曲线附着到 owner part。
3. 把 trimmed curve 插入结果 list。
4. 插入一个整数标志：
   - `flag == 0` 时写 `1`；
   - `flag != 0` 时写 `2`。
5. 曲线计数加一。

最终输出前，对每条曲线调用：

```c
PKU_TRCURVE_untrim(&range_start, &base_curve, trimmed_curve, 0);
```

所以最终公开结果通常表示：

```text
基础曲线 tag
+ 一个参数区间
+ 分类整数
```

而不是直接暴露内部 trimmed-curve 节点。

---

## 12. 关键函数表

| 函数 | 地址 | 功能 | 实现要点 |
|---|---:|---|---|
| `PK_SURF_intersect_surf` | `0x0062ab08` | 总入口 | options 升级、owner/partition/box 检查、求交调度、筛选、输出 |
| `ISS_intersect` | `0x016bd42c` | 完整曲面求交入口 | 在 IMM、IMS、ISS 三套引擎间分派 |
| `ISS_intersect_regions` | `0x016bde34` | 受限区域求交 | `tweak_work_ranges`；区域 box；partial COI；边界点清理 |
| `ISS_intersect_at_pvec` | `0x016bc3f8` | 从已知 pvec 求交 | `REL_*` 建立局部关系；按曲面类型选择引擎；bound/extend |
| `ISS__intersect` | `0x02f38104` | ISS 快速路径总入口 | clash/box/coincident、planar、pipe、extracted curve、ICS |
| `ISS__seek_intersections` | `0x016cddcc` | 专用组合分派 | plane/cylinder/cone/sphere/torus/B-Spline/pipe 等组合 |
| `ISS__two_planes` | `0x016dd5a0` | 两平面求交 | 二次精度叉乘、求交线上一点、`MAK_line` |
| `ISS__general` | `0x02f1ff10` | 一般曲面回退 | implicit/parametric tree、initial pursuit、marching、曲线合并 |
| `ISS__oversee_search` | `0x016c09f0` | 新搜索器主控 | seed 搜索、bounded、奇异点、phase2/phase3 |
| `ISS__phase2` | `0x016c2654` | 曲面空间预处理 | surface tree、seed、参数空间奇异/间断、边界 |
| `ISS__phase3` | `0x016c76c8` | 参数空间追踪 | parameter tree、relaxed svec、terminator、curve chain |
| `ISS__process_sings` | `0x016c8158` | 奇异点处理 | tangent/cusp/non-manifold 分类和构造 |
| `ISS__make_bounded_curves` | `0x02f17458` | 有界化 | 根据 range/box 截取或结合端点 |
| `intersect` | `0x02f3a668` | 一般求交统一入口 | 旧方法 seek+bounded；新方法 oversee_search |
| `ims_to_iss_result` | `0x016bd0f8` | IMS 结果转换 | 转为 ISS 的统一列表 |
| `imm_to_iss_result` | `0x016bda04` | IMM 结果转换 | 转为 ISS 的统一列表 |
| `QSU_box` | `0x007a88ec` | 曲面 3D box | 用于快速排除 |
| `QSU_reg_box` | `0x007aa890` | UV 区域 3D box | 用于 region 求交裁剪 |
| `REL_prepare_su_ests_from_pvec` | `0x0262a318` | 曲面 seed 估计 | 按曲面类型求局部参数/关系 |
| `REL_prepare_cu_ests_from_pvec` | `0x0261cfc8` | 曲线 seed 估计 | 按曲线类型求局部参数 |
| `REL_to_two_surfaces` | `0x02670b58` | 建立双曲面关系 | 组合局部 surface/surface 方程 |
| `REL_to_curve` | `0x0266dd80` | 从关系生成局部曲线 | line/circle/ellipse/general 分派 |
| `MDU_write_trimmed_curve` | `0x01fa4b00` | 写曲线结果 | trim、attach、入 list、写分类值 |
| `MDU_write_point` | `0x01fa45a4` | 写点结果 | 将 x/y/z 写入结果 list |
| `PKU_TRCURVE_untrim` | `0x02202ed0` | 输出前 untrim | 输出基础曲线和区间 |

---

## 13. 目前还值得继续下钻的部分

这个函数不是单一路径，而是包含几套大型子系统。下一步适合按目标曲面类型逐项分析：

1. `ISS__general`：一般 B-Spline/解析曲面关系方程求解。
2. `ISS__general -> intersect` 的 phase1/2/3 状态机。
3. `ISS__oversee_search` 中 seed、边界、奇异点、分支闭合的具体状态转换。
4. `ISS__seek_intersections` 的具体曲面组合：
   - plane-cylinder；
   - cylinder-cylinder；
   - torus-torus；
   - B-Spline 通用。
5. `IMS` facet-surface marching。

当前报告已经完整还原了 `PK_SURF_intersect_surf` 的对外语义、选项、调度顺序、核心调用层级和结果写回链。
