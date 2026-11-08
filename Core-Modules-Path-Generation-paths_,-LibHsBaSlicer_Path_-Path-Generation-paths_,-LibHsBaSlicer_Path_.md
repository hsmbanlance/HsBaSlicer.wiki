# Path Generation (paths/, LibHsBaSlicer/Path/)

## Update Summary
**Changes Made**   
- Added new section on Continuous Toolpath Export and Spiral Visualization Support
- Enhanced G-code generation documentation with Base64-encoded PNG thumbnail embedding
- Updated geometry snapshot system to include continuous path data for spiral runs
- Added REST API endpoint documentation for continuous toolpath access
- Expanded troubleshooting guide with parallel processing and thumbnail-related issues
- Updated performance considerations to reflect enhanced visualization capabilities

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Continuous Toolpath Export and Spiral Visualization](#continuous-toolpath-export-and-spiral-visualization)
6. [G-code Thumbnail Generation System](#g-code-thumbnail-generation-system)
7. [Concurrent Layer Processing Architecture](#concurrent-layer-processing-architecture)
8. [Detailed Component Analysis](#detailed-component-analysis)
9. [Dependency Analysis](#dependency-analysis)
10. [Performance Considerations](#performance-considerations)
11. [Troubleshooting Guide](#troubleshooting-guide)
12. [Conclusion](#conclusion)
13. [Appendices](#appendices)

## Introduction
This document explains the Path Generation module that combines the `paths/` and `LibHsBaSlicer/Path/` directories. It covers:
- The G-code generation system for FDM printers with concurrent layer processing.
- Robot path output for ABB, KUKA, and FANUC industrial robots.
- Weld robot path generation for WAAM and other additive welding processes.
- Path optimization algorithms for reducing travel distance and improving print quality.
- **Enhanced spiral/vase mode support through continuous helical outer-wall generation with visualization capabilities**.
- **Base64-encoded PNG thumbnail generation for model projections embedded in G-code headers**.
- The relationship between 2D slice contours and 3D toolpaths.
- Parameter tuning for materials and geometries.
- Export formats and integration with the overall slicing pipeline.
- **ParallelMapLayers-based concurrent processing for significantly improved serialization performance on large models**.

The module is designed so that 2D polygon slices can be converted into executable machine instructions, whether those are G-code for desktop printers or robot programs for industrial equipment, with modern parallel processing capabilities and enhanced visualization features for optimal performance.

## Project Structure
The Path Generation module is split into two complementary layers:

- `paths/`: Core path data structures and format-specific exporters.
  - Abstract interface and base types.
  - Layer-based, point-based, image-based, robot-based, weld-robot-based, and G-code path classes.
- `LibHsBaSlicer/Path/`: High-level APIs used by pipelines and scripts.
  - FDM path generation API with parallel processing.
  - Region-based path optimizer.
  - Spiral/vase wall generator.
  - SLS and WAAM export packages.
- `DllHsBaSlicer/`: Enhanced geometry snapshot system with continuous path support.
  - Geometry snapshot pool with reference counting.
  - C ABI for continuous toolpath access.
  - G-code thumbnail generation and embedding.

```mermaid
graph TB
subgraph "paths/"
IP["IPath.hpp"]
LP["LayersPath<br/>per-layer polygons"]
PP["PointsPath<br/>G-point sequence"]
GP["GCodePath<br/>multi-firmware G-code<br/>with thumbnails"]
RP["RobotPath<br/>ABB/KUKA/FANUC"]
WRP["WeldRobotPath<br/>weld parameters"]
IMP["ImagesPath<br/>config + images"]
end
subgraph "LibHsBaSlicer/Path/"
PG["path_generator.hpp<br/>FDM G-code API<br/>with ParallelMapLayers"]
PO["path_optimizer.hpp<br/>RegionPathOptimizer"]
SP["spiral_path.hpp<br/>SpiralizeOuterWall"]
SLSE["sls_export.hpp<br/>SLS package"]
WAE["waam_export.hpp<br/>WAAM package"]
end
subgraph "DllHsBaSlicer/"
GE["geometry_export.h<br/>C ABI for geometry"]
GS["geometry_store.hpp/.cpp<br/>snapshot pool"]
FP["fdm_pipeline.cpp<br/>thumbnail generation"]
WP["waam_pipeline.cpp<br/>continuous path"]
end
subgraph "Base Infrastructure"
PPH["parallel.hpp<br/>ParallelForLayers<br/>ParallelMapLayers"]
TPH["thread_pool.hpp<br/>ThreadPool"]
end
IP --> LP
IP --> PP
IP --> RP
IP --> IMP
LP --> GP
RP --> WRP
PG --> GP
PG --> PP
PO --> LP
SP --> GP
SLSE --> IMP
WAE --> WRP
GE --> GS
FP --> GE
WP --> GE
PPH --> PG
PPH --> GP
TPH --> PPH
```

## Core Components
The Path Generation module centers on a small set of well-defined components:

| Component | Purpose | Key Data | Typical Output |
|---|---|---|---|
| `IPath` | Abstract interface for all path outputs | None directly; defines Save/ToString contracts | File or string in native format |
| `OutPoints3` | 3D output point with planar X/Y and build height Z | `x`, `y`, `z` | Shared coordinate type |
| `LayersPath` | Ordered per-layer polygons plus config | `layerConfig`, `PolygonsD` | Layered geometry |
| `PointsPath` | Ordered G-code motion points | `GPoint[]` | G-code text |
| `GCodePath` | Multi-firmware G-code from layers | `GCodePrinterConfig`, optional continuous wall, thumbnails | Marlin/RepRap/Klipper G-code |
| `RobotPath` | Industrial robot program | `RLPoint[]`, robot brand | ABB/KUKA/FANUC code |
| `WeldRobotPath` | Robot program with welding parameters | `WeldRLPoint[]` | Welding-aware robot code |
| `ImagesPath` | Config sidecar plus named image payloads | `config`, `images map` | Image-oriented export |
| `RegionPathOptimizer` | Region visit-order pre-optimizer | Polygon or fill-result regions | Optimized polygon/fill order |
| `SpiralizeOuterWall` | Continuous helical outer wall | Per-layer closed contours | 3D spiral polyline |
| `WaamRobotPackage` / `SlsPackage` | Pipeline export packages | Contours, heights, settings | Lua-driven export |
| `ParallelMapLayers` | Concurrent layer processing engine | Atomic cursor + ThreadPool | Parallel result vectors |
| `GeometrySnapshot` | Process-wide geometry snapshot pool | Outlines, fills, supports, zs, path_xyz | Reference-counted snapshots |
| `GCodeThumbnail` | Base64-encoded preview image | name, width, height, format, base64, reason | Embedded G-code header comments |

## Architecture Overview
The architecture separates concerns into four layers with integrated parallel processing and enhanced visualization:

1. **Geometry layer**: 2D polygons from slicing (`PolygonsD`) and shared 3D point types.
2. **Path representation layer**: `IPath` subclasses store either layered polygons, point sequences, or robot moves.
3. **Export layer**: Firmware-specific G-code, robot-brand code, or Lua-driven export packages.
4. **Visualization layer**: Geometry snapshot pool with continuous path support and thumbnail generation.
5. **Parallel processing layer**: Process-wide ThreadPool with atomic cursor scheduling for concurrent layer operations.

```mermaid
graph LR
Slice["Slice contours<br/>PolygonsD"] --> Generator["FDM path generator<br/>GenerateGCodePath / V2<br/>with ParallelMapLayers"]
Slice --> Spiral["Spiralizer<br/>SpiralizeOuterWall"]
Generator --> Points["PointsPath"]
Generator --> Layers["LayersPath"]
Spiral --> GCode["GCodePath"]
Layers --> GCode
GCode --> Serial["ToGCode() with<br/>ParallelMapLayers"]
Serial --> Marlin["Marlin G-code"]
Serial --> RepRap["RepRap G-code"]
Serial --> Klipper["Klipper G-code"]
Robot["RobotPath"] --> ABB["ABB code"]
Robot --> KUKA["KUKA code"]
Robot --> FANUC["FANUC code"]
Weld["WeldRobotPath"] --> WeldABB["Welding-aware ABB"]
Weld --> WeldKUKA["Welding-aware KUKA"]
Weld --> WeldFanuc["Welding-aware FANUC"]
PipelinePool["Process-wide ThreadPool"] --> Generator
PipelinePool --> Serial
Thumbnails["Model Thumbnails"] --> GCode
Snapshots["Geometry Snapshots"] --> Visualization["WebUI Visualization"]
```

## Continuous Toolpath Export and Spiral Visualization

**Updated** The Path Generation module now includes comprehensive support for continuous toolpath export and spiral visualization, enabling real-time visualization of spiral/vase mode deposition paths.

### Geometry Snapshot Pool System
The enhanced geometry snapshot system provides process-wide storage for both per-layer geometry and continuous toolpaths:

- **Reference counting**: Each snapshot maintains its own reference count plus host references via `Retain`/`Release`
- **LRU eviction**: Oldest unreferenced snapshots are evicted when pool exceeds `HSBA_GEOMETRY_POOL_MAX` limit
- **Thread safety**: All operations protected by mutex for concurrent access from multiple threads
- **Memory efficiency**: Single malloc block allocation for ring arrays and coordinates

```mermaid
flowchart TD
Capture["CaptureLayerGeometry()"] --> Store["Store outlines/fills/supports/zs/path_xyz"]
Store --> Bounds["Compute layer bounds"]
Bounds --> Pool["Add to process-wide pool"]
Pool --> Evict{"Pool size > max?"}
Evict --> |Yes| LRU["Evict oldest unreferenced snapshot"]
Evict --> |No| ReturnId["Return geometry_id"]
```

### Continuous Path Integration
Spiral runs now publish their continuous helical path alongside per-layer geometry:

- **FDM pipeline**: Generates spiral path via `SpiralizeOuterWall` before capturing geometry
- **WAAM pipeline**: Similar integration for welding applications  
- **TDP pipeline**: Consistent approach across supported processes
- **Path validation**: Only whole xyz triples are exported, ensuring data integrity

### C ABI for Continuous Path Access
New C ABI functions provide safe access to continuous toolpath data:

- `HsBaGeometryPathPointCount()`: Query point count without allocating memory
- `HsBaGetGeometryPath()`: Copy continuous path to caller-allocated buffer
- `HsBaFreeGeometryPath()`: Release allocated path data
- Memory contract: Single malloc block containing flattened x,y,z coordinates

## G-code Thumbnail Generation System

**Updated** The G-code generation system now supports automatic generation and embedding of Base64-encoded PNG thumbnails representing top and side views of the original model mesh.

### Thumbnail Generation Pipeline
The thumbnail system generates preview images from the original model mesh before slicing:

- **Model projection**: Projects triangle mesh to 2D silhouettes for top and side views
- **Image rendering**: Converts polygons to PNG format using rasterization
- **Base64 encoding**: Encodes binary image data for safe embedding in G-code comments
- **Budget management**: Enforces size limits to prevent excessive G-code file growth

```mermaid
sequenceDiagram
participant Model as "Original Model"
participant Proj as "Projection Engine"
participant Render as "Image Renderer"
participant Encode as "Base64 Encoder"
participant GCode as "GCodePath"
Model->>Proj : TriangleMesh()
Proj->>Render : ProjectMeshSilhouette(plane)
Render->>Encode : RenderPolygonsToImageBuffer()
Encode->>GCode : SetThumbnails(thumbs)
GCode->>GCode : GenerateThumbnails()
```

### Error Handling and Fallbacks
The system gracefully handles various failure scenarios:

- **Missing mesh**: Custom or parametric models without triangulation return skip notices
- **Large meshes**: Models exceeding triangle budget return appropriate error messages
- **Rendering failures**: Projection or rasterization errors are captured as reasons
- **Size limits**: Base64 data exceeding budget is replaced with skip notice

### Configuration and Integration
Thumbnail generation is controlled by FDM pipeline configuration:

- `gcode_thumbnails`: Enable/disable thumbnail generation (0=false, 1=true)
- `gcode_thumbnail_size`: Long edge pixel dimension (0=default 256, clamped to [32,512])
- Automatic integration into G-code header comment blocks
- WebUI support for displaying embedded thumbnails

## Concurrent Layer Processing Architecture

**Updated** The Path Generation module now leverages `ParallelMapLayers` for concurrent processing of independent layers, significantly optimizing serialization performance for large models while supporting enhanced visualization features.

### Process-Wide Thread Pool Infrastructure
The parallel infrastructure is built around a process-wide `ThreadPool` singleton accessed via `PipelinePool()`:

- **Single instance**: Created lazily on first use and lives until process exit
- **Dynamic sizing**: Respects `HSBA_PIPELINE_THREADS` environment variable, falls back to hardware concurrency
- **Atomic cursor scheduling**: Workers compete for work items using `std::atomic<int> cursor.fetch_add(1)`
- **Progress reporting**: Main thread polls completion counter every 32 layers for efficient progress updates
- **Exception safety**: Worker exceptions are rethrown via futures on the calling thread

```mermaid
flowchart TD
Start(["ParallelMapLayers call"]) --> Check{"total_layers > 0?"}
Check --> |No| ReturnEmpty["Return empty vector"]
Check --> |Yes| Resolve["ResolvePipelineThreads()"]
Resolve --> CreatePool["PipelinePool() - process-wide singleton"]
CreatePool --> Submit["Submit nthreads worker tasks"]
Submit --> Cursor["cursor = fetch_add(1)"]
Cursor --> Valid{"i < total?"}
Valid --> |Yes| Work["work(i) -> out[i] = result"]
Work --> Done["done++"]
Done --> Cursor
Valid --> |No| Complete["All workers complete"]
Complete --> Wait["Wait for futures.get()"]
Wait --> Progress["on_progress callbacks if provided"]
Progress --> Return["Return ordered results"]
```

### Path Generation Parallelization
Both `GenerateGCodePath` and `GenerateGCodePathV2` utilize `ParallelMapLayers` to parallelize the most computationally intensive parts:

#### GenerateGCodePath Parallelization
- **Per-layer G-point generation**: Outlines, fills, and supports are processed independently
- **Thread-safe assembly**: Results are collected in local vectors then appended to shared `PointsPath`
- **Order preservation**: Final insertion maintains deterministic layer ordering

#### GenerateGCodePathV2 Parallelization  
- **Polygon combination**: Outlines, fills, and supports are merged per layer concurrently
- **Bundle collection**: Each layer returns a `LayerBundle` containing config and combined polygons
- **Safe accumulation**: `GCodePath::push_back` remains on caller thread for thread safety

### G-Code Serialization Parallelization
The `GCodePath::ToGCode` method parallelizes firmware-specific G-code generation:

- **Independent layer serialization**: Each layer's G-code generation is pure const read operation
- **String concatenation**: Header + continuous wall + parallel layer bodies + footer assembled on main thread
- **Memory optimization**: Pre-calculates total size to avoid incremental string growth

## Detailed Component Analysis

### Abstract Path Interface and Shared Types
`IPath` defines the common contract for saving or serializing any path product. Every concrete path class supports:
- Native file save.
- String serialization.
- Optional inline Lua post-processing.
- Optional script-file post-processing with a named entry function.

`OutPoints3` provides a simple 3D output point used across path types.

```mermaid
classDiagram
class IPath {
+Save(path)
+Save(path, script, lua_reg)
+Save(path, script, funcName, lua_reg)
+Save(path, script_file, funcName, lua_reg)
+ToString()
+ToString(script, lua_reg)
+ToString(script, funcName, lua_reg)
+ToString(script_file, funcName, lua_reg)
}
class OutPoints3 {
+float x
+float y
+float z
}
class LayersPath
class PointsPath
class GCodePath
class RobotPath
class WeldRobotPath
class ImagesPath
IPath <|-- LayersPath
IPath <|-- PointsPath
IPath <|-- RobotPath
IPath <|-- ImagesPath
LayersPath <|-- GCodePath
RobotPath <|-- WeldRobotPath
```

### Layer-Based Path Representation
`LayersPath` stores an ordered list of layers, where each layer pairs:
- A free-form configuration string.
- A `PolygonsD` polygon group.

It exposes callbacks for progress/status reporting and supports both native and Lua-post-processed serialization.

```mermaid
flowchart TD
Start(["Add Layer"]) --> Store["Store layerConfig + PolygonsD"]
Store --> More{"More layers?"}
More --> |Yes| Start
More --> |No| Serialize["Serialize to file or string"]
Serialize --> LuaPost{"Lua post-process?"}
LuaPost --> |Yes| RunLua["Run inline or file-based Lua script"]
LuaPost --> |No| Write["Write native format"]
RunLua --> Write
```

### G-Code Path System for FDM Printers
`GCodePath` extends `LayersPath` and adds multi-firmware G-code generation with parallel serialization support. It supports:
- Firmware selection: Marlin, RepRap, Klipper.
- Printer configuration such as nozzle diameter, filament diameter, temperatures, speeds, retraction, extrusion mode, and layer height.
- Optional continuous spiral wall emission before per-layer data.
- **Enhanced thumbnail embedding for model projection previews**.
- Extrusion calculation based on segment length and printer configuration.
- **Parallel layer serialization via ParallelMapLayers for improved performance**.

```mermaid
sequenceDiagram
participant User as "User Code"
participant Gen as "GenerateGCodePathV2"
participant Lyr as "LayersPath"
participant GC as "GCodePath"
participant PM as "ParallelMapLayers"
participant FW as "Firmware Encoder"
User->>Gen : Provide LayerPathData + FdmPathConfig + GCodePrinterConfig
Gen->>PM : ParallelMapLayers(LayerBundle)
PM-->>Gen : Per-layer bundles (outlines+fills+supports)
Gen->>Lyr : Build layered path
Gen->>GC : Create GCodePath with printer config
User->>GC : ToGCode(firmware)
GC->>PM : ParallelMapLayers(GenLayerGCode)
PM-->>GC : Parallel layer G-code strings
GC->>FW : GenerateHeader(firmware)
GC->>GC : GenerateContinuousWall() if present
GC->>GC : GenerateThumbnails() if enabled
GC->>FW : Concatenate parallel layer bodies
GC->>FW : GenerateFooter(firmware)
FW-->>User : Firmware-specific G-code string
```

Concrete example workflow for FDM:
1. Prepare per-layer outlines, fills, and supports as `LayerPathData`.
2. Configure `FdmPathConfig` with layer height, line width, print speed, travel speed, extrusion multiplier, and units.
3. Configure `GCodePrinterConfig` with nozzle diameter, filament diameter, temperatures, speeds, retraction, and extrusion mode.
4. Call `GenerateGCodePathV2` to obtain a `GCodePath`.
5. Call `ToGCode(Marlin)` or another firmware to produce printable G-code with automatic parallel serialization.

Parameter tuning guidance:
- Increase `line_width` or decrease `nozzle_diameter` carefully to maintain volumetric flow limits.
- Reduce `print_speed` for first layers to improve bed adhesion.
- Adjust `retract_length` and `retract_speed` for stringing control.
- Tune `extrusion_multiplier` to compensate for material shrinkage or over-extrusion.

### Point-Based G-Code Representation
`PointsPath` represents a sequence of G-code motion commands. Each `GPoint` includes:
- Motion or setting code.
- Target point.
- Optional arc center/middle point.
- Velocity.
- Extrusion amount.

This abstraction is useful when lower-level control over G-code motion is required, or when converting arbitrary polylines into G-code segments.

```mermaid
classDiagram
class GPoint {
+GcodeType type
+OutPoints3 p1
+OutPoints3 center
+float velocity
+double extrusion
}
class PointsPath {
+push_back(point)
+Save(path)
+ToString()
+operator[](i)
}
PointsPath --> GPoint : "stores"
```

### Industrial Robot Path Output
`RobotPath` accumulates robot moves and emits brand-specific programs for:
- ABB.
- KUKA.
- FANUC.

Each move is represented by `RLPoint`, which includes:
- End position.
- Middle/via position for circular moves.
- Velocity.
- Command kind such as joint move, linear move, circular move, or program block markers.

```mermaid
classDiagram
class RLPoint {
+OutPoints3 end
+OutPoints3 middle
+float velocity
+RLPointType type
+size_t programIndex
}
class RobotPath {
+push_back(point)
+getRobotType()
+Save(path)
+ToString()
+GenerateAbbCode()
+GenerateKukaCode()
+GenerateFanucCode()
}
RobotPath --> RLPoint : "stores"
```

Industrial robot usage pattern:
1. Choose target robot brand via `RLType`.
2. Set initial robot position.
3. Append movement points with appropriate motion types.
4. Save or serialize to the target robot language.

### Weld Robot Path Generation
`WeldRobotPath` extends `RobotPath` to include welding parameters for each point. It supports:
- Weld process types such as MIG/MAG, TIG, Plasma, Laser.
- Arc end handling strategies.
- Weld parameters including current, voltage, wire feed speed, gas flow rate, travel speed, hot start values, crater fill values, schedule number, and process type.

```mermaid
classDiagram
class WeldParam {
+float current
+float voltage
+float wireFeedSpeed
+float gasFlowRate
+float travelSpeed
+float arcStartCurrent
+float arcStartVoltage
+float craterFillCurrent
+float craterFillVoltage
+WeldProcessType process
+ArcEndType arcEnd
+int weldSchedule
}
class WeldRLPoint {
+RLPoint point
+WeldParam weld
+bool isWelding
}
class WeldRobotPath {
+push_back(weldPoint)
+weldPoints()
+GenerateWeldAbbCode()
+GenerateWeldKukaCode()
+GenerateWeldFanucCode()
}
WeldRobotPath --> WeldRLPoint : "stores"
WeldRLPoint --> WeldParam : "contains"
```

WAAM integration:
- `WaamRobotPackage` carries per-layer deposition contours, Z heights, welding parameters, robot type, bead width, optional configuration JSON, and spiral mode flag.
- `SaveWaamRobotPath` builds a `WeldRobotPath` and writes brand-specific robot code, optionally post-processed by Lua.

### Spiral and Vase Mode Support
Spiral/vase mode generates a single continuous helical outer wall instead of per-layer walls. The key algorithm is exposed as `SpiralizeOuterWall`:

- Selects the outermost closed contour per layer.
- Aligns seam vertices between layers.
- Traverses each loop while ramping Z continuously.
- Skips layers without valid closed contours.
- Returns a 3D polyline suitable for continuous extrusion.

`GCodePath` integrates this by accepting a continuous wall through `setContinuousWall`, emitting it before per-layer data.

```mermaid
flowchart TD
Input["Per-layer closed contours + Z heights"] --> Outer["Select outermost closed contour per layer"]
Outer --> Seam["Align seam vertex to previous layer"]
Seam --> Traverse["Traverse loop with continuous Z ramp"]
Traverse --> Result["Continuous 3D spiral polyline"]
Result --> GCode["GCodePath.setContinuousWall()"]
```

Practical guidance:
- Use spiral mode for uniform-cross-section models such as cylinders or prisms.
- Ensure at least one valid closed contour per layer.
- Combine with appropriate print speed and extrusion settings to avoid under- or over-extrusion along the helix.

### Path Optimization Algorithms
`RegionPathOptimizer` performs region-based pre-optimization to reduce air-move travel and improve print quality. It supports two modes:

- **Polygon mode**: Runs before filling. Regions are polygons; all vertices act as entry/exit gates. Outputs polygons in optimized order.
- **Fill-result mode**: Runs after filling. Regions are fill paths; head/tail endpoints act as gates. Outputs complete fill paths in optimized order.

Algorithmic summary:
- Treats independent regions as graph vertices.
- Computes intra-region gate-to-gate cost as straight-line distance.
- Computes inter-region routing cost as minimum endpoint distance.
- Solves region visit order using a genetic TSP solver.
- Arranges intra-region entry/exit order using nearest-neighbor greedy logic.

```mermaid
flowchart TD
Start(["Regions"]) --> Mode{"Mode?"}
Mode --> |Polygon| AddPoly["addPolygonRegion(regionId, polygons)"]
Mode --> |FillResult| AddFill["addRegion(regionId, paths)"]
AddPoly --> Route["Optional addRoute(fromId, toId, cost)"]
AddFill --> Route
Route --> Solve["optimizeOrder()"]
Solve --> Build{"Output?"}
Build --> |Polygon| Polygons["buildPolygons()"]
Build --> |FillResult| Paths["buildPaths()"]
```

Lua integration:
- `RegisterLuaPathOptimizeFunctions` registers global table functions.
- One-shot helpers allow optimizing regions via embedded Lua scripts.
- Script environment includes polygon operations, fill functions, and optimizer functions.

### Image-Based and SLS Export
`ImagesPath` packages a configuration sidecar with named image payloads. It is used by image-oriented outputs such as SLA/SLS layer images.

`SlsPackage` carries:
- Per-layer slice outlines.
- Z heights.
- Configuration JSON.
- Optional spiral mode flag exposing a continuous spiralized outer-wall path alongside per-layer images.

`SaveSlsPackageLua` executes a Lua script that receives configuration, images, output path, and registered libraries.

```mermaid
sequenceDiagram
participant Pipeline as "Slicing Pipeline"
participant Pkg as "SlsPackage"
participant Img as "ImagesPath"
participant Lua as "Lua Export Script"
Pipeline->>Pkg : Fill layer_outlines, layer_z_heights, config_json
Pkg->>Img : AddImage("layers/N.json", polygon JSON)
Pipeline->>Lua : SaveSlsPackageLua(pkg, output_zip, lua_script)
Lua->>Lua : Create archive / register database
Lua-->>Pipeline : Success or error message
```

## Dependency Analysis
The following diagram shows how high-level APIs depend on core path types, exporters, and the parallel processing infrastructure.

```mermaid
graph TB
PG["path_generator.hpp"] --> GP["gcodepath.hpp"]
PG --> PP["pointspath.hpp"]
PG --> PH["parallel.hpp"]
PO["path_optimizer.hpp"] --> LP["layerspath.hpp"]
SP["spiral_path.hpp"] --> GP
WAE["waam_export.hpp"] --> WRP["weldrobotpath.hpp"]
SLSE["sls_export.hpp"] --> IMP["imagespath.hpp"]
GP --> LP
WRP --> RP["robotpath.hpp"]
RP --> IP["IPath.hpp"]
LP --> IP
PP --> IP
IMP --> IP
PH --> TPH["thread_pool.hpp"]
PH --> PG
PH --> GP
GE["geometry_export.h"] --> GS["geometry_store.hpp/.cpp"]
FP["fdm_pipeline.cpp"] --> GE
WP["waam_pipeline.cpp"] --> GE
```

## Performance Considerations

**Updated** The Path Generation module now incorporates significant parallel processing optimizations and enhanced visualization capabilities that dramatically improve performance for large models:

### Parallel Processing Benefits
- **Concurrent layer processing**: `ParallelMapLayers` enables simultaneous processing of independent layers during both path generation and G-code serialization
- **Process-wide thread pool**: Single `ThreadPool` instance eliminates repeated initialization overhead across multiple parallel operations
- **Atomic cursor scheduling**: Dynamic load balancing prevents thread starvation and improves utilization efficiency
- **Memory-efficient string assembly**: Pre-calculation of total output size avoids incremental string growth during concatenation

### Enhanced Visualization Performance
- **Efficient geometry snapshot pooling**: LRU eviction prevents memory leaks while maintaining quick access to recent snapshots
- **Batch thumbnail generation**: Top and side view projections are generated together to minimize redundant computations
- **Base64 encoding optimization**: Direct encoding from image buffers reduces intermediate memory allocations
- **Continuous path caching**: Spiral paths are computed once and reused for both visualization and export

### Performance Optimization Strategies
- Prefer region-based path optimization before filling to reduce total travel distance.
- Use spiral/vase mode for uniform cross-sections to eliminate retractions and per-layer travel jumps.
- Tune print speed and travel speed separately: higher travel speed reduces non-print time, but excessive values may cause vibration or missed steps.
- Keep extrusion consistent by matching line width, nozzle diameter, and extrusion multiplier.
- For robot paths, minimize unnecessary circular moves and program-block overhead.
- For welding paths, ensure travel speed and wire feed speed are balanced to avoid undercutting or excess buildup.
- **Configure HSBA_PIPELINE_THREADS environment variable to optimize parallelism for your hardware**:
  - Default uses hardware_concurrency() for automatic scaling
  - Set to 1 for serial execution (debugging/regression testing)
  - Set to specific value for fine-tuned performance control
- **Enable geometry capture selectively**: Only enable `capture_geometry` when visualization is needed to avoid memory overhead
- **Control thumbnail generation**: Disable `gcode_thumbnails` for production builds to reduce G-code file size

### Memory Management
- **Pre-sized result vectors**: `ParallelMapLayers` allocates output vectors upfront to avoid reallocation
- **Reserve capacity**: String concatenation pre-calculates total size to prevent memory fragmentation
- **Local temporary storage**: Parallel workers use local vectors that are moved to final destinations
- **Reference-counted snapshots**: Geometry snapshots are automatically reclaimed when no longer needed
- **Budget-controlled thumbnails**: Base64 data is limited to prevent excessive G-code file growth

### Scaling Characteristics
- **Linear scaling**: Performance scales approximately linearly with number of cores for CPU-bound operations
- **Memory bandwidth bound**: Very large models may become limited by memory bandwidth rather than CPU cores
- **Diminishing returns**: Beyond hardware concurrency, additional threads provide no benefit and may increase overhead
- **Visualization overhead**: Geometry snapshots and thumbnails add memory overhead proportional to model complexity

## Troubleshooting Guide
Common issues and resolution strategies:

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Poor bed adhesion | First layer speed too high, wrong nozzle temperature, or incorrect line width | Lower `first_layer_speed`, adjust `nozzle_temp`, verify `line_width` vs `nozzle_diameter` |
| Stringing or oozing | Retraction settings mismatched with filament | Tune `retract_length` and `retract_speed`; enable/disable `enable_retraction` as needed |
| Under-extrusion | Extrusion multiplier too low or line width too large | Increase `extrusion_multiplier`, reduce `line_width`, check volumetric flow |
| Over-extrusion | Extrusion multiplier too high or line width too small | Decrease `extrusion_multiplier`, increase `line_width` |
| Spiral wall gaps | Missing closed contour or inconsistent layer Z | Ensure every layer has a valid outer contour and correct `layer_zs` |
| Robot program errors | Incorrect motion type or missing via point for circular moves | Use `MoveL` for straight segments, provide `middle` for `MoveC` |
| Weld defects | Travel speed and wire feed speed mismatch | Balance `travelSpeed` and `wireFeedSpeed`; verify `process` and `arcEnd` settings |
| SLS export fails | Lua script error or missing image payload | Validate Lua script, confirm `AddImage` calls and `config_json` content |
| **Slow G-code generation** | Insufficient parallelism or memory constraints | Set `HSBA_PIPELINE_THREADS` appropriately, monitor memory usage |
| **Inconsistent layer ordering** | Race conditions in custom parallel code | Ensure only main thread modifies shared state, use proper synchronization |
| **Thread pool exhaustion** | Nested parallel operations or resource leaks | Avoid submitting work from within parallel callbacks, check for proper cleanup |
| **Geometry snapshots not available** | Snapshot pool overflow or premature release | Check `HSBA_GEOMETRY_POOL_MAX`, ensure proper retain/release lifecycle |
| **Continuous path missing** | Non-spiral run or invalid geometry | Verify `spiral_mode` is enabled, check geometry capture was performed |
| **Thumbnail generation fails** | Model lacks mesh or projection failed | Check model type, verify mesh availability, review error reasons |
| **Excessive G-code file size** | Thumbnails enabled or large model projections | Disable `gcode_thumbnails`, adjust thumbnail size limits |
| **Visualization performance issues** | Too many geometry snapshots or large models | Monitor pool usage, consider disabling geometry capture for large models |

## Conclusion
The Path Generation module provides a cohesive system for turning 2D slice contours into executable manufacturing instructions, now enhanced with advanced parallel processing capabilities and sophisticated visualization features. It supports:
- FDM G-code generation for multiple firmware targets with concurrent layer serialization.
- Industrial robot program generation for ABB, KUKA, and FANUC.
- Welding-aware robot paths for WAAM and related processes.
- Region-based path optimization to reduce travel and improve quality.
- **Enhanced spiral/vase mode with continuous helical walls and real-time visualization support**.
- **Automatic Base64-encoded PNG thumbnail generation for model projection previews**.
- Flexible export through native formats and Lua-driven scripts.
- **Process-wide parallel infrastructure with dynamic load balancing for optimal performance on large models**.
- **Comprehensive geometry snapshot system with reference counting and LRU eviction**.

By combining layered polygon data, point-based motion primitives, brand-specific exporters, modern parallel processing techniques, and enhanced visualization capabilities, the module bridges slicing geometry and real-world production equipment with significantly improved performance characteristics and user experience.

## Appendices

### Example Workflows

#### Generate FDM G-code
1. Build `LayerPathData` for each layer.
2. Configure `FdmPathConfig`.
3. Configure `GCodePrinterConfig`.
4. Call `GenerateGCodePathV2`.
5. Call `ToGCode` with desired firmware.

#### Create Robot Paths for Industrial Applications
1. Choose `RLType`.
2. Set initial position.
3. Append `RLPoint` moves.
4. Save or serialize to ABB/KUKA/FANUC code.

#### Optimize Paths for Print Quality and Speed
1. Identify independent regions.
2. Choose polygon mode or fill-result mode.
3. Optionally override route costs.
4. Run `optimizeOrder`.
5. Build optimized polygons or fill paths.

#### Enable Spiral/Vase Mode
1. Compute per-layer outer contours.
2. Call `SpiralizeOuterWall`.
3. Set continuous wall on `GCodePath`.
4. Generate firmware-specific G-code.

#### Configure Parallel Processing Performance
1. Set `HSBA_PIPELINE_THREADS` environment variable before pipeline execution.
2. Monitor performance with different thread counts.
3. Use serial mode (`HSBA_PIPELINE_THREADS=1`) for debugging and regression testing.
4. Leverage automatic hardware detection for optimal default performance.

#### Enable G-code Thumbnail Generation
1. Set `gcode_thumbnails = 1` in FDM pipeline configuration.
2. Optionally configure `gcode_thumbnail_size` for image dimensions.
3. Execute FDM pipeline to generate G-code with embedded thumbnails.
4. Parse G-code header comments to extract Base64-encoded PNG images.

#### Access Continuous Toolpath Data
1. Capture geometry during pipeline execution with `capture_geometry = 1`.
2. Retrieve `geometry_id` from pipeline result.
3. Query `HsBaGeometryPathPointCount()` to check for continuous path.
4. Call `HsBaGetGeometryPath()` to retrieve continuous toolpath data.
5. Free allocated path data with `HsBaFreeGeometryPath()`.