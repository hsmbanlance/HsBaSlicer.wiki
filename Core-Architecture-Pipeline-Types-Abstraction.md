# Pipeline Types Abstraction

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document explains the pipeline types abstraction used across HsBaSlicer and how it is exposed through a modern C++20 module wrapper. The design provides:
- A stable, C-compatible set of configuration and result structures for FDM, SLA, and SLS pipelines.
- A high-level C++ API that wraps LibHsBaSlicer free functions with RAII classes, exceptions, and ergonomic methods.
- Clear separation between portable type definitions (no DLL dependency) and implementation details behind a shared/static library boundary.

The goal is to make it easy to configure and run slicing pipelines while keeping extension points (Lua scripts) available for customization.

## Project Structure
At the heart of the abstraction are:
- Standalone C-compatible types for all pipeline configurations and results.
- A C++20 module that exports class-based APIs over these types and delegates to LibHsBaSlicer.
- LibHsBaSlicer providing the actual algorithms for slicing, support generation, fill, path generation, floor/raft, and export.

```mermaid
graph TB
subgraph "Types"
PT["pipelinetypes/pipeline_types.h"]
end
subgraph "Module Wrapper"
MIF["ModuleHsBaSlicer/hsba_slicer.cppm"]
MAN["ModuleHsBaSlicer/module_anchor.cpp"]
end
subgraph "Core Library"
LEXP["LibHsBaSlicer/export.h"]
CMK["LibHsBaSlicer/CMakeLists.txt"]
SLICE["Slice/mesh_slice.hpp"]
SUPPORT["Support/fdm_support.hpp"]
FILL["Fill/polygon_fill.hpp"]
PATH["Path/path_generator.hpp"]
FLOOR["Floor/sla_floor.hpp"]
SLS["Path/sls_export.hpp"]
IMODEL["base/IModel.hpp"]
end
PT --> MIF
MIF --> LEXP
MIF --> SLICE
MIF --> SUPPORT
MIF --> FILL
MIF --> PATH
MIF --> FLOOR
MIF --> SLS
SLICE --> IMODEL
CMK -. build config .-> LEXP
```

## Core Components
- C-compatible pipeline types:
  - Enums and structs for FDM, SLA, and SLS configuration and results.
  - Inline default initializers for each pipeline config.
- C++20 module wrapper:
  - Exception-based error handling.
  - RAII Model handle.
  - Pipeline classes: FdmPipeline, SlaPipeline, SlsPipeline.
  - Lua customization helpers.
  - Utility conversions between integer and double polygon types.

Key responsibilities:
- Types layer: Portable, no DLL dependency; safe for cross-module usage.
- Module layer: Idiomatic C++ API, encapsulates complexity, forwards to LibHsBaSlicer.
- Library layer: Algorithms and I/O, optionally exported via shared library on Windows.

## Architecture Overview
The architecture separates concerns into three layers:
- Types: Stable ABI-friendly definitions.
- Module: High-level C++ API using RAII and exceptions.
- Library: Implementation of slicing, support, fill, path, floor, and export.

```mermaid
classDiagram
class Model {
+Model(name, file)
+~Model()
+info()
+translate(t)
+rotate(r)
+scale(s)
+slice(h)
+sliceD(h)
+raw()
+name()
}
class FdmPipeline {
+FdmPipeline(cfg)
+run(model)
+sliceAll(model)
+generateSupports(layers)
+fill(contour)
+generatePath(data)
}
class SlaPipeline {
+SlaPipeline(cfg)
+run(model, output_zip)
+generateFloor(bottom_layer)
+renderLayer(polys, w, h, out_path)
+savePackage(pkg, output_zip)
}
class SlsPipeline {
+SlsPipeline(cfg)
+run(model)
}
class SupportConfig
class FdmSupportConfig
class SlaSupportConfig
class FdmPathConfig
class LayerPathData
class SlaFloorConfig
class SlaPackage
class SlsPackage
FdmPipeline --> SupportConfig : "uses"
FdmPipeline --> FdmSupportConfig : "maps cfg"
FdmPipeline --> FdmPathConfig : "maps cfg"
FdmPipeline --> LayerPathData : "produces"
SlaPipeline --> SlaSupportConfig : "maps cfg"
SlaPipeline --> SlaFloorConfig : "maps cfg"
SlaPipeline --> SlaPackage : "builds"
SlsPipeline --> SlsPackage : "builds"
Model --> IModel : "wraps"
```

## Detailed Component Analysis

### C-Compatible Pipeline Types
- FDM:
  - Configuration includes model info, slice settings, fill options, support parameters, path/printing parameters, Lua hooks, and output path.
  - Result contains success flag, total layers, G-code content, error message, and elapsed time.
- SLA:
  - Configuration covers exposure, lift/retract, floor/raft, support, Lua hooks, image format/size, and output zip path.
  - Result contains success flag, total layers, export path, error message, and elapsed time.
- SLS:
  - Configuration includes slice settings, laser/hatch parameters, required Lua export script, and optional output path.
  - Result contains success flag, total layers, export path, error message, and elapsed time.
- Default initializers:
  - Inline functions provide sensible defaults for each pipeline config without requiring dynamic linking.

```mermaid
flowchart TD
Start(["Configure"]) --> InitCfg["Initialize config with defaults"]
InitCfg --> SetFields["Set model, slice, process-specific fields"]
SetFields --> Run["Run pipeline"]
Run --> Success{"Success?"}
Success --> |Yes| Output["Return result (G-code or export path)"]
Success --> |No| Error["Return error message"]
```

### C++20 Module Wrapper: hsba.slicer
- Exception base:
  - SlicerError extends runtime_error for uniform error propagation.
- Type aliases:
  - Re-exports Clipper2 types and pipeline_types enums/structs for convenience.
- Model:
  - RAII wrapper around model pool operations; exposes transforms, slicing, and raw access.
- FdmPipeline:
  - Full run orchestrates slicing, support, fill, and path generation.
  - Step methods allow partial execution and inspection.
- SlaPipeline:
  - Full run orchestrates slicing, support, floor/raft, rendering, and packaging.
  - Helpers for floor generation, rendering, and saving packages.
- SlsPipeline:
  - Requires Lua export script; slices and builds package for Lua-driven export.
- Lua helpers:
  - Convenience wrappers for custom fill, floor, and support via Lua.
- Utilities:
  - Conversion between integer and double polygon types.

```mermaid
sequenceDiagram
participant App as "Application"
participant Mod as "Model"
participant Fdmp as "FdmPipeline"
participant Slice as "Slice"
participant Sup as "Support"
participant Fill as "Fill"
participant Path as "PathGenerator"
App->>Mod : Load(name, file)
App->>Fdmp : run(model)
Fdmp->>Slice : Slice(model.raw(), z)
Slice-->>Fdmp : Polygons per layer
Fdmp->>Sup : Generate supports (optional)
Sup-->>Fdmp : Supports per layer
Fdmp->>Fill : Fill contours
Fill-->>Fdmp : Fills per layer
Fdmp->>Path : GenerateGCodePath(layer_data)
Path-->>Fdmp : PointsPath
Fdmp-->>App : FdmResult(gcode, total_layers)
```

### SLA Pipeline Details
- Floor/raft generation:
  - Computes contact area, border loops, and internal fill based on bottom layer.
  - Supports Lua customization for advanced floor patterns.
- Rendering:
  - Converts polygons to images with configurable dimensions and formats.
- Packaging:
  - Saves layer images, floor/support images, and config into a zip archive.
  - Supports Lua-driven export logic.

```mermaid
flowchart TD
A["Bottom layer (Polygons)"] --> B["GenerateFloorContact / Raft"]
B --> C["Border + Fill"]
C --> D["Render to Images"]
D --> E["SaveSlaPackage / SaveSlaPackageLua"]
```

### SLS Pipeline Details
- SLS has no standard output; export is fully driven by a Lua script.
- The pipeline slices layers and constructs an SlsPackage for the Lua exporter.

```mermaid
sequenceDiagram
participant App as "Application"
participant Sls as "SlsPipeline"
participant Slice as "Slice"
participant Export as "SaveSlsPackageLua"
App->>Sls : run(model)
Sls->>Slice : Slice(model.raw(), z)
Slice-->>Sls : Layer outlines
Sls->>Export : SaveSlsPackageLua(SlsPackage, output)
Export-->>Sls : bool success
Sls-->>App : bool success
```

### Build and Linking Notes
- LibHsBaSlicer can be built as static or shared library.
- On Windows, export macros control symbol visibility when building shared libraries.
- The module anchor ensures the static library archive is produced even if only module files are present.

```mermaid
graph LR
CMK["CMakeLists.txt"] --> BUILD["Build Target"]
BUILD --> SHARED["Shared lib (Windows)"]
BUILD --> STATIC["Static lib"]
EXPORT["export.h"] --> SHARED
ANCHOR["module_anchor.cpp"] --> STATIC
```

## Dependency Analysis
- Module depends on:
  - Types header for configs/results.
  - LibHsBaSlicer headers for slicing, support, fill, path, floor, and export.
  - Base interfaces like IModel.
- LibHsBaSlicer links against core components (2D, mesh, paths, support, utils, preprocess, version).
- No circular dependencies observed between module and library; module consumes library APIs.

```mermaid
graph TB
MOD["hsba_slicer.cppm"] --> TYPES["pipeline_types.h"]
MOD --> LIB_EXPORT["LibHsBaSlicer/export.h"]
MOD --> SLICE["Slice/mesh_slice.hpp"]
MOD --> SUPPORT["Support/fdm_support.hpp"]
MOD --> FILL["Fill/polygon_fill.hpp"]
MOD --> PATH["Path/path_generator.hpp"]
MOD --> FLOOR["Floor/sla_floor.hpp"]
MOD --> SLS["Path/sls_export.hpp"]
SLICE --> IMODEL["base/IModel.hpp"]
```

## Performance Considerations
- Prefer double-precision polygons for support generation and avoid repeated conversions.
- Use first-layer height explicitly to reduce re-slicing overhead.
- Disable unnecessary steps (e.g., support or floor) when not needed.
- For large models, consider batching or parallelization at the application level where appropriate.
- Choose appropriate image resolution for SLA to balance quality and memory usage.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Missing Lua export script for SLS:
  - Ensure export_lua_script is provided; otherwise, the pipeline throws an error.
- Invalid model path or unsupported format:
  - Verify file existence and supported formats; check exception messages from Model construction.
- Incorrect image size or unsupported format:
  - Confirm width/height and extension (.png, .jpg, .svg) for SLA rendering.
- Memory management for C results:
  - When using C-compatible results directly, call the corresponding free functions to release memory.

## Conclusion
The pipeline types abstraction cleanly separates portable configuration/result definitions from implementation details, while the C++20 module wrapper delivers a modern, exception-based API. This design enables straightforward integration, extensibility via Lua, and clear lifecycle management through RAII. It balances usability with performance and maintainability across FDM, SLA, and SLS workflows.