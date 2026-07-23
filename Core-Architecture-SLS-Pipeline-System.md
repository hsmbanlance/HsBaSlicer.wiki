# SLS Pipeline System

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
This document explains the SLS (Selective Laser Sintering) pipeline system within HsBaSlicer. The SLS pipeline is a powder-bed process that requires no floor or support structures; instead, it slices the model into layers and delegates output packaging to a Lua export script. The system provides:
- A C API for synchronous and asynchronous execution with progress callbacks
- A C++20 module wrapper exposing a modern class-based API
- Core slicing and export utilities
- Sample usage and a sample Lua export script

The design emphasizes modularity, clear separation between core algorithms and user-facing APIs, and extensibility via Lua scripts for custom export logic.

## Project Structure
Key directories and files involved in the SLS pipeline:
- ModuleHsBaSlicer: C++20 module wrapper providing a class-based API
- DllHsBaSlicer: C API entry points for SLS pipeline (sync/async)
- LibHsBaSlicer: Core libraries including slicing, path generation, and SLS export
- pipelinetypes: C-compatible configuration/result types
- samples/SLS: Example application and Lua export script

```mermaid
graph TB
subgraph "C++20 Module"
M["Module hsba.slicer<br/>Class-based API"]
end
subgraph "C API"
CAPI["DllHsBaSlicer<br/>sls_pipeline.h/.cpp"]
end
subgraph "Core Library"
PRE["Preprocess<br/>model_preprocess.hpp"]
SLI["Slice<br/>mesh_slice.hpp"]
EXP["Export<br/>sls_export.hpp/.cpp"]
PATH["Path Gen (FDM)<br/>path_generator.hpp/.cpp"]
FLOOR["Floor (SLA)<br/>sla_floor.hpp/.cpp"]
end
subgraph "Types"
TYPES["pipeline_types.h"]
end
subgraph "Samples"
APP["samples/SLS/main.cpp"]
LUA["scripts/my_sls_export.lua"]
end
M --> CAPI
CAPI --> PRE
CAPI --> SLI
CAPI --> EXP
M --> PRE
M --> SLI
M --> EXP
M --> PATH
M --> FLOOR
CAPI --> TYPES
M --> TYPES
APP --> CAPI
EXP --> LUA
```

## Core Components
- C++20 Module Wrapper (ModuleHsBaSlicer): Provides a modern RAII Model class and pipeline classes (FdmPipeline, SlaPipeline, SlsPipeline). It re-exports convenient type aliases and default config factories while forwarding calls to LibHsBaSlicer free functions.
- C API (DllHsBaSlicer): Exposes C-compatible functions for creating configs, running pipelines synchronously/asynchronously, and freeing results. Internally uses coroutines for async execution and progress callbacks.
- Core Libraries (LibHsBaSlicer):
  - Preprocess: Model loading, transforms, info retrieval
  - Slice: Safe and unsafe slicing, normalization helpers
  - Path Generation (FDM): G-code path generation from layer data
  - Floor (SLA): Floor/raft generation and image rendering
  - SLS Export: Serialization of layer outlines and configuration JSON, and invocation of Lua export script
- Types (pipelinetypes): C-compatible structs and enums for FDM/SLA/SLS configurations and results, plus default initializers.
- Samples: Example application demonstrating basic, custom, and async SLS runs; sample Lua export script showing zip packaging and optional database registration.

## Architecture Overview
The SLS pipeline architecture separates concerns across three layers:
- User-facing APIs: C++20 module and C API
- Core processing: Model preprocessing, slicing, and export serialization
- Extensibility: Lua-driven export for flexible packaging and database integration

```mermaid
sequenceDiagram
participant App as "Application"
participant CAPI as "C API (sls_pipeline)"
participant Core as "Core (Preprocess/Slice/Export)"
participant Lua as "Lua Export Script"
App->>CAPI : "HsBaRunSlsPipeline(config, progress_cb, user_data)"
CAPI->>Core : "LoadModel / GetModelInfo"
Core-->>CAPI : "ModelInfo"
CAPI->>Core : "Slice layers (UnSafeSlice + Normalize)"
Core-->>CAPI : "Layer outlines (PolygonsD)"
CAPI->>Core : "Build SlsPackage + config JSON"
CAPI->>Core : "SaveSlsPackageLua(pkg, output_path, lua_script, func)"
Core->>Lua : "Execute export function"
Lua-->>Core : "Success/failure"
Core-->>CAPI : "Result status"
CAPI-->>App : "HsBaSlsPipelineResult_t"
```

## Detailed Component Analysis

### C++20 Module Wrapper (ModuleHsBaSlicer)
The module exposes a clean, exception-based API:
- Model: RAII wrapper around model lifecycle (load, transform, slice)
- SlsPipeline: High-level run() method orchestrating slicing and Lua export
- Type aliases and default config factories for convenience

```mermaid
classDiagram
class Model {
+Model(name, file)
+~Model()
+info() ModelInfo
+translate(t) void
+rotate(r) void
+scale(s) void
+slice(height) Polygons
+sliceD(height) PolygonsD
+raw() IModel&
+name() string&
}
class SlsPipeline {
+SlsPipeline(cfg)
+run(model) bool
}
class SlsPackage {
+layer_outlines : vector<PolygonsD>
+layer_z_heights : vector<float>
+config_json : string
}
Model --> IModel : "owns"
SlsPipeline --> SlsPackage : "builds"
```

### C API (DllHsBaSlicer)
Provides:
- Default config creation
- Synchronous and asynchronous pipeline execution
- Progress callbacks and result cleanup

```mermaid
sequenceDiagram
participant Client as "Client"
participant API as "HsBaRunSlsPipeline"
participant Task as "RunSlsPipelineAsync"
participant Export as "SaveSlsPackageLua"
Client->>API : "Call with config + progress callback"
API->>Task : "Build internal config + start coroutine"
Task->>Task : "Load model, compute layers"
Task->>Export : "Serialize package + call Lua"
Export-->>Task : "Return success/failure"
Task-->>API : "Internal result"
API-->>Client : "C result struct"
```

### Core Processing (Preprocess, Slice, Export)
- Preprocess: Load models, retrieve bounding box/volume, apply transforms
- Slice: Generate safe or unsafe polygons; normalize unsafe polygons to double precision
- Export: Serialize layer outlines and configuration JSON; invoke Lua export script

```mermaid
flowchart TD
Start(["Start"]) --> Load["Load Model / Get Info"]
Load --> ComputeLayers["Compute total layers"]
ComputeLayers --> SliceLoop{"For each layer"}
SliceLoop --> |Yes| Slice["Slice at Z height"]
Slice --> Normalize["Normalize unsafe polygons"]
Normalize --> Collect["Collect outlines + z heights"]
Collect --> SliceLoop
SliceLoop --> |No| BuildPkg["Build SlsPackage + config JSON"]
BuildPkg --> ExportLua["SaveSlsPackageLua(pkg, output, script, func)"]
ExportLua --> End(["End"])
```

### Supporting Components (FDM Path Generation and SLA Floor)
Although not used by SLS directly, these components are part of the same library surface exposed by the module:
- FDM Path Generation: Converts layer outlines/fills/supports into G-code paths
- SLA Floor: Generates raft/border/fill and renders images for SLA packages

```mermaid
classDiagram
class LayerPathData {
+outlines : PolygonsD
+fills : PolygonsD
+supports : PolygonsD
+z_height : float
}
class FdmPathConfig {
+layer_height : float
+line_width : float
+print_speed : float
+travel_speed : float
+extrusion_multiplier : float
+units : GCodeUnits
}
class PointsPath {
+push_back(pt) void
+ToString() string
+Save(path) void
}
class SlaFloorConfig {
+raft_offset : double
+border_width : double
+fill_spacing : double
+fill_angle_deg : double
+border_count : int
+use_convex_hull : bool
+concave_hull_points : int
}
FdmPathConfig --> LayerPathData : "consumes"
LayerPathData --> PointsPath : "produces"
SlaFloorConfig --> PointsPath : "not used by SLS"
```

### Configuration and Results (C-Compatible Types)
Defines C-compatible structs and enums for all pipelines, including SLS:
- HsBaSlsPipelineConfig_t: Model, slice, laser, Lua export, and output fields
- HsBaSlsPipelineResult_t: Success flag, total layers, export path, error message, elapsed time
- Default initializer: HsBaSlsConfigDefault()

### Sample Usage and Lua Export
- main.cpp demonstrates basic, custom parameter, and async SLS pipeline usage
- my_sls_export.lua shows how to create a zip archive with config and per-layer JSON, and optionally register records in SQLite

## Dependency Analysis
High-level dependencies among components:
- ModuleHsBaSlicer depends on LibHsBaSlicer headers and types
- DllHsBaSlicer depends on LibHsBaSlicer core and coroutine utilities
- SLS export depends on ImagesPath and LuaAdapter for packaging and scripting
- Samples depend on DllHsBaSlicer C API

```mermaid
graph LR
MOD["ModuleHsBaSlicer"] --> LIB["LibHsBaSlicer"]
DLL["DllHsBaSlicer"] --> LIB
SAMPLES["samples/SLS"] --> DLL
EXPORT["sls_export.*"] --> LUA["LuaAdapter + ImagesPath"]
CORE["Preprocess/Slice"] --> LIB
```

## Performance Considerations
- Asynchronous execution: The C API uses coroutines to avoid blocking the caller during long-running operations.
- Memory management: Use provided free functions for C results to prevent leaks.
- Polygon normalization: Normalizing unsafe polygons ensures downstream stability but adds overhead; consider batch processing if needed.
- Image rendering (SLA): Rendering large images can be expensive; adjust width/height appropriately.
- Lua script performance: Keep export scripts efficient; avoid heavy computations inside Lua when possible.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing Lua export script: SLS requires export_lua_script; ensure the path is valid and accessible.
- Invalid model path or unsupported format: Verify model_name and model_path; check supported formats.
- Zero or negative model height: Ensure the model has non-zero volume and correct orientation.
- Lua script errors: Check function name and global variables (config, images, output_path); review registered libraries availability.
- Result memory not freed: Always call the free function for C results after use.

## Conclusion
The SLS pipeline system offers a robust, extensible framework for powder-bed additive manufacturing workflows. By separating core slicing/export logic from user-facing APIs and leveraging Lua for customization, it balances flexibility with ease of use. The C++20 module wrapper provides a modern interface for C++ consumers, while the C API supports broader integrations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary
- C API:
  - HsBaCreateDefaultSlsConfig(): Create default SLS config
  - HsBaRunSlsPipeline(): Run synchronously with progress callback
  - HsBaRunSlsPipelineAsync(): Run asynchronously with completion callback
  - HsBaFreeSlsPipelineResult(): Free result memory
- C++20 Module:
  - SlsPipeline::run(const Model&): Execute full SLS pipeline
  - Model: RAII model handle with transformations and slicing
- Core Functions:
  - SaveSlsPackageLua(): Serialize package and invoke Lua export script