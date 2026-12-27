# Parasolid 几何 node 的 payload

## 1. 分析范围

本文补充 Parasolid 几何 node 的 type-specific payload。证据来自：

- [parasolid_geometry_payload_decomp.c](../../analysis/raw/parasolid_geometry_payload_decomp.c)
- [parasolid_node_alloc_more_decomp.c](../../analysis/raw/parasolid_node_alloc_more_decomp.c)
- [parasolid_node_memory_allocation.md](parasolid_node_memory_allocation.md)

偏移以几何 payload 指针为基准：

```text
payload = DS_alloc_node(...)
```

DS 通用 header 位于：

```text
payload - 0x28
```

下面所说的 `payload + 0x38` 等偏移，不包含通用 DS header。

## 2. 几何 payload 分成两类

### 2.1 公开几何 / GDS node

Point、Line、Circle、Ellipse、Plane、Cylinder、Cone、Sphere、Torus 等节点，通常保留一段固定前缀，真正字段从 `+0x28` 或 `+0x38` 开始。

例如：

```text
Point:
    +0x00 ... +0x27  公共前缀
    +0x28             X
    +0x30             Y
    +0x38             Z
```

Line：

```text
    +0x00 ... +0x27  公共前缀
    +0x28 ... +0x37  另一段公共字段
    +0x38 ...         线数据
```

这说明 `DS_alloc_node` 返回的 pointer 虽然叫 payload，但 payload 内部还可以继续分层：

```text
DS node payload
  ├─ common geometry prefix
  └─ type-specific geometry fields
```

### 2.2 内部数据 node

Bezier curve、Bezier surface、basic segment、basic patch 等更底层的数据 node 不一定遵守公开几何节点的前缀。它们的字段可以直接从 payload `+0x00` 开始。

例如 `MAK_bezier_curve`：

```text
payload + 0x00  degree/type field
payload + 0x04  count
payload + 0x08  another type field
payload + 0x10  variable-size data array
```

因此不能对所有 geometry type 使用同一个结构体。

## 3. 已确认的公开几何类型码

| 几何类型 | type code | 构造入口 |
|---|---:|---|
| Point | `0x1d` | `MAK_point` |
| Line | `0x1e` | `MAK_line` |
| Circle | `0x1f` | `MAK_circle` |
| Ellipse | `0x20` | `MAK_ellipse` |
| Plane | `0x32` | `MAK_plane` |
| Cylinder | `0x33` | `MAK_cylinder` |
| Cone | `0x34` | `MAK_cone` |
| Sphere | `0x35` | `MAK_sphere` |
| Torus | `0x36` | `MAK_torus` |
| Sp-curve | `0x89` | `MAK_sp_curve` |

内部数据 node：

| 数据 node | type code |
|---|---:|
| Basic segment | `0x2a` |
| Basic patch | `0x40` |
| Bezier curve | `0x67` |
| Bezier surface | `0x68` |
| Associated spline data | `0x6c` |

## 4. Point：`0x1d`

`MAK_point` 的行为最直接：

```c
point = DS_alloc_node(0x1d, 0, kind, 0);
point[+0x28] = x;
point[+0x30] = y;
point[+0x38] = z;
```

| 偏移 | 字段 | 置信度 |
|---:|---|---|
| `+0x28` | X 坐标 | 直接证据 |
| `+0x30` | Y 坐标 | 直接证据 |
| `+0x38` | Z 坐标 | 直接证据 |

最小几何 payload 长度至少为：

```text
0x40 bytes
```

Point 没有调用 `GDS_change`，而 Line、Circle、Plane 等会调用，说明 Point 更接近最小几何值，没有复杂的派生几何依赖。

## 5. Line：`0x1e`

`MAK_line` 写入六个 qword：

| 偏移 | 字段 | 置信度 |
|---:|---|---|
| `+0x38`、`+0x40`、`+0x48` | 三坐标向量 A | 直接写入分组；调用路径支持为线段起点 |
| `+0x50`、`+0x58`、`+0x60` | 三坐标向量 B | 直接写入分组；调用路径支持为方向向量 |

因此 Line 的最小 payload 是 `0x68` 字节。

这里 A、B 的物理布局可以直接确认；把它们命名为“起点”和“方向”属于结合调用上下文的强推断。

## 6. Circle：`0x1f`

| 偏移 | 分组 | 置信度 |
|---:|---|---|
| `+0x38`、`+0x40`、`+0x48` | 圆心向量 | 强推断 |
| `+0x50`、`+0x58`、`+0x60` | 法向/轴向量 | 强推断 |
| `+0x68`、`+0x70`、`+0x78` | 圆平面参考方向 | `VEC_perpendicular(param4)` 直接证据 |
| `+0x80` | 标量参数，可能为半径 | 直接写入位置；角色为强推断 |

当输入 reference direction 无效时，代码会：

```c
VEC_perpendicular(param4)
```

生成与轴线垂直的方向，并写入 `+0x68`、`+0x70`、`+0x78`。

最小 payload 为 `0x88` 字节。

## 7. Ellipse：`0x20`

| 偏移 | 分组 |
|---:|---|
| `+0x38`、`+0x40`、`+0x48` | 椭圆中心向量 |
| `+0x50`、`+0x58`、`+0x60` | 法向/轴向量 |
| `+0x68`、`+0x70`、`+0x78` | 主方向向量 |
| `+0x80` | 第一个标量参数 |
| `+0x88` | 第二个标量参数 |

最小 payload 为 `0x90` 字节。

两个标量位置是直接证据；结合椭圆含义，它们通常对应长、短轴相关的标量，但当前调用签名被 decompiler 截断，本文不强行给出最终字段名。

## 8. Plane：`0x32`

| 偏移 | 字段 | 置信度 |
|---:|---|---|
| `+0x38`、`+0x40`、`+0x48` | 平面上一点 | 强推断 |
| `+0x50`、`+0x58`、`+0x60` | 平面法向/轴向 | 强推断 |
| `+0x68`、`+0x70`、`+0x78` | 平面参考方向 | 与 `VEC_perpendicular` 逻辑一致 |

最小 payload 为 `0x80` 字节。

这是三个三坐标向量连续的布局：

```text
location       : +0x38 ... +0x4f
axis/normal    : +0x50 ... +0x67
reference dir  : +0x68 ... +0x7f
```

## 9. Cylinder：`0x33`

| 偏移 | 内容 |
|---:|---|
| `+0x30` | 一字节几何标志 |
| `+0x38`、`+0x40`、`+0x48` | 位置向量 |
| `+0x50`、`+0x58`、`+0x60` | 轴向向量 |
| `+0x68` | 标量字段 |
| `+0x70`、`+0x78`、`+0x80` | 参考方向向量 |

如果 `+0x70` 对应的 reference direction 无效，同样会由轴向量计算垂直方向。

最小 payload 为 `0x88` 字节。

## 10. Cone：`0x34`

| 偏移 | 内容 |
|---:|---|
| `+0x30` | 一字节几何标志 |
| `+0x38`、`+0x40`、`+0x48` | 位置向量 |
| `+0x50`、`+0x58`、`+0x60` | 轴向向量 |
| `+0x68` | 标量字段 A |
| `+0x70` | 标量字段 B |
| `+0x78` | 标量字段 C |
| `+0x80`、`+0x88`、`+0x90` | 参考方向向量 |

最小 payload 为 `0x98` 字节。

三个标量的位置是直接证据；圆锥的半径、斜率、截断范围等具体语义需要结合更完整的调用签名，本文不在缺少证据时分配名称。

## 11. Sphere：`0x35`

| 偏移 | 内容 | 置信度 |
|---:|---|---|
| `+0x30` | 几何标志 | 直接证据 |
| `+0x38`、`+0x40`、`+0x48` | 球心 | 强推断 |
| `+0x50` | 半径 | 强推断 |
| `+0x58`、`+0x60`、`+0x68` | 轴向向量 | 当参数为空时会写成单位向量 |
| `+0x70`、`+0x78`、`+0x80` | 参考方向向量 | 与本地球坐标基对应 |

最小 payload 为 `0x88` 字节。

当轴向参数为空时，代码明确写入：

```text
0.0, 0.0, 1.0
```

这支持该组是默认 Z 轴。

## 12. Torus：`0x36`

| 偏移 | 内容 |
|---:|---|
| `+0x30` | 一字节几何标志 |
| `+0x38`、`+0x40`、`+0x48` | 中心位置 |
| `+0x50`、`+0x58`、`+0x60` | 轴向向量 |
| `+0x68` | 标量字段 A |
| `+0x70` | 标量字段 B |
| `+0x78`、`+0x80`、`+0x88` | 参考方向向量 |

最小 payload 为 `0x90` 字节。

结合 Torus 的一般构造，两个标量通常对应主半径和管半径，但这里只把偏移作为直接证据。

## 13. Sp-curve：`0x89`

| 偏移 | 内容 |
|---:|---|
| `+0x31` | 一字节标志 |
| `+0x32` | 一字节标志 |
| `+0x40` | 参数下界，初始化为 NaN |
| `+0x48` | 参数上界，初始化为 NaN |
| `+0x50` | 指针 A |
| `+0x58` | 指针 B |

`MAK_sp_curve` 接收两个节点指针，从而形成“曲面 + p-curve”的组合关系。两个指针的具体对应关系还需要结合 p-curve 查询函数确认，所以本文只保留 `pointer A/B`。

最小 payload 为 `0x60` 字节。

## 14. 内部变长几何 node

### 14.1 Basic segment：`0x2a`

`DS_alloc_node(0x2a, element_count, ...)` 使用可变长度 descriptor。

固定前缀为 `0x40` 字节：

```text
+0x00 ... +0x37  fixed metadata / invalid-value sentinels
+0x40             variable data begins
```

后面的元素按 8 字节连续存放。

### 14.2 Basic patch：`0x40`

固定前缀为 `0x50` 字节：

```text
+0x00 ... +0x4f  metadata / sentinel values
+0x50             variable patch data begins
```

`element_count` 由三个维度相乘得到：

```text
element_count = count0 × count1 × count2
```

### 14.3 Bezier curve：`0x67`

| 偏移 | 宽度 | 内容 |
|---:|---:|---|
| `+0x00` | 2 | 类型/阶数字段 |
| `+0x04` | 4 | `count` |
| `+0x08` | 2 | 第二个类型字段 |
| `+0x0a` | 1 | 标志 |
| `+0x10` | 变长 | 8 字节元素数组 |

节点请求的关键是：

```c
DS_alloc_node(0x67, count, allocation_kind, 0);
```

因此可以看到：变量 `count` 同时用于申请额外的 `stride × count` 空间，并写入 payload 的 `+0x04`。

### 14.4 Bezier surface：`0x68` 和 `0x6c`

主 surface node 使用 `0x68`：

| 偏移 | 宽度 | 内容 |
|---:|---:|---|
| `+0x00` | 2 | 第一方向阶数 |
| `+0x04` | 4 | 第一方向数量 |
| `+0x08` | 4 | 第二方向数量 |
| `+0x0c` | 2 | 第二方向阶数 |
| `+0x0e` | 2 | 其他 surface 字段 |
| `+0x10` | 1 | 标志 |
| `+0x18` | 8 | `0x6c` 权重/附加数据节点指针 |
| `+0x20` | 变长 | 控制点数据数组 |

当需要额外数组时，它再次调用：

```c
DS_alloc_node(0x6c, count, allocation_kind, 0);
```

`0x6c` 节点自身从 `+0x00` 开始保存 8 字节元素。

这说明高层几何 node 可以引用另一个变长 DS node，而不是把所有数据都强行放进同一个固定结构。

## 15. payload 大小计算的实际例子

对于固定大小的 Plane：

```text
DS request size
= payload size + 0x28
= 0x80 + 0x28
= 0xa8 bytes
```

allocator 再把请求向上对齐到 8 字节 grain。

对于 Bezier curve：

```text
payloadSize
= fixedPrefixSize + elementStride × count
+ optional user field
```

`DS__node_size(0x67, count)` 正是使用这一规则。

## 16. 几何 node 和拓扑几何绑定

Parasolid 不把 Curve、Surface、Point 全部复制进拓扑 node，而是在拓扑 payload 中保存几何指针：

```text
vertex + 0x28 -> Point node
edge   + 0x68 -> Curve node
face   + 0x68 -> Surface node
fin    + 0x40 -> p-curve / geometry
```

因此创建实体时通常分成两步：

```text
1. EUL 创建并组织 Body/Region/Shell/Face/Loop/Fin/Edge/Vertex
2. MAK_* 创建 Plane/Line/Point，再附加到 Face/Edge/Vertex
```

这解释了为什么块体构造链中会先出现一组 EUL 操作，随后出现：

```text
MAK_plane × 6
MAK_line × 12
MAK_point × 8
```

两类 node 共用同一套 DS header、tag tree 和 allocator，但 payload 各自保持不同的布局。

## 17. 置信度总结

### 直接证据

- 所有 `DS_alloc_node` 的 type code。
- 所有写入 offset。
- 三坐标向量分组。
- `VEC_perpendicular` 生成的参考方向。
- sphere 的默认单位 Z 轴。
- 变长 segment/patch/Bezier 数据数组和 `extra_count`。
- `0x68 -> 0x6c` 的附加数据节点关系。
- 拓扑 payload 中的几何指针。

### 强推断

- Point 的 XYZ。
- Line 的起点和方向。
- Circle 的中心、法向和半径。
- Plane 的位置、法向和参考方向。
- Sphere 的球心、半径和基向量。
- 圆柱、圆锥、圆环中若干标量参数的几何含义。

### 尚未完全恢复

- `GDS` 公共前缀内部所有字段的名称。
- 各种表面在 `+0x30` 处一字节标志的完整枚举。
- Cone 中三个标量的精确业务名称。
- Sp-curve 两个指针的准确角色。
- 所有 node descriptor 的最终固定大小和 user-field 策略。

## 18. 本地代码同步

规范化几何 payload 实现位于：

[parasolid_geometry_payloads.h](../../include/geometry/parasolid_geometry_payloads.h)

该头文件定义：

```text
Vector3Payload
PointNodeData
LineNodeData
CircleNodeData
EllipseNodeData
PlaneNodeData
CylinderNodeData
ConeNodeData
SphereNodeData
TorusNodeData
SpCurveNodeData
```

所有已恢复字段都有编译期偏移断言，例如：

```text
PointNodeData.position              +0x28
LineNodeData.origin                 +0x38
CircleNodeData.radius               +0x80
EllipseNodeData.minor_radius        +0x88
PlaneNodeData.x_direction           +0x68
CylinderNodeData.radius             +0x68
ConeNodeData.x_direction            +0x80
SphereNodeData.x_direction          +0x70
TorusNodeData.x_direction           +0x78
SpCurveNodeData.surface             +0x58
```

当前 C++ 包装类：

```text
Point        : GeometryObject + PointNodeData
LineCurve    : Curve          + LineNodeData
CircleCurve  : Curve          + CircleNodeData
EllipseCurve : Curve          + EllipseNodeData
PlaneSurface : Surface        + PlaneNodeData
Cylinder     : Surface        + CylinderNodeData
Cone         : Surface        + ConeNodeData
Sphere       : Surface        + SphereNodeData
Torus        : Surface        + TorusNodeData
SpCurve      : Curve          + SpCurveNodeData
```

`PointNodeData`、`LineNodeData`、`CircleNodeData` 等均已改为纯数据布局。
已恢复的 Parasolid 字段直接位于对应偏移；本地用户字段只包含指针、整数和浮点数。
`SpCurve` 是否拥有参数曲线使用节点内的 POD 标志保存，不再在节点中放
`unique_ptr`。NURBS 和裁剪曲面的 `KnotVector`、控制点网格、裁剪环向量等复杂
C++ 状态全部放入节点外的实现对象，节点内只保留一个 `void*` 指针。

包装类本身不声明数据成员。构造、geometry setter、clone 和反序列化只写入纯
`NodeData` 或它指向的外部实现对象。

测试位于：

[test_parasolid_geometry_payloads.cpp](../../apitest/test_parasolid_geometry_payloads.cpp)

当前覆盖：

- 所有关键偏移；
- Point/Line 字段更新；
- Circle/Ellipse/Plane 的中心、轴和方向；
- Cylinder/Cone/Sphere/Torus 的位置、主轴、半径和范围；
- SpCurve 的 surface、p-curve 和参数范围；
- clone 后的规范化 payload 复制。

当前结果：

```text
[parasolid-payload]
72 assertions in 7 test cases
```

相关回归：

```text
[ds]                         2039 assertions / 10 cases
*PK_BODY_boolean_2*          1179 assertions / 16 cases
exclude find_discontinuity    8446 assertions / 457 cases
```

Release `oddemo` 构建通过。
