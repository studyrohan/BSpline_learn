# 两曲面求交算法说明

## 1. 算法目标

给定两张曲面 \(S_1\)、\(S_2\)，求它们的公共点集：

\[
I = S_1 \cap S_2
\]

交集通常由以下结果组成：

- 一条或多条交线；
- 离散交点；
- 切线接触点；
- 尖点、分支点或多分支交点；
- 一条完整参数曲线上的若干有效参数区间。

在 Parasolid 风格实现中，交线结果通常表现为：

```text
基础曲线
+ 参数区间
+ 分类
```

而不是只返回一串无结构的采样点。

---

## 2. 曲面和交集的数学表示

### 2.1 参数曲面

参数曲面写成：

\[
S_1(u,v),\qquad S_2(s,t)
\]

两张参数曲面求交需要解：

\[
S_1(u,v)-S_2(s,t)=0
\]

这是三维空间中的三个方程、四个参数：

\[
u,v,s,t
\]

正常情况下方程组有一个自由度，因此解集是一维曲线。

### 2.2 隐式曲面

隐式曲面写成：

\[
f_1(x,y,z)=0,\qquad f_2(x,y,z)=0
\]

两张隐式曲面求交需要解：

\[
f_1(p)=0,\qquad f_2(p)=0
\]

正常解集也是一条空间曲线。

### 2.3 正则点与切向

在非奇异交点处，设两张曲面的单位法向为：

\[
n_1,\qquad n_2
\]

如果两张曲面不平行相切，则交线切向为：

\[
T = n_1 \times n_2
\]

当：

\[
\lVert n_1 \times n_2 \rVert \approx 0
\]

时，交点可能是：

- 相切点；
- 尖点；
- 多条交线共点；
- 重合曲面；
- 退化点。

这些位置不能只靠普通切线追踪，需要单独的奇异点处理。

---

## 3. 算法总体结构

```text
两曲面求交
│
├─ 1. 参数和曲面合法性检查
├─ 2. 求交区域与包围盒裁剪
├─ 3. 选择求交引擎
│  ├─ 解析组合专用算法
│  ├─ 离散/混合曲面算法
│  └─ 通用数值求交
├─ 4. 寻找初始解
│  ├─ 解析公式产生的种子
│  ├─ 边界/区域边界种子
│  ├─ 切点/奇异点种子
│  └─ relaxed surface-vector 种子
├─ 5. 沿交线追踪
├─ 6. 补全缺口和分支
├─ 7. 清理重复曲线
├─ 8. 裁剪为有界曲线
├─ 9. 参数化并输出
```

---

## 4. 输入预处理

### 4.1 曲面归属

首先确认两个曲面的归属关系：

```text
同一 partition
同一 owner
```

或者两者都是孤立几何。

如果曲面挂在 face 上，则从 face 回溯到 shell、region 和 body，取得实际 owner。

### 4.2 工作区域

求交可以在完整曲面上进行，也可以在受限区域中进行。

可用的限制包括：

```text
3D bounding box
曲面 1 的 UV box
曲面 2 的 UV box
已知空间起点 vector
容差 tolerance
```

算法先计算：

\[
B_1 = \text{Box}(S_1),\qquad B_2=\text{Box}(S_2)
\]

如果：

\[
B_{\text{work}} \cap B_1
\]

或：

\[
B_{\text{work}} \cap B_2
\]

为空，则直接返回无交线。

UV box 则先转换成三维区域包围盒，再参与上述裁剪。

---

## 5. 求交引擎选择

算法不是对任意曲面都使用同一套数值方法，而是优先使用解析公式。

### 5.1 特殊表示曲面

代码中存在专用入口：

```text
UTL_IMM_intersect*
IMS_intersect*
```

它们分别处理专用曲面表示和离散/混合曲面表示。

### 5.2 解析曲面组合

当两张曲面都是平面、圆柱、圆锥、球、圆环等解析曲面时，直接根据组合调用解析公式：

```text
平面 × 平面
平面 × 圆柱
平面 × 圆锥
平面 × 球
平面 × 圆环
圆柱 × 圆柱
圆柱 × 圆锥
圆锥 × 圆锥
球 × 球
圆环 × 圆环
```

解析公式能直接判断：

```text
无交
相切点
圆
椭圆
直线
双曲线
抛物线
多个解析分支
```

这些结果会用空间包围盒和参数范围裁剪。

### 5.3 解析直线示例

两张平面：

\[
n_1 \cdot (p-a_1)=0,\qquad n_2\cdot(p-a_2)=0
\]

如果法向不平行：

\[
d = n_1 \times n_2
\]

是交线方向。再求交线上一点 \(p_0\)，最终得到：

\[
L(\lambda)=p_0+\lambda d
\]

实现中使用二次精度向量运算：

```text
ALG_quad_qvec_from_vec
ALG_quad_qvec_cross_prod
ALG_quad_qvec_normalise
ALG_quad_qvec_dot_prod
```

这样可以减少直接使用双精度点积/除法的精度损失。

### 5.4 解析曲面被裁剪

即使得到解析交线，仍可能只保留部分区间。

例如平面与球求交得到圆：

1. 检查球心到平面的距离；
2. 大于半径：无交；
3. 等于半径：一个切点；
4. 小于半径：一个圆；
5. 再用 UV box、work box 和曲面边界裁剪成若干有界弧段。

---

## 6. 混合/离散曲面路径

如果一侧是 facet/离散曲面，另一侧是平面、解析曲面或一般曲面，则进入 IMS 子系统。

总体流程：

```text
离散曲面
  -> 枚举或搜索与另一曲面的交点/交段
  -> 在 facet 边界上生成 seed
  -> 沿相邻 facet marching
  -> 连接 segment chain
  -> 处理跨 facet 的方向变化
  -> 转换成统一曲线结果
```

主要计算类型：

```text
facet × plane        -> 精确交段
facet × analytic     -> 解析与离散混合
facet × generic      -> 数值求交
```

追踪时每经过一个 facet，都需要：

1. 找到当前交线出当前 facet 的位置；
2. 找到相邻 facet；
3. 确定下一条 segment 的入口点；
4. 用连续性判断是否属于同一条曲线；
5. 建立 segment chain。

---

## 7. 通用数值求交

普通 B-Spline、一般参数曲面或复杂解析曲面没有固定闭式公式时，进入 ISS 通用路径。

### 7.1 主要数据结构

算法内部维护：

```text
三维 work box
surface-space / parameter-space 搜索树
seed 列表
terminator 列表
relaxed surface-vector 列表
曲线段列表
奇异点列表
点列表
```

### 7.2 搜索树的作用

直接在整个曲面上搜索会有几个问题：

- 曲面可能无限或参数范围很大；
- 多条交线可能相距很近；
- 切点附近容易跳分支；
- 数值步长很难统一；
- 大量区域实际不存在交线。

因此算法先用树把区域分割成小块，只对有交线可能性的叶节点细算。

#### 隐式树

每个节点表示一个三维 box：

```text
[xmin, xmax]
[ymin, ymax]
[zmin, zmax]
```

节点通过回调判断：

```text
可能有交线
肯定无交线
需要继续细分
达到最小尺寸
```

细分时选择最长轴，在区间中点切开：

```text
axis = argmax(length_x, length_y, length_z)
mid  = (min_axis + max_axis) / 2
```

生成两个子 box，再递归。

如果只有一个子 box 可能含交线，可以提升该子树，删除无用的父节点。

#### 参数树

参数曲面也可在 \((u,v)\) 空间建树：

```text
u ∈ [umin, umax]
v ∈ [vmin, vmax]
```

对于 B-Spline/控制网格曲面，树可以按：

```text
节点区间
控制网格
参数 patch
```

建立。

这种树更接近曲面自身参数，适合：

- 参数不同尺度；
- 周期参数；
- 局部 patch；
- B-Spline 节点插入/细分。

### 7.3 叶子节点

叶子节点保存一个局部区域。

点进入算法后，需要找到包含它的叶子：

```text
pvec -> 根据 3D box 找叶子
svec -> 先求 (u,v)，必要时按周期 wrap，再找叶子
```

这一步防止在某片区域产生的曲线被错误地用于另一片区域。

---

## 8. 初始解（Seeds）

数值追踪必须从已知点开始。

Seed 可以来自：

```text
1. 解析专用算法返回的起点
2. 用户提供的 vector
3. 曲面边界交点
4. 参数区域边界交点
5. 工作 box 边界交点
6. 相切点 / cusp / 奇异点
7. relaxed surface-vector
8. 已有曲线端点
9. 两个曲面的近似公共点
```

### 8.1 Terminator

如果一个点已经满足追踪停止条件，它被称为 terminator。

常见 terminator：

```text
曲面边界
UV 区域边界
work box 边界
已存在的交点
奇异点
与另一条已知曲线的交点
```

`ISS__store_known_terminators` 把这类点登记到终止条件列表中。

### 8.2 Relaxed surface-vector

追踪器不要求 seed 一开始就非常精确。

设当前点是 \(p\)，两张曲面的局部法向为 \(n_1,n_2\)，希望寻找满足：

\[
f_1(p)\approx 0,\qquad f_2(p)\approx 0
\]

的点。

REL 层会针对每个曲面构造局部关系：

\[
f_1(p+\delta p)=0
\]

再组合出双曲面关系：

\[
f_1(p+\delta p)=0,\quad f_2(p+\delta p)=0
\]

这类近似起点就是 relaxed svec。

`REL_prepare_su_ests_from_pvec` 负责根据曲面类型估计参数和局部关系；`REL_to_two_surfaces` 把两侧关系组合起来。

---

## 9. 预测—修正追踪

在正则区域，算法本质上按以下方式追踪。

### 9.1 计算切向

当前交点为 \(p\)，两张曲面法向为 \(n_1,n_2\)：

\[
T=n_1 \times n_2
\]

归一化：

\[
\hat T = \frac{T}{\lVert T\rVert}
\]

如果 \(\lVert T\rVert\) 太小，进入奇异点处理。

### 9.2 预测

沿切向走一步：

\[
p^{*}=p+\Delta s\,\hat T
\]

其中 \(\Delta s\) 由局部曲率、曲面尺度和当前步长控制。

步长一般会在以下情况减小：

- 曲面曲率大；
- 树节点很小；
- residual 变大；
- 靠近边界；
- 靠近奇异点；
- 相邻两条交点可能靠得过近；
- 切线方向变化大。

### 9.3 修正

预测点 \(p^*\) 一般不再精确位于两张曲面上，因此需要在局部法向平面中修正：

\[
p \leftarrow p+\delta p
\]

使得：

\[
f_1(p+\delta p)=0,\qquad f_2(p+\delta p)=0
\]

在参数曲面情形，可以把问题转成：

\[
S_1(u,v+\delta_1)-S_2(s,t+\delta_2)=0
\]

REL 层用局部模型估计并迭代这些参数变化。

二进制中可对应到：

```text
REL_step_from_svec
REL_to_two_surfaces
QSU_function
QSU_normal
QSU_svec_at_parms
ISS__pursue_relaxed_svecs
ISS__pursue_terminator
ISS__pursue_the_curve
march_the_curve
```

需要说明：本次逆向确认了这些函数的职责、调用关系和参数流，但没有逐条恢复 REL 层内部每一步 Newton/Jacobi 矩阵的全部系数。

### 9.4 追踪停止条件

当发生以下情况时停止当前分支：

```text
到达边界/terminator
到达已知交点
达到允许工作 box
到达奇异点
步长低于容差
residual 无法继续收敛
切向与法向关系恶化
曲线长度达到上限
```

结果通常先表示成若干局部 B 曲线或 cvec 段。

---

## 10. 叶节点和分支管理

### 10.1 曲线跨叶

一条交线可能跨越多个叶节点。

如果曲线端点超出当前叶 box 一个小容差，需要把它转移到相邻叶：

```text
检查端点与叶边界的距离
调用 MAR_control(..., knocking_leaves)
把曲线段挂到相邻 leaf
```

实现函数：

```text
ISS__ripple_b_curve
```

### 10.2 重新验证已有曲线

当新曲线改变了搜索树状态，旧曲线可能：

- 落到了错误叶；
- 需要继续延长；
- 与新一轮 seed 共享端点；
- 需要重新确定分支。

`ISS__shake_the_tree` 会：

```text
在叶内重新求解曲面法向
REL_step_from_svec 走一步
REL_to_two_surfaces 重验
查找新点所在叶
若越出 box，则扩盒
继续 pursue_relaxed_svecs
```

---

## 11. 奇异点处理

### 11.1 奇异条件

当：

\[
\lVert n_1 \times n_2 \rVert \approx 0
\]

时，普通追踪不能直接使用 \(n_1\times n_2\)。

需要分类：

```text
相切接触
孤立接触点
尖点
多分支点
曲率奇异
边界奇异
非流形奇异
退化参数点
```

### 11.2 奇异点处理流程

```text
识别奇异候选
  -> 估计两侧参数
  -> 判断局部几何类型
  -> 生成新的 svec/pvec seed
  -> 分别沿多个分支追踪
  -> 用追踪结果修正奇异分类
  -> 删除无效或重复分支
```

对应函数：

```text
ISS__process_sings
QSU_classify_sing
ISS__p_sings_hvecs
ISS__pe_sings_hvecs
ISS__two_sings_hvecs
ISS__analyse_n_sing
ISS__purge_sings
```

对于单纯切点，可能只输出一个 point；如果相切点附近继续形成曲线，则仍输出曲线分支。

---

## 12. 参数空间辅助流程

在较新的通用路径中，还会建立参数空间树。

### Phase 2

```text
建立 surface tree
预处理 seeds
识别参数空间不连续
计算曲率奇异位置
添加内部 pvec
追踪边界数据
```

### Phase 3

```text
建立 parameter tree
简化/筛选 parameter tree
从 relaxed svec 出发
追踪 terminator
在 pvec 与 pvec 之间继续分支
处理已有 curve chain
```

参数空间的优势是：

- 更容易判断 B-Spline 节点区间；
- 更容易处理周期 u/v；
- 更容易定位分支跳变；
- 更容易对曲面局部 patch 做步长控制。

---

## 13. 缺口补全

初始追踪后，结果可能有多条曲线段：

```text
C1
C2
C3
```

它们之间存在小缺口，或者来自同一个解析解的不同分支。

### 13.1 判断是否需要继续 marching

对两个待连接端点 \(p_1,p_2\)，取中点：

\[
m=\frac{p_1+p_2}{2}
\]

检查是否有已有曲线经过 \(m\)：

```text
COI_pvec_curve(m, curve)
```

如果有，说明该段已经存在，不需要再次 marching。

### 13.2 尝试解析连接

检查两个端点是否能由：

```text
直线
圆
椭圆
其他二次曲线
```

连接。

这就是 `ISS__conic_analysis` 的工作。

### 13.3 尝试正反向 marching

如果解析连接失败，则：

```text
从 p1 向 p2 方向 marching
从 p2 向 p1 方向 marching
交换 0x4c/0x54 模式
必要时反转曲线方向
```

### 13.4 扩大工作盒

如果曲线刚好碰到工作 box 边界，正常 box 可能导致追踪立即停止。

实现会把 box 尺寸扩大到约：

\[
10 \times \text{RES\_size\_box}
\]

再尝试一次桥接，避免边界附近出现伪缺口。

---

## 14. 曲线瘦身与重复合并

多个 seed 很可能产生同一条交线的多个近似表示，因此需要多级去重。

### 14.1 覆盖检查

取候选曲线中点 \(m\)，检查：

\[
m \in C_{\text{existing}}
\]

使用：

```text
COI_pvec_curve(m, curve)
```

如果已覆盖，删除候选。

### 14.2 端点距离检查

对两条候选曲线：

\[
C_a=(a_0,a_1),\qquad C_b=(b_0,b_1)
\]

比较：

\[
\lVert a_0-b_0\rVert,\quad
\lVert a_0-b_1\rVert,\quad
\lVert a_1-b_0\rVert,\quad
\lVert a_1-b_1\rVert
\]

超过 \(g\) 时不可能重复。

未超过时，再检查公共端点是否确实位于另一条曲线上：

```text
COI_pvec_curve(endpoint, other_curve)
```

确认重复后：

```text
合并 chart
合并 bounded-curve 引用
删除重复 cvec
删除临时节点
```

---

## 15. B-Rep 曲线整理

数值追踪得到的只是局部曲线段，最终需要整理成稳定曲线。

### 15.1 有界化

对曲线应用：

```text
work box
曲面参数范围
两个 UV 区域
terminator 端点
```

得到 bounded curve。

### 15.2 参数化

对 B 曲线做：

```text
QCU_parameterise_cvec
```

使：

- 曲线方向一致；
- 参数范围稳定；
- 与其他分支拼接时可比较参数；
- trimmed curve 能正确建立。

### 15.3 Context 合并

数值层使用 `cvec`/chart，最终整理成：

- 基础曲线；
- 参数区间；
- 所属 owner/part；
- 曲线分类。

---

## 16. 输出构造

### 16.1 交点

内部点列表按：

```text
x, y, z
```

连续保存，最终转换为 `PK_VECTOR_t` 数组。

### 16.2 交线

每条交线执行：

```text
基础曲线 + interval
  -> trimmed curve
  -> 附着到 owner part
  -> 加入曲线列表
  -> 输出前 untrim
```

最终对外返回：

```text
基础曲线 tag
有效参数区间
曲线分类
```

### 16.3 输出数组

公开 API 最终返回：

```text
点数量 / 点数组
曲线数量 / 曲线 tag 数组
每条曲线的参数区间数组
每条曲线的整数分类数组
```

---

## 17. 完整伪代码

### 17.1 总入口

```text
function PK_SURF_intersect_surf(S1, S2, options):

    upgrade options to current version
    validate tags, owners, partitions, mixed representation

    work_box = optional user box

    if have_uvbox_1:
        internal_box1 = convert_uvbox(S1, uvbox_1)
        work_box = intersect(work_box, QSU_reg_box(S1, internal_box1))

    if have_uvbox_2:
        internal_box2 = convert_uvbox(S2, uvbox_2)
        work_box = intersect(work_box, QSU_reg_box(S2, internal_box2))

    work_box = intersect(work_box, QSU_box(S1))
    work_box = intersect(work_box, QSU_box(S2))

    if work_box is empty:
        return empty result

    if have_vector:
        seed = make_initial_relation(S1, S2, vector)
        result = ISS_intersect_at_pvec(S1, S2, seed, work_box)
    else if have_uvbox_1 or have_uvbox_2:
        result = ISS_intersect_regions(S1, S2, ranges, work_box)
    else:
        result = ISS_intersect(S1, S2, work_box)

    if have_vector:
        select result branches near vector

    collect points
    for every curve segment:
        create trimmed curve
        attach to owner part
        write base curve and interval

    return point array + curve array + interval array + type array
```

### 17.2 求交引擎选择

```text
function IntersectCore(S1, S2, work_box):

    if both surfaces use special type:
        return IMM_intersect(S1, S2, work_box)

    if mixed/discrete representation:
        return IMS_intersect(S1, S2, work_box)

    return ISS_intersect(S1, S2, work_box)
```

### 17.3 ISS 入口

```text
function ISS_intersect(S1, S2, work_box):

    perform clash and surface-box rejection

    if analytic pair:
        result = dispatch_special_pair(S1, S2)
        if result is valid:
            return result

    if pipe case:
        return approximate_pipe_and_intersect()

    if extractable boundary/iso curve:
        return ICS_intersect(extracted_curve, other_surface)

    return intersect_generic(S1, S2, work_box)
```

### 17.4 通用交线追踪

```text
function intersect_generic(S1, S2, work_box):

    seeds = []

    for each analytic/known solution:
        add seeds

    build adaptive search tree

    seeds += find_boundary_seeds()
    seeds += find_singular_seeds()
    seeds += find_relaxed_svec_seeds()

    curves = []

    for seed in seeds:
        curve = march_until_terminator(seed)
        if curve is valid:
            curves.append(curve)

    rebuild/unlink curves to correct tree leaves

    for remaining branches:
        continue pursuit

    for pairs of curve endpoints:
        try conic connection
        try forward/backward marching
        if blocked by work box:
            enlarge box and try bridge

    remove curves already covered by other curves
    merge identical branches
    clip curves to surface and work range
    parameterise curves

    return bounded curves + points
```

### 17.5 单条曲线追踪

```text
function march_until_terminator(seed):

    p = project_seed_to_both_surfaces(seed)
    direction = orient(direction)

    loop:
        n1 = normal(S1, p)
        n2 = normal(S2, p)

        tangent = n1 cross n2
        if length(tangent) too small:
            handle_singularity(p)
            break

        tangent = normalize(tangent)
        step = choose_step_size(p, tangent)

        predicted = p + step * tangent
        corrected = correct_to_both_surfaces(predicted)

        if correction residual too large:
            reduce step and retry
            if still fails:
                break

        segment = make_segment(p, corrected)
        store_segment_in_leaf(segment)

        p = corrected
        direction = update_direction(direction, tangent)

        if reached(boundary or terminator or singularity):
            break

    return finish_curve_segments()
```

---

## 18. 误差与终止控制

算法中反复使用以下量：

```text
RES_linear_g
RES_linear_default_g
RES_underflow_root
RES_size_box
tolerance
```

主要用途：

```text
判断点是否位于曲线上
判断两条曲线端点是否重复
判断 box 是否退化
控制最小步长
控制曲面输出误差
判断分支是否合并
```

典型判断形式：

```text
surface residual <= tolerance

distance(point, curve) <= linear tolerance

length(surface1_normal cross surface2_normal) > root tolerance

curve_midpoint on existing curve
```

精度不足时采用：

```text
减小步长
增加细分
使用解析快速路径
切换 parameter-space 树
尝试正反向 marching
扩大到 10 倍工作 box
```

---

## 19. 不同曲面类型的实际策略

| 曲面组合 | 主要策略 |
|---|---|
| plane-plane | 二次精度叉乘，直接构造直线 |
| plane-sphere | 球心到平面的距离分类，得到 point/circle |
| plane-cylinder | 解析投影与圆锥曲线分类 |
| plane-cone | 解析圆锥曲线分类 |
| plane-torus | 解析/参数化分支 |
| cylinder-sphere | 解析方程求交 |
| two-spheres | 球-球解析关系 |
| torus-torus | 多分支专用解析处理 |
| pipe-pipe | pipe 近似与 marching |
| B-Spline-B-Spline | 搜索树 + seed + 数值追踪 |
| facet-analytic | IMS facet marching |
| facet-generic | 离散 marching + segment chain |

---

## 20. 为什么算法需要这么多阶段

两曲面求交不只是解一次方程，原因包括：

1. 曲面可能没有闭式方程。
2. B-Spline 参数域可能周期或退化。
3. 交线可能有多条。
4. 分支可能在小区域内靠得很近。
5. 存在切点、cusp 和多分支点。
6. 用户可能只看 UV 区域或 3D box。
7. 不同 seed 可能得到同一条曲线的重复结果。
8. 一条解析曲线可能只有部分区间有效。
9. 数值追踪容易跳过细小分支。
10. 边界附近可能出现伪缺口。

因此实际结构是：

```text
解析优先
  -> 区域/包围盒裁剪
  -> 搜索树分区
  -> 多来源 seed
  -> 预测-修正追踪
  -> 奇异点专门处理
  -> 缺口补全
  -> 重复合并
  -> 有界化和参数化
```

---

## 21. 实现对应关系

算法概念和二进制函数的对应关系：

| 算法阶段 | 主要函数 |
|---|---|
| 总入口 | `PK_SURF_intersect_surf` |
| 区域裁剪 | `QSU_reg_box`、`QSU_box`、`BOX_intersect_boxes` |
| 解析求交分派 | `ISS__seek_intersections` |
| 平面-平面 | `ISS__two_planes` |
| 一般回退 | `ISS__general` |
| 搜索树 | `ISS__implicit_tree_build`、`ISS__parametric_tree_build` |
| 初始追踪 | `ISS__initial_pursuit` |
| 分支/交叉补线 | `ISS__make_and_add_x`、`ISS__make_between` |
| 数值 marching | `march_the_curve`、`ISS__pursue_the_curve` |
| 奇异点 | `ISS__process_sings` |
| 曲线瘦身 | `ISS__thin_out_curves` |
| 重复合并 | `ISS__merge_possible_duplicates` |
| 有界曲线 | `ISS__make_bounded_curves`、`ISS__between_bound` |
| 结果输出 | `MDU_write_trimmed_curve`、`PKU_TRCURVE_untrim` |

---

## 22. 结论

可以把这个求交器概括成：

> 先用解析公式和专用曲面算法快速得到精确交线；无法直接求出时，将曲面划分到局部搜索树中，从解析解、边界、奇异点和 relaxed surface-vector 获得多个 seed，再用“切向预测 + 曲面关系修正”的数值 marching 追踪交线；随后通过奇异点处理、缺口补全、曲线瘦身和重复合并得到稳定的有界曲线，最后参数化并输出基础曲线、区间及离散交点。

这是一种：

```text
解析优先
+ 分层区域搜索
+ 多 seed 数值追踪
+ 奇异分支处理
+ 全局去重
```

的混合式曲面求交架构。
