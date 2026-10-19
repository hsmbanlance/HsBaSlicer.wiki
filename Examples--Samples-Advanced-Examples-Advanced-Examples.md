# Advanced Examples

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
This document provides advanced customization and extension examples for HsBaSlicer, focusing on:
- Creating completely new processing workflows through the fully Lua-driven custom pipeline.
- Performance optimization techniques including parallel processing, memory management, and algorithm tuning.
- Multi-threading usage patterns and best practices.
- Custom Lua scripts for fill patterns, support generation, SLA floor generation, export formats, and robot path generation.
- Integration patterns with external systems via C ABI, Protobuf wire serialization, file operations, and database adapters.

HsBaSlicer is a modular, cross-platform 3D printing slicer framework exposing both a C++ static library interface and a C ABI dynamic library for external integration. The custom pipeline allows the entire workflow to be defined by Lua, while C++ exposes model loading, slicing, support, fill, floor, path output, packaging, and utility libraries.

## Project Structure
The advanced examples live primarily under `samples`, with core pipeline glue in `DllHsBaSlicer` and `LibHsBaSlicer`. Key locations:
- Custom pipeline C ABI: `DllHsBaSlicer/custom_pipeline.{h,cpp}`
- Lua pipeline environment: `LibHsBaSlicer/Extends/lua_pipeline.{hpp,cpp}`
- Pipeline types: `pipelinetypes/pipeline_types.h`
- Custom pipeline sample entry point: `samples/Custom/main.cpp`
- Sample build configuration: `samples/Custom/CMakeLists.txt`
- Example Lua pipelines and extensions: `samples/Custom/scripts/*`, `samples/FDM/scripts/*`, `samples/SLA/scripts/*`, `samples/SLS/scripts/*`, `samples/WAAM/scripts/*`
- Polygon fill API surface: `2D/PolygonFill.hpp`
- Threading and memory utilities: `base/thread_pool.hpp`, `base/memory_pool.hpp`

```mermaid
graph TB
App["Custom Sample App<br/>samples/Custom/main.cpp"] --> CABI["Custom Pipeline C ABI<br/>DllHsBaSlicer/custom_pipeline.h/.cpp"]
CABI --> LuaEnv["Lua Pipeline Environment<br/>LibHsBaSlicer/Extends/lua_pipeline.hpp/.cpp"]
LuaEnv --> Types["Pipeline Types<br/>pipelinetypes/pipeline_types.h"]
LuaEnv --> FillAPI["Polygon Fill API<br/>2D/PolygonFill.hpp"]
App --> Build["Sample Build Config<br/>samples/Custom/CMakeLists.txt"]
LuaEnv --> Scripts["Example Lua Pipelines<br/>samples/*/scripts/*.lua"]
```

## Core Components
- Custom Pipeline C ABI: Provides synchronous and asynchronous execution of fully Lua-defined workflows, progress callbacks, and result handling.
- Lua Pipeline Environment: Builds a Lua state, registers common types and libraries (polygon operations, support, fill, path generators, file/cipher/database adapters), and exposes the global `HsBa` table.
- Pipeline Types: Defines C-compatible structs for custom pipeline configuration and results, plus progress callback signatures.
- Polygon Fill API: Exposes built-in fill algorithms and Lua-custom fill entry points.
- Sample Application: Demonstrates multiple scenarios including FDM, SLS, SLM, LOM, 3DP, WAAM, inline Lua source, async execution, and Protobuf wire-based invocation.

Key responsibilities:
- C ABI layer converts between C structures and internal Lua pipeline context/output.
- Lua environment wires up all building blocks so scripts can orchestrate arbitrary stage order.
- Samples show how to pass machine parameters via inline Lua source and JSON config strings.

## Architecture Overview
The custom pipeline architecture separates control flow (Lua script) from infrastructure (C++). The C++ side prepares the environment and executes the Lua entry function; the Lua script decides which stages to run and in what order.

```mermaid
sequenceDiagram
participant App as "Custom Sample App"
participant CABI as "Custom Pipeline C ABI"
participant LuaEnv as "Lua Pipeline Environment"
participant Script as "Lua Entry Function"
participant Libs as "Registered Libraries"
App->>CABI : "HsBaRunCustomPipeline(config, progress_cb, user_data)"
CABI->>LuaEnv : "SetupLuaPipelineEnvironment(L, ctx, out)"
LuaEnv->>Script : "Execute script or source + call entry_func"
Script->>Libs : "loadModel/slice/fill/support/toGcode/savePackage/..."
Script-->>CABI : "progress(percent, stage)"
Script-->>LuaEnv : "setLayers/setOutputPath/result_string"
LuaEnv-->>CABI : "LuaPipelineOutput"
CABI-->>App : "HsBaCustomPipelineResult_t"
```

## Detailed Component Analysis

### Fully Lua-Driven Custom Pipeline
The custom pipeline lets you define an entire workflow in Lua. C++ only provides the environment and building blocks. You can:
- Load models, compute layers, slice at Z heights.
- Generate fills per layer with custom angles and modes.
- Generate supports conditionally based on overhang detection.
- Assemble paths and export G-code or package data.
- Report progress and set output metadata.

```mermaid
flowchart TD
Start(["Start run_pipeline"]) --> LoadModel["Load model and get info"]
LoadModel --> ComputeLayers["Compute layer count and base Z"]
ComputeLayers --> LoopLayers{"For each layer"}
LoopLayers --> SliceLayer["Slice at zHeight"]
SliceLayer --> FillLayer["Generate fill with angle/mode"]
FillLayer --> MaybeSupport{"Enable support?"}
MaybeSupport --> |Yes| GenSupport["Generate supports"]
MaybeSupport --> |No| SkipSupport["Skip supports"]
GenSupport --> NextLayer["Next layer"]
SkipSupport --> NextLayer
NextLayer --> |More Layers| LoopLayers
LoopLayers --> |Done| AssemblePaths["Assemble path layers"]
AssemblePaths --> Export["Export G-code or package"]
Export --> Done(["Return result string"])
```

### Custom Fill Patterns
You can implement custom fill patterns using Lua. The fill API supports:
- Built-in fill functions (offset, line, zigzag, composite, hybrid).
- Lua-custom fill via script file or inline code.
- Access to polygon operations for intersection, union, offset, area, etc.

```mermaid
classDiagram
class PolygonFill {
+Polygons OffsetOnly(...)
+Polygons LineFilling(...)
+Polygons ZigzagFill(...)
+Polygons HybridFill(...)
+Polygons LuaCustomFill(poly, scriptPath, functionName, lineThickness, lua_reg)
+Polygons LuaCustomFillString(poly, script, functionName, lineThickness, lua_reg)
+void RegisterLuaPolygonFillFunctions(lua_State* L)
}
```

### Custom Support Generation
Support generation can be customized per layer using built-in detectors and generators:
- Detect overhang regions given current and previous layers.
- Choose generator type (plane, tree, honeycomb, SLA).
- Apply default or tuned configuration.
- Optionally refine support polygons.

```mermaid
flowchart TD
Start(["generate_support"]) --> FirstLayer{"First layer?"}
FirstLayer --> |Yes| ReturnEmpty["Return empty supports"]
FirstLayer --> |No| DetectOverhang["Detect overhang regions"]
DetectOverhang --> HasRegions{"Any overhang regions?"}
HasRegions --> |No| ReturnEmpty
HasRegions --> |Yes| SelectGenerator["Select generator by pattern"]
SelectGenerator --> ApplyConfig["Apply support config"]
ApplyConfig --> Generate["Generate supports"]
Generate --> Refine["Optional refinement (e.g., shrink contact)"]
Refine --> ReturnResult["Return support polygons"]
```

### SLA Floor Generation
Custom SLA floor generation composes raft borders and internal fills:
- Use convex hull or original footprint.
- Offset outward/inward to create border rings.
- Fill interior with zigzag or other patterns.
- Combine border and fill into final floor polygons.

```mermaid
flowchart TD
Start(["generate_floor(bottom_layer, config)"]) --> Footprint["Choose footprint (original or convex hull)"]
Footprint --> RaftOuter["Offset outward for raft outer boundary"]
RaftOuter --> RaftInner["Offset inward for raft inner boundary"]
RaftInner --> Border["Border = outer - inner"]
Border --> FillArea["Shrink inner slightly to avoid overlap"]
FillArea --> Fill["Fill with zigzag/line/offset"]
Fill --> Merge["Merge border and fill"]
Merge --> Result["Return floor polygons"]
```

### Export Format Customization (SLS Packaging)
SLS export scripts can package layer outlines and configuration into archives and optionally register records in databases:
- Create zip archive.
- Write configuration and per-layer polygon JSON.
- Add README documentation.
- Save archive.
- Optionally connect to SQLite and insert export history.

```mermaid
sequenceDiagram
participant Script as "my_sls_export.lua"
participant Zipper as "Zipper"
participant DB as "SQLiteAdapter"
Script->>Zipper : "new()"
Script->>Zipper : "AddByteFile(config.path, config.configStr)"
loop For each image
Script->>Zipper : "AddByteFile(img.path, img.data)"
end
Script->>Zipper : "AddByteFile('README.txt', readme)"
Script->>Zipper : "Save(output_path)"
Script->>DB : "Connect('sls_history.db')"
Script->>DB : "Execute(CREATE TABLE...)"
Script->>DB : "Execute(INSERT INTO sls_exports...)"
```

### Robot Path Customization (WAAM)
WAAM path scripts generate robot program text from point lists:
- Iterate over points with velocity and move type.
- Emit robot commands (MoveJ/MoVEL) with positions and speeds.
- Wrap with start/end program markers if provided.

```mermaid
flowchart TD
Start(["export_waam()"]) --> Header["Initialize buffer with header"]
Header --> CheckStart{"startProgramFunc present?"}
CheckStart --> |Yes| EmitStart["Emit start program marker"]
CheckStart --> |No| LoopPoints["Loop points"]
EmitStart --> LoopPoints
LoopPoints --> ForEachPoint{"For each point"}
ForEachPoint --> EmitCmd["Emit MOVEJ or MOVEL command"]
EmitCmd --> NextPoint{"More points?"}
NextPoint --> |Yes| ForEachPoint
NextPoint --> |No| CheckEnd{"endProgramFunc present?"}
CheckEnd --> |Yes| EmitEnd["Emit end program marker"]
CheckEnd --> |No| Concat["Concatenate buffer"]
EmitEnd --> Concat
Concat --> Return["Return robot program text"]
```

### Integration Patterns with External Systems
Integration patterns include:
- C ABI calls for synchronous/asynchronous pipeline execution.
- Progress callbacks to report percentage and stage descriptions.
- Protobuf wire serialization for cross-language requests/responses.
- File I/O and database adapters within Lua scripts.

```mermaid
sequenceDiagram
participant Client as "External Client"
participant CAPI as "C API"
participant Proto as "Proto Wire"
participant Runner as "Custom Pipeline Runner"
Client->>CAPI : "FromProtoBytes(wire_request)"
CAPI->>Runner : "RunCustomPipeline(config, progress_cb)"
Runner-->>Client : "ToProtoBytes(result)"
Note over Client,Runner : "Cross-language invocation without linking protobuf runtime"
```

## Dependency Analysis
The custom pipeline depends on:
- C ABI for configuration/result conversion and async execution.
- Lua environment registration for polygon operations, support, fill, path generators, and file/crypto/db adapters.
- Sample application wiring multiple scenarios and resource copying.

```mermaid
graph LR
Main["samples/Custom/main.cpp"] --> CABI["DllHsBaSlicer/custom_pipeline.h/.cpp"]
CABI --> LuaEnv["LibHsBaSlicer/Extends/lua_pipeline.hpp/.cpp"]
LuaEnv --> Fill["2D/PolygonFill.hpp"]
LuaEnv --> Types["pipelinetypes/pipeline_types.h"]
Main --> Build["samples/Custom/CMakeLists.txt"]
```

## Performance Considerations
Optimization strategies for HsBaSlicer customization:
- Parallel Processing:
  - Use ThreadPool to distribute independent tasks across worker threads.
  - Tune thread count to hardware concurrency or adjust for I/O-bound workloads.
  - Avoid submitting too many short tasks due to queue overhead.
- Memory Management:
  - Prefer MemoryPool/StaticMemoryPool for frequent small allocations.
  - Reuse pools where possible to reduce fragmentation.
  - Monitor used counts and capacity to prevent allocation failures.
- Algorithm Tuning:
  - Adjust fill spacing, angle rotation, and border counts to balance quality and speed.
  - Use convex hull simplification for large footprints when appropriate.
  - Filter support polygons by area thresholds to reduce post-processing cost.

Best practices:
- Batch operations where possible to minimize synchronization overhead.
- Keep Lua scripts efficient; avoid excessive per-layer computation in Lua when C++ alternatives exist.
- Profile critical loops and consider moving heavy computations to C++.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Custom pipeline failure:
  - Check Lua error messages returned in result.error_message.
  - Validate that pipeline_lua_script or pipeline_lua_source is set correctly.
  - Ensure progress callbacks are invoked to track stage completion.
- Resource cleanup:
  - Always free custom pipeline results using HsBaFreeCustomPipelineResult.
  - Release strings allocated by FromProtoBytes using HsBaFreeCustomConfigStrings.
- Protobuf wire compatibility:
  - Ensure field numbers and wire types match proto definitions.
  - Avoid linking protobuf runtime in the same process as DllHsBaSlicer to prevent duplicate registration errors.

## Conclusion
HsBaSlicer’s custom pipeline enables full workflow control via Lua while leveraging robust C++ infrastructure. By combining flexible scripting with performance-oriented C++ components, users can implement domain-specific slicing strategies, optimize throughput and memory usage, and integrate seamlessly with external systems. The provided samples demonstrate practical patterns for FDM, SLA, SLS, SLM, LOM, 3DP, and WAAM workflows, along with advanced techniques for parallelism, memory management, and cross-language communication.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Highlights
- Custom Pipeline C ABI:
  - HsBaCreateDefaultCustomConfig
  - HsBaRunCustomPipeline
  - HsBaRunCustomPipelineAsync
  - HsBaFreeCustomPipelineResult
- Lua Pipeline Context and Output:
  - LuaPipelineContext fields: script, script_file, entry_func, config_json, output_path, model_name, model_path, progress_cb
  - LuaPipelineOutput fields: success, total_layers, output_path, result_string, error_message
- Pipeline Types:
  - HsBaCustomPipelineConfig_t fields: pipeline_lua_script, pipeline_lua_source, entry_func, config_json, model_name, model_path, output_path
  - HsBaCustomPipelineResult_t fields: success, total_layers, output_path, result_string, error_message, elapsed_seconds