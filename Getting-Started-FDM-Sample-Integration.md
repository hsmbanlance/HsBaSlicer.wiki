# FDM Sample Integration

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
This document explains the FDM Sample Integration for HsBaSlicer, focusing on how the FDM pipeline is exposed via a C API and how model loading is isolated per pipeline execution to avoid global state conflicts. It covers:
- The end-to-end FDM pipeline flow (load, slice, support, fill, path generation).
- The new design where each pipeline instance owns its own model pool, eliminating cross-run name collisions.
- How the sample program demonstrates synchronous and asynchronous usage.
- Key data structures, error handling, and performance characteristics.

## Project Structure
The FDM integration spans several modules:
- DllHsBaSlicer: C API entry points and coroutine-based pipeline orchestration.
- preprocess: ModelLoader class that manages per-instance model pools.
- base: Core interfaces (IModel), object pooling primitives, and coroutine utilities.
- LibHsBaSlicer: Preprocess free functions (kept for backward compatibility).
- samples/FDM: Example application demonstrating usage.

```mermaid
graph TB
subgraph "Sample"
S["samples/FDM/main.cpp"]
end
subgraph "C API Layer"
A["DllHsBaSlicer/fdm_pipeline.h"]
B["DllHsBaSlicer/fdm_pipeline.cpp"]
end
subgraph "Core Libraries"
M["preprocess/ModelLoader.hpp/.cpp"]
OP["base/object_pool.hpp"]
IM["base/IModel.hpp"]
CR["base/coroutine.hpp"]
MP["LibHsBaSlicer/Preprocess/model_preprocess.hpp"]
end
S --> A
A --> B
B --> M
M --> OP
M --> IM
B --> CR
B --> MP
```

## Core Components
- C API structs and callbacks define configuration and results for the FDM pipeline.
- Pipeline orchestrator uses coroutines to run stages with progress reporting.
- ModelLoader encapsulates a per-instance NamedObjectPool<IModel>, isolating models per pipeline run.
- IModel abstracts 3D model operations (bounding box, volume, mesh export).
- Coroutine Task framework powers async execution and completion callbacks.

Key responsibilities:
- Configuration mapping from C struct to internal config.
- Stage orchestration: load, slice, support, fill, path generation.
- Memory-safe result marshaling between C++ and C.

## Architecture Overview
The FDM pipeline integrates multiple subsystems through a clear separation of concerns:
- C API layer exposes simple, portable functions.
- Internal pipeline orchestrates steps using coroutines.
- ModelLoader provides an isolated model cache per pipeline instance.
- Underlying libraries perform slicing, support generation, filling, and G-code path creation.

```mermaid
sequenceDiagram
participant App as "Application"
participant API as "HsBaRunFdmPipeline / Async"
participant Orchestrator as "RunPipelineAsync"
participant Loader as "ModelLoader"
participant Pool as "NamedObjectPool<IModel>"
participant Slice as "Slice"
participant Support as "Support"
participant Fill as "Fill"
participant Path as "Path Generation"
App->>API : Call with config + callbacks
API->>Orchestrator : BuildConfig + RunPipelineAsync
Orchestrator->>Loader : GetModel(name)
alt Not found
Orchestrator->>Loader : LoadModel(name, path)
Loader->>Pool : insert(name, IModel)
end
Orchestrator->>Slice : Slice layers
Orchestrator->>Support : Generate supports (Lua or built-in)
Orchestrator->>Fill : Compute fills (solid/middle/Lua)
Orchestrator->>Path : Generate G-code paths
Orchestrator-->>API : InternalResult
API-->>App : HsBaFdmPipelineResult_t
```

## Detailed Component Analysis

### C API and Result Management
- Configuration struct defines all parameters for slicing, support, fill, and path generation.
- Result struct contains success flag, total layers, G-code content, error message, and elapsed time.
- Free function releases memory allocated by the pipeline.

Usage patterns:
- Synchronous call returns immediately after completion.
- Asynchronous call invokes a completion callback when done.

### Pipeline Orchestration (Coroutines)
- InternalConfig aggregates all parameters and callbacks.
- RunPipelineAsync executes five stages with progress updates.
- Uses OwnedCString RAII to safely manage C string lifetimes across exceptions and early returns.

Stages:
1. Preprocess: Load model into local ModelLoader; compute bounding box and volume; calculate total layers.
2. Slice: Iterate layers and generate outlines.
3. Support: Built-in or Lua-driven support generation.
4. Fill: Solid top/bottom layers, middle layers with density-adjusted spacing, optional Lua custom fill.
5. Path Generation: Convert layer data to G-code paths.

Error handling:
- Exceptions are caught and converted into failure results with descriptive messages.
- Progress callbacks report stage names and percentages.

### ModelLoader and Per-Instance Model Pool
- ModelLoader wraps NamedObjectPool<IModel, HSBA_MODEL_POOL_SIZE>.
- Each pipeline instance creates its own ModelLoader, ensuring isolation.
- LoadModel selects backend based on file extension (mesh vs BRep), constructs appropriate model, and inserts into pool.
- GetModel retrieves existing models without side effects.

Design benefits:
- Avoids global thread_local singletons for model caching within pipeline runs.
- Prevents name collision errors when running multiple pipelines sequentially.
- Move semantics allow safe transfer of ModelLoader into coroutine contexts.

Complexity considerations:
- Pool insertion checks capacity and cleans up inactive objects when full.
- Thread-safety provided by shared_mutex inside NamedObjectPool.

### IModel Interface
- Abstract interface for 3D models providing transformations, bounding box, volume, and triangle mesh extraction.
- Used uniformly by ModelLoader backends (e.g., IglModel, OcctModel).

### Coroutine Task Framework
- Task<T, Executor> provides a promise-based abstraction over C++20 coroutines.
- Supports then(), catching(), finally() chaining and get_result() blocking retrieval.
- Enables non-blocking pipeline execution with completion callbacks.

### Backward-Compatible Preprocess Free Functions
- model_preprocess.hpp declares free functions like LoadModel/GetModel/GetModelInfo that delegate to a global thread_local ModelLoader.
- These remain unchanged to preserve external APIs; only the FDM pipeline now uses per-instance ModelLoader internally.

### Sample Application
- Demonstrates basic usage, custom parameters, Lua customization, and asynchronous execution.
- Downloads Stanford Bunny STL at build time if missing and copies resources next to the executable.

## Dependency Analysis
High-level dependencies:
- C API depends on internal pipeline implementation.
- Pipeline depends on ModelLoader, slicing/support/fill/path libraries, and coroutine utilities.
- ModelLoader depends on IModel and NamedObjectPool.
- Sample links against the C API library.

```mermaid
classDiagram
class HsBaFdmPipelineConfig_t {
+string model_name
+string model_path
+float layer_height
+float first_layer_height
+double fill_spacing
+int wall_count
+int top_layer_count
+int bottom_layer_count
+double infill_density
+int enable_support
+float overhang_angle
+float support_gap
+float support_diameter
+float support_density
+int interface_layers
+float line_width
+float print_speed
+float travel_speed
+float extrusion_multiplier
+string support_lua_script
+string support_lua_func
+string infill_lua_script
+string infill_lua_func
+string output_path
}
class HsBaFdmPipelineResult_t {
+int success
+int total_layers
+char* gcode_content
+char* error_message
+double elapsed_seconds
}
class ModelLoader {
+LoadModel(name, filePath) IModel
+GetModel(name) IModel
+InsertModel(name, model) IModel
+RemoveModel(name) void
+ContainsModel(name) bool
+ModelCount() size_t
+GetModelNames() vector<string>
+Cleanup() size_t
}
class NamedObjectPool_IModel {
+insert(name, ptr) IModel
+get(name) IModel
+remove(name) bool
+size() size_t
+Cleanup() size_t
}
class IModel {
<<interface>>
+Load(fileName) bool
+Save(fileName, format) bool
+Translate(v) void
+Rotate(q) void
+Scale(s) void
+Transform(t) void
+BoundingBox(min, max) void
+Volume() float
+TriangleMesh() pair<MatrixXf, MatrixXi>
}
HsBaFdmPipelineConfig_t <.. ModelLoader : "used by pipeline"
HsBaFdmPipelineResult_t <.. ModelLoader : "produced by pipeline"
ModelLoader --> NamedObjectPool_IModel : "owns"
ModelLoader --> IModel : "manages"
```

## Performance Considerations
- Per-instance model pool avoids contention and eliminates global state overhead during repeated pipeline runs.
- NamedObjectPool performs lazy cleanup only when capacity is reached, reducing unnecessary work.
- Coroutines provide efficient scheduling and minimal overhead compared to manual threading.
- Solid layers use denser fills; middle layers adjust spacing based on infill density to balance quality and speed.
- Progress callbacks allow UI responsiveness without blocking the pipeline.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Model name already exists: Occurs when trying to insert a duplicate name into the pool. Ensure unique names per pipeline run or remove prior models before reuse.
- Unsupported model format: File extension not recognized. Use supported formats (STL/OBJ/PLY/OFF for mesh; STEP/IGES/VRML/BREP for BRep if OCCT enabled).
- BRep unsupported on platform: OCCT not available. Either disable BRep usage or enable OCCT in build configuration.
- Pool full: Too many models cached without releasing references. Reduce HSBA_MODEL_POOL_SIZE or ensure external shared_ptr references are dropped to allow cleanup.
- Invalid model height: Model has zero or negative height; verify input geometry.
- Failed to generate G-code path: Check layer data validity and path generator configuration.

Operational tips:
- Always call HsBaFreePipelineResult to release strings returned by the C API.
- For asynchronous calls, ensure the result callback is invoked and frees the result.
- Provide meaningful progress callbacks to diagnose long-running stages.

## Conclusion
The FDM Sample Integration demonstrates a robust, modular approach to 3D printing slicing:
- A clean C API enables easy integration across platforms and languages.
- Per-instance model pooling prevents cross-run interference and improves reliability.
- Coroutine-based orchestration offers both synchronous and asynchronous execution modes.
- The sample app showcases practical usage patterns, including Lua customization and resource management.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Data Flow Diagram
```mermaid
flowchart TD
Start(["Start Pipeline"]) --> Load["Load Model<br/>GetModel or LoadModel"]
Load --> Validate{"Model Valid?"}
Validate --> |No| Error["Set error and return"]
Validate --> |Yes| Slice["Slice Layers"]
Slice --> Support["Generate Supports"]
Support --> Fill["Compute Fills"]
Fill --> Paths["Generate G-code Paths"]
Paths --> Success["Return Result"]
Error --> End(["End"])
Success --> End
```