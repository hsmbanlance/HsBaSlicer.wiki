# 核心库架构设计

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与构建特性](#性能与构建特性)
8. [初始化、生命周期与资源清理](#初始化生命周期与资源清理)
9. [故障排除指南](#故障排除指南)
10. [结论](#结论)

## 引言
本文件面向 LibHsBaSlicer 核心库的架构设计与实现细节，重点说明：
- 模块化设计原则与子系统边界
- **新增：流水线内核架构** - 从 DllHsBaSlicer 提取的统一内核模式
- C++ API 导出机制（HSBA_SLICER_LIB_API）与预编译头组织
- 版本信息管理接口与生成流程
- 各子系统之间的交互关系与数据流向
- 库的初始化、生命周期管理与资源清理策略
- 架构决策的技术背景与权衡

LibHsBaSlicer 是 HsBaSlicer 的核心 C++ 库，提供预处理、切片、支撑、填充、路径生成、SLA 地板/渲染/打包、SLS 导出、文件传输与 Lua 扩展等能力。**重大架构变更**：流水线编排逻辑已从 DllHsBaSlicer 提取到 LibHsBaSlicer/Pipeline 层，引入统一的内核类型系统和同步/异步执行模式。

**章节来源**
- `docs/en/README.md:36-42`
- `docs/zh/LibHsBaSlicer/README.md:1-16`

## 项目结构
LibHsBaSlicer 采用"按功能域划分"的模块化结构，每个子目录对应一个可独立理解的能力域：
- Preprocess：模型加载、变换、查询、布尔运算与抽壳
- Slice：网格平面切片与拓扑复用
- Support：FDM/SLA/Lua 支撑截面生成
- Fill：多边形填充模式
- Path：G-code 路径生成与优化
- Floor：SLA 地板/筏生成、层图渲染与 zip 打包
- Transfer：远程执行器文件传输
- ParamStore：工艺参数存储
- Extends：Lua 函数注册、事件回调与 C++ 事件源
- **新增：Pipeline**：统一的流水线编排内核，包含 FDM、SLA、SLS、SLM、LOM、TDP、WAAM、Custom 等工艺类型的标准实现

```mermaid
graph TB
subgraph "LibHsBaSlicer"
Pre["Preprocess<br/>模型预处理"]
Sli["Slice<br/>网格切片"]
Sup["Support<br/>支撑生成"]
Fil["Fill<br/>多边形填充"]
Pat["Path<br/>路径生成"]
Flo["Floor<br/>SLA 地板/渲染/打包"]
Tra["Transfer<br/>文件传输"]
Par["ParamStore<br/>参数存储"]
Ext["Extends<br/>Lua 扩展与事件"]
Pipe["Pipeline<br/>流水线编排内核"]
end
Pre --> Sli
Sli --> Sup
Sli --> Fil
Sup --> Pat
Fil --> Pat
Pat --> Flo
Flo --> Tra
Par -.-> Pat
Ext -.-> Pat
Pipe --> Pre
Pipe --> Sli
Pipe --> Sup
Pipe --> Fil
Pipe --> Pat
Pipe --> Flo
```

**图表来源**
- `docs/zh/LibHsBaSlicer/README.md:18-31`
- `LibHsBaSlicer/Pipeline/kernel_types.hpp:1-67`

**章节来源**
- `docs/zh/LibHsBaSlicer/README.md:1-31`

## 核心组件
LibHsBaSlicer 对外暴露的 C++ API 以自由函数为主，所有公共符号通过 HSBA_SLICER_LIB_API 宏进行平台相关的导出/导入控制。主要组件包括：
- 预处理：LoadModel/TranslateModel/RotateModel/ScaleModel/BooleanUnion/Difference/Intersection/Xor 等
- 切片：Slice/UnSafeSlice/SliceLua/BuildSliceTopology/SliceLayer
- 支撑：GenerateFdmSupport/GenerateAllFdmSupport/GenerateAllSlaSupport/GenerateAllLuaSupport
- 填充：FillPolygon/FillWithBorder/LuaCustomFillByFile
- 路径：GenerateGCodePath/GenerateGCodePathV2/GenerateGCodePathSpiral/PolygonsToGPoints
- SLA 地板：GenerateFloorContact/GenerateFloorRaft/RenderPolygonsToImage/SaveSlaPackage
- **新增：流水线内核**：RunFdm/RunSla/RunSls/RunSlm/RunLom/RunTdp/RunWaam/RunCustom
- 版本信息：GetVersionJson/GetVersionXml

这些接口均位于各自子模块的头文件中，并通过 export.h 中的 HSBA_SLICER_LIB_API 统一修饰。

**章节来源**
- `LibHsBaSlicer/Preprocess/model_preprocess.hpp:22-120`
- `LibHsBaSlicer/Slice/mesh_slice.hpp:22-103`
- `LibHsBaSlicer/Support/fdm_support.hpp:19-67`
- `LibHsBaSlicer/Fill/polygon_fill.hpp:17-53`
- `LibHsBaSlicer/Path/path_generator.hpp:20-91`
- `LibHsBaSlicer/Floor/sla_floor.hpp:21-195`
- `LibHsBaSlicer/Pipeline/fdm_pipeline.hpp:24-49`
- `LibHsBaSlicer/Pipeline/sla_pipeline.hpp:23-49`
- `LibHsBaSlicer/version_info.hpp:15-25`

## 架构总览
LibHsBaSlicer 处于 HsBaSlicer 体系的中层位置，**经过重大架构重构后**：
- 底层基础库：HsBaSlicerBase、HsBaSlicerMesh、HsBaSlicer2D、HsBaPaths、HsBaSupport 等
- 核心库：LibHsBaSlicer（C++ 静态/共享库），**新增 Pipeline 层作为统一编排内核**
- 上层封装：DllHsBaSlicer（纯 C ABI）、ModuleHsBaSlicer（C++20 模块类封装）

```mermaid
graph TB
Host["宿主应用<br/>Qt/wxWidgets/Unity/UE/Android/iOS..."]
Dll["DllHsBaSlicer<br/>纯 C ABI 流水线接口"]
Mod["ModuleHsBaSlicer<br/>C++20 模块类封装"]
Lib["LibHsBaSlicer<br/>核心 C++ 库"]
Pipe["Pipeline 层<br/>统一编排内核"]
Base["HsBaSlicerBase<br/>基础工具与类型"]
Mesh["HsBaSlicerMesh<br/>网格模型抽象"]
TwoD["HsBaSlicer2D<br/>2D 几何与填充"]
Paths["HsBaPaths<br/>路径输出"]
Support["HsBaSupport<br/>支撑算法"]
Host --> Dll
Host --> Mod
Dll --> Pipe
Mod --> Pipe
Pipe --> Lib
Lib --> Base
Lib --> Mesh
Lib --> TwoD
Lib --> Paths
Lib --> Support
```

**图表来源**
- `docs/en/README.md:36-42`
- `ModuleHsBaSlicer/CMakeLists.txt:1-29`
- `LibHsBaSlicer/CMakeLists.txt:85-100`
- `LibHsBaSlicer/Pipeline/kernel_types.hpp:1-17`

**章节来源**
- `docs/en/README.md:36-42`
- `ModuleHsBaSlicer/CMakeLists.txt:1-29`
- `LibHsBaSlicer/CMakeLists.txt:85-100`

## 详细组件分析

### 流水线编排内核架构（新增）
**重大架构变更**：流水线编排逻辑已从 DllHsBaSlicer 提取到 LibHsBaSlicer/Pipeline 层，形成统一的内核架构。

#### 内核类型系统
`kernel_types.hpp` 定义了共享的 C++ 类型，包括：
- `GeometryCapture`：每层几何捕获结构，包含轮廓、填充、支撑、Z 坐标和路径数据
- `Hooks`：原生回调钩子系统，包含进度报告和协作取消标志

```mermaid
classDiagram
class GeometryCapture {
+bool valid
+vector~PolygonsD~ outlines
+vector~PolygonsD~ fills
+vector~PolygonsD~ supports
+vector~double~ zs
+vector~double~ path_xyz
}
class Hooks {
+function~void(int, string_view)~ progress
+const atomic~bool*~ cancel_flag
}
class FdmOutput {
+bool success
+int total_layers
+string gcode
+string error
+double elapsed_seconds
+bool cancelled
+GeometryCapture geometry
}
class SlaOutput {
+bool success
+int total_layers
+string export_path
+string error
+double elapsed_seconds
+bool cancelled
+GeometryCapture geometry
}
GeometryCapture --> PolygonsD
Hooks --> atomic
FdmOutput --> GeometryCapture
SlaOutput --> GeometryCapture
```

**图表来源**
- `LibHsBaSlicer/Pipeline/kernel_types.hpp:39-62`
- `LibHsBaSlicer/Pipeline/fdm_pipeline.hpp:32-41`
- `LibHsBaSlicer/Pipeline/sla_pipeline.hpp:32-41`

#### 统一执行模式
所有流水线遵循相同的同步执行模式：
- `RunFdm` / `RunSla` / `RunSls` / `RunSlm` / `RunLom` / `RunTdp` / `RunWaam` / `RunCustom`
- 每个函数接受 C-ABI 配置结构和 Hooks 钩子系统
- 返回标准化的输出结构，包含成功状态、错误信息和可选的几何捕获数据

```mermaid
flowchart TD
Config["C-ABI 配置结构"] --> Kernel["Kernel::Run* 函数"]
Hooks["Hooks 钩子系统"] --> Kernel
Kernel --> Process["内部处理逻辑"]
Process --> Output["标准化输出结构"]
Output --> Success{"是否成功?"}
Success --> |是| Result["成功结果"]
Success --> |否| Error["错误信息"]
```

**图表来源**
- `LibHsBaSlicer/Pipeline/fdm_pipeline.hpp:43-49`
- `LibHsBaSlicer/Pipeline/sla_pipeline.hpp:43-49`
- `LibHsBaSlicer/Pipeline/custom_pipeline.hpp:39-45`

#### 并行执行机制
基于 `base/parallel.hpp` 提供的并行执行框架：
- `ParallelForLayers`：层间并行处理，支持进度报告
- `ParallelMapLayers`：映射操作，保持输入输出顺序一致
- 协程包装器：`ParallelForLayersAsync` / `ParallelMapLayersAsync`

```mermaid
sequenceDiagram
participant Caller as 调用方
participant Kernel as 流水线内核
participant Pool as 线程池
participant Worker as 工作线程
Caller->>Kernel : RunFdm(cfg, hooks)
Kernel->>Pool : ParallelForLayers(total_layers, work)
loop 并行处理每一层
Pool->>Worker : 分配层任务
Worker->>Worker : 处理层数据
Worker-->>Pool : 完成通知
Pool-->>Caller : 进度更新
end
Kernel-->>Caller : 返回结果
```

**图表来源**
- `base/parallel.hpp:192-200`
- `base/parallel.hpp:235-243`

**章节来源**
- `LibHsBaSlicer/Pipeline/kernel_types.hpp:1-67`
- `LibHsBaSlicer/Pipeline/fdm_pipeline.hpp:1-54`
- `LibHsBaSlicer/Pipeline/sla_pipeline.hpp:1-54`
- `LibHsBaSlicer/Pipeline/custom_pipeline.hpp:1-50`
- `base/parallel.hpp:1-261`

### C++ API 导出机制与预编译头
- HSBA_SLICER_LIB_API 宏在 Windows 上根据是否定义 HSBA_SLICER_EXPORTS 切换为 __declspec(dllexport)/__declspec(dllimport)，在非 Windows 平台上为空宏。
- 当构建共享库时，CMake 为目标定义 HSBA_SLICER_EXPORTS，并引入 export.h；同时附加 dllexport.h 以增强导出能力。
- pch_headers.hpp 聚合常用标准库、Boost、Eigen、基础概念与模型头，作为预编译头提升编译速度。

```mermaid
flowchart TD
Start(["构建目标"]) --> CheckShared{"是否构建共享库?"}
CheckShared --> |是| DefineExport["定义 HSBA_SLICER_EXPORTS"]
DefineExport --> AddExportHeader["添加 export.h / dllexport.h"]
CheckShared --> |否| NoExport["不定义导出宏"]
AddExportHeader --> PCH["使用 pch_headers.hpp 预编译头"]
NoExport --> PCH
PCH --> End(["编译完成"])
```

**图表来源**
- `LibHsBaSlicer/export.h:9-20`
- `LibHsBaSlicer/CMakeLists.txt:77-82`
- `LibHsBaSlicer/CMakeLists.txt:107-114`
- `LibHsBaSlicer/pch_headers.hpp:1-48`

**章节来源**
- `LibHsBaSlicer/export.h:1-22`
- `LibHsBaSlicer/CMakeLists.txt:77-82`
- `LibHsBaSlicer/CMakeLists.txt:107-114`
- `LibHsBaSlicer/pch_headers.hpp:1-48`

### 版本信息管理
LibHsBaSlicer 提供 GetVersionJson/GetVersionXml 两个导出函数，内部调用 Version::GetVersionInfo() 获取构建期注入的版本信息，并通过 Utils 的 JSON/XML 序列化输出。

```mermaid
sequenceDiagram
participant App as "调用方"
participant Lib as "LibHsBaSlicer"
participant Ver as "Version : : GetVersionInfo"
participant Util as "Utils JSON/XML"
App->>Lib : GetVersionJson()
Lib->>Ver : GetVersionInfo()
Ver-->>Lib : VersionInfo
Lib->>Util : write_pretty_json(info)
Util-->>Lib : JSON 字符串
Lib-->>App : 返回 JSON
App->>Lib : GetVersionXml()
Lib->>Ver : GetVersionInfo()
Ver-->>Lib : VersionInfo
Lib->>Util : write_xml(info, "VersionInfo")
Util-->>Lib : XML 字符串
Lib-->>App : 返回 XML
```

**图表来源**
- `LibHsBaSlicer/version_info.cpp:13-23`
- `version/version.hpp:29-43`
- `version/version.cpp.in:9-28`

**章节来源**
- `LibHsBaSlicer/version_info.hpp:15-25`
- `LibHsBaSlicer/version_info.cpp:1-26`
- `version/version.hpp:1-46`
- `version/version.cpp.in:1-30`

### 预处理子系统
预处理模块负责模型的加载、变换、信息查询与高级布尔/抽壳操作。对外暴露 LoadModel/GetModel/TranslateModel/RotateModel/ScaleModel/InsertModel/CleanupModels 等接口，并在 USE_CGAL 启用时提供 ThickSolidModel 与 Boolean* 系列接口。

```mermaid
classDiagram
class ModelInfo {
+bbox_min
+bbox_max
+volume
}
class IModel
class PreprocessAPI {
+LoadModel(name, filePath) shared_ptr<IModel>
+GetModel(name) shared_ptr<IModel>
+TranslateModel(name, translation) void
+RotateModel(name, rotation) void
+ScaleModel(name, scale) void
+GetModelInfo(name) ModelInfo
+RemoveModel(name) void
+InsertModel(name, model) shared_ptr<IModel>
+ContainsModel(name) bool
+ModelCount() size_t
+GetModelNames() vector<string>
+CleanupModels() size_t
}
PreprocessAPI --> IModel : "管理生命周期"
PreprocessAPI --> ModelInfo : "返回信息"
```

**图表来源**
- `LibHsBaSlicer/Preprocess/model_preprocess.hpp:22-120`

**章节来源**
- `LibHsBaSlicer/Preprocess/model_preprocess.hpp:1-192`

### 切片子系统
切片模块提供安全切片（忽略开放轮廓）、不安全切片（包含开放轮廓）、Lua 驱动切片以及拓扑复用接口 BuildSliceTopology/SliceLayer。数据流从 IModel 到 Polygons/UnSafePolygons，再经 NormalizeUnSafePolygons 转换为下游可用的 PolygonsD。

```mermaid
flowchart TD
A["输入 IModel"] --> B["Slice/UnSafeSlice"]
B --> C{"是否需要闭合轮廓?"}
C --> |是| D["NormalizeUnSafePolygons"]
C --> |否| E["直接使用 UnSafePolygons"]
D --> F["PolygonsD"]
E --> F
F --> G["后续支撑/填充/路径生成"]
```

**图表来源**
- `LibHsBaSlicer/Slice/mesh_slice.hpp:22-103`

**章节来源**
- `LibHsBaSlicer/Slice/mesh_slice.hpp:1-108`

### 支撑子系统
支撑模块支持 FDM 单层/全层支撑、SLA 牺牲支撑与 Lua 自定义支撑。输入为当前层与前一层的 PolygonsD，输出为每层支撑多边形。

```mermaid
flowchart TD
L0["当前层 PolygonsD"] --> S["GenerateFdmSupport/GenerateAllFdmSupport"]
P0["前一层 PolygonsD"] --> S
Cfg["FdmSupportConfig"] --> S
S --> Out["支撑多边形 Per Layer"]
```

**图表来源**
- `LibHsBaSlicer/Support/fdm_support.hpp:19-67`

**章节来源**
- `LibHsBaSlicer/Support/fdm_support.hpp:1-72`

### 填充子系统
填充模块提供线型/锯齿/边框偏移填充及 Lua 自定义填充。输入为 Polygons，输出为填充后的 Polygons。

```mermaid
flowchart TD
In["输入 Polygons"] --> Mode{"填充模式"}
Mode --> |Line| F1["FillPolygon"]
Mode --> |Zigzag| F2["FillPolygon"]
Mode --> |Border| F3["FillWithBorder"]
Mode --> |Lua| F4["LuaCustomFillByFile"]
F1 --> Out["输出 Polygons"]
F2 --> Out
F3 --> Out
F4 --> Out
```

**图表来源**
- `LibHsBaSlicer/Fill/polygon_fill.hpp:17-53`

**章节来源**
- `LibHsBaSlicer/Fill/polygon_fill.hpp:1-58`

### 路径生成子系统
路径模块将层数据（轮廓、填充、支撑）转换为 G-code 路径，支持 V2 多固件输出与螺旋花瓶模式。

```mermaid
flowchart TD
LD["LayerPathData[]"] --> PG["GenerateGCodePath/GenerateGCodePathV2"]
CFG["FdmPathConfig"] --> PG
PG --> GP["GCodePath/PointsPath"]
LO["Per-layer outlines"] --> SP["GenerateGCodePathSpiral"]
ZS["Per-layer Z"] --> SP
PC["GCodePrinterConfig"] --> SP
SP --> GP
```

**图表来源**
- `LibHsBaSlicer/Path/path_generator.hpp:20-91`

**章节来源**
- `LibHsBaSlicer/Path/path_generator.hpp:1-96`

### SLA 地板与打包子系统
SLA 地板模块提供接触面计算、筏生成、边框与内部填充、Lua 自定义地板、图像渲染与 zip 打包。

```mermaid
flowchart TD
BL["底部层 Polygons"] --> FC["GenerateFloorContact"]
BL --> FR["GenerateFloorRaft"]
BL --> FB["GenerateFloorBorder"]
BL --> FF["GenerateFloorFill"]
FR --> IMG["RenderPolygonsToImage/Buffer"]
IMG --> PKG["SaveSlaPackage/SlaPackage"]
```

**图表来源**
- `LibHsBaSlicer/Floor/sla_floor.hpp:21-195`

**章节来源**
- `LibHsBaSlicer/Floor/sla_floor.hpp:1-200`

## 依赖关系分析
LibHsBaSlicer 的依赖分为 PUBLIC 与 PRIVATE 两类：
- PUBLIC：HsBaSlicerBase、HsBaSlicerMesh、HsBaSlicer2D、HsBaSupport、HsBaPaths
- PRIVATE：HsBaSlicerUtils、HsBaPreprocess、HsBaVersion、HsBaSlicerFileOperator
- 可选：HsBaSlicerCADModel（仅在非移动/游戏主机且启用 HSBA_COPL 时链接）

**新增：Pipeline 层依赖**
- Pipeline 层依赖所有核心子系统（Preprocess、Slice、Support、Fill、Path、Floor）
- 通过统一的 Hooks 接口解耦进度报告和取消逻辑
- 使用 base/parallel.hpp 提供并行执行能力

```mermaid
graph LR
Lib["LibHsBaSlicer"] --> Pub1["HsBaSlicerBase (PUBLIC)"]
Lib --> Pub2["HsBaSlicerMesh (PUBLIC)"]
Lib --> Pub3["HsBaSlicer2D (PUBLIC)"]
Lib --> Pub4["HsBaSupport (PUBLIC)"]
Lib --> Pub5["HsBaPaths (PUBLIC)"]
Lib --> Pri1["HsBaSlicerUtils (PRIVATE)"]
Lib --> Pri2["HsBaPreprocess (PRIVATE)"]
Lib --> Pri3["HsBaVersion (PRIVATE)"]
Lib --> Pri4["HsBaSlicerFileOperator (PRIVATE)"]
Lib -.可选.-> CAD["HsBaSlicerCADModel (条件)"]
Pipe["Pipeline 层"] --> Pre["Preprocess"]
Pipe --> Sli["Slice"]
Pipe --> Sup["Support"]
Pipe --> Fil["Fill"]
Pipe --> Pat["Path"]
Pipe --> Flo["Floor"]
Pipe --> Par["base/parallel.hpp"]
```

**图表来源**
- `LibHsBaSlicer/CMakeLists.txt:85-105`
- `LibHsBaSlicer/Pipeline/fdm_pipeline.cpp:28-41`

**章节来源**
- `LibHsBaSlicer/CMakeLists.txt:85-105`
- `base/CMakeLists.txt:1-57`
- `2D/CMakeLists.txt:1-60`
- `meshmodel/CMakeLists.txt:1-42`

## 性能与构建特性
- 预编译头：通过 pch_headers.hpp 聚合高频使用的标准库、Boost、Eigen 与基础头，显著减少重复编译开销。
- 条件编译：USE_CGAL/USE_OCCT 控制 CGAL/OCCT 相关源码与依赖；HSBA_COPL 控制 GPL 内核可用性；ANDROID/IOS/HSBA_GAME_CONSOLE 控制平台差异。
- 构建产物：共享库在 Windows 下需要 HSBA_SLICER_EXPORTS 定义以正确导出符号；静态库则无需导出装饰。
- 模块封装：ModuleHsBaSlicer 提供 C++20 模块封装，避免 DLL 链接问题并提供类式 API。
- **新增：并行执行优化**：通过 `ParallelForLayers` 实现层间并行处理，支持环境变量 `HSBA_PIPELINE_THREADS` 控制线程数。

**章节来源**
- `LibHsBaSlicer/pch_headers.hpp:1-48`
- `LibHsBaSlicer/CMakeLists.txt:77-82`
- `LibHsBaSlicer/CMakeLists.txt:102-105`
- `ModuleHsBaSlicer/CMakeLists.txt:1-29`
- `base/parallel.hpp:37-54`

## 初始化、生命周期与资源清理
- 模型池生命周期：通过 InsertModel/RemoveModel/CleanupModels 管理模型对象的生命周期；CleanupModels 会清理不再被外部引用的模型，防止内存泄漏。
- 切片拓扑复用：BuildSliceTopology 一次性构建拓扑，SliceLayer 复用该拓扑进行多层切片，避免每层重建拓扑的性能损耗。
- **新增：流水线生命周期管理**：
  - 内核函数自动管理临时资源和异常处理
  - 通过 `Hooks.cancel_flag` 实现协作式取消
  - 几何捕获数据仅在配置启用时生成，避免不必要的内存开销
- 资源清理建议：
  - 在流水线结束时调用 CleanupModels 释放未引用模型
  - 对不再需要的 FullTopoModel 显式析构或重置
  - 使用 std::unique_ptr/GCodePath 等 RAII 对象自动管理路径资源

```mermaid
stateDiagram-v2
[*] --> 已加载
已加载 --> 使用中 : "InsertModel/GetModel"
使用中 --> 待清理 : "RemoveModel/无外部引用"
待清理 --> 已清理 : "CleanupModels"
已清理 --> [*]
note right of 使用中
流水线内核自动管理
临时资源和异常处理
支持协作式取消
end note
```

**图表来源**
- `LibHsBaSlicer/Preprocess/model_preprocess.hpp:91-120`
- `LibHsBaSlicer/Slice/mesh_slice.hpp:79-103`
- `LibHsBaSlicer/Pipeline/kernel_types.hpp:56-62`

**章节来源**
- `LibHsBaSlicer/Preprocess/model_preprocess.hpp:91-120`
- `LibHsBaSlicer/Slice/mesh_slice.hpp:79-103`

## 故障排除指南
- 符号未找到（Windows）：确认构建共享库时定义了 HSBA_SLICER_EXPORTS，并确保导出头 export.h 已加入目标。
- 链接错误（ModuleHsBaSlicer）：确保 ModuleHsBaSlicer 链接了 LibHsBaSlicer 及其依赖，避免 oleaut32.lib 路径问题。
- 条件功能不可用：检查 USE_CGAL/USE_OCCT/HSBA_COPL 配置是否正确；在 Android/iOS/游戏主机平台可能禁用某些依赖。
- 版本信息为空：确认 version.cpp 由 CMake 模板生成，且包含正确的构建类型、平台与 vcpkg triplet 信息。
- **新增：流水线执行问题**：
  - 并行执行异常：检查 `HSBA_PIPELINE_THREADS` 环境变量设置
  - 取消功能无效：确认 `Hooks.cancel_flag` 正确设置并被内核函数检查
  - 几何捕获失败：验证配置中 `capture_geometry` 标志位设置

**章节来源**
- `LibHsBaSlicer/CMakeLists.txt:77-82`
- `ModuleHsBaSlicer/CMakeLists.txt:10-14`
- `LibHsBaSlicer/CMakeLists.txt:102-105`
- `version/version.cpp.in:9-28`
- `base/parallel.hpp:37-54`

## 结论
LibHsBaSlicer 通过清晰的模块化边界、统一的导出宏与预编译头组织，提供了稳定可扩展的切片核心能力。**经过重大架构重构后**，新增了统一的流水线编排内核层，实现了以下关键改进：

1. **架构统一性**：所有流水线（FDM、SLA、SLS、SLM、LOM、TDP、WAAM、Custom）遵循相同的内核模式，消除了代码重复和维护成本
2. **执行模式分离**：同步内核与异步语义分离，上层（DllHsBaSlicer 和 ModuleHsBaSlicer）分别处理各自的异步需求
3. **资源共享**：通过 `kernel_types.hpp` 定义的共享类型系统，确保不同调用方使用一致的接口和数据格式
4. **并行优化**：基于 `base/parallel.hpp` 的层间并行处理，显著提升大规模模型的处理性能
5. **生命周期管理**：统一的异常处理和资源管理机制，支持协作式取消和几何捕获

其依赖管理遵循 PUBLIC/PRIVATE 分层，条件编译适配多平台与许可证约束。生命周期管理以模型池与拓扑复用为核心，兼顾性能与内存安全。上层 DllHsBaSlicer 与 ModuleHsBaSlicer 分别提供跨语言与类式 API，使核心库在不同宿主环境中具备良好集成性。