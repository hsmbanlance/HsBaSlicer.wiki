# FDM打印流水线

## 更新摘要
**所做更改**
- 增强并行处理能力，通过`ParallelForLayers`函数实现切片和填充阶段的线程池并行执行
- 集成螺旋路径生成系统，支持Vase模式的连续螺旋外壁路径生成
- 改进错误处理机制，统一使用`RuntimeError`异常类型
- 完善路径生成逻辑，新增`GenerateGCodePathSpiral`函数替代原有的`GenerateGCodePath`
- 优化性能配置，支持环境变量`HSBA_PIPELINE_THREADS`控制并行线程数
- 增强FDM流水线配置，新增`spiral_mode`选项控制螺旋模式

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本项目为面向FDM（熔融沉积成型）的切片与路径生成系统，提供从模型预处理、切片、支撑、填充到G-code路径生成的完整流水线。上层通过C兼容API暴露同步与异步接口，内部基于C++20协程实现分步执行与进度回调，便于集成到桌面或移动端应用。

**更新** 系统现已支持通过Protobuf进行配置和结果的跨语言序列化交换，新增完整的C API转换函数，支持多种编程语言的数据格式互操作。每个Pipeline实例拥有独立的模型池，避免多次运行时的模型名冲突问题，并增强了Lua脚本自定义算法的支持能力。**最新改进**：路径生成系统已升级为GCodePath类，支持多固件目标输出；**新增并行处理能力**，通过线程池并行执行切片和填充阶段；**新增螺旋路径生成**，支持Vase模式的连续螺旋外壁路径生成；**改进错误处理**，统一使用`RuntimeError`异常类型确保一致的错误处理机制。

## 项目结构
整体采用分层模块化设计：
- base/utils：基础类型、工具与协程基础设施
- preprocess/support/2D/paths：底层算法模块（模型加载、支撑、填充、路径）
- convert：Protobuf消息与C结构体之间的转换层
- proto：Protobuf定义文件，支持多语言代码生成
- LibHsBaSlicer：对外静态/动态库封装层，统一调用底层模块
- DllHsBaSlicer：最终导出DLL，提供C API与协程驱动的全流程Pipeline

```mermaid
graph TB
subgraph "顶层"
DLL["DllHsBaSlicer<br/>C API + 协程驱动 + Protobuf转换"]
LIB["LibHsBaSlicer<br/>统一封装层"]
end
subgraph "转换层"
CONVERT["convert<br/>C结构体 ↔ Protobuf消息"]
PROTO["proto<br/>多语言定义文件"]
end
subgraph "底层模块"
PRE["preprocess<br/>ModelLoader"]
SUP["support<br/>FdmSupport + LuaSupport"]
FIL["2D<br/>PolygonFill + LuaCustomFill"]
PATH["paths<br/>GCodePath + PointsPath + SpiralPath"]
SLI["Slice<br/>mesh_slice"]
PAR["parallel<br/>ParallelForLayers"]
ERR["error<br/>RuntimeError体系"]
end
DLL --> LIB
DLL --> CONVERT
CONVERT --> PROTO
LIB --> PRE
LIB --> SUP
LIB --> FIL
LIB --> PATH
LIB --> SLI
DLL --> PAR
DLL --> ERR
```

**图表来源**
- `CMakeLists.txt:304-327`
- `CMakeLists.txt（LibHsBaSlicer）:1-59`
- `proto/CMakeLists.txt:1-37`

**章节来源**
- `README.md:1-40`
- `CMakeLists.txt:304-327`

## 核心组件
- 协程基础设施：Task/Generator/Executor，提供异步任务、逐层迭代与调度能力
- 预处理封装：LoadModel/GetModelInfo/变换操作等，现支持Pipeline独立模型池
- 切片接口：按Z高度进行安全/不安全切片
- 支撑生成：柱状/树状/蜂窝三种模式，支持Lua自定义算法
- 填充生成：线型/锯齿/高级锯齿及带边框复合填充，支持Lua自定义算法
- **更新** 路径生成：GCodePath类支持多固件目标输出，PointsPath保持向后兼容
- **新增** 并行处理：ParallelForLayers函数支持线程池并行执行切片和填充阶段
- **新增** 螺旋路径：SpiralizeOuterWall函数支持Vase模式的连续螺旋外壁路径生成
- **新增** 错误处理：统一的`RuntimeError`异常体系，提供丰富的异常类型
- **新增** Protobuf转换层：提供C结构体与Protobuf消息的双向转换，支持跨语言数据交换

**章节来源**
- `coroutine.hpp:1-120`
- `model_preprocess.hpp:1-88`
- `mesh_slice.hpp:1-28`
- `fdm_support.hpp:1-36`
- `polygon_fill.hpp:1-36`
- `path_generator.hpp:1-96`
- `gcodepath.hpp:1-83`
- `spiral_path.hpp:1-63`
- `pipeline_parallel.hpp:1-122`
- `pipeline_convert.h:1-124`
- `error.hpp:1-147`

## 架构总览
下图展示了C API到内部协程流水线的调用链，以及新增的并行处理和螺旋路径功能在FDM流水线中的作用。

```mermaid
sequenceDiagram
participant App as "调用方(任意语言)"
participant Proto as "Protobuf消息"
participant CAPI as "C API<br/>fdm_pipeline.h"
participant Convert as "转换层<br/>pipeline_convert"
participant Pipe as "协程流水线<br/>RunPipelineAsync"
participant Pre as "预处理<br/>ModelLoader(独立实例)"
participant Slice as "切片<br/>UnSafeSlice"
participant Sup as "支撑<br/>GenerateAllFdmSupport/LuaSupport"
participant Fill as "填充<br/>FillWithBorder/LuaCustomFill"
participant Path as "路径生成<br/>GenerateGCodePathV2/GCodePath"
participant Spiral as "螺旋路径<br/>SpiralizeOuterWall"
participant Parallel as "并行处理<br/>ParallelForLayers"
participant Error as "错误处理<br/>RuntimeError"
Note over App,Proto : 跨语言数据交换
App->>Proto : 构造Protobuf配置
App->>CAPI : HsBaFdmConfigFromProtoBytes()
CAPI->>Convert : MsgToFdmConfig()
Convert-->>CAPI : C结构体配置
CAPI->>Pipe : 构建InternalConfig并启动协程
Pipe->>Pre : 创建独立ModelLoader实例
Pre-->>Pipe : IModel + ModelInfo(直接计算)
Pipe->>Slice : 逐层切片(UnSafeSlice)
Slice-->>Pipe : PolygonsD(每层)
Pipe->>Parallel : ParallelForLayers(并行切片)
Parallel-->>Pipe : 并行完成的切片结果
Pipe->>Sup : 可选支撑生成(Lua或内置)
Sup-->>Pipe : 每层支撑PolygonsD
Pipe->>Fill : 逐层填充(Lua或内置)
Fill-->>Pipe : 每层填充PolygonsD
alt spiral_mode启用
Pipe->>Spiral : SpiralizeOuterWall(螺旋路径)
Spiral-->>Pipe : 连续螺旋路径
Pipe->>Path : GenerateGCodePathSpiral
else 常规模式
Pipe->>Path : GenerateGCodePathV2 -> GCodePath
end
Path-->>Pipe : GCodePath对象
Pipe->>Path : ToGCode(firmware)
Path-->>Pipe : 标准GCode字符串
Pipe-->>CAPI : InternalResult(成功/失败+耗时)
CAPI->>Convert : FdmResultToMsg()
Convert-->>CAPI : Protobuf结果
CAPI-->>App : HsBaFdmResultToProtoBytes()
App->>Proto : 解析结果消息
Note over Pipe,Error : 统一错误处理
```

**图表来源**
- `fdm_pipeline.h:94-141`
- `pipeline_convert.h:21-59`
- `pipeline_convert.cpp:23-99`
- `spiral_path.cpp:88-164`
- `pipeline_parallel.hpp:41-117`
- `fdm_pipeline.cpp:424-428`

## 详细组件分析

### 并行处理能力（增强）

**增强功能** 系统新增了强大的并行处理能力，通过`ParallelForLayers`函数实现切片和填充阶段的线程池并行执行，显著提升大规模模型的切片和填充性能。

#### ParallelForLayers函数
- **线程池管理**：基于ThreadPool实现，自动检测硬件并发数
- **环境变量控制**：支持`HSBA_PIPELINE_THREADS`环境变量控制线程数量
- **块级并行**：将层索引分组为块，减少进度回调开销
- **异常安全**：工作函数中的异常会被重新抛出到调用者
- **回退机制**：单核或单层时自动回退到串行执行

```mermaid
flowchart TD
A["输入: total_layers, work函数, on_progress回调"] --> B{"检查环境变量<br/>HSBA_PIPELINE_THREADS"}
B --> C["计算线程数:<br/>min(hw_concurrency, total_layers)"]
C --> D{"nthreads <= 1<br/>或total_layers <= 1?"}
D -- 是 --> E["串行执行循环"]
D -- 否 --> F["创建ThreadPool(nthreads)"]
F --> G["计算block_size = ceil(total_layers / (nthreads * 4))"]
G --> H["for start in blocks"]
H --> I["提交work(i)到线程池"]
I --> J["等待所有future完成"]
J --> K["调用on_progress(end)"]
K --> L["返回"]
E --> L
```

**图表来源**
- `pipeline_parallel.hpp:41-117`

#### 在FDM流水线中的应用
- **切片阶段并行化**：使用`ParallelForLayers`并行执行`SliceLayer`操作
- **填充阶段并行化**：对非Lua填充算法使用并行执行
- **进度回调优化**：每个并行块完成后调用一次进度回调，减少UI更新频率

**章节来源**
- `pipeline_parallel.hpp:1-122`
- `fdm_pipeline.cpp:260-271`
- `fdm_pipeline.cpp:365-370`

### 螺旋路径生成（新增）

**新功能** 系统新增了完整的螺旋路径生成能力，支持Vase模式的连续螺旋外壁路径生成，适用于需要无接缝外壁的3D打印场景。

#### SpiralizeOuterWall函数
- **连续螺旋路径**：生成一条不间断的3D路径，Z坐标随路径推进而线性增加
- **外轮廓选择**：自动选择每层面积最大的闭合轮廓作为外壁
- **接缝对齐**：确保相邻层的接缝位置在XY平面上保持一致
- **方向归一化**：自动处理顺时针/逆时针轮廓方向
- **空层跳过**：自动跳过没有有效闭合轮廓的层

```mermaid
flowchart TD
A["输入: layer_sections, layer_zs"] --> B["遍历每层，选择最大面积的闭合轮廓"]
B --> C["NormalizeOuterLoop: 去除重复顶点，确保CCW方向"]
C --> D["CanonicalSeam: 确定起始接缝点"]
D --> E["NearestToXY: 找到与上一层接缝最近的点"]
E --> F["生成螺旋路径: 每层一圈，Z线性递增"]
F --> G["连接相邻层: 终点=下一层起点"]
G --> H["输出: 连续SpiralPoint序列"]
```

**图表来源**
- `spiral_path.cpp:88-164`

#### Vase模式集成
- **配置选项**：`InternalConfig.spiral_mode`控制是否启用Vase模式
- **路径生成**：使用`GenerateGCodePathSpiral`替代常规的`GenerateGCodePathV2`
- **行为差异**：Vase模式下禁用支撑和填充，仅生成连续外壁
- **GCode输出**：生成无回抽、无层间移动的连续挤出路径

```mermaid
classDiagram
class SpiralPoint {
+double x
+double y
+double z
}
class SpiralizeOuterWall {
+layer_sections : vector~PolygonsD~
+layer_zs : vector~double~
}
class GenerateGCodePathSpiral {
+layer_outlines : vector~PolygonsD~
+layer_zs : vector~double~
+printer_config : GCodePrinterConfig
}
class GCodePath {
+setContinuousWall(wall) void
+ToGCode(firmware) string
}
SpiralizeOuterWall --> SpiralPoint : 生成
GenerateGCodePathSpiral --> SpiralizeOuterWall : 调用
GenerateGCodePathSpiral --> GCodePath : 返回
```

**图表来源**
- `spiral_path.hpp:24-58`
- `path_generator.hpp:78-80`
- `path_generator.cpp:120-136`

**章节来源**
- `spiral_path.hpp:1-63`
- `spiral_path.cpp:1-167`
- `path_generator.hpp:64-80`
- `path_generator.cpp:120-136`
- `spiral_path_test.cpp:43-166`

### 错误处理机制（改进）

**改进功能** 系统引入了统一的`RuntimeError`异常体系，提供一致的错误处理机制和丰富的异常类型。

#### RuntimeError异常体系
- **基类设计**：`RuntimeError`继承自`std::runtime_error`，提供统一的异常接口
- **丰富异常类型**：包含`OutOfRangeError`、`InvalidArgumentError`、`IOError`等多种专用异常
- **跨模块一致性**：所有模块统一使用此异常体系，便于错误捕获和处理
- **详细信息支持**：支持字符串和字符指针构造函数，提供详细的错误信息

```mermaid
classDiagram
class RuntimeError {
<<base class>>
+what() string
+RuntimeError(msg)
}
class OutOfRangeError {
+OutOfRangeError(msg)
}
class InvalidArgumentError {
+InvalidArgumentError(msg)
}
class IOError {
+IOError(msg)
}
class NotImplementedError {
+NotImplementedError(msg)
}
class NullValueError {
+NullValueError(msg)
}
class NotSupportedError {
+NotSupportedError(msg)
}
class NotFoundError {
+NotFoundError(msg)
}
class AlreadyExistsError {
+AlreadyExistsError(msg)
}
class PermissionDeniedError {
+PermissionDeniedError(msg)
}
class TimeoutError {
+TimeoutError(msg)
}
class InterruptedError {
+InterruptedError(msg)
}
class CancelledError {
+CancelledError(msg)
}
class OutOfMemoryError {
+OutOfMemoryError(msg)
}
RuntimeError <|-- OutOfRangeError
RuntimeError <|-- InvalidArgumentError
RuntimeError <|-- IOError
RuntimeError <|-- NotImplementedError
RuntimeError <|-- NullValueError
RuntimeError <|-- NotSupportedError
RuntimeError <|-- NotFoundError
RuntimeError <|-- AlreadyExistsError
RuntimeError <|-- PermissionDeniedError
RuntimeError <|-- TimeoutError
RuntimeError <|-- InterruptedError
RuntimeError <|-- CancelledError
RuntimeError <|-- OutOfMemoryError
```

**图表来源**
- `error.hpp:20-144`

#### 在FDM流水线中的应用
- **统一异常捕获**：整个流水线被包裹在try-catch块中，捕获所有`RuntimeError`异常
- **错误信息标准化**：所有异常都被转换为统一的错误消息格式
- **优雅降级**：发生异常时设置`result.success = false`并提供详细的错误信息

**章节来源**
- `error.hpp:1-147`
- `fdm_pipeline.cpp:424-428`

### 协程基础设施（Task/Generator/Executor）
- Task<T>：封装异步任务结果与异常传播，支持then/catching/finally回调链
- Generator<T>：用于逐层yield数据，适合"切片->支撑/填充"的流式处理
- Executor：默认AsyncExecutor，可替换为NoopExecutor或其他调度器

```mermaid
classDiagram
class IExecutor {
+execute(func) void
}
class AsyncExecutor {
+execute(func) void
}
class NoopExecutor {
+execute(func) void
}
class Task~T, Executor~ {
+get_result() T
+then(callback) Task&
+catching(callback) Task&
+finally(callback) Task&
}
class Generator~T~ {
+yield_value(value) suspend_always
+initial_suspend() suspend_always
+final_suspend() suspend_always
}
IExecutor <|-- AsyncExecutor
IExecutor <|-- NoopExecutor
Task~T, Executor~ ..> IExecutor : "使用"
```

**图表来源**
- `coroutine.hpp:42-66`
- `coroutine.hpp:200-377`
- `coroutine.hpp:779-800`

**章节来源**
- `coroutine.hpp:1-120`
- `coroutine.hpp:200-377`
- `coroutine.hpp:779-800`

### 预处理封装（LibHsBaSlicer::Preprocess）
- LoadModel/GetModel：基于命名对象池管理模型生命周期
- 变换操作：Translate/Rotate/Scale
- GetModelInfo：返回包围盒与体积等信息

**更新** Pipeline现在使用独立的ModelLoader实例，避免了全局线程局部存储带来的模型名冲突问题。

```mermaid
flowchart TD
Start(["进入预处理"]) --> CreateLoader["创建独立ModelLoader实例"]
CreateLoader --> Load["LoadModel(name, path)"]
Load --> Exists{"名称是否已存在?"}
Exists -- 是 --> ErrName["抛出无效参数错误"]
Exists -- 否 --> Insert["插入命名对象池"]
Insert --> Transform["可选变换: Translate/Rotate/Scale"]
Transform --> DirectCalc["直接计算: BoundingBox() + Volume()"]
DirectCalc --> End(["返回IModel指针"])
```

**图表来源**
- `model_preprocess.hpp:35-77`
- `ModelLoader.hpp:49-82`
- `fdm_pipeline.cpp:211-228`

**章节来源**
- `model_preprocess.hpp:1-88`
- `ModelLoader.hpp:19-82`
- `model_preprocess.cpp:1-56`

### Protobuf转换层（新增）

**新功能** 系统新增了完整的Protobuf转换层，支持C结构体与Protobuf消息的双向转换，实现跨语言数据交换。

#### C API转换函数
- `HsBaFdmConfigFromProtoBytes`：从Protobuf字节流反序列化为FDM配置
- `HsBaFdmConfigToProtoBytes`：将FDM配置序列化为Protobuf字节流
- `HsBaFdmResultFromProtoBytes`：从Protobuf字节流反序列化为FDM结果
- `HsBaFdmResultToProtoBytes`：将FDM结果序列化为Protobuf字节流
- `HsBaFreeFdmConfigStrings`：释放配置中的动态分配字符串内存

#### Protobuf消息定义
- `msg_fdm_pipeline_config`：FDM流水线配置消息
- `msg_fdm_pipe_result`：FDM流水线结果消息
- `msg_fdm_filltype`：填充类型枚举
- `msg_fdm_support_pattern`：支撑模式枚举

```mermaid
flowchart TD
A["C结构体配置"] --> B["FdmConfigToMsg()"]
B --> C["msg_fdm_pipeline_config"]
C --> D["SerializeToArray()"]
D --> E["Protobuf字节流"]
E --> F["ParseFromArray()"]
F --> G["msg_fdm_pipeline_config"]
G --> H["MsgToFdmConfig()"]
H --> I["C结构体配置"]
```

**图表来源**
- `pipeline_convert.cpp:23-60`
- `PipelineConfig2Msg.cpp:6-48`
- `Msg2PipelineConfig.cpp:27-64`
- `fdm_pipeline.proto:19-54`

**章节来源**
- `pipeline_convert.h:21-59`
- `pipeline_convert.cpp:23-99`
- `PipelineConfig2Msg.hpp:14-24`
- `PipelineConfig2Msg.cpp:6-59`
- `Msg2PipelineConfig.hpp:14-32`
- `Msg2PipelineConfig.cpp:27-73`
- `fdm_pipeline.proto:1-63`

### 切片接口（LibHsBaSlicer::Slice）
- Slice/UnSafeSlice：按Z高度切片，前者忽略不封闭轮廓，后者包含
- Lua扩展：支持脚本化切片策略

**章节来源**
- `mesh_slice.hpp:17-24`

### 支撑生成（LibHsBaSlicer::Support）
- GenerateFdmSupport/GenerateAllFdmSupport：单层/全层支撑生成
- 底层实现：FdmPlaneSupport/FdmTreeSupport/FdmHoneycombSupport
- **新增** LuaSupport类：支持完全自定义的支撑生成算法

```mermaid
classDiagram
class ISupport {
<<interface>>
+Generate(current_layer, prev_layer, layer_height, config) PolygonsD
}
class FdmPlaneSupport {
+Generate(...) PolygonsD
}
class FdmTreeSupport {
+Generate(...) PolygonsD
-GenerateBranches(...) PolygonsD
}
class FdmHoneycombSupport {
+Generate(...) PolygonsD
-GenerateHoneycomb(...) PolygonsD
}
class LuaSupport {
+Generate(...) PolygonsD
-script_ : string
-func_name_ : string
}
ISupport <|-- FdmPlaneSupport
ISupport <|-- FdmTreeSupport
ISupport <|-- FdmHoneycombSupport
ISupport <|-- LuaSupport
```

**图表来源**
- `FdmSupport.hpp:15-59`
- `fdm_support.hpp:21-31`
- `LuaSupport.hpp:32-69`

**章节来源**
- `FdmSupport.hpp:1-63`
- `fdm_support.hpp:1-36`
- `LuaSupport.hpp:1-73`
- `LuaSupport.cpp:1-162`

### 填充生成（LibHsBaSlicer::Fill）
- FillPolygon/FillWithBorder：线型/锯齿/高级锯齿填充，支持外边框偏移
- 底层算法：LineFill/SimpleZigzagFill/ZigzagFill/CompositeOffsetFill/HybridFill
- **新增** LuaCustomFill/LuaCustomFillString：支持Lua脚本自定义填充算法

```mermaid
flowchart TD
A["输入多边形"] --> B["选择填充模式"]
B --> |Line| L["LineFill"]
B --> |SimpleZigzag| SZ["SimpleZigzagFill"]
B --> |Zigzag| Z["ZigzagFill"]
B --> |Lua脚本| LU["LuaCustomFill"]
L --> O["可选外边框偏移"]
SZ --> O
Z --> O
LU --> O
O --> R["输出填充多边形"]
```

**图表来源**
- `polygon_fill.hpp:19-31`
- `PolygonFill.hpp:23-98`
- `PolygonFill.hpp:111-126`

**章节来源**
- `polygon_fill.hpp:1-36`
- `PolygonFill.hpp:1-130`

### 路径生成（LibHsBaSlicer::Path）

**重大更新** 路径生成系统已全面升级，新增GCodePath类替代传统的PointsPath，支持多固件目标输出和螺旋路径生成。

#### GCodePath类（新增）
- **继承LayersPath**：保留层数据存储和Lua扩展能力
- **多固件支持**：支持Marlin、RepRap/RRF、Klipper三种主流固件
- **增强配置**：包含喷嘴直径、耗材直径、温度控制、回抽参数等完整打印机配置
- **标准GCode输出**：根据固件类型生成符合规范的GCode头部、层数据和尾部命令

#### 固件类型支持
- **Marlin**：最常用FDM固件，支持标准M104/M109/M140/M190温度命令
- **RepRap/RRF**：支持额外风扇控制和显式挤出模式切换
- **Klipper**：支持压力前馈、速度流量百分比和专用风扇控制

#### 打印机配置参数
```cpp
struct GCodePrinterConfig {
    float nozzle_diameter = 0.4f;       // 喷嘴直径(mm)
    float filament_diameter = 1.75f;    // 耗材直径(mm)
    float nozzle_temp = 200.0f;         // 喷嘴温度(°C)
    float bed_temp = 60.0f;             // 热床温度(°C)
    float retract_length = 1.0f;        // 回抽长度(mm)
    float retract_speed = 40.0f;        // 回抽速度(mm/s)
    float print_speed = 50.0f;          // 打印速度(mm/s)
    float travel_speed = 100.0f;        // 移动速度(mm/s)
    float first_layer_speed = 20.0f;    // 首层速度(mm/s)
    float layer_height = 0.2f;          // 层高(mm)
    float line_width = 0.4f;            // 线宽(mm)
    float extrusion_multiplier = 1.0f;  // 挤出倍率
    bool relative_extrusion = false;    // 相对挤出(M83 vs M82)
    bool enable_retraction = true;      // 启用回抽
};
```

#### GenerateGCodePathV2函数（新增）
- 替代原有的GenerateGCodePath函数
- 接受GCodePrinterConfig参数进行打印机配置
- 返回GCodePath对象而非PointsPath
- 保持向后兼容性，原函数仍可使用

#### GenerateGCodePathSpiral函数（新增）
- 专门用于Vase模式的螺旋路径生成
- 调用SpiralizeOuterWall生成连续螺旋路径
- 设置GCodePath的连续墙模式
- 输出无回抽、无层间移动的连续挤出路径

```mermaid
classDiagram
class GCodePath {
+ToGCode(firmware) string
+SaveGCode(path, firmware) void
+ToGCode(firmware, script) string
+printerConfig() GCodePrinterConfig
+setContinuousWall(wall) void
-private :
+GenerateHeader(firmware) string
+GenerateFooter(firmware) string
+GenerateLayerGCode(layer_idx, firmware) string
+CalcExtrusion(segment_length) double
+printer_config_ : GCodePrinterConfig
}
class LayersPath {
+push_back(config, polygons) void
+ToString() string
}
class PointsPath {
+push_back(GPoint) void
+Save(path) void
+ToString() string
}
class GCodePrinterConfig {
+nozzle_diameter : float
+filament_diameter : float
+nozzle_temp : float
+bed_temp : float
+retract_length : float
+retract_speed : float
+print_speed : float
+travel_speed : float
+first_layer_speed : float
+layer_height : float
+line_width : float
+extrusion_multiplier : float
+relative_extrusion : bool
+enable_retraction : bool
}
class SpiralPoint {
+x : double
+y : double
+z : double
}
GCodePath --|> LayersPath
GCodePath --> GCodePrinterConfig
PointsPath --> FdmPathConfig
SpiralPoint --> GCodePath : 连续墙
```

**图表来源**
- `gcodepath.hpp:49-78`
- `layerspath.hpp:1-50`
- `pointspath.hpp:46-72`
- `gcodepath.hpp:27-43`
- `spiral_path.hpp:24-29`

**章节来源**
- `path_generator.hpp:1-96`
- `path_generator.cpp:1-139`
- `gcodepath.hpp:1-83`
- `gcodepath.cpp:1-377`
- `pointspath.hpp:1-77`
- `spiral_path.hpp:1-63`

### 全流程协程流水线（DllHsBaSlicer）
- C API：HsBaCreateDefaultConfig/HsBaRunFdmPipeline/HsBaRunFdmPipelineAsync/HsBaFreePipelineResult
- 协程核心：RunPipelineAsync，分阶段推进并报告进度
- 内存管理：OwnedCString RAII守卫确保C字符串正确释放

**更新** 流水线现在在每个协程中创建独立的ModelLoader实例，并使用GenerateGCodePathV2和GCodePath进行路径生成。**新增并行处理**：切片和填充阶段使用ParallelForLayers进行并行执行。**新增螺旋模式**：支持spiral_mode选项生成连续螺旋路径。**改进错误处理**：统一捕获RuntimeError异常并提供详细的错误信息。

```mermaid
sequenceDiagram
participant C as "C API"
participant P as "RunPipelineAsync"
participant ML as "独立ModelLoader"
participant M as "模型"
participant S as "切片"
participant U as "支撑(Lua/内置)"
participant F as "填充(Lua/内置)"
participant G as "路径生成V2"
participant GP as "GCodePath"
participant SP as "螺旋路径"
participant PL as "并行处理"
participant E as "错误处理"
C->>P : 构建配置并启动协程
P->>ML : 创建独立实例
P->>M : GetModel/LoadModel
P->>M : BoundingBox()/Volume()
P->>PL : ParallelForLayers(并行切片)
PL->>S : SliceLayer(并行)
S-->>PL : PolygonsD(每层)
PL-->>P : 并行完成的切片结果
alt spiral_mode启用
P->>SP : SpiralizeOuterWall(螺旋路径)
SP-->>P : 连续螺旋路径
P->>G : GenerateGCodePathSpiral
else 常规模式
P->>U : GenerateAllFdmSupport(可选)
P->>F : FillWithBorder(逐层)
P->>G : GenerateGCodePathV2(合并)
end
G-->>P : GCodePath对象
P->>GP : ToGCode(firmware)
GP-->>P : 标准GCode字符串
P-->>C : InternalResult(含gcode_content/elapsed_seconds)
Note over P,E : 统一异常捕获
```

**图表来源**
- `fdm_pipeline.h:94-141`
- `fdm_pipeline.cpp:200-410`
- `pipeline_parallel.hpp:41-117`
- `spiral_path.cpp:88-164`
- `fdm_pipeline.cpp:424-428`

**章节来源**
- `fdm_pipeline.h:1-147`
- `fdm_pipeline.cpp:1-480`

### Lua自定义算法支持

**新增功能** 系统现在支持通过Lua脚本完全自定义填充和支撑生成算法，提供灵活的扩展机制。

#### 填充生成Lua支持
- `LuaCustomFill`：从文件加载Lua脚本生成自定义填充
- `LuaCustomFillString`：从字符串加载内联Lua脚本
- 支持全局变量：`current_layer`、`layer_index`、`layer_height`、`config`
- 提供PolygonOperations工具函数集

#### 支撑生成Lua支持
- `LuaSupport`类：完整的Lua支撑生成器
- 支持全局变量：`current_layer`、`prev_layer`、`layer_height`、`config`
- 提供Support模块：内置支撑生成器接口
- 支持多种支撑模式：平面、树状、蜂窝

```mermaid
flowchart TD
Substrate["当前层多边形"] --> CheckLua{"是否有Lua脚本?"}
CheckLua -- 是 --> LuaFill["LuaCustomFill<br/>执行generate_fill函数"]
CheckLua -- 否 --> BuiltInFill["FillWithBorder<br/>内置填充算法"]
LuaFill --> Result["填充结果"]
BuiltInFill --> Result
Result --> NextLayer["下一层处理"]
```

**图表来源**
- `fdm_pipeline.cpp:287-327`
- `PolygonFill.hpp:111-126`
- `LuaSupport.hpp:32-69`

**章节来源**
- `fdm_pipeline.cpp:287-327`
- `PolygonFill.hpp:111-126`
- `LuaSupport.hpp:1-73`
- `my_infill.lua:1-40`
- `my_support.lua:1-83`

### C API和模块接口更新

**更新** C API和模块接口已适配新的GCodePath系统和固件类型支持，以及新增的并行处理和螺旋路径功能。

#### C API更新
- `HsBaGCodeFirmware_t`枚举：新增HSBA_GCODE_MARLIN、HSBA_GCODE_REPRAP、HSBA_GCODE_KLIPPER
- `HsBaFdmPipelineConfig_t`结构体：新增打印机配置字段和`spiral_mode`选项
- `HsBaFdmConfigDefault()`：初始化新字段默认值

#### 模块接口更新
- `FdmPipeline::generatePath`：返回类型为`std::unique_ptr<GCodePath>`
- `FdmPipeline::run`：使用`ToGCode(firmware)`输出GCode
- 新增类型别名：`GCodeFirmware`、`GCodePrinterConfig`

**章节来源**
- `pipeline_types.h:46-51`
- `pipeline_types.h:92-100`
- `pipeline_types.h:317-357`
- `hsba_slicer.cppm:429-454`

## 依赖关系分析
- LibHsBaSlicer依赖：
  - HsBaSlicerBase/HsBaSlicerUtils/HsBaSlicerMesh/HsBaSlicer2D/HsBaPreprocess/HsBaSupport/HsBaPaths
  - 可选CAD内核（非移动平台）
- DllHsBaSlicer依赖：
  - LibHsBaSlicer所有封装模块
  - base/coroutine.hpp（协程基础设施）
  - **新增** parallel处理模块（pipeline_parallel.hpp）
  - **新增** protobuf转换层（convert/*）
  - **新增** protobuf定义文件（proto/*.proto）
  - **新增** error.hpp（统一错误处理）

```mermaid
graph LR
Base["HsBaSlicerBase"] --> Lib["LibHsBaSlicer"]
Utils["HsBaSlicerUtils"] --> Lib
Mesh["HsBaSlicerMesh"] --> Lib
TwoD["HsBaSlicer2D"] --> Lib
Pre["HsBaPreprocess"] --> Lib
Sup["HsBaSupport"] --> Lib
Paths["HsBaPaths<br/>+GCodePath + SpiralPath"] --> Lib
CAD["HsBaSlicerCADModel(可选)"] --> Lib
Parallel["pipeline_parallel<br/>并行处理"] --> Dll["DllHsBaSlicer"]
Convert["convert<br/>Protobuf转换"] --> Dll
Proto["proto<br/>Protobuf定义"] --> Convert
Error["error<br/>RuntimeError体系"] --> Dll
Lib --> Dll
```

**图表来源**
- `CMakeLists.txt（LibHsBaSlicer）:37-50`
- `CMakeLists.txt:304-327`
- `proto/CMakeLists.txt:1-37`
- `paths/CMakeLists.txt:1-19`

**章节来源**
- `CMakeLists.txt:304-327`
- `CMakeLists.txt（LibHsBaSlicer）:1-59`
- `proto/CMakeLists.txt:1-37`
- `paths/CMakeLists.txt:1-19`

## 性能考虑
- 协程分步执行：避免阻塞主线程，便于UI更新与取消
- **新增** 并行处理：ParallelForLayers函数支持线程池并行执行切片和填充阶段，显著提升性能
- **新增** 环境变量控制：通过`HSBA_PIPELINE_THREADS`环境变量精确控制并行线程数
- 逐层并行潜力：当前实现为顺序推进，未来可将支撑/填充改为基于Generator的并发处理
- 内存分配：OwnedCString RAII减少泄漏风险；建议对大模型启用对象池复用
- 数值精度：整数化/反整数化在填充前后进行，注意累积误差
- **更新** 独立模型池减少了跨Pipeline的内存竞争，提高了并发安全性
- **新增** Protobuf序列化优化：使用ByteSizeLong预分配缓冲区，避免重复内存分配
- **新增** GCodePath优化：按需生成固件特定GCode，避免不必要的字符串拼接
- **新增** 螺旋路径优化：SpiralizeOuterWall算法避免不必要的几何计算，跳过无效层
- **新增** 错误处理优化：统一的异常体系减少错误处理的开销

[本节为通用指导，无需源码引用]

## 故障排查指南
- 模型加载失败：检查文件路径与格式支持；确认命名对象池容量与唯一性
- 层高计算异常：当模型高度<=0时返回0层；调整first_layer_height与layer_height
- 支撑未生成：确认enable_support开关与overhang_angle阈值
- 填充为空：检查输入多边形是否为空或仅含开放轮廓
- **更新** G-code生成失败：检查LayerPathData中各层数据完整性与单位设置；确认GCodePath配置正确
- **新增** 并行处理问题：检查`HSBA_PIPELINE_THREADS`环境变量设置；确认线程池配置合理
- **新增** 螺旋路径问题：检查`spiral_mode`配置是否正确；确认每层都有有效的闭合轮廓
- **新增** 固件类型错误：检查GCodeFirmware枚举值是否正确映射
- **新增** 打印机配置问题：验证喷嘴直径、耗材直径等参数合理性
- **新增** Protobuf转换失败：检查消息字段映射是否正确；确认版本兼容性
- **新增** 跨语言集成问题：验证Protobuf定义文件版本；检查字节序和编码格式
- **新增** Lua脚本错误：检查脚本语法和函数名称；确认全局变量是否正确传递
- **新增** 运行时错误：检查RuntimeError异常的具体类型和错误信息；确认异常处理逻辑正确

**章节来源**
- `fdm_pipeline.cpp:91-131`
- `fdm_pipeline.cpp:200-410`
- `pipeline_parallel.hpp:41-117`
- `spiral_path.cpp:88-164`
- `pipeline_convert.cpp:23-99`
- `error.hpp:1-147`

## 结论
本方案以协程为核心，将FDM流水线拆分为清晰阶段，并通过C API提供跨语言集成能力。LibHsBaSlicer作为统一封装层屏蔽底层差异，DllHsBaSlicer负责对外暴露稳定接口。最新改进包括Pipeline独立模型池以避免并发冲突，Lua脚本支持的灵活扩展机制，完整的Protobuf转换层实现跨语言数据交换，**全新的GCodePath系统支持多固件目标输出**，**新增的并行处理能力显著提升大规模模型的处理效率**，**螺旋路径生成系统支持Vase模式的连续外壁打印**，以及**统一的RuntimeError异常体系确保一致的错误处理**。后续可在支撑/填充阶段引入逐层并行以提升吞吐，同时完善错误码与诊断日志。

[本节为总结，无需源码引用]

## 附录
- 构建与依赖：参考顶层CMakeLists与README中的平台说明
- 单元测试：tests目录下包含多项功能验证用例
- **新增** 并行处理测试：通过环境变量`HSBA_PIPELINE_THREADS`进行性能对比测试
- **新增** 螺旋路径测试：tests/SpiralPath/spiral_path_test.cpp包含完整的螺旋路径功能测试
- **新增** Protobuf多语言支持：支持C++、Java、Python、PHP等多种语言的代码生成
- **新增** Lua脚本示例：samples/FDM/scripts/目录下提供填充和支撑的Lua脚本示例
- **新增** 跨语言集成示例：通过C API转换函数实现不同编程语言间的配置和结果交换
- **新增** GCodePath固件支持：Marlin、RepRap/RRF、Klipper三种主流固件的标准GCode输出
- **新增** 打印机配置模板：完整的喷嘴、耗材、温度、回抽等参数配置示例
- **新增** 错误处理示例：RuntimeError异常体系的完整使用示例

**章节来源**
- `README.md:41-194`
- `CMakeLists.txt:330-366`
- `proto/CMakeLists.txt:1-99`
- `my_infill.lua:1-40`
- `my_support.lua:1-83`
- `gcodepath.hpp:1-83`
- `gcodepath.cpp:1-377`
- `spiral_path_test.cpp:1-166`
- `pipeline_parallel.hpp:1-122`
- `error.hpp:1-147`