# 样条曲面求交算法

> Typora 渲染说明：本文公式统一使用 `$$...$$` 块公式和 `$...$` 行内公式。若行内公式仍不显示，请在 Typora 中启用 `Preferences → Markdown → Inline Math`。

## 阅读前名词解释

### 1. 曲面、样条和参数

| 名词 | 含义 |
|---|---|
| 曲面 | 三维空间中的二维几何对象，局部可以写成坐标关于两个参数的函数。 |
| 参数曲面 | 用两个参数 $(u,v)$ 表示的曲面，例如 $S(u,v)$。 |
| 参数域 | 曲面的有效参数范围，例如 $[u_{\min},u_{\max}]\times[v_{\min},v_{\max}]$。 |
| 参数空间 / p-space / UV space | 用 $(u,v)$ 坐标描述曲面的二维空间，不是最终三维形状空间。 |
| 空间 / model space | $(x,y,z)$ 三维空间。 |
| patch | 一个局部参数矩形和其对应的曲面片。一个样条曲面可以由多个 patch 组成。 |
| B-Spline 曲面 | 使用 B-Spline 基函数和控制点定义的参数曲面。 |
| NURBS | 非均匀有理 B-Spline。除控制点和节点向量外，还带权重。 |
| 控制点 | 控制网格上的三维点，不完全等同于曲面上的点，用于决定曲面形状。 |
| 控制网格 | 控制点组成的二维网格。 |
| 权重 | NURBS 控制点的缩放值。不同权重使曲面具有有理形式。 |
| 节点向量 | B-Spline 参数轴上的非递减参数序列，决定基函数形状和 patch 分段。 |
| 次数 / order / degree | B-Spline 基函数的多项式次数。代码中的 degree 与数学上的 degree 对应。 |
| 基函数 | 用节点向量定义的一组局部多项式函数，控制点通过这些函数混合成曲面。 |
| 周期曲面 | 参数方向首尾相接的曲面，例如圆柱的周向。周期参数需要先 wrap 才能查树。 |
| 有理曲面 | 控制点带权重的曲面，也就是 NURBS 形式。 |
| spun surface | 由曲线绕轴旋转生成的曲面，通常表示回转类几何。 |
| swept surface | 由轮廓沿路径扫掠生成的曲面。 |
| degenerate point / 退化点 | 曲面点、切向或参数化失去正常独立性的位置，例如球极点或节点区间长度为零的位置。 |
| 曲面法向 | 与曲面局部切平面垂直的方向向量。 |
| 曲面切向量 | 参数曲面对参数 $u$ 或 $v$ 的偏导，例如 $S_u$、$S_v$。 |

### 2. 点、向量和参数记录

| 名词 | 含义 |
|---|---|
| pvec | 三维空间位置向量，即通常意义上的点坐标 $(x,y,z)$。 |
| svec | surface vector，曲面局部向量。通常同时携带空间点、所属曲面、参数 $(u,v)$、切向或局部几何信息。 |
| hvec | 代码中的方向/追踪辅助向量，主要用在 stop hvec、分支方向、奇异点方向等搜索状态中。 |
| tangent | 切线或切向。两曲面求交时通常由 $n_1\times n_2$ 得到。 |
| normal | 法向。 |
| seed | 数值追踪的初始解或候选起点。 |
| relaxed svec | 尚未精确满足两张曲面方程、但足够接近交线并可用于开始追踪的曲面向量。 |
| work box | 当前求交允许搜索的三维工作盒。 |
| UV box | 曲面参数空间中的矩形范围。 |
| 3D box | $(x_{\min},x_{\max})$、$(y_{\min},y_{\max})$、$(z_{\min},z_{\max})$ 定义的轴对齐包围盒。 |
| AABB | Axis-Aligned Bounding Box，轴对齐包围盒。 |
| nabox | 与模型方向相关的非对齐包围盒或定向包围盒。 |

### 3. 方程和数值计算

| 名词 | 含义 |
|---|---|
| 约束方程 | 要求某个量等于零的方程。两曲面求交的约束是 $S_1-S_2=0$。 |
| residual / 残差 | 当前近似解代入约束后剩余的误差。残差越接近零，解越精确。 |
| 雅可比矩阵 | 方程组对全部未知参数的一阶偏导矩阵。本文中是 $3\times4$ 矩阵。 |
| 零空间 | 雅可比矩阵中所有被映射到零的方向。正则交点的零空间是一维，对应该交线的切向。 |
| 预测—修正 | 先沿切向走一步叫预测，再通过曲面约束把点拉回两张曲面上叫修正。 |
| predictor-corrector | 预测—修正的英文名称。 |
| 步长 $h$ | 每次沿切向前进的长度。 |
| 自适应步长 | 根据曲率、残差、叶尺寸和奇异点距离动态增大或减小步长。 |
| 收敛 | 数值迭代的误差逐步变小并满足容差。 |
| 迭代 | 反复执行预测、修正，直到找到满足条件的下一个点。 |

### 4. 拓扑结构

| 名词 | 含义 |
|---|---|
| B-Rep | Boundary Representation，边界表示。用顶点、边、面、壳等拓扑关系描述实体边界。 |
| body | 一个完整的几何体对象。 |
| solid body | 有封闭体积的实体，例如块体、球体。 |
| sheet body | 没有体积的薄片或开放壳体。 |
| wire body | 只由边和顶点组成的线框体。 |
| acorn | 内核中的初始退化种子体，用于逐步构造完整拓扑。 |
| region | 一个材料区域，可以理解为实体内部或 void 区域。 |
| shell | 一组 face 构成的边界壳。实体外部和空腔都可以由 shell 表示。 |
| face | 曲面上被 loop 限定的二维拓扑区域。 |
| surface | face 背后的连续参数几何。一个 face 引用一张 surface。 |
| loop | face 上的一条闭合边界环，由 fin 组成。 |
| fin / half-edge | 一次有方向的边使用。闭合流形边通常有两个 fin，分别属于相邻两个 face。 |
| edge | 两个顶点之间的拓扑边。 |
| vertex | 拓扑顶点。 |
| manifold / 流形 | 每个点局部都接近半空间或欧氏空间，没有多余自接触分支。 |
| non-manifold / 非流形 | 一个边包含多于两个面、一个顶点包含多个独立局部分支等状态。 |
| lump | 一个拓扑和空间上连通的区域块，后续会成为一个独立 body。 |
| owner | 几何对象所属的 body/part。 |
| partition | Parasolid 的隔离工作空间，几何对象通常只能在允许的 partition 内操作。 |

### 5. 求交结果和曲线

| 名词 | 含义 |
|---|---|
| trivial intersection | 只有相离、相切或重合等不需要复杂追踪的情况。 |
| 正则交点 | 两张曲面法向不平行、切向可以正常计算的一类交点。 |
| 奇异点 / singular point | 法向叉乘为零、切向不唯一或参数化退化的点。 |
| 切点 / tangent point | 两张曲面局部相切，交线切向消失的点。 |
| cusp / 尖点 | 局部曲线方向反转或产生尖角的奇异点。 |
| 分支点 | 多条交线分支共用的点。 |
| gloop | 闭合环形缺口或自闭合环附近的一类特殊 imprint 情况。 |
| spur | 从曲线上伸出的短毛刺分支。 |
| gap | 两段本应连接的曲线之间的小缺口。 |
| terminator | 使当前追踪停止的边界、交点、奇异点或限制条件。 |
| boundary data | 在曲面/参数域/工作盒边界上找到的点和追踪数据。 |
| chart | 一段局部参数化曲线表示。一个完整几何交线可能由多个 chart 拼接。 |
| cvec | 内部局部曲线向量/曲线段结构，包含参数化曲线和区间信息。 |
| B curve | 内部 B-Spline 曲线或可转换为 B 曲线的局部曲线。 |
| bounded curve | 已裁剪到有效参数区间的有界曲线。 |
| base curve | 未裁剪的基础曲线。 |
| trimmed curve | 基础曲线加一个有效参数区间形成的裁剪曲线。 |
| parametrisation / 参数化 | 给曲线点分配参数 $t$ 的过程。它决定方向、端点和区间。 |
| duplicate curve | 不同 seed 或不同搜索分支得到的同一条几何曲线。 |
| chart merging | 把相邻或重复的局部曲线 chart 合并成一个稳定参数化曲线。 |

### 6. 搜索树和算法结构

| 名词 | 含义 |
|---|---|
| search tree | 把参数域或三维空间递归切成小块的数据结构。 |
| node | 搜索树节点。 |
| leaf | 搜索树最末级的小区域，在叶片内做局部求交。 |
| root | 搜索树根节点，通常对应整个参数域或工作盒。 |
| subdivision | 把一个区域继续切成两个或更多小块。 |
| stop callback | 判断当前搜索区域是否还应继续细分的回调函数。 |
| pruning / 剪枝 | 根据包围盒或几何关系删除不可能产生交线的区域。 |
| flood-fill | 从一个 face 出发沿邻接 face 扩散，直到没有新 face 可访问。 |
| colouring | 用内部颜色编号表示 region 的 target/tool、inside/outside 或 selected 状态，不是显示颜色。 |
| queue | 广度优先搜索使用的工作队列。 |
| branch | 一条候选交线分支，不是一个编程分支语句。 |

### 7. 布尔操作相关

| 名词 | 含义 |
|---|---|
| target body | 布尔操作的被修改主体。 |
| tool body | 用于与 target 做集合运算的工具体。 |
| UNION | 并集，保留两体材料。 |
| SUBTRACT | 差集，从 target 中删去 tool 材料。 |
| INTERSECT | 交集，只保留两者共有材料。 |
| imprint | 把求交得到的曲线刻到 face 的 loop/fin/edge 拓扑中。 |
| matched region | 已经判定属于相同、重合或对应关系的 face/region pair。 |
| region selection | 根据 target/tool 内外状态选择最终需要保留的 face region。 |
| rubber face | 临时补面，用于封闭开放 sheet，使布尔计算可以按统一流程分类。最终会删除。 |
| material side | 曲面哪一侧被视为有材料。改变 material side 相当于正负体/补集方向变化。 |
| fence | 把布尔计算限制在一侧或指定拓扑集合。 |
| pruning | 布尔后删除没有最终材料的 face/region。 |
| selective merge | 只对符合条件的拓扑合并。 |
| merge tool | 将多个工具体先做某种合并，再执行主布尔。 |
| no effect | 输入不会改变 target，操作没有实际几何效果。 |
| imprint only | 只留下 imprint 结果，不进行区域删除/重建。 |
| relink | 区域选择后，把 face、shell、region 重新连接到合法 body 结构。 |
| disjoin | 把同一临时 body 中互不连通的多个块拆成独立 body。 |

### 8. 误差和精度

| 名词 | 含义 |
|---|---|
| tolerance | 数值误差上限。 |
| linear tolerance | 距离、长度、三维坐标使用的线性容差。 |
| angular tolerance | 角度方向使用的容差。 |
| `RES_linear_g` | 当前线程的线性工作精度/最小判定尺度。 |
| `RES_linear_default_g` | 默认线性精度。 |
| `RES_underflow_root` | 判定极小量、近零点、计算下溢时使用的根阈值。 |
| `RES_size_box` | 当前模型/工作盒尺度，决定叶尺寸、扩展盒和数值尺度。 |
| residual threshold | 预测修正后的残差停止阈值。 |
| tangent threshold | 判断 $n_1\times n_2$ 是否退化到奇异点的阈值。 |
| step limit | 最小/最大 marching 步长限制。 |

### 9. 函数前缀缩写

这些前缀主要表示二进制模块分类，不一定是官方英文全称展开：

| 前缀 | 本文中的含义 |
|---|---|
| `PK_` | Parasolid 公共 API。 |
| `PKU_` | 公共 API 的工具、检查、报告和参数转换。 |
| `BOO_` / `BOO__` | Boolean 布尔运算模块。 |
| `EUL_` | Euler 拓扑操作模块。 |
| `MOD_` | 模型修改、附着、归属、日志等操作。 |
| `MDU_` | 模型数据处理和内部几何/拓扑工具。 |
| `DS_` | 内部节点、数据结构和临时节点管理。 |
| `QSU_` | Query Surface，曲面查询，包括求值、法向、参数分类和包围盒。 |
| `QCU_` | Query Curve，曲线查询，包括参数化、切向、曲率和包围盒。 |
| `QTP_` | Query Topology，拓扑查询，如 face 的曲面、loop、edge 和 body 类型。 |
| `REL_` | Relation，曲面/曲线局部关系和约束求解。 |
| `CNS_` | 曲线相关构造/查询模块，本文中用于提取和边界化曲线。 |
| `COI_` | 曲面对、曲线和点之间的一致性/重合/关系判断模块。 |
| `ICS_` | Curve-Surface Intersection，曲线与曲面求交。 |
| `ISS_` / `ISS__` | Surface-Surface Intersection，样条曲面求交子系统。 |
| `IMM_` / `UTL_IMM_` | 特殊/专用曲面求交路径。 |
| `IMS_` | Mixed/facet Surface 求交子系统。 |
| `PWL_` | Pipe/polyline 近似相关模块。 |
| `BOX_` | 包围盒计算与碰撞。 |
| `HAS_` | 空间索引/哈希容器相关操作。 |
| `LIS_` | 通用 list 容器操作。 |
| `PTH_` | 线程和并行调用。 |
| `ERR_` | 错误、异常栈和报告。 |
| `VER_` / `DS_from_version` | 版本兼容开关。 |

### 10. 阅读本文时最容易混淆的词

```text
surface ≠ face
```

- `surface` 是连续几何；
- `face` 是 surface 上的拓扑区域。

```text
parameter space ≠ model space
```

- 参数空间使用 $(u,v)$；
- 模型空间使用 $(x,y,z)$。

```text
seed ≠ final intersection point
```

- seed 只是追踪起点，可能仍有残差；
- final point 是经过修正和筛选后的结果。

```text
curve branch ≠ programming branch
```

- 这里的 branch 是一条交线分支。

```text
colour ≠ display colour
```

- colour 是布尔区域分类编号。

```text
imprint ≠ entity attachment
```

- imprint 表示把交线真正切分并写入 face/loop/edge 拓扑。

```text
boundary ≠ only face boundary
```

- boundary 可能是 UV 区域边界、work box 边界、face 边界或参数域边界。

```text
trimmed curve ≠ independent new geometric curve
```

- trimmed curve 通常是“基础曲线 + 参数区间”。

## 1. 文档范围

本文根据 `PK_SURF_intersect_surf`、ISS 曲面求交子系统、`ISS__general` 以及布尔面-面 intersection 的反向分析结果，整理样条曲面求交算法。

这里的“样条曲面”主要指：

- 多项式 B-Spline 曲面；
- NURBS/有理 B-Spline 曲面；
- patch/parametric surface；
- 由 spun/swept 操作生成、最终以样条形式表示的曲面；
- 带周期、退化边界或非均匀节点区间的曲面。

不包含单独的 facet mesh 求交算法；离散 facet 使用 IMS 子系统，和本文的 ISS 样条路径分开。

---

## 2. 输入和输出

### 2.1 输入曲面

两张参数曲面：

$$
S_1(u,v)
$$

$$
S_2(s,t)
$$

每张曲面包含：

```text
节点向量
阶数/次数
控制点
可选权重
u/v 参数域
周期标志
退化 patch 信息
曲面 tolerance
所属 face 的参数边界
```

典型 NURBS 表示：

$$
S(u,v)=
\frac{
\sum_{i=0}^{n}\sum_{j=0}^{m}
N_{i,p}(u)N_{j,q}(v)w_{ij}P_{ij}
}{
\sum_{i=0}^{n}\sum_{j=0}^{m}
N_{i,p}(u)N_{j,q}(v)w_{ij}
}
$$

其中：

- $P_{ij}$：控制点；
- $w_{ij}$：权重；
- $N_{i,p}$、$N_{j,q}$：B-Spline 基函数；
- $(u,v)$：曲面参数。

### 2.2 输出

算法输出：

```text
离散交点
一条或多条交线
每条交线在基础曲线上的有效参数区间
交线分类
可选拓扑追踪关系
```

在 B-Rep 布尔环境中，交线还会被 imprint 到 face，再用于 region 分类。

---

## 3. 数学问题

### 3.1 参数空间方程

两张参数样条曲面求交，需要求解：

$$
R(u,v,s,t)=S_1(u,v)-S_2(s,t)=0
$$

其中：

```text
未知量: u, v, s, t
方程数: 3
自由度数: 1
```

因此正则解集是四维参数空间中的一条曲线，映射到三维空间后成为空间交线。

### 3.2 法向和空间切向

在点 $p$ 处：

$$
n_1=
\frac{S_{1,u}\times S_{1,v}}
{\lVert S_{1,u}\times S_{1,v}\rVert}
$$

$$
n_2=
\frac{S_{2,s}\times S_{2,t}}
{\lVert S_{2,s}\times S_{2,t}\rVert}
$$

若两曲面在该点正则且不平行：

$$
T=n_1\times n_2
$$

$T$ 是空间交线切向。

当：

$$
\lVert T\rVert\approx 0
$$

时，该点属于以下情况之一：

```text
两曲面相切
孤立接触点
尖点
多分支交点
退化参数点
法向无法定义的奇异边界
```

此时不能直接使用普通切线追踪。

### 3.3 参数空间切向

令四个参数组成：

$$
x=(u,v,s,t)
$$

雅可比矩阵：

$$
J(x)=
\begin{bmatrix}
\frac{\partial S_1}{\partial u} &
\frac{\partial S_1}{\partial v} &
-\frac{\partial S_2}{\partial s} &
-\frac{\partial S_2}{\partial t}
\end{bmatrix}
$$

正则点处 $J$ 的秩为 3，其零空间是一维。零向量就是参数空间交线切向。

这等价于空间中的：

$$
T=n_1\times n_2
$$

---

## 4. 算法总体结构

```text
两张样条曲面及区域限制
│
├─ 1. 参数和区域检查
├─ 2. 三维/参数包围盒快速排除
├─ 3. 特殊曲面关系和解析快速路径
├─ 4. 建立参数域或三维搜索树
├─ 5. 产生初始 seeds/terminators
├─ 6. 预测—修正数值追踪
├─ 7. 奇异点分类与分支处理
├─ 8. 缺口补全与交叉桥接
├─ 9. 曲线瘦身、重复合并
├─ 10. 裁剪为有界曲线
├─ 11. 参数化、输出
└─ 12. 布尔场景下 imprint 到面拓扑
```

---

## 5. 输入预处理

### 5.1 Face/区域限制

布尔操作中传入的不一定是完整无限曲面，而是 face 对应的局部参数矩形：

$$
[u_{\min},u_{\max}]\times[v_{\min},v_{\max}]
$$

和另一个：

$$
[s_{\min},s_{\max}]\times[t_{\min},t_{\max}]
$$

此外还有三维 work box。

算法先计算：

```text
曲面 1 参数盒的 3D box
曲面 2 参数盒的 3D box
用户可选 3D box
face 自身 box
```

然后做：

```text
BOX_intersect_boxes
```

任一 box 不相交，直接返回无交。

### 5.2 参数范围规范化

样条曲面参数域可能：

- 非零起点；
- 非均匀节点；
- 周期；
- 反向参数；
- 退化区间。

算法用：

```text
QSU_classify_p_space
QSU_parameterise_svec
QSU_parm_within_interval
QSU_extended_p_range
```

处理参数范围。

对周期方向执行 wrap：

$$
u \leftarrow u+k(u_{\max}-u_{\min})
$$

使参数落在搜索树叶节点范围内。

### 5.3 曲面关系初判

在正式数值计算前调用：

```text
COI_surface_surface
COI_surface_box
COI_clash_surfaces
```

判断：

```text
相离
相切
普通横穿
重合/共曲面
参数边界重合
```

若两张 face 属于同一个底层曲面且边界已重合：

```text
BOO__coi_surfaces
```

会直接把 face-pair 标记为 matched/coincident，避免重复求交。

---

## 6. 快速路径

通用数值追踪之前，算法优先尝试低成本方法。

### 6.1 可提取边界/等参曲线

样条曲面可以被精确取出一部分边界曲线或等参曲线：

```text
CNS_extracted_curve
CNS_bound_whole_curve
```

然后求曲线与另一样条曲面的交段：

```text
ICS_intersect
```

优势：

```text
一维曲线求交比二维曲面数值追踪稳定
能精确处理 patch 边界
能自然得到区间端点
适合 face/UV 边界交集
```

### 6.2 Pipe/螺旋等特殊形式

某些样条曲面虽然内部存储为 B-Surface，但带有：

```text
helical form
pipe approximation
planar form
```

可先调用：

```text
QSU_b_surf_is_helix
QSU_b_surf_ask_helical_form
PWL_approximate_pipe
PWL_ipp_intersect
```

如果快速路径不能给出足够稳定的完整交线，再回到通用 ISS。

---

## 7. 搜索树

样条曲面求交可能出现多条距离很近的交线，不能直接在整个参数域上用统一初始步长 marching。

因此算法先建立局部搜索区域。

### 7.1 参数空间树

对于 B-Spline 曲面，参数空间树更常见。

树节点表示：

```text
u ∈ [u0,u1]
v ∈ [v0,v1]
```

节点可依据：

```text
B-Spline 节点区间
控制网格
patch 边界
局部 evaluator
```

建立。

对应函数：

```text
ISS__parametric_tree_build
ISS__pe_tree_stopper
ISS__parametric_tree_stopper
combine_trees
```

每个叶节点保存：

```text
参数矩形
对应三维 box
局部曲面数据
候选曲线/terminator 数据
```

### 7.2 三维隐式树

另一条路径是在三维 work box 上直接建自适应树：

```text
ISS__implicit_tree_build
ISS__tree_stopper
```

流程：

1. 对当前 box 调用 stopping callback。
2. 若需要细分，选最长轴：$axis=\arg\max(\text{len}_x,\text{len}_y,\text{len}_z)$。

3. 在轴中点切成两个子 box。
4. 递归处理两个子 box。
5. 若只有一个子 box 有交线可能，提升该子树。
6. 两个子 box 都必须保留时，当前节点成为分支。

这种树适合直接对空间交线搜索和 boundary/terminator 检测。

### 7.3 点定位

`pvec` 使用三维 box 定位：

```text
ISS__leaf_containing_pvec
```

`svec` 先求曲面参数，再查参数树：

```text
ISS__leaf_containing_svec
QSU_parameterise_svec
```

如果参数是周期性的，在查树前先 wrap。

---

## 8. 局部关系模型

### 8.1 从空间点估计曲面参数

输入一个 pvec $p$，算法需要估计它在样条曲面上的 $(u,v)$ 和局部导数。

对应：

```text
REL_prepare_su_ests_from_pvec
REL__estimate_surface_gpm
QSU_svec_at_parms
```

对 B-Spline 曲面，估计器会根据：

```text
节点区间
控制点
权重
当前近似参数
```

做局部参数搜索/迭代。

### 8.2 双曲面局部关系

对两张曲面分别得到局部模型后：

```text
REL_to_two_surfaces
```

建立：

```text
S1(u,v) - S2(s,t) = 0
```

的局部关系。

具体数值形式可能是：

```text
局部隐式近似
局部多项式方程
局部参数关系
```

`REL` 层负责给上层 marching 提供可迭代的一步和曲线生成。

---

## 9. Seeds 和 Terminators

### 9.1 Seeds

数值追踪从一个或多个 seed 开始。来源包括：

```text
解析/特殊三角组合的解
face 边界交点
UV 区域边界交点
work box 边界交点
已有 edge 与另一曲面的交点
曲线-曲线交点
曲率奇异点
切点
relaxed surface-vector
用户指定 vector
```

对两个样条曲面，最常用的是：

```text
参数域/三维 box 边界交点
relaxed svec
saved terminators
```

### 9.2 `ISS__seek_intersections`

```text
ISS__seek_intersections
```

负责首轮寻找：

```text
已知交点
边界交点
切向/相切候选
可解析分支
第一段有界曲线
```

对于普通 B-Spline-B-Spline 组合，如果 specialized dispatcher 中没有专用公式，则进入：

```text
ISS__general
```

### 9.3 Terminator

终止条件包括：

```text
到达 face/UV 边界
到达 work box 边界
到达已知交点
到达奇异点
到达已有曲线
切线接近零
步长/残差达到限制
```

`ISS__store_known_terminators` 把边界和已有的停止点写入终止条件列表。

---

## 10. 预测—修正追踪

### 10.1 预测

当前点：

$$
p_k
$$

当前两张曲面法向：

$$
n_{1,k},\quad n_{2,k}
$$

切向：

$$
T_k=\frac{n_{1,k}\times n_{2,k}}
{\lVert n_{1,k}\times n_{2,k}\rVert}
$$

预测点：

$$
p^*=p_k+hT_k
$$

其中 $h$ 是自适应步长。

### 10.2 修正

预测点一般不再精确位于两张曲面上，需要求修正 $\delta p$，使：

$$
S_1(u+\delta u,v+\delta v)
-
S_2(s+\delta s,t+\delta t)
\approx 0
$$

或等价地，让修正后的点同时满足两张曲面的局部关系。

可写成局部线性化：

$$
J\delta x=-R
$$

其中：

$$
\delta x=(\delta u,\delta v,\delta s,\delta t)
$$

因为 $J$ 是 $3\times4$，通常取最小范数解：

$$
\delta x=-J^T(JJ^T)^{-1}R
$$

如果限制在空间法向平面内，也可写成：

$$
\Delta p\in \operatorname{span}(n_1,n_2)
$$

并要求修正后重新投影到两张曲面。

> 逆向结果确认了 `REL_prepare_su_ests_from_pvec`、`REL_step_from_svec`、`REL_to_two_surfaces` 的职责和调用关系，但没有逐条还原 REL 内部的全部牛顿/雅可比系数。上面的方程是算法等价描述。

### 10.3 自适应步长

步长会按以下因素变化：

```text
叶节点尺寸
局部曲率
切线变化角
修正残差
两张曲面的尺度
距离边界/奇异点/null 法向的距离
历史步长
```

典型规则：

```text
残差变大        -> 步长减半
切线转动过大    -> 步长减半
当前叶较小      -> 限制步长不超过叶尺寸的一部分
切线接近零      -> 进入奇异点处理
连续成功        -> 允许适度增大步长
```

### 10.4 曲线段

每次成功预测和修正后：

$$
p_k\rightarrow p_{k+1}
$$

形成一个局部曲线段，并写入对应的搜索树叶。

局部数据保存：

```text
起点/终点
参数 (u,v,s,t)
切向
所属叶
原 face/body 标记
```

---

## 11. 节点移动与分支管理

### 11.1 曲线跨叶

曲线接近叶边界时：

```text
ISS__ripple_b_curve
MAR_control(..., knocking_leaves, ...)
```

把曲线段移动到相邻叶：

```text
当前 leaf -> neighbour leaf
```

避免一条连续曲线被搜索树切碎或挂到错误区域。

### 11.2 重新验证已有曲线

新 seed/分支出现后，旧曲线的分类可能发生变化：

```text
ISS__shake_the_tree
```

对每个候选：

1. 从当前叶重新读取曲面点/法向；
2. 用 `REL_prepare_su_ests_from_pvec` 重建局部曲面关系；
3. 用 `REL_step_from_svec` 走一步；
4. 用 `REL_to_two_surfaces` 验证仍同时位于两张曲面上；
5. 查找新叶；
6. 若超出 box，则 `BOX_extend_box_by_point`；
7. 继续 `ISS__pursue_relaxed_svecs`。

---

## 12. 奇异点

### 12.1 触发条件

当以下量低于局部容差时：

$$
\lVert n_1\times n_2\rVert
$$

进入奇异处理。

同时还会检测：

```text
曲面自身退化
节点区间退化
一阶导数为零
参数边界接触
切线与边界相切
多条曲线共点
非流形接触
```

### 12.2 `ISS__process_sings`

主要子步骤：

```text
QSU_classify_sing
QSU_topol_sings
ISS__p_sings_hvecs
ISS__pe_sings_hvecs
ISS__two_sings_hvecs
ISS__analyse_n_sing
ISS__purge_sings
```

分类：

```text
普通切点
孤立接触
cusp
非流形分支点
边界奇异
多重接触
伪奇异
```

### 12.3 奇异点分支

在奇异点附近，不能只用一条 $n_1\times n_2$ 切线。

算法会：

1. 枚举多个局部切向；
2. 生成多个 svec/pvec；
3. 对每个方向开始小步长追踪；
4. 将成功分支登记；
5. 合并来自不同 seed 的相同分支；
6. 删除不能延伸的伪分支。

---

## 13. 新/旧两套搜索流程

通用入口根据版本和曲面性质在两条路线中选择。

### 13.1 旧/隐式路线

```text
ISS__general
├─ ISS__implicit_tree_build
├─ ISS__locate_boundary_data
├─ ISS__store_known_terminators
├─ ISS__initial_pursuit
├─ ISS__shake_the_tree
├─ ISS__make_and_add_x
├─ ISS__marching_required
├─ ISS__thin_out_curves
├─ ISS__make_between
└─ ISS__merge_possible_duplicates
```

特点：

```text
三维 box 树 + implicit 搜索
terminator/relaxed svec 驱动
显式 gap fill 和 duplicate merge
```

### 13.2 新/phase 路线

```text
ISS__oversee_search
├─ ISS__seek_intersections
├─ ISS__process_sings
├─ ISS__phase2
├─ ISS__phase3
└─ ISS__make_bounded_curves
```

`ISS__phase2`：

```text
建立 surface tree
预处理 seed
识别参数空间不连续
找曲率奇异处
增加内部 pvec
追踪边界数据
```

`ISS__phase3`：

```text
建立 parameter tree
简化/筛选 parameter tree
追踪 relaxed svec
追踪 terminator
处理 pvec 之间的曲线
处理已有 curve chain
```

新路线更偏向参数空间分支追踪，旧路线更偏向三维隐式搜索和显式 gap fill。

---

## 14. 缺口补全

初始追踪会产生多个局部曲线段：

$$
C_1,C_2,\ldots,C_n
$$

算法在以下位置可能留有缺口：

```text
搜索树叶边界
work box 边界
相切点附近
多分支点附近
参数不连续点
两条边界的连接处
```

### 14.1 是否需要继续 marching

`ISS__marching_required`：

1. 取两个待连接端点的中点：$m=\frac{p_1+p_2}{2}$。

2. 调用：

   ```text
   COI_pvec_curve(m, existing_curve)
   ```

3. 若已有曲线覆盖 midpoint，则无需重新 marching；
4. 否则需要补线。

### 14.2 曲线瘦身

`ISS__thin_out_curves`：

```text
检查候选曲线中点是否已被其他曲线覆盖
检查候选端点是否与已知链重合
删除冗余候选
```

### 14.3 连接两个端点

`ISS__make_between`：

```text
选择辅助分支
  -> ISS__conic_analysis 尝试解析连接
  -> march_the_curve 正向
  -> march_the_curve 反向
  -> 反转曲线统一方向
  -> 失败时扩大 box
  -> ISS__make_and_add_x 做桥接
```

解析连接也可能得到：

```text
直线
圆
椭圆
其他二次曲线
```

### 14.4 `ISS__make_and_add_x`

用于在两分支点/交点间补曲线：

```text
检查 midpoint 是否在已有 branch
  -> 在 branch 内查已有 curve
  -> 不在 branch 内时尝试 conic analysis
  -> find_the_curve
  -> ISS__unite_charts
  -> ISS__append_curve
  -> ISS__add_to_singularities
```

---

## 15. 曲线图（chart）合并

局部 marching 得到的是 cvec/chart，可能同一条几何曲线被切成许多段。

合并时要区分：

### 15.1 端点和参数连续

两段曲线：

```text
A: [t0,t1]
B: [t2,t3]
```

若端点距离在 `RES_linear_g` 内，且一阶导数方向一致：

```text
合并 chart / 参数化连续
```

### 15.2 几何重复

对两条候选曲线：

$$
C_a=(a_0,a_1),\qquad C_b=(b_0,b_1)
$$

比较四种端点组合：

$$
\lVert a_0-b_0\rVert,\quad
\lVert a_0-b_1\rVert,\quad
\lVert a_1-b_0\rVert,\quad
\lVert a_1-b_1\rVert
$$

若端点接近，再检查公共点是否位于另一条曲线上：

```text
COI_pvec_curve(endpoint, other_curve)
```

确认重复后：

```text
合并 bounded-curve 引用
删除重复 cvec
删除旧 chart
保留一个参数化
```

---

## 16. 有界化和参数化

### 16.1 有界化

曲面交线只保留 face 或 work box 内的部分：

```text
ISS__make_bounded_curves
ISS__between_bound
```

输入：

```text
局部曲线链
UV box
3D work box
surface boundary
terminators
```

输出：

```text
bounded curve
start/end 参数
start/end 3D 点
```

### 16.2 规范化参数

```text
QCU_parameterise_cvec
QCU_cvec_at_parm
QCU_tangent
QCU_curvature
```

用于：

```text
让参数单调
统一曲线方向
计算局部切向/曲率
连接相邻 chart
建立 trimmed curve
```

---

## 17. 布尔场景：Imprint

在 `PK_BODY_boolean_2` 中，样条求交不是最终目的。交线要刻到 face 拓扑上。

### 17.1 面面求交入口

`BOO__face_face` 对两张 face：

```text
取 face 的底层样条曲面
取两个参数矩形
调 ISS_intersect_regions
```

### 17.2 补入已有边界

```text
get_given_curves
ICS_intersect
```

求 face 已有边界曲线与另一张样条曲面的交段。

### 17.3 曲线-曲线交点

```text
DIS_curve_curve
```

求新交线、face 边界和已有 imprint 边之间的交点。

### 17.4 写入 B-Rep

```text
imprint_segments
  -> QCU_parameterise_cvec
  -> IMP_imprint_face
  -> IMP_imprint_edge
  -> chain_intervals
```

新增：

```text
imprint edge
imprint vertex
新的 loop/fin 分段
```

然后：

```text
BOO__pre_colour
```

在 imprint 后通过 face 邻接 flood-fill 判断每个区域的 target/tool inside/outside。

---

## 18. 容差和数值尺度

主要使用：

```text
RES_linear_default_g
RES_linear_g
RES_underflow_root
RES_size_box
surfaces tolerance
face tolerance
```

### 18.1 曲线/曲面匹配

```text
distance(point, surface) <= tolerance
distance(point, curve) <= linear tolerance
|S1-S2| residual <= tolerance
```

### 18.2 切向判定

```text
||n1 x n2|| > underflow/root tolerance
```

低于阈值表示切线退化、相切或奇异。

### 18.3 step 失败

```text
reduce step
try opposite direction
continue from other endpoint
expand box when near work box
if still fails, mark terminator/error
```

---

## 19. 算法复杂度

设：

```text
N1 = 样条曲面 1 的局部 patch/叶数
N2 = 样条曲面 2 的局部 patch/叶数
K  = 交线采样段数
S  = seed 数
```

最坏情况：

$$
O(N_1N_2)
$$

用于面/叶候选比较。

空间树和包围盒过滤后，通常只需检查：

$$
O(\text{局部重叠叶对})
$$

数值追踪成本：

$$
O(S \cdot K)
$$

但实际受：

```text
交线长度
局部曲率
奇异分支数量
步长
搜索树深度
```

影响。

---

## 20. 失败和退化情况

### 20.1 重合曲面

交线退化为二维公共区域，不再是一条曲线。

算法先通过：

```text
COI_surface_surface
BOO__coi_surfaces
```

标记 coincident face/region，再比较边界，而不是盲目 marching。

### 20.2 相切

$$
n_1\times n_2\approx 0
$$

普通 marching 可能一步跳到另一分支。必须调用奇异点处理，生成多方向 seed。

### 20.3 退化参数点

样条曲面在 pole/退化边可能出现：

```text
S_u x S_v = 0
完全重合的控制点
节点区间零长度
NURBS 权重异常
```

算法会用 `QSU_classify_p_space`、`QSU_2normals` 和 `ISS__is_under_surf` 等判断，并跳过无效参数。

### 20.4 窄小交线

如果交线很短，可能：

```text
被包围盒误排除
被 midpoint duplicate test 删除
在相切点附近无法稳定 marching
```

因此使用 underflow root、多 seed 和专门 singular processing。

---

## 21. 伪代码

### 21.1 顶层

```text
function IntersectSplineSurfaces(S1, S2, uv1, uv2, work_box):

    if boxes(uv1,uv2,work_box) do not overlap:
        return empty

    relation = classify_surface_pair(S1, S2)

    if surfaces coincident:
        return coincident_region_result

    if special fast path exists:
        result = try_special_intersection(S1, S2, uv1, uv2)
        if result is complete:
            return result

    result = generic_spline_intersection(
        S1, S2, uv1, uv2, work_box
    )

    result = clip_to_ranges(result, uv1, uv2, work_box)
    result = remove_duplicates(result)
    return parameterise(result)
```

### 21.2 通用样条路径

```text
function generic_spline_intersection(S1, S2, uv1, uv2, box):

    build 3D and/or parameter-space search tree

    seeds = []
    seeds += stored_terminators
    seeds += boundary_seeds
    seeds += curve_surface_intersections
    seeds += singular_seeds
    seeds += relaxed_svecs

    curves = []

    for seed in seeds:
        curve = march_curve(seed, S1, S2)
        if valid(curve):
            curves += curve

    curves = shake_tree(curves)
    curves = process_singularities(curves)
    curves = thin_out_curves(curves)
    curves = fill_gaps(curves)
    curves = merge_duplicate_curves(curves)
    curves = make_bounded(curves)

    return curves
```

### 21.3 Marching

```text
function march_curve(seed, S1, S2):

    p = project_to_both_surfaces(seed)
    h = initial_step

    while not terminated:

        n1 = surface_normal(S1, p)
        n2 = surface_normal(S2, p)

        T = cross(n1, n2)
        if length(T) < tangent_tolerance:
            handle_singular_or_tangent(p)
            break

        T = normalize(T)
        p_pred = p + h*T
        p_next = correct_project(p_pred, S1, S2)

        if correction_residual(p_next) > tolerance:
            h *= 0.5
            if h < min_step:
                break
            continue

        append_segment(p, p_next)
        move_segment_to_correct_leaf()
        p = p_next

        if boundary_or_terminator_reached(p):
            break

        h = adapt_step(h, curvature, residual, leaf_size)

    return finish_charts()
```

### 21.4 补缺口

```text
function fill_gaps(curves):

    for endpoint pairs p1, p2:

        if midpoint(p1,p2) lies on existing curve:
            continue

        try line/circle/ellipse connection
        else try forward marching
        else try reverse marching

        if still open:
            expand work box by factor N
            try make_and_add_x / bridge

    return curves
```

---

## 22. 二进制函数对应

| 算法阶段 | 函数 |
|---|---|
| 外部曲面求交 | `PK_SURF_intersect_surf` |
| 区域限制求交 | `ISS_intersect_regions` |
| 一般求交入口 | `ISS_intersect` |
| 统一一般路径 | `intersect` |
| 曲面专用组合分派 | `ISS__seek_intersections` |
| 样条通用追踪器 | `ISS__general` |
| 三维搜索树 | `ISS__implicit_tree_build` |
| 参数搜索树 | `ISS__parametric_tree_build` |
| 初始追踪 | `ISS__initial_pursuit` |
| 曲线与叶节点重定位 | `ISS__ripple_b_curve`、`ISS__shake_the_tree` |
| 局部曲面/曲线关系 | `REL_prepare_su_ests_from_pvec`、`REL_to_two_surfaces`、`REL_to_curve` |
| 奇异点 | `ISS__process_sings`、`ISS__purge_sings` |
| 新路线预处理 | `ISS__phase2` |
| 新路线参数追踪 | `ISS__phase3` |
| 曲线提取与曲线-曲面求交 | `CNS_extracted_curve`、`ICS_intersect` |
| 数值 marching | `march_the_curve`、`ISS__pursue_the_curve` |
| 缺口连接 | `ISS__make_and_add_x`、`ISS__make_between` |
| 曲线瘦身 | `ISS__thin_out_curves` |
| 重复合并 | `ISS__merge_possible_duplicates` |
| 有界化 | `ISS__make_bounded_curves`、`ISS__between_bound` |
| 布尔面面求交 | `BOO__face_face` |
| Imprint 到拓扑 | `imprint_segments` |
| 布尔区域分类 | `BOO__pre_colour` |

---

## 23. 总结

样条曲面求交可以概括为：

> 在参数域或三维空间建立自适应局部搜索树；从解析结果、边界、曲线、奇异点和 relaxed surface-vector 产生多个 seed；在正则点利用两曲面法向叉积获得交线切向，通过切向预测和局部曲面关系修正进行数值追踪；对切点、cusp 和多分支点做单独分类与分叉；追踪后用解析连接、正反向 marching 和局部桥接补全缺口；最后裁剪、参数化、瘦身和去重，得到稳定交线。

算法核心是：

```text
搜索空间局部化
+ 多来源 seed
+ 切向预测
+ 双曲面残差修正
+ 奇异点分支
+ 缺口补全
+ 全局去重
```

这是一套以解析快速路径为优先、通用 B-Spline 数值追踪为兜底的混合式样条曲面求交架构。
