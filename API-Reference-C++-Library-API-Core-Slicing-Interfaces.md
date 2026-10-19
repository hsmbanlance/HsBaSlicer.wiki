# Core Slicing Interfaces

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
This document explains the core slicing interfaces exposed by LibHsBaSlicer for converting 3D models into 2D layers, preprocessing model data before slicing, and configuring multi-stage manufacturing pipelines. It focuses on:

- Mesh slicing APIs that convert an `IModel` into closed or open polygonal contours at a given Z height.
- Model preprocessing APIs for loading, transforming, querying, and repairing geometry through boolean and thick-solid operations.
- Pipeline configuration types and orchestration entry points for FDM, SLA, SLS, SLM, LOM, 3DP, WAAM, file transfer, and fully Lua-driven custom pipelines.
- Version information APIs and DLL initialization functions.
- Practical workflows, error handling patterns, memory management, threading considerations, and integration notes with external geometry libraries such as CGAL and OpenCASCADE.

The goal is to provide both a high-level architectural view and a code-grounded reference for developers integrating HsBaSlicer into applications.

## Project Structure
LibHsBaSlicer exposes C++ APIs under `LibHsBaSlicer`, while higher-level pipeline orchestration and C ABI wrappers live under `DllHsBaSlicer`. The module interface `hsba.slicer` re-exports common types and provides a modern C++20 API surface.

```mermaid
graph TB
subgraph "LibHsBaSlicer"
Slice["Slice<br/>mesh_slice.hpp / mesh_slice.cpp"]
Preprocess["Preprocess<br/>model_preprocess.hpp / model_preprocess.cpp"]
VersionInfo["Version Info<br/>version_info.hpp"]
end
subgraph "DllHsBaSlicer"
Init["DLL Initialization<br/>initialize.h / initialize.cpp"]
FdmApi["FDM C ABI<br/>fdm_pipeline.h"]
Types["Pipeline Types<br/>pipeline_types.h"]
end
subgraph "Module Interface"
Module["C++20 Module<br/>hsba_slicer.cppm"]
end
Slice --> Module
Preprocess --> Module
VersionInfo --> Module
Types --> FdmApi
Types --> Module
Init --> Module
```

## Core Components
This section summarizes the primary interfaces you will use when building slicing workflows.

### Mesh Slicing API
- `Slice(model, height, tolerance)` returns closed-contour polygons at a given Z height.
- `UnSafeSlice(model, height, tolerance)` returns polygons including open contours.
- `SliceLua(model, script, height)` and `UnSafeSliceLua(model, script, height)` drive slicing via inline Lua scripts.
- `NormalizeUnSafePolygons(unsafe_polys)` cleans unsafe polygons into double-precision closed polygons.
- `BuildSliceTopology(model)` builds a reusable topology once for multi-layer slicing.
- `SliceLayer(topo, z, tolerance)` slices one layer from a prebuilt topology and normalizes output.

These functions are implemented in `mesh_slice.cpp` and delegate to `FullTopoModel` methods. They wrap third-party geometry exceptions into project error types.

### Model Preprocessing API
- Load and manage models in a thread-local pool: `LoadModel`, `GetModel`, `InsertModel`, `RemoveModel`, `ContainsModel`, `ModelCount`, `GetModelNames`, `CleanupModels`.
- Transform models: `TranslateModel`, `RotateModel`, `ScaleModel`.
- Query model metadata: `GetModelInfo` returns bounding box and volume.
- Advanced geometry operations (when compiled with CGAL): `ThickSolidModel`, `BooleanUnion`, `BooleanIntersection`, `BooleanDifference`, `BooleanXor`.

All exported preprocessing functions funnel third-party failures into `IOError`/`RuntimeError`.

### Pipeline Configuration Management
The C-compatible type definitions in `pipeline_types.h` define configuration structs for each manufacturing process:

- FDM: fill mode, wall/top/bottom counts, infill density, support pattern, G-code firmware, extrusion parameters.
- SLA: exposure times, lift/retract speeds, floor/raft settings, image format and dimensions.
- SLS/SLM/LOM/3DP/WAAM: process-specific laser, powder bed, binder jetting, wire deposition, robot controller, and export script fields.
- File Transfer: remote host/port, connection pool size, file list.
- Custom Lua Pipeline: script path, inline source, entry function, JSON config, optional model/output paths.

Default initializers are provided inline for each config struct.

### Version Information and Library Initialization
- `GetVersionJson()` and `GetVersionXml()` return UTF-8 encoded version metadata.
- `initialize()` is the C entry point for DLL registration and one-time runtime setup; repeated calls are safe.
- Internal version structures include product name, license, build type, platform, configure time, vcpkg triplet, and third-party library inventory.

## Architecture Overview
The slicing architecture separates concerns between low-level geometry operations, model lifecycle management, and high-level pipeline orchestration.

```mermaid
sequenceDiagram
participant App as "Application"
participant Dll as "DllHsBaSlicer"
participant Lib as "LibHsBaSlicer"
participant Geo as "Geometry Kernels"
App->>Dll : Configure pipeline (e.g., FDM config)
Dll->>Lib : LoadModel / GetModel
Lib->>Geo : Tessellation / Boolean / Thick Solid
Geo-->>Lib : IModel / FullTopoModel
Dll->>Lib : Slice / UnSafeSlice / SliceLua
Lib->>Geo : Planar slicing at Z
Geo-->>Lib : Polygons / UnSafePolygons
Dll->>Lib : Support / Fill / Path Generation
Lib-->>Dll : Layer paths / G-code / Images
Dll-->>App : Result struct + progress callbacks
```

## Detailed Component Analysis

### Mesh Slicing Workflow
The mesh slicing API provides multiple entry points depending on whether you need closed polygons, open contours, Lua-driven customization, or reusable topologies.

```mermaid
flowchart TD
Start(["Start"]) --> Choice{"Need closed polygons?"}
Choice --> |Yes| SafeSlice["Call Slice(height, tolerance)"]
Choice --> |No| UnsafeSlice["Call UnSafeSlice(height, tolerance)"]
SafeSlice --> OutputClosed["Return Polygons"]
UnsafeSlice --> Normalize["Optional: NormalizeUnSafePolygons()"]
Normalize --> OutputClean["Return PolygonsD"]
OutputClosed --> End(["End"])
OutputClean --> End
```

#### Multi-Layer Optimization with Reusable Topology
For multi-layer slicing, avoid rebuilding topology per layer:

```mermaid
sequenceDiagram
participant App as "Application"
participant Lib as "LibHsBaSlicer"
participant Topo as "FullTopoModel"
App->>Lib : BuildSliceTopology(model)
Lib-->>App : shared_ptr<FullTopoModel>
loop For each layer z
App->>Lib : SliceLayer(topo, z, tolerance)
Lib->>Topo : UnSafeSlice(z, tolerance)
Lib-->>App : PolygonsD
end
```

### Model Preprocessing Lifecycle
Model preprocessing manages model storage, transformation, and advanced geometry operations.

```mermaid
classDiagram
class ModelLoader {
+LoadModel(name, filePath)
+GetModel(name)
+InsertModel(name, model)
+RemoveModel(name)
+ContainsModel(name) bool
+ModelCount() size_t
+GetModelNames() vector<string>
+Cleanup() size_t
+ThickSolidModel(...)
+BooleanUnion(...)
+BooleanIntersection(...)
+BooleanDifference(...)
+BooleanXor(...)
}
class IModel {
<<interface>>
+BoundingBox(min, max)
+Volume() float
+Translate(vector)
+Rotate(quaternion)
+Scale(float)
+Scale(vector)
}
class ModelInfo {
+bbox_min Vector3f
+bbox_max Vector3f
+volume float
}
ModelLoader --> IModel : "manages"
```

### Pipeline Orchestration Entry Points
The FDM pipeline demonstrates the standard orchestration pattern used across other processes.

```mermaid
sequenceDiagram
participant App as "Application"
participant CABI as "Fd mPipeline C ABI"
participant Pipeline as "Internal Pipeline"
participant Lib as "LibHsBaSlicer"
App->>CABI : HsBaCreateDefaultConfig()
App->>CABI : HsBaRunFdmPipeline(config, callback, user_data)
CABI->>Pipeline : RunPipelineAsync(config)
Pipeline->>Lib : LoadModel / GetModel
Pipeline->>Lib : Slice / Support / Fill / Path Generation
Lib-->>Pipeline : Results
Pipeline-->>CABI : InternalResult
CABI-->>App : HsBaFdmPipelineResult_t
```

### Lua-Driven Custom Pipelines
Custom pipelines allow full control over stage order and content via Lua scripts. The configuration supports:

- Script path or inline source.
- Entry function name.
- Free-form JSON passed to Lua as `pipeline_config`.
- Optional model name/path and default output path.

### Version Information API
Version queries return structured metadata suitable for diagnostics and licensing checks.

```mermaid
flowchart TD
Call["GetVersionJson() / GetVersionXml()"] --> Meta["VersionInfo<br/>product, license, version,<br/>buildType, platform,<br/>configureTime, vcpkgTriplet,<br/>thirdLibraries[]"]
Meta --> Output["JSON or XML string"]
```

## Dependency Analysis
LibHsBaSlicer depends on several external geometry libraries and internal modules:

- Geometry kernels: CGAL (boolean/thick-solid), OpenCASCADE (OCCT tessellation).
- 2D geometry: Clipper2 via `FloatPolygons` and `IntPolygon`.
- Eigen for vector/quaternion math.
- Lua scripting engine for custom slicing/export logic.
- Module interface re-exports common types and wraps free functions.

```mermaid
graph LR
MeshSlice["mesh_slice.cpp"] --> FullTopo["FullTopoModel"]
MeshSlice --> LuaAdd["LuaAddFunction"]
MeshSlice --> Error["base/error.hpp"]
Preprocess["model_preprocess.cpp"] --> Loader["preprocess/ModelLoader.hpp"]
Preprocess --> Error
Module["hsba_slicer.cppm"] --> Types["pipeline_types.h"]
Module --> Slice["mesh_slice.hpp"]
Module --> PreprocessH["model_preprocess.hpp"]
Module --> VersionH["version_info.hpp"]
```

## Performance Considerations
- Prefer `BuildSliceTopology` plus `SliceLayer` for multi-layer workflows to avoid rebuilding topology per layer.
- Use `Slice` when closed contours are required; use `UnSafeSlice` only when open contours are meaningful for your process.
- Tune `tolerance` carefully: too small may leave gaps; too large may merge distinct features.
- For FDM/FFF, ensure `NormalizeUnSafePolygons` filters out open polylines and non-simple polygons before downstream processing.
- Avoid excessive short tasks in parallel pipelines; batch work where possible.
- When using CGAL-based boolean/thick-solid operations, expect heavier computation; consider pre-repairing models to reduce failure rates.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and their handling patterns:

- Foreign exceptions from CGAL or OCCT are converted to `IOError`/`RuntimeError` at the boundary. Catch these in application code rather than relying on third-party exception types.
- If slicing fails due to invalid geometry, preprocess with boolean/thick-solid operations or repair the model externally.
- Ensure model names are unique; duplicate names raise errors during load/insert.
- Clean up unused models with `CleanupModels` to release memory held by the loader pool.
- For pipeline results allocated by the C ABI, call the corresponding free function (e.g., `HsBaFreePipelineResult`) after use.

## Conclusion
LibHsBaSlicer provides a robust set of slicing and preprocessing interfaces suitable for diverse additive manufacturing processes. By combining model preprocessing, efficient multi-layer slicing, and configurable pipelines, applications can implement reliable workflows from raw CAD models to machine-ready outputs. Proper error handling, memory cleanup, and performance tuning ensure stable operation even with complex geometries and heavy external dependencies.

[No sources needed since this section summarizes without analyzing specific files]