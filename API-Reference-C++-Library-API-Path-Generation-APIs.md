# Path Generation APIs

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
This document explains the path generation APIs in LibHsBaSlicer for turning sliced layers into manufacturing toolpaths. It covers:
- The PathGenerator API that converts per-layer outlines, fills, and supports into G-code or robot paths.
- Spiral/vase mode support via a continuous helical outer wall.
- Export formats: standard 3D printer G-code (Marlin/RepRap/Klipper), industrial robot programs (ABB/KUKA/FANUC), and specialized export packages (SLS, WAAM).
- Path optimization across independent regions to minimize air travel.
- Speed profiles, extrusion control, coordinate systems, data structures, and integration guidance.

## Project Structure
The path generation system is split between LibHsBaSlicer high-level APIs and reusable path output classes under paths/.

```mermaid
graph TB
subgraph "LibHsBaSlicer Path APIs"
PG["PathGenerator<br/>GenerateGCodePath / V2 / Spiral"]
SP["SpiralPath<br/>SpiralizeOuterWall"]
PO["RegionPathOptimizer<br/>optimizeOrder/buildPaths/buildPolygons"]
SLS["SLS Export Package"]
WAAM["WAAM Export Package"]
end
subgraph "Path Output Classes"
IP["IPath"]
LP["LayersPath"]
GP["GCodePath"]
RP["RobotPath"]
WRP["WeldRobotPath"]
end
PG --> GP
PG --> LP
SP --> GP
PO --> LP
SLS --> LP
WAAM --> RP
GP --> LP
RP --> IP
WRP --> RP
```

## Core Components
- FdmPathConfig: configuration for basic G-point generation (layer height, line width, speeds, units, extrusion multiplier).
- LayerPathData: per-layer container of outlines, fills, supports, and Z height.
- PointsPath: simple sequence of GPoints with units.
- GCodePath: multi-firmware G-code generator with header/footer, retraction, speed profiles, and continuous spiral wall support.
- RobotPath/WeldRobotPath: brand-specific robot program generators (ABB/KUKA/FANUC) with optional welding parameters.
- LayersPath: layer-based storage with Lua-driven serialization.
- RegionPathOptimizer: region visit order optimizer using AreaGraph/TSP and greedy intra-region arrangement.
- SpiralPath: continuous helical outer-wall generation for vase/spiral modes.

## Architecture Overview
The typical flow from sliced layers to machine code:

```mermaid
sequenceDiagram
participant App as "Caller"
participant PG as "PathGenerator"
participant SP as "SpiralPath"
participant GP as "GCodePath"
participant RP as "RobotPath"
participant Out as "File/Output"
App->>PG : GenerateGCodePathV2(layer_data, config, printer_config)
PG->>GP : push_back(layer_config, combined_polygons)
App->>GP : ToGCode(firmware)
GP->>GP : GenerateHeader()
GP->>GP : GenerateLayerGCode(i)
GP->>GP : GenerateFooter()
GP-->>App : gcode string
App->>Out : SaveGCode(path, firmware)
App->>PG : GenerateGCodePathSpiral(outlines, zs, printer_config)
PG->>SP : SpiralizeOuterWall(outlines, zs)
SP-->>PG : vector<SpiralPoint>
PG->>GP : setContinuousWall(wall)
GP-->>App : ToGCode(firmware) includes continuous wall
```

## Detailed Component Analysis

### PathGenerator API
Responsibilities:
- Convert per-layer polygons into G-point sequences or layered G-code.
- Provide firmware-aware G-code generation (V2).
- Generate spiralized outer walls for vase mode.

Key methods:
- PolygonsToGPoints: convert PolygonsD to GPoint sequence with travel/print moves and extrusion calculation.
- GenerateGCodePath: build a PointsPath by concatenating outline/fill/support segments per layer.
- GenerateGCodePathV2: build a GCodePath with per-layer polygon groups and Z metadata.
- GenerateGCodePathSpiral: compute a continuous helix and attach it to GCodePath.

Extrusion model:
- Segment length computed from consecutive vertices.
- Extrusion volume = line_width × layer_height × segment_length; E value derived from filament cross-section area and multiplier.

Speed profile:
- Travel vs print speeds controlled by FdmPathConfig.
- First layer may use a dedicated first_layer_speed in GCodePath.

Coordinate system:
- X/Y are planar coordinates from sliced polygons; Z is absolute build height.

```mermaid
flowchart TD
Start(["Start"]) --> ReadLayer["Read LayerPathData<br/>outlines, fills, supports, z"]
ReadLayer --> ForEachPoly["For each polygon"]
ForEachPoly --> IsEmpty{"Polygon empty?"}
IsEmpty --> |Yes| NextPoly["Next polygon"]
IsEmpty --> |No| Travel["Travel to start (G0)<br/>velocity = travel_speed"]
Travel --> PrintSeg["For each segment:<br/>Compute dx, dy, seg_len"]
PrintSeg --> Extrude{"is_extrude?"}
Extrude --> |Yes| CalcE["E = line_width * layer_height * seg_len * multiplier"]
Extrude --> |No| SkipE["E = 0"]
CalcE --> Move["Move (G1) to next vertex<br/>velocity = print/travel"]
SkipE --> Move
Move --> NextSeg["Next segment"]
NextSeg --> DoneLayer["Done layer"]
DoneLayer --> End(["End"])
```

### SpiralPath Implementation
Purpose:
- Build a single continuous deposition path that rises through layers without retractions or per-layer travel jumps.

Algorithm highlights:
- Select outermost closed contour per layer (largest absolute signed area).
- Normalize loops to CCW and remove duplicate closing vertex.
- Align seam across layers by rotating loop start to nearest XY point to previous seam; canonical seam for first layer.
- Emit points along loop while linearly ramping Z from current layer height to next layer’s height; last layer traversed flat.

Data structure:
- SpiralPoint: x, y, z per point on the continuous wall.

```mermaid
flowchart TD
A["Input: layer_sections[], layer_zs[]"] --> B["Pick outermost closed loop per layer"]
B --> C{"Valid loop size >= 3?"}
C --> |No| D["Skip layer"]
C --> |Yes| E["Normalize loop (CCW, remove dup close)"]
E --> F["Set seam: canonical for first layer,<br/>nearest to prev seam for others"]
F --> G["For k=0..m:<br/>pt = loop[(start+k)%m]<br/>frac = k/m<br/>z = z_start + (z_end - z_start)*frac"]
G --> H["Append SpiralPoint(x,y,z)"]
H --> I["Update seam_x, seam_y"]
I --> J{"More layers?"}
J --> |Yes| F
J --> |No| K["Return continuous wall"]
```

### GCodePath: Multi-Firmware G-code Generation
Capabilities:
- Header/footer generation for Marlin, RepRap, Klipper.
- Per-layer G-code emission with travel/retraction handling.
- Continuous wall emission for spiral/vase mode.
- Lua post-processing hook to modify generated G-code.

Configuration:
- GCodePrinterConfig includes nozzle/filament dimensions, temperatures, speeds, retraction settings, relative/absolute extrusion, and extrusion multiplier.

Extrusion calculation:
- Volume = line_width × layer_height × segment_length.
- Filament area = π × (filament_diameter/2)^2.
- E = (volume / area) × extrusion_multiplier.

Speed profile:
- First layer uses first_layer_speed; other layers use print_speed.
- Travel moves use travel_speed.

Export:
- ToGCode(firmware) returns complete G-code string.
- SaveGCode writes to file.
- ToGCode(firmware, script, lua_reg) runs Lua post-processing.

```mermaid
classDiagram
class GCodePath {
+printerConfig() GCodePrinterConfig
+ToGCode(firmware) string
+SaveGCode(path, firmware) void
+ToGCode(firmware, script, lua_reg) string
+setContinuousWall(wall) void
+hasContinuousWall() bool
-GenerateHeader(fw) string
-GenerateFooter(fw) string
-GenerateLayerGCode(idx, fw) string
-GenerateContinuousWall() string
-CalcExtrusion(seg_len) double
-continuous_wall_ : vector<PathPoint3D>
}
class LayersPath {
+push_back(config, polygons) void
+ToString() string
+Save(...)
}
class PathPoint3D {
+x double
+y double
+z double
}
GCodePath --|> LayersPath
GCodePath --> PathPoint3D : "uses"
```

### RobotPath and WeldRobotPath: Industrial Robot Programs
Capabilities:
- Generate brand-specific robot programs for ABB, KUKA, FANUC.
- Support joint/linear/circular moves and program block markers.
- Optional Lua post-processing to customize output.
- WeldRobotPath augments points with welding parameters and arc start/end logic.

Data model:
- RLPoint: end position, middle (for circular), velocity, type, program index.
- WeldRLPoint: base RLPoint plus WeldParam and isWelding flag.
- WeldParam: current, voltage, wire feed, gas flow, travel speed, arc start values, process type, arc end strategy.

```mermaid
classDiagram
class RobotPath {
+push_back(point) void
+ToString() string
+Save(...)
-GenerateAbbCode() string
-GenerateKukaCode() string
-GenerateFanucCode() string
-points_ : vector<RLPoint>
-startPoint_ : OutPoints3
}
class WeldRobotPath {
+push_back(weldPoint) void
+ToString() string
-GenerateWeldAbbCode() string
-GenerateWeldKukaCode() string
-GenerateWeldFanucCode() string
-weldPoints_ : vector<WeldRLPoint>
}
class RLPoint {
+end : OutPoints3
+middle : OutPoints3
+velocity float
+type RLPointType
+programIndex size_t
}
class WeldParam {
+current float
+voltage float
+wireFeedSpeed float
+gasFlowRate float
+travelSpeed float
+arcStartCurrent float
+arcStartVoltage float
+craterFillCurrent float
+craterFillVoltage float
+process WeldProcessType
+arcEnd ArcEndType
+weldSchedule int
}
WeldRobotPath --|> RobotPath
WeldRobotPath --> WeldParam : "uses"
RobotPath --> RLPoint : "stores"
```

### LayersPath and IPath: Base Abstractions
- IPath defines generic save/serialize interfaces with optional Lua post-processing.
- LayersPath stores ordered layers with free-form config strings and polygon sets, supporting native SQLite persistence and Lua-driven serialization.

Use cases:
- GCodePath extends LayersPath to add firmware-specific G-code generation.
- SLS/WAAM exports leverage layer polygon data and optional spiral mode.

### Path Optimization: RegionPathOptimizer
Goal:
- Minimize total air travel between independent polygon regions by solving an inter-region visit order (TSP) and arranging intra-region entry/exit greedily.

Modes:
- Polygon mode (pre-fill): gates are all polygon vertices; outputs polygons in optimized order.
- Fill-result mode (post-fill): gates are endpoints of polylines; outputs complete fill paths.

API:
- addRegion/addPolygonRegion: register regions.
- addRoute: override inter-region cost.
- optimizeOrder: solve TSP and return region tour.
- buildPaths/buildPolygons: produce ordered output depending on mode.

Lua bindings:
- RegisterLuaPathOptimizeFunctions exposes PathOptimize.new(), optimizeRegions(), optimizePolygons().
- Convenience functions: LuaOptimizeRegionPaths*, LuaOptimizeRegionPolygons*.

```mermaid
flowchart TD
R0["Add Regions<br/>addRegion/addPolygonRegion"] --> R1["Build AreaGraph<br/>gates + internal costs"]
R1 --> R2["Inter-region routes<br/>auto or manual addRoute"]
R2 --> R3["solveTSP / shortestPath"]
R3 --> R4["Entry gates per region"]
R4 --> R5{"Mode?"}
R5 --> |Fill-result| R6["arrangeRegionPaths<br/>greedy endpoint chaining"]
R5 --> |Polygon| R7["arrangeRegionPolygons<br/>rotate to nearest vertex"]
R6 --> R8["buildPaths() -> PolygonsD"]
R7 --> R9["buildPolygons() -> PolygonsD"]
```

### Export Packages: SLS and WAAM
- SLS package carries per-layer outlines, Z heights, JSON config, and optional spiral_mode flag exposing a continuous spiral path to Lua scripts.
- WAAM package carries per-layer deposition contours, Z heights, weld parameters, robot type, bead width, config JSON, and spiral_mode for continuous weld beads.

Both provide Lua-driven export/save APIs to generate final outputs (archives, databases, robot programs).

## Dependency Analysis
High-level dependencies among core components:

```mermaid
graph LR
PG["PathGenerator"] --> GP["GCodePath"]
PG --> LP["LayersPath"]
SP["SpiralPath"] --> GP
PO["RegionPathOptimizer"] --> LP
SLS["SLS Export"] --> LP
WAAM["WAAM Export"] --> RP["RobotPath"]
GP --> LP
WRP["WeldRobotPath"] --> RP
RP --> IP["IPath"]
```

## Performance Considerations
- Extrusion computation:
  - Avoid repeated sqrt where possible; precompute segment lengths when iterating polygons.
  - Use relative extrusion to reduce cumulative floating-point drift if your firmware supports it.
- Spiralization:
  - Ensure consistent winding (CCW) and seam alignment to avoid unnecessary zig-zags.
  - Validate that each layer has at least one valid closed contour; otherwise, fallback to per-layer mode.
- Region optimization:
  - Prefer polygon-mode optimization before filling for large sparse outlines to reduce fill work.
  - Use addRoute to encode known constraints (e.g., avoid long air moves across obstacles).
- G-code generation:
  - Batch layer writes; avoid excessive string reallocations.
  - Tune first_layer_speed and retraction settings to balance quality and speed.
- Robot program generation:
  - Group linear/circular moves appropriately; minimize program block overhead.
  - Use Lua post-processing to tailor motion commands to specific controller capabilities.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Malformed layer Z metadata:
  - If layer config string does not match expected format, GCodePath falls back to default Z height. Ensure GenerateGCodePathV2 passes correct "Z:<value>" strings.
- Lua errors during export:
  - Check load and runtime errors returned by Lua; ensure scripts are syntactically correct and required globals are provided.
- Empty or invalid polygons:
  - Spiralization skips layers without valid closed contours; verify input outlines.
- Mixing optimizer modes:
  - Do not mix polygon and fill-result regions within one RegionPathOptimizer instance; choose one mode per optimizer.
- File I/O failures:
  - SaveGCode and Save* methods throw on open/write failures; validate output paths and permissions.

## Conclusion
LibHsBaSlicer’s path generation APIs provide a robust pipeline from sliced layers to machine-ready toolpaths:
- PathGenerator offers straightforward conversion to G-points and layered G-code, plus spiral/vase mode.
- GCodePath delivers multi-firmware G-code with configurable speed profiles and extrusion control.
- RobotPath/WeldRobotPath enable industrial robot programming with brand-specific syntax and optional welding parameters.
- RegionPathOptimizer reduces air travel via TSP-based ordering and greedy intra-region arrangement.
- Export packages (SLS, WAAM) integrate with Lua scripts for flexible downstream processing.

Adopt these APIs to streamline path generation, improve print quality, and integrate seamlessly with diverse manufacturing equipment.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Coordinate Systems and Data Structures
- Planar coordinates (X/Y) come from sliced polygons; Z is absolute build height.
- Key structures:
  - FdmPathConfig: path generation parameters.
  - LayerPathData: per-layer outlines/fills/supports and Z.
  - SpiralPoint: continuous wall point with per-point Z.
  - PathPoint3D: 3D point used by GCodePath continuous wall.
  - RLPoint/WeldRLPoint: robot path points with motion types and welding parameters.
  - OutPoints3: generic 3D output point.

### Examples and Usage Patterns
- Generate basic G-code path:
  - Build LayerPathData vectors with outlines/fills/supports and Z heights.
  - Call GenerateGCodePath or GenerateGCodePathV2 with FdmPathConfig and GCodePrinterConfig.
  - Use ToGCode(Marlin/RepRap/Klipper) and SaveGCode to write files.
- Enable spiral/vase mode:
  - Compute outer contours per layer and call GenerateGCodePathSpiral.
  - The resulting GCodePath emits a continuous rising wall without per-layer retractions.
- Optimize region order:
  - Use RegionPathOptimizer.addPolygonRegion or addRegion, then optimizeOrder and buildPolygons/buildPaths.
- Export to robots:
  - Populate RobotPath or WeldRobotPath with RLPoint/WeldRLPoint entries.
  - ToString or Save produces ABB/KUKA/FANUC programs; optionally post-process with Lua.

[No sources needed since this section provides general guidance]