# Custom Pipeline Development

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
This document explains how to create custom slicing pipelines in HsBaSlicer using Lua scripting. It covers the complete workflow from pipeline entry points through stage implementation, parameter passing via `pipeline_config`, output management through `output_path`, and all available pipeline stages: Preprocess, Slice, Fill, Support, Floor, and Export. It also provides concrete examples for FDM, SLA, SLS, LOM, TDP, and WAAM pipelines, guidance on error handling, progress reporting with `HsBa.progress()`, and best practices for organizing reusable pipelines.

The custom pipeline is distinct from built-in stage hooks: a custom pipeline defines the entire stage order in Lua, while built-in stage hooks only replace one algorithm inside a fixed C++ pipeline.

## Project Structure
Custom pipeline development spans three main areas:

- **C ABI and driver**: The DllHsBaSlicer layer exposes synchronous and asynchronous APIs that construct a Lua environment and call the user’s entry function.
- **Lua runtime and API**: LibHsBaSlicer builds the `HsBa` operation table, injects context globals, and wires model loading, slicing, support, fill, floor, path generation, packaging, and export helpers.
- **User scripts**: Samples under `samples/Custom/scripts/` demonstrate full custom pipelines; samples under `samples/FDM/scripts/` and `samples/SLA/scripts/` show built-in stage hook conventions.

```mermaid
graph TB
Caller["Application or sample code"] --> CApi["Custom pipeline C API<br/>HsBaRunCustomPipeline / Async"]
CApi --> Driver["Custom pipeline driver<br/>Build config + coroutine run"]
Driver --> Runtime["Lua pipeline runtime<br/>SetupLuaPipelineEnvironment + RunLuaPipeline"]
Runtime --> Script["User Lua script<br/>run_pipeline()"]
Script --> HsBa["HsBa operation table<br/>model/slice/fill/support/floor/path/export"]
HsbaShared["Shared libraries<br/>PolygonOperations / Support / PolygonFill / PathOptimize / Zipper / Cipher / ParamStore"] --> Script
```

## Core Components
The core components for custom pipeline development are:

| Component | Responsibility | Key file(s) |
|---|---|---|
| Custom pipeline configuration | Defines script source, entry function, JSON config, model metadata, and default output path | `pipeline_types.h:676-704` |
| Custom pipeline C API | Provides default config creation, synchronous/asynchronous execution, and result cleanup | `custom_pipeline.h:17-62`, `custom_pipeline.cpp:171-212` |
| Lua pipeline runtime | Creates Lua state, installs shared libraries, injects globals, executes prelude/script, calls entry function | `lua_pipeline.hpp:19-83`, `lua_pipeline.cpp:903-1043` |
| HsBa operation table | Exposes model, slice, fill, support, floor, path, packaging, and IO functions to Lua scripts | `lua_pipeline.cpp:224-860` |
| User pipeline scripts | Implement `run_pipeline()` and optionally use packaging/export helpers | `my_fdm_pipeline.lua`, `my_sla_pipeline.lua`, `my_sls_pipeline.lua`, `my_lom_pipeline.lua`, `my_tdp_pipeline.lua`, `my_waam_pipeline.lua` |

## Architecture Overview
The custom pipeline architecture separates orchestration from implementation:

- The caller sets up `HsBaCustomPipelineConfig_t`.
- The C API converts it into an internal configuration and starts a coroutine-based async run.
- The Lua runtime creates a fresh Lua state, registers shared libraries, installs the `HsBa` table, injects context globals, runs optional inline prelude, loads the script file, and calls the entry function.
- The Lua script controls the workflow by calling `HsBa` operations and reporting progress and outputs.

```mermaid
sequenceDiagram
participant App as "Caller"
participant CApi as "HsBaRunCustomPipeline"
participant Driver as "RunCustomPipelineAsync"
participant Runtime as "RunLuaPipeline"
participant Lua as "Lua State"
participant Script as "run_pipeline()"
App->>CApi : "Create config + call sync/async API"
CApi->>Driver : "BuildInternalConfig + start coroutine"
Driver->>Runtime : "Construct LuaPipelineContext"
Runtime->>Lua : "SetupLuaPipelineEnvironment"
Runtime->>Lua : "Execute prelude (optional)"
Runtime->>Lua : "Load and execute script file"
Runtime->>Script : "Call entry function"
Script-->>Runtime : "Return truthy/falsey + optional string"
Runtime-->>Driver : "LuaPipelineOutput"
Driver-->>CApi : "Convert to C result"
CApi-->>App : "Success, layers, output_path, result_string, error_message"
```

## Detailed Component Analysis

### Custom Pipeline Entry Point and Control Flow
The entry point is a Lua function whose name defaults to `run_pipeline` but can be overridden via `entry_func` in the configuration. The C++ side validates that either `pipeline_lua_script` or `pipeline_lua_source` is provided, then constructs a `LuaPipelineContext` and calls `RunLuaPipeline`.

Key behaviors:
- If both script source and script file are empty, the driver returns an error message.
- The entry function may return a non-empty string for success, `true` for success without payload, or `false`/`nil`/error for failure.
- Progress callbacks from Lua are forwarded to the C callback.
- `setLayers` and `setOutputPath` update registry values that are later copied into the result.

```mermaid
flowchart TD
Start(["Start custom pipeline"]) --> Validate["Validate pipeline_lua_script or pipeline_lua_source"]
Validate --> |Missing| Error["Set error_message and elapsed time"]
Validate --> BuildCtx["Build LuaPipelineContext"]
BuildCtx --> SetupEnv["SetupLuaPipelineEnvironment"]
SetupEnv --> Prelude{"Inline prelude?"}
Prelude --> |Yes| RunPrelude["RunLuaSource(prelude)"]
Prelude --> |No| LoadFile["Load script file"]
RunPrelude --> LoadFile
LoadFile --> CallEntry["Call entry function"]
CallEntry --> ResultCheck{"Truthy return?"}
ResultCheck --> |No| Fail["Mark failure + error_message"]
ResultCheck --> |Yes| Collect["Collect total_layers and output_path"]
Collect --> Return(["Return LuaPipelineOutput"])
Fail --> Return
```

### Parameter Passing via pipeline_config JSON
The configuration object passed to the custom pipeline has these fields:

| Field | Type | Meaning |
|---|---|---|
| `pipeline_lua_script` | string | Path to the Lua script file |
| `pipeline_lua_source` | string | Inline Lua executed before the script file |
| `entry_func` | string | Name of the Lua entry function; defaults to `run_pipeline` |
| `config_json` | string | Free-form JSON exposed to Lua as `pipeline_config` |
| `model_name` | string | Optional model name exposed as `model_name` |
| `model_path` | string | Optional model file path exposed as `model_path` |
| `output_path` | string | Default output path exposed as `output_path` |

Inside Lua, these become global variables:

| Global | Type | Source |
|---|---|---|
| `pipeline_config` | string | `config_json` |
| `output_path` | string | `output_path` |
| `model_name` | string | `model_name` |
| `model_path` | string | `model_path` |
| `pipeline_entry` | string | `entry_func` |

### Output Management through output_path
The script can change the final output path by calling `HsBa.setOutputPath(path)`. The value is stored in the registry and later copied into `LuaPipelineOutput.output_path`, which becomes `result.output_path` in the C result.

Recommended pattern:
- Use `output_path` as the default destination.
- Update it after writing files if the actual output differs.
- Always report progress before and after expensive steps.

### Preprocess Stage: loadModel, modelInfo, transformModel
Preprocessing in a custom pipeline is entirely scripted. The typical sequence is:

1. Resolve model name and path from `model_name`/`model_path` or `pipeline_config`.
2. Call `HsBa.loadModel(name, path)`.
3. Call `HsBa.modelInfo(name)` to read bounding box and volume.
4. Optionally translate, rotate, or scale the model.
5. Remove the model when finished.

Available operations:

| Operation | Purpose |
|---|---|
| `HsBa.loadModel(name, path)` | Load or reuse a named model |
| `HsBa.modelInfo(name)` | Read bounding box and volume |
| `HsBa.translateModel(name, {x,y,z})` | Translate model |
| `HsBa.rotateModel(name, {x,y,z,w})` | Rotate model by quaternion |
| `HsBa.scaleModel(name, scalar_or_vector)` | Scale model uniformly or per axis |
| `HsBa.removeModel(name)` | Remove model from pool |
| `HsBa.modelNames()` | List models in pool |

### Slice Stage: layerCount, layerZ, slice
The slice stage computes layer count, Z positions, and cross-section polygons.

Recommended flow:
- Compute layer count with `HsBa.layerCount(name, layerHeight, firstLayerHeight)`.
- Report total layers with `HsBa.setLayers(n)`.
- For each layer index, compute Z with `HsBa.layerZ(index, layerHeight, firstLayerHeight)`.
- Slice at absolute Z with `HsBa.slice(name, z)`.
- Use `HsBa.sliceUnsafe(name, z)` only when normalized unsafe slices are acceptable.

```mermaid
flowchart TD
StartSlice(["Start slice stage"]) --> Count["Compute layerCount"]
Count --> SetLayers["Report setLayers"]
SetLayers --> Loop{"For each layer"}
Loop --> Z["Compute layerZ"]
Z --> Slice["Call slice(name, z)"]
Slice --> Store["Store outlines and Z heights"]
Store --> Loop
Loop --> |Done| NextStage(["Proceed to fill/support/export"])
```

### Fill Stage: generate_fill and HsBa.fill
There are two ways to implement filling:

1. **Built-in stage hook**: Define `generate_fill(current_layer)` in a separate script loaded by a built-in pipeline.
2. **Custom pipeline**: Call `HsBa.fill(polygons, cfg)` directly inside `run_pipeline()`.

Built-in hook contract:
- Function name: `generate_fill`.
- Input: current-layer polygons already excluding wall/perimeter regions.
- No globals injected; use script-level defaults.
- Available libraries: `PolygonOperations`, `PolygonFill`, `PathOptimize`.

Custom pipeline contract:
- Call `HsBa.fill(polygons, cfg)` where `cfg` supports `spacing`, `mode`, `angle`, and `borderCount`.
- When `borderCount > 0`, borders and fill are combined.

### Support Stage: generate_support and HsBa.fdmSupport / HsBa.slaSupport
Support can be implemented as a built-in stage hook or inside a custom pipeline.

Built-in hook contract:
- Function name: `generate_support`.
- Globals: `current_layer`, `prev_layer`, `layer_height`, `config`.
- Returns support cross-section polygons.
- Can use `Support.detect_overhang`, generator constructors, and `Support.generate`.

Custom pipeline contract:
- Use `HsBa.fdmSupport(layers, cfg)` or `HsBa.slaSupport(layers, cfg)`.
- Common `cfg` fields include overhang angle, layer height, gap, diameter, density, pattern, tree parameters, and honeycomb cell size.

```mermaid
flowchart TD
StartSupport(["Start support stage"]) --> Detect["Detect overhang regions"]
Detect --> HasOverhang{"Overhang regions exist?"}
HasOverhang --> |No| Empty["Return empty support"]
HasOverhang --> |Yes| Choose["Choose generator or use HsBa.fdmSupport/slaSupport"]
Choose --> Generate["Generate support polygons"]
Generate --> PostProcess["Optional polygon refinement"]
PostProcess --> Return(["Return support layers"])
Empty --> Return
```

### Floor Stage: generate_floor and HsBa.floor
Floor generation is primarily relevant for SLA-style processes.

Built-in hook contract:
- Function name: `generate_floor`.
- Input: bottom-layer polygons and floor configuration.
- Uses `PolygonOperations` and `PolygonFill`.

Custom pipeline contract:
- Call `HsBa.floor(bottomPolygons, cfg)`.
- Supported `cfg` fields include raft offset, border width, fill spacing, fill angle, border count, convex hull usage, and concave hull points.

### Export Functions and Packaging
Export behavior depends on the process. Custom pipelines commonly use packaging helpers:

| Helper | Purpose | Required fields |
|---|---|---|
| `HsBa.saveSlsPackage(tbl)` | Package SLS export | `outlines`, `zHeights`, `config`, `output`, `script`; optional `func` |
| `HsBa.saveWaamPackage(tbl)` | Package WAAM robot program | `outlines`, `zHeights`, optional `weld`, `robotType`, `beadWidth`, `config`, `output`, optional `script`, optional `func` |
| `HsBa.saveSlaPackage(tbl)` | Package SLA images | `outlines`, optional `supports`, optional `floor`, `config`, `output`, optional image dimensions and extension |
| `HsBa.renderImage(polygons, width, height, path)` | Render polygons to image | `polygons`, `width`, `height`, `path` |

Export-stage built-in hooks inject `config`, `images`, and `output_path`, and agree on function names such as `export_sls` or `export_waam`. They must return `{ success = true/false, export_path = "..." }`.

### Concrete Custom Pipeline Examples

#### FDM Custom Pipeline
An FDM custom pipeline typically:
- Loads the model.
- Computes layers.
- Slices outlines.
- Generates fills.
- Builds G-code layer data.
- Writes G-code and reports output path.

Reference example:
- `my_fdm_pipeline.lua`

Key APIs used:
- `HsBa.loadModel`, `HsBa.modelInfo`, `HsBa.layerCount`, `HsBa.layerZ`, `HsBa.slice`.
- `HsBa.fill`.
- `HsBa.toGcode`.
- `HsBa.writeFile`, `HsBa.setOutputPath`.

#### SLA Custom Pipeline
An SLA custom pipeline typically:
- Loads the model.
- Computes layers.
- Slices outlines.
- Generates supports.
- Generates floor/raft.
- Packages SLA images.

Reference example:
- `my_sla_pipeline.lua`

Key APIs used:
- `HsBa.slaSupport`.
- `HsBa.floor`.
- `HsBa.saveSlaPackage`.

#### SLS Custom Pipeline
SLS uses powder bed support and delegates output format to a Lua export script. A custom pipeline typically:
- Loads the model.
- Computes layers.
- Slices outlines.
- Calls `HsBa.saveSlsPackage` with outlines, Z heights, configuration JSON, output zip, and export script.

Reference example:
- `my_sls_pipeline.lua`
- `my_sls_export.lua`

#### LOM Custom Pipeline
LOM laminated manufacturing uses sheet bonding and cutting. A custom pipeline typically:
- Loads the model.
- Computes layers.
- Slices outlines.
- Packages or exports according to the LOM export script.

Reference example:
- `my_lom_pipeline.lua`

#### TDP Custom Pipeline
TDP binder jetting combines powder bed deposition with binder curing. A custom pipeline typically:
- Loads the model.
- Computes layers.
- Slices outlines.
- Packages or exports according to the TDP export script.

Reference example:
- `my_tdp_pipeline.lua`

#### WAAM Custom Pipeline
WAAM generates robot language programs rather than layer ZIPs. A custom pipeline typically:
- Loads the model.
- Computes layers.
- Slices outlines.
- Calls `HsBa.saveWaamPackage` with outlines, Z heights, welding parameters, robot type, bead width, configuration JSON, and output path.

Reference example:
- `my_waam_pipeline.lua`

## Dependency Analysis
The custom pipeline depends on several layers:

```mermaid
graph LR
Types["pipeline_types.h<br/>HsBaCustomPipelineConfig_t / Result_t"] --> Dll["custom_pipeline.cpp/.h<br/>C ABI"]
Dll --> Runtime["lua_pipeline.cpp/.hpp<br/>Lua runtime"]
Runtime --> Api["HsBa table<br/>model/slice/fill/support/floor/path/export"]
Runtime --> Shared["Shared libraries<br/>PolygonOperations / Support / PolygonFill / PathOptimize / Zipper / Cipher / ParamStore"]
Runtime --> Scripts["User scripts<br/>samples/Custom/scripts/*.lua"]
```

## Performance Considerations
- Prefer computing layer counts once and reusing them.
- Avoid repeated model loading; reuse named models via `HsBa.loadModel`.
- Use integerized polygons for boolean and fill operations, then convert back to floating-point polygons when needed.
- Batch writes and packaging operations instead of writing many small files.
- Report progress incrementally so callers can cancel or throttle long-running pipelines.
- Keep custom fill and support algorithms efficient; large polygon sets can dominate runtime.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:

| Symptom | Likely cause | Resolution |
|---|---|---|
| Custom pipeline fails immediately | Missing `pipeline_lua_script` and `pipeline_lua_source` | Provide at least one script source. |
| Entry function not found | Wrong `entry_func` or missing function in script | Ensure the script defines the configured entry function. |
| Model load fails | Invalid model name or path | Check `model_name`/`model_path` and file accessibility. |
| Slice returns no polygons | Invalid layer height or model bounds | Verify positive layer height and valid model geometry. |
| G-code generation fails | Missing or malformed layer data | Ensure each layer has outlines, fills, supports, and `zHeight`. |
| Export package is empty or wrong | Export script returns wrong structure | Return `{ success = true/false, export_path = "..." }`. |
| Progress never updates | Script does not call `HsBa.progress` | Call `HsBa.progress(percent, stage)` at major steps. |
| Output path not reported | Script does not call `HsBa.setOutputPath` | Call `HsBa.setOutputPath(actual_output_path)` after writing. |

Error handling rules:
- Lua errors during script execution are captured and returned as `error_message`.
- Failure is indicated by a falsy return from the entry function or by a caught runtime error.
- File write failures raise Lua errors; wrap risky operations in error checks when possible.

## Conclusion
Custom pipelines in HsBaSlicer give you full control over the slicing workflow through Lua. You define the entry function, pass parameters via `pipeline_config`, manage outputs through `output_path`, and use the `HsBa` operation table for preprocessing, slicing, filling, support, floor, path generation, and export packaging. Built-in stage hooks remain useful for replacing specific algorithms without rewriting the whole pipeline. Following the patterns shown here will help you build robust, reusable, and process-specific pipelines for FDM, SLA, SLS, LOM, TDP, and WAAM.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Best Practices for Pipeline Organization and Reusability
- Separate machine parameters from model parameters by putting machine settings in `pipeline_lua_source` and model paths in `pipeline_lua_script`.
- Parse `pipeline_config` once and cache derived values.
- Use consistent naming for models and outputs.
- Wrap expensive loops with progress updates.
- Centralize common logic in helper modules loaded by multiple pipelines.
- Validate inputs early and fail fast with clear error messages.
- Test each stage independently before combining them into a full pipeline.

[No sources needed since this section provides general guidance]