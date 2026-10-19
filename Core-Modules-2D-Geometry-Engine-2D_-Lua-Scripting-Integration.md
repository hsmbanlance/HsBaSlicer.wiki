# Lua Scripting Integration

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
This document explains the Lua scripting integration for HsBaSlicer’s 2D geometry engine. It focuses on how C++ geometric operations are exposed to Lua through the `LuaAdapter` and related modules, enabling dynamic customization of polygon processing and fill algorithms at runtime. You will learn:

- How the binding architecture bridges C++ polygon types with Lua tables.
- The available Lua API surface under `PolygonOperations`, `PolygonFill`, and related libraries.
- How custom fill scripts integrate into the slicing pipeline.
- Best practices for performance, memory management, debugging, security, and profiling of scripted geometry operations.

## Project Structure
The Lua integration spans several layers:

- 2D geometry core: integer and double-precision polygon types, boolean/offset/hull/text operations.
- Lua adapter: stack conversion helpers and registration of `PolygonOperations`.
- Fill engine: built-in fill generators plus a Lua-driven custom fill entry point.
- Library wrapper: public C++ API that exposes Lua custom fill to consumers.
- Pipeline integration: FDM pipeline invokes Lua custom fill per layer.
- Samples and documentation: example scripts and API reference.

```mermaid
graph TB
subgraph "2D Geometry Core"
Int["IntPolygon.hpp"]
Float["FloatPolygons.hpp"]
end
subgraph "Lua Binding Layer"
Adapter["LuaAdapter.hpp / .cpp"]
FillAPI["PolygonFill.hpp / .cpp"]
end
subgraph "Library Wrapper"
LibFill["polygon_fill.hpp / .cpp"]
end
subgraph "Pipeline & Module"
FDM["fdm_pipeline.cpp"]
Module["hsba_slicer.cppm"]
end
subgraph "User Scripts"
Infill["my_infill.lua"]
Floor["my_sla_floor.lua"]
end
Int --> Adapter
Float --> Adapter
Int --> FillAPI
Float --> FillAPI
Adapter --> FillAPI
FillAPI --> LibFill
LibFill --> FDM
Module --> LibFill
Infill -.-> FillAPI
Floor -.-> FillAPI
```

## Core Components
This section summarizes the key components involved in exposing 2D geometry to Lua.

- Integer and double-precision polygon types:
  - `Point2`, `Polygon`, `Polygons` (64-bit integers).
  - `Point2D`, `PolygonD`, `PolygonsD` (double precision).
  - Conversion between them via `Integerization`/`UnIntegerization`.
- Boolean and geometric operations:
  - Union, intersection, difference, XOR.
  - Offset, area, convex/concave hull, text-to-polygons, shape constructors.
- Lua adapter:
  - Stack conversion functions to push/pop polygons as Lua tables.
  - Registration of `PolygonOperations` global table.
- Fill engine:
  - Built-in fill generators: offset, line, zigzag, composite, hybrid.
  - Lua custom fill entry points: file-based and string-based.
  - Registration of `PolygonFill` global table.
- Library wrapper:
  - Public API to invoke Lua custom fill from higher layers.
- Pipeline integration:
  - FDM pipeline calls Lua custom fill per layer when configured.

## Architecture Overview
The Lua integration follows a layered design:

- Data model: integer polygons for robust geometry; double polygons for Lua-friendly representation.
- Binding: `LuaAdapter` converts between Lua tables and C++ polygon types and registers `PolygonOperations`.
- Fill engine: `PolygonFill` provides built-in algorithms and a Lua hook to run user scripts.
- Consumer APIs: `LibHsBaSlicer` exposes `LuaCustomFillByFile`; module-level wrappers expose it to Lua consumers.
- Pipeline: FDM stage uses the library API to execute per-layer custom fills.

```mermaid
sequenceDiagram
participant Pipeline as "FDM Pipeline"
participant Lib as "LibHsBaSlicer"
participant Engine as "2D PolygonFill"
participant Adapter as "LuaAdapter"
participant Lua as "Lua VM"
participant Script as "User Script"
Pipeline->>Lib : "LuaCustomFillByFile(polygons, scriptPath, func)"
Lib->>Engine : "LuaCustomFill(poly, scriptPath, func, lua_reg)"
Engine->>Engine : "UnIntegerization(poly) -> PolygonsD"
Engine->>Lua : "Create state, open libs"
Engine->>Adapter : "RegisterLuaPolygonOperations(L)"
Engine->>Engine : "RegisterLuaPolygonFillFunctions(L)"
Engine->>Lua : "Load script file"
Engine->>Lua : "Push PolygonsD table"
Engine->>Lua : "Call function(func, PolygonsD)"
Lua-->>Script : "generate_fill(polygons)"
Script-->>Lua : "Return table of polylines"
Lua-->>Engine : "Table of {x,y} points"
Engine->>Engine : "Integerization(outpoly) -> Polygons"
Engine-->>Lib : "Polygons result"
Lib-->>Pipeline : "Polygons result"
```

## Detailed Component Analysis

### LuaAdapter: Type Conversions and Global Registration
`LuaAdapter` provides:

- Push functions:
  - `PushPolygonDToLua`, `PushPolygonsDToLua`: convert double-precision polygons to Lua tables.
  - `PushPolygonToLua`, `PushPolygonsToLua`: convert integer polygons to Lua tables, dividing coordinates by `integerization`.
- Pull functions:
  - `LuaTableToPolygonD`, `LuaTableToPolygonsD`: read Lua tables into double-precision polygons.
  - `LuaTableToPolygon`, `LuaTableToPolygons`: read Lua tables into integer polygons, multiplying coordinates by `integerization`.
- Registration:
  - `RegisterLuaPolygonOperations(L)` creates the global `PolygonOperations` table and binds boolean, offset, hull, area, construction, and text-to-polygon functions.

```mermaid
flowchart TD
Start(["C++ Polygon"]) --> Conv["Integerization/UnIntegerization"]
Conv --> Push["Push*ToLua"]
Push --> LuaTbl["Lua Table<br/>[{x=.., y=..}, ...]"]
LuaTbl --> Pull["LuaTableTo*"]
Pull --> End(["C++ Polygon"])
```

Key implementation notes:

- Error handling uses a helper that formats errors with function names and messages before raising Lua errors.
- Boolean operation dispatcher validates argument count and types, then delegates to C++ boolean operations.
- Shape constructors accept optional parameters with defaults.

### PolygonFill: Built-in Algorithms and Lua Custom Fill
`PolygonFill` exposes:

- Built-in fill generators:
  - `OffsetFill`, `LineFill`, `SimpleZigzagFill`, `ZigzagFill`.
  - `CompositeOffsetFill`, `HybridFill`, `offsetOnly`.
- Lua integration:
  - `LuaCustomFill(scriptPath, functionName, lineThickness, lua_reg)`.
  - `LuaCustomFillString(luaScript, functionName, lineThickness, lua_reg)`.
  - `RegisterLuaPolygonFillFunctions(L)` registers the `PolygonFill` global table.

```mermaid
classDiagram
class PolygonFill {
+OffsetFill(poly, spacing, join_type) Polygons
+LineFill(poly, spacing, angle_deg, lineThickness) Polygons
+SimpleZigzagFill(poly, spacing, angle_deg, lineThickness) Polygons
+ZigzagFill(poly, spacing, angle_deg, lineThickness) Polygons
+CompositeOffsetFill(...)
+HybridFill(...)
+LuaCustomFill(poly, scriptPath, functionName, lineThickness, lua_reg)
+LuaCustomFillString(poly, luaScript, functionName, lineThickness, lua_reg)
+RegisterLuaPolygonFillFunctions(L) void
}
```

Important behaviors:

- Custom fill expects a Lua function returning a table of polylines where each polyline is an array of `{x=.., y=..}` points.
- Returned polylines are converted back to integer polygons via `Integerization`.
- Errors during load/call are wrapped into runtime exceptions with descriptive messages.

### Library Wrapper and Pipeline Integration
The library wrapper exposes a convenient API for calling Lua custom fill:

- `LuaCustomFillByFile(poly, scriptPath, functionName, lineThickness)` wraps `2D::LuaCustomFill`.
- The FDM pipeline uses this API to generate per-layer fills when a Lua infill script is configured.

```mermaid
sequenceDiagram
participant FDM as "FDM Pipeline"
participant Lib as "polygon_fill.cpp"
participant Engine as "PolygonFill.cpp"
FDM->>Lib : "LuaCustomFillByFile(int_polys, cfg.infill_lua_script, infill_func)"
Lib->>Engine : "LuaCustomFill(poly, scriptPath, functionName, lineThickness)"
Engine-->>Lib : "Polygons"
Lib-->>FDM : "Polygons"
```

### Available Lua API Surface
From the documentation and bindings:

- `PolygonOperations` (2D boolean and construction):
  - `booleanOperation(a, b, op)`
  - `union(a, b)`, `intersection(a, b)`, `difference(a, b)`, `xor(a, b)`
  - `offsetOperation(polys, delta)`
  - `convexHullOperation(polys)`, `concaveHullOperation(polys[, ...])`
  - `area(polygon)`
  - `makeRectangle(xmin, ymin, xmax, ymax)`
  - `makeCircle(cx, cy, r)`
  - `makeEllipse(...)`
  - `makeRegularPolygon(...)`
  - `textToPolygons(...)`
  - Optional debug dumps when compiled with `HSBA_POLYGON_DUMP`.

- `PolygonFill` (fill algorithms):
  - `offsetFill`, `lineFill`, `simpleZigzagFill`, `zigzagFill`, `compositeOffsetFill`, `hybridFill`, `offsetOnly`.

- Path optimization:
  - `PathOptimize.new()`, `optimizeRegions(regions)`, `optimizePolygons(regions)`.

These are registered into the Lua environment used by custom scripts.

### Example Scripts and Usage Patterns
- FDM custom infill script:
  - Defines `generate_fill(current_layer)`.
  - Uses `PolygonOperations` to compute intersections and offsets.
  - Returns a table of polygons representing fill paths.

- SLA floor script:
  - Defines `generate_floor(bottom_layer, config)`.
  - Uses `PolygonOperations` and `PolygonFill.zigzagFill` to build raft/border/fill.

```mermaid
flowchart TD
A["Input polygons"] --> B["Compute bounding box"]
B --> C["Generate parallel lines"]
C --> D["Intersect with current layer"]
D --> E["Return fill polygons"]
```

## Dependency Analysis
The Lua integration has clear dependency boundaries:

- `LuaAdapter` depends on integer/double polygon types and Clipper2-based operations.
- `PolygonFill` depends on `LuaAdapter` for conversions and registrations.
- `LibHsBaSlicer` polygon fill wrapper depends on `2D::PolygonFill`.
- FDM pipeline depends on the library wrapper to call Lua custom fill.
- Module-level wrappers expose these capabilities to broader consumers.

```mermaid
graph LR
Int["IntPolygon.hpp"] --> Adapter["LuaAdapter.cpp"]
Float["FloatPolygons.hpp"] --> Adapter
Adapter --> Fill["PolygonFill.cpp"]
Fill --> LibWrap["polygon_fill.cpp"]
LibWrap --> FDM["fdm_pipeline.cpp"]
```

## Performance Considerations
- Coordinate scaling:
  - Integer polygons use a fixed scale factor (`integerization = 1e6`) to maintain precision while avoiding floating-point drift.
  - Conversions between integer and double polygons occur at binding boundaries; minimize repeated conversions in hot loops.
- Memory management:
  - Each custom fill invocation creates a new Lua state and loads the script; avoid excessive per-layer script loading if possible.
  - Reuse registration callbacks where feasible to reduce overhead.
- Algorithm complexity:
  - Boolean operations and offsets depend on Clipper2; large polygon sets increase CPU time.
  - Zigzag bridging logic includes binary search and connectivity checks; tune spacing and angles to reduce path fragmentation.
- Profiling:
  - Profile both C++ geometry operations and Lua execution time separately.
  - Use logging around script load/call to identify bottlenecks in I/O or heavy computations inside Lua.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:

- Argument validation errors:
  - Many Lua-bound functions validate parameter counts and types; ensure correct number and type of arguments.
  - Check error messages produced by the adapter’s error helper.

- Script load or call failures:
  - File-based scripts: verify path and syntax; inspect error message from load/call.
  - String-based scripts: ensure valid Lua code and correct function name.

- Return value mismatches:
  - Custom fill must return a table of polylines where each polyline is an array of `{x=.., y=..}` points.
  - Non-table returns raise runtime errors.

- Debugging geometry:
  - When compiled with `HSBA_POLYGON_DUMP`, use dump functions to visualize intermediate polygons.

## Conclusion
HsBaSlicer’s Lua scripting integration provides a robust bridge between C++ 2D geometry and flexible user-defined algorithms. Through `LuaAdapter` and `PolygonFill`, users can customize polygon operations and fill patterns at runtime while leveraging high-performance C++ primitives. By following best practices for type conversions, error handling, memory management, and profiling, you can build efficient and reliable scripted geometry workflows.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary
- `PolygonOperations`:
  - Boolean ops: `union`, `intersection`, `difference`, `xor`, `booleanOperation`.
  - Geometric ops: `offsetOperation`, `convexHullOperation`, `concaveHullOperation`, `area`.
  - Construction: `makeRectangle`, `makeCircle`, `makeEllipse`, `makeRegularPolygon`, `textToPolygons`.
- `PolygonFill`:
  - `offsetFill`, `lineFill`, `simpleZigzagFill`, `zigzagFill`, `compositeOffsetFill`, `hybridFill`, `offsetOnly`.
- Custom fill entry points:
  - `LuaCustomFill(scriptPath, functionName, lineThickness, lua_reg)`.
  - `LuaCustomFillString(luaScript, functionName, lineThickness, lua_reg)`.