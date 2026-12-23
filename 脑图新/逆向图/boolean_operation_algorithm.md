# B-Rep 布尔运算算法

> Typora 渲染说明：本文公式使用 `$$...$$` 和 `$...$`。若行内公式不显示，请启用 `Preferences → Markdown → Inline Math`。

## 1. 算法目标

布尔运算对两个或多个 B-Rep 形体执行集合运算：

```text
并集      UNION
差集      SUBTRACT
交集      INTERSECT
```

典型输入：

```text
target body
一个或多个 tool bodies
布尔选项
```

输出：

```text
一个或多个结果 body
结果类型
错误/警告报告
可选拓扑追踪关系
```

布尔运算不是简单地对离散三角形做组合，而是要同时维护：

```text
几何曲面
参数范围
顶点、边、fin、loop
face
shell
region
body
材料和内外方向
```

---

## 2. 数学定义

设 target 的材料集合为 $A$，tool 的材料集合为 $B$。

普通集合运算为：

$$
A\cup B,\qquad A-B,\qquad A\cap B
$$

CAD 中通常执行的是正则化布尔运算。正则化会删除只属于边或点的低维残留，只保留具有实际体积或面积的边界：

$$
A\cup^{*}B=\operatorname{cl}\bigl(\operatorname{int}(A\cup B)\bigr)
$$

$$
A\setminus^{*}B=\operatorname{cl}\bigl(\operatorname{int}(A\setminus B)\bigr)
$$

$$
A\cap^{*}B=\operatorname{cl}\bigl(\operatorname{int}(A\cap B)\bigr)
$$

其中：

- $\operatorname{int}$ 表示集合内部；
- $\operatorname{cl}$ 表示闭包。

这一定义保证：

```text
两个实体只共边或共点时，交集不产生伪线框或零厚度片体
两面重合、退化为片状的结果按规则处理
不需要的共面残留可以被去掉
```

---

## 3. 边界筛选规则

B-Rep 布尔的核心思想可以写成边界关系。

令：

```text
∂A = target 边界
∂B = tool 边界
int(A) = target 内部
int(B) = tool 内部
```

### 3.1 UNION

保留：

$$
\partial A\setminus \operatorname{int}(B)
$$

以及：

$$
\partial B\setminus \operatorname{int}(A)
$$

也就是说：

- target 的边界若位于 tool 外部，保留；
- tool 的边界若位于 target 外部，保留；
- 两侧都位于对方内部的自由边界删除；
- 重合边界按材料和方向规则只保留合法的一份。

### 3.2 SUBTRACT

计算 $A-B$：

保留 target 在 tool 外部的部分：

$$
\partial A\setminus \operatorname{int}(B)
$$

同时保留 tool 位于 target 内部的边界，但方向要反转：

$$
\left(
\partial B\cap \operatorname{int}(A)
\right)_{\mathrm{reverse}}
$$

反转因为原来 tool 的外法向指向 tool 外部，而删除工具后，该面成为新空腔的内边界。

### 3.3 INTERSECT

计算 $A\cap B$：

保留 target 位于 tool 内部的部分：

$$
\partial A\cap \operatorname{int}(B)
$$

以及 tool 位于 target 内部的部分：

$$
\partial B\cap \operatorname{int}(A)
$$

两块边界按交线的切向连接成闭合壳。

---

## 4. 布尔算法总体流程

```text
输入 target、tools、options
│
├─ 1. options 升级、参数检查
├─ 2. body 类型、partition、material side 规范化
├─ 3. 包围盒/空间索引粗筛
├─ 4. 求交并 imprint
│  ├─ face × face
│  ├─ face × edge/vertex
│  ├─ edge × edge/vertex
│  └─ vertex × vertex
├─ 5. 生成 imprint 后的 face regions
├─ 6. 通过邻接 flood-fill 分类
├─ 7. 按集合真值表选择 face 区域
├─ 8. 删除未选择 topology 和 rubber faces
├─ 9. 重新连接 shell/region/body
├─ 10. 排序 region，拆出不相连结果
├─ 11. 如有需要，在 solid/sheet 类型之间转换
├─ 12. 输出 body 列表和状态
└─ 13. 生成 tracking 和错误报告
```

---

## 5. 输入预处理

### 5.1 操作数和拓扑检查

算法先验证：

```text
target 是否是合法 body
tools 是否是合法 body 数组
是否重复引用同一 body
target 是否错误地出现在 tools 中
body 是否属于允许的 partition
是否存在空 body
是否包含 wire/acorn/solid/sheet/facet/mixed body
是否包含不支持的类型组合
```

失败会形成错误实体报告，不进入几何计算。

### 5.2 Options 的作用

主要选项包括：

| 选项 | 作用 |
|---|---|
| `function` | UNION / SUBTRACT / INTERSECT |
| `configuration` | 控制 no-tool/no-loop/identical intersect 等分类规则 |
| `selected_topolset` | 指定参与选择的拓扑 |
| `matched_region` | 指定已有匹配区域 |
| `merge_imprinted` | imprint 后是否合并 |
| `prune_in_solid` / `prune_in_void` | 清理 solid/void 区域 |
| `fence` | 把操作限制在一侧或指定区域 |
| `allow_disjoint` | 是否允许不相交输入 |
| `selective_merge` | 选择性合并 |
| `default_tol` / `max_tol` | 默认和最大容差 |
| `tracking` | 是否建立原拓扑到结果拓扑的映射 |
| `merge_attributes` | 是否转移用户属性 |
| `keep_target_edges` | 是否保留 target 原始边 |
| `imprint_complete_targ/tool` | 两侧 imprint 完成策略 |
| `target_material_side` / `tool_material_side` | 哪一侧被视为材料 |
| `resulting_body_type` | 结果优先保留 solid 或 sheet |
| `flag_no_effect` | 如何判定 no-effect |
| `nm_edge_repair` | 非流形边修复 |
| `imprint_overlapping` | 重合区域如何处理 |
| `merge_in_solid/face/edge` | 分拓扑维度的 merge 策略 |
| `merge_tools` | 多工具如何预先合并 |

### 5.3 Material side 和正负体

一个闭合 face 有两侧。算法必须知道哪一侧代表材料：

```text
material side = 0：一侧
material side = 1：另一侧
```

如果 target 或 tool 的材料方向与布尔公式相反，入口会先对体做取反：

```text
reverse shell/face/loop orientation
negate region
```

结果输出前还可能需要再次取反，以恢复公开 API 期望的正负方向。

---

## 6. 包围盒和空间粗筛

### 6.1 包围盒

对 target 和每个 tool 计算：

```text
AABB / 3D box
非对齐包围盒 nabox
```

如果两体 box 不相交，可以直接按布尔函数结束：

```text
UNION:
    两体都保留

SUBTRACT:
    target 保留，tool 删除

INTERSECT:
    结果为空
```

还要结合 material side、fence、allow_disjoint 和 sheet 规则。

### 6.2 多工具空间聚类

当有多个 tool bodies 时，不必对所有工具无条件执行完整 imprint。

算法按：

```text
包围盒碰撞
中心位置
方向角
方向差阈值
```

把 tools 聚类。

每个 cluster 独立计算，最后合并结果。

### 6.3 层次空间索引

对 face topology 建立空间索引：

```text
把每个 face/edge/vertex 的 box 插入空间目录
查询可能碰撞的 target-tool box
得到候选 topology pair
```

只有 box 重叠的 pair 才进入几何求交。

---

## 7. Rubber face

### 7.1 用途

Rubber face 是一个临时补面。

布尔算法需要把体看成由若干 closed shell 构成的材料区域。如果输入是：

```text
开放 sheet
未闭合 shell
某些中间拓扑
```

算法会先创建 rubber face 封闭边界。

这样 input 可以沿用同一套：

```text
region 分类
shell 连接
face 选择
布尔真值表
```

### 7.2 创建和删除

创建：

```text
遍历开放 loop/fragment
建立临时 rubber face
接入对应 shell/region
标记为 rubber
```

计算结束后：

```text
删除 rubber face
合并被 rubber face 暂时分开的 shell
合并 region
删除空 region
```

Rubber face 不应出现在最终结果中。

---

## 8. 求交与 Imprint

Imprint 是布尔算法的第一核心。

它不只是“找到交线”，而是要把交线真正写入 B-Rep：

```text
在 face loop 中插入新顶点
把原 edge 拆成多段
创建新的 fin/edge
将新边加入相邻 face
形成可做 region 分类的 face 邻接图
```

### 8.1 拓扑维度分派

target 和候选 tool topology 按维度组合：

```text
face × face
face × edge
face × vertex
edge × edge
edge × vertex
vertex × vertex
```

其中 `face × face` 最复杂。

### 8.2 Face-face 求交

对两张 face：

1. 取得其底层曲面：

   ```text
   QTP_surface_of_face
   ```

2. 取得 face 的 UV 参数矩形和三维 box。
3. 判断曲面关系：

   ```text
   COI_surface_surface
   ```

4. 普通情况调用曲面求交：

   ```text
   ISS_intersect_regions
   ```

   限制在两侧 face 参数盒内。

5. 已有 face 边界的求交：

   ```text
   get_given_curves
   ICS_intersect
   ```

6. 求交线之间、交线与已有边之间的交点：

   ```text
   DIS_curve_curve
   ```

7. 将一边的边界 imprint 到另一边：

   ```text
   BOO__imp_edges_face
   ```

8. 处理重合面：

   ```text
   imp_sheet_sheet_ff
   ```

9. 登记相切点/孤立点：

   ```text
   imp_point_point
   ```

### 8.3 样条曲面求交

如果底层曲面是样条曲面，则进入 ISS：

```text
参数空间/三维搜索树
  -> seed/terminator
  -> 切向预测
  -> 双曲面残差修正
  -> 奇异点处理
  -> 缺口补全
  -> 去重
  -> 有界化
```

数学核心为：

$$
S_1(u,v)-S_2(s,t)=0
$$

正则切向：

$$
T=n_1\times n_2
$$

详细内容见样条曲面求交算法文档。

### 8.4 分段和写入拓扑

得到曲线段后，算法执行：

```text
参数化局部曲线
在交点处切分
把区间连接成完整 imprint 曲线
插入 face loop 和 edge
```

主要处理：

```text
曲线端点
切向和曲率连续性
毛刺 spur
小缺口 gap
闭合环 gloop
重复 imprint edge
失效 pair 数据
```

### 8.5 Imprint 完成

第一次插入后，还需要：

```text
complete_normal_imprint
collect_inside_faces
处理 joggle boundary
替换 face 数据
建立 connected-face 关系
```

完成后，face 已经被 imprint 边切成多个候选 region。

---

## 9. 重合面处理

当两张 face 共享同一 underlying surface，且边界重合：

```text
COI_surface_surface == 1
```

算法不会把它们当普通横穿处理，而是建立 matched/coincident pair。

处理内容：

```text
比较 face 参数盒
比较边界 edge/curve
比较 shell/region 归属
比较 face 方向
设置 face tolerance
标记 matched region
清除重复 imprint 候选
```

对 sheet-sheet 重合边界，还会单独 imprint 重合边界并处理 gloop。

---

## 10. 区域分类

Imprint 完成后，B-Rep 中出现多个由 imprint edge 分开的 face regions。

算法需要给每个 region 标记：

```text
它来自 target 还是 tool
它位于另一体的内部还是外部
它是否被用户 topology selection 选中
它是否属于 matched/coincident region
```

### 10.1 邻接图

每个 face 是图节点。

跨越一条 face edge 可以到相邻 face：

```text
face
  -> loop
  -> fin
  -> radial/twin
  -> adjacent face
```

Imprint edge 是区域的边界；普通边允许在同一区域中继续传播。

### 10.2 Flood-fill

从一个 face 开始：

```text
放入 queue
取出 face
访问相邻 face
判断跨边是否改变内外状态
保持、切换或创建 colour
把新 face 放入 queue
```

这里的 colour 是内部区域编号，不是显示颜色。

### 10.3 邻接分类

跨过一条边时，算法检查：

```text
两边属于同一 shell/region
是否跨过 imprint edge
两边曲面方向
是否 matched/coincident
当前 fence/selection
```

决定相邻 face 是否属于同一颜色。

### 10.4 合并颜色

如果从不同 seed 得到的两个颜色后来发现连通，就合并：

```text
把新 colour 映射到旧 colour
更新计数
删除新 colour
```

### 10.5 标记 selected

最终每个 colour 映射为：

```text
selected
unselected
```

决定后续哪些 face 保留。

---

## 11. 集合选择真值表

对 target region，记：

```text
I_A = 位于 target 内部
O_A = 位于 target 外部
I_B = 位于 tool 内部
O_B = 位于 tool 外部
```

### 11.1 UNION

target 侧：

```text
保留 I_A ∩ O_B
删除 I_B 内的 target 边界
```

tool 侧：

```text
保留 I_B ∩ O_A
删除 I_A 内的 tool 边界
```

结果：

$$
A\cup B
$$

### 11.2 SUBTRACT

target 边界：

```text
保留 I_A ∩ O_B
```

tool 边界：

```text
保留 I_B ∩ I_A
并反转方向
```

结果：

$$
A-B
$$

### 11.3 INTERSECT

target 边界：

```text
保留 I_A ∩ I_B
```

tool 边界：

```text
保留 I_B ∩ I_A
```

结果：

$$
A\cap B
$$

### 11.4 多工具

多个工具时：

$$
U=A\cup B_1\cup B_2\cup\cdots\cup B_n
$$

$$
S=A-B_1-B_2-\cdots-B_n
$$

$$
I=A\cap B_1\cap B_2\cap\cdots\cap B_n
$$

实现可以：

```text
先聚类/合并部分工具，再执行 target-x-tool
或逐个 target-x-tool 更新当前结果
```

---

## 12. 删除与拓扑清理

选择完成后删除：

```text
unselected faces
rubber faces
空 loop
空 fin 链
空 shell
空 region
临时 tolerance
临时 selection/merge 属性
matched-region 临时属性
```

删除时不能只删除单个 face，还要维护：

```text
edge 的 radial ring
vertex 的 vertex ring
loop 的 fin 链
shell 的 face 链
region 的 shell 链
```

否则会留下悬挂 fin、孤立 edge 或错误的壳连接。

---

## 13. Relink

区域选择后，原来的：

```text
face -> shell
shell -> region
region -> body
```

连接可能不再合法，需要重新建立。

算法先处理：

```text
vertex pair
edge pair
edge chain
```

根据底层 face 几何选择：

```text
一般 B-Rep relink
facet/manifold relink
```

目标：

```text
每个 fin 正确属于 loop/face
每条 edge 有合法顶点和径向 fin
每个 face 属于正确 shell
每个 shell 属于正确 region
空对象被删除
```

---

## 14. Region 排序和 Lump 判定

Relink 后还不能直接输出，需要分析：

```text
哪些 shell 是闭合的
哪些 shell 属于同一个 lump
哪个 region 是外部 region
哪些 region 是空腔/void
哪些 shell 是某 region 的 exterior shell
```

主要步骤：

```text
建立空间目录
标记 vertex
查找重复 edge/shell
找 closed shell
拆分过大的 shell
判断 shell sign
设置 region exterior
删除空 region
整理 region 顺序
```

结果称为 sorted regions/lumps。

---

## 15. Disjoin、Solid 与 Sheet

### 15.1 Disjoin

一次布尔可能产生多个空间上不相连的块。

例如：

```text
SUBTRACT 把 target 切成两半
INTERSECT 形成多个孤岛
UNION 后仍有不相连体
```

算法按连通性把这些块拆成独立 body。

### 15.2 Solid 转换

如果：

```text
用户要求 solid 结果
结果包含闭合且方向合法的 sheet shells
```

算法尝试：

```text
对 shell 排序
判断是否能组成 solid
合并 closed sheets
设置 region type
设置 body type = solid
```

### 15.3 Sheet 转换

如果：

```text
结果本来就是 sheet
options 要求 sheet
布尔类型要求保留边界面片
```

算法：

```text
拆开不连通 body
删除重复 shell
设置 region/body 为 sheet 类型
```

---

## 16. 线框体布尔

Wire body 不使用 face region flood-fill。

它主要处理：

```text
edge-edge intersection
edge split
vertex merge
curve overlap
touch/contact
chain connection
```

输入和输出仍使用统一的：

```text
target/tools
transaction protection
tag persistence
tracking
error report
```

但几何流程是独立的 wire 布尔路径。

---

## 17. 拓扑追踪

若 options 开启 tracking，算法记录：

```text
新 face/edge/vertex 来自哪个原实体
原实体类别
由哪些源拓扑产生
```

主要目的：

```text
参数化设计系统保持设计意图
重新生成布尔结果时识别对应拓扑
把原属性映射到新实体
```

在内部，布尔过程先开启 tag persistence/tracking，结束后将来源记录转换成公开 tracking 结构。

---

## 18. 错误和特殊结果

布尔算法不只有成功/失败，还会返回：

```text
正常结果
no effect
imprint only
空结果
需要警告/诊断的结果
拓扑/几何错误
```

### 18.1 No effect

例如：

```text
SUBTRACT 与不相交 tool
INTERSECT 与完全包含/不相交组合
UNION 中某个 tool 已在 target 内
```

结果可能表示 target 没有发生实际几何改变。

### 18.2 Imprint only

只把交线写入面，不删除/重建材料区域。

### 18.3 Error report

错误可能包含：

```text
输入实体
失败 face/edge
相关配对实体
错误类别
```

算法会在最终返回前把内部错误状态转换成公开 $PK\_boolean\_result\_t$。

---

## 19. 完整伪代码

```text
function BodyBoolean(target, tools, options):

    options = upgrade_and_validate_options(options)
    validate target, tools, partitions, body types

    if material orientation reversed:
        negate target/tools as required

    classify target/tools:
        solid / sheet / wire / facet / mixed

    if wire path:
        return wire_boolean(target, tools, options)

    initialize:
        target region attributes
        tool region attributes
        matched-region data
        selection and merge attributes

    if target and tools are disjoint:
        return disjoint_boolean_result()

    if open sheets or unclosed shells:
        create rubber faces

    spatial_pairs = box_and_spatial_index(target, tools)

    for pair in spatial_pairs:
        if pair is face-face:
            intersect_and_imprint_faces(pair)
        else:
            intersect_and_imprint_lower_dimension(pair)

    complete_imprints()

    regions = build_face_regions_from_imprints()
    classify_regions_by_flood_fill(regions)

    switch options.function:
        UNION:
            select target-outside-tool and tool-outside-target
        SUBTRACT:
            select target-outside-tool
            select tool-inside-target with reversed orientation
        INTERSECT:
            select target-inside-tool and tool-inside-target

    delete_unselected_topology()
    delete_rubber_faces()

    relink_faces_to_shells(regions)
    sort_regions_and_find_exteriors()

    disjoin_unconnected_lumps()
    convert_result_to_requested_body_type()

    if material orientation was used internally:
        restore output orientation

    build_tracking_records()
    build_boolean_reports()

    return result bodies and result code
```

---

## 20. Face-face Imprint 伪代码

```text
function IntersectAndImprintFaces(faceA, faceB):

    surfaceA = surface_of(faceA)
    surfaceB = surface_of(faceB)

    boxA = 3D_box(faceA)
    boxB = 3D_box(faceB)

    if boxes do not intersect:
        return no_intersection

    relation = classify_surface_pair(surfaceA, surfaceB)

    if surfaces are coincident:
        match_face_boundaries_and_regions(faceA, faceB)
        return matched_region_result

    curves = intersect_surfaces_in_face_ranges(
        surfaceA, faceA.uv_box,
        surfaceB, faceB.uv_box
    )

    curves += intersect_existing_face_edges_with_other_face()
    curves = split_curves_at_boundaries_and_intersections(curves)

    if point_contacts_exist:
        register_point_contacts()

    segments = convert_curves_to_imprint_segments(curves)
    insert_segments_into_face_loops(segments)

    return imprint_data
```

---

## 21. 区域分类伪代码

```text
function ClassifyRegions(faces):

    initialize colour records
    initialize queue

    for face in unvisited faces:
        create new colour
        push(face, colour)

        while queue is not empty:
            current = pop()

            for each adjacent halfedge of current:
                other = twin(adjacent).face

                relation = analyze_across_edge(current, other)

                if same_region(relation):
                    assign same colour
                else:
                    assign relation colour

                if other is unvisited:
                    push(other, assigned colour)

    merge colours proven to be connected
    map each colour to selected/unselected
```

---

## 22. 算法复杂度

设：

```text
N = 输入拓扑数量
P = 空间候选 pair 数量
K = 实际 imprint 曲线段数量
F = face 数量
H = halfedge/fin 数量
```

主要阶段成本：

```text
空间索引/粗筛        O(N log N) 或近似 O(N)
候选 pair 求交       O(P × 局部曲面求交成本)
拓扑 imprint         O(K × 局部拓扑修改)
区域 flood-fill      O(F + H)
relink              O(F + H)
region sort         O(F + H + 查询)
```

实际性能取决于：

```text
包围盒重叠程度
曲面复杂度
交线数量
重合面数量
工具数量
非流形/奇异点数量
```

---

## 23. 常见退化情况

### 23.1 两面重合

交线不是普通一维曲线，必须先建立 coincident/matched face。

### 23.2 两面相切

交线切向退化，普通求交只得到点或短分支。需要 singular point 处理。

### 23.3 边落在面上

face-edge 求交可能产生整段重合边界，必须使用 matched topology 和区间比较，不能只找单点。

### 23.4 多体共点/共边

同一位置可能有多个工具的面或边相遇。区域 flood-fill 需要在 imprint 后建立完整邻接图，不能只按单 pair 决策。

### 23.5 开放 sheet

缺少闭合边界，直接分类内外会很困难，因此使用 rubber faces。

### 23.6 很小的边或面

容差大于局部几何尺度时，可能：

```text
旧边被合并
新交线被忽略
多个顶点被识别为同一个
```

算法通过容差层级和 merge 选项控制这些行为。

---

## 24. 布尔算法中的核心不等式

### 24.1 点在另一体内外

对 face region 中的采样点 $p$：

$$
p\in A,\qquad p\in B
$$

分类为：

```text
inside target / outside target
inside tool / outside tool
```

### 24.2 边界裁剪

交线 $C$ 与 face 参数矩形 $R$ 的交集：

$$
C_{\mathrm{valid}}=C\cap R
$$

三维 box 限制：

$$
C_{\mathrm{box}}=C\cap B_{\mathrm{work}}
$$

最终有效区间：

$$
C_{\mathrm{final}}
=C\cap R_A\cap B_{\mathrm{work}}
$$

### 24.3 端点连接

两个曲线端点 $p_1,p_2$ 可以在容差内连接，当：

$$
\lVert p_1-p_2\rVert\le \epsilon
$$

且曲线局部方向相容。

---

## 25. 与逆向实现的对应

| 算法阶段 | 主要函数 |
|---|---|
| 公共入口 | `PK_BODY_boolean_2` |
| options 转换 | `PKU_body_boolean_opts` |
| 操作数检查 | `check_operands`、`check_matched` |
| 通用保护层 | `BOO_function_2` |
| 主状态机 | `boo_function` |
| 三种集合操作 | `BOO__unite_list`、`BOO__subtract_list`、`BOO__intersect_list` |
| 多工具聚类 | `BOO__cluster_tools` |
| 单组 target-tool | `BOO__target_x_tool` |
| Face imprint 调度 | `BOO__target_faces_x_tool_faces` |
| 空间筛选 | `BOO__create_spatial_info` |
| 拓扑维度分派 | `target_topols_x_tool_topols` |
| Face-face | `BOO__face_face` |
| 重合面 | `BOO__coi_surfaces` |
| 交线写入拓扑 | `imprint_segments`、`complete_imprints` |
| 区域 flood-fill | `BOO__pre_colour` |
| 拓扑重连 | `BOO__relink_bodies` |
| Region 排序 | `MDU_sort_regions` |
| Rubber face | `EUL_create_rubber_faces`、`EUL_delete_rubber_faces` |
| 结果拆体 | `MDU_disjoin_body` |
| Solid/sheet 转换 | `make_bodies_solid`、`convert_solids_to_sheets` |

---

## 26. 总结

B-Rep 布尔算法可以概括为：

> 首先对输入体做方向、类型和空间范围规范化；利用包围盒和空间索引筛出可能碰撞的拓扑对；对 face、edge、vertex 的不同组合求交并把交线 imprint 到 B-Rep；在 imprint 后的 face 邻接图上通过 flood-fill 建立区域分类；按照并集、差集、交集以及 target/tool 内外状态选择面片；删除未选中拓扑和临时补面；重新连接 shell/region/body，确定内外区域和连通块；最后拆体、转换 solid/sheet 并输出。

它的四个核心支柱是：

```text
1. 精确求交并 imprint
2. 基于拓扑邻接的区域 flood-fill
3. 按集合真值表删除和选择区域
4. relink + region sort + body reconstruction
```
