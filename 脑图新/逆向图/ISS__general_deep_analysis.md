# `ISS__general` 深挖

## 1. 定位与作用

```text
ISS__general @ 0x02f1ff10
大小: 1232 bytes
调用者: ISS__seek_intersections 的通用回退分支
```

`ISS__general` 是通用曲面求交的数值追踪主控器，处理没有闭式解析公式、或者闭式解析分支无法直接完成的曲面组合。

它不直接计算单个交点；它维护：

- 两个曲面；
- 一个三维工作盒；
- 一个隐式或参数空间 BSP 树；
- 曲线链；
- relaxed surface-vector 候选；
- terminator / singularity 列表；
- 临时求交曲线和检查状态。

最终目标是给 `ISS__seek_intersections` 返回一组 bounded curve 和点结果，以及一个 0～14 的结果状态码。

---

## 2. 参数角色

Ghidra 没有可靠原型。根据调用点和使用方式可把参数概括为：

```c
ISS__general(
    result_state *,       // 主结果、次级结果和状态
    iss_context *,        // ISS 全局工作区/上下文
    surface_1,            // 曲面 1
    surface_2,            // 曲面 2
    work_box *,           // 3D 工作包围盒
    optional_help *,      // 已有 seed/branch/repair 数据
    mode                  // 求交模式/调用来源
);
```

`optional_help` 存在时，会提供之前搜索产生的：

- 曲线/分支点；
- 已知修复点；
- start/end 方向或符号；
- continuation 所需的已访问标记。

`ISS__seek_intersections` 调用它时通常传入 `optional_help = 0`。

---

## 3. 顶层文本调用树

```text
ISS__general
│
├─ [0] 快速返回和恢复
│  ├─ 检查 ISS context 的 `+0xbc` 状态字段是否等于 1
│  └─ 若已有 help，则复制 help 全局数据
│
├─ [1] 解切换与方向统一
│  ├─ ISS__switch_solutions
│  ├─ 反转 help 中各分支的 start/end 方向和法向
│  ├─ MAK_reverse_curve
│  └─ ISS__reverse_bounded_implicit
│
├─ [2] 工作环境初始化
│  ├─ 整理三维 box 和参数范围
│  ├─ 计算上下界、最短轴和工作尺度
│  ├─ 检测粗/细表面组合
│  └─ ISS__control_surface
│
├─ [3] 边界数据采样
│  ├─ ISS__implicit_tree_build
│  │  └─ ISS__tree_stopper 回调
│  ├─ ISS__locate_boundary_data
│  │  ├─ seek_2d_boundary_pvec
│  │  ├─ REL_terminator_hunter
│  │  └─ ISS__process_terminator
│  └─ ISS__destroy_tree
│
├─ [4] 建主搜索树
│  ├─ 普通隐式曲面
│  │  └─ ISS__implicit_tree_build
│  │     ├─ 回调分类 box
│  │     └─ 沿最长轴递归二分
│  └─ parametric/PE/control surface
│     └─ ISS__parametric_tree_build
│        ├─ 按控制网格/节点区间建树
│        └─ combine_trees
│
├─ [5] 已知曲线和 terminator 准备
│  ├─ ISS__store_known_terminators
│  ├─ ISS__simplify_lists
│  └─ ISS__simplify_tree
│     ├─ ISS__ripple_b_curve
│     ├─ ISS__leaf_containing_pvec
│     └─ ISS__leaf_containing_svec
│
├─ [6] 第一轮初始追踪
│  ├─ ISS__initial_pursuit
│  │  ├─ ISS__set_up_stop_hvecs
│  │  ├─ ISS__pursue_terminator
│  │  └─ ISS__pursue_relaxed_svecs
│  ├─ ISS__shake_the_tree
│  │  ├─ REL_prepare_su_ests_from_pvec
│  │  ├─ REL_step_from_svec
│  │  ├─ REL_to_two_surfaces
│  │  ├─ BOX_extend_box_by_point
│  │  └─ ISS__pursue_relaxed_svecs
│  ├─ ISS__post_check_on_terminators
│  └─ ISS__tidy_secondary
│
├─ [7] 交叉/分支点之间补线
│  ├─ ISS__make_and_add_x
│  │  ├─ ISS__inside_branch
│  │  ├─ find_the_curve
│  │  ├─ ISS__conic_analysis
│  │  ├─ ISS__unite_charts
│  │  ├─ ISS__append_curve
│  │  └─ ISS__add_to_singularities
│  └─ ISS__clean_up_sing_list
│
├─ [8] 判断是否仍需数值 marching
│  ├─ ISS__marching_required
│  ├─ ISS__store_known_terminators
│  └─ ISS__make_and_add_x
│
├─ [9] 两终点之间的缺口补全
│  ├─ ISS__thin_out_curves
│  ├─ ISS__store_known_terminators
│  ├─ ISS__make_between
│  │  ├─ choose_help_branch
│  │  ├─ ISS__conic_analysis
│  │  ├─ ISS__nasty_possibilities
│  │  ├─ march_the_curve
│  │  ├─ MAK_reverse_curve
│  │  └─ ISS__make_and_add_x
│  └─ ISS__between_bound
│
├─ [10] 第二轮清理和合并
│  ├─ ISS__store_known_terminators
│  ├─ ISS__simplify_lists
│  ├─ ISS__initial_pursuit
│  ├─ ISS__post_check_on_terminators
│  ├─ ISS__tidy_secondary
│  └─ ISS__merge_possible_duplicates
│
├─ [11] 释放临时工作区
│  └─ ISS__free_w_space
│
└─ [12] 分类结果状态
   ├─ 主曲线列表是否为空
   ├─ 次级结果列表是否为空
   ├─ help/branch 列表是否为空
   └─ 返回 0～14 的状态码
```

---

## 4. 入口恢复与方向处理

### 4.1 已完成状态

入口首先检查 ISS context 的 `+0xbc` 状态字段：

```c
if (context->state == 1) {
    if (help != NULL)
        copy_help_data_to_global(help);
    return 6;
}
```

这里直接返回状态 `6`；如果 help 非空，还会先执行
`ISS__push_global_help` 导入帮助数据。当前还不能仅凭字段值断言它一定表示
“已经完成”，更准确地说它是调用方设置的特殊 context 状态。

### 4.2 解分支切换

如果当前调用端点与 context 上一条记录的端点相同：

```c
ISS__switch_solutions(result_state, context);
```

同时交换：

- 每条曲线的 start/end；
- 每段的方向；
- 每个分支的二号解；
- 部分向量的符号。

这正是 `ISS__switch_solutions` 中把 1 → 2、2 → 1，并对曲线调用 `MAK_reverse_curve` 的逻辑。

### 4.3 曲面方向统一

如果两张曲面的 orientation sign 不同：

```text
隐式曲线结果:
    ISS__reverse_bounded_implicit

普通曲线结果:
    MAK_reverse_curve
```

随后把 context 状态标记为运行中。

---

## 5. 工作盒和范围初始化

`ISS__general` 把六个边界值整理成三个区间：

```text
[x_min, x_max]
[y_min, y_max]
[z_min, z_max]
```

并在不同模式下：

- 裁剪参数范围；
- 检查开放/闭合边界；
- 检查薄片/零厚度区间；
- 计算最大、最小和有效尺寸；
- 统计接近零的维度数量；
- 判定是否只允许 point-only 或必须生成 curve。

它还会根据曲面类型判断：

```text
是否为 parametric / PE / control surface
是否为普通 implicit surface
```

如果存在 control surface，调用：

```c
ISS__control_surface(...);
```

在旧版本路径下还会：

```text
DS_copy_node
GDS_plagiarize
```

复制控制曲面节点。

---

## 6. 隐式搜索树

### 6.1 `ISS__implicit_tree_build`

```text
地址: 0x02f2441c
```

它接收：

```c
ISS__implicit_tree_build(
    box,
    stop_callback,
    context,
    allow_subdivision
);
```

节点大小约 `0x68` bytes，内部保存：

```text
parent
node type/status
child[0]
child[1]
box 的 6 个边界值
叶节点附加数据
```

构造过程：

1. 调用 `stop_callback(box, context)`。
2. 根据回调返回值决定：
   - 当前 box 直接成为叶子；
   - 当前 box 需要继续细分。
3. 选择 `x/y/z` 中跨度最大的轴。
4. 在区间中点处把 box 切成两个子 box。
5. 递归构造左右子树。
6. 如果只有一个子树成功，则把该子树提升为父节点结果。
7. 如果两个子树都失败，则回退到原始 box 叶子。

实际回调是：

```text
PTR_ISS__tree_stopper
```

它判断当前 box 中是否可能存在交线、是否已到最大细分深度、以及 box 与参数/曲面边界的关系。

### 6.2 参数空间树

当曲面属于 parametric、PE 或 control surface：

```c
ISS__parametric_tree_build(
    surface_or_control_surface,
    PTR_ISS__parametric_tree_stopper
    // 或 PTR_ISS__pe_tree_stopper
);
```

它和隐式树目的相同，但树节点表示参数矩形：

- type `0x3c`：从参数域和控制点网格建立多个叶树；
- type `0x3d`：使用 patch 参数节点；
- type `0x45`：使用控制点/节点网格；
- type `0x78`：使用专用控制曲面结构。

最后用：

```text
combine_trees
```

合并成一个整体搜索树。

### 6.3 叶子定位

`ISS__leaf_containing_pvec`：

1. 判断三维点是否位于节点 box。
2. 递归进入命中的子树。
3. 返回包围该点的叶节点。

`ISS__leaf_containing_svec`：

1. 调用 `QSU_parameterise_svec` 得到曲面参数。
2. 调用 `QSU_classify_p_space`。
3. 对周期参数执行 wrap：

   ```text
   u += period;
   u -= period;
   ```

4. 按 `(u,v)` 查参数树叶节点。

### 6.4 曲线跨叶处理

`ISS__ripple_b_curve`：

1. 检查 B 曲线端点相对叶节点边界是否落在线性容差内。
2. 构造控制状态。
3. 调用：

   ```text
   MAR_control(..., knocking_leaves, ...)
   ```

4. 把跨出当前叶节点的曲线段“敲”到相邻叶节点。

这保证曲线不会因为搜索树细分而留在错误的叶节点里。

---

## 7. 边界点和 terminator 搜索

### 7.1 `ISS__locate_boundary_data`

```text
地址: 0x02f36df4
```

结合搜索树查找曲线与以下对象的相遇点：

- 曲面边界；
- 工作 box 边界；
- 参数区域边界；
- 已知奇异/终止区域。

内部调用：

```text
seek_2d_boundary_pvec
REL_terminator_hunter
ISS__process_terminator
COI_pvec_box
```

结果会存入：

- terminator 列表；
- pvec 列表；
- singularity 辅助数据。

### 7.2 `ISS__store_known_terminators`

```text
地址: 0x02f35b54
```

它把两端点/边界点登记为追踪终止条件：

1. 检查点是否位于目标 box。
2. 判断点是否落在已有曲线上：

   ```text
   COI_pvec_curve
   ```

3. 使用 `COI_pvec_curve`、`QSU_normal`、`ISS__conic_analysis`
   判断该终止点属于已有曲线、曲面法向/边界关系还是二次曲线特殊情况。
4. 调用 `MAK_svec` 建立曲面向量。
5. 必要时扩展工作 box：

   ```text
   BOX_extend_box_by_point
   ```

6. 把新 terminator 插入链。

---

## 8. 初始追踪 `ISS__initial_pursuit`

```text
地址: 0x02f24d20
```

它负责把 seeds、terminators 和 relaxed svec 变成初始曲线。

### 第一轮

```c
ISS__set_up_stop_hvecs(...);

for (每个 terminator)
    ISS__pursue_terminator(...);
```

`ISS__pursue_terminator` 从一个已知端点沿切向追踪到另一个端点。

### 第二轮

遍历 relaxed svec 列表：

```c
if (未访问 && type == 1) {
    if (不在 special singularity 附近) {
        ISS__pursue_relaxed_svecs(...);
    }
    mark_visited(...);
}
```

### 第三轮

对第一轮未成功访问的候选，再检查：

```c
ISS__bad_marching_start(...)
```

如果起点不是严重错误的 marching start，再尝试：

```c
ISS__pursue_relaxed_svecs(...);
```

最后统计仍未标记的曲线，并把数量写到输出计数。

---

## 9. `ISS__shake_the_tree`

```text
地址: 0x02f2ba4c
```

首轮追踪后，部分曲线的端点或方向可能已经移动到新的分支位置。`shake_the_tree` 重新检查这些曲线是否仍落在正确叶节点，并在必要时继续追踪。

它的每段处理都带独立的 `setjmp/ERR__stack_mark` 恢复块，因为 REL 迭代可能失败或产生不能用起始方向继续的分支。

核心流程：

```text
选择叶节点
  -> QSU_function/QSU_svec_at_parms 求曲面点和法向
  -> REL_prepare_su_ests_from_pvec 为两张曲面求局部关系
  -> REL_step_from_svec 沿某个曲面方向走一步
  -> REL_prepare_su_ests_from_pvec 对另一曲面估计新点
  -> REL_to_two_surfaces 构造交线局部关系
  -> 查找新点所在叶节点
  -> ISS__pursue_relaxed_svecs 继续分支
```

若新点超出当前树 box：

```c
BOX_extend_box_by_point(...);
```

然后重新定位叶子并继续。

这一步的实质是：

1. 重新求解当前叶内的若干曲面方向；
2. 用 REL 关系验证一步后的点是否仍在两张曲面上；
3. 把曲线沿搜索树移动到正确叶；
4. 对尚未访问的 relaxed svec 继续追踪。

---

## 10. terminator 复查和次级清理

### `ISS__post_check_on_terminators`

```text
地址: 0x02f28894
```

检查每个 terminator：

```text
processed_count < total_count
```

时，说明仍有方向/分支未尝试，重新调用：

```text
ISS__pursue_terminator
```

### `ISS__tidy_secondary`

```text
地址: 0x02f2fac4
```

处理剩余的 relaxed svec：

1. 清理 context 的三个临时标志；
2. 跳过特殊奇异点附近候选；
3. 对未访问候选调用 `ISS__pursue_relaxed_svecs`；
4. 标记为已访问。

它专门处理主追踪后剩下的“次级”分支。

---

## 11. 交叉点和桥接：`ISS__make_and_add_x`

```text
地址: 0x033b36ac
```

它接收两个端点及附近 box，用于在两个分支/交点之间建立缺失曲线。

### 11.1 判断中点所在分支

先计算两个端点的中点：

```c
mid = (point1 + point2) / 2;
branch = ISS__inside_branch(mid, context, 2);
```

### 11.2 分支内部

如果中点已经位于某个已有 branch：

1. 把两个端点吸附到 branch 的局部数据；
2. `ISS__set_up_stop_hvecs`；
3. 遍历 branch 中的候选点；
4. 对每对端点调用：

   ```text
   find_the_curve
   ```

5. 如果 curve 已存在，返回类别为 `'B'`、`'L'` 或 `'T'`，按类别跳过或采用。
6. 对缺失段建立曲线对象并加入结果。

### 11.3 分支外部

如果中点不在 branch 中：

```c
ISS__conic_analysis(...)
```

尝试将局部交线识别为：

- line；
- circle；
- ellipse；
- 其他二次曲线；
- 一般曲线。

根据分析结果选择调用 `find_the_curve` 的模式。

### 11.4 拼接和登记

后续可能调用：

```text
ISS__unite_charts
ISS__append_curve
ISS__add_to_singularities
GDS_delete_node
```

分别表示：

- 合并两条曲线的 chart 参数；
- 把曲线追加到主结果；
- 记录新发现的分支/奇异点；
- 删除临时曲线对象。

---

## 12. 是否还需要 marching

`ISS__marching_required`

```text
地址: 0x033b5a64
```

输入一组端点/边界点和当前隐式曲线列表。

核心检查：

1. 计算两个目标的区间中点。
2. 对每个候选 B 曲线检查中点是否已经落在线：

   ```text
   COI_pvec_curve
   ```

3. 若已有曲线覆盖该中点，则不需要重新 marching。
4. 删除不再需要或与当前边界组合不相容的候选曲线节点。
5. 对另一组端点重复相同检查。
6. 根据最终目标是否已被已有 curve 覆盖，返回是否仍需 marching。

它避免重复生成：

```text
同一交点对之间的相同曲线段
```

---

## 13. 曲线瘦身

### `ISS__thin_out_curves`

```text
地址: 0x033b8864
```

它在 `ISS__make_between` 之前删除冗余曲线。

主要做法：

1. 取两条参考链各自的中点。
2. 遍历候选隐式曲线。
3. 检查候选曲线的中点是否已落在：
   - 第一条参考链中的任意曲线；
   - 第二条参考链中的任意曲线；
   - 可选的第三条边界关系。
4. 使用：

   ```text
   COI_pvec_curve
   ```

   做曲线包含测试。
5. 若某候选已经被覆盖，删除该候选曲线和它的 ephemeral 数据。
6. 再对另一侧的端点/中点做距离筛选，丢弃超出线性容差的节点。

---

## 14. 两终点间补线：`ISS__make_between`

```text
地址: 0x033b5ea4
```

这是 `ISS__general` 中最复杂的补线函数之一。

它的目标是连接两组端点/边界条件之间的缺口。

主要策略：

```text
1. choose_help_branch 选择可用的辅助分支
2. ISS__conic_analysis 尝试圆锥曲线解析连接
3. ISS__nasty_possibilities 判断需特殊处理的情况
4. march_the_curve 从两个方向尝试数值追踪
5. MAK_reverse_curve 调整返回方向
6. 若普通追踪失败，扩大 10 倍工作 box
7. ISS__make_and_add_x 尝试交叉点/桥接补线
```

`march_the_curve` 的多个调用对应不同组合：

```text
正向追踪
反向追踪
0x4c 模式
0x54 模式
是否允许使用辅助分支
是否要求结果方向
```

如果正常路径失败，函数把工作 box 每个方向扩大到约 `10 × RES_size_box`，再调用：

```c
ISS__make_and_add_x(
    output,
    context,
    state,
    first_point,
    second_point,
    expanded_box
);
```

这里扩大 box 是为了让原本刚好落在边界外的连接段进入搜索范围。

---

## 15. 边界之间的补全

`ISS__between_bound`

```text
地址: 0x02f17cc4
```

用于从一个边界条件连接到另一个边界条件，特别是：

- 曲线只追踪到工作 box 边界；
- 曲面只保留一个有界区域；
- 两端不是具体的曲面奇异点，而是区域边界。

主要调用：

```text
GCH_check_handler
QSU_normal
QCU_parameterise_cvec
QCU_classify_curve
QCU_cvecs_order_on_b_curve
COI_pvec_bounded_curve
MAK_bounded_curve
MAK_cvec_p
```

如果已有 bounded curve 连接了两个边界，就直接复用；否则构造局部 cvec，再重新 parameterise 和排序。

---

## 16. 列表简化

### `ISS__simplify_lists`

```text
地址: 0x02f34fac
```

它维护两组曲线候选的主列表和次级列表。

对于每条已知曲线/端点：

1. 取候选曲线两端的中点；
2. 检查该中点是否落在已知曲线上：

   ```text
   COI_pvec_curve
   ```

3. 如果落在已有曲线中：
   - 标记候选已覆盖；
   - 减少候选计数。
4. 再检查候选端点与已知端点的三维距离：

   ```text
   |p1 - p2|
   ```

5. 距离在 `RES_linear_g` 内则标记为重复。

它比 `merge_possible_duplicates` 轻量，只做覆盖/距离标记，不重建曲线链。

---

## 17. 最终重复合并

### `ISS__merge_possible_duplicates`

```text
地址: 0x02f362f0
```

这是最终的昂贵去重阶段。

对两条候选 B 曲线：

1. 取两端的空间点。
2. 做四种端点组合的距离检查：

   ```text
   a.start - b.start
   a.start - b.end
   a.end   - b.start
   a.end   - b.end
   ```

3. 若端点距离超过线性容差，直接判定不重复。
4. 若端点接近，再用：

   ```text
   COI_pvec_curve
   ```

   检查公共端点是否确实落在另一条曲线上。
5. 找到重复后：
   - 合并多个 bounded-curve 引用；
   - 把重复节点从链中移除；
   - `GDS_delete_bounded_curve_cvecs` 删除重复 cvec；
   - `DS_free` 释放重复记录。
6. 在版本 330 路径下，还处理多条曲线共享同一个端点时引用数大于 1 的情况，清除重复索引。

这一阶段主要避免数值追踪从不同 seed 得到同一条几何交线。

---

## 18. 释放工作区

`ISS__free_w_space`

```text
地址: 0x02f36264
```

释放：

- 每组 start/end pvec；
- 每个曲线记录及其两个端点；
- 每条 branch 上的附加数组；
- branch 节点本身；
- 主 context 中的临时 job 数据。

---

## 19. 结果状态

`ISS__general` 最终不是只返回“成功/失败”，而是按结果组成返回 0～14。

分类依据：

```text
主曲线列表 *result_state 是否非空
次级列表 result_state[2] 是否非空
result_state[1] 是否非空
是否进入过分支/边界模式
work context 的 bVar20 标志
```

例如：

```text
主、次结果都为空
只有主曲线
只有次级结果
两者都有
存在 branch 但无曲线
存在边界/特殊分支标志
```

会得到不同状态。

上层 `ISS__seek_intersections` 根据这些状态决定：

- 是否继续 `ISS__make_bounded_curves`；
- 是否把结果视为 point-only；
- 是否改走其他回退路径；
- 是否向 PK 层报“无交线”或“求交失败”。

---

## 20. 关键函数地址表

| 函数 | 地址 | 作用 |
|---|---:|---|
| `ISS__general` | `0x02f1ff10` | 通用隐式/参数追踪主控 |
| `ISS__implicit_tree_build` | `0x02f2441c` | 自适应 3D 搜索盒树 |
| `ISS__parametric_tree_build` | `0x02f24fcc` | 参数域/控制网格树 |
| `ISS__initial_pursuit` | `0x02f24d20` | terminator 和 relaxed svec 初次追踪 |
| `ISS__shake_the_tree` | `0x02f2ba4c` | 用 REL 重验曲线并将其移动到正确叶 |
| `ISS__simplify_tree` | `0x02f2d6b4` | ripple B 曲线、清理失效叶状态 |
| `ISS__free_w_space` | `0x02f36264` | 释放追踪工作区 |
| `ISS__merge_possible_duplicates` | `0x02f362f0` | 最终重复曲线合并 |
| `ISS__make_and_add_x` | `0x033b36ac` | 两个交叉/分支点间建曲线并加入结果 |
| `ISS__clean_up_sing_list` | `0x033b5720` | 清理奇异点辅助列表 |
| `ISS__marching_required` | `0x033b5a64` | 判断是否仍需 marching |
| `ISS__thin_out_curves` | `0x033b8864` | 删除已覆盖的冗余曲线 |
| `ISS__between_bound` | `0x02f17cc4` | 两边界之间补全 |
| `ISS__post_check_on_terminators` | `0x02f28894` | 复查尚未处理的 terminator |
| `ISS__tidy_secondary` | `0x02f2fac4` | 追踪被跳过的次级 relaxed svec |
| `ISS__simplify_lists` | `0x02f34fac` | 轻量覆盖/距离去重 |
| `ISS__store_known_terminators` | `0x02f35b54` | 登记边界、交点和奇异起点 |
| `ISS__locate_boundary_data` | `0x02f36df4` | 在搜索树叶中寻找边界相遇点 |
| `ISS__make_between` | `0x033b5ea4` | 两终点间缺口补线 |
| `ISS__ripple_b_curve` | `0x02f2cf20` | 把 B 曲线移动到相邻叶 |

---

## 21. 一句话概括每个阶段

```text
implicit_tree_build
    把三维工作盒切成能局部判断的叶子。

locate_boundary_data
    找曲面/工作盒/参数域边界上的候选终止点。

store_known_terminators
    把端点、交点和边界接触点变成追踪 stop 条件。

simplify_tree / ripple_b_curve
    把已有曲线放到正确叶节点中。

initial_pursuit
    从 terminator 和 relaxed svec 出发生成第一批曲线。

shake_the_tree
    用 REL 方程重验并延伸这些曲线。

make_and_add_x
    在已发现的分支点/交叉点之间补出缺失曲线。

marching_required / thin_out_curves
    判断哪些段需要继续数值 marching，并删除已有覆盖段。

make_between
    对剩余缺口做正反向 marching、圆锥解析和 box 扩大回退。

merge_possible_duplicates
    对来自不同 seed 的相同曲线做最终合并。

free_w_space + 状态分类
    释放临时数据并把结果组成翻译成 0～14 的状态码。
```

---

## 22. 后续可继续深挖的下层函数

`ISS__general` 本身主要负责编排，下面这些才是单步数学/追踪核心：

1. `ISS__pursue_terminator`
2. `ISS__pursue_relaxed_svecs`
3. `ISS__pursue_the_curve`
4. `find_the_curve`
5. `march_the_curve`
6. `ISS__conic_analysis`
7. `ISS__inside_branch`
8. `REL_step_from_svec`
9. `REL_to_two_surfaces`
10. `ISS__unite_charts`

其中 `ISS__pursue_the_curve` 和 `march_the_curve` 是真正的数值追踪循环。
