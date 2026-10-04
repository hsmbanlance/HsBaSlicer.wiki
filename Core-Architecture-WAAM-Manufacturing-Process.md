# WAAM Manufacturing Process

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
This document explains the Wire Arc Additive Manufacturing (WAAM) manufacturing process as implemented in HsBaSlicer. Unlike powder-bed or layer-stacking processes, WAAM is a robot-based deposition process: metal is deposited bead-by-bead along per-layer contours, and the final output is a robot language program for ABB, KUKA, FANUC, or a custom Lua-driven generator.

At a high level, the WAAM pipeline:
- Loads a 3D model.
- Computes the number of layers from model height, first-layer height, and layer height.
- Slices the model into per-layer deposition contours.
- Converts those contours into a welding robot path.
- Writes a robot program file to disk.

The implementation follows HsBaSlicer’s layered architecture:
- `DllHsBaSlicer` exposes a C ABI for external languages.
- `LibHsBaSlicer` provides the core slicing and export logic.
- `paths` contains the underlying robot-path and welding abstractions.
- `proto` defines cross-language protocol buffers for configuration and results.
- Samples demonstrate synchronous, asynchronous, custom-Lua, and spiral/vase-mode usage.

## Project Structure
The WAAM feature spans several modules:

```mermaid
graph TB
Client["External Caller<br/>C/C++/Java/C#/Python"] --> DllAPI["DllHsBaSlicer<br/>waam_pipeline.h/.cpp"]
DllAPI --> LibExport["LibHsBaSlicer<br/>waam_export.hpp/.cpp"]
LibExport --> WeldPaths["paths<br/>weldrobotpath.hpp"]
DllAPI --> Preprocess["LibHsBaSlicer<br/>Preprocess"]
DllAPI --> Slice["LibHsBaSlicer<br/>Slice"]
Proto["proto<br/>waam_pipeline.proto"] --> Convert["convert<br/>Msg2PipelineConfig.cpp"]
Sample["samples/WAAM<br/>main.cpp"] --> DllAPI
LuaSample["samples/Custom/scripts<br/>my_waam_pipeline.lua"] --> LibExport
```

## Core Components
The WAAM manufacturing process is composed of four main components:

| Component | Responsibility | Key Interfaces / Types |
|---|---|---|
| C ABI Pipeline Wrapper | Exposes WAAM to external callers via C functions | `HsBaCreateDefaultWaamConfig`, `HsBaRunWaamPipeline`, `HsBaRunWaamPipelineAsync`, `HsBaFreeWaamPipelineResult` |
| Internal Pipeline Orchestrator | Coordinates model loading, slicing, and robot export | `InternalWaamConfig`, `InternalWaamResult`, `RunWaamPipelineAsync` |
| Robot Path Exporter | Builds `WeldRobotPath` and writes ABB/KUKA/FANUC programs | `WaamRobotPackage`, `WaamWeldParams`, `SaveWaamRobotPath` |
| Protocol Buffer Definitions | Defines cross-language config/result messages | `waam_pipe_config`, `waam_pipe_result` |

Key design decisions:
- The C ABI returns owned string fields (`output_path`, `error_message`) that must be released by `HsBaFreeWaamPipelineResult`.
- The internal pipeline uses coroutines and parallel layer slicing to improve throughput.
- Spiral mode merges outer walls into one continuous rising weld bead when possible; otherwise it falls back to per-layer deposition.
- Built-in robot generators support ABB, KUKA, and FANUC; unknown robots require a Lua path script.

## Architecture Overview
The WAAM pipeline is a three-stage flow: preprocess, slice, and export.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Dll as "DllHsBaSlicer<br/>waam_pipeline.cpp"
participant Pre as "Model Preprocess"
participant Slice as "Mesh Slice"
participant Export as "WAAM Export"
participant Disk as "Filesystem"
Caller->>Dll : "HsBaRunWaamPipeline(config, callback)"
Dll->>Pre : "Load model"
Pre-->>Dll : "Model info"
Dll->>Slice : "Build topology + slice layers"
Slice-->>Dll : "Per-layer outlines + Z heights"
Dll->>Export : "SaveWaamRobotPath(package)"
Export->>Disk : "Write robot program"
Disk-->>Export : "Success/failure"
Export-->>Dll : "Export result"
Dll-->>Caller : "HsBaWaamPipelineResult_t"
```

## Detailed Component Analysis

### C ABI Pipeline Wrapper
The C ABI is the entry point for non-C++ callers. It provides:
- Default configuration creation.
- Synchronous execution with progress callbacks.
- Asynchronous execution with completion callbacks.
- Result cleanup for allocated strings.

```mermaid
classDiagram
class HsBaWaamPipelineConfig_t {
<<C struct>>
+model_name
+model_path
+layer_height
+first_layer_height
+bead_width
+travel_speed
+wire_feed_speed
+arc_current
+arc_voltage
+gas_flow_rate
+material
+welding_process
+protection
+protect_gas
+interpass_temperature
+robot_type
+path_lua_script
+path_lua_func
+output_path
+spiral_mode
}
class HsBaWaamPipelineResult_t {
<<C struct>>
+success
+total_layers
+output_path
+error_message
+elapsed_seconds
}
class WaamPipelineApi {
+HsBaCreateDefaultWaamConfig()
+HsBaRunWaamPipeline(config, callback, user_data)
+HsBaRunWaamPipelineAsync(config, callback, user_data, result_callback, result_user_data)
+HsBaFreeWaamPipelineResult(result)
}
WaamPipelineApi --> HsBaWaamPipelineConfig_t : "reads"
WaamPipelineApi --> HsBaWaamPipelineResult_t : "returns"
```

### Internal Pipeline Orchestrator
The orchestrator converts the C config into an internal configuration, then runs a coroutine-based pipeline:

1. Load model and compute total layers.
2. Build slice topology once.
3. Slice each layer in parallel.
4. Build a `WaamRobotPackage`.
5. Call `SaveWaamRobotPath`.
6. Return a C-compatible result.

```mermaid
flowchart TD
Start(["Start RunWaamPipelineAsync"]) --> Load["Load model and get ModelInfo"]
Load --> Layers{"Valid layer count?"}
Layers --> |No| FailLayers["Set error: invalid model height"]
Layers --> |Yes| SliceTopo["Build slice topology"]
SliceTopo --> ParallelSlice["Parallel slice layers"]
ParallelSlice --> BuildPkg["Build WaamRobotPackage"]
BuildPkg --> Export["SaveWaamRobotPath"]
Export --> Success{"Export success?"}
Success --> |Yes| SetOutput["Set output_path and success"]
Success --> |No| SetError["Set error message"]
SetOutput --> End(["Return result"])
SetError --> End
FailLayers --> End
```

### Robot Path Exporter
The exporter transforms per-layer deposition contours into a welding robot path. It supports two modes:

- **Spiral mode**: If every layer has at least one closed contour, the outer walls are merged into one continuous rising weld bead.
- **Per-layer mode**: For each layer and each contour, rapid travel moves are inserted before depositing along the contour vertices.

```mermaid
flowchart TD
Entry(["SaveWaamRobotPath(pkg)"]) --> CheckLayers{"Has layers?"}
CheckLayers --> |No| ErrorEmpty["Return false: no layers"]
CheckLayers --> |Yes| BuildWeld["Build WeldParam"]
BuildWeld --> CreatePath["Create WeldRobotPath(robot_type)"]
CreatePath --> SpiralCheck{"Spiral mode enabled?"}
SpiralCheck --> |Yes| TrySpiral["Compute spiral helix"]
TrySpiral --> SpiralOk{"Helix valid?"}
SpiralOk --> |Yes| WriteSpiral["Write continuous rising bead"]
SpiralOk --> |No| PerLayer["Fallback to per-layer deposition"]
SpiralCheck --> |No| PerLayer
PerLayer --> ForLayers["For each layer and contour"]
ForLayers --> TravelMove["Add MoveJ travel point"]
TravelMove --> WeldPoints["Add MoveL weld points along contour"]
WeldPoints --> SavePath["Save robot program"]
WriteSpiral --> SavePath
SavePath --> Done(["Return true"])
ErrorEmpty --> Done
```

### Protocol Buffer Configuration and Conversion
The WAAM configuration is defined in protobuf and converted into the C ABI structure through conversion utilities.

```mermaid
classDiagram
class WaamPipeConfigProto {
+model_name
+model_path
+layer_height
+first_layer_height
+bead_width
+travel_speed
+wire_feed_speed
+arc_current
+arc_voltage
+gas_flow_rate
+material
+welding_process
+protection
+protect_gas
+interpass_temperature
+robot_type
+path_lua_script
+path_lua_func
+output_path
+spiral_mode
}
class MsgConverter {
+ToWaamConfig(msg)
+FromWaamConfig(cfg)
+MsgToWaamResult(msg, result)
}
MsgConverter --> WaamPipeConfigProto : "maps"
```

### Usage Examples
The sample application demonstrates four common WAAM workflows:

1. Basic built-in ABB robot program generation.
2. Custom welding parameters with KUKA robot.
3. Asynchronous pipeline with a custom Lua robot-code generator.
4. Spiral/vase mode producing one continuous rising bead.

```mermaid
sequenceDiagram
participant App as "samples/WAAM/main.cpp"
participant API as "waam_pipeline.h"
participant Pipeline as "waam_pipeline.cpp"
participant Export as "waam_export.cpp"
App->>API : "HsBaCreateDefaultWaamConfig()"
App->>API : "HsBaRunWaamPipeline(config, OnProgress)"
API->>Pipeline : "RunWaamPipelineAsync"
Pipeline->>Export : "SaveWaamRobotPath"
Export-->>Pipeline : "true/false"
Pipeline-->>API : "HsBaWaamPipelineResult_t"
API-->>App : "result.success, output_path, elapsed_seconds"
```

### Lua-Based Full WAAM Pipeline
A fully Lua-driven WAAM pipeline is also supported. The Lua script:
- Loads the model.
- Computes layer count and per-layer slices.
- Optionally builds a JSON configuration sidecar.
- Calls `HsBa.saveWaamPackage` to generate the robot program.

```mermaid
flowchart TD
LuaStart["Lua run_pipeline()"] --> LoadModel["loadModel(model.name, model.path)"]
LoadModel --> GetInfo["modelInfo()"]
GetInfo --> LayerCount["layerCount(layer_height, first_layer_height)"]
LayerCount --> SliceLoop["For i in layers: slice(z_base + z)"]
SliceLoop --> BuildConfig["Build optional JSON config"]
BuildConfig --> SavePackage["saveWaamPackage(outlines, zHeights, weld, robotType, ...)"]
SavePackage --> Output["Set output path and remove model"]
```

## Dependency Analysis
The WAAM module depends on lower-level slicing, path, and protocol infrastructure.

```mermaid
graph LR
WAAMDll["DllHsBaSlicer/waam_pipeline.cpp"] --> LibWaamExport["LibHsBaSlicer/Path/waam_export.cpp"]
WAAMDll --> LibPreprocess["LibHsBaSlicer/Preprocess/model_preprocess.hpp"]
WAAMDll --> LibSlice["LibHsBaSlicer/Slice/mesh_slice.hpp"]
LibWaamExport --> WeldRobotPath["paths/weldrobotpath.hpp"]
LibWaamExport --> SpiralPath["spiral_path.hpp"]
Proto["proto/waam_pipeline.proto"] --> Convert["convert/Msg2PipelineConfig.cpp"]
```

## Performance Considerations
- **Parallel slicing**: The pipeline builds the slice topology once and slices layers in parallel, since each layer only reads shared topology data.
- **Spiral mode optimization**: When all layers have closed outer contours, spiral mode avoids per-layer arc restarts and travel moves, reducing robot motion overhead.
- **Memory ownership**: The C API allocates `output_path` and `error_message`; callers must use `HsBaFreeWaamPipelineResult` to avoid leaks.
- **Progress reporting**: Progress callbacks are invoked at key stages: model load, slicing, and pipeline completion.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and their likely causes:

| Symptom | Likely Cause | Recommended Action |
|---|---|---|
| Pipeline fails with “Invalid model height” | Model bounding box height is zero or negative | Verify model path and geometry validity |
| Export fails with “Failed to export WAAM robot path” | Lua script missing, function name wrong, or unsupported robot type without Lua script | Provide a valid Lua path script or use a supported robot type |
| No output file created | Empty layer outlines or degenerate spiral mode | Ensure per-layer contours contain at least two points; check spiral mode requirements |
| Memory leak after calling async pipeline | Not freeing result returned by completion callback | Always call `HsBaFreeWaamPipelineResult` on the result |
| Unexpected robot code | Wrong `robot_type` or custom Lua script not applied | Confirm `robot_type` matches target controller; verify Lua script path and function name |

## Conclusion
The HsBaSlicer WAAM manufacturing process provides a robust, extensible pipeline for robot-based metal deposition. It separates concerns across a C ABI wrapper, a coroutine-based orchestrator, and a dedicated robot-path exporter. Users can choose between built-in ABB/KUKA/FANUC generators or fully customize behavior through Lua scripts. Spiral mode offers significant efficiency gains when applicable, while parallel slicing improves throughput. Proper memory management and parameter validation are essential for reliable operation.

[No sources needed since this section summarizes without analyzing specific files]