# Built-in Stage Hooks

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
This document explains the built-in stage hooks that HsBaSlicer exposes for customization. It focuses on:
- FDM fill hook `generate_fill`
- FDM support hook `generate_support`
- SLA floor hook `generate_floor`
- Export hooks for SLS, SLM, LOM, TDP, SLA, and WAAM

For each hook, it describes the expected input and output types, available context variables, integration with HsBa utility libraries, and complete working example references from the repository samples.

## Project Structure
The built-in stage hooks are defined through Lua type annotations and implemented by C++ glue code that loads user scripts, injects context, calls the entry function, and converts results back to C++ data structures.

```mermaid
graph TB
A["Pipeline Config<br/>C++ struct"] --> B["FDM Fill Hook<br/>generate_fill(polys)"]
A --> C["FDM Support Hook<br/>generate_support()"]
A --> D["SLA Floor Hook<br/>generate_floor(bottom_layer, config)"]
A --> E["Export Hooks<br/>export_sls / export_slm / export_lom / export_tdp / export_sla / export_waam"]
B --> F["PolygonFill + PathOptimize"]
C --> G["Support module + Overhang detection"]
D --> H["FloorConfig + PolygonFill"]
E --> I["Zipper / Bit7zZipper / Cipher / Database Adapters"]
```

## Core Components
HsBaSlicer provides four major built-in hook categories:

| Hook | Technology | Entry Function | Input Context | Output Expectation |
|---|---|---|---|---|
| FDM Fill | FDM | `generate_fill(polys)` | `polys`: Polygons (current layer after wall-perimeter subtraction) | Polygons (fill paths) |
| FDM Support | FDM / SLA | `generate_support()` | `current_layer`, `prev_layer`, `layer_height`, `config` | Polygons (support cross-section) |
| SLA Floor | SLA | `generate_floor(bottom_layer, config)` | `bottom_layer`: Polygons; `config`: FloorConfig | Polygons (raft/bottom) |
| Export | SLS / SLM / LOM / TDP / SLA / WAAM | `export_sls()` / `export_slm()` / `export_lom()` / `export_tdp()` / `export_sla()` / `export_waam()` | `config`, `images`, `output_path`, plus WAAM-specific globals | Table `{ success, export_path }` or string (WAAM) |

Key configuration and type definitions:
- FDM pipeline uses `infill_lua_script` and `infill_lua_func` to invoke a custom fill script.
- FDM support can be replaced by a Lua script via `support_lua_script` and `support_lua_func`.
- SLA floor supports a custom Lua function `generate_floor` with `SlaFloorConfig`.
- Export pipelines use `export_lua_script` and `export_lua_func`, with per-technology conventions.

## Architecture Overview
The lifecycle of each built-in hook is similar:
1. The pipeline reads its configuration (C++ struct).
2. The glue code creates a Lua state and registers stage-specific libraries.
3. The glue code injects stage-specific globals or arguments.
4. The glue code calls the user-defined entry function.
5. The glue code parses the return value into C++ types.

```mermaid
sequenceDiagram
participant Pipe as "Pipeline"
participant Glue as "C++ Glue"
participant Lua as "Lua VM"
participant User as "User Script"
Pipe->>Glue : "Load config and select hook"
Glue->>Lua : "Create state + register libs"
Glue->>Lua : "Inject globals/arguments"
Glue->>Lua : "Call entry function"
Lua->>User : "Execute generate_* / export_*"
User-->>Lua : "Return result"
Lua-->>Glue : "Parsed Polygons / Table / String"
Glue-->>Pipe : "Use result in pipeline"
```

## Detailed Component Analysis

### FDM Fill Hook: `generate_fill`
Purpose:
- Replace the built-in infill algorithm with a user-defined pattern.
- Operate on polygons already excluding wall-perimeter regions.

Input:
- `polys`: Polygons representing the current layer’s interior after walls have been subtracted.

Output:
- Polygons representing the generated fill paths.

Available utilities:
- `PolygonOperations` for boolean operations, offsets, hulls, primitives, area.
- `PolygonFill` for offset, line, zigzag, composite, hybrid fills.
- `PathOptimize` for path ordering optimization.

Typical usage patterns:
- Compute bounding box or center of the layer.
- Generate parallel lines or geometric shapes.
- Intersect generated geometry with the layer polygon.
- Optionally optimize regions before path output.

Working example reference:
- `my_infill.lua`

```mermaid
flowchart TD
Start(["Start generate_fill"]) --> CheckEmpty{"Is polys empty?"}
CheckEmpty --> |Yes| ReturnEmpty["Return {}"]
CheckEmpty --> |No| ComputeBounds["Compute bounds or center"]
ComputeBounds --> GenerateLines["Generate fill lines or shapes"]
GenerateLines --> Intersect["Intersect with polys"]
Intersect --> Optimize["Optional PathOptimize"]
Optimize --> ReturnResult["Return Polygons"]
```

### FDM Support Hook: `generate_support`
Purpose:
- Replace the built-in support generation with a user-defined algorithm.
- Access current and previous layers, layer height, and support configuration.

Context globals:
- `current_layer`: Polygons for the current layer.
- `prev_layer`: Polygons for the previous layer (empty for first layer).
- `layer_height`: Layer height in millimeters.
- `config`: Support configuration table including overhang angle, gap, diameter, density, pattern, tree parameters, honeycomb cell size.

Output:
- Polygons representing support cross-sections for the current layer.

Available utilities:
- `PolygonOperations` for geometry manipulation.
- `Support` module for plane/tree/honeycomb/SLA generators and overhang detection.

Working example reference:
- `my_support.lua`

```mermaid
flowchart TD
Start(["Start generate_support"]) --> FirstLayer{"Is prev_layer empty?"}
FirstLayer --> |Yes| ReturnEmpty["Return {}"]
FirstLayer --> |No| DetectOverhang["Detect overhang regions"]
DetectOverhang --> HasOverhang{"Any overhang?"}
HasOverhang --> |No| ReturnEmpty
HasOverhang --> |Yes| SelectGenerator["Select generator by config.support_pattern"]
SelectGenerator --> BuildCfg["Build SupportConfig"]
BuildCfg --> Generate["Support.generate(...)"]
Generate --> OptionalRefine["Optional polygon refinement"]
OptionalRefine --> ReturnResult["Return Polygons"]
```

### SLA Floor Hook: `generate_floor`
Purpose:
- Replace the built-in raft/bottom layer generation with a user-defined algorithm.

Input:
- `bottom_layer`: Polygons representing the bottom layer contours.
- `config`: FloorConfig with fields such as `raft_offset`, `border_width`, `fill_spacing`, `fill_angle_deg`, `border_count`, `use_convex_hull`, `concave_hull_points`.

Output:
- Polygons representing the floor/raft structure.

Available utilities:
- `PolygonOperations` for boolean operations, offsets, hulls, area.
- `PolygonFill` for zigzag, line, and offset fills.

Working example reference:
- `my_sla_floor.lua`

```mermaid
flowchart TD
Start(["Start generate_floor"]) --> Footprint["Compute footprint<br/>optional convex/concave hull"]
Footprint --> RaftOuter["Offset outward for raft boundary"]
RaftOuter --> BorderInner["Offset inward for border region"]
BorderInner --> Border["Border = outer - inner"]
BorderInner --> FillRegion["Compute fill region inside border"]
FillRegion --> Fill["Zigzag/line fill"]
Fill --> Merge["Union(border, fill)"]
Merge --> ReturnResult["Return Polygons"]
```

### Export Hooks: `export_sls`, `export_slm`, `export_lom`, `export_tdp`, `export_sla`, `export_waam`
Common environment for SLS/SLM/LOM/TDP/SLA export:
- `config`: Table with `path` and `configStr` (JSON content).
- `images`: Array of tables with `path` and `data` (per-layer polygon JSON).
- `output_path`: Output file path provided by C++.
- Libraries: `Zipper`, optional `Bit7zZipper`, `Cipher`, database adapters (`SQLiteAdapter`, `MySQLAdapter`, `PostgreSQLAdapter`), `ParamStore`.

Return value convention:
- Return a table `{ success = true/false, export_path = "..." }`.
- Do not return a string; doing so may overwrite the zip file.

WAAM robot path hook:
- Environment globals: `header`, `startProgramFunc`, `endProgramFunc`, `points`.
- Return value: a string containing the full robot program text.

Working examples:
- SLS: `my_sls_export.lua`
- SLM: `my_slm_export.lua`
- LOM: `my_lom_export.lua`
- TDP: `my_tdp_export.lua`
- SLA: Uses the same export environment as SLS; see `hsba_pipeline.d.lua:582-591`
- WAAM: `my_waam_path.lua`

```mermaid
flowchart TD
Start(["Start export_*"]) --> ReadConfig["Read config.path and config.configStr"]
ReadConfig --> IterateImages["Iterate images array"]
IterateImages --> AddToZip["Add files to Zipper"]
AddToZip --> SaveZip["Save zip to output_path"]
SaveZip --> OptionalDB["Optional database registration"]
OptionalDB --> ReturnTable["Return { success, export_path }"]
```

## Dependency Analysis
The built-in hooks depend on shared Lua libraries and C++ glue modules:

```mermaid
graph LR
Types["Type Definitions<br/>hsba_pipeline.d.lua"] --> FillHook["FDM Fill Hook"]
Types --> SupportHook["FDM Support Hook"]
Types --> FloorHook["SLA Floor Hook"]
Types --> ExportHooks["Export Hooks"]
FillHook --> PolyFill["PolygonFill + PathOptimize"]
SupportHook --> SupportLib["Support Module"]
FloorHook --> FloorLib["FloorConfig + PolygonFill"]
ExportHooks --> ZipLib["Zipper / Bit7zZipper"]
ExportHooks --> DBLib["Database Adapters"]
```

## Performance Considerations
- FDM fill scripts should avoid excessive nested loops over large polygon vertex sets; prefer using `PolygonOperations` and `PolygonFill` where possible.
- Support generation scripts should short-circuit early when no overhang exists to reduce unnecessary computation.
- Export scripts should batch file writes and avoid repeated heavy operations inside tight loops.
- For SLA package export, rendering is parallelized across layers; ensure custom Lua export functions do not perform blocking I/O inside per-layer callbacks.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:

- Returning wrong type from export hook:
  - Symptom: Zip file overwritten or empty.
  - Cause: Returning a string instead of a table.
  - Resolution: Return `{ success = true/false, export_path = "..." }`.

- Missing Lua function name:
  - Symptom: Runtime error indicating function not found.
  - Cause: Entry function name mismatch or missing definition.
  - Resolution: Ensure the script defines the expected function (`generate_fill`, `generate_support`, `generate_floor`, `export_*`).

- Invalid polygon format:
  - Symptom: Errors parsing Lua table to polygons.
  - Cause: Incorrect point structure or empty polygons.
  - Resolution: Use `{ x, y }` points and ensure non-empty polygons.

- Configuration field missing:
  - Symptom: Default values used unexpectedly.
  - Cause: Not reading optional fields from `config`.
  - Resolution: Provide defaults in Lua when fields are absent.

## Conclusion
HsBaSlicer’s built-in stage hooks provide powerful extension points for FDM fill, FDM support, SLA floor, and technology-specific exports. By understanding the expected inputs, outputs, and available utilities, developers can implement robust custom behaviors while integrating seamlessly with the pipeline. The sample scripts demonstrate typical usage patterns and best practices for reliable integration.

[No sources needed since this section summarizes without analyzing specific files]