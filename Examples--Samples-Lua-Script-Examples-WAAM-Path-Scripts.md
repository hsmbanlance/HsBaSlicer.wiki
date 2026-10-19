# WAAM Path Scripts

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
This document explains the Wire Arc Additive Manufacturing path generation system in HsBaSlicer, focusing on how WAAM-specific path planning is implemented through C++ pipelines and Lua scripts. It covers:

- WAAM path planning requirements: per-layer deposition contours, wire feed control, arc stability, multi-pass strategies, and thermal considerations.
- Specialized APIs for robot path generation, welding parameter integration, and optional spiral/vase-mode outer-wall deposition.
- Examples of implementing different path patterns using built-in export and custom Lua code generators.
- Guidance for optimizing deposition efficiency, minimizing distortion, and ensuring weld quality.

WAAM differs from bed-based processes because its output is a robot language program (ABB, KUKA, or FANUC), not a layer zip archive. The pipeline slices the model into bead layers, builds a `WeldRobotPath`, and optionally runs a Lua script to generate brand-specific robot code.

## Project Structure
The WAAM path generation stack spans three main areas:

- C ABI pipeline entry points and configuration.
- Core path export logic and data structures.
- Robot path classes and optional Lua post-processing.

```mermaid
graph TB
Client["Client / Custom Lua Pipeline"] --> CABI["C ABI<br/>waam_pipeline.h/.cpp"]
CABI --> Config["Pipeline Configuration<br/>pipeline_types.h"]
CABI --> ExportAPI["SaveWaamRobotPath<br/>waam_export.hpp/.cpp"]
ExportAPI --> WeldPath["WeldRobotPath<br/>weldrobotpath.hpp"]
ExportAPI --> Spiral["SpiralizeOuterWall<br/>spiral_path.hpp/.cpp"]
WeldPath --> BasePath["RobotPath<br/>robotpath.hpp"]
ExportAPI --> LuaGen["Lua Code Generator<br/>my_waam_path.lua"]
```

## Core Components
The WAAM path system is composed of:

- **WAAM Pipeline C ABI**: Entry points for synchronous and asynchronous execution, progress reporting, and result handling.
- **WAAM Export API**: Builds a `WeldRobotPath` from per-layer contours and welding parameters; supports spiral mode and Lua code generation.
- **Welding Data Model**: Defines welding process types, arc end behavior, and per-point welding parameters.
- **Robot Path Abstraction**: Provides base robot motion types and brand-specific code generation.
- **Spiral Outer Wall Generator**: Produces a continuous helical path for vase-like walls.
- **Lua Scripting System**: Allows custom robot code generation and integrates with the pipeline via typed definitions.

Key responsibilities:

| Component | Responsibility |
|---|---|
| `waam_pipeline.h` / `waam_pipeline.cpp` | Expose C ABI for WAAM slicing and robot path export; manage progress and results. |
| `waam_export.hpp` / `waam_export.cpp` | Convert package data into a `WeldRobotPath`; handle spiral mode and Lua post-processing. |
| `weldrobotpath.hpp` | Define welding parameters, arc end behavior, and weld-aware robot points. |
| `robotpath.hpp` | Define robot motion types, brands, and base path generation. |
| `spiral_path.hpp` / `spiral_path.cpp` | Generate continuous Z-rising outer-wall paths from closed per-layer contours. |
| `hsba_pipeline.d.lua` | Provide IDE type hints for Lua pipeline functions and WAAM export inputs. |
| `my_waam_path.lua` | Example custom robot code generator returning a complete robot program string. |

## Architecture Overview
The WAAM pipeline follows a clear flow: preprocess → slice → build robot path → export.

```mermaid
sequenceDiagram
participant Client as "Client"
participant CABI as "WAAM C ABI"
participant Slice as "Slice Layer"
participant Export as "SaveWaamRobotPath"
participant Spiral as "SpiralizeOuterWall"
participant WeldPath as "WeldRobotPath"
participant Lua as "Lua Code Generator"
Client->>CABI : "Run WAAM pipeline"
CABI->>Slice : "Build topology + parallel slice layers"
Slice-->>CABI : "Per-layer outlines + Z heights"
CABI->>Export : "Build WaamRobotPackage"
alt Spiral mode enabled
Export->>Spiral : "SpiralizeOuterWall(outlines, zs)"
Spiral-->>Export : "Continuous 3D polyline"
Export->>WeldPath : "Add travel + continuous weld points"
else Standard per-layer mode
Export->>WeldPath : "Add MoveJ travel + MoveL weld points per contour"
end
opt Custom Lua script provided
Export->>Lua : "export_waam() returns robot program text"
Lua-->>Export : "String"
else Built-in brand generator
Export->>WeldPath : "Generate ABB/KUKA/FANUC code"
end
Export-->>CABI : "Success/failure"
CABI-->>Client : "Result with output_path"
```

## Detailed Component Analysis

### WAAM Pipeline C ABI
The C ABI exposes default configuration creation, synchronous execution, asynchronous execution, and result freeing. Internally, it:

- Loads or fetches the model.
- Computes total layers from bounding box and layer heights.
- Slices layers in parallel.
- Builds a `WaamRobotPackage`.
- Calls `SaveWaamRobotPath`.
- Reports progress at key stages.

```mermaid
flowchart TD
Start(["Start RunWaamPipelineAsync"]) --> LoadModel["Load or get model"]
LoadModel --> GetInfo["Get model info + bbox"]
GetInfo --> CalcLayers["Calculate total layers"]
CalcLayers --> SliceParallel["Parallel slice layers"]
SliceParallel --> BuildPkg["Build WaamRobotPackage"]
BuildPkg --> ExportPath["SaveWaamRobotPath(pkg, output, lua_script, lua_func)"]
ExportPath --> Success{"Export success?"}
Success --> |Yes| ReturnOK["Return success + output_path"]
Success --> |No| ReturnError["Return failure + error_message"]
```

### WAAM Export API
`SaveWaamRobotPath` converts a `WaamRobotPackage` into a robot program. It:

- Validates that at least one layer exists.
- Builds a base `WeldParam` from `WaamWeldParams`.
- Chooses travel velocity from configured travel speed or a default.
- Supports two modes:
  - Spiral/vase mode: merges outer contours into a single rising weld bead.
  - Standard mode: deposits along each contour vertex.
- Optionally runs a Lua script to generate brand-specific robot code.

```mermaid
flowchart TD
Entry(["SaveWaamRobotPath"]) --> ValidateLayers{"layer_outlines empty?"}
ValidateLayers --> |Yes| Fail["Return false + 'no layers'"]
ValidateLayers --> |No| BuildWeld["Build WeldParam from WaamWeldParams"]
BuildWeld --> ChooseTravel["Use configured travel_speed or DEFAULT_ROBOT_VELOCITY"]
ChooseTravel --> Mode{"pkg.spiral_mode?"}
Mode --> |Yes| Spiral["SpiralizeOuterWall(outlines, zs)"]
Spiral --> HelixValid{"helix size >= 2?"}
HelixValid --> |Yes| AddHelixPoints["Add MoveJ travel + continuous MoveL weld points"]
HelixValid --> |No| Fallback["Fall back to per-layer deposition"]
Mode --> |No| PerLayer["For each layer + contour:<br/>MoveJ travel + MoveL weld per vertex"]
AddHelixPoints --> Save["Save with optional Lua script"]
Fallback --> Save
PerLayer --> Save
Save --> Done(["Return true/false"])
```

### Spiral Outer Wall Generator
The spiralizer selects the outermost closed contour per layer, normalizes orientation, aligns seams across layers, and emits a continuous 3D polyline where Z ramps between layers.

Key behaviors:

- Uses signed area to determine polygon orientation.
- Removes duplicate closing vertices.
- Picks the largest absolute signed-area polygon per layer.
- Aligns seam XY position across layers to keep a fixed seam line.
- Emits m+1 points per loop so the final point closes onto the next layer’s seam at the correct Z.

```mermaid
flowchart TD
Input["layer_sections + layer_zs"] --> PickOuter["Pick outermost closed loop per layer"]
PickOuter --> Normalize["Normalize loop: remove duplicate close vertex + ensure CCW"]
Normalize --> ValidLoop{"loop size >= 3?"}
ValidLoop --> |No| Skip["Skip layer"]
ValidLoop --> |Yes| Store["Store loop + z"]
Store --> Iterate["Iterate loops"]
Iterate --> Seam{"First layer?"}
Seam --> |Yes| CanonicalSeam["Canonical seam: lowest Y, then lowest X"]
Seam --> |No| NearestSeam["Nearest seam XY from previous layer"]
CanonicalSeam --> RampZ["Ramp Z from z_start to z_end over one revolution"]
NearestSeam --> RampZ
RampZ --> Emit["Emit m+1 SpiralPoint entries"]
Emit --> UpdateSeam["Update seam_x/seam_y"]
UpdateSeam --> Next["Next loop"]
Next --> Done(["Return continuous SpiralPoint[]"])
```

### Welding Robot Path Classes
The welding path system extends the base robot path abstraction with welding semantics.

Important concepts:

- `WeldProcessType`: MIG/MAG, TIG, Plasma, Laser.
- `ArcEndType`: Normal, CraterFill, SlowRetract.
- `WeldParam`: current, voltage, wire feed speed, gas flow rate, travel speed, start/crater parameters, process, arc end, schedule.
- `WeldRLPoint`: base `RLPoint` plus welding parameters and an `isWelding` flag.
- `WeldRobotPath`: accumulates weld points and generates brand-specific code.

```mermaid
classDiagram
class RLPoint {
+end
+middle
+velocity
+type
+programIndex
}
class WeldParam {
+current
+voltage
+wireFeedSpeed
+gasFlowRate
+travelSpeed
+arcStartCurrent
+arcStartVoltage
+craterFillCurrent
+craterFillVoltage
+process
+arcEnd
+weldSchedule
}
class WeldRLPoint {
+point : RLPoint
+weld : WeldParam
+isWelding : bool
}
class RobotPath {
+push_back(point)
+Save(path)
+ToString()
+getRobotType()
}
class WeldRobotPath {
+push_back(weldPoint)
+weldPoints()
+Save(path)
+ToString()
-GenerateWeldAbbCode()
-GenerateWeldKukaCode()
-GenerateWeldFanucCode()
}
WeldRLPoint --> RLPoint : "contains"
WeldRLPoint --> WeldParam : "contains"
WeldRobotPath --|> RobotPath : "extends"
```

### Lua Scripting System for WAAM
The Lua scripting system supports two WAAM-related roles:

1. **Custom robot code generator**: A Lua function `export_waam()` receives global variables such as `header`, `startProgramFunc`, `endProgramFunc`, and `points`, and must return a complete robot program string.
2. **Custom pipeline usage**: A custom WAAM pipeline can call `HsBa.saveWaamPackage` with a table containing outlines, zHeights, weld parameters, robot type, bead width, config JSON, output path, optional script path, and function name.

Typical environment:

| Global / Field | Meaning |
|---|---|
| `header` | Program header comment or metadata. |
| `startProgramFunc` | Program start identifier. |
| `endProgramFunc` | Program end identifier. |
| `points` | Array of `{ end={x,y,z}, middle={x,y,z}, velocity, type }`. |
| `HsBa.saveWaamPackage(input)` | Generates robot program from WAAM package input. |

Example pattern:

- Use `HsBa.saveWaamPackage` to generate a robot program from sliced contours.
- Provide a custom Lua file when you need brand-specific syntax beyond built-in support.
- Ensure `export_waam()` returns a string, not a table.

## Dependency Analysis
The WAAM path generation has clear dependency boundaries:

- The C ABI depends on the export API and slicing utilities.
- The export API depends on welding path classes and the spiral generator.
- The spiral generator depends only on 2D polygons and layer Z heights.
- The Lua system is optional but tightly integrated into both pipeline entry points and export saving.

```mermaid
graph LR
CABI["waam_pipeline.cpp"] --> ExportAPI["waam_export.cpp"]
CABI --> Types["pipeline_types.h"]
ExportAPI --> WeldPath["weldrobotpath.hpp"]
ExportAPI --> Spiral["spiral_path.cpp"]
WeldPath --> BasePath["robotpath.hpp"]
ExportAPI --> Lua["my_waam_path.lua"]
Types --> Proto["waam_pipeline.proto"]
```

## Performance Considerations
Optimizing WAAM path generation involves balancing deposition efficiency, thermal management, and weld quality:

- **Wire feed control**: Match wire feed speed to travel speed to maintain consistent heat input and bead geometry.
- **Arc stability**: Use appropriate current, voltage, and shielding gas flow; enable crater fill behavior to avoid arc termination defects.
- **Multi-pass deposition**: For wide beads, use multiple passes within a layer; adjust intra-layer spacing based on deposited bead width.
- **Thermal management**: Control interpass temperature to reduce residual stress and distortion; allow cooling pauses for large builds.
- **Spiral mode**: Prefer spiral/vase mode for tall, uniform cross-section walls to eliminate per-layer arc restarts and improve wall continuity.
- **Path optimization**: Minimize rapid moves and unnecessary direction changes; prefer linear moves for welding segments.
- **Layer height vs bead width**: Keep layer height proportional to bead width to avoid underfill or excessive overlap.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and their likely causes:

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Export fails with no layers | `layer_outlines` is empty | Verify slicing produced valid contours; check model height and layer height settings. |
| Spiral mode produces no path | No closed outer contours or degenerate loops | Ensure each layer has at least one valid closed polygon; verify seam alignment. |
| Robot program has incorrect brand syntax | Wrong `robot_type` or missing Lua script | Set `robot_type` to ABB/KUKA/FANUC or provide a custom Lua generator. |
| Poor weld quality at layer transitions | Frequent arc restarts or mismatched parameters | Use spiral mode for continuous walls; tune current, voltage, wire feed, and travel speed. |
| Distortion or warping | High heat input or insufficient interpass control | Reduce travel speed or increase wire feed carefully; add interpass temperature control and cooling strategy. |
| Lua generator does not run | Missing script path or wrong function name | Provide `path_lua_script` and `path_lua_func`; ensure `export_waam()` returns a string. |

## Conclusion
The HsBaSlicer WAAM path generation system provides a robust foundation for robot-based additive manufacturing. It separates slicing, welding parameter integration, path construction, and code generation, while supporting both standard per-layer deposition and continuous spiral deposition. For production use, tune welding parameters, choose appropriate path patterns, and leverage Lua scripts when brand-specific robot code requires customization.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### WAAM Configuration Fields
The WAAM pipeline configuration includes material, process, protection, robot controller, and output options.

| Field | Default | Description |
|---|---:|---|
| `layer_height` / `first_layer_height` | 0.8 / 1.0 | Bead/layer height and first layer height in mm. |
| `bead_width` | 1.2 | Deposited bead width in mm. |
| `travel_speed` / `wire_feed_speed` | 8.0 / 5.0 | Torch travel speed in mm/s and wire feed speed in m/min. |
| `arc_current` / `arc_voltage` | 180.0 / 22.0 | Welding current in A and arc voltage in V. |
| `gas_flow_rate` | 15.0 | Shielding gas flow rate in L/min. |
| `material` | Steel | Feedstock material. |
| `welding_process` | Arc | Welding process: arc or laser. |
| `protection` / `protect_gas` | Shield gas / Argon | Protection method and gas type. |
| `interpass_temperature` | 100.0 | Interpass temperature in °C. |
| `robot_type` | ABB | Target robot controller. |
| `path_lua_script` / `path_lua_func` | NULL | Optional custom robot-code generator script and function name. |
| `spiral_mode` | 0 | Deposit outer wall as one continuous rising bead. |
| `output_path` | NULL | Output robot program path. |

### Example Patterns for WAAM Path Generation

#### Zigzag Paths
Zigzag filling is available through the shared polygon fill API. In WAAM, zigzag patterns are typically used for infill or multi-pass fills rather than primary deposition contours.

Recommended approach:

- Use `HsBa.fill` with zigzag options to generate intra-layer fills.
- Combine with contour deposition for walls and zigzag for internal volume.
- Adjust spacing and angle to balance deposition efficiency and thermal distribution.

#### Spiral Paths
Spiral paths are ideal for tall, uniform cross-section parts. The system provides both a built-in spiralizer and a Lua API for spiralization.

Recommended approach:

- Enable `spiral_mode` in the WAAM pipeline configuration.
- Use `HsBa.spiralize` in custom Lua pipelines when you need explicit control over sections and Z heights.
- Ensure each layer has a closed outer contour for reliable seam alignment.

#### Adaptive Width Paths
Adaptive width paths are not directly exposed as a named WAAM API in the referenced files, but they can be implemented by adjusting bead width, spacing, and pass count based on local contour geometry.

Recommended approach:

- Compute local contour width from polygon geometry.
- Adjust `beadWidth` or number of passes per region.
- Use `offsetOperation` or `compositeOffsetFill` to create variable-width fills.
- Map adaptive decisions into per-region `WaamRobotPackage` data or custom Lua logic.