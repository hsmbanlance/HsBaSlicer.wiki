# Lua 脚本系统

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与数据交换](#性能与数据交换)
8. [调试与故障排除](#调试与故障排除)
9. [结论](#结论)
10. [附录：Lua API 参考](#附录lua-api-参考)

## 引言
本文件面向 HsBaSlicer 的 Lua 脚本系统，系统性说明以下主题：
- Lua 脚本接口的注册机制、生命周期与环境初始化
- C++ 与 Lua 之间的数据类型映射与表编码约定
- 几何操作、模型处理、路径生成等可用函数与模块
- 自定义填充算法、支撑生成器与导出脚本的编写方式
- 脚本执行环境、错误处理机制与调试技巧
- 脚本与 C++ 核心的数据交换格式与性能考虑

## 项目结构
Lua 脚本能力由多个层次协作实现：
- DllHsBaSlicer 提供对外 C ABI 的扩展函数注册入口（2D/3D/File/事件回调）
- LibHsBaSlicer 内部维护按阶段分类的 Lua 注册函数池，并在各流水线阶段创建 Lua 状态时注入
- 2D 层提供多边形与点的 Lua 适配器及几何操作函数
- Support 层提供基于 Lua 的自定义支撑生成器
- PolygonFill 提供基于 Lua 的自定义填充入口
- 通用类型系统通过 AnyObject 反射将常见数学与几何类型暴露给 Lua

```mermaid
graph TB
subgraph "外部集成"
App["应用或引擎"]
end
subgraph "DLL 接口层"
CABI["C ABI<br/>HsBaAdd2DFunction / HsBaAdd3DFunction / HsBaAddFileFunction / HsBaAddEventCallback"]
end
subgraph "库核心"
Pool["Lua 注册函数池<br/>Add2DFunctions / Add3DFunctions / AddFileFunctions"]
Pipeline["流水线执行<br/>RunLuaPipeline"]
Types["通用类型注册<br/>RegisterCommonAnyObjectTypes"]
end
subgraph "2D 几何"
PolyOps["多边形操作<br/>booleanOperation / union / intersection / offsetOperation / area / make*"]
Adapter["Lua <-> Polygon 转换"]
end
subgraph "支撑与填充"
LuaSupport["LuaSupport<br/>自定义支撑生成器"]
LuaFill["LuaCustomFillString<br/>自定义填充"]
end
App --> CABI
CABI --> Pool
Pipeline --> Types
Pipeline --> PolyOps
Pipeline --> LuaSupport
Pipeline --> LuaFill
LuaSupport --> PolyOps
LuaFill --> PolyOps
PolyOps --> Adapter
```

**图示来源**
- `lua_register.h:21-31`
- `lua_register.cpp:11-40`
- `LuaAddFunction.hpp:24-74`
- `lua_pipeline.cpp:960-994`
- `LuaCommonTypes.cpp:469-531`
- `LuaAdapter.cpp:311-329`
- `LuaSupport.cpp:113-178`
- `PolygonFill.hpp:122-136`

**章节来源**
- `lua_register.h:1-38`
- `lua_register.cpp:1-43`
- `LuaAddFunction.hpp:1-78`
- `LuaCommonTypes.hpp:20-45`
- `LuaAdapter.hpp:16-81`
- `LuaSupport.hpp:21-67`
- `PolygonFill.hpp:122-136`

## 核心组件
本节聚焦 Lua 脚本系统的五个关键组件及其职责。

- C ABI 扩展注册入口
  - 提供 HsBaAdd2DFunction、HsBaAdd3DFunction、HsBaAddFileFunction、HsBaAddEventCallback
  - 用于在进程启动或引擎初始化时注册自定义 Lua 函数和事件回调

- 内部注册函数池
  - Add2DFunctions、Add3DFunctions、AddFileFunctions、GetEventCallbacks
  - 保存各阶段的 Lua 注册回调，供流水线阶段创建 Lua 状态时调用

- 通用类型系统
  - RegisterCommonAnyObjectTypes、InstallCommonAnyObjectTypes
  - 将 Eigen 向量/矩阵/四元数、Clipper2 点/多边形、基础标量类型注册为 AnyObject，并暴露 new_*/cast_* 全局函数

- 2D 几何与多边形适配器
  - Push/Pull 多边形与点到 Lua 表
  - 注册 PolygonOperations 命名空间下的布尔运算、偏移、凸包、面积、构造器等函数

- 支撑与填充脚本接口
  - LuaSupport：以 Lua 脚本替换内置支撑算法，支持 inline 或文件脚本，支持外部注册函数注入
  - LuaCustomFillString：以 Lua 脚本替换内置填充算法，返回填充多边形

**章节来源**
- `lua_register.h:21-31`
- `LuaAddFunction.hpp:24-74`
- `LuaCommonTypes.hpp:148-183`
- `LuaCommonTypes.cpp:469-531`
- `LuaAdapter.hpp:16-81`
- `LuaAdapter.cpp:311-329`
- `LuaSupport.hpp:21-67`
- `PolygonFill.hpp:122-136`

## 架构总览
下图展示从外部集成到 Lua 脚本执行的完整流程。

```mermaid
sequenceDiagram
participant App as "应用或引擎"
participant DLL as "DllHsBaSlicer"
participant Core as "LibHsBaSlicer"
participant L as "Lua 状态"
participant Script as "用户脚本"
App->>DLL : 调用 HsBaAdd3DFunction / HsBaAdd2DFunction / HsBaAddFileFunction
DLL->>Core : Add3DFunctions / Add2DFunctions / AddFileFunctions
Note over Core : 注册函数指针保存到对应阶段池
App->>Core : RunLuaPipeline(ctx)
Core->>L : MakeUniqueLuaState()
Core->>L : SetupLuaPipelineEnvironment(...)
Core->>L : InstallCommonAnyObjectTypes()
Core->>L : 执行预置脚本 ctx.script
Core->>L : 加载并执行脚本文件 ctx.script_file
L->>Script : 调用 generate_fill / generate_support / 导出函数
Script-->>L : 返回多边形/路径/文件结果
L-->>Core : 结果对象
Core-->>App : 流水线输出
```

**图示来源**
- `lua_register.cpp:11-40`
- `LuaAddFunction.hpp:24-74`
- `lua_pipeline.cpp:960-994`
- `LuaCommonTypes.cpp:514-531`

## 详细组件分析

### C ABI 扩展注册机制
- 外部通过 C ABI 注册三类函数和一个事件回调：
  - 2D 函数：支撑、填充、SLA 输出阶段可用
  - 3D 函数：切片、支撑阶段可用
  - File 函数：SLS/SLA 输出阶段可用
  - 事件回调：例如 zipper.on_add、db.on_query
- 内部将回调存入对应阶段池，供流水线阶段创建 Lua 状态时注入

```mermaid
flowchart TD
Start(["进程启动"]) --> Reg["注册扩展函数<br/>HsBaAdd2DFunction / HsBaAdd3DFunction / HsBaAddFileFunction / HsBaAddEventCallback"]
Reg --> Store["存储到阶段池<br/>Add2DFunctions / Add3DFunctions / AddFileFunctions"]
Store --> Wait["等待流水线运行"]
Wait --> End(["流水线阶段创建 Lua 状态时注入"])
```

**图示来源**
- `lua_register.h:21-31`
- `lua_register.cpp:11-40`
- `LuaAddFunction.hpp:24-74`

**章节来源**
- `lua_register.h:1-38`
- `lua_register.cpp:1-43`
- `LuaAddFunction.hpp:1-78`

### 通用类型系统与 AnyObject 映射
- 常见类型包括：
  - Eigen 向量 Vector2f/Vector3f/Vector4f、Vector2d/Vector3d/Vector4d、Vector2i/Vector3i/Vector4i
  - Eigen 矩阵 Matrix2d/Matrix3d/Matrix4d/MatrixXf/MatrixXi
  - Eigen 四元数 Quaternionf/Quaterniond
  - Clipper2 点 Point2D/Point2
  - Clipper2 多边形 PolygonD/PolygonsD/Polygon/Polygons
  - 基础标量 int/long/longlong/size_t/double/float/bool/string/cstring
- 每种类型暴露 new_<Name> 与 cast_<Name> 全局函数，以及反射字段 x/y/(z)/(w)
- 表编码约定：
  - 固定向量/四元数：带键 {x, y, (z), (w)}；也接受序列 {v1, v2, ...}
  - 矩阵：嵌套行序列 {{r1}, {r2}, ...}
  - Clipper2 点：{x, y}
  - 多边形/多边形集合：点序列或多边形序列

```mermaid
classDiagram
class AnyObject {
+invoke("cast_Vector2f")
+invoke("cast_PolygonD")
+ForeachField()
}
class CommonTypes {
+RegisterCommonAnyObjectTypes(L)
+InstallCommonAnyObjectTypes()
+GetCommonAnyObjectTypes()
}
class LuaTableAdapter {
+GetNewFuncPair()
+GetCastFuncPair()
+New(L)
+Cast(L)
}
CommonTypes --> LuaTableAdapter : "注册 new_/cast_"
LuaTableAdapter --> AnyObject : "包装原生类型"
```

**图示来源**
- `LuaCommonTypes.hpp:20-45`
- `LuaCommonTypes.hpp:148-183`
- `LuaCommonTypes.cpp:342-389`
- `LuaCommonTypes.cpp:438-531`

**章节来源**
- `LuaCommonTypes.hpp:20-45`
- `LuaCommonTypes.hpp:110-143`
- `LuaCommonTypes.hpp:148-183`
- `LuaCommonTypes.cpp:30-76`
- `LuaCommonTypes.cpp:78-200`
- `LuaCommonTypes.cpp:202-337`
- `LuaCommonTypes.cpp:342-531`

### 2D 几何与多边形操作
- 多边形与点在 Lua 中的表示：
  - 点：{x=.., y=..}
  - 多边形：点数组
  - 多边形集合：多边形数组
- 提供的几何函数（均位于 PolygonOperations 命名空间）：
  - booleanOperation(polygons_a, polygons_b, op)
  - union / intersection / difference / xor
  - offsetOperation(polys, delta)
  - convexHullOperation / concaveHullOperation
  - area(poly)
  - makeRectangle(x, y, width, height)
  - makeCircle(cx, cy, radius [, segments])
  - makeEllipse(cx, cy, rx, ry [, segments [, rotation]])
  - makeRegularPolygon(cx, cy, radius, sides [, rotation])
  - textToPolygons(text, font_file, font_size [, x [, y [, curve_segments]]])
  - dumpPolygon / dumpPolygons（可选编译宏 HSBA_POLYGON_DUMP）

```mermaid
flowchart TD
In["输入多边形表"] --> Conv["转换为 C++ 多边形"]
Conv --> Op["执行几何操作"]
Op --> Out["返回多边形表"]
subgraph "可用操作"
B["booleanOperation"]
U["union"]
I["intersection"]
D["difference"]
X["xor"]
O["offsetOperation"]
CH["convexHullOperation"]
CHc["concaveHullOperation"]
A["area"]
R["makeRectangle"]
C["makeCircle"]
E["makeEllipse"]
RP["makeRegularPolygon"]
T["textToPolygons"]
end
```

**图示来源**
- `LuaAdapter.cpp:22-53`
- `LuaAdapter.cpp:56-106`
- `LuaAdapter.cpp:108-153`
- `LuaAdapter.cpp:155-273`
- `LuaAdapter.cpp:311-329`
- `LuaAdapter.cpp:487-491`

**章节来源**
- `LuaAdapter.hpp:16-81`
- `LuaAdapter.cpp:1-493`

### 自定义填充算法
- 入口函数：
  - LuaCustomFillString(polygons, script, functionName="generate_fill", lineThickness=0.5, lua_reg)
- 脚本约定：
  - 可定义 generate_fill(poly) 函数，接收当前层多边形，返回填充多边形
  - 可使用 PolygonOperations 进行几何计算
- 示例脚本：
  - tests/PolygonFill/custom_fill.lua：返回两条对角线作为填充
  - samples/FDM/scripts/my_infill.lua：根据角度和间距生成平行线填充，并与轮廓做交集裁剪

```mermaid
sequenceDiagram
participant Fill as "PolygonFill"
participant L as "Lua 状态"
participant Script as "custom_fill.lua / my_infill.lua"
Fill->>L : 创建 Lua 状态并注入 PolygonOperations
Fill->>L : 执行脚本代码
Fill->>Script : 调用 generate_fill(current_layer)
Script-->>Fill : 返回填充多边形
```

**图示来源**
- `PolygonFill.hpp:122-136`
- `custom_fill.lua:1-16`
- `my_infill.lua:1-89`

**章节来源**
- `PolygonFill.hpp:122-136`
- `custom_fill.lua:1-16`
- `my_infill.lua:1-89`

### 自定义支撑生成器
- LuaSupport 类：
  - 支持内联脚本或脚本文件
  - 支持指定函数名（默认 generate_support）
  - 支持注入外部 2D+3D 注册函数
- Lua 环境全局变量：
  - current_layer：当前层多边形
  - prev_layer：上一层多边形
  - layer_height：层高
  - config：支撑配置表（overhang_angle_threshold、support_diameter、support_gap、support_density、support_pattern、tree_branch_angle、tree_max_branch_radius、honeycomb_cell_size 等）
- 可用模块：
  - PolygonOperations：几何操作
  - Support：new_plane/new_tree/new_honeycomb/new_sla/generate/detect_overhang/default_config

```mermaid
flowchart TD
Start(["开始支撑生成"]) --> Env["SetupLuaEnvironment<br/>current_layer / prev_layer / layer_height / config"]
Env --> ExtRegs["注入外部注册函数"]
ExtRegs --> Load["加载脚本inline 或 file"]
Load --> Exec["执行脚本 chunk"]
Exec --> CallFn{"是否指定函数名？"}
CallFn --> |是| Invoke["调用 generate_support()"]
CallFn --> |否| Skip["跳过函数调用"]
Invoke --> Result["读取返回值或 support_polys 全局"]
Skip --> Result
Result --> End(["返回支撑多边形"])
```

**图示来源**
- `LuaSupport.cpp:19-90`
- `LuaSupport.cpp:113-178`
- `my_support.lua:1-83`

**章节来源**
- `LuaSupport.hpp:21-81`
- `LuaSupport.cpp:1-180`
- `my_support.lua:1-83`

### 流水线执行环境与生命周期
- RunLuaPipeline：
  - 创建 Lua 状态
  - 设置环境：安装公共类型、注入上下文全局变量、注册 hsba 表
  - 先执行预置脚本 ctx.script，再加载并执行脚本文件 ctx.script_file
- 生命周期要点：
  - 每个阶段使用独立 Lua 状态
  - 公共类型注册具有 per-state 守卫，避免重复注册
  - 外部注册函数在阶段初始化时注入

```mermaid
sequenceDiagram
participant Pipe as "RunLuaPipeline"
participant L as "Lua 状态"
participant Types as "公共类型"
participant Ctx as "上下文全局"
participant Script as "预置脚本/脚本文件"
Pipe->>L : MakeUniqueLuaState()
Pipe->>L : SetupLuaPipelineEnvironment(...)
Pipe->>Types : InstallCommonAnyObjectTypes()
Pipe->>Ctx : InjectContextGlobals(L, ctx)
Pipe->>Script : 执行 ctx.script
Pipe->>Script : 加载并执行 ctx.script_file
```

**图示来源**
- `lua_pipeline.cpp:950-994`
- `LuaCommonTypes.cpp:514-531`

**章节来源**
- `lua_pipeline.cpp:950-994`
- `LuaCommonTypes.cpp:469-531`

## 依赖关系分析
- 外部集成依赖 DllHsBaSlicer 的 C ABI 注册函数
- 内部依赖 LibHsBaSlicer 的注册函数池与通用类型系统
- 2D 几何依赖 LuaAdapter 的多边形转换与几何函数
- 支撑与填充依赖各自的 Lua 接口与 PolygonOperations

```mermaid
graph LR
External["外部集成"] --> CABI["DllHsBaSlicer C ABI"]
CABI --> Pools["LibHsBaSlicer 注册函数池"]
Pools --> Pipeline["流水线执行"]
Pipeline --> Types["通用类型系统"]
Pipeline --> Geo["2D 几何与多边形适配器"]
Pipeline --> Support["自定义支撑生成器"]
Pipeline --> Fill["自定义填充"]
```

**图示来源**
- `lua_register.h:21-31`
- `LuaAddFunction.hpp:24-74`
- `lua_pipeline.cpp:960-994`
- `LuaCommonTypes.cpp:514-531`
- `LuaAdapter.cpp:487-491`
- `LuaSupport.cpp:113-178`
- `PolygonFill.hpp:122-136`

**章节来源**
- `lua_register.h:1-38`
- `LuaAddFunction.hpp:1-78`
- `lua_pipeline.cpp:950-994`
- `LuaCommonTypes.cpp:469-531`
- `LuaAdapter.cpp:1-493`
- `LuaSupport.cpp:1-180`
- `PolygonFill.hpp:122-136`

## 性能与数据交换
- 数据交换格式
  - 多边形与点使用 Lua 表传递，存在多次拷贝与解析开销
  - 大模型建议尽量在 C++ 侧完成复杂计算，仅在必要时将结果以最小必要数据传回 Lua
- 类型转换成本
  - new_/cast_ 会复制值，频繁调用会产生额外内存分配
  - 对大型矩阵或多边形集合，优先使用引用或减少往返次数
- 脚本执行策略
  - 预置脚本仅用于参数预处理，主逻辑放在脚本文件中
  - 避免在每层重复加载脚本，复用已编译的 chunk
- 几何操作优化
  - 使用 PolygonOperations 的批量操作（如 union/intersection）减少中间表数量
  - 合理设置线段分段数（如 makeCircle/makeEllipse 的 segments），平衡精度与性能

[本节为通用指导，不直接分析具体文件]

## 调试与故障排除
- 常见错误来源
  - 脚本语法错误或运行时异常：LuaSupport 抛出 RuntimeError，包含 Lua 错误消息
  - 参数类型不匹配：PolygonOperations 函数校验失败，抛出错误
  - 脚本文件打开失败：RunLuaPipeline 返回错误信息
- 调试建议
  - 在脚本中打印中间结果，或使用 dumpPolygon/dumpPolygons（需启用 HSBA_POLYGON_DUMP）
  - 逐步缩小问题范围：先用简单脚本验证环境，再引入复杂逻辑
  - 检查 config 字段是否正确传入，确保支撑生成器的模式与参数一致
- 错误处理机制
  - LuaSupport::Generate 在 load/pcall/函数调用失败时抛出 RuntimeError
  - PolygonOperations 函数在参数校验失败时调用 luaL_error

**章节来源**
- `LuaSupport.cpp:131-178`
- `LuaAdapter.cpp:16-53`
- `lua_pipeline.cpp:982-994`

## 结论
HsBaSlicer 的 Lua 脚本系统通过清晰的注册机制、稳定的类型映射和丰富的几何操作，为自定义填充、支撑生成与导出提供了灵活而强大的扩展能力。理解其生命周期、数据交换格式与错误处理机制，有助于编写高效、可靠的脚本，并在生产环境中稳定运行。

[本节为总结性内容，不直接分析具体文件]

## 附录：Lua API 参考

### 几何操作（PolygonOperations）
- booleanOperation(polygons_a, polygons_b, operation)
- union(polygons_a, polygons_b)
- intersection(polygons_a, polygons_b)
- difference(polygons_a, polygons_b)
- xor(polygons_a, polygons_b)
- offsetOperation(polys, delta)
- convexHullOperation(polys)
- concaveHullOperation(polys, additional_points)
- area(poly)
- makeRectangle(x, y, width, height)
- makeCircle(cx, cy, radius [, segments])
- makeEllipse(cx, cy, rx, ry [, segments [, rotation]])
- makeRegularPolygon(cx, cy, radius, sides [, rotation])
- textToPolygons(text, font_file, font_size [, x [, y [, curve_segments]]])
- dumpPolygon(poly, filename [, close_path])（可选）
- dumpPolygons(polys, filename [, close_path])（可选）

**章节来源**
- `LuaAdapter.cpp:22-273`
- `LuaAdapter.cpp:311-329`
- `LuaAdapter.cpp:487-491`

### 支撑生成（Support 模块）
- Support.new_plane()
- Support.new_tree()
- Support.new_honeycomb()
- Support.new_sla()
- Support.generate(generator, current_layer, prev_layer, layer_height, cfg)
- Support.detect_overhang(current_layer, prev_layer, layer_height, angle)
- Support.default_config()

**章节来源**
- `LuaSupport.cpp:67-90`
- `my_support.lua:19-27`

### 填充脚本（generate_fill）
- 函数签名：generate_fill(current_layer) -> polygons
- 可用工具：PolygonOperations
- 示例脚本：
  - custom_fill.lua
  - my_infill.lua

**章节来源**
- `custom_fill.lua:1-16`
- `my_infill.lua:1-89`

### 通用类型（AnyObject）
- new_<Type>(table)：从 Lua 表创建 AnyObject
- cast_<Type>()：从 AnyObject 转换为 Lua 表
- 支持类型：
  - Vector2f/Vector3f/Vector4f
  - Vector2d/Vector3d/Vector4d
  - Vector2i/Vector3i/Vector4i
  - Matrix2d/Matrix3d/Matrix4d/MatrixXf/MatrixXi
  - Quaternionf/Quaterniond
  - Point2D/Point2
  - PolygonD/PolygonsD/Polygon/Polygons
  - int/long/longlong/size_t/double/float/bool/string/cstring

**章节来源**
- `LuaCommonTypes.hpp:110-143`
- `LuaCommonTypes.cpp:391-435`
- `LuaCommonTypes.cpp:438-531`