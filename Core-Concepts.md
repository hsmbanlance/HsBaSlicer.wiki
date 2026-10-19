# Core Concepts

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
This document explains the core concepts behind HsBaSlicer’s slicing workflow. It covers:
- Fundamental 3D printing processes supported by the framework: FDM, SLA, SLS, LOM, TDP, and WAAM.
- Mesh processing concepts such as topology, geometry operations, and validation.
- Pipeline architecture principles including stage composition, parameter passing, and event handling.
- Configuration system design using structured parameters and reflection.
- C++20 concepts usage for type safety, coroutine-based async operations, and template metaprogramming patterns.
- Practical examples showing how these concepts work together during slicing.

The goal is to make these ideas accessible while remaining grounded in the actual codebase.

## Project Structure
HsBaSlicer exposes a modular architecture:
- `base` provides foundational types, C++20 concepts, coroutines, and static reflection utilities.
- `LibHsBaSlicer` contains core C++ APIs for preprocessing, slicing, support, fill, path generation, and floor generation.
- `DllHsBaSlicer` exports C ABI functions for each process pipeline (FDM, SLA, SLS, LOM, TDP, WAAM).
- `pipelinetypes` defines C-compatible configuration and result structs used across the C ABI.
- `meshmodel`, `2D`, and other modules provide mesh representation, polygon math, and geometric primitives.

```mermaid
graph TB
Client["Client Application"] --> Dll["DllHsBaSlicer C ABI"]
Dll --> Types["Pipeline Types<br/>C-compatible configs/results"]
Dll --> Lib["LibHsBaSlicer Core API"]
Lib --> Pre["Preprocess<br/>Load / Transform / Boolean"]
Lib --> Slice["Slice<br/>Mesh slicing & topology"]
Lib --> Geo["2D Geometry<br/>Polygons, boolean ops"]
Lib --> Paths["Path Output<br/>G-code / Robot program"]
Pre --> Model["IModel Interface"]
Slice --> Topo["FullTopoModel"]
```

## Core Components
HsBaSlicer organizes its capabilities around reusable components:
- Model abstraction: `IModel` represents any 3D model with load/save, transforms, bounding box, volume, and triangle mesh access.
- Preprocessing: Load models into a pool, apply transforms, query info, and perform advanced boolean/thick-solid operations when available.
- Slicing: Planar slicing along Z producing closed or open polygons; optional Lua-driven slicing; reusable topology building for multi-layer efficiency.
- 2D geometry: Double-precision polygon types and boolean operations (union, intersection, difference, XOR), area calculation, shape generators, and integer/double conversion.
- Process pipelines: Each additive manufacturing process has a dedicated C ABI entry point with sync/async execution and progress/result callbacks.

Key responsibilities:
- `IModel`: Uniform interface for different model backends.
- `model_preprocess`: Model lifecycle management and geometry operations.
- `mesh_slice`: Safe/unsafe slicing, Lua integration, and topology reuse.
- `FloatPolygons`: Polygon math and conversions.
- Process headers: Stable C ABI for external integrators.

## Architecture Overview
The slicing architecture follows a layered pipeline:
- Clients call process-specific C ABI functions from `DllHsBaSlicer`.
- The ABI layer maps C configs to internal structures and invokes `LibHsBaSlicer` stages.
- Stages include preprocess, slice, support, fill, floor, and export/path generation.
- Progress events are emitted via callbacks; results are returned through typed result structs.

```mermaid
sequenceDiagram
participant Client as "Client"
participant ABI as "DllHsBaSlicer"
participant Pre as "Preprocess"
participant Slice as "Slice"
participant Export as "Export/Path"
participant Callback as "Progress Callback"
Client->>ABI : Run pipeline(config, callback)
ABI->>Callback : percent=0, stage="Preprocess"
ABI->>Pre : Load/Transform/Validate
Pre-->>Callback : percent=20, stage="Loaded"
ABI->>Callback : percent=30, stage="Slice"
ABI->>Slice : Slice model at layers
Slice-->>Callback : percent=60, stage="Sliced"
ABI->>Export : Generate G-code/Robot program/Images
Export-->>Callback : percent=90, stage="Exporting"
Export-->>Client : Result struct
```

## Detailed Component Analysis

### 3D Printing Process Concepts
HsBaSlicer supports multiple additive manufacturing processes, each with tailored configuration and output:

- FDM (Fused Deposition Modeling): Extrudes thermoplastic filament layer-by-layer. Outputs G-code targeting firmware like Marlin, RepRap, or Klipper. Supports configurable fill modes, support patterns, wall counts, top/bottom layers, infill density, extrusion settings, and spiral vase mode.

- SLA (Stereolithography): Uses UV light to cure resin layer-by-layer. Outputs layer images (PNG/JPEG/SVG) packaged into a zip. Configurable exposure times, lift/retract speeds, raft/floor parameters, support patterns, and image resolution.

- SLS (Selective Laser Sintering): Powder bed process where a laser sinters powder. No floor/raft/support needed; output format is determined by a required Lua export script. Configurable laser power, scan speed, hatch spacing/rotation, and bed temperature.

- LOM (Laminated Object Manufacturing): Sheets are bonded and cut per layer. Configurable cut speed/power/margin, bonding temperature/pressure/time, seal contour, and cut mode. Requires a Lua export script.

- TDP (Tape Deposition Process / Binder Jetting): Powder bed + liquid binder. Configurable head count, drop spacing, binder saturation, curing time, bed temperature, and binder mode. Optional spiral outer contour mode. Requires a Lua export script.

- WAAM (Wire Arc Additive Manufacturing): Deposits metal bead-by-bead using welding processes. Outputs robot language programs (ABB/KUKA/FANUC) rather than layer zips. Configurable wire feed speed, arc current/voltage, shielding gas flow, material/process/protection/gas, interpass temperature, robot controller type, and optional custom path generator. Spiral outer-wall deposition mode is supported.

```mermaid
flowchart TD
Start(["Start"]) --> Choose["Choose Process"]
Choose --> |FDM| FDM["FDM: Filament extrusion<br/>G-code output"]
Choose --> |SLA| SLA["SLA: Resin curing<br/>Layer images zip"]
Choose --> |SLS| SLS["SLS: Powder sintering<br/>Lua export required"]
Choose --> |LOM| LOM["LOM: Sheet bonding/cutting<br/>Lua export required"]
Choose --> |TDP| TDP["TDP: Binder jetting<br/>Lua export required"]
Choose --> |WAAM| WAAM["WAAM: Metal deposition<br/>Robot program output"]
FDM --> Params["Configure process parameters"]
SLA --> Params
SLS --> Params
LOM --> Params
TDP --> Params
WAAM --> Params
Params --> Run["Run pipeline (sync/async)"]
Run --> Result["Receive result struct"]
```

### Mesh Processing Concepts
HsBaSlicer separates mesh representation, topology reconstruction, and planar slicing:

- IModel: Abstract interface for loading, saving, transforming, querying bounding boxes/volume, and accessing triangle meshes.
- FullTopoModel: Reconstructs full topology (vertices, edges, faces) for slicing; supports safe/unsafe slicing, fast slicing, Euler characteristic checks, and Lua-driven slicing.
- mesh_slice: Provides safe/unsafe slicing, Lua slicing, normalization of unsafe polygons, reusable topology building (`BuildSliceTopology`), and single-layer slicing from prebuilt topology (`SliceLayer`).
- FloatPolygons: Defines double-precision polygon types and operations (simplify, union, intersection, difference, XOR, area, shape generators, integer/double conversion).

```mermaid
classDiagram
class IModel {
+Load(fileName) bool
+Save(fileName, format) bool
+Translate(translation) void
+Rotate(rotation) void
+Scale(scale) void
+Scale(vector_scale) void
+Transform(transform) void
+BoundingBox(min, max) void
+Volume() float
+TriangleMesh() pair
}
class FullTopoModel {
+CheckTopo() bool
+EulerCharacteristic() int
+Slice(height, tolerance) Polygons
+UnSafeSlice(height, tolerance) UnSafePolygons
+SliceFast(height) Polygons
+SliceLua(script, height) Polygons
}
class FloatPolygons {
+MakeSimple(poly) PolygonsD
+Union(left, right) PolygonsD
+Intersection(left, right) PolygonsD
+Difference(left, right) PolygonsD
+Xor(left, right) PolygonsD
+Area(poly) double
+Integerization(poly) Polygon
+UnIntegerization(poly) PolygonD
}
IModel <.. FullTopoModel : "consumes"
FullTopoModel --> FloatPolygons : "produces"
```

Validation and topology:
- `FullTopoModel::CheckTopo` validates topological completeness; incomplete models may affect algorithms.
- `EulerCharacteristic` helps detect holes or non-manifold conditions.
- `NormalizeUnSafePolygons` filters open polylines and non-simple polygons, converting integer coordinates to double precision.

Complexity considerations:
- Rebuilding topology per layer is O(total_faces); use `BuildSliceTopology` once and `SliceLayer` per layer for multi-layer efficiency.

### Pipeline Architecture Principles
Stage composition:
- FDM: Preprocess -> Slice -> Support -> Fill -> Path Generation.
- SLA: Preprocess -> Slice -> Floor -> Support -> Export (zip).
- SLS/LOM/TDP: Preprocess -> Slice -> Export (Lua-driven).
- WAAM: Preprocess -> Slice -> Robot path export.

Parameter passing:
- Each process uses a C-compatible config struct defined in `pipelinetypes/pipeline_types.h`.
- Default initializers set sensible defaults; clients modify fields before calling run functions.
- Results are returned via typed result structs containing success flags, layer counts, output paths/content, error messages, and elapsed time.

Event handling:
- Progress callbacks report percentage and stage descriptions.
- Async variants accept result callbacks to receive completion asynchronously.

```mermaid
flowchart TD
A["Create default config"] --> B["Set model_name/model_path"]
B --> C["Adjust process-specific parameters"]
C --> D{"Sync or Async?"}
D --> |Sync| E["Run pipeline(config, callback)"]
D --> |Async| F["Run pipeline_async(config, callback, result_callback)"]
E --> G["Handle result struct"]
F --> G
G --> H["Free result memory"]
```

### Configuration System Design
Structured parameters:
- Each process has a dedicated config struct (e.g., `HsBaFdmPipelineConfig_t`, `HsBaSlaPipelineConfig_t`, etc.) with clearly documented fields and defaults.
- Default initializers provide consistent baseline values; clients override only what they need.

Reflection and introspection:
- Static reflection utilities enable compile-time introspection of classes, fields, and methods without runtime type information.
- Concepts enforce constraints on types used throughout the system (streams, strings, allocators, arithmetic operations).

```mermaid
flowchart TD
Def["Define Struct Fields"] --> Reflect["Static Reflection Macros<br/>FieldInfo/MethodInfo"]
Reflect --> Validate["Concepts Enforce Constraints"]
Validate --> Serialize["Serialization/Config Mapping"]
Serialize --> Runtime["Runtime Config Usage"]
```

Practical example:
- For FDM, set `layer_height`, `fill_spacing`, `wall_count`, `support_pattern`, `line_width`, `print_speed`, and `output_path`; then call `HsBaRunFdmPipeline`.
- For SLA, set `layer_height`, `bottom_exposure_time`, `floor_raft_offset`, `image_type`, and `output_path`; then call `HsBaRunSlaPipeline`.
- For SLS/LOM/TDP, ensure `export_lua_script` is provided; configure process-specific parameters; then call respective run functions.
- For WAAM, set `material`, `welding_process`, `robot_type`, and optionally `path_lua_script`; then call `HsBaRunWaamPipeline`.

### C++20 Concepts, Coroutines, and Template Metaprogramming
Type safety with concepts:
- Concepts define requirements for streams, strings, allocators, arithmetic operations, and pointer-like types.
- They improve compile-time diagnostics and reduce boilerplate.

Coroutine-based async operations:
- `Task<T, Executor>` encapsulates asynchronous computations with executors (`NoopExecutor`, `AsyncExecutor`) and awaiters.
- Supports chaining (`then`, `catching`, `finally`), completion callbacks, and exception propagation.
- Custom allocator tasks allow fine-grained memory control.

Template metaprogramming patterns:
- Static reflection utilities provide field/method introspection via templates and tuples.
- Concept-based constraints guide generic programming across the codebase.

```mermaid
classDiagram
class IExecutor {
+execute(func) void
}
class NoopExecutor {
+execute(func) void
}
class AsyncExecutor {
+execute(func) void
}
class Task~T, Executor~ {
+get_result() T
+then(func) Task&
+catching(func) Task&
+finally(func) Task&
}
class TaskAwaiter~T, Executor~ {
+await_ready() bool
+await_suspend(handle) void
+await_resume() T
}
IExecutor <|-- NoopExecutor
IExecutor <|-- AsyncExecutor
TaskAwaiter~T, Executor~ --> Task~T, Executor~ : "awaits"
```

Practical example:
- Use `Task<void, AsyncExecutor>` to run long-running slicing steps off the UI thread.
- Chain `.then(...)` to continue processing after slicing completes.
- Use `.catching(...)` to handle exceptions gracefully.
- Use `.finally(...)` to release resources or update progress.

### Practical Slicing Workflow Example
End-to-end FDM workflow:
1. Create default FDM config and set model name/path.
2. Adjust layer height, fill spacing, wall count, support pattern, line width, print speed, and output path.
3. Call `HsBaRunFdmPipeline` synchronously or `HsBaRunFdmPipelineAsync` asynchronously.
4. Receive result struct with G-code content or exported file path.
5. Free result memory using `HsBaFreePipelineResult`.

```mermaid
sequenceDiagram
participant App as "Application"
participant FDM as "FDM Pipeline"
participant Pre as "Preprocess"
participant Slice as "Slice"
participant Path as "Path Generation"
App->>FDM : HsBaRunFdmPipeline(config, callback)
FDM->>Pre : Load/Transform model
Pre-->>FDM : Model ready
FDM->>Slice : Slice layers
Slice-->>FDM : Polygons per layer
FDM->>Path : Generate G-code
Path-->>App : Result struct
```

## Dependency Analysis
High-level dependencies:
- `DllHsBaSlicer` depends on `pipelinetypes` for C-compatible configs/results.
- `LibHsBaSlicer` depends on `base` (IModel, concepts, coroutines), `meshmodel` (FullTopoModel), and `2D` (FloatPolygons).
- Process pipelines compose preprocessing, slicing, support, fill, floor, and export/path stages.

```mermaid
graph TB
Dll["DllHsBaSlicer"] --> Types["pipelinetypes"]
Dll --> Lib["LibHsBaSlicer"]
Lib --> Base["base"]
Lib --> Mesh["meshmodel"]
Lib --> TwoD["2D"]
Base --> Concepts["concepts.hpp"]
Base --> Coroutine["coroutine.hpp"]
Base --> Reflect["static_reflect.hpp"]
Mesh --> Topo["FullTopoModel.hpp"]
TwoD --> Poly["FloatPolygons.hpp"]
```

## Performance Considerations
- Reuse topology: Build `FullTopoModel` once with `BuildSliceTopology` and slice repeatedly with `SliceLayer` to avoid O(total_faces) rebuilds per layer.
- Prefer safe slicing for surface-forming processes (SLA) and unsafe slicing only when necessary for material-fed processes.
- Use double-precision polygons (`PolygonD`, `PolygonsD`) for accurate geometry operations; convert to integer only when required by downstream tools.
- Offload heavy work to coroutines with `AsyncExecutor` to keep UI responsive.
- Minimize allocations by reusing buffers and leveraging concept-constrained generics.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Invalid model format or duplicate model names: Ensure unique model names and supported formats when loading models.
- Open contours or non-simple polygons: Use `NormalizeUnSafePolygons` to filter and clean slices; prefer safe slicing when closed contours are required.
- Missing Lua export scripts: SLS/LOM/TDP require `export_lua_script`; ensure it is provided and points to a valid script.
- Memory leaks: Always free result structs using the corresponding `HsBaFree*PipelineResult` function.
- Asynchronous errors: Use `.catching(...)` on coroutine tasks to handle exceptions and log meaningful messages.

## Conclusion
HsBaSlicer combines robust 3D printing process support, rigorous mesh processing, and a flexible pipeline architecture. By leveraging C++20 concepts, coroutines, and static reflection, it delivers type safety, performance, and extensibility. The structured configuration system and clear separation of concerns make it suitable for both research and production slicing workflows.

[No sources needed since this section summarizes without analyzing specific files]