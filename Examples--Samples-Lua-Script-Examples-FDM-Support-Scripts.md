# FDM Support Scripts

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
This document explains the FDM support structure system and its Lua scripting interface. It covers how overhangs are detected, how support cross-sections are generated per layer, and how density and pattern control influence the final support geometry. It also documents the C++ support generator interface, the Lua-based custom support pipeline, and the available APIs for creating supports, connecting them to model layers, and optimizing results. Finally, it provides practical guidance for implementing tree supports, dense supports, and custom patterns while balancing strength, printability, and material usage.

## Project Structure
The FDM support system is implemented under the `support` directory with a clear separation between:
- Abstract generator interface and shared configuration
- Built-in FDM strategies (plane, tree, honeycomb)
- Overhang detection logic
- Lua integration for custom scripts and built-in helpers

```mermaid
graph TB
subgraph "Support Core"
IS["ISupport.hpp"]
CFG["SupportConfig.hpp"]
OHD["OverhangDetector.hpp/.cpp"]
end
subgraph "FDM Strategies"
PLANE["FdmPlaneSupport"]
TREE["FdmTreeSupport"]
HONEY["FdmHoneycombSupport"]
end
subgraph "Lua Integration"
LSUP["LuaSupport.hpp/.cpp"]
LADP["LuaAdapter.hpp/.cpp"]
end
SAMPLE["samples/FDM/scripts/my_support.lua"]
IS --> PLANE
IS --> TREE
IS --> HONEY
IS --> LSUP
CFG --> PLANE
CFG --> TREE
CFG --> HONEY
CFG --> LSUP
OHD --> PLANE
OHD --> TREE
OHD --> HONEY
LADP --> LSUP
LADP --> PLANE
LADP --> TREE
LADP --> HONEY
SAMPLE --> LADP
```

## Core Components
- ISupport: Abstract interface for per-layer support generators. Implementations receive current and previous layer polygons and return support polygons for that layer. A default `GenerateAll` iterates over all layers.
- SupportConfig: Shared configuration including overhang angle threshold, layer height, gap, diameter, density, pattern selection, tree-specific parameters, and honeycomb cell size.
- OverhangDetector: Computes overhang regions by comparing current and previous layers, filtering by bridge distance derived from the angle threshold.
- FdmPlaneSupport, FdmTreeSupport, FdmHoneycombSupport: Built-in FDM strategies that detect overhangs, apply gaps, and generate cross-sections using offsetting, branching grids, or hexagonal cells.
- LuaSupport: Executes user-provided Lua code to compute support polygons, exposing polygon operations and a Support module for built-in generators.
- LuaAdapter: Registers the Support module in Lua, providing constructors for each generator type, helper functions like `generate` and `detect_overhang`, and default config creation.

Key responsibilities:
- Overhang detection drives where supports are needed.
- Strategy classes define how supports look at each layer.
- Configuration controls spacing, density, and pattern behavior.
- Lua integration enables fully custom generation while reusing built-in helpers.

## Architecture Overview
The support generation pipeline operates per slice layer:

```mermaid
sequenceDiagram
participant Slicer as "Slicer Layer Loop"
participant Gen as "ISupport : : Generate"
participant OD as "OverhangDetector"
participant Strat as "Strategy (Plane/Tree/Honeycomb)"
participant Lua as "LuaSupport"
participant API as "LuaAdapter.Support"
Slicer->>Gen : Generate(current_layer, prev_layer, layer_height, config)
alt Built-in strategy
Gen->>OD : Detect(current_layer, prev_layer, layer_height, angle_threshold)
OD-->>Gen : overhang_polygons
Gen->>Strat : Apply gap + pattern generation
Strat-->>Gen : support_polygons
else Custom Lua script
Gen->>Lua : Execute script with globals
Lua->>API : Call Support.generate or Support.detect_overhang
API-->>Lua : Polygons result
Lua-->>Gen : support_polygons
end
Gen-->>Slicer : support_polygons
```

## Detailed Component Analysis

### Overhang Detection
Overhang detection compares the current layer with the previous layer:
- If there is no previous layer, the entire current layer is considered an overhang.
- Otherwise, it computes the difference between current and previous layers.
- The difference is eroded by a maximum bridge distance derived from the angle threshold and layer height.
- The resulting polygons represent areas requiring support.

```mermaid
flowchart TD
Start(["Detect(current_layer, prev_layer, layer_height, angle)"]) --> CheckPrev{"prev_layer empty?"}
CheckPrev --> |Yes| ReturnCurrent["Return current_layer"]
CheckPrev --> |No| Diff["Compute difference(current - prev)"]
Diff --> EmptyDiff{"Difference empty?"}
EmptyDiff --> |Yes| ReturnEmpty["Return {}"]
EmptyDiff --> |No| Bridge["Compute max_bridge = layer_height / tan(angle)"]
Bridge --> FilterAngle{"angle <= 0 or >= 90?"}
FilterAngle --> |<= 0| UseFull["Use full difference"]
FilterAngle --> |>= 90| UseFull
FilterAngle --> |Else| Erode["Erode difference by max_bridge"]
UseFull --> Result["Return filtered difference"]
Erode --> ErodedEmpty{"Eroded empty?"}
ErodedEmpty --> |Yes| ReturnEmpty
ErodedEmpty --> |No| Result
ReturnCurrent --> End(["End"])
ReturnEmpty --> End
Result --> End
```

### FDM Plane Support
Plane support generates simple column-like supports:
- Detect overhang regions.
- Apply a gap to separate support from the model.
- Inflate the gapped region by half the support diameter to create circular columns.
- Return the unioned column cross-sections.

```mermaid
flowchart TD
PStart(["FdmPlaneSupport.Generate"]) --> OD["Detect overhang"]
OD --> Gap["Apply support_gap via negative offset"]
Gap --> Inflate["Inflate by support_diameter/2"]
Inflate --> PEnd(["Return column polygons"])
```

### FDM Tree Support
Tree support places branch tips within overhang regions:
- Detect overhang regions and apply gap.
- Sample candidate points on a grid spaced by approximately 1.5 times the support diameter.
- For each point inside the overhang, place a circle with radius equal to half the support diameter.
- Union overlapping circles to form connected branch tips.
- Branch expansion across layers is handled by higher-level logic; this step produces per-layer cross-sections.

```mermaid
flowchart TD
TStart(["FdmTreeSupport.Generate"]) --> OD["Detect overhang"]
OD --> Gap["Apply support_gap"]
Gap --> Grid["Sample grid points inside overhang"]
Grid --> Circles["Place circles at valid points"]
Circles --> Union["Union overlapping circles"]
Union --> TEnd(["Return branch tip polygons"])
```

### FDM Honeycomb Support
Honeycomb support fills overhang regions with hexagonal cells:
- Detect overhang regions and apply gap.
- Generate flat-top hexagons based on configured cell size.
- Intersect the hexagon grid with the overhang region to produce lightweight but rigid support structures.

```mermaid
flowchart TD
HStart(["FdmHoneycombSupport.Generate"]) --> OD["Detect overhang"]
OD --> Gap["Apply support_gap"]
Gap --> HexGrid["Generate hexagonal grid"]
HexGrid --> Intersect["Intersect grid with overhang"]
Intersect --> HEnd(["Return honeycomb polygons"])
```

### Lua Support Generator
LuaSupport allows users to replace built-in algorithms with custom logic:
- Creates a fresh Lua state per call.
- Registers polygon operations and the Support module.
- Exposes global variables: `current_layer`, `prev_layer`, `layer_height`, and `config`.
- Loads either inline script text or a file path.
- Optionally calls a named function (default: `generate_support`).
- Reads the returned table or a global `support_polys` as the result.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant LS as "LuaSupport"
participant L as "Lua State"
participant MOD as "Support Module"
Caller->>LS : Generate(current_layer, prev_layer, layer_height, config)
LS->>L : Create state + open libs
LS->>L : Register polygon ops + Support module
LS->>L : Set globals (layers, height, config)
LS->>L : Load script (inline or file)
LS->>L : pcall(script chunk)
LS->>L : Optional call funcName()
LS->>L : Read result table or support_polys
L-->>LS : PolygonsD
LS-->>Caller : PolygonsD
```

### Lua Adapter and Support Module
LuaAdapter registers the `Support` module in Lua:
- Constructors: `new_plane`, `new_tree`, `new_honeycomb`, `new_sla`, `new_lua`, `new_lua_file`.
- Helpers: `generate(support_obj, current_layer, prev_layer, layer_height, config_table)` and `detect_overhang(current_layer, prev_layer, layer_height, angle_deg)`.
- Utility: `default_config()` returns a table with default values.

```mermaid
classDiagram
class LuaSupportWrapper {
+type : SupportType
+impl : ISupport
}
class SupportModule {
+new_plane()
+new_tree()
+new_honeycomb()
+new_sla()
+new_lua(script, funcName?)
+new_lua_file(path, funcName)
+generate(obj, current, prev, height, cfg)
+detect_overhang(current, prev, height, angle)
+default_config()
}
LuaSupportWrapper --> ISupport : "holds"
SupportModule --> LuaSupportWrapper : "creates"
```

### Example Script: my_support.lua
The sample script demonstrates:
- Using built-in overhang detection.
- Selecting a generator based on `config.support_pattern`.
- Building a configuration table and calling `Support.generate`.
- Optionally refining support polygons with polygon operations.

```mermaid
flowchart TD
SStart(["my_support.lua"]) --> FirstLayer{"First layer?"}
FirstLayer --> |Yes| ReturnEmpty["Return {}"]
FirstLayer --> |No| Detect["Support.detect_overhang(...)"]
Detect --> HasOverhang{"Any overhang?"}
HasOverhang --> |No| ReturnEmpty
HasOverhang --> |Yes| ChoosePattern["Choose generator by support_pattern"]
ChoosePattern --> BuildCfg["Build support_cfg"]
BuildCfg --> CallGen["Support.generate(generator, ...)"]
CallGen --> Refine["Optional offset refinement"]
Refine --> SEnd(["Return refined polygons"])
```

## Dependency Analysis
The following diagram shows key dependencies among core components:

```mermaid
graph LR
IS["ISupport.hpp"] --> FPL["FdmPlaneSupport"]
IS --> FTREE["FdmTreeSupport"]
IS --> FHNY["FdmHoneycombSupport"]
IS --> LSUP["LuaSupport.hpp/.cpp"]
CFG["SupportConfig.hpp"] --> FPL
CFG --> FTREE
CFG --> FHNY
CFG --> LSUP
OHD["OverhangDetector.hpp/.cpp"] --> FPL
OHD --> FTREE
OHD --> FHNY
LADP["LuaAdapter.hpp/.cpp"] --> LSUP
LADP --> FPL
LADP --> FTREE
LADP --> FHNY
```

## Performance Considerations
- Overhang detection uses geometric difference and erosion; large models benefit from reasonable angle thresholds to avoid excessive erosion or overly broad overhang regions.
- Tree support grid sampling scales with bounding box area and spacing; increasing spacing reduces computation and output complexity.
- Honeycomb generation creates many hexagons; larger cell sizes reduce polygon count and intersection cost.
- Gap inflation/erosion operations are computationally intensive; tune `support_gap` to balance printability and performance.
- Density (`support_density`) influences downstream infill and path generation; higher densities increase material and time.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- No supports generated:
  - Verify overhang angle threshold and layer height; too high an angle may eliminate overhangs.
  - Ensure previous layer data is provided correctly; first layer has no previous layer.
- Supports too sparse or weak:
  - Increase `support_density` or decrease `support_diameter` to add more contact points.
  - Switch to tree or honeycomb patterns for better coverage.
- Supports touching the model:
  - Increase `support_gap`; ensure gap is positive and appropriate for your printer tolerances.
- Lua script errors:
  - Check syntax and runtime errors thrown by Lua; inspect error messages from `LuaSupport`.
  - Confirm that the script returns a table of polygons or sets `support_polys`.
  - Validate that `Support.generate` arguments match expected types and order.

## Conclusion
The FDM support system combines robust overhang detection with flexible per-layer strategies and a powerful Lua scripting interface. Users can select built-in plane, tree, or honeycomb supports or implement custom patterns through Lua. Configuration fields such as gap, diameter, density, and pattern provide fine-grained control over support strength, printability, and material usage. By understanding the pipeline and APIs documented here, you can design supports that balance structural integrity with efficient printing.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary

- ISupport
  - Purpose: Abstract interface for per-layer support generation.
  - Key methods:
    - `Generate(current_layer, prev_layer, layer_height, config)`
    - `GenerateAll(layers, config)`

- SupportConfig
  - Fields:
    - `overhang_angle_threshold`
    - `layer_height`
    - `support_gap`
    - `support_diameter`
    - `support_density`
    - `support_pattern`
    - `tree_branch_angle`
    - `tree_max_branch_radius`
    - `honeycomb_cell_size`

- OverhangDetector
  - Methods:
    - `Detect(current_layer, prev_layer, layer_height, angle_threshold_deg)`
    - `Detect(current_layer, prev_layer, config)`
    - `MaxBridgeDistance(layer_height, angle_deg)`

- FdmPlaneSupport, FdmTreeSupport, FdmHoneycombSupport
  - All implement `Generate(...)` returning per-layer support polygons.

- LuaSupport
  - Constructors:
    - Inline script
    - Inline script with function name
    - File path with function name
  - Method:
    - `Generate(current_layer, prev_layer, layer_height, config)`

- LuaAdapter.Support Module
  - Constructors:
    - `new_plane()`
    - `new_tree()`
    - `new_honeycomb()`
    - `new_sla()`
    - `new_lua(script [, funcName])`
    - `new_lua_file(path, funcName)`
  - Helpers:
    - `generate(support_obj, current_layer, prev_layer, layer_height, config_table)`
    - `detect_overhang(current_layer, prev_layer, layer_height, angle_deg)`
    - `default_config()`