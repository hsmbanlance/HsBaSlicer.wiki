# 自定义支撑生成

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心概念](#核心概念)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与优化](#性能与优化)
8. [调试与故障排除](#调试与故障排除)
9. [参数配置与调优指南](#参数配置与调优指南)
10. [结论](#结论)
11. [附录：Lua 脚本示例与最佳实践](#附录lua-脚本示例与最佳实践)

## 引言
本指南面向需要开发“自定义支撑生成算法”的工程师，围绕 HsBaSlicer 支撑子系统展开。内容覆盖：
- 悬垂检测、支撑密度控制与接触面优化
- FDM 与 SLA 两种工艺下的支撑策略（平面、树状、蜂窝、牺牲柱）
- Lua 脚本驱动的自定义支撑实现路径
- 参数配置、调优方法与性能优化技巧
- 支撑与模型的交互关系、碰撞检测机制与调试方法

## 项目结构
支撑相关代码集中在 support 目录，并通过 LibHsBaSlicer 与 DllHsBaSlicer 暴露给上层流水线；同时提供 FDM/SLA 的 Lua 示例脚本。

```mermaid
graph TB
subgraph "支撑核心"
IS["ISupport 接口"]
CFG["SupportConfig 配置"]
OD["OverhangDetector 悬垂检测"]
FDM["FdmSupport 平面/树/蜂窝"]
SLA["SlaSupport 牺牲柱"]
LUA["LuaSupport 自定义脚本"]
end
subgraph "库与流水线"
LIBAPI["LibHsBaSlicer::GenerateAll*"]
DLLAPI["DllHsBaSlicer::SLA 流水线"]
end
subgraph "示例脚本"
FDM_LUA["FDM my_support.lua"]
SLA_LUA["SLA my_sla_support.lua"]
end
IS --> FDM
IS --> SLA
IS --> LUA
CFG --> FDM
CFG --> SLA
CFG --> LUA
OD --> FDM
OD --> SLA
LIBAPI --> FDM
LIBAPI --> SLA
LIBAPI --> LUA
DLLAPI --> LIBAPI
FDM_LUA --> LUA
SLA_LUA --> SLA
```

图表来源
- `ISupport.hpp:1-49`
- `SupportConfig.hpp:1-47`
- `OverhangDetector.hpp:1-54`
- `FdmSupport.hpp:1-67`
- `SlaSupport.hpp:1-46`
- `LuaSupport.hpp:1-85`
- `fdm_support.hpp:37-71`
- `sla_pipeline.cpp:391-413`

章节来源
- `ISupport.hpp:1-49`
- `SupportConfig.hpp:1-47`
- `OverhangDetector.hpp:1-54`
- `FdmSupport.hpp:1-67`
- `SlaSupport.hpp:1-46`
- `LuaSupport.hpp:1-85`
- `fdm_support.hpp:37-71`
- `sla_pipeline.cpp:391-413`

## 核心概念
- 支撑生成器抽象：所有支撑算法统一实现 ISupport 接口，按层接收当前层与上一层轮廓，输出当前层的支撑截面多边形。
- 悬垂检测：基于层高与角度阈值计算最大桥接距离，对当前层与上一层差集进行负偏移（侵蚀），过滤可桥接区域，得到需支撑区域。
- 支撑形状策略：
  - FDM：平面柱、树状分支、蜂窝填充
  - SLA：牺牲柱（细尖径、大底径）
- 自定义支撑：通过 LuaSupport 加载用户脚本，注入 current_layer、prev_layer、layer_height、config 等全局变量，并暴露 PolygonOperations 与 Support 模块供脚本调用。

章节来源
- `ISupport.hpp:16-45`
- `OverhangDetector.cpp:23-87`
- `FdmSupport.hpp:13-63`
- `SlaSupport.hpp:13-42`
- `LuaSupport.hpp:21-39`

## 架构总览
支撑子系统采用“接口 + 多实现 + 配置驱动”的设计。LibHsBaSlicer 提供统一的 GenerateAll* API，DllHsBaSlicer 在流水线中根据配置选择内置或 Lua 自定义支撑。

```mermaid
classDiagram
class ISupport {
+Generate(current_layer, prev_layer, layer_height, config) PolygonsD
+GenerateAll(layers, config) vector<PolygonsD>
}
class FdmPlaneSupport
class FdmTreeSupport
class FdmHoneycombSupport
class SlaSacrificialSupport
class LuaSupport
class OverhangDetector {
+Detect(current_layer, prev_layer, layer_height, angle_threshold_deg) PolygonsD
+MaxBridgeDistance(layer_height, angle_deg) double
}
class SupportConfig {
+overhang_angle_threshold float
+layer_height float
+support_gap float
+support_diameter float
+support_density float
+support_pattern int
+tree_branch_angle float
+tree_max_branch_radius float
+honeycomb_cell_size float
}
ISupport <|.. FdmPlaneSupport
ISupport <|.. FdmTreeSupport
ISupport <|.. FdmHoneycombSupport
ISupport <|.. SlaSacrificialSupport
ISupport <|.. LuaSupport
FdmPlaneSupport --> OverhangDetector : "使用"
FdmTreeSupport --> OverhangDetector : "使用"
FdmHoneycombSupport --> OverhangDetector : "使用"
SlaSacrificialSupport --> OverhangDetector : "使用"
FdmPlaneSupport --> SupportConfig : "读取"
FdmTreeSupport --> SupportConfig : "读取"
FdmHoneycombSupport --> SupportConfig : "读取"
SlaSacrificialSupport --> SupportConfig : "读取"
LuaSupport --> SupportConfig : "读取"
```

图表来源
- `ISupport.hpp:16-45`
- `FdmSupport.hpp:13-63`
- `SlaSupport.hpp:13-42`
- `LuaSupport.hpp:21-81`
- `OverhangDetector.hpp:14-50`
- `SupportConfig.hpp:11-43`

## 详细组件分析

### 悬垂检测（OverhangDetector）
- 设计要点：
  - 首层无上一层时，整个当前层视为悬垂
  - 计算差集后，依据层高与角度阈值求最大桥接距离，对差集做负偏移以剔除可桥接区域
  - 返回最终需支撑的多边形集合
- 复杂度与性能：
  - 主要开销为几何布尔运算与偏移，建议使用整数化坐标减少浮点误差
- 错误处理：
  - 空输入直接返回空结果
  - 角度阈值边界情况（≥90° 或 ≤0°）有明确分支

```mermaid
flowchart TD
Start(["进入 Detect"]) --> CheckPrev{"是否有上一层?"}
CheckPrev --> |否| ReturnCurrent["返回当前层作为悬垂"]
CheckPrev --> |是| Diff["计算差集: current - prev"]
Diff --> EmptyDiff{"差集为空?"}
EmptyDiff --> |是| ReturnEmpty["返回空"]
EmptyDiff --> |否| CalcBridge["计算最大桥接距离<br/>MaxBridgeDistance(layer_height, angle)"]
CalcBridge --> Erode["对差集执行负偏移(侵蚀)"]
Erode --> EmptyEroded{"结果为空?"}
EmptyEroded --> |是| ReturnEmpty
EmptyEroded --> |否| ReturnResult["返回侵蚀后的悬垂区域"]
```

图表来源
- `OverhangDetector.cpp:23-87`

章节来源
- `OverhangDetector.hpp:14-50`
- `OverhangDetector.cpp:23-87`

### FDM 支撑（平面、树状、蜂窝）
- 平面支撑：
  - 对悬垂区域应用支撑间隙收缩，再按支撑直径膨胀生成柱截面
- 树状支撑：
  - 在悬垂区域内按间距采样网格点，生成圆形分支尖端，合并重叠圆形成支撑点阵
- 蜂窝支撑：
  - 在包围盒内生成平顶六边形网格，与悬垂区域交集得到蜂窝填充

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant FDM as "FdmSupport"
participant OD as "OverhangDetector"
participant Clipper as "Clipper2 几何库"
Caller->>FDM : Generate(current_layer, prev_layer, layer_height, config)
FDM->>OD : Detect(current_layer, prev_layer, layer_height, angle_threshold)
OD-->>FDM : overhang
alt 平面支撑
FDM->>Clipper : Offset(overhang, -gap)
FDM->>Clipper : Offset(gapped, radius)
FDM-->>Caller : 柱截面
else 树状支撑
FDM->>FDM : 网格采样 + 生成圆
FDM->>Clipper : Union(圆集合)
FDM-->>Caller : 分支点集合
else 蜂窝支撑
FDM->>FDM : 生成六边形网格
FDM->>Clipper : Intersect(网格, overhang)
FDM-->>Caller : 蜂窝填充
end
```

图表来源
- `FdmSupport.cpp:48-76`
- `FdmSupport.cpp:81-168`
- `FdmSupport.cpp:173-267`

章节来源
- `FdmSupport.hpp:13-63`
- `FdmSupport.cpp:48-267`

### SLA 牺牲柱支撑
- 设计要点：
  - 使用较小的尖端直径便于去除，较大的底部直径增强附着
  - 在悬垂区域内按支撑直径间距采样点，生成小圆并合并
- 与 FDM 的差异：
  - 更强调支撑点稀疏性与易去除性，不生成蜂窝或树状分支

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant SLA as "SlaSacrificialSupport"
participant OD as "OverhangDetector"
participant Clipper as "Clipper2 几何库"
Caller->>SLA : Generate(current_layer, prev_layer, layer_height, sla_config)
SLA->>OD : Detect(...)
OD-->>SLA : overhang
SLA->>SLA : SampleSupportPoints(overhang, tip_radius, spacing)
SLA->>Clipper : Union(支撑点圆集合)
SLA-->>Caller : 牺牲柱截面
```

图表来源
- `SlaSupport.cpp:38-124`

章节来源
- `SlaSupport.hpp:13-42`
- `SlaSupport.cpp:38-135`

### Lua 自定义支撑（LuaSupport）
- 设计要点：
  - 支持内联脚本与脚本文件两种方式
  - 初始化 Lua 环境时注入 current_layer、prev_layer、layer_height、config
  - 注册 PolygonOperations 与 Support 模块，允许脚本调用内置生成器与几何操作
  - 支持外部扩展函数注册（SetExternalRegs）
- 错误处理：
  - 创建 Lua 状态失败、脚本加载失败、运行时错误、函数调用失败均抛出异常

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant LS as "LuaSupport"
participant L as "Lua 环境"
participant Script as "用户脚本"
Caller->>LS : Generate(current_layer, prev_layer, layer_height, config)
LS->>L : MakeUniqueLuaState()
LS->>L : SetupLuaEnvironment(...)
LS->>L : RegisterPolygonOperations()
LS->>L : RegisterLuaSupport()
LS->>Script : Load script (inline/file)
Script-->>L : Execute chunk
alt 指定函数名
LS->>Script : Call function("generate_support")
Script-->>LS : return polygons
else 直接返回值
Script-->>LS : return polygons
end
LS-->>Caller : PolygonsD
```

图表来源
- `LuaSupport.cpp:19-90`
- `LuaSupport.cpp:113-178`
- `LuaSupport.hpp:21-81`

章节来源
- `LuaSupport.hpp:21-81`
- `LuaSupport.cpp:19-178`

### 库与流水线集成（LibHsBaSlicer / DllHsBaSlicer）
- LibHsBaSlicer 暴露 FDM/SLA/Lua 支撑的统一 API，内部根据配置选择具体生成器
- DllHsBaSlicer 的 SLA 流水线将配置映射到 SlaSupportConfig，并在检测到 Lua 自定义支撑时调用 GenerateAllLuaSupport

```mermaid
sequenceDiagram
participant Pipeline as "SLA 流水线"
participant Lib as "LibHsBaSlicer"
participant Gen as "具体生成器"
Pipeline->>Pipeline : 构建 SlaSupportConfig
alt 内置支撑
Pipeline->>Lib : GenerateAllSlaSupport(layers, sla_config)
Lib->>Gen : 选择 SLA 牺牲柱
Gen-->>Lib : 每层支撑多边形
Lib-->>Pipeline : 返回支撑结果
else Lua 自定义支撑
Pipeline->>Lib : GenerateAllLuaSupport(layers, cfg, script, funcName)
Lib->>Gen : LuaSupport.Generate(...)
Gen-->>Lib : 每层支撑多边形
Lib-->>Pipeline : 返回支撑结果
end
```

图表来源
- `fdm_support.cpp:14-32`
- `fdm_support.hpp:37-71`
- `sla_pipeline.cpp:391-413`

章节来源
- `fdm_support.hpp:37-71`
- `fdm_support.cpp:14-32`
- `sla_pipeline.cpp:391-413`

## 依赖关系分析
- 耦合关系：
  - 各支撑生成器强依赖 OverhangDetector 与 Clipper2 几何库
  - LuaSupport 依赖 2D/LuaAdapter 与 Lua 运行时
  - LibHsBaSlicer 聚合多种生成器，对外暴露统一 API
- 潜在循环依赖：
  - 支撑生成器之间无相互依赖，仅共同依赖 ISupport 接口与配置结构
- 外部依赖：
  - Clipper2 用于多边形布尔运算与偏移
  - Lua 虚拟机用于脚本执行

```mermaid
graph LR
FDM["FdmSupport"] --> OD["OverhangDetector"]
SLA["SlaSupport"] --> OD
LUA["LuaSupport"] --> LA["2D/LuaAdapter"]
LIB["LibHsBaSlicer"] --> FDM
LIB --> SLA
LIB --> LUA
DLL["DllHsBaSlicer"] --> LIB
```

图表来源
- `FdmSupport.cpp:1-13`
- `SlaSupport.cpp:1-12`
- `LuaSupport.cpp:1-14`
- `fdm_support.cpp:1-11`
- `sla_pipeline.cpp:391-413`

章节来源
- `FdmSupport.cpp:1-13`
- `SlaSupport.cpp:1-12`
- `LuaSupport.cpp:1-14`
- `fdm_support.cpp:1-11`
- `sla_pipeline.cpp:391-413`

## 性能与优化
- 几何运算优化：
  - 使用整数化坐标进行偏移与布尔运算，减少浮点误差与抖动
  - 对大规模网格采样（树状/蜂窝）先计算包围盒，限制迭代范围
- 内存与对象池：
  - 避免频繁分配临时多边形集合，尽量复用容器
- 并行化：
  - 层间支撑生成可并行处理（GenerateAll 默认迭代，可在上层并发）
- Lua 脚本性能：
  - 避免在脚本中进行大量几何计算，优先使用 C++ 提供的 Support/PolygonOperations 接口
  - 合理设置支撑密度与间距，减少脚本返回的多边形数量

[本节为通用指导，不直接分析具体文件]

## 调试与故障排除
- 常见问题与定位：
  - 无支撑生成：检查悬垂检测是否返回空（角度阈值过高或层高过小）
  - 支撑与模型碰撞：确认支撑间隙设置是否正确，必要时增大 support_gap
  - 支撑过密或过疏：调整 support_diameter 与 support_density
  - Lua 脚本错误：查看 load/pcall 抛出的错误信息，确认函数名与返回值格式
- 建议调试步骤：
  - 打印悬垂区域与支撑截面多边形面积，验证几何逻辑
  - 逐步缩小问题范围：先使用内置生成器，再切换至 Lua 自定义
  - 使用最小模型复现问题，降低几何复杂度

章节来源
- `OverhangDetector.cpp:23-87`
- `LuaSupport.cpp:113-178`

## 参数配置与调优指南
- 通用配置字段（SupportConfig）：
  - overhang_angle_threshold：悬垂角度阈值（度）
  - layer_height：层高（mm）
  - support_gap：支撑与模型间隙（mm）
  - support_diameter：支撑柱直径（mm）
  - support_density：支撑填充密度 [0,1]
  - support_pattern：支撑模式（0=平面，1=树状，2=蜂窝）
  - tree_branch_angle：树状分支角度（度）
  - tree_max_branch_radius：树状最大分支半径（mm）
  - honeycomb_cell_size：蜂窝单元尺寸（mm）
- FDM 专用（FdmSupportConfig）：
  - interface_layers：界面层数
  - interface_density：界面层填充密度
- SLA 专用（SlaSupportConfig）：
  - tip_diameter：支撑尖端直径（mm）
  - raft_thickness：底板厚度（mm）

调优建议：
- 悬垂角度阈值：提高可减少支撑量，但可能影响悬垂质量；降低则增加支撑覆盖率
- 支撑间隙：适当增大可减少粘连，但过大可能导致支撑不稳定
- 支撑直径与密度：平衡强度与材料用量；树状/蜂窝适合大面积悬垂
- SLA 尖端直径：越小越易去除，但需保证附着强度

章节来源
- `SupportConfig.hpp:11-43`
- `fdm_support.hpp:37-71`

## 结论
HsBaSlicer 的支撑子系统提供了从基础悬垂检测到多种支撑形状生成的完整能力，并通过 Lua 脚本开放了高度可扩展的自定义支撑路径。工程实践中，应结合工艺特性（FDM/SLA）、模型几何与打印质量要求，合理配置参数并借助脚本进行精细化优化。

[本节为总结性内容，不直接分析具体文件]

## 附录：Lua 脚本示例与最佳实践

### FDM 自定义支撑脚本（my_support.lua）
- 功能概述：
  - 使用内置悬垂检测器获取需支撑区域
  - 根据 support_pattern 选择平面/树状/蜂窝生成器
  - 可选地对支撑结果进行二次偏移以细化接触面
- 关键流程：
  - 首层跳过
  - 调用 Support.detect_overhang
  - 构造 Support.default_config 并填充必要字段
  - 调用 Support.generate 生成支撑
  - 可选 PO.offsetOperation 微调

章节来源
- `my_support.lua:1-83`

### SLA 自定义支撑脚本（my_sla_support.lua）
- 功能概述：
  - 检测悬垂区域并使用内置 SLA 牺牲柱生成器
  - 可选地按面积阈值过滤支撑点，减少材料使用
- 关键流程：
  - 首层跳过
  - 调用 Support.detect_overhang
  - 构造 Support.default_config 并填充必要字段
  - 调用 Support.generate 生成支撑
  - 遍历结果并按面积过滤

章节来源
- `my_sla_support.lua:1-76`

### 脚本编写最佳实践
- 始终检查 prev_layer 是否为空，避免首层误生成支撑
- 优先使用 Support.detect_overhang 与内置生成器，减少重复实现
- 使用 PolygonOperations 进行几何修正（如 offsetOperation 微调接触面）
- 控制支撑密度与间距，避免过多小多边形导致后续处理开销
- 在脚本中记录关键中间结果（如悬垂区域面积、支撑点数），便于调试

[本节为示例与指导，不直接分析具体文件]