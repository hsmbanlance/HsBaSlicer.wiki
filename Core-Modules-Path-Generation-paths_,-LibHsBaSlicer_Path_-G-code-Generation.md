# G-code Generation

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
This document explains the G-code generation system used by HsBaSlicer for FDM 3D printing. It focuses on:

- The `GCodePath` class, which turns layer data into firmware-specific G-code strings or files.
- The `GCodeFirmware` enumeration covering Marlin, RepRap/RRF, and Klipper.
- The `GCodePrinterConfig` structure with nozzle diameter, filament diameter, temperatures, speeds, retraction settings, extrusion mode, and related print parameters.
- The `ToGCode()` methods for standard and Lua-post-processed output.
- The `SaveGCode()` method for writing G-code to disk.
- How continuous spiral walls implement vase/spiralize mode.
- Parameter validation behavior and performance considerations for large models.

The goal is to help both new users and advanced integrators configure different printers, generate correct G-code, and customize output through Lua scripts.

## Project Structure
The G-code generation logic lives primarily under the `paths` module, with supporting type definitions in `pipelinetypes`, Lua integration in `LibHsBaSlicer/Extends`, and behavioral verification in tests.

```mermaid
graph TB
A["paths/gcodepath.hpp<br/>Class & enum declarations"] --> B["paths/gcodepath.cpp<br/>Header/footer/layer/G-code generation"]
C["pipelinetypes/pipeline_types.h<br/>C-compatible FDM config & firmware enum"] --> D["LibHsBaSlicer/Extends/lua_pipeline.cpp<br/>Lua bridge to G-code path"]
E["tests/PathsOut/gcode_path_test.cpp<br/>Behavioral tests"] --> B
D --> B
```

## Core Components
This section documents the main types and responsibilities relevant to G-code generation.

### GCodeFirmware Enumeration
`GCodeFirmware` selects the target printer firmware and controls header/footer commands:

| Enum Value | Firmware | Key Output Differences |
|---|---|---|
| `Marlin` | Marlin | Uses M104/M109 temperature waits, G92 E0 reset, M82/M83 extrusion mode, no dedicated fan-on command in header. |
| `RepRap` | RepRap/RRF | Adds M106 fan-on in header and M107 fan-off in footer. |
| `Klipper` | Klipper | Adds SET_PRESSURE_ADVANCE, M220/M221 speed/flow percentage, and SET_FAN_SPEED commands. |

These behaviors are verified by tests that assert firmware-specific comments and commands appear only for the selected firmware.

### GCodePrinterConfig Structure
`GCodePrinterConfig` holds the printer parameters used during G-code generation.

| Field | Default | Meaning |
|---|---:|---|
| `nozzle_diameter` | 0.4 | Nozzle diameter in millimeters. |
| `filament_diameter` | 1.75 | Filament diameter in millimeters. |
| `nozzle_temp` | 200.0 | Nozzle temperature in degrees Celsius. |
| `bed_temp` | 60.0 | Bed temperature in degrees Celsius. |
| `retract_length` | 1.0 | Retraction length in millimeters. |
| `retract_speed` | 40.0 | Retraction speed in mm/s. |
| `print_speed` | 50.0 | Normal print speed in mm/s. |
| `travel_speed` | 100.0 | Travel speed in mm/s. |
| `first_layer_speed` | 20.0 | First-layer print speed in mm/s. |
| `layer_height` | 0.2 | Layer height in millimeters. |
| `line_width` | 0.4 | Extrusion line width in millimeters. |
| `extrusion_multiplier` | 1.0 | Extrusion volume multiplier. |
| `relative_extrusion` | false | Use relative extrusion (M83); otherwise absolute extrusion (M82). |
| `enable_retraction` | true | Enable retraction/unretraction on travel moves between polygons. |

These defaults are also reflected in the C-compatible FDM pipeline configuration, where the same fields exist as part of `HsBaFdmPipelineConfig_t`.

### PathPoint3D and Continuous Spiral Walls
A continuous wall is a sequence of 3D points with distinct Z values. It represents an extrusion-continuous helix used by spiralize/vase mode.

| Field | Type | Meaning |
|---|---|---|
| `x` | double | X coordinate. |
| `y` | double | Y coordinate. |
| `z` | double | Z coordinate; rises continuously across layers. |

When `setContinuousWall()` is called, `ToGCode()` emits this wall before per-layer polygon data. If empty, normal per-layer output is unchanged.

### GCodePath Class Responsibilities
`GCodePath` extends layer storage and adds G-code generation capabilities:

- Constructor accepts `GCodePrinterConfig` and an optional callback.
- `ToGCode(firmware)` generates a complete G-code string.
- `SaveGCode(path, firmware)` writes the generated G-code to a file.
- `ToGCode(firmware, script, lua_reg)` optionally runs a Lua post-processing script.
- `printerConfig()` exposes the stored printer configuration.
- `setContinuousWall()` and `hasContinuousWall()` manage spiralized outer walls.

Private helpers include:

- `GenerateHeader(firmware)`
- `GenerateFooter(firmware)`
- `GenerateLayerGCode(layer_idx, firmware)`
- `GenerateContinuousWall()`
- `CalcExtrusion(segment_length)`

```mermaid
classDiagram
class LayersPath {
+push_back(config, polygons)
+layers_
}
class GCodePath {
-printer_config_ : GCodePrinterConfig
-continuous_wall_ : vector<PathPoint3D>
+GCodePath(config, callback)
+~GCodePath()
+ToGCode(firmware) string
+SaveGCode(path, firmware) void
+ToGCode(firmware, script, lua_reg) string
+printerConfig() GCodePrinterConfig
+setContinuousWall(wall) void
+hasContinuousWall() bool
-GenerateHeader(fw) string
-GenerateFooter(fw) string
-GenerateLayerGCode(layer_idx, fw) string
-GenerateContinuousWall() string
-CalcExtrusion(segment_length) double
}
class GCodeFirmware {
<<enumeration>>
Marlin
RepRap
Klipper
}
class GCodePrinterConfig {
+float nozzle_diameter
+float filament_diameter
+float nozzle_temp
+float bed_temp
+float retract_length
+float retract_speed
+float print_speed
+float travel_speed
+float first_layer_speed
+float layer_height
+float line_width
+float extrusion_multiplier
+bool relative_extrusion
+bool enable_retraction
}
class PathPoint3D {
+double x
+double y
+double z
}
GCodePath --|> LayersPath : "inherits"
GCodePath --> GCodeFirmware : "uses"
GCodePath --> GCodePrinterConfig : "stores"
GCodePath --> PathPoint3D : "spiral wall"
```

## Architecture Overview
At a high level, G-code generation follows this flow:

1. Layer data is added via `LayersPath::push_back`, including a layer configuration string such as `"Z:<height>"` and one or more polygons.
2. `ToGCode(firmware)` builds:
   - A firmware-specific header.
   - An optional continuous spiral wall.
   - Per-layer G-code.
   - A firmware-specific footer.
3. `SaveGCode(path, firmware)` serializes the result to disk.
4. `ToGCode(firmware, script, lua_reg)` can post-process the base G-code through Lua.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant GPath as "GCodePath"
participant Header as "GenerateHeader"
participant Wall as "GenerateContinuousWall"
participant Layer as "GenerateLayerGCode"
participant Footer as "GenerateFooter"
participant File as "Filesystem"
participant Lua as "Lua Engine"
Caller->>GPath : ToGCode(firmware)
GPath->>Header : GenerateHeader(firmware)
alt Continuous wall present
GPath->>Wall : GenerateContinuousWall()
end
loop For each layer
GPath->>Layer : GenerateLayerGCode(index, firmware)
end
GPath->>Footer : GenerateFooter(firmware)
GPath-->>Caller : Complete G-code string
Caller->>GPath : SaveGCode(path, firmware)
GPath->>File : Write binary file
File-->>GPath : Success or error
Caller->>GPath : ToGCode(firmware, script, lua_reg)
GPath->>GPath : ToGCode(firmware)
GPath->>Lua : Initialize state, run lua_reg, load script
Lua-->>GPath : Return modified G-code or fallback
GPath-->>Caller : Final G-code string
```

## Detailed Component Analysis

### G-code Header and Footer Generation
The header sets up the printer environment, while the footer performs cleanup.

Key behaviors:

- All three firmware targets set nozzle and bed temperatures, home axes, wait for temperatures, reset extruder position, and select absolute or relative extrusion based on `relative_extrusion`.
- RepRap adds a fan-on command in the header and fan-off in the footer.
- Klipper adds pressure advance, speed/flow percentage, and fan control using Klipper-style commands.
- The footer retracts according to `retract_length` and `retract_speed`, lifts Z, homes X/Y, and disables motors.

Feed rates use a constant factor converting mm/s to mm/min.

```mermaid
flowchart TD
Start(["GenerateHeader"]) --> Comment["Write generator comment and firmware name"]
Comment --> PrintParams["Write nozzle/filament/layer info"]
PrintParams --> SelectFW{"Target firmware?"}
SelectFW --> |Marlin| MarlinCmds["Set temps, home, wait, reset E, M82/M83, lift Z"]
SelectFW --> |RepRap| RepRapCmds["Same as Marlin plus fan on full"]
SelectFW --> |Klipper| KlipperCmds["Same as Marlin plus pressure advance, M220/M221, SET_FAN_SPEED"]
MarlinCmds --> End(["Return header"])
RepRapCmds --> End
KlipperCmds --> End
```

### Layer G-code Generation and Extrusion Calculation
For each layer:

1. The layer index is written as a comment.
2. The Z height is parsed from the layer configuration string.
3. Feed rate uses `first_layer_speed` for the first layer and `print_speed` for later layers.
4. Travel feed rate uses `travel_speed`.
5. Between polygons, retraction and unretraction may be inserted if enabled.
6. Each segment computes extrusion using line width, layer height, filament diameter, and extrusion multiplier.
7. Absolute extrusion accumulates E values; relative extrusion emits incremental E values.

```mermaid
flowchart TD
Enter(["GenerateLayerGCode"]) --> BoundsCheck{"Valid layer index?"}
BoundsCheck --> |No| Empty["Return empty string"]
BoundsCheck --> |Yes| ParseZ["Parse Z height from layer config"]
ParseZ --> Speeds["Select first-layer or normal print speed"]
Speeds --> MoveZ["Move to Z at travel feed"]
MoveZ --> Polygons["Iterate polygons"]
Polygons --> RetractCheck{"Enable retraction and not first move?"}
RetractCheck --> |Yes| Retract["Emit retract move"]
RetractCheck --> |No| TravelStart["Travel to polygon start"]
Retract --> TravelStart
TravelStart --> UnretractCheck{"Enable retraction and not first move?"}
UnretractCheck --> |Yes| Unretract["Emit unretract move"]
UnretractCheck --> |No| Segments["Iterate polygon segments"]
Unretract --> Segments
Segments --> CalcE["Calculate E from segment length and printer config"]
CalcE --> ModeCheck{"Relative extrusion?"}
ModeCheck --> |Yes| RelEmit["Emit G1 with incremental E"]
ModeCheck --> |No| AbsEmit["Accumulate E and emit G1"]
RelEmit --> NextSegment["Next segment"]
AbsEmit --> NextSegment
NextSegment --> MoreSegments{"More segments?"}
MoreSegments --> |Yes| Segments
MoreSegments --> |No| NextPolygon["Next polygon"]
NextPolygon --> MorePolygons{"More polygons?"}
MorePolygons --> |Yes| Polygons
MorePolygons --> |No| Exit(["Return layer G-code"])
```

### Continuous Spiral Wall for Vase Mode
The continuous wall is emitted as one unbroken extrusion path whose Z rises across layers. This is the core of spiralize/vase mode.

Important rules:

- At least two points are required; fewer points produce no output.
- No retraction is inserted between wall points, keeping the wall extrusion-continuous.
- The wall is emitted before per-layer polygon data.
- Both absolute and relative extrusion modes are supported.

```mermaid
flowchart TD
Start(["GenerateContinuousWall"]) --> SizeCheck{"Wall has at least 2 points?"}
SizeCheck --> |No| Empty["Return empty string"]
SizeCheck --> |Yes| MoveBase["Travel to base point at travel speed"]
MoveBase --> Loop["For each next point"]
Loop --> Length["Compute segment length"]
Length --> CalcE["Compute E from geometry and printer config"]
CalcE --> Emit["Emit G1 with X/Y/Z/E/F"]
Emit --> MorePoints{"More points?"}
MorePoints --> |Yes| Loop
MorePoints --> |No| Done(["Return continuous wall G-code"])
```

### ToGCode() Methods
There are two overloads:

1. `ToGCode(firmware)` returns the standard G-code string.
2. `ToGCode(firmware, script, lua_reg)` optionally applies Lua post-processing.

Standard generation order:

1. Header.
2. Continuous wall if present.
3. Per-layer G-code.
4. Footer.

Lua post-processing:

- If the script is empty, it returns the standard G-code.
- Otherwise, it initializes Lua, opens libraries, runs an optional registration callback, pushes globals, loads and executes the script, and returns either the returned string, the global `result`, or falls back to the base G-code.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant GPath as "GCodePath"
participant Base as "ToGCode(firmware)"
participant Lua as "Lua Engine"
Caller->>GPath : ToGCode(firmware, script, lua_reg)
alt Script empty
GPath->>Base : Standard generation
Base-->>GPath : Base G-code
GPath-->>Caller : Base G-code
else Script provided
GPath->>Base : Standard generation
Base-->>GPath : Base G-code
GPath->>Lua : MakeUniqueLuaState(), open libs
alt Registration callback provided
GPath->>Lua : lua_reg(L)
end
GPath->>Lua : Push gcode, firmware, printer_config
GPath->>Lua : Load and call script
alt Script returns string
Lua-->>GPath : Modified G-code
GPath-->>Caller : Modified G-code
else Global result exists
Lua-->>GPath : result string
GPath-->>Caller : result string
else No usable return
GPath-->>Caller : Base G-code
end
end
```

### SaveGCode() File Output
`SaveGCode(path, firmware)`:

- Generates the full G-code string.
- Opens the destination file in binary mode.
- Writes the G-code content.
- Throws a project `RuntimeError` if the file cannot be opened.

Tests verify successful file creation and error propagation when the parent directory does not exist.

### Lua Post-processing Integration
The Lua integration supports:

- Reading layer data and generating G-code through the Lua pipeline bridge.
- Injecting globals:
  - `gcode`: the base G-code string.
  - `firmware`: lowercase firmware name (`marlin`, `reprap`, `klipper`).
  - `printer_config`: table containing nozzle temperature, bed temperature, print speed, travel speed, layer height, line width, and total layer count.
- Returning a modified G-code string from the script.
- Falling back to the global `result` variable if nothing is returned.
- Throwing `RuntimeError` for Lua load or runtime errors.

The Lua bridge also maps Lua-side configuration fields to `GCodePrinterConfig` and `GCodeFirmware`.

### Relationship Between Layer Data and G-code Commands
Layer data drives G-code as follows:

- Each layer contributes a `;LAYER:n` comment.
- The layer’s Z value comes from the layer configuration string.
- Polygon boundaries determine travel moves and extrusion segments.
- Multiple polygons in one layer trigger retraction/unretraction between them when enabled.
- Extrusion values depend on geometry and `GCodePrinterConfig`.

```mermaid
flowchart TD
LayerData["Layer data<br/>config + polygons"] --> Z["Parse Z height"]
Z --> LayerComment["Write layer comment"]
LayerComment --> Polygons["Iterate polygons"]
Polygons --> Moves["Travel and extrusion moves"]
Moves --> EValues["Absolute or relative E values"]
EValues --> GCode["Final layer G-code"]
```

### Parameter Validation Rules
Validation behavior observed in the implementation and tests:

- Invalid or out-of-range Z values in the layer configuration fall back to zero rather than failing the entire generation.
- A continuous wall with fewer than two points produces no output.
- Missing or unwritable output paths raise `RuntimeError`.
- Lua load or runtime errors raise `RuntimeError`.
- Relative vs absolute extrusion changes both mode commands and E-value handling.
- Disabling retraction removes retract/unretract moves.

## Dependency Analysis
The G-code generation system depends on several internal components:

- `LayersPath` provides layer storage and iteration.
- `GCodeFirmware` controls firmware-specific command selection.
- `GCodePrinterConfig` supplies geometric and thermal parameters.
- Lua engine integration enables post-processing.
- Tests validate firmware differences, layer behavior, spiral mode, file I/O, and Lua behavior.

```mermaid
graph LR
LayersPath["LayersPath"] --> GCodePath["GCodePath"]
GCodeFirmware["GCodeFirmware"] --> GCodePath
GCodePrinterConfig["GCodePrinterConfig"] --> GCodePath
LuaEngine["Lua Engine"] --> GCodePath
Tests["gcode_path_test.cpp"] --> GCodePath
```

## Performance Considerations
For large models, consider these aspects:

- **String construction**: G-code is built using string streams. Very large models can produce large intermediate strings.
- **Per-segment calculations**: Every polygon segment computes distance, extrusion, and formatting. This is linear in the number of segments.
- **Retraction overhead**: Enabling retraction adds extra moves between polygons.
- **Lua post-processing**: Initializing Lua, loading scripts, and executing scripts add overhead; avoid heavy computation inside Lua unless necessary.
- **File I/O**: `SaveGCode` writes the complete G-code string to disk; ensure sufficient disk space and write permissions.
- **First-layer speed**: Using a lower first-layer speed reduces feed rate for the first layer but increases total print time.

Practical recommendations:

- Prefer reasonable layer heights and line widths to avoid excessive segment counts.
- Disable retraction if your printer/material does not benefit from it.
- Keep Lua post-processing scripts lightweight.
- Validate output paths before calling `SaveGCode`.
- For vase mode, ensure the continuous wall contains enough points to represent the desired spiral without unnecessary fragmentation.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Symptom: Wrong firmware commands appear
**Likely cause:** Incorrect `GCodeFirmware` value or mixing configurations.

**Checks:**

- Verify the firmware passed to `ToGCode()` or `SaveGCode()`.
- Confirm header/footer assertions match the expected firmware.
- Check that RepRap includes fan commands and Klipper includes pressure advance and speed/flow percentage commands.

### Symptom: Z height is always zero
**Likely cause:** Malformed layer configuration string.

**Checks:**

- Ensure the layer configuration starts with `"Z:"` followed by a valid numeric value.
- Remember that invalid or out-of-range values fall back to zero.

### Symptom: Vase mode prints nothing or breaks continuity
**Likely cause:** Insufficient continuous wall points or unexpected retraction.

**Checks:**

- Provide at least two points to `setContinuousWall()`.
- Do not insert retraction between continuous wall points; the implementation intentionally avoids it.
- Verify that the wall Z values rise as intended.

### Symptom: SaveGCode fails
**Likely cause:** Invalid or unwritable output path.

**Checks:**

- Ensure the parent directory exists and is writable.
- Catch `RuntimeError` when saving.

### Symptom: Lua post-processing throws an error
**Likely cause:** Lua syntax error or runtime error in the script.

**Checks:**

- Validate the Lua script independently.
- Inspect the thrown `RuntimeError` message.
- Use simple return statements to test basic integration.

## Conclusion
The G-code generation system in HsBaSlicer centers on `GCodePath`, which converts layered geometry into firmware-aware G-code. It supports Marlin, RepRap, and Klipper through explicit header and footer generation, handles absolute and relative extrusion, manages retraction, and supports continuous spiral walls for vase mode. Configuration is controlled by `GCodePrinterConfig`, while Lua integration allows flexible post-processing. For large models, careful attention to geometry, retraction, and Lua script complexity helps maintain performance and reliability.

[No sources needed since this section summarizes without analyzing specific files]