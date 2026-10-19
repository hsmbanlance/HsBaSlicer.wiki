# Polygon Filling API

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
This document explains the Polygon Filling API exposed by LibHsBaSlicer and implemented in the `2D` geometry engine. It covers:

- Built-in polygon fill algorithms: offset-based concentric borders, parallel line fills, simple zigzag fills, and advanced zigzag fills with bridge construction.
- Fill pattern generation through composite and hybrid strategies that combine border offsets with interior fills.
- Custom fill pattern generation via Lua scripting, including integration with path optimization utilities.
- Configuration for different fill modes, angles, spacing, join types, and line thickness.
- Integration points with the 2D geometry engine, path optimizer, and higher-level pipeline layers such as FDM support generation.

The goal is to help users choose fill patterns, tune fill density and continuity, implement custom Lua fill scripts, and balance print quality with material usage.

## Project Structure
The Polygon Filling API spans two main areas:

| Area | Responsibility | Key Files |
|---|---|---|
| LibHsBaSlicer C++ wrapper | Exposes a stable C++ API over the 2D fill engine and integrates Lua script execution with path optimization registration. | `polygon_fill.hpp`, `polygon_fill.cpp` |
| 2D geometry fill engine | Implements offset fills, line fills, zigzag fills, composite/hybrid fills, and Lua-custom fills. | `PolygonFill.hpp`, `PolygonFill.cpp` |
| Path optimization | Provides region-based path ordering and gate-based optimization for both pre-fill polygons and post-fill paths. | `path_optimizer.hpp`, `path_optimizer.cpp` |
| Support and layer integration | Uses honeycomb generation for support structures and exposes fill-related configuration at the pipeline level. | `FdmSupport.hpp`, `FdmSupport.cpp`, `fdm_pipeline.cpp` |
| Lua type definitions | Documents Lua-facing types such as `PolygonFill`, `PathOptimize`, and support configuration fields. | `hsba_pipeline.d.lua` |
| Tests | Validate fill behavior, Lua integration, path optimization exposure, and complex polygon handling. | `polygon_fill_test.cpp` |

```mermaid
graph TB
LibAPI["LibHsBaSlicer Fill API<br/>polygon_fill.hpp / polygon_fill.cpp"] --> Engine["2D Fill Engine<br/>PolygonFill.hpp / PolygonFill.cpp"]
Engine --> Geometry["2D Geometry Operations<br/>Offset / Intersection / PointInPolygons"]
LibAPI --> LuaEnv["Lua Script Environment<br/>Register functions + PathOptimize"]
LuaEnv --> PathOpt["Path Optimization<br/>path_optimizer.hpp / path_optimizer.cpp"]
Pipeline["Pipeline Layer<br/>fdm_pipeline.cpp"] --> LibAPI
Support["Support Generation<br/>FdmSupport.cpp"] --> Geometry
```

## Core Components
The core components are:

1. **LibHsBaSlicer Fill API**
   - `FillPolygon`: Dispatches to built-in fill modes.
   - `FillWithBorder`: Generates border offsets plus interior fill using composite offset logic.
   - `LuaCustomFillByFile`: Loads a Lua script, registers 2D fill functions and path optimization functions, then executes a user-defined fill function.

2. **2D Fill Engine**
   - `OffsetFill`: Concentric inward offset rings.
   - `LineFill`: Parallel scan-line segments clipped to polygon boundaries.
   - `SimpleZigzagFill`: Connected zigzag polylines across adjacent scan rows.
   - `ZigzagFill`: Advanced zigzag with connectivity analysis, bridge construction around holes/notches, and fallback segment emission.
   - `CompositeOffsetFill`: Combines outward/inward offset layers with an interior fill mode.
   - `HybridFill`: Emits closed offset borders and fills only the final inward island.
   - `LuaCustomFill` / `LuaCustomFillString`: Execute Lua scripts returning polygon tables.
   - `RegisterLuaPolygonFillFunctions`: Registers `offsetFill`, `lineFill`, `simpleZigzagFill`, `zigzagFill`, `compositeOffsetFill`, `hybridFill`, and `offsetOnly`.

3. **Path Optimization**
   - `RegionPathOptimizer`: Optimizes visiting order of independent regions using area-graph modeling.
   - Two modes:
     - Polygon mode: optimizes polygon contours before filling.
     - Fill-result mode: optimizes complete multi-point polylines after filling.
   - Lua bindings expose `PathOptimize.new`, `optimizeRegions`, and `optimizePolygons`.

4. **Support and Layer Integration**
   - Honeycomb support generation uses geometric operations and cell intersection.
   - FDM pipeline configuration includes fill spacing, fill mode, fill angle, wall count, top/bottom layer counts, infill density, and Lua script/function hooks for support and infill.

## Architecture Overview
The Polygon Filling API follows a layered architecture:

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant LibAPI as "LibHsBaSlicer Fill API"
participant Engine as "2D Fill Engine"
participant Lua as "Lua VM"
participant Opt as "PathOptimize"
participant Geometry as "2D Geometry"
Caller->>LibAPI : "FillPolygon(poly, spacing, mode, angle)"
LibAPI->>Engine : "Dispatch to Line/SimpleZigzag/Zigzag"
Engine->>Geometry : "Offset / Intersection / PointInPolygons"
Engine-->>Caller : "Polygons"
Caller->>LibAPI : "LuaCustomFillByFile(poly, scriptPath, functionName, lineThickness)"
LibAPI->>Lua : "Create state, open libs"
LibAPI->>Lua : "Register 2D fill functions"
LibAPI->>Lua : "Register PathOptimize"
LibAPI->>Lua : "Load script and call functionName(poly)"
Lua-->>LibAPI : "Return table of polygons"
LibAPI-->>Caller : "Polygons"
```

## Detailed Component Analysis

### Built-in Fill Algorithms

#### Offset Fill (Concentric Borders)
`OffsetFill` generates concentric inward offset rings until no more valid offsets remain. Each ring is closed and returned as a separate polygon. This is useful for border reinforcement and can be combined with other fills.

Key characteristics:
- Spacing controls distance between concentric rings.
- Join type affects corner rounding or mitering.
- Iteration limit prevents infinite loops on pathological geometries.

```mermaid
flowchart TD
Start(["OffsetFill Entry"]) --> CheckSpacing["Check spacing > 0"]
CheckSpacing --> |No| ReturnEmpty["Return empty Polygons"]
CheckSpacing --> |Yes| InitStep["Initialize step = 1"]
InitStep --> ComputeDelta["Compute delta = -spacing * step"]
ComputeDelta --> OffsetPoly["Offset(poly, delta)"]
OffsetPoly --> EmptyCheck{"Offsets empty?"}
EmptyCheck --> |Yes| End(["End"])
EmptyCheck --> |No| ClosePaths["Close each offset polygon"]
ClosePaths --> AddToResult["Add to result"]
AddToResult --> IncrementStep["step++"]
IncrementStep --> LimitCheck{"step <= MAX_FILL_ITERATIONS?"}
LimitCheck --> |Yes| ComputeDelta
LimitCheck --> |No| End
```

#### Line Fill (Parallel Scan Lines)
`LineFill` computes parallel scan lines at a given angle, clips them to the polygon boundary, and returns independent two-point segments. It does not connect segments into continuous paths; downstream systems typically handle extrusion and toolpath generation.

Key characteristics:
- Angle controls orientation of parallel lines.
- Spacing controls line density.
- Line thickness parameter exists but the implementation emits independent segments rather than thickened paths.

```mermaid
flowchart TD
Start(["LineFill Entry"]) --> ComputeRows["Compute scan rows via LineFilling"]
ComputeRows --> IterateRows["Iterate rows and segments"]
IterateRows --> EmitSegments["Emit two-point Polygon per segment"]
EmitSegments --> Return["Return Polygons"]
```

#### Simple Zigzag Fill
`SimpleZigzagFill` connects centers of adjacent scan segments into continuous zigzag polylines. It allows connectors only within the same row or adjacent rows, avoiding long jumps. It clamps segment endpoints to stay inside the polygon and emits standalone segments when connection fails.

Key characteristics:
- Produces connected paths suitable for continuous extrusion.
- Handles concave shapes by limiting connector scope.
- Uses binary search to find first/last interior points along candidate connectors.

```mermaid
flowchart TD
Start(["SimpleZigzagFill Entry"]) --> Rows["Compute scan rows"]
Rows --> BuildPolylines["Build polylines across rows"]
BuildPolylines --> Clamp["Clamp segment endpoints inside polygon"]
Clamp --> ConnectSameOrAdjacent["Connect same row or adjacent row"]
ConnectSameOrAdjacent --> EmitConnected["Emit connected polyline"]
EmitConnected --> HandleFailures["Emit standalone segments on failure"]
HandleFailures --> Return["Return Polygons"]
```

#### Advanced Zigzag Fill
`ZigzagFill` improves corner handling and connectivity by:
- Sorting segments by projection along the fill direction.
- Building a connectivity graph using union-find across adjacent rows.
- Computing connected components.
- Attempting bridges along the outer boundary when components change between adjacent rows.
- Falling back to midpoint checks or emitting extra straight segments when bridging fails.

This makes it robust for complex concave polygons where simple zigzag would cut across voids.

```mermaid
flowchart TD
Start(["ZigzagFill Entry"]) --> SortRows["Sort segments by s_min"]
SortRows --> Flatten["Flatten segments and build index"]
Flatten --> Connectivity["Union-find connectivity across adjacent rows"]
Connectivity --> Components["Compute connected components"]
Components --> BuildPolylines["Build polylines with component awareness"]
BuildPolylines --> BridgeCheck{"Different component and adjacent row?"}
BridgeCheck --> |Yes| BuildBridge["Build bridge along outer boundary"]
BridgeCheck --> |No| AppendSegment["Append segment"]
BuildBridge --> BridgeSuccess{"Bridge successful?"}
BridgeSuccess --> |Yes| AppendBridge["Append bridge path"]
BridgeSuccess --> |No| MidpointFallback["Midpoint fallback or emit extra line"]
AppendBridge --> NextRow["Next row"]
AppendSegment --> NextRow
MidpointFallback --> NextRow
NextRow --> Convert["Convert polylines to integer Polygons"]
Convert --> AppendExtras["Append extra failed segments"]
AppendExtras --> Return["Return Polygons"]
```

#### Composite Offset Fill
`CompositeOffsetFill` combines:
- Interior fill of the base polygon.
- Optional outward offset layers.
- Optional inward offset layers.

Each layer uses the selected fill mode (`Line`, `SimpleZigzag`, or `Zigzag`). This is ideal for generating borders plus internal infill in one call.

```mermaid
flowchart TD
Start(["CompositeOffsetFill Entry"]) --> FillBase["Fill base polygon"]
FillBase --> OutwardLoop{"outwardCount > 0?"}
OutwardLoop --> |Yes| OffsetOut["Offset outward"]
OffsetOut --> FillOut["Fill each outward offset"]
FillOut --> MoreOut{"More outward layers?"}
MoreOut --> |Yes| OffsetOut
MoreOut --> |No| InwardLoop{"inwardCount > 0?"}
InwardLoop --> |Yes| OffsetIn["Offset inward"]
OffsetIn --> FillIn["Fill each inward offset"]
FillIn --> MoreIn{"More inward layers?"}
MoreIn --> |Yes| OffsetIn
MoreIn --> |No| Return["Return combined Polygons"]
```

#### Hybrid Fill
`HybridFill` differs from composite fill by:
- Emitting closed offset borders for outward layers.
- Emitting closed offset borders for intermediate inward layers.
- Applying the chosen fill mode only to the final inward island.

This strategy emphasizes strong perimeter walls while concentrating infill in the innermost region.

```mermaid
flowchart TD
Start(["HybridFill Entry"]) --> OutwardBorders["Emit closed outward offset borders"]
OutwardBorders --> InwardBorders["Emit closed intermediate inward offset borders"]
InwardBorders --> FinalIsland["Compute final inward offset"]
FinalIsland --> FilterSmall{"Area below threshold?"}
FilterSmall --> |Yes| SkipFill["Skip fill"]
FilterSmall --> |No| ApplyMode["Apply selected fill mode"]
ApplyMode --> Combine["Combine borders and filled island"]
SkipFill --> Combine
Combine --> Return["Return Polygons"]
```

### Fill Pattern Configuration

| Parameter | Meaning | Typical Use |
|---|---|---|
| `spacing` | Distance between fill lines or offset rings | Controls fill density and material usage |
| `angle_deg` | Orientation of parallel or zigzag fills | Rotates fill direction to improve strength or reduce visible lines |
| `lineThickness` | Thickness used during clipping and bridge sampling | Affects precision and bridge sampling density |
| `join_type` | Corner join style for offset operations | Square, Bevel, Round, Miter |
| `outwardCount` | Number of outward offset layers | Adds external borders |
| `inwardCount` | Number of inward offset layers | Adds internal borders or isolates infill region |
| `mode` | Fill algorithm for interior regions | Line, SimpleZigzag, Zigzag |

Configuration examples appear in tests and Lua type definitions:

- Test usage demonstrates calling `offsetFill`, `lineFill`, `simpleZigzagFill`, `zigzagFill`, `compositeOffsetFill`, `hybridFill`, and `offsetOnly` with various parameters.
- Lua type definition documents `PolygonFill` functions and `PathOptimize` methods.

### Custom Fill Patterns via Lua Scripting

The Lua integration allows users to define custom fill patterns by implementing a function that receives a polygon table and returns a table of polygons or polylines.

Key integration points:

- `LuaCustomFillByFile` loads a script file, registers 2D polygon operations and fill functions, and optionally registers path optimization functions.
- `LuaCustomFill` and `LuaCustomFillString` provide file-based and inline-script variants.
- The Lua environment exposes:
  - `PolygonFill.offsetFill`
  - `PolygonFill.lineFill`
  - `PolygonFill.simpleZigzagFill`
  - `PolygonFill.zigzagFill`
  - `PolygonFill.compositeOffsetFill`
  - `PolygonFill.hybridFill`
  - `PolygonFill.offsetOnly`
  - `PathOptimize.new`, `PathOptimize.optimizeRegions`, `PathOptimize.optimizePolygons`

```mermaid
sequenceDiagram
participant User as "User Script"
participant LibAPI as "LibHsBaSlicer Fill API"
participant Engine as "2D Fill Engine"
participant Lua as "Lua VM"
participant Opt as "PathOptimize"
User->>LibAPI : "LuaCustomFillByFile(poly, scriptPath, functionName, lineThickness)"
LibAPI->>Lua : "Create state and open libraries"
LibAPI->>Lua : "Register 2D polygon operations"
LibAPI->>Lua : "Register PolygonFill functions"
LibAPI->>Lua : "Register PathOptimize functions"
LibAPI->>Lua : "Load script and call functionName(poly)"
Lua->>Engine : "Call PolygonFill.* functions if needed"
Lua->>Opt : "Call PathOptimize.* functions if needed"
Lua-->>LibAPI : "Return table of polygons"
LibAPI-->>User : "Polygons"
```

### Path Optimization Integration

Path optimization reduces travel moves by ordering independent regions efficiently. It supports:

- **Polygon mode**: Input is polygon contours; gates are all vertices; output is ordered polygons for subsequent filling.
- **Fill-result mode**: Input is complete fill paths; gates are head/tail endpoints; output is reordered complete paths.

The fill stage exposes `PathOptimize` so Lua scripts can optimize regions before path output.

```mermaid
classDiagram
class RegionPathOptimizer {
+addRegion(regionId, paths)
+addPolygonRegion(regionId, polygons)
+addRoute(fromId, toId, cost)
+optimizeOrder() vector<int>
+buildPaths() PolygonsD
+buildPolygons() PolygonsD
}
class PathOptimizeLua {
+new() PathOptimizeInstance
+optimizeRegions(regions) Polygons
+optimizePolygons(regions) Polygons
}
RegionPathOptimizer <.. PathOptimizeLua : "Lua binding"
```

### Handling Complex Polygon Geometries

The fill engine handles complex geometries through:

- Clipping scan segments to polygon boundaries.
- Binary search for first/last interior points along candidate connectors.
- Union-find connectivity across adjacent rows.
- Boundary-following bridges when components change between rows.
- Fallback strategies that emit standalone segments when connections fail.

Tests explicitly cover concave U-shaped polygons to drive bridge logic and ensure zigzag paths route around open notches rather than cutting across voids.

### Fill Density Control and Material Usage

Fill density is primarily controlled by:

- `spacing`: smaller spacing increases density and material usage.
- `outwardCount` and `inwardCount`: more offset layers increase perimeter reinforcement and total material.
- `lineThickness`: influences bridge sampling and minimum area thresholds in hybrid fill.
- `mode`: zigzag fills generally produce longer continuous paths; line fills produce many short segments.

For FDM pipelines, configuration fields include:

- `fill_spacing`
- `fill_mode`
- `fill_angle`
- `wall_count`
- `top_layer_count`
- `bottom_layer_count`
- `infill_density`

These fields allow balancing structural strength, surface quality, and material consumption.

### Integrating with 2D Geometry Engine and Path Generation Systems

The fill engine relies on 2D geometry operations:

- `Offset`: Creates inward/outward polygon offsets.
- `Intersection`: Clips scan rectangles to polygon boundaries.
- `PointInPolygons`: Determines whether points lie inside polygons.
- `Integerization` / `UnIntegerization`: Converts between integer and floating-point polygon representations.

Path generation systems consume the resulting `Polygons` as either:
- Independent segments for line fills.
- Continuous polylines for zigzag fills.
- Ordered regions for path optimization.

## Dependency Analysis

```mermaid
graph LR
FillAPI["polygon_fill.hpp / polygon_fill.cpp"] --> FillEngine["PolygonFill.hpp / PolygonFill.cpp"]
FillEngine --> GeometryOps["Offset / Intersection / PointInPolygons"]
FillEngine --> LuaAdapter["LuaAdapter / LuaNewObject"]
FillAPI --> PathOpt["path_optimizer.hpp / path_optimizer.cpp"]
FillEngine --> PathOpt
Pipeline["fdm_pipeline.cpp"] --> FillAPI
Support["FdmSupport.cpp"] --> GeometryOps
```

## Performance Considerations

- **Iteration limits**: Fill algorithms use maximum iteration constants to avoid excessive computation on degenerate inputs.
- **Binary search bounds**: Connector endpoint searches are bounded by a fixed number of iterations.
- **Row adjacency constraints**: Zigzag connectors are limited to same-row or adjacent-row connections to prevent long jumps.
- **Area thresholds**: Hybrid fill skips small islands based on line thickness to avoid unnecessary micro-fills.
- **Path optimization**: Region-based TSP-like ordering reduces air moves; manual routes can override costs for known bottlenecks.

Recommendations:
- Increase `spacing` to reduce print time and material usage when strength requirements allow.
- Use `Zigzag` for better continuity and fewer retractions; use `Line` when segment independence is preferred.
- Prefer `CompositeOffsetFill` for strong borders plus internal infill.
- Use `HybridFill` when perimeter walls should be emphasized and infill concentrated centrally.
- Apply `PathOptimize.optimizeRegions` after fill to reorder complete paths.
- Apply `PathOptimize.optimizePolygons` before fill to reorder polygon regions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

Common issues and resolutions:

| Issue | Cause | Resolution |
|---|---|---|
| Lua script fails to load | Invalid script path or syntax error | Verify script path and Lua syntax; check error messages from `luaL_loadfile` / `lua_pcall`. |
| Lua function not found | Wrong function name passed | Ensure `functionName` matches the exported function in the script. |
| Lua function returns non-table | Script did not return a polygon table | Modify script to return a table of polygons or polylines. |
| Zigzag cuts across voids | Concave geometry causes disconnected components | Rely on `ZigzagFill` bridge logic; verify spacing and angle do not create overly sparse scans. |
| Too much material usage | Spacing too small or too many offset layers | Increase `spacing` or reduce `outwardCount`/`inwardCount`. |
| Path optimization throws mode mismatch | Mixing polygon regions and path regions | Use one mode per optimizer instance. |
| Honeycomb support produces no output | Overhang detection or gap offset yields empty geometry | Check overhang angle threshold, layer height, and gap settings. |

## Conclusion
The Polygon Filling API in LibHsBaSlicer provides a flexible system for generating polygon fills through built-in algorithms, composite/hybrid strategies, and Lua-driven custom patterns. It integrates tightly with the 2D geometry engine and path optimization subsystem, enabling users to balance fill strength, continuity, speed, and material usage. For most applications:

- Use `Line` for simple, independent scan segments.
- Use `SimpleZigzag` for connected fills with straightforward connectivity.
- Use `Zigzag` for robust handling of complex concave geometries.
- Use `CompositeOffsetFill` for borders plus internal infill.
- Use `HybridFill` for strong perimeter walls and centralized infill.
- Extend behavior with Lua scripts and `PathOptimize` for custom patterns and optimized path ordering.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary

| API | Purpose | Key Parameters | Output |
|---|---|---|---|
| `FillPolygon` | Dispatch built-in fill | `poly`, `spacing`, `mode`, `angle_deg` | `Polygons` |
| `FillWithBorder` | Border offsets + interior fill | `poly`, `spacing`, `border_count`, `fill_mode`, `angle_deg` | `Polygons` |
| `LuaCustomFillByFile` | Execute Lua fill script | `poly`, `scriptPath`, `functionName`, `lineThickness` | `Polygons` |
| `OffsetFill` | Concentric inward borders | `poly`, `spacing`, `join_type` | `Polygons` |
| `LineFill` | Parallel scan segments | `poly`, `spacing`, `angle_deg`, `lineThickness` | `Polygons` |
| `SimpleZigzagFill` | Connected zigzag paths | `poly`, `spacing`, `angle_deg`, `lineThickness` | `Polygons` |
| `ZigzagFill` | Advanced zigzag with bridges | `poly`, `spacing`, `angle_deg`, `lineThickness` | `Polygons` |
| `CompositeOffsetFill` | Base fill + outward/inward layers | `poly`, `spacing`, `offsetStep`, `outwardCount`, `inwardCount`, `mode`, `angle_deg`, `lineThickness`, `join_type` | `Polygons` |
| `HybridFill` | Closed borders + final island fill | `poly`, `spacing`, `offsetStep`, `outwardCount`, `inwardCount`, `mode`, `angle_deg`, `lineThickness`, `join_type` | `Polygons` |
| `LuaCustomFill` / `LuaCustomFillString` | Lua-based custom fill | `poly`, script source/path, `functionName`, `lineThickness`, optional `lua_reg` | `Polygons` |