# Extension Development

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
10. [Appendices](#appendices)

## Introduction
This document explains how to develop extensions for HsBaSlicer, including:
- Implementing new slicing algorithms through the plugin architecture and Lua extension points.
- Adding support for new manufacturing processes by defining pipeline stages, export formats, and configuration schemas.
- Developing custom algorithms using strategy-style selection between built-in and Lua implementations.
- Testing custom extensions, integrating third-party libraries, and packaging distributions.
- Using the event system for inter-component communication, callback registration, and asynchronous processing.
- Debugging, profiling, and distributing extensions alongside HsBaSlicer.

HsBaSlicer is a modular, cross-platform C++ framework for 3D-printing slicers with both a C ABI shared library (`DllHsBaSlicer`) and a C++ module API (`hsba.slicer`). Extensions typically integrate at three levels:
- C ABI level via `DllHsBaSlicer` (C entry points, Lua function/event registration).
- Lib layer via `LibHsBaSlicer` (Lua environment injection, event sources).
- Module/API level via `ModuleHsBaSlicer` (C++ classes such as `FdmPipeline`, `SlaPipeline`, `CustomLuaPipeline`).

## Project Structure
The extension surface spans several modules:

```mermaid
graph TB
A["Application / Host"] --> B["DllHsBaSlicer<br/>C ABI + initialize()"]
B --> C["LibHsBaSlicer<br/>LuaAddFunction / EventSourceFunction"]
C --> D["ModuleHsBaSlicer<br/>hsba.slicer C++ API"]
D --> E["Core Pipeline Classes<br/>FdmPipeline / SlaPipeline / CustomLuaPipeline"]
B --> F["Lua Runtime<br/>Stage-scoped environments"]
C --> F
E --> G["Config Types<br/>pipeline_types.h"]
E --> H["ParamStore Reflection<br/>param_reflect.hpp"]
E --> I["Proto Definitions<br/>custom_pipeline.proto"]
```

## Core Components
For extension development, focus on these core components:

- C ABI initialization and registration:
  - `initialize()` is the DLL entry point for one-time setup.
  - `lua_register.h` exposes `HsBaAdd2DFunction`, `HsBaAdd3DFunction`, `HsBaAddFileFunction`, and `HsBaAddEventCallback`.

- Lib-side Lua extension registry:
  - `LuaAddFunction.hpp` provides `Add2DFunctions`, `Add3DFunctions`, `AddFileFunctions`, and named event callbacks.

- Event source callbacks:
  - `EventSourceFunction.hpp` exposes Zipper and Database event callback registration.

- C++ API pipeline classes:
  - `hsba_slicer.cppm` defines `FdmPipeline`, `SlaPipeline`, `SlsPipeline`, `SlmPipeline`, `LomPipeline`, `TdpPipeline`, `WaamPipeline`, `FileTransferPipeline`, `ParamStorePipeline`, and `CustomLuaPipeline`.

- Configuration schema:
  - `pipeline_types.h` defines all pipeline config/result structs and default initializers.
  - `param_reflect.hpp` registers reflection metadata for ParamStore persistence.
  - `custom_pipeline.proto` defines the protobuf representation of the fully Lua-driven custom pipeline.

## Architecture Overview
The extension architecture separates concerns across layers:

```mermaid
sequenceDiagram
participant App as "Host Application"
participant Dll as "DllHsBaSlicer"
participant Lib as "LibHsBaSlicer"
participant Lua as "Lua Stage Environments"
participant Mod as "hsba.slicer C++ API"
App->>Dll : initialize()
App->>Dll : HsBaAdd*Function(...)
App->>Dll : HsBaAddEventCallback(...)
Note over Dll,Lib : Registration stored in Lib registries
App->>Mod : Construct FdmPipeline/SlaPipeline/...
Mod->>Lib : Run pipeline stages
Lib->>Lua : Create stage-scoped environment
Lib->>Lua : Inject registered functions
Lua-->>Lib : Execute stage script or built-in algorithm
Lib-->>Mod : Return results
Mod-->>App : RAII result objects
```

## Detailed Component Analysis

### Plugin Architecture Patterns
HsBaSlicer supports two complementary plugin patterns:

- Strategy pattern via configuration fields:
  - Many pipelines expose Lua script/function fields that select between built-in algorithms and user-provided scripts. For example, FDM support and infill can be driven by Lua when configured.
  - SLA floor generation and export can also be replaced by Lua scripts.

- Fully Lua-driven workflow:
  - The custom pipeline lets the entire stage order and content be defined by a Lua entry function, while the C++ side exposes building blocks through the global `HsBa` table.

```mermaid
flowchart TD
Start(["Pipeline Config"]) --> CheckSupport{"Support Lua Script?"}
CheckSupport --> |Yes| UseLuaSupport["Use Lua support generator"]
CheckSupport --> |No| UseBuiltInSupport["Use built-in FDM support"]
UseLuaSupport --> NextFill["Next: Fill"]
UseBuiltInSupport --> NextFill
NextFill --> CheckFill{"Fill Lua Script?"}
CheckFill --> |Yes| UseLuaFill["Use Lua fill generator"]
CheckFill --> |No| UseBuiltInFill["Use built-in fill"]
UseLuaFill --> PathGen["Path Generation"]
UseBuiltInFill --> PathGen
PathGen --> End(["G-code Output"])
```

### Interface Implementation and Registration Mechanisms
To extend HsBaSlicer externally:

1. Initialize the DLL once:
   - Call `initialize()` during host startup.

2. Register external Lua functions:
   - Use `HsBaAdd2DFunction`, `HsBaAdd3DFunction`, `HsBaAddFileFunction` to inject stage-scoped functions.
   - These are forwarded to `HsBa::Slicer::Add*Functions`.

3. Register event callbacks:
   - Use `HsBaAddEventCallback` to bind named events (e.g., zipper or database events).
   - Internally this calls `HsBa::Slicer::AddEventCallback`.

```mermaid
classDiagram
class DllInitialize {
+initialize() void
}
class DllLuaRegister {
+HsBaAdd2DFunction(func) void
+HsBaAdd3DFunction(func) void
+HsBaAddFileFunction(func) void
+HsBaAddEventCallback(name, func) void
}
class LibLuaRegistry {
+Add2DFunctions(func) void
+Add3DFunctions(func) void
+AddFileFunctions(func) void
+AddEventCallback(name, func) void
}
DllInitialize --> LibLuaRegistry : "one-time setup"
DllLuaRegister --> LibLuaRegistry : "forward registration"
```

### Adding New Manufacturing Process Support
To add a new manufacturing process:

- Define configuration and result types:
  - Add new structs in `pipeline_types.h` following existing patterns (model, slice, process-specific parameters, Lua hooks, output path).
  - Provide default initializer functions if needed.

- Expose pipeline classes:
  - Add a new pipeline class in `hsba_slicer.cppm` (e.g., `MyProcessPipeline`) with `run()` and optional per-stage helpers.

- Persist configuration:
  - Add reflection metadata in `param_reflect.hpp` so ParamStore can save/load the new config.

- Optionally define protobuf messages:
  - Add messages in `custom_pipeline.proto` if the new process participates in serialized pipeline definitions.

```mermaid
flowchart TD
DefineTypes["Define HsBaMyProcessPipelineConfig_t<br/>and result struct"] --> Reflect["Register TypeInfo in param_reflect.hpp"]
Reflect --> ApiClass["Add MyProcessPipeline class in hsba_slicer.cppm"]
ApiClass --> ProtoMsg["Optionally add proto message"]
ProtoMsg --> Build["Build and install targets"]
```

### Export Format Implementation
Export formats are implemented either:
- Through built-in exporters (e.g., G-code path generation for FDM).
- Through Lua export scripts selected by config fields (e.g., SLA export, SLS export, WAAM path script).

Key integration points:
- FDM path generation uses `GenerateGCodePathV2` and firmware-specific G-code conversion.
- SLA export can use `SaveSlaPackage` or a Lua export function.
- WAAM uses robot-program generation and optional Lua path script.

```mermaid
sequenceDiagram
participant Pipe as "Pipeline Class"
participant Path as "Path Generator"
participant Lua as "Lua Export Script"
participant File as "Output File"
Pipe->>Path : Generate path data
alt Built-in exporter
Path->>File : Write G-code / robot program
else Lua exporter
Pipe->>Lua : Execute export function
Lua->>File : Write format-specific output
end
```

### Configuration Schema Definition
Configuration schemas are defined as C-compatible structs in `pipeline_types.h`. Each struct includes:
- Model inputs.
- Slice parameters.
- Process-specific parameters.
- Optional Lua hooks.
- Output paths and format options.

Reflection metadata in `param_reflect.hpp` maps each field to a type and offset, enabling ParamStore persistence.

```mermaid
erDiagram
FDM_CONFIG {
string model_name
string model_path
float layer_height
float first_layer_height
double fill_spacing
enum fill_mode
double fill_angle
int wall_count
int top_layer_count
int bottom_layer_count
double infill_density
int enable_support
float overhang_angle
float support_gap
float support_diameter
float support_density
enum support_pattern
int interface_layers
float interface_density
float line_width
float print_speed
float travel_speed
float extrusion_multiplier
int spiral_mode
enum gcode_firmware
float nozzle_diameter
float filament_diameter
float nozzle_temp
float bed_temp
float retract_length
float retract_speed
float first_layer_speed
string support_lua_script
string support_lua_func
string infill_lua_script
string infill_lua_func
string output_path
}
```

### Custom Algorithm Development
Custom algorithms are best developed using the strategy pattern exposed by pipeline configuration:

- Replace built-in support or fill with Lua scripts by setting `support_lua_script` / `infill_lua_script`.
- Replace SLA floor or export with Lua scripts by setting `floor_lua_script` / `export_lua_script`.
- Use `CustomLuaPipeline` to orchestrate an entirely Lua-defined workflow.

```mermaid
flowchart TD
SelectAlgorithm["Select algorithm via config"] --> Strategy{"Built-in or Lua?"}
Strategy --> |Built-in| RunNative["Run native algorithm"]
Strategy --> |Lua| LoadScript["Load Lua script and function"]
LoadScript --> RunLua["Execute Lua algorithm"]
RunNative --> Merge["Merge into pipeline result"]
RunLua --> Merge
```

### Testing Custom Extensions
Recommended testing approach:
- Unit-test C++ pipeline classes using the C++ API (`FdmPipeline`, `SlaPipeline`, `CustomLuaPipeline`).
- Test Lua scripts independently by invoking them through the same Lua environment used by pipeline stages.
- Validate configuration persistence using ParamStore APIs and reflection metadata.

Testing checklist:
- Verify default configs produce expected outputs.
- Verify Lua overrides replace built-in behavior.
- Verify error messages and result lifetimes match documented contracts.

[No sources needed since this section provides general guidance]

### Integrating Third-Party Libraries
Integration steps:
- Link third-party libraries into your extension target.
- Register C/C++ functions via `HsBaAdd2DFunction` / `HsBaAdd3DFunction` / `HsBaAddFileFunction`.
- Expose functionality to Lua stages through the registration callback.

Example integration pattern:
- Wrap third-party C API in a C function.
- Register it under a stable Lua name.
- Consume it from Lua scripts executed by pipeline stages.

### Event System for Inter-Component Communication
The event system supports:
- Named Lua event callbacks via `HsBaAddEventCallback`.
- C++ event callbacks for Zipper and Database operations via `EventSourceFunction.hpp`.

```mermaid
sequenceDiagram
participant App as "Application"
participant Dll as "DllHsBaSlicer"
participant Lib as "LibHsBaSlicer"
participant Source as "Event Source"
App->>Dll : HsBaAddEventCallback("zipper.on_add", fn)
Dll->>Lib : AddEventCallback("zipper.on_add", fn)
Source->>Lib : Emit event
Lib-->>App : Invoke registered callback
```

### Asynchronous Processing
Asynchronous processing is modeled through progress and result callback types defined in `pipeline_types.h`:
- Progress callbacks report percentage and stage description.
- Result callbacks deliver pipeline results asynchronously.

These patterns apply to FDM, SLA, SLS, SLM, LOM, TDP, WAAM, file transfer, and custom Lua pipelines.

## Dependency Analysis
Extension dependencies follow a clear direction:

```mermaid
graph LR
App["Your Extension"] --> Dll["DllHsBaSlicer"]
Dll --> Lib["LibHsBaSlicer"]
Lib --> Core["Core Algorithms"]
App --> Mod["hsba.slicer C++ API"]
Mod --> Types["pipeline_types.h"]
Mod --> Reflect["param_reflect.hpp"]
```

## Performance Considerations
Guidelines for performance-aware extensions:
- Prefer built-in algorithms where possible; only override with Lua when necessary.
- Avoid heavy work inside Lua callbacks; delegate to optimized C/C++ code and expose it via registration functions.
- Reuse pipeline instances when running multiple models to reduce setup overhead.
- Profile critical stages (slice, support, fill, path generation) using timing fields in pipeline results.
- Use appropriate precision (integer vs double polygons) based on downstream requirements.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Memory ownership:
  - Ensure you free dynamically allocated strings returned by pipeline results using the matching free functions documented in the C ABI.
- String lifetime:
  - Keep `const char*` config fields valid for the duration of pipeline execution.
- Event callback registration:
  - Ensure registration function pointers remain valid for the process lifetime.
- Parameter store errors:
  - If encountering unregistered pipeline kind errors, verify that reflection metadata is present and initialized.

## Conclusion
HsBaSlicer’s extension model combines:
- A stable C ABI for external integration.
- A flexible Lua environment for stage-level customization.
- A strong C++ API for high-performance pipeline orchestration.
- Robust configuration reflection for persistence.
- An event system for inter-component communication.

By following the patterns described here—strategy-based algorithm selection, explicit configuration schemas, staged Lua extension points, and careful memory/event management—you can implement new slicing algorithms, add manufacturing process support, and integrate third-party libraries safely and efficiently.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Complete Example Workflow: Creating a Custom Plugin
Steps:
1. Initialize the DLL and register Lua functions.
2. Configure a pipeline (e.g., FDM or SLA) to use your Lua algorithm.
3. Run the pipeline and handle results.
4. Optionally persist configuration via ParamStore.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Dll as "DllHsBaSlicer"
participant Lib as "LibHsBaSlicer"
participant Pipe as "Pipeline"
participant Lua as "Lua Script"
Host->>Dll : initialize()
Host->>Dll : HsBaAdd3DFunction(register_fn)
Host->>Pipe : Construct pipeline with Lua script fields
Pipe->>Lib : Run pipeline
Lib->>Lua : Execute custom algorithm
Lua-->>Lib : Return computed data
Lib-->>Pipe : Compose result
Pipe-->>Host : Return result object
```