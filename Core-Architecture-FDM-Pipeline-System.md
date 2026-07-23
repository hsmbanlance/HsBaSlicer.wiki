# FDM Pipeline System

## Update Summary
**Changes Made**
- Updated architectural overview to reflect use of LibHsBaSlicer public API instead of direct internal access
- Added comprehensive version information module documentation
- Enhanced separation of concerns explanation between DllHsBaSlicer and LibHsBaSlicer layers
- Updated dependency analysis to show proper API boundaries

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
This document describes the FDM (Fused Deposition Modeling) pipeline system implemented in HsBaSlicer. The system provides a complete end-to-end workflow: model preprocessing, slicing, support generation, infill, and G-code path generation. It exposes both C++ APIs in LibHsBaSlicer and a C-compatible API in DllHsBaSlicer. Internally, it leverages C++20 coroutines for asynchronous execution and progress reporting.

The design emphasizes:
- Clear separation between low-level modules (preprocess, slice, support, fill, paths) and high-level orchestration (pipeline).
- A C-compatible interface for cross-language integration.
- Coroutine-based Task abstraction to simplify async composition and error handling.
- Independent model management per pipeline instance to avoid conflicts during concurrent execution.
- **Updated** Strict adherence to LibHsBaSlicer public API boundaries, preventing direct access to internal implementations.

[No sources needed since this section summarizes without analyzing specific files]

## Project Structure
At a high level:
- base: Core types, interfaces (e.g., IModel), coroutine utilities.
- 2D, paths, preprocess, support, meshmodel, cadmodel: Domain-specific modules.
- LibHsBaSlicer: Public C++ library exposing preprocessing, slicing, support, fill, and path generation.
- DllHsBaSlicer: Dynamic library exporting a C-compatible API that orchestrates the full FDM pipeline using coroutines.
- Top-level CMakeLists.txt configures features, dependencies, and subprojects.

```mermaid
graph TB
A["Top-level CMakeLists.txt"] --> B["LibHsBaSlicer/CMakeLists.txt"]
A --> C["DllHsBaSlicer/CMakeLists.txt"]
B --> D["LibHsBaSlicer/* (Preprocess, Slice, Support, Fill, Path)"]
C --> E["DllHsBaSlicer/fdm_pipeline.*"]
D --> F["base/* (IModel, coroutine)"]
D --> G["paths/* (PointsPath)"]
D --> H["support/* (SupportConfig)"]
E --> I["LibHsBaSlicer Public API"]
I --> J["LibHsBaSlicer Internal Modules"]
J --> K["preprocess/ModelLoader.*"]
```

## Core Components
- Preprocessing: Load, transform, query models via a small pool-like facade.
- Slicing: Convert 3D models into 2D polygons at specified Z heights.
- Support: Generate layer-wise supports based on overhang detection and configuration.
- Infill: Fill polygonal layers with various patterns and borders.
- Path Generation: Convert outlines, fills, and supports into G-code point sequences.
- Pipeline Orchestration: Compose steps into a single task with progress callbacks and error handling.

Key public headers:
- Preprocess: `model_preprocess.hpp:1-88`
- Support: `fdm_support.hpp:1-36`
- Fill: `polygon_fill.hpp:1-36`
- Path: `path_generator.hpp:1-62`
- Slice: `mesh_slice.hpp:1-28`

## Architecture Overview
The FDM pipeline composes multiple stages into a single Task. The C API exposes synchronous and asynchronous entry points. Internally, a coroutine-based function executes each stage sequentially while emitting progress updates.

**Updated** The architecture now strictly adheres to LibHsBaSlicer public API boundaries, ensuring proper separation of concerns and maintainability.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant CAPI as "DllHsBaSlicer (C API)"
participant Pipeline as "RunPipelineAsync (Task)"
participant LibAPI as "LibHsBaSlicer Public API"
participant ModelLoader as "ModelLoader (per-instance)"
participant Pre as "Preprocess"
participant Slice as "Slice"
participant Sup as "Support"
participant Fill as "Fill"
participant Path as "Path Gen"
Caller->>CAPI : HsBaRunFdmPipeline(config, callback, user_data)
CAPI->>Pipeline : BuildConfig + RunPipelineAsync()
Pipeline->>LibAPI : GetModel/LoadModel (Public API)
LibAPI->>ModelLoader : Internal model management
ModelLoader-->>LibAPI : Model handle
LibAPI-->>Pipeline : Model handle
Pipeline->>LibAPI : UnSafeSlice (Public API)
LibAPI->>Slice : Internal slicing
Slice-->>LibAPI : PolygonsD outlines
LibAPI-->>Pipeline : PolygonsD outlines
alt Enable support
Pipeline->>LibAPI : GenerateAllFdmSupport (Public API)
LibAPI->>Sup : Internal support generation
Sup-->>LibAPI : PolygonsD supports
LibAPI-->>Pipeline : PolygonsD supports
else Disable support
Pipeline-->>Pipeline : No supports
end
Pipeline->>LibAPI : FillWithBorder (Public API)
LibAPI->>Fill : Internal filling
Fill-->>LibAPI : PolygonsD fills
LibAPI-->>Pipeline : PolygonsD fills
Pipeline->>LibAPI : GenerateGCodePath (Public API)
LibAPI->>Path : Internal path generation
Path-->>LibAPI : PointsPath
LibAPI-->>Pipeline : PointsPath
Pipeline-->>CAPI : InternalResult
CAPI-->>Caller : HsBaFdmPipelineResult_t
```

## Detailed Component Analysis

### C-Compatible Pipeline API (DllHsBaSlicer)
Responsibilities:
- Define C enums/structs for configuration and results.
- Provide default configuration builder.
- Implement synchronous and asynchronous run functions.
- Manage memory ownership for returned strings.

Key elements:
- Enums: fill mode, support pattern.
- Config struct: model, slicing, fill, support, path, output options.
- Result struct: success flag, total layers, G-code content, error message, elapsed time.
- Callbacks: progress and result callbacks.

Enhanced configuration structure with new parameters for top/bottom layer control and infill density adjustment.

```mermaid
classDiagram
class HsBaFdmPipelineConfig {
+string model_name
+string model_path
+float layer_height
+float first_layer_height
+double fill_spacing
+HsBaFillMode_t fill_mode
+double fill_angle
+int wall_count
+int top_layer_count
+int bottom_layer_count
+double infill_density
+bool enable_support
+float overhang_angle
+float support_gap
+float support_diameter
+float support_density
+HsBaSupportPattern_t support_pattern
+int interface_layers
+float interface_density
+float line_width
+float print_speed
+float travel_speed
+float extrusion_multiplier
+string output_path
}
class HsBaFdmPipelineResult {
+int success
+int total_layers
+char* gcode_content
+char* error_message
+double elapsed_seconds
}
class CAPI {
+HsBaCreateDefaultConfig()
+HsBaRunFdmPipeline(config, callback, user_data)
+HsBaRunFdmPipelineAsync(config, callback, user_data, result_callback, result_user_data)
+HsBaFreePipelineResult(result)
}
CAPI --> HsBaFdmPipelineConfig : "consumes"
CAPI --> HsBaFdmPipelineResult : "produces"
```

### Coroutine-Based Pipeline Orchestration
Responsibilities:
- Convert C config to internal C++ config.
- Execute stages: load model, compute layers, slice, generate supports, fill, build G-code.
- Report progress through a callback.
- Capture timing and errors.

Implementation highlights:
- Uses Utils::Task<T> from coroutine.hpp for async composition.
- Progress is reported at key milestones.
- Converts unsafe slices to safe float polygons where needed.
- Produces a final PointsPath and serializes to string.
- Creates independent ModelLoader instance per pipeline execution to avoid model name conflicts.

Enhanced fill algorithm with configurable top/bottom layer counts and adjustable infill density for middle layers.

```mermaid
flowchart TD
Start(["Start"]) --> BuildCfg["Build internal config"]
BuildCfg --> CreateModelLoader["Create local ModelLoader instance"]
CreateModelLoader --> LoadModel["Load model and get info"]
LoadModel --> CalcLayers{"Valid height?"}
CalcLayers --> |No| ErrInvalid["Set error and return"]
CalcLayers --> |Yes| SliceLoop["For each layer: UnSafeSlice(z)"]
SliceLoop --> Supports{"Enable support?"}
Supports --> |Yes| GenSupports["GenerateAllFdmSupport(outlines)"]
Supports --> |No| SkipSupports["Skip supports"]
GenSupports --> FillLoop["For each layer: FillWithBorder(outlines)"]
SkipSupports --> FillLoop
FillLoop --> LayerType{"Layer type?"}
LayerType --> |Top/Bottom| SolidFill["Solid fill with wall_count"]
LayerType --> |Middle| DensityFill["Density-adjusted fill spacing"]
SolidFill --> GenPaths["GenerateGCodePath(layer_data)"]
DensityFill --> GenPaths
GenPaths --> Success{"Success?"}
Success --> |Yes| Done(["Return result"])
Success --> |No| ErrPath["Set error and return"]
```

### Independent ModelLoader Architecture
Responsibilities:
- Provide isolated model management per pipeline instance.
- Prevent model name conflicts during concurrent pipeline executions.
- Ensure proper resource cleanup when pipeline completes.

The pipeline now creates a local ModelLoader instance within the coroutine scope, eliminating dependency on global thread-local storage and preventing conflicts when running multiple pipelines simultaneously.

```mermaid
classDiagram
class ModelLoader {
+LoadModel(name, filePath)
+GetModel(name)
+InsertModel(name, model)
+RemoveModel(name)
+ContainsModel(name)
+ModelCount()
+Cleanup()
}
class PipelineCoroutine {
+RunPipelineAsync(cfg)
+Local ModelLoader instance
}
class GlobalModelLoader {
+thread_local ModelLoader
+Legacy API compatibility
}
PipelineCoroutine --> ModelLoader : "creates local instance"
GlobalModelLoader --> ModelLoader : "wraps thread_local"
```

### Version Information Module
**New Section** The version information system has been centralized into a unified module providing consistent version data across the application.

Responsibilities:
- Provide centralized version information retrieval.
- Support multiple output formats (JSON, XML).
- Maintain consistency between C++ and C APIs.
- Abstract underlying version data source.

Key components:
- LibHsBaSlicer/public API: `GetVersionJson()`, `GetVersionXml()`
- DllHsBaSlicer/C API: `HsBaGetVersionJson()`, `HsBaGetVersionXml()`, `HsBaFreeVersionString()`
- Centralized version data source: `HsBa::Slicer::Version::GetVersionInfo()`

```mermaid
classDiagram
class VersionModule {
+GetVersionJson() std : : string
+GetVersionXml() std : : string
}
class CAPI {
+HsBaGetVersionJson() char*
+HsBaGetVersionXml() char*
+HsBaFreeVersionString(char*)
}
class VersionSource {
+GetVersionInfo() VersionInfo
}
CAPI --> VersionModule : "delegates to"
VersionModule --> VersionSource : "uses"
```

### Enhanced Configuration Parameters
The pipeline now supports advanced configuration options for better control over print quality and material usage:

- **top_layer_count**: Number of solid layers at the top of the model
- **bottom_layer_count**: Number of solid layers at the bottom of the model  
- **infill_density**: Density factor (0-1) that adjusts fill spacing for middle layers

These parameters allow fine-tuning between print quality, strength, and material consumption.

### Preprocessing Module (LibHsBaSlicer)
Responsibilities:
- Load models by name and file path.
- Apply transformations (translate, rotate, scale).
- Query model info (bounding box, volume).
- Remove models from internal storage.

Public API surface:
- LoadModel(name, filePath) -> shared_ptr<IModel>
- TranslateModel/RotateModel/ScaleModel(name, ...)
- GetModelInfo(name) -> ModelInfo
- GetModel(name), RemoveModel(name)

Data structures:
- ModelInfo: bbox_min, bbox_max, volume.

### Slicing Module (LibHsBaSlicer)
Responsibilities:
- Slice a model at a given Z height into 2D polygons.
- Provide both safe (closed only) and unsafe (may include open contours) variants.

Public API surface:
- Slice(model, height) -> Polygons
- UnSafeSlice(model, height) -> UnSafePolygons

Notes:
- Unsafe slicing is suitable for FDM workflows where open contours can be handled downstream.

### Support Generation Module (LibHsBaSlicer)
Responsibilities:
- Generate per-layer support polygons based on overhangs and configuration.
- Provide batch generation across all layers.

Public API surface:
- GenerateFdmSupport(current_layer, prev_layer, layer_height, config) -> PolygonsD
- GenerateAllFdmSupport(layers, config) -> vector<PolygonsD>
- GenerateAllLuaSupport(layers, config, script, functionName) -> vector<PolygonsD>

Configuration:
- Derived from Support::FdmSupportConfig (extends SupportConfig).

### Enhanced Infill Module (LibHsBaSlicer)
Responsibilities:
- Fill polygonal layers with configurable spacing, border count, and pattern.
- Support density-based spacing adjustment for middle layers.
- Separate handling for top/bottom solid layers vs middle infill layers.

Public API surface:
- FillPolygon(poly, spacing, mode, angle_deg) -> Polygons
- FillWithBorder(poly, spacing, border_count, fill_mode, angle_deg) -> Polygons
- LuaCustomFillByFile(poly, scriptPath, functionName, lineThickness) -> Polygons

Patterns:
- Line, SimpleZigzag, Zigzag.

Enhanced with intelligent layer-type detection and density-based spacing calculation.

### Path Generation Module (LibHsBaSlicer)
Responsibilities:
- Convert outlines, fills, and supports into G-code point sequences.
- Serialize to string or save to file.

Public API surface:
- GenerateGCodePath(layer_data, config) -> unique_ptr<PointsPath>
- PolygonsToGPoints(polys, z, config, is_extrude) -> vector<GPoint>

Data structures:
- FdmPathConfig: layer height, line width, speeds, extrusion multiplier, units.
- LayerPathData: outlines, fills, supports, z_height.
- PointsPath: stores GPoint list and serialization methods.

### Coroutine Utilities (base)
Responsibilities:
- Provide Task<T>, Task<void>, CustomAllocatorTask, Generator<T>.
- Offer executors (NoopExecutor, AsyncExecutor) and awaiters.
- Support then(), catching(), finally() chaining and completion callbacks.

Usage in pipeline:
- RunPipelineAsync returns Task<InternalResult>.
- Synchronous API calls task.get_result().
- Asynchronous API uses task.then(...) to deliver results.

Optimized with const reference parameter passing for improved performance in coroutine-based architecture.

## Dependency Analysis
High-level dependency relationships:
- DllHsBaSlicer depends on LibHsBaSlicer and several domain libraries.
- LibHsBaSlicer composes preprocess, slice, support, fill, and path modules.
- All modules depend on base types (IModel, coroutines) and shared geometry/path types.
- **Updated** Pipeline now strictly uses LibHsBaSlicer public API, maintaining clear architectural boundaries.

```mermaid
graph LR
Dll["DllHsBaSlicer"] --> Lib["LibHsBaSlicer Public API"]
Lib --> Pre["Preprocess"]
Lib --> Slc["Slice"]
Lib --> Sup["Support"]
Lib --> Fil["Fill"]
Lib --> Pth["Paths"]
Lib --> Base["base (IModel, coroutine)"]
Pth --> PP["paths/pointspath.hpp"]
Sup --> SC["support/SupportConfig.hpp"]
Lib --> VI["version_info.hpp"]
VI --> VS["version.hpp"]
```

## Performance Considerations
- Coroutines: Use Task<T> to avoid blocking threads; prefer asynchronous flows when integrating with UI or other services.
- Layer-wise processing: Keep per-layer work minimal; consider parallelizing independent layers if future extensions require it.
- Geometry conversions: Minimize repeated integerization/unintegerization; reuse intermediate results where possible.
- Memory management: Prefer RAII and move semantics; ensure C strings are freed via HsBaFreePipelineResult.
- Configuration tuning: Adjust fill spacing, wall count, and support density to balance quality and speed.
- Independent ModelLoader instances prevent global state contention but increase memory usage per pipeline.
- Const reference parameter passing reduces unnecessary copies in coroutine-based operations.
- Density-based infill spacing calculation optimizes material usage while maintaining structural integrity.
- **Updated** Centralized version information module reduces redundant version data lookups across the application.

## Troubleshooting Guide
Common issues and remedies:
- Invalid model height: Ensure model bounds yield positive height after transformation; check first_layer_height vs layer_height.
- Empty slices: Verify model integrity and slicing Z positions; consider using UnSafeSlice if open contours are expected.
- Missing supports: Check enable_support flag and overhang threshold; adjust support gap and diameter.
- Excessive fill time: Reduce fill spacing or switch to faster fill modes; reduce wall_count.
- Memory leaks: Always call HsBaFreePipelineResult after use; avoid holding raw char* beyond scope.
- Model loading conflicts: Each pipeline now uses independent ModelLoader instances, eliminating global model name conflicts.
- Infill quality issues: Adjust top_layer_count, bottom_layer_count, and infill_density parameters for optimal results.
- **Updated** Version information access: Use centralized version_info module APIs instead of direct internal access.

## Conclusion
The FDM pipeline system integrates preprocessing, slicing, support generation, infill, and path generation into a cohesive, coroutine-driven workflow. It offers a clean C-compatible API for broad integration while leveraging modern C++ features internally for performance and clarity. The modular design enables targeted improvements and testing per stage, and the progress/callback mechanism facilitates responsive applications.

Recent enhancements include strict adherence to LibHsBaSlicer public API boundaries, preventing direct access to internal implementations and improving maintainability. The centralized version information module provides consistent version data access across the application. Independent model management per pipeline instance prevents conflicts during concurrent execution, and advanced configuration options provide precise control over print quality and material usage. The optimized coroutine-based architecture with const reference parameter passing ensures efficient resource utilization and improved performance.