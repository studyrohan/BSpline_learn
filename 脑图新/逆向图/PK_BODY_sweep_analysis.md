# `PK_BODY_sweep` 逆向分析与实现

## 1. 范围与证据基线

| 项目 | 值 |
|---|---|
| 目标函数 | `PK_BODY_sweep` |
| 二进制 | `D:\work\ps\libpskernel.so` |
| SHA-256 | `AFBAF908D17C02E2D73FCAE8FE84E11D21BDCBE9EDA99C2C2F532172B3C1B8D6` |
| Ghidra 工程 | `D:\work\ps\DCPK.gpr` |
| Ghidra program | `/libpskernel.so` |
| 公共函数地址 | `0x004371e0` |

原始证据：

- [公共函数反编译](../../analysis/raw/pk_body_sweep_decomp.c)
- [PRI_extrude 反编译](../../analysis/raw/pk_body_sweep_pri_extrude_decomp.c)
- [LOP 扫描核心反编译](../../analysis/raw/pk_body_sweep_lop_core_decomp.c)
- [参数名证据](../../analysis/raw/pk_body_sweep_argnames.txt)

## 2. 公开接口

```c
PK_ERROR_code_t PK_BODY_sweep(
    PK_BODY_t body,
    PK_VECTOR_t path,
    PK_LOGICAL_t local_check,
    int *const n_laterals,
    PK_TOPOL_t **const laterals,
    PK_TOPOL_t **const bases,
    PK_local_check_t *const check_result);
```

与 `PK_CURVE_sweep` 不同，这里的 `path` 是普通向量，不是单位方向：

$$
\mathbf d=(d_x,d_y,d_z)
$$

扫描长度就是向量长度：

$$
L=\left\lVert\mathbf d\right\rVert
$$

二进制不会把 `path` 归一化。因此路径 $(0,0,2)$ 会把输入实体平移两倍于路径 $(0,0,1)$ 的距离。

## 3. 最重要的行为：原地升级输入 Body

`PK_BODY_sweep` 不返回一个新的 Body tag。它修改输入的 `body`，并在原 Body 内增加新的拓扑实体。

Body 的类型按维度升级：

| 输入类型 | 输出类型 | 几何含义 |
|---|---|---|
| minimum / acron | wire | 顶点扫描成边 |
| wire | sheet | 线框扫描成面 |
| sheet | solid | 片体扫描成封闭实体 |
| general | general | general 拓扑继续增加对应维度 |

返回并非只有 lateral 数组，而是两组一一对应的数组：

```text
laterals[i]  = 本次新生成的边或面
bases[i]     = 被扫描成 laterals[i] 的原始实体
```

因此数组满足：

$$
\left|laterals\right|
=
\left|bases\right|
=
n\_laterals
$$

## 4. 调用图

```text
PK_BODY_sweep                                  [public wrapper]
├── 检查 body、path 和 local_check
├── PRI_extrude                                [Body 类型分派]
│   ├── LOP_sweep_minimal_body                 [acron -> wire]
│   ├── LOP_sweep_wire                         [wire -> sheet]
│   ├── LOP_sweep_sheet_body                   [sheet -> solid]
│   └── LOP_sweep_general                      [general -> general]
├── 收集 laterals / bases 为 PK_TOPOL_t 数组
└── 返回局部检查结果
```

地址：

| 函数 | 地址 | 作用 |
|---|---:|---|
| `PK_BODY_sweep` | `0x004371e0` | 公共入口 |
| `PRI_extrude` | `0x02242b50` | 分派器 |
| `LOP_sweep_minimal_body` | `0x01d5b05c` | 最小 Body 扫描 |
| `LOP_sweep_wire` | `0x01d5ba94` | 线体扫描 |
| `LOP_sweep_general` | `0x01d5d2dc` | general Body 扫描 |
| `LOP_sweep_sheet_body` | `0x01d5e2c4` | 片体扫描 |

## 5. `PRI_extrude` 的 Body 类型分派

`PRI_extrude` 根据内部 Body 类型字段执行：

```text
type == 2  -> LOP_sweep_minimal_body 或 LOP_sweep_wire
type == 3  -> LOP_sweep_sheet_body
type == 6  -> LOP_sweep_general
其他       -> unsuitable body
```

内部类型 2 同时覆盖最小 Body 和 wire Body；它继续检查 Region/Shell 内是否只有一个顶点，还是存在边拓扑，从而决定具体分支。

### 5.1 最小 Body

`LOP_sweep_minimal_body` 处理 Acron Body 中唯一的顶点。

生成过程为：

1. 读取原始顶点位置 $\mathbf p$。
2. 创建远端顶点：

   $$
   \mathbf p'=\mathbf p+\mathbf d
   $$

3. 创建连接两个顶点的直线边。
4. 原顶点成为边的一个端点。
5. 远端顶点成为另一个端点。
6. 把 Body 类型从 Acron 升级为 wire。
7. 返回：

   ```text
   laterals[0] = 新边
   bases[0]    = 原顶点
   ```

### 5.2 wire Body

`LOP_sweep_wire` 对 wire Body 中的每条边创建平移后的面和连接边。

原边记为 $E$，其起点和终点为 $p_0,p_1$。扫描后创建：

$$
\overline E:
\qquad
p_0+\mathbf d
\longrightarrow
p_1+\mathbf d
$$

并创建连接起点、终点的两条横向边：

$$
\overline{p_0p_0'}:
\qquad
p_0\longrightarrow p_0+\mathbf d
$$

$$
\overline{p_1p_1'}:
\qquad
p_1\longrightarrow p_1+\mathbf d
$$

四条边形成侧面边界：

```text
原边 E
终点横向边
平移后的远端边
起点横向边
```

每一条输入边生成一个面：

```text
lateral face: 输入边扫描得到的面
base:         原始 wire 边
```

所有输出面加入原 Shell 后，Body 类型升级为 sheet。

### 5.3 sheet Body

`LOP_sweep_sheet_body` 是最复杂的分支。

输入 sheet Body 中：

- 原有 face 留作实体的一端封盖；
- 每个 face 的几何复制并平移 `path`，得到另一端封盖；
- 对只属于一个 face 的边界边创建侧面；
- 对内部边不创建侧面，因为内部边两侧都已有保留面；
- Body 类型升级为 solid。

设原 face 表面为 $S(u,v)$，远端 face 使用：

$$
S'(u,v)=S(u,v)+\mathbf d
$$

边界边扫描得到的侧面属于：

```text
P(s,v)=C(s)+v*d
```

其中 $C(s)$ 是边界曲线，$v$ 从 0 扫描到 1。

## 6. lateral 与 base 的对应关系

### 6.1 最小 Body

```text
base      = 原始顶点
lateral   = 新生成的边
```

### 6.2 wire Body

```text
base      = 原始每一条边
lateral   = 该边扫描得到的面
```

### 6.3 sheet Body

sheet 分支每个原有 face 先对应一个远端封盖面：

```text
base      = 原 face
lateral   = 平移后的新 face
```

每个边界边再对应一个侧面：

```text
base      = 原边界边
lateral   = 扫描得到的侧面
```

因此一个单面、四条边界的 sheet Body 扫描后：

```text
n_laterals = 1 个远端面 + 4 个侧面 = 5
```

## 7. `local_check`

公共接口的 `local_check` 只接受 `PK_LOGICAL_false` 和一个有效真值。

返回结果：

| 内核检查状态 | `check_result` |
|---:|---|
| 0，且 local_check=false | `PK_local_check_no_c` |
| 0，且 local_check=true | `PK_local_check_ok_c` |
| 1 | `PK_local_check_negated_c` |
| 其他 | `PK_local_check_failed_c` |

本地实现对顶点、线体和片体的正常扫描返回检查状态 0。因此：

- `local_check=false` 时返回 `PK_local_check_no_c`；
- `local_check=true` 时返回 `PK_local_check_ok_c`；
- 扫描方向退化、主体拓扑不合法或几何无法平移时不执行成功扫描。

## 8. 状态码映射

公共包装器对 `PRI_extrude` 的状态转换如下：

| 内部状态 | 公共错误 |
|---:|---|
| 0 | `PK_ERROR_no_errors` |
| 1 | `PK_ERROR_unsuitable_entity` |
| 2 | `PK_ERROR_wrong_entity` |
| 3 | `PK_ERROR_non_manifold` |
| 4 | `PK_ERROR_impossible_sweep` |
| 5 | `PK_ERROR_su_self_intersect` |

其他错误：

| 情况 | 返回 |
|---|---|
| `n_laterals` 或 `check_result` 为空 | `PK_ERROR_bad_value` |
| path 含 NaN/Inf | `PK_ERROR_bad_value` |
| local_check 非法 | `PK_ERROR_bad_value` |
| Body tag 无效 | `PK_ERROR_wrong_entity` |
| 输入为 solid Body | `PK_ERROR_unsuitable_entity` |
| 零扫描向量 | `PK_ERROR_impossible_sweep` |
| 输出数组分配失败 | `PK_ERROR_memory_full` |

成功时 `n_laterals` 总是被写入。调用者没有要求 `laterals` 或 `bases` 输出时，相应指针可以传入 `NULL`，但数量仍会返回。

## 9. 拓扑数量示例

### 9.1 单顶点 Body

扫描前：

```text
vertices = 1
edges    = 0
faces    = 0
```

沿任意非零向量扫描后：

```text
vertices = 2
edges    = 1
faces    = 0
fins     = 2  （直接拓扑统计）
```

### 9.2 单条边的 wire Body

一条直线边的 wire Body 扫描后：

```text
faces    = 1
loops    = 1
edges    = 4
vertices = 4
```

四条边是：

- 原始边；
- 平移后的边；
- 起点横向边；
- 终点横向边。

### 9.3 单面矩形 sheet Body

一个矩形 sheet 扫描后：

```text
faces    = 6
loops    = 6
edges    = 12
vertices = 8
```

六个面分别为：

- 原片体 face；
- 平移后的 face；
- 四条边界边各自生成的侧面。

十二条边统计为：

- 原边界边 4 条；
- 平移边界边 4 条；
- 四个顶点方向的连接边 4 条。

## 10. 仓库实现映射

| 逆向阶段 | 本地实现 |
|---|---|
| 公共入口 | `src/api/parasolid_kernel_functions_body.cpp` 中的 `PK_BODY_sweep` |
| Body 类型分派 | `src/body_sweep.cpp` 中的 `PRI_extrude` |
| 最小 Body | `LOP_sweep_minimal_body` |
| wire Body | `LOP_sweep_wire` |
| sheet Body | `LOP_sweep_sheet_body` |
| general 入口 | `LOP_sweep_general` |
| 内部接口 | `include/topology/body_sweep.h` |
| 核心实现 | `src/body_sweep.cpp` |
| 聚焦测试 | `apitest/test_PK_BODY_sweep.cpp` |

公共实现保持以下规则：

1. 原 Body 被原地修改；
2. 新拓扑全部加入原 Body、Region 和 Shell；
3. 成功后重新同步整个 Body 树到当前 Partition；
4. `laterals` 和 `bases` 使用相同的索引；
5. 输出数组由调用者释放；
6. 失败时将数组和数量初始化，不遗留旧值。

## 11. 测试覆盖

当前聚焦测试覆盖：

1. minimum Body 扫描为 wire；
2. wire Body 扫描为 sheet；
3. sheet Body 扫描为 solid；
4. lateral/base 对应；
5. 非零 path 长度作为实际扫描距离；
6. local_check 开启和关闭时的 check_result；
7. 零向量返回 `PK_ERROR_impossible_sweep`；
8. solid Body 返回 `PK_ERROR_unsuitable_entity`；
9. 必选输出指针和错误输出初始化。

## 12. 直接证据与实现边界

### 直接观察

- `PK_BODY_sweep` 直接调用 `PRI_extrude`；
- path 不归一化；
- `PRI_extrude` 按 Body 内部类型分派四个 `LOP_sweep_*` 函数；
- 扫描原地修改输入 Body；
- laterals 和 bases 是两个等长 tag 列表；
- minimum Body 产生一个边和两个顶点；
- wire Body 按边生成侧面；
- sheet Body 保留原面、复制远端面，并为边界边增加侧面；
- 公共接口区分 unsuitable、wrong entity、non-manifold、impossible sweep 和 self-intersection。

### 当前实现边界

- 本地 `Body::Type` 没有独立的 `GENERAL` 枚举，因此 `LOP_sweep_general` 保留入口但返回 `unsuitable_entity`。minimum、wire 和 sheet 三类正式扫描流程已实现。
- 片体远端封盖支持 `PlaneSurface` 和 `NURBS_SURFACE`。其他解析片体类型若无法平移，扫描返回 `impossible_sweep`。
- 本地侧表面支持直线边、平面 SP-curve 边以及能转换为 NURBS 的曲线边。
- 二进制还可做复杂 general-Body 局部拓扑修复；当前实现聚焦由公开 API 能构造出的 minimum、wire、sheet 三种层级。
