# C++ Library API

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
This document describes the LibHsBaSlicer C++ library API for 3D model slicing, path generation, support generation, polygon fill algorithms, and utility functions. It focuses on:
- Mesh processing APIs (model preprocessing, planar slicing).
- Path generation APIs (G-code generation, robot paths, spiralized walls).
- Support generation APIs (FDM and SLA supports).
- Polygon fill algorithms and region-based path optimization.
- Utility functions (parameter store, file transfer, version info).

The documentation provides method signatures, parameters, return values, exception handling, usage patterns, object lifetimes, resource cleanup, threading considerations, memory management, and integration notes with external libraries.

## Project Structure
LibHsBaSlicer exposes a stable C++ API surface organized by feature:
- Preprocess: model loading, transforms, boolean/thick-solid operations.
- Slice: planar mesh slicing and reusable topology.
- Fill: polygon fill modes and Lua custom fills.
- Path: G-code generation, spiralized walls, robot path export, SLS/WAAM exports.
- Support: FDM and SLA support generation.
- Floor: SLA floor/raft generation and image rendering.
- ParamStore: wide-table parameter persistence.
- Transfer: remote file transfer utilities.

```mermaid
graph TB
subgraph "LibHsBaSlicer"
PP["Preprocess<br/>model_preprocess.hpp"]
SL["Slice<br/>mesh_slice.hpp"]
PF["Fill<br/>polygon_fill.hpp"]
PG["Path<br/>path_generator.hpp"]
SO["Support<br/>fdm_support.hpp"]
FL["Floor<br/>sla_floor.hpp"]
PS["ParamStore<br/>param_store_ops.hpp"]
FT["Transfer<br/>file_transfer.hpp"]
PO["PathOptimizer<br/>path_optimizer.hpp"]
end
subgraph "Paths"
GC["GCodePath<br/>gcodepath.hpp"]
RP["RobotPath<br/>robotpath.hpp"]
SP["SpiralPath<br/>spiral_path.hpp"]
end
subgraph "Base"
IM["IModel<br/>IModel.hpp"]
SC["SupportConfig<br/>SupportConfig.hpp"]
end
PP --> IM
SL --> IM
PF --> SL
PG --> PF
PG --> GC
PG --> SP
SO --> PF
FL --> PF
PS --> PG
FT --> PG
PO --> PF
```

## Core Components
This section summarizes the primary API classes and free functions exposed by LibHsBaSlicer.

- Model preprocessing
  - LoadModel, GetModel, InsertModel, RemoveModel, ContainsModel, ModelCount, CleanupModels, TranslateModel, RotateModel, ScaleModel, GetModelInfo.
  - Advanced boolean/thick-solid operations under USE_CGAL.
- Planar slicing
  - Slice, UnSafeSlice, SliceLua, UnSafeSliceLua, NormalizeUnSafePolygons, BuildSliceTopology, SliceLayer.
- Polygon fill
  - FillPolygon, FillWithBorder, LuaCustomFillByFile.
- Path generation
  - GenerateGCodePath, GenerateGCodePathV2, GenerateGCodePathSpiral, PolygonsToGPoints.
  - GCodePath class for multi-firmware output; SpiralizeOuterWall for continuous helical walls.
- Robot path export
  - RobotPath class for ABB/KUKA/FANUC programs; WAAM export via SaveWaamRobotPath.
- Support generation
  - GenerateFdmSupport, GenerateAllFdmSupport, GenerateAllSlaSupport, GenerateAllLuaSupport.
- SLA floor and package export
  - GenerateFloorContact/Raft/Border/Fill, LuaCustomFloorByFile/String, RenderPolygonsToImage/Buffer, SaveSlaPackage/Lua.
- Utilities
  - Parameter store: SavePipelineParams, LoadPipelineParams, FreeLoadedConfigStrings.
  - File transfer: TransferFiles with progress callback.
  - Region path optimizer: RegionPathOptimizer and Lua helpers.

## Architecture Overview
The LibHsBaSlicer API composes a pipeline from model preprocessing to slicing, filling, support generation, and path export. The following diagram maps major components and their interactions.

```mermaid
graph TB
Client["Client Application"]
PP["Preprocess<br/>LoadModel/Transforms"]
SL["Slice<br/>Planar Slicing"]
PF["Fill<br/>Polygon Fill"]
SO["Support<br/>FDM/SLA Supports"]
PG["Path Gen<br/>GCode/Spiral"]
GC["GCodePath<br/>Multi-Firmware"]
RP["RobotPath<br/>ABB/KUKA/FANUC"]
FL["Floor<br/>SLA Raft/Image"]
UT["Utilities<br/>ParamStore/Transfer/Optimizer"]
Client --> PP
PP --> SL
SL --> PF
PF --> SO
PF --> PG
PG --> GC
PG --> RP
SL --> FL
Client --> UT
```

## Detailed Component Analysis

### Model Preprocessing API
Responsibilities:
- Load models into an internal pool, apply transforms, query metadata, manage lifecycle.
- Optional advanced boolean/thick-solid operations when compiled with CGAL.

Key types and functions:
- ModelInfo: bounding box and volume.
- LoadModel(name, filePath): returns shared_ptr<IModel>, throws InvalidArgumentError/RuntimeError.
- GetModel(name), InsertModel(name, model), RemoveModel(name), ContainsModel(name), ModelCount(), CleanupModels().
- TranslateModel(name, translation), RotateModel(name, rotation), ScaleModel(name, scale or vector).
- GetModelInfo(name).
- ThickSolidModel(BooleanUnion/Intersection/Difference/Xor) under USE_CGAL.

Lifecycle and resource management:
- Models are stored in an internal pool keyed by name. Use RemoveModel or CleanupModels to release unreferenced models.
- InsertModel transfers ownership via shared_ptr; ensure no dangling references after removal.

Exception handling:
- LoadModel and InsertModel may throw InvalidArgumentError (duplicate names, unsupported format) or RuntimeError (file load failure).
- Boolean/thick-solid operations require OcctModel and OCCT availability; otherwise throw RuntimeError.

Usage pattern:
- LoadModel -> Transform (Translate/Rotate/Scale) -> GetModelInfo -> Slice -> CleanupModels.

```mermaid
flowchart TD
Start(["Start"]) --> Load["LoadModel(name, filePath)"]
Load --> Transform{"Apply Transforms?"}
Transform --> |Yes| Apply["Translate/Rotate/ScaleModel"]
Transform --> |No| Query["GetModelInfo(name)"]
Apply --> Query
Query --> Slice["Use in slicing pipeline"]
Slice --> Cleanup["CleanupModels()"]
Cleanup --> End(["End"])
```

### Planar Slicing API
Responsibilities:
- Slice models at a given Z height, returning closed or open contours.
- Provide Lua-driven slicing and reusable topology for multi-layer pipelines.

Key functions:
- Slice(model, height, tolerance=0.001): returns closed Polygons.
- UnSafeSlice(model, height, tolerance=0.001): returns UnSafePolygons including open contours.
- SliceLua/UnSafeSliceLua: inline Lua scripts drive slicing.
- NormalizeUnSafePolygons(unsafe_polys): cleans and converts to PolygonsD.
- BuildSliceTopology(model): builds FullTopoModel once for reuse.
- SliceLayer(topo, z, tolerance=0.001): slices one layer from prebuilt topology.

Threading and performance:
- SliceLayer is const-safe over a shared FullTopoModel; concurrent calls are safe if outputs are separate.
- Prefer BuildSliceTopology + SliceLayer for multi-layer workflows to avoid O(total_faces) rebuild per layer.

```mermaid
sequenceDiagram
participant App as "Application"
participant Topo as "FullTopoModel"
participant Slice as "SliceLayer"
App->>App : BuildSliceTopology(model)
App->>Topo : Store topology
loop For each layer
App->>Slice : SliceLayer(topo, z, tolerance)
Slice-->>App : PolygonsD
end
```

### Polygon Fill Algorithms
Responsibilities:
- Fill polygons using line/zigzag/border modes.
- Provide Lua custom fill via script files.

Key functions:
- FillPolygon(poly, spacing, mode, angle_deg): returns filled Polygons.
- FillWithBorder(poly, spacing, border_count, fill_mode, angle_deg): returns border + fill.
- LuaCustomFillByFile(poly, scriptPath, functionName="generate_fill", lineThickness=0.5): returns custom fill.

Data flow:
- Input Polygons -> Fill algorithm -> Output Polygons.

```mermaid
flowchart TD
In["Input Polygons"] --> Mode{"Fill Mode"}
Mode --> |Line| LineFill["Line Fill"]
Mode --> |SimpleZigzag| ZigzagFill["Zigzag Fill"]
Mode --> |Zigzag| ZigzagFill
LineFill --> Out["Output Polygons"]
ZigzagFill --> Out
```

### Path Generation APIs (G-code and Robot Paths)
Responsibilities:
- Generate G-code paths for FDM processes.
- Generate continuous spiralized outer walls.
- Export robot programs for industrial robots (WAAM).

Key types and functions:
- FdmPathConfig: layer_height, line_width, print_speed, travel_speed, extrusion_multiplier, units.
- LayerPathData: outlines, fills, supports, z_height.
- GenerateGCodePath(layer_data, config): returns PointsPath.
- GenerateGCodePathV2(layer_data, config, printer_config): returns GCodePath supporting multi-firmware output.
- GenerateGCodePathSpiral(layer_outlines, layer_zs, printer_config): returns GCodePath with continuous wall.
- PolygonsToGPoints(polys, z, config, is_extrude): helper to convert polygons to GPoint sequences.
- GCodePath: ToGCode(firmware), SaveGCode(path, firmware), setContinuousWall(wall), hasContinuousWall().
- SpiralizeOuterWall(layer_sections, layer_zs): returns SpiralPoint sequence.
- RobotPath: push_back(RLPoint), Save/ToString for ABB/KUKA/FANUC.

Typical workflow:
- Prepare LayerPathData per layer -> Configure FdmPathConfig -> GenerateGCodePathV2 -> Set continuous wall if spiral mode -> ToGCode(firmware) or SaveGCode.

```mermaid
sequenceDiagram
participant App as "Application"
participant Gen as "GenerateGCodePathV2"
participant GC as "GCodePath"
participant FW as "Firmware"
App->>Gen : GenerateGCodePathV2(layer_data, config, printer_config)
Gen-->>App : unique_ptr<GCodePath>
App->>GC : setContinuousWall(spiral_points)
App->>GC : ToGCode(FW)
GC-->>App : GCode string
```

### Support Generation APIs (FDM and SLA)
Responsibilities:
- Generate FDM supports per layer or across all layers.
- Generate SLA sacrificial supports.
- Provide Lua-driven custom support generation.

Key functions:
- GenerateFdmSupport(current_layer, prev_layer, layer_height, config): returns PolygonsD.
- GenerateAllFdmSupport(layers, config): returns vector<PolygonsD>.
- GenerateAllSlaSupport(layers, config): returns vector<PolygonsD>.
- GenerateAllLuaSupport(layers, config, script, functionName="generate_support"): returns vector<PolygonsD>.

Configuration:
- Support::SupportConfig: overhang_angle_threshold, layer_height, support_gap, support_diameter, support_density, support_pattern, tree_branch_angle, tree_max_branch_radius, honeycomb_cell_size.
- Support::FdmSupportConfig: interface_layers, interface_density.
- Support::SlaSupportConfig: tip_diameter, raft_thickness.

```mermaid
flowchart TD
Layers["Layers (bottom to top)"] --> Config["Support::SupportConfig"]
Config --> Algo{"Algorithm"}
Algo --> |FDM| FDM["GenerateAllFdmSupport"]
Algo --> |SLA| SLA["GenerateAllSlaSupport"]
Algo --> |Lua| LUA["GenerateAllLuaSupport"]
FDM --> Out["Per-layer support PolygonsD"]
SLA --> Out
LUA --> Out
```

### SLA Floor and Package Export
Responsibilities:
- Generate floor contact area, raft, border, and fill.
- Render polygons to images (file or buffer).
- Save SLA packages as zip archives with layer images, floor/support images, and configuration.

Key functions:
- GenerateFloorContact(bottom_layer, config): returns Polygons.
- GenerateFloorRaft(bottom_layer, config): returns complete raft.
- GenerateFloorBorder(bottom_layer, config): returns border loops.
- GenerateFloorFill(bottom_layer, config): returns internal fill.
- LuaCustomFloorByFile/String(bottom_layer, script/function, config, lua_reg): returns custom floor.
- RenderPolygonsToImage(polys, width, height, outPath): writes image file.
- RenderPolygonsToImageBuffer(polys, width, height, ext, outBuffer): returns encoded bytes.
- SaveSlaPackage(pkg, output_zip): saves zip archive.
- SaveSlaPackageLua(pkg, output_zip, lua_script, lua_func="export_sla"): Lua-customized export.

Configuration:
- SlaFloorConfig: raft_offset, border_width, fill_spacing, fill_angle_deg, border_count, use_convex_hull, concave_hull_points.

```mermaid
flowchart TD
Bottom["Bottom Layer Polygons"] --> Contact["GenerateFloorContact"]
Contact --> Raft["GenerateFloorRaft"]
Raft --> Border["GenerateFloorBorder"]
Raft --> Fill["GenerateFloorFill"]
Border --> Image["RenderPolygonsToImage/Buffer"]
Fill --> Image
Image --> Package["SaveSlaPackage/Lua"]
```

### SLS and WAAM Export
Responsibilities:
- SLS export driven by Lua scripts with layer outlines and optional spiralized wall data.
- WAAM robot program generation for ABB/KUKA/FANUC with welding parameters.

Key types and functions:
- SlsPackage: layer_outlines, layer_z_heights, config_json, spiral_mode.
- SaveSlsPackageLua(pkg, output_zip, lua_script, lua_func="export_sls", error_out): returns bool.
- WaamRobotPackage: layer_outlines, layer_z_heights, weld(WaamWeldParams), robot_type, bead_width, config_json, spiral_mode.
- SaveWaamRobotPath(pkg, output_path, lua_script="", lua_func="export_waam", error_out): returns bool.

```mermaid
sequenceDiagram
participant App as "Application"
participant SLS as "SaveSlsPackageLua"
participant LUA as "Lua Script"
App->>SLS : SaveSlsPackageLua(pkg, output_zip, lua_script)
SLS->>LUA : Execute export_sls(config, images, output_path)
LUA-->>SLS : Success/Failure
SLS-->>App : bool
```

### Parameter Store and File Transfer Utilities
Responsibilities:
- Persist and retrieve pipeline configurations in a wide table backend.
- Transfer files to a remote executor service with progress callbacks.

Key types and functions:
- ParamPipelineKind: Fdm, Sla, Sls, Slm, Lom, Tdp, Waam, Custom, FileTransfer.
- ParamBackend: Sqlite, MySql, PostgreSql.
- ParamStoreConn: backend, sqlitePath, host, user, password, database, port.
- ParamStoreOutcome: success, paramId, error.
- SavePipelineParams(conn, kind, table, key, cfg): persists config.
- LoadPipelineParams(outCfg, conn, kind, table, key): loads config; caller must call FreeLoadedConfigStrings.
- FreeLoadedConfigStrings(kind, cfg): releases malloc'd strings.
- FileTransferConfig: host, port, pool_size, files.
- FileTransferResult: success, files_transferred, total_files, error_message.
- TransferFiles(config, progress): returns FileTransferResult.

Memory management:
- Loaded config strings are allocated by std::malloc; always call FreeLoadedConfigStrings after use.

```mermaid
flowchart TD
Conn["ParamStoreConn"] --> Save["SavePipelineParams"]
Conn --> Load["LoadPipelineParams"]
Load --> Free["FreeLoadedConfigStrings"]
FTConf["FileTransferConfig"] --> Transfer["TransferFiles"]
Transfer --> Result["FileTransferResult"]
```

### Region Path Optimizer
Responsibilities:
- Optimize visit order of independent polygon regions to minimize air-move cost.
- Supports pre-fill (polygon mode) and post-fill (fill-result mode).

Key class and functions:
- RegionPathOptimizer: addRegion(regionId, paths), addPolygonRegion(regionId, polygons), addRoute(fromId, toId, cost), optimizeOrder(), buildPaths(), buildPolygons().
- RegisterLuaPathOptimizeFunctions(L): registers PathOptimize global table.
- LuaOptimizeRegionPaths/String(scriptPath/script, functionName="optimize_paths", lua_reg): optimized fill paths.
- LuaOptimizeRegionPolygons/String(scriptPath/script, functionName="optimize_polygons", lua_reg): optimized polygon order.

Algorithm overview:
- Models regions as AreaGraph vertices; gates are entry/exit points.
- Uses genetic TSP for inter-region routing; nearest-neighbor greedy for intra-region ordering.

```mermaid
classDiagram
class RegionPathOptimizer {
+addRegion(regionId, paths) void
+addPolygonRegion(regionId, polygons) void
+addRoute(fromId, toId, cost) void
+optimizeOrder() vector<int>
+buildPaths() PolygonsD
+buildPolygons() PolygonsD
}
```

## Dependency Analysis
Libraries and dependencies:
- Eigen: used extensively for vectors/quaternions/matrices.
- IModel: base interface for 3D models.
- 2D geometry: Polygons, PolygonsD, IntPolygon, FloatPolygons.
- Paths: GCodePath, LayersPath, RobotPath.
- External integrations: Lua scripting, CGAL/IGL for boolean/thick-solid, OpenCASCADE for CAD models, SQLite/MySQL/PostgreSQL for parameter store, Bit7z for compression.

```mermaid
graph TB
Lib["LibHsBaSlicer"] --> Eigen["Eigen"]
Lib --> IModel["IModel"]
Lib --> Poly["2D Polygons"]
Lib --> Paths["Paths (GCodePath, RobotPath)"]
Lib --> Lua["Lua Scripts"]
Lib --> CGAL["CGAL/IGL (optional)"]
Lib --> OCCT["OpenCASCADE (optional)"]
Lib --> DB["SQLite/MySQL/PostgreSQL"]
Lib --> Zip["Bit7z/Zipper"]
```

## Performance Considerations
- Multi-layer slicing: prefer BuildSliceTopology + SliceLayer to avoid rebuilding topology per layer.
- Parallelism: SliceLayer is const-safe over shared FullTopoModel; schedule multiple layers concurrently with separate outputs.
- Memory: Avoid holding unnecessary copies of Polygons/PolygonsD; pass by reference where possible.
- Path optimization: Use RegionPathOptimizer to reduce air-move costs; choose pre-fill vs post-fill based on pipeline stage.
- Rendering: RenderPolygonsToImageBuffer avoids intermediate files for in-memory workflows.
- Exports: For large datasets, consider streaming or chunked processing where supported.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Model loading failures: Check file format support and path validity; handle InvalidArgumentError/RuntimeError from LoadModel.
- Duplicate model names: Ensure unique names for LoadModel/InsertModel; use ContainsModel to check before insertion.
- Unsupported boolean operations: Verify USE_CGAL and OCCT availability; otherwise ThickSolidModel/Boolean* will throw.
- Slicing artifacts: Use NormalizeUnSafePolygons after UnSafeSlice to clean open contours and non-simple polygons.
- G-code generation errors: Validate FdmPathConfig and GCodePrinterConfig; ensure consistent units and dimensions.
- Parameter store errors: Inspect ParamStoreOutcome.error; verify backend connectivity and credentials.
- File transfer failures: Check host/port accessibility and file existence; inspect FileTransferResult.error_message.

## Conclusion
LibHsBaSlicer provides a comprehensive C++ API for slicing, path generation, support creation, and export across multiple manufacturing processes. By leveraging reusable topologies, region-based optimization, and flexible Lua scripting, users can build efficient and customizable pipelines. Proper lifecycle management, error handling, and performance tuning are essential for robust integration.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Typical Workflows

#### Loading Models and Preprocessing
- LoadModel(name, filePath) -> TranslateModel/RotateModel/ScaleModel -> GetModelInfo(name) -> CleanupModels().

#### Configuring Pipelines
- Define FdmPathConfig/GCodePrinterConfig/Support::SupportConfig.
- Optionally configure ParamStoreConn for parameter persistence.

#### Generating Toolpaths
- BuildSliceTopology(model) -> SliceLayer(topo, z) -> FillPolygon/FillWithBorder -> GenerateAllFdmSupport/GenerateAllSlaSupport -> GenerateGCodePathV2 -> ToGCode(firmware).

#### Exporting Results
- SaveSlaPackage(pkg, output_zip) or SaveSlsPackageLua/pkg.
- SaveWaamRobotPath(pkg, output_path) for robot programs.

[No sources needed since this section provides general guidance]