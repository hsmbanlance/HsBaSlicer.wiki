# Core Modules

## Update Summary
**Changes Made**
- Added new Job Control System section documenting non-blocking pipeline execution, cooperative cancellation, and structured progress callbacks.
- Added Geometry Export and Visualization section covering per-layer geometry snapshots, continuous spiral path export, and process-wide snapshot pool.
- Added Progress Stage System section documenting stage classification, stable identifiers, and GUI integration.
- Updated Pipeline Execution section to reflect enhanced REST API integration with non-blocking operations.
- Enhanced Architecture Overview diagrams to include new core modules.
- Updated Dependency Analysis to show relationships between new components.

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
This document describes HsBaSlicer's core modules with a focus on the Foundation Layer, 2D Geometry Engine, Mesh Processing, Support Structure System, Path Generation, Core Library API, and the newly added Job Control System, Geometry Export capabilities, Progress Stage System, and enhanced Pipeline Execution infrastructure. It explains implementation details, interfaces, configuration options, usage patterns, relationships between modules, performance considerations, and common integration patterns. The content is grounded in the actual source files referenced below.

## Project Structure
The core modules are organized into layered components:
- Foundation Layer (base/): core data structures, memory management, threading, template utilities, base interfaces, and parallel execution helpers.
- 2D Geometry Engine (2D/): polygon types, boolean operations, hull computation, and fill algorithms.
- Mesh Processing (meshmodel/, preprocess/): model loading, topology reconstruction, and geometric analysis.
- Support Structure System (support/): overhang detection and support generation for FDM/SLA.
- Path Generation (paths/, LibHsBaSlicer/Path/): G-code generation, robot paths, optimization, and spiral path generation.
- Core Library API (LibHsBaSlicer/): main slicing pipeline orchestration and public C++ API.
- Job Control System (DllHsBaSlicer/): non-blocking job execution, cooperative cancellation, and structured progress reporting.
- Geometry Export System (DllHsBaSlicer/): per-layer geometry snapshots, continuous path export, and process-wide snapshot pooling.
- Progress Stage System (DllHsBaSlicer/): stage classification, stable identifiers, and GUI integration.
- Enhanced Pipeline Execution (restapi/): REST API integration with non-blocking operations and job management.

```mermaid
graph TB
subgraph "Foundation Layer"
Base["base/*"]
end
subgraph "2D Geometry Engine"
D2["2D/*"]
end
subgraph "Mesh Processing"
Mesh["meshmodel/*"]
Pre["preprocess/*"]
end
subgraph "Support System"
Sup["support/*"]
end
subgraph "Path Generation"
Paths["paths/*"]
LPath["LibHsBaSlicer/Path/*"]
end
subgraph "Job Control System"
JobCtrl["DllHsBaSlicer/job_control.*"]
Progress["DllHsBaSlicer/progress_stage.*"]
end
subgraph "Geometry Export System"
GeoExport["DllHsBaSlicer/geometry_export.h"]
GeoStore["DllHsBaSlicer/geometry_store.*"]
end
subgraph "Enhanced Pipeline Execution"
RestApi["restapi/*"]
end
Base --> D2
Base --> Mesh
Base --> Paths
Base --> JobCtrl
Base --> RestApi
D2 --> Mesh
D2 --> Sup
D2 --> Paths
Mesh --> Sup
Mesh --> LPath
Sup --> LPath
Paths --> LPath
JobCtrl --> GeoStore
JobCtrl --> Progress
RestApi --> JobCtrl
RestApi --> GeoStore
```

## Core Components
This section summarizes the foundational building blocks that underpin all higher-level modules.

- IModel interface: defines load/save, transformations, bounding box, volume, and triangle mesh access; also exposes C ABI structs for vectors, quaternions, matrices, and polygons.
- Memory pools: MemoryPool and StaticMemoryPool provide fixed-size allocators with thread-safe allocation/deallocation and object construction helpers.
- NamedObjectPool: manages named shared objects with capacity limits, inactive cleanup, and concurrent access via shared_mutex.
- ThreadPool: worker-thread pool with task submission, futures, active/pending counters, WaitAll, and optional coroutine executor integration.
- Parallel execution helpers: Process-wide ThreadPool with ResolvePipelineThreads, ParallelForLayers, and ParallelMap for layer-parallel processing.
- Template utilities: compile-time string handling, enum name conversion, named pointers, Y combinator, formatter specialization, and other modern C++ helpers.

Key responsibilities and usage patterns:
- Use IModel as the abstraction for any 3D model type consumed by preprocessing and slicing.
- Prefer MemoryPool/StaticMemoryPool for high-frequency allocations within tight loops to reduce heap churn.
- Use NamedObjectPool to manage reusable models or intermediate results across pipeline stages.
- Offload CPU-bound tasks to ThreadPool; use ThreadPoolExecutor when integrating coroutines.
- Leverage template utilities for safe, fast, and readable code (e.g., TemplateString, EnumName).

## Architecture Overview
The slicing pipeline flows from model input through geometry processing, support generation, and path generation to final output, now enhanced with non-blocking job control, structured progress reporting, and geometry visualization capabilities.

```mermaid
sequenceDiagram
participant App as "Application"
participant Loader as "ModelLoader"
participant Model as "IModel"
participant Topo as "FullTopoModel"
participant Fill as "PolygonFill"
participant Support as "Support Generators"
participant Gen as "Path Generator"
participant JobCtrl as "Job Control"
participant GeoStore as "Geometry Store"
participant Out as "IPath Implementations"
App->>Loader : LoadModel(name, filePath)
Loader-->>App : shared_ptr<IModel>
App->>JobCtrl : HsBaSubmitJob(config, callbacks)
JobCtrl->>Topo : Construct(model)
JobCtrl->>Topo : Slice(height)
Topo-->>JobCtrl : Polygons
JobCtrl->>Fill : Generate fills/outlines
Fill-->>JobCtrl : Polygons
JobCtrl->>Support : Generate(current_layer, prev_layer, layer_height, config)
Support-->>JobCtrl : PolygonsD
JobCtrl->>Gen : GenerateGCodePath / V2 / Spiral
Gen-->>JobCtrl : GCodePath / PointsPath
JobCtrl->>GeoStore : CaptureLayerGeometry(outlines, fills, supports, zs, path_xyz)
GeoStore-->>JobCtrl : geometry_id
JobCtrl->>Out : Save / ToString (with Lua post-processing)
Out-->>App : File / String
```

## Detailed Component Analysis

### Foundation Layer (base/)
The Foundation Layer provides the primitives and infrastructure used throughout the system.

- IModel interface:
  - Responsibilities: file I/O, transforms, bounding box/volume, triangle mesh extraction.
  - C ABI: vector/quaternion/matrix/polygon structs for cross-language interoperability.
  - Usage: implementers include IglModel, OcctModel, OpenVdbModel; consumers call Load/Save/TriangleMesh.

- Memory management:
  - MemoryPool<T, PoolSize>: per-instance fixed-size allocator with mutex protection; supports construct/destroy and rebind.
  - StaticMemoryPool<T, PoolSize>: static shared pool with global buffer; useful for process-wide pooling.
  - NamedObjectPool<T, MaxSize>: named shared-object registry with capacity control and inactive cleanup.

- Threading and parallel execution:
  - ThreadPool: worker threads, submit(), PendingTasks(), ActiveTasks(), WaitAll(); exception-safe task execution.
  - ThreadPoolExecutor: coroutine executor adapter with default pool fallback.
  - Parallel helpers: Process-wide PipelinePool() with ResolvePipelineThreads(), ParallelForLayers(), ParallelMap() for layer-parallel processing.

- Template utilities:
  - TemplateString: fixed-size string with conversions, split, case transforms, formatting.
  - Enum utilities: EnumName, EnumFromName, AllValidEnum with range validation.
  - NamedPtr/NamedRawPtr: debuggable pointer wrappers with compile-time names.
  - YCombinator, MakeNonCopyableArray, std::formatter specialization.

```mermaid
classDiagram
class IModel {
+Load(fileName) bool
+Save(fileName, format) bool
+Translate(translation) void
+Rotate(rotation) void
+Scale(scale) void
+Transform(transform) void
+BoundingBox(min, max) void
+Volume() float
+TriangleMesh() pair
}
class MemoryPool {
+allocate(n) pointer
+deallocate(p, n) void
+construct(p, args) void
+destroy(p) void
+max_size() size_type
}
class StaticMemoryPool {
+allocate(n) pointer
+deallocate(p, n) void
+UsedCount() size_t
}
class NamedObjectPool {
+emplace(name, args) ObjectPtr
+insert(name, ptr) ObjectPtr
+get(name) ObjectPtr
+remove(name) bool
+Cleanup() size_t
+GetNames() vector
}
class ThreadPool {
+submit(f, args) future
+PendingTasks() size_t
+ActiveTasks() size_t
+WaitAll() void
}
class ParallelHelpers {
+ResolvePipelineThreads() size_t
+ParallelForLayers(total, work, on_progress)
+ParallelMap(total, func) vector
}
IModel <.. FullTopoModel : "consumed by"
NamedObjectPool <.. ModelLoader : "used by"
```

### 2D Geometry Engine (2D/)
The 2D engine provides robust polygon operations built on Clipper2.

- Types and conversions:
  - IntPolygon: Point2, Polygon, Polygons (Clipper2 64-bit integer), simplification, boolean ops, offset, area, point-in-polygon.
  - FloatPolygons: double-precision equivalents (PointD, PolygonD, PolygonsD), shape generators (rectangle, circle, ellipse, regular polygon), text-to-polygons, integerization/un-integerization.

- Boolean logic and offsets:
  - Union, Intersection, Difference, Xor for both single polygons and sets.
  - Offset for inflation/deflation with join/end types.

- Hull computation:
  - ConvexHull and ConcaveHullSimulation for integer, double, and multi-polygon inputs.

- Fill algorithms:
  - OffsetFill, LineFill, SimpleZigzagFill, ZigzagFill.
  - CompositeOffsetFill and HybridFill combining borders and internal fills.
  - LuaCustomFill and LuaCustomFillString for custom fill scripts; RegisterLuaPolygonFillFunctions exposes built-ins to Lua.

```mermaid
flowchart TD
Start(["Input Polygons"]) --> Simplify["MakeSimple / NormalizeToSimplePolygons"]
Simplify --> BoolOps{"Boolean Operation?"}
BoolOps --> |Union| U["Union"]
BoolOps --> |Intersection| I["Intersection"]
BoolOps --> |Difference| D["Difference"]
BoolOps --> |Xor| X["Xor"]
BoolOps --> |None| Next["Next"]
U --> Next
I --> Next
D --> Next
X --> Next
Next --> Offset["Offset (inflate/deflate)"]
Offset --> Hull{"Compute Hull?"}
Hull --> |Yes| CH["ConvexHull / ConcaveHullSimulation"]
Hull --> |No| Fill["Generate Fill Patterns"]
CH --> Fill
Fill --> End(["Output Polygons"])
```

### Mesh Processing (meshmodel/, preprocess/)
Mesh processing bridges raw models and slicing-ready geometry.

- FullTopoModel:
  - Rebuilds full topology (vertices, edges, faces) from an IModel or vertex/triangle lists.
  - Provides CheckTopo, EulerCharacteristic, and multiple slicing methods:
    - Safe slice (closed contours only).
    - Unsafe slice (includes open contours).
    - Fast slice (topology-based, throws if incomplete).
    - Lua-assisted slicing with exposed V/E/F arrays and height.

- ModelLoader:
  - Unified loader dispatching to IglModel (mesh formats) or OcctModel (BRep formats).
  - Manages models via NamedObjectPool with configurable capacity.
  - Advanced operations (CGAL/OpenVDB) for thick-solid, boolean ops, point cloud to mesh, merging, downsampling, outlier removal, centroid/normals.

```mermaid
classDiagram
class IModel {
+Load(fileName) bool
+Save(fileName, format) bool
+Translate(translation) void
+Rotate(rotation) void
+Scale(scale) void
+Transform(transform) void
+BoundingBox(min, max) void
+Volume() float
+TriangleMesh() pair
}
class FullTopoModel {
+CheckTopo() bool
+EulerCharacteristic() int
+Slice(height) Polygons
+UnSafeSlice(height) UnSafePolygons
+SliceFast(height) Polygons
+SliceLua(script, height) Polygons
}
class ModelLoader {
+LoadModel(name, filePath) shared_ptr<IModel>
+InsertModel(name, model) shared_ptr<IModel>
+GetModel(name) shared_ptr<IModel>
+RemoveModel(name) void
+ContainsModel(name) bool
+ModelCount() size_t
+GetModelNames() vector
+Cleanup() size_t
}
IModel <|-- FullTopoModel : "consumed by"
NamedObjectPool <.. ModelLoader : "manages"
```

### Support Structure System (support/)
Support generation creates build-friendly structures based on overhang regions.

- FDM strategies:
  - FdmPlaneSupport: columnar supports inflated from overhang areas.
  - FdmTreeSupport: branching tree-like supports grown upward.
  - FdmHoneycombSupport: lightweight honeycomb infill within overhang regions.

- SLA strategy:
  - SlaSacrificialSupport: thin sacrificial columns with tapered diameters.

All strategies implement ISupport.Generate(current_layer, prev_layer, layer_height, config) returning PolygonsD.

```mermaid
classDiagram
class ISupport {
<<interface>>
+Generate(current_layer, prev_layer, layer_height, config) PolygonsD
}
class FdmPlaneSupport {
+Generate(...) PolygonsD
}
class FdmTreeSupport {
+Generate(...) PolygonsD
-GenerateBranches(...) PolygonsD
}
class FdmHoneycombSupport {
+Generate(...) PolygonsD
-GenerateHoneycomb(...) PolygonsD
}
class SlaSacrificialSupport {
+Generate(...) PolygonsD
+Generate(current_layer, prev_layer, layer_height, sla_config) PolygonsD
-SampleSupportPoints(...) PolygonsD
}
ISupport <|-- FdmPlaneSupport
ISupport <|-- FdmTreeSupport
ISupport <|-- FdmHoneycombSupport
ISupport <|-- SlaSacrificialSupport
```

### Path Generation (paths/, LibHsBaSlicer/Path/)
Path generation converts 2D slices into printable toolpaths and outputs.

- IPath interface:
  - Abstract base for output products (points, layers, images, robot, G-code).
  - Supports Save/ToString with inline or file-based Lua post-processing.

- Path generator API:
  - FdmPathConfig: layer height, line width, speeds, extrusion multiplier, units.
  - LayerPathData: outlines, fills, supports, z-height per layer.
  - Functions:
    - GenerateGCodePath: returns PointsPath.
    - GenerateGCodePathV2: returns GCodePath with printer config.
    - GenerateGCodePathSpiral: continuous helical wall for vase mode.
    - PolygonsToGPoints: helper converting PolygonsD to G-point sequences.

- Spiral path generation:
  - SpiralPoint: x,y,z coordinates for continuous deposition path.
  - SpiralizeOuterWall: builds continuous helical outer-wall path from per-layer closed contours.
  - Deterministic algorithm selecting largest area closed contour per layer with aligned seams.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Gen as "Path Generator"
participant GP as "GCodePath"
participant PP as "PointsPath"
participant SP as "Spiral Path"
participant Out as "IPath"
Caller->>Gen : GenerateGCodePath(layer_data, config)
Gen-->>Caller : unique_ptr<PointsPath>
Caller->>Gen : GenerateGCodePathV2(layer_data, config, printer_config)
Gen-->>Caller : unique_ptr<GCodePath>
Caller->>SP : SpiralizeOuterWall(layer_sections, layer_zs)
SP-->>Caller : vector<SpiralPoint>
Caller->>Gen : GenerateGCodePathSpiral(outlines, zs, printer_config)
Gen-->>Caller : unique_ptr<GCodePath>
Caller->>Out : Save(path, script, funcName, lua_reg)
Out-->>Caller : File written
```

### Job Control System (DllHsBaSlicer/job_control.*)
The Job Control System provides non-blocking pipeline execution with cooperative cancellation and structured progress reporting.

- HsBaJobHandle: opaque handle representing a submitted pipeline job running on a dedicated library thread.
- Lifecycle states: HSBA_JOB_PENDING, HSBA_JOB_RUNNING, HSBA_JOB_SUCCEEDED, HSBA_JOB_FAILED, HSBA_JOB_CANCELLED.
- Structured progress callback: HsBaProgressCallbackEx with percent, classified stage (HsBaStage_t), and original stage text.
- Completion callback: HsBaJobDoneCallback invoked on the job thread with finished job handle.

Key APIs:
- HsBaSubmitJob: starts pipeline on dedicated thread, copies config including strings, returns job handle.
- HsBaCancelJob: requests cooperative cancellation at next stage/layer checkpoint.
- HsBaWaitJob: blocks until job reaches final state with timeout support.
- HsBaJobGetState: polls current lifecycle state.
- HsBaJobGetProgress: polls progress without installing callback.
- HsBaJobGeometryId: gets geometry snapshot id once job is final.
- HsBaJobCopyResult: copies job result into caller-owned view.
- HsBaReleaseJob: releases job handle reference.

Threading contract:
- Progress and completion callbacks run on job's own thread, never on submitting thread.
- GUI must marshal into UI thread (Qt: signal/slot, wxWidgets: CallAfter).
- Lifetime contract: job holds two references (running work + caller); completion callback drops library reference.

```mermaid
classDiagram
class HsBaJob {
+refs atomic<int>
+state atomic<int>
+percent atomic<int>
+stage atomic<int>
+geometry_id atomic<long long>
+cancel atomic<bool>
+kind HsBaPipelineKind
+config ConfigClone
+on_progress HsBaProgressCallbackEx
+on_done HsBaJobDoneCallback
+succeeded bool
+total_layers int
+elapsed_seconds double
+inline_content string
+output_path string
+error_message string
}
class ConfigClone {
+Build(source, fields, cancel_flag)
+BuildFileTransfer(source, cancel_flag)
+Get() void*
+Reset() void
}
HsBaJob --> ConfigClone : owns
```

### Geometry Export System (DllHsBaSlicer/geometry_export.h, geometry_store.*)
The Geometry Export System provides per-layer geometry snapshots and continuous path export capabilities.

- HsBaRing: planar ring with point_count, interleaved xy coordinates, and closed flag.
- HsBaLayerGeometry: complete layer geometry with outlines, fills, supports, bounds, and metadata.
- HsBaGeometryPath: continuous 3D polyline with xyz triples, bounds, and z-range.

Process-wide snapshot pool:
- GeometrySnapshot: contains kind, outlines/fills/supports per layer, zs heights, bounds, and path_xyz.
- PoolEntry: snapshot with reference count and insertion sequence for LRU eviction.
- HSBA_GEOMETRY_POOL_MAX environment variable controls pool capacity (default 4).

Key APIs:
- HsBaGeometryLayerCount: gets layer count for snapshot.
- HsBaGetLayerGeometry: exports one layer geometry into allocated block.
- HsBaFreeLayerGeometry: frees layer geometry block.
- HsBaGeometryPathPointCount: gets continuous path point count.
- HsBaGetGeometryPath: exports continuous path into allocated block.
- HsBaFreeGeometryPath: frees path block.
- HsBaRetainGeometrySnapshot: pins snapshot to prevent recycling.
- HsBaReleaseGeometrySnapshot: unpins snapshot for recycling.

Memory contract:
- Single malloc block per exported structure with internal pointers.
- Host must call matching free function once per export.
- Snapshot lifetime tied to geometry_id and reference counting.

```mermaid
classDiagram
class GeometrySnapshot {
+kind HsBaPipelineKind
+outlines vector<PolygonsD>
+fills vector<PolygonsD>
+supports vector<PolygonsD>
+zs vector<double>
+bounds vector<BoundsD>
+path_xyz vector<double>
}
class PoolEntry {
+snapshot GeometrySnapshot
+refs int
+seq long long
}
class GeometryStore {
+CaptureLayerGeometry(kind, outlines, fills, supports, zs, path_xyz) long long
+SnapshotLayerCount(geometry_id) int
+ExportLayerGeometry(geometry_id, layer_index, out) int
+PathPointCount(geometry_id) int
+ExportGeometryPath(geometry_id, out) int
+RetainSnapshot(geometry_id) long long
+ReleaseSnapshot(geometry_id) void
}
GeometryStore --> GeometrySnapshot : manages
GeometryStore --> PoolEntry : stores in pool
```

### Progress Stage System (DllHsBaSlicer/progress_stage.*)
The Progress Stage System translates pipeline progress text into stable stage identifiers for GUI integration.

- HsBaStage_t enumeration: stable stage values from HSBA_STAGE_UNKNOWN to HSBA_STAGE_CANCELLED.
- Stage classification table: exact-match rules and prefix rules mapping human-readable text to stages.
- Stable identifiers: snake_case stage names and localized display labels.

Key APIs:
- HsBaStageFromText: classifies progress stage text to HsBaStage_t.
- HsBaStageName: returns stable snake_case identifier for stage.
- HsBaStageLabel: returns English display label for stage.

Classification rules:
- Exact matches: "Loading model", "Slicing", "Generating floor", etc.
- Prefix matches: "Slicing layer...", "Exporting...", "Writing..."
- Unknown text maps to HSBA_STAGE_UNKNOWN with "unknown" name.

```mermaid
flowchart TD
Input["Progress Text"] --> Normalize["Normalize Text"]
Normalize --> ExactMatch{"Exact Match?"}
ExactMatch --> |Yes| Classify["Classify Stage"]
ExactMatch --> |No| PrefixMatch{"Prefix Match?"}
PrefixMatch --> |Yes| Classify
PrefixMatch --> |No| Unknown["HSBA_STAGE_UNKNOWN"]
Classify --> Output["HsBaStage_t Result"]
Unknown --> Output
```

### Enhanced Pipeline Execution (restapi/)
The Enhanced Pipeline Execution layer provides REST API integration with non-blocking operations and comprehensive job management.

- SliceOutcome: normalized view of any pipeline result with success, layers, output paths, timing, and geometry_id.
- JobManager: thread-safe job queue with fixed worker pool, status/result lookups, and cancellation support.
- PipelineExecutor: kind-dispatched wrapper over DllHsBaSlicer C ABI with config creation, sync run, and result management.

Key features:
- Non-blocking job submission with worker thread pool.
- Cooperative cancellation through atomic flags.
- Structured progress reporting with stage classification.
- Geometry snapshot integration for visualization.
- Terminal state observation and cleanup.

Configuration extensions:
- capture_geometry: enables per-layer geometry capture.
- cancel_flag: points to std::atomic<bool> for cooperative cancellation.
- gcode_thumbnails: embeds model projection previews in G-code headers.

```mermaid
classDiagram
class SliceOutcome {
+success int
+total_layers int
+output_path string
+inline_content string
+error_message string
+elapsed_seconds double
+files_transferred int
+total_files int
+geometry_id long long
+cancelled int
}
class JobManager {
+Submit(kind, config, arena, preallocated_id) string
+Status(id, out) bool
+Outcome(id, out) bool
+Cancel(id) CancelResult
+List(state_filter, offset, limit) vector<JobStatusView>
+WorkerLoop() void
+Execute(job) void
}
class PipelineExecutor {
+CreateDefaultConfig(kind) void*
+DestroyConfig(kind, config) void
+SetCaptureGeometry(kind, config, enabled) void
+SetCancelFlag(kind, config, flag) void
+RunPipeline(kind, config, callback, user_data) SliceOutcome
}
JobManager --> PipelineExecutor : uses
PipelineExecutor --> SliceOutcome : produces
```

### Core Library API (LibHsBaSlicer/)
The Core Library API exposes the slicing pipeline orchestration and key algorithms as stable C++ entry points.

- Path generation functions:
  - GenerateGCodePath, GenerateGCodePathV2, GenerateGCodePathSpiral, PolygonsToGPoints.
  - Configuration via FdmPathConfig and GCodePrinterConfig.

- Integration patterns:
  - Build LayerPathData from FullTopoModel slices and PolygonFill outputs.
  - Call path generator to obtain GCodePath/PointsPath.
  - Use IPath Save/ToString with optional Lua post-processing for customization.

## Dependency Analysis
The following diagram shows how modules depend on each other, including the new core modules:

```mermaid
graph LR
Base["base/*"] --> D2["2D/*"]
Base --> Mesh["meshmodel/*"]
Base --> Paths["paths/*"]
Base --> JobCtrl["DllHsBaSlicer/job_control.*"]
Base --> RestApi["restapi/*"]
D2 --> Mesh
D2 --> Sup["support/*"]
D2 --> Paths
Mesh --> Sup
Mesh --> LPath["LibHsBaSlicer/Path/*"]
Sup --> LPath
Paths --> LPath
JobCtrl --> GeoStore["DllHsBaSlicer/geometry_store.*"]
JobCtrl --> Progress["DllHsBaSlicer/progress_stage.*"]
RestApi --> JobCtrl
RestApi --> GeoStore
```

## Performance Considerations
- Use Fixed-size Pools:
  - Prefer MemoryPool/StaticMemoryPool for short-lived, high-volume allocations to avoid frequent heap operations.
  - Use StaticMemoryPool when a process-wide pool is appropriate.

- Concurrency:
  - Offload heavy computations (e.g., boolean ops, fill generation, slicing) to ThreadPool.
  - Use ThreadPoolExecutor for coroutine-based pipelines where available.
  - Leverage ParallelForLayers and ParallelMap for layer-parallel processing.

- 2D Operations:
  - Simplify polygons before boolean operations to reduce complexity.
  - Choose appropriate epsilon values for MakeSimple to balance accuracy and speed.

- Mesh Processing:
  - Validate topology with CheckTopo and consider EulerCharacteristic to detect issues early.
  - Use SliceFast when topology is known to be complete to avoid rebuild overhead.

- Path Generation:
  - Tune FdmPathConfig (layer height, line width, speeds) to balance print quality and time.
  - For vase-mode prints, prefer GenerateGCodePathSpiral to minimize travel and improve continuity.

- Job Control:
  - Use non-blocking HsBaSubmitJob for responsive applications.
  - Implement proper callback marshalling to UI threads.
  - Use cooperative cancellation at natural checkpoints.

- Geometry Export:
  - Enable capture_geometry only when needed to avoid memory overhead.
  - Manage snapshot lifecycle with Retain/Release to control pool usage.
  - Monitor HSBA_GEOMETRY_POOL_MAX to prevent excessive memory consumption.

## Troubleshooting Guide
Common issues and resolutions:

- Model loading failures:
  - Ensure supported formats and correct extensions; ModelLoader dispatches to IglModel/OcctModel based on extension.
  - Verify USE_OCCT/USE_CGAL/USE_OPENVDB flags match compiled features.

- Topology errors:
  - Call FullTopoModel::CheckTopo; odd or >2 Euler characteristic indicates non-manifold geometry.
  - Repair meshes upstream or simplify polygons before slicing.

- Support generation problems:
  - Adjust SupportConfig parameters (overhang thresholds, spacing, diameter) for better coverage.
  - For SLA, tune tip/base diameters and sampling spacing.

- Path generation anomalies:
  - Validate LayerPathData consistency (outlines/fills/supports sizes and Z heights).
  - Use PolygonsToGPoints to inspect generated points and ensure expected extrude/travel states.

- Lua post-processing:
  - Provide valid script paths and function names; register additional functions via lua_reg callbacks.

- Job control issues:
  - Ensure proper callback marshalling to UI threads (Qt signals/slots, wxWidgets CallAfter).
  - Handle cooperative cancellation gracefully; cancellation occurs at natural checkpoints.
  - Properly release job handles to prevent memory leaks.

- Geometry export problems:
  - Verify capture_geometry was enabled during job submission.
  - Check geometry_id validity and snapshot availability.
  - Manage snapshot lifecycle with Retain/Release to prevent premature recycling.

- Progress stage classification:
  - Unknown stages map to HSBA_STAGE_UNKNOWN; update classification table for new stage texts.
  - Use HsBaStageName and HsBaStageLabel for consistent GUI presentation.

## Conclusion
HsBaSlicer's core modules form a cohesive, extensible architecture with significant enhancements:
- The Foundation Layer supplies robust abstractions, utilities, and parallel execution infrastructure.
- The 2D Geometry Engine delivers precise polygon operations and fills.
- Mesh Processing reconstructs topology and prepares models for slicing.
- The Support System generates practical structures for FDM/SLA.
- Path Generation translates slices into efficient toolpaths and outputs, including continuous spiral paths.
- The Core Library API ties these pieces together with clear, configurable entry points.
- The Job Control System provides non-blocking execution, cooperative cancellation, and structured progress reporting.
- The Geometry Export System enables per-layer visualization and continuous path inspection.
- The Progress Stage System offers stable stage classification for GUI integration.
- The Enhanced Pipeline Execution integrates REST API with comprehensive job management.

By leveraging the documented interfaces, configuration options, and integration patterns, developers can build reliable, high-performance slicing pipelines tailored to their workflows, with modern non-blocking operation patterns and rich visualization capabilities.