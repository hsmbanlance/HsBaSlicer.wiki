# Algorithm Extension Patterns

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
This document explains how to extend HsBaSlicer algorithms through Lua scripting, with a focus on:
- Custom fill patterns using the `PolygonOperations` and `PolygonFill` libraries.
- Boolean operations, offset calculations, and geometric transformations.
- Support generation algorithms, including overhang detection, tree support creation, and honeycomb pattern generation.
- The `generate_fill()` and `generate_support()` hook interfaces, parameter passing conventions, and return value expectations.
- Practical examples for custom infill patterns, advanced supports, and specialized export formats.
- Performance optimization techniques for computationally intensive Lua algorithms and integration with the built-in path optimization system.

HsBaSlicer is a modular, cross-platform C++ framework for 3D-printing slicers that exposes both C++ APIs and Lua scripting hooks for algorithm extension.

## Project Structure
The relevant parts of the repository for algorithm extension are:
- `2D/`: polygon data types, Lua adapter for polygons, and polygon fill engine.
- `LibHsBaSlicer/Fill/`: public C++ API wrapping the 2D fill engine and exposing Lua-based custom fills.
- `support/`: support generation abstractions, Lua support generator, and Lua bindings for support algorithms.
- `ModuleHsBaSlicer/hsba_slicer.cppm`: pipeline glue that selects Lua or built-in algorithms.
- `samples/FDM/scripts/`: example Lua scripts for custom infill and custom support.
- `tests/PolygonFill/`: tests demonstrating Lua fill function registration and usage.

```mermaid
graph TB
A["2D/LuaAdapter<br/>Polygon <-> Lua conversion"] --> B["2D/PolygonFill<br/>Offset / Line / Zigzag / Composite / Hybrid"]
B --> C["LibHsBaSlicer/Fill/polygon_fill<br/>C++ API + PathOptimize integration"]
D["support/LuaSupport<br/>Lua-based support generator"] --> E["support/LuaAdapter<br/>Support module bindings"]
F["ModuleHsBaSlicer/hsba_slicer.cppm<br/>Pipeline selection"] --> C
F --> D
G["samples/FDM/scripts/*.lua<br/>User extensions"] --> C
G --> D
```

## Core Components
This section documents the core components used by Lua algorithm extensions.

### Polygon Data and Lua Conversion
- `PushPolygonDToLua`, `PushPolygonsDToLua`, `PushPolygonToLua`, `PushPolygonsToLua` convert C++ polygons into Lua tables.
- `LuaTableToPolygonD`, `LuaTableToPolygonsD`, `LuaTableToPolygon`, `LuaTableToPolygons` parse Lua tables back into C++ polygons.
- `RegisterLuaPolygonOperations` registers the global `PolygonOperations` table in Lua.

These functions define the contract between C++ geometry and Lua script data structures:
- Points are represented as `{x=..., y=...}`.
- Polygons are arrays of point arrays.
- Multiple polygons are arrays of polygon arrays.

### Polygon Operations Library
The `PolygonOperations` library provides:
- Boolean operations: `booleanOperation(a, b, op)`, `union`, `intersection`, `difference`, `xor`.
- Offset operation: `offsetOperation(polys, delta)`.
- Hull operations: `convexHullOperation`, `concaveHullOperation`.
- Area computation: `area(poly)`.
- Geometry construction: `makeRectangle`, `makeCircle`, `makeEllipse`, `makeRegularPolygon`.
- Text-to-polygons: `textToPolygons`.

These functions operate on double-precision polygons where appropriate and integer polygons where required by downstream algorithms.

### Polygon Fill Library
The `PolygonFill` library exposes fill algorithms to Lua:
- `offsetFill`
- `lineFill`
- `simpleZigzagFill`
- `zigzagFill`
- `compositeOffsetFill`
- `hybridFill`
- `offsetOnly`

It also exposes:
- `LuaCustomFill` and `LuaCustomFillString` for loading user scripts.
- `RegisterLuaPolygonFillFunctions` to register the `PolygonFill` table.

### LibHsBaSlicer Fill API
The public C++ API wraps the 2D fill engine:
- `FillPolygon`
- `FillWithBorder`
- `LuaCustomFillByFile`

`LuaCustomFillByFile` composes external 2D functions and path optimization functions into the Lua environment before calling the user’s fill script.

### Support Generation Abstraction
The support subsystem defines:
- `ISupport` interface implemented by concrete generators.
- `LuaSupport`, a Lua-script-based replacement for built-in support algorithms.
- `SupportConfig`, passed to Lua as a table containing fields such as `overhang_angle_threshold`, `layer_height`, `support_gap`, `support_diameter`, `support_density`, `support_pattern`, `tree_branch_angle`, `tree_max_branch_radius`, and `honeycomb_cell_size`.

### Support Module Bindings
The `Support` Lua module exposes:
- Generators: `new_plane`, `new_tree`, `new_honeycomb`, `new_sla`, `new_lua`, `new_lua_file`.
- Execution: `generate(support_obj, current_layer, prev_layer, layer_height, config_table)`.
- Utilities: `detect_overhang(current_layer, prev_layer, layer_height, angle)`, `default_config()`.

## Architecture Overview
The extension architecture separates concerns across layers:
- Lua scripts implement algorithm logic.
- `PolygonOperations` and `PolygonFill` provide geometry primitives and fill algorithms.
- `LuaSupport` and `Support` bindings provide support-generation primitives.
- Pipeline glue selects Lua or built-in implementations.
- Path optimization is injected into the Lua environment for fill scripts.

```mermaid
sequenceDiagram
participant User as "User Script"
participant FillAPI as "LibHsBaSlicer/Fill"
participant FillEngine as "2D/PolygonFill"
participant Ops as "2D/LuaAdapter<br/>PolygonOperations"
participant Opt as "PathOptimize"
User->>FillAPI : "LuaCustomFillByFile(script, functionName)"
FillAPI->>FillEngine : "LuaCustomFill(poly, script, funcName, reg)"
FillEngine->>Ops : "Register Lua polygon operations"
FillEngine->>Opt : "Register path optimize functions"
FillEngine->>User : "Call generate_fill(polygons)"
User-->>FillEngine : "Return fill polygons"
FillEngine-->>FillAPI : "Return result"
```

## Detailed Component Analysis

### Custom Infill Hooks: `generate_fill()`
The `generate_fill()` hook is the standard entry point for custom infill scripts.

#### Hook Contract
- **Input**: `current_layer`, a table of polygons representing the current layer after wall regions have been removed.
- **Output**: A table of polygons representing the generated fill paths.
- **Environment**:
  - `PolygonOperations` for boolean operations, offsets, hulls, area, and geometry construction.
  - `PolygonFill` for built-in fill algorithms.
  - Optional `PathOptimize` functions when invoked through `LibHsBaSlicer::LuaCustomFillByFile`.

#### Parameter Passing Conventions
- Polygons use `{ {x=.., y=..}, ... }` per polygon.
- Multiple polygons use an array of polygon arrays.
- Numeric parameters are doubles; join types are strings such as `"Square"`, `"Bevel"`, `"Round"`, `"Miter"`.

#### Return Value Expectations
- Return an empty table if no fill is needed.
- Return a non-empty table of closed polygons otherwise.
- Returning a non-table or failing to define the expected function raises errors in the C++ glue layer.

```mermaid
flowchart TD
Start(["Start generate_fill"]) --> CheckEmpty{"Is current_layer empty?"}
CheckEmpty --> |Yes| ReturnEmpty["Return {}"]
CheckEmpty --> |No| BuildPattern["Build fill pattern<br/>using PolygonOperations / PolygonFill"]
BuildPattern --> ValidateResult{"Result is a table?"}
ValidateResult --> |No| RaiseError["Raise Lua error"]
ValidateResult --> |Yes| ReturnResult["Return polygon table"]
```

### Built-in Fill Algorithms via `PolygonFill`
The `PolygonFill` library provides reusable building blocks for custom patterns:
- `offsetFill`: generates concentric offset contours.
- `lineFill`: generates parallel line segments.
- `simpleZigzagFill`: connects scanline segments into zigzag polylines.
- `zigzagFill`: advanced zigzag with improved corner handling.
- `compositeOffsetFill`: combines border offsets with interior fill.
- `hybridFill`: applies offsets first, then fills the innermost offset region.
- `offsetOnly`: returns offset rings and optionally inner/outer boundary polygons.

These functions accept spacing, angles, line thickness, and join type parameters, returning double-precision polygons suitable for further processing.

### Boolean Operations, Offsets, and Geometric Transformations via `PolygonOperations`
`PolygonOperations` exposes:
- Boolean operations for combining polygons.
- Offset operations for expanding or shrinking polygons.
- Convex and concave hull computations.
- Area calculation.
- Rectangle, circle, ellipse, regular polygon construction.
- Text-to-polygon conversion.

These primitives enable spiral, concentric, grid variants, and other custom infill strategies.

### Custom Support Hooks: `generate_support()`
The `generate_support()` hook replaces the built-in support generation algorithm.

#### Hook Contract
- **Input globals**:
  - `current_layer`: current layer polygons.
  - `prev_layer`: previous layer polygons.
  - `layer_height`: layer height in millimeters.
  - `config`: support configuration table.
- **Output**: A table of support polygons for the current layer.
- **Environment**:
  - `PolygonOperations` for geometry manipulation.
  - `Support` module for built-in support generators and utilities.

#### Supported Support Generators
- Plane support: `Support.new_plane()`.
- Tree support: `Support.new_tree()`.
- Honeycomb support: `Support.new_honeycomb()`.
- SLA sacrificial support: `Support.new_sla()`.
- Custom Lua support: `Support.new_lua(script)` or `Support.new_lua_file(path, funcName)`.

#### Overhang Detection
Use `Support.detect_overhang(current_layer, prev_layer, layer_height, angle)` to identify regions requiring support.

#### Configuration Fields
Common fields include:
- `overhang_angle_threshold`
- `layer_height`
- `support_gap`
- `support_diameter`
- `support_density`
- `support_pattern`
- `tree_branch_angle`
- `tree_max_branch_radius`
- `honeycomb_cell_size`

```mermaid
sequenceDiagram
participant Pipeline as "FdmPipeline"
participant LuaSupport as "LuaSupport"
participant Env as "Lua Environment"
participant Script as "generate_support()"
participant SupportMod as "Support module"
Pipeline->>LuaSupport : "Generate(current_layer, prev_layer, layer_height, config)"
LuaSupport->>Env : "Setup globals and modules"
LuaSupport->>Script : "Execute script and call generate_support()"
Script->>SupportMod : "detect_overhang(...) or new_*(...)"
SupportMod-->>Script : "Overhang regions or support objects"
Script-->>LuaSupport : "Return support polygons"
LuaSupport-->>Pipeline : "Return result"
```

### Practical Examples

#### Custom Infill Pattern Example
The sample `my_infill.lua` demonstrates:
- Reading `current_layer`.
- Computing bounding box and extent.
- Generating parallel lines at a given angle.
- Intersecting generated lines with the current layer using `PolygonOperations.intersection`.
- Returning the resulting polygons.

This pattern can be adapted to:
- Spiral infill by varying angle or radius per line.
- Concentric infill by generating nested offset polygons.
- Grid variants by combining orthogonal line sets and intersecting with the contour.

#### Advanced Support Pattern Example
The sample `my_support.lua` demonstrates:
- Skipping support for the first layer.
- Detecting overhang regions using `Support.detect_overhang`.
- Selecting a generator based on `config.support_pattern`.
- Creating plane, tree, or honeycomb support via `Support.new_*`.
- Calling `Support.generate` with a configured support object.
- Optionally refining support polygons using `PolygonOperations.offsetOperation`.

This pattern can be extended to:
- Combine multiple support types per layer.
- Use adaptive density based on overhang area.
- Generate specialized export formats by post-processing returned polygons.

### Pipeline Integration
The pipeline selects Lua or built-in algorithms based on configuration:
- For infill, `FdmPipeline::fill` checks `cfg_.infill_lua_script` and calls Lua custom fill if present.
- For support, `FdmPipeline::generateSupports` checks `cfg_.support_lua_script` and calls Lua custom support if present.
- The module-level helpers `luaCustomFill`, `luaCustomFloor`, and `luaCustomSupport` expose these behaviors.

```mermaid
flowchart TD
A["FdmPipeline::fill"] --> B{"cfg_.infill_lua_script set?"}
B --> |Yes| C["LuaCustomFillByFile"]
B --> |No| D["Built-in fill modes"]
E["FdmPipeline::generateSupports"] --> F{"cfg_.support_lua_script set?"}
F --> |Yes| G["GenerateAllLuaSupport"]
F --> |No| H["GenerateAllFdmSupport"]
```

## Dependency Analysis
The following diagram shows key dependencies among extension-related components.

```mermaid
graph LR
LA["2D/LuaAdapter.cpp<br/>PolygonOperations"] --> PF["2D/PolygonFill.cpp<br/>PolygonFill"]
PF --> LPA["LibHsBaSlicer/Fill/polygon_fill.cpp<br/>LuaCustomFillByFile"]
LS["support/LuaSupport.cpp<br/>LuaSupport"] --> SA["support/LuaAdapter.cpp<br/>Support module"]
MP["ModuleHsBaSlicer/hsba_slicer.cppm<br/>Pipeline"] --> LPA
MP --> LS
```

## Performance Considerations
When implementing computationally intensive Lua algorithms:
- Prefer built-in `PolygonFill` functions for common patterns like offset, line, and zigzag fills.
- Use `PolygonOperations.booleanOperation` and `offsetOperation` instead of manual polygon intersection loops where possible.
- Minimize repeated conversions between Lua tables and C++ polygons by batching operations.
- Leverage `PathOptimize` functions exposed through `LibHsBaSlicer::LuaCustomFillByFile` to reduce path length and improve print quality.
- Avoid excessive recursion or deeply nested Lua loops; precompute constants outside tight loops.
- Use small, focused helper functions and reuse computed geometry rather than recomputing it per layer.
- For large models, consider simplifying polygons before expensive boolean operations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and their causes:

- **Lua load or runtime errors**: Occur when the script fails to compile or execute. The `LuaSupport` wrapper throws a runtime error with the Lua error message.
- **Function name mismatch**: If the specified function does not exist, the wrapper treats the main chunk result as the output.
- **Invalid return type**: If the script returns a non-table, the result is treated as empty or raises an error depending on the glue layer.
- **Missing `PolygonOperations` or `PolygonFill`**: Ensure the correct registration functions are called during Lua state setup.
- **Unsupported boolean operation string**: `booleanOperation` validates the operation string and raises an error for unknown values.

Recommended debugging steps:
- Verify the script loads successfully before calling the target function.
- Print or log intermediate polygon counts to detect early failures.
- Test simple `PolygonOperations` calls independently.
- Confirm that `generate_fill` or `generate_support` returns a table of polygons.

## Conclusion
HsBaSlicer’s Lua extension system provides a clear separation between algorithm logic and core geometry engines. By using `PolygonOperations` and `PolygonFill`, developers can implement custom infill patterns efficiently. The `LuaSupport` and `Support` modules enable advanced support generation, including overhang detection, tree supports, and honeycomb patterns. The `generate_fill()` and `generate_support()` hooks define stable contracts for input, environment, and output, while pipeline glue integrates Lua algorithms seamlessly with built-in C++ implementations. Performance-sensitive scripts should leverage built-in geometry functions and the path optimization system to achieve production-quality results.

[No sources needed since this section summarizes without analyzing specific files]