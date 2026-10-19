# Lua Environment Setup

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
This document explains how HsBaSlicer initializes and configures its Lua scripting environment, integrates it with the C++ core, and exposes a rich pipeline API to Lua scripts. It focuses on:

- The fully Lua-driven custom pipeline entry points and execution context.
- The global `HsBa` table that provides model, slicing, fill, support, path, packaging, and file operations.
- The `LuaAnyObject` bridge that enables safe data exchange between Lua values and C++ variant objects.
- Global variable injection, library registration, and script lifecycle management.
- Type bridging rules, error handling, performance considerations, and debugging techniques.

## Project Structure
The Lua integration spans several modules:

- `LibHsBaSlicer/Extends`: Custom pipeline environment, context/output types, and the `HsBa` operation table.
- `utils`: Generic Lua object lifetime helpers and the `AnyObject` bridge.
- `support`: A separate Lua-based support generator used by the FDM/SLA support stages.
- `DllHsBaSlicer`: DLL initialization entry point for one-time setup.

```mermaid
graph TB
subgraph "DLL Entry"
Init["initialize()"]
end
subgraph "Custom Pipeline"
LPH["lua_pipeline.hpp"]
LPC["lua_pipeline.cpp"]
end
subgraph "Bridge Layer"
LAO_H["LuaAnyObject.hpp"]
LAO_C["LuaAnyObject.cpp"]
LNO["LuaNewObject.hpp"]
end
subgraph "Support Scripting"
LS_H["LuaSupport.hpp"]
LS_C["LuaSupport.cpp"]
end
Init --> LPH
LPH --> LPC
LPC --> LAO_H
LAO_H --> LAO_C
LAO_C --> LNO
LPC --> LS_H
LS_H --> LS_C
```

## Core Components
- **LuaPipelineContext**: Describes the script source (inline or file), entry function name, configuration JSON, output path, model metadata, and progress callback.
- **LuaPipelineOutput**: Captures success status, total layers, output path, result string, and error message from a Lua pipeline run.
- **HsBa table**: A global Lua table exposing all pipeline operations such as model loading, transformation, slicing, filling, support generation, G-code export, packaging, and image rendering.
- **LuaAnyObject bridge**: Provides a metatable and cast/new functions to wrap native values into `Utils::AnyObject`, invoke methods dynamically, iterate fields, and manage memory safely.
- **LuaSupport**: A dedicated Lua-based support generator that replaces built-in algorithms with user scripts.

Key responsibilities:
- Environment construction and library registration.
- Context injection and registry-backed state sharing.
- Safe type conversion and error propagation.
- Lifecycle management for Lua states and userdata.

## Architecture Overview
The Lua integration follows a layered architecture:

- **Entry layer**: `initialize()` is the DLL entry point for one-time setup.
- **Pipeline layer**: `SetupLuaPipelineEnvironment` builds a fresh Lua state, opens standard libraries, registers common types and module adapters, installs the `HsBa` table, and injects context globals.
- **Execution layer**: `RunLuaPipeline` executes an optional inline prelude, loads a script file, calls the entry function, and collects outputs.
- **Bridge layer**: `LuaAnyObject` wraps native values into `AnyObject`, exposes dynamic invocation and field iteration, and manages garbage collection via Lua userdata.
- **Support layer**: `LuaSupport` creates isolated Lua states per call, sets up polygon helpers and support APIs, and runs user scripts to generate support polygons.

```mermaid
sequenceDiagram
participant App as "Application"
participant DLL as "initialize()"
participant Env as "SetupLuaPipelineEnvironment"
participant Exec as "RunLuaPipeline"
participant Lua as "Lua State"
participant HsBa as "HsBa Table"
participant Bridge as "LuaAnyObject"
App->>DLL : Call initialize()
DLL-->>App : One-time setup complete
App->>Exec : RunLuaPipeline(ctx)
Exec->>Env : Create Lua state and register libraries
Env->>Lua : luaL_openlibs()
Env->>Lua : Register AnyObject + 2D/3D/File adapters
Env->>Lua : InstallHsBaTable()
Env->>Lua : InjectContextGlobals()
Exec->>Lua : Execute ctx.script (optional prelude)
Exec->>Lua : Load ctx.script_file
Exec->>Lua : Call ctx.entry_func()
Lua-->>Exec : Return value, setLayers(), setOutputPath()
Exec->>Bridge : Convert results via AnyObject if needed
Exec-->>App : LuaPipelineOutput
```

## Detailed Component Analysis

### Custom Pipeline Environment and Execution
The custom pipeline delegates the entire workflow to Lua. C++ constructs a sandboxed environment and exposes building blocks through `HsBa`.

- **Context and Output**:
  - `LuaPipelineContext` holds script source, file path, entry function, configuration JSON, output path, model metadata, and progress callback.
  - `LuaPipelineOutput` captures success, total layers, output path, result string, and error message.

- **Environment Construction**:
  - Opens standard libraries.
  - Installs common `AnyObject` types and 2D/3D/file adapter registrations.
  - Registers polygon operations, support generators, fill functions, path optimization, zipper, cipher, SQLite, parameter store, and optional MySQL/PostgreSQL/bit7z adapters.
  - Binds internal run state to the Lua registry so `HsBa` functions can access context and output.
  - Installs the `HsBa` table and injects globals like `pipeline_config`, `output_path`, `model_name`, `model_path`, and `pipeline_entry`.

- **Script Loading and Execution**:
  - Executes optional inline script first as a prelude.
  - Loads and executes the script file.
  - Calls the entry function; truthy return indicates success, string return is captured as `result_string`.
  - Reads `total_layers` and `output_path` from registry keys written by `setLayers` and `setOutputPath`.

```mermaid
flowchart TD
Start(["RunLuaPipeline"]) --> CreateState["Create Lua state"]
CreateState --> SetupEnv["SetupLuaPipelineEnvironment"]
SetupEnv --> OpenLibs["Open standard libraries"]
OpenLibs --> RegTypes["Register AnyObject + adapters"]
RegTypes --> InstallHsBa["Install HsBa table"]
InstallHsBa --> InjectGlobals["Inject context globals"]
InjectGlobals --> Prelude{"ctx.script empty?"}
Prelude --> |No| ExecPrelude["Execute inline prelude"]
Prelude --> |Yes| LoadFile["Load script file"]
ExecPrelude --> LoadFile
LoadFile --> CallEntry["Call entry function"]
CallEntry --> CollectOut["Collect layers/path/result"]
CollectOut --> End(["Return LuaPipelineOutput"])
```

### HsBa Table Operations
The `HsBa` table exposes operations grouped by responsibility:

- **Progress and output control**:
  - `progress(percent[, stage])`: Reports progress via the context callback.
  - `setLayers(n)` / `setOutputPath(path)`: Writes registry values read by the runner.

- **Model management**:
  - `loadModel(name, path)`, `removeModel(name)`, `modelNames()`.
  - `modelInfo(name)`: Returns bounding box, volume, and layer height metadata.
  - `translateModel(name, {x,y,z})`, `rotateModel(name, {x,y,z,w})`, `scaleModel(name, s | {x,y,z})`.

- **Slicing and coordinate conversion**:
  - `layerCount(name, layerHeight, firstLayerHeight)`, `layerZ(index0based, layerHeight, firstLayerHeight)`.
  - `slice(name, z)` (safe closed contours), `sliceUnsafe(name, z)` (normalized).
  - `toInt(polygons)`, `toDouble(intPolygons)`.

- **Fill and support**:
  - `fill(polygons[, {spacing, mode, angle, borderCount}])`.
  - `fdmSupport(layers, cfg)`, `slaSupport(layers, cfg)`.

- **Floor and path**:
  - `floor(bottomPolygons, cfg)`.
  - `spiralize(sections[, {layerHeight, startZ, zHeights}])`.
  - `toGcode(layers, cfg)`.

- **Packaging and export**:
  - `saveSlsPackage(...)`, `saveWaamPackage(...)`, `saveSlaPackage(...)`.
  - `renderImage(polygons, width, height, path)`.

These operations are registered as a C array of `luaL_Reg` and installed under the global `HsBa` table.

```mermaid
classDiagram
class HsBa_Ops {
+progress(percent, stage)
+setLayers(n)
+setOutputPath(path)
+readFile(path)
+writeFile(path, content)
+loadModel(name, path)
+modelInfo(name)
+translateModel(name, vec3)
+rotateModel(name, quat)
+scaleModel(name, scalar_or_vec3)
+removeModel(name)
+modelNames()
+layerCount(name, layerHeight, firstLayerHeight)
+layerZ(index, layerHeight, firstLayerHeight)
+slice(name, z)
+sliceUnsafe(name, z)
+toInt(polygons)
+toDouble(intPolygons)
+fill(polygons, options)
+fdmSupport(layers, cfg)
+slaSupport(layers, cfg)
+floor(bottomPolygons, cfg)
+spiralize(sections, options)
+toGcode(layers, cfg)
+saveSlsPackage(pkg)
+saveWaamPackage(pkg)
+saveSlaPackage(pkg)
+renderImage(polygons, width, height, path)
}
```

### LuaAnyObject Bridge
`LuaAnyObject` bridges C++ variant containers (`Utils::AnyObject`) with Lua values:

- **Metatable and lifecycle**:
  - Creates a metatable named `AnyObject` with `__gc` to destroy wrapped objects.
  - Exposes instance methods `invoke(method, ...)` and `foreach_field(callback)`.

- **Type adapters**:
  - Provides CRTP-based new/cast pairs for basic types: `int`, `long`, `long long`, `size_t`, `float`, `double`, `bool`, `string`, `cstring`.
  - Each adapter validates input types and throws Lua errors on invalid conversions.

- **Global API**:
  - Registers a global `AnyObject` table with `new`, `invoke`, `foreach_field`, plus `new_<type>` and `cast_<type>` helpers.

- **Dynamic invocation**:
  - Collects arguments from Lua stack, converts primitives into `AnyObject`, invokes method names, and returns either another `AnyObject` pointer or nil.

```mermaid
classDiagram
class LuaAnyObjectNewCastBase {
<<interface>>
+GetNewFuncPair() LuaFuncPair
+GetCastFuncPair() LuaFuncPair
}
class LuaAnyObjectNewCastAbstract {
+new_func() LuaFunc
+cast_func() LuaFunc
#type_name() string
}
class LuaAnyObjectNewCastImpl_T_ {
+type_name_impl() string
+new_func_impl(L) int
+cast_func_impl(L) int
}
class AnyObject {
+Invoke(method, args) AnyObject
+ForeachField(callback) void
}
LuaAnyObjectNewCastAbstract <|-- LuaAnyObjectNewCastBase
LuaAnyObjectNewCastImpl_T_ --|> LuaAnyObjectNewCastAbstract
LuaAnyObjectNewCastBase --> AnyObject : "wraps"
```

### Lua Support Generator
`LuaSupport` allows replacing built-in support generation with a Lua script:

- **Constructors**:
  - Inline script with default function name `generate_support`.
  - Inline script with custom function name.
  - Script file with custom function name.

- **Environment setup**:
  - Opens standard libraries.
  - Registers polygon operations and support module functions.
  - Pushes `current_layer`, `prev_layer`, `layer_height`, and `config` as globals.

- **Execution flow**:
  - Loads script from file or buffer.
  - Executes main chunk; optionally calls the specified function.
  - Reads result from return value or global `support_polys`.

```mermaid
sequenceDiagram
participant Caller as "C++ Support Stage"
participant LS as "LuaSupport"
participant L as "Lua State"
participant Script as "User Script"
Caller->>LS : Generate(current_layer, prev_layer, layer_height, config)
LS->>L : MakeUniqueLuaState()
LS->>L : SetupLuaEnvironment()
LS->>L : Register external 2D+3D functions
LS->>L : Load script (file or buffer)
LS->>L : lua_pcall(main chunk)
alt Function name provided
LS->>L : Get global function
LS->>L : lua_pcall(function)
end
LS->>L : Read result (return or support_polys)
LS-->>Caller : PolygonsD
```

### DLL Initialization
The DLL exposes a C entry point `initialize()` intended for one-time runtime setup and registration. In the current codebase, the implementation body is minimal, but the header documents its purpose clearly.

## Dependency Analysis
The following diagram shows key dependencies among Lua integration components:

```mermaid
graph LR
Initialize["initialize.cpp"] --> LuaPipelineAPI["lua_pipeline.hpp/.cpp"]
LuaPipelineAPI --> LuaAnyObject["LuaAnyObject.hpp/.cpp"]
LuaAnyObject --> LuaNewObject["LuaNewObject.hpp"]
LuaPipelineAPI --> LuaSupport["LuaSupport.hpp/.cpp"]
LuaPipelineAPI --> Adapters["2D/3D/File LuaAdapters"]
```

## Performance Considerations
- **Avoid excessive cross-boundary conversions**: Prefer passing large polygon arrays as tables once per operation rather than converting element-by-element.
- **Reuse Lua states when possible**: For batch processing, reuse a single Lua state instead of creating many short-lived states.
- **Minimize string allocations**: Use binary reads/writes and avoid unnecessary string copies in `HsBa.readFile`/`writeFile`.
- **Use typed adapters carefully**: Each `AnyObject` conversion incurs overhead; prefer direct typed functions where available.
- **Profile heavy loops**: If scripts perform many small operations, consider batching them in C++ and exposing higher-level APIs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:

- **Lua state creation fails**:
  - Check memory availability and ensure `MakeUniqueLuaState()` succeeds.
  - Verify no prior Lua state corruption exists.

- **Script load errors**:
  - Inspect `error_message` in `LuaPipelineOutput`.
  - Validate script syntax using a standalone Lua interpreter.

- **Runtime errors in scripts**:
  - Review `lua_pcall` error messages and check argument types passed to `HsBa` functions.
  - Ensure required globals (`pipeline_config`, `output_path`, etc.) are present.

- **Invalid AnyObject conversions**:
  - Confirm that the Lua value matches the expected type before casting.
  - Use `cast_<type>` functions and handle exceptions gracefully.

- **Missing entry function**:
  - Verify `entry_func` exists in the loaded script.
  - Check that the script defines the function at global scope.

- **File I/O failures**:
  - Ensure paths are valid and accessible.
  - Handle `nil` returns from `HsBa.readFile` and write errors from `HsBa.writeFile`.

## Conclusion
HsBaSlicer’s Lua environment is designed around a clear separation of concerns:

- The custom pipeline constructs a rich, sandboxed Lua environment and exposes a comprehensive `HsBa` API.
- The `LuaAnyObject` bridge provides safe, typed interop between Lua and C++ variant objects.
- The support generator offers flexible replacement of built-in algorithms with user scripts.
- Error handling, memory management, and lifecycle control are centralized to ensure stability and debuggability.

For advanced usage, extend the environment by registering additional libraries, define custom `AnyObject` adapters, and leverage the progress callback for real-time feedback during long-running pipelines.

[No sources needed since this section summarizes without analyzing specific files]