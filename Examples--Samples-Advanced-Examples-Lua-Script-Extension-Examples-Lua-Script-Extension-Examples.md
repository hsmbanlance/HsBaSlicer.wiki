# Lua Script Extension Examples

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
This document provides comprehensive Lua script extension examples for HsBaSlicer customization. It demonstrates how to implement custom fill patterns, generate support structures through Lua scripts, and customize export formats by integrating with the HsBaSlicer pipeline. The complete Lua API surface is documented, including PolygonOperations, Support, PolygonFill, and PathOptimize libraries. Practical examples are drawn from FDM and SLA sample scripts, test scripts, and core C++ adapters that expose these capabilities to Lua.

The goal is to help both new and experienced users write maintainable, high-performance Lua extensions while understanding how the underlying C++ engine integrates with Lua at each stage: polygon operations, filling, support generation, path optimization, and export.

## Project Structure
HsBaSlicer exposes its geometry, filling, support, and path optimization engines to Lua through dedicated adapter layers. Sample scripts under samples and tests demonstrate real usage patterns.

```mermaid
graph TB
subgraph "Samples"
FDM["FDM Scripts<br/>my_infill.lua / my_support.lua"]
SLA["SLA Scripts<br/>my_sla_floor.lua / my_sla_support.lua"]
TESTS["Test Scripts<br/>custom_fill.lua / optimize_paths.lua"]
end
subgraph "LibHsBaSlicer"
FillAPI["Fill API<br/>polygon_fill.hpp/.cpp"]
PathOpt["Path Optimization<br/>path_optimizer.hpp/.cpp"]
ExtLua["External Lua Registration<br/>LuaAddFunction.hpp/.cpp"]
end
subgraph "2D Engine"
PolyOps["Polygon Operations<br/>LuaAdapter.hpp/.cpp"]
PolyFill["Polygon Fill<br/>PolygonFill.hpp/.cpp"]
end
subgraph "Support Engine"
SupLua["Support Lua Bindings<br/>support/LuaAdapter.hpp/.cpp"]
SupImpl["LuaSupport Generator<br/>LuaSupport.hpp/.cpp"]
end
subgraph "Pipeline Integration"
DllReg["DLL Lua Registration<br/>lua_register.hpp/.cpp"]
CustomPipe["Custom Pipeline Hooks<br/>custom_pipeline.hpp/.cpp"]
ModuleAPI["Module API Wrappers<br/>hsba_slicer.cppm"]
end
FDM --> PolyOps
FDM --> PolyFill
SLA --> PolyOps
SLA --> PolyFill
TESTS --> PathOpt
TESTS --> PolyFill
FillAPI --> PolyFill
FillAPI --> PathOpt
FillAPI --> ExtLua
PathOpt --> PolyOps
SupLua --> SupImpl
SupImpl --> PolyOps
DllReg --> ModuleAPI
CustomPipe --> ModuleAPI
```

## Core Components
This section documents the primary Lua-accessible components used for HsBaSlicer customization:

- PolygonOperations: Boolean operations, offset, hulls, area, shape generators, text-to-polygons, and optional dump utilities.
- PolygonFill: Built-in fill algorithms (line, zigzag, composite offset, hybrid), plus Lua-based custom fill entry points.
- Support: Factory functions for plane, tree, honeycomb, SLA, and Lua-based support generators; overhang detection; default configuration.
- PathOptimize: Region ordering optimization for fill paths or polygons, supporting one-shot APIs and manual optimizer construction.
- External Lua registration: Mechanisms to add 2D, 3D, file, and event callbacks into the Lua environment across stages.

Key responsibilities:
- 2D/LuaAdapter converts between Lua tables and polygon types and registers PolygonOperations.
- 2D/PolygonFill implements fill algorithms and exposes them via RegisterLuaPolygonFillFunctions.
- LibHsBaSlicer/Fill/polygon_fill wraps 2D fill and adds LuaCustomFillByFile integration with external registrations.
- LibHsBaSlicer/Path/path_optimizer exposes PathOptimize to Lua and provides region optimization helpers.
- support/LuaAdapter and support/LuaSupport provide the Support module and Lua-driven support generation.
- DllHsBaSlicer/lua_register and custom_pipeline integrate Lua scripts into the main pipeline.
- ModuleHsBaSlicer/hsba_slicer.cppm exposes convenient wrappers like luaCustomFill, luaCustomFloor, luaCustomSupport, and add2DFunction/add3DFunction.

## Architecture Overview
The Lua scripting system integrates with HsBaSlicer through a layered architecture:

- Samples and tests call into C++ APIs or use Lua scripts that rely on registered modules.
- LibHsBaSlicer provides stable C++ APIs that wrap 2D geometry and path optimization.
- 2D engine provides core polygon operations and fill algorithms.
- Support engine provides support generation strategies and Lua bindings.
- DLL layer registers Lua modules and hooks into the pipeline.
- Module wrapper exposes convenience functions for common tasks.

```mermaid
sequenceDiagram
participant User as "User Script"
participant Lib as "LibHsBaSlicer API"
participant TwoD as "2D Engine"
participant Support as "Support Engine"
participant Path as "Path Optimization"
participant Pipe as "Pipeline Integration"
User->>Lib : Call LuaCustomFillByFile(poly, scriptPath)
Lib->>TwoD : RegisterLuaPolygonOperations()
Lib->>TwoD : RegisterLuaPolygonFillFunctions()
Lib->>Path : RegisterLuaPathOptimizeFunctions()
Lib->>TwoD : LuaCustomFill(poly, scriptPath, functionName, reg)
TwoD-->>User : Return filled polygons
User->>Support : Support.generate(generator, current_layer, prev_layer, height, cfg)
Support->>TwoD : Convert Lua tables to polygons
Support->>Support : Execute generator.Generate(...)
Support-->>User : Return support polygons
User->>Path : PathOptimize.optimizeRegions(regions)
Path-->>User : Return optimized paths
```

## Detailed Component Analysis

### Custom Fill Pattern Implementation
Custom fills are implemented by providing a Lua function that returns an array of polylines or polygons. The fill engine converts input polygons to double-precision coordinates, sets up the Lua environment, and calls the user-defined function.

Example references:
- FDM custom infill script defines generate_fill(current_layer) and uses PolygonOperations to compute parallel lines and intersect with the current layer.
- Test custom fill script returns diagonal polylines across a square.

```mermaid
flowchart TD
Start(["Start LuaCustomFill"]) --> Convert["Convert integer polygons to double-precision"]
Convert --> Setup["Setup Lua state and open libs"]
Setup --> RegOps["Register PolygonOperations"]
RegOps --> RegFill["Register PolygonFill"]
RegFill --> RegExt["Apply external lua_reg callback"]
RegExt --> LoadScript["Load script file"]
LoadScript --> CallFunc["Call functionName(poly)"]
CallFunc --> Result{"Result is table?"}
Result --> |Yes| BuildPolygons["Build Polygons from result"]
Result --> |No| Empty["Return empty polygons"]
BuildPolygons --> End(["End"])
Empty --> End
```

### Support Structure Generation Algorithms
The Support module exposes factory functions for different support generators and allows Lua scripts to replace built-in algorithms entirely. Scripts receive current_layer, prev_layer, layer_height, and config globals, and can return support polygons.

```mermaid
classDiagram
class ISupport {
+Generate(current_layer, prev_layer, layer_height, config) PolygonsD
}
class FdmPlaneSupport
class FdmTreeSupport
class FdmHoneycombSupport
class SlaSacrificialSupport
class LuaSupport {
-source_type_
-script_
-script_file_
-func_name_
-ext_regs_
+SetExternalRegs(regs) void
+Generate(current_layer, prev_layer, layer_height, config) PolygonsD
}
ISupport <|-- FdmPlaneSupport
ISupport <|-- FdmTreeSupport
ISupport <|-- FdmHoneycombSupport
ISupport <|-- SlaSacrificialSupport
ISupport <|-- LuaSupport
```

### Export Format Customization Through Lua
Export customization is achieved by integrating Lua scripts into the pipeline via DLL registration and custom pipeline hooks. The pipeline can load Lua scripts for specific export stages and pass data structures defined by the pipeline configuration.

```mermaid
sequenceDiagram
participant App as "Application"
participant Pipe as "Custom Pipeline"
participant LuaReg as "Lua Registration"
participant Stage as "Export Stage Script"
App->>Pipe : Initialize pipeline with Lua hooks
Pipe->>LuaReg : Register Lua modules and callbacks
LuaReg-->>Pipe : Modules available
Pipe->>Stage : Execute export script with configured data
Stage-->>Pipe : Return export output
Pipe-->>App : Complete export
```

### Complete Lua API Surface
The following summarizes the Lua API available within HsBaSlicer:

- PolygonOperations:
  - booleanOperation(polys_a, polys_b, op)
  - union(polys_a, polys_b)
  - intersection(polys_a, polys_b)
  - difference(polys_a, polys_b)
  - xor(polys_a, polys_b)
  - offsetOperation(polys, delta)
  - convexHullOperation(polys)
  - concaveHullOperation(polys, additional_points)
  - area(poly)
  - makeRectangle(x, y, width, height)
  - makeCircle(cx, cy, radius [, segments])
  - makeEllipse(cx, cy, rx, ry [, segments [, rotation]])
  - makeRegularPolygon(cx, cy, radius, sides [, rotation])
  - textToPolygons(text, font_file, font_size [, x [, y [, curve_segments]]])
  - Optional: dumpPolygon, dumpPolygons (when HSBA_POLYGON_DUMP is enabled)

- PolygonFill:
  - offsetFill(polys, spacing, options)
  - lineFill(polys, spacing, angle_deg, lineThickness)
  - simpleZigzagFill(polys, spacing, angle_deg, lineThickness)
  - zigzagFill(polys, spacing, angle_deg, lineThickness)
  - compositeOffsetFill(polys, spacing, offsetStep, outwardCount, inwardCount, mode, angle_deg, lineThickness, options)
  - hybridFill(polys, spacing, offsetStep, outwardCount, inwardCount, mode, angle_deg, lineThickness, options)
  - offsetOnly(polys, step, outwardCount, inwardCount, options)

- Support:
  - Support.new_plane()
  - Support.new_tree()
  - Support.new_honeycomb()
  - Support.new_sla()
  - Support.new_lua(script [, funcName])
  - Support.new_lua_file(path, funcName)
  - Support.generate(obj, current_layer, prev_layer, layer_height, cfg)
  - Support.detect_overhang(current, prev, height, angle)
  - Support.default_config()

- PathOptimize:
  - PathOptimize.new()
  - addRegion(id, paths)
  - addPolygons(id, polys)
  - addRoute(fromId, toId, cost)
  - optimizeOrder()
  - buildPaths()
  - buildPolygons()
  - PathOptimize.optimizeRegions(regions)
  - PathOptimize.optimizePolygons(regions)

- External registration:
  - add2DFunction(func)
  - add3DFunction(func)
  - addFileFunction(func)
  - addEventCallback(event_name, func)

### Integrating External Libraries and Complex Data Structures
External libraries can be integrated by registering C++ functions into the Lua state during initialization. The LuaAddFunction mechanism maintains lists of 2D, 3D, and file-related registration functions. These are applied when creating Lua states for fill, support, and export stages.

Complex data structures such as polygons and configurations are converted between Lua tables and C++ types using helper functions in LuaAdapter. For example, PushPolygonsDToLua and LuaTableToPolygonsD handle nested arrays of point tables with x and y fields.

```mermaid
flowchart TD
Init["Initialize Lua State"] --> OpenLibs["Open standard Lua libs"]
OpenLibs --> Reg2D["Apply 2D registration functions"]
Reg2D --> Reg3D["Apply 3D registration functions"]
Reg3D --> RegFile["Apply file registration functions"]
RegFile --> Ready["Lua state ready for scripts"]
```

### Implementing Custom Algorithms
Custom algorithms can be implemented in Lua and invoked through the provided APIs:

- Custom fill algorithm: define generate_fill(poly) returning polylines/polygons.
- Custom support algorithm: define generate_support() using global variables and Support module.
- Path optimization algorithm: define optimize_paths(regions) or optimize_polygons(regions) using PathOptimize.

Examples:
- FDM my_infill.lua computes parallel lines and intersects with the current layer.
- FDM my_support.lua detects overhangs and selects a generator based on configuration.
- SLA my_sla_floor.lua builds raft, border, and internal fill using PolygonOperations and PolygonFill.
- SLA my_sla_support.lua uses SLA sacrificial support generator and filters results by area.
- Test optimize_paths.lua demonstrates both one-shot and manual optimization modes.

## Dependency Analysis
The Lua scripting system depends on several layers:

- 2D/LuaAdapter provides polygon conversion and PolygonOperations registration.
- 2D/PolygonFill provides fill algorithms and PolygonFill registration.
- LibHsBaSlicer/Fill/polygon_fill wraps 2D fill and composes external registrations.
- LibHsBaSlicer/Path/path_optimizer exposes PathOptimize to Lua.
- support/LuaAdapter and support/LuaSupport provide Support module and Lua-driven support generation.
- DllHsBaSlicer/lua_register and custom_pipeline integrate Lua scripts into the pipeline.
- ModuleHsBaSlicer/hsba_slicer.cppm exposes convenience wrappers.

```mermaid
graph LR
TwoDLua["2D/LuaAdapter"] --> FillAPI["LibHsBaSlicer/Fill/polygon_fill"]
TwoDFill["2D/PolygonFill"] --> FillAPI
PathOpt["LibHsBaSlicer/Path/path_optimizer"] --> FillAPI
SupportLua["support/LuaAdapter"] --> SupportImpl["support/LuaSupport"]
FillAPI --> ModuleAPI["ModuleHsBaSlicer/hsba_slicer.cppm"]
SupportImpl --> ModuleAPI
DllReg["DllHsBaSlicer/lua_register"] --> ModuleAPI
CustomPipe["DllHsBaSlicer/custom_pipeline"] --> ModuleAPI
```

## Performance Considerations
- Prefer vectorized operations where possible; avoid excessive per-point loops in Lua.
- Use built-in PolygonOperations and PolygonFill functions instead of reimplementing geometry operations in Lua.
- Minimize Lua-C++ boundary crossings by batching polygon conversions.
- For large models, consider precomputing constants and caching repeated computations in Lua.
- Use PathOptimize.optimizeRegions or optimizePolygons to reduce travel distance and improve print efficiency.
- Profile Lua scripts using Lua’s built-in profiling tools or external profilers to identify hotspots.
- Avoid heavy string processing in tight loops; precompute strings and reuse them.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and debugging techniques:

- Lua script loading errors: Check script path and syntax; inspect error messages returned by luaL_loadfile or luaL_loadbuffer.
- Function name mismatch: Ensure the function name matches what the pipeline expects (e.g., generate_fill, generate_support, optimize_paths).
- Invalid polygon format: Verify that polygons are arrays of point tables with x and y numeric fields.
- Missing global variables: In support scripts, ensure current_layer, prev_layer, layer_height, and config are present.
- Unsupported operation: Confirm that the operation passed to booleanOperation is one of union, intersection, difference, xor.
- Overhang detection failures: Validate layer_height and angle parameters; check that prev_layer is non-empty for meaningful detection.
- Path optimization errors: Ensure regions are correctly structured as arrays of polylines or polygons.

Recommended debugging steps:
- Log intermediate results using Lua print or external logging if available.
- Use dumpPolygon/dumpPolygons (if compiled with HSBA_POLYGON_DUMP) to visualize polygon outputs.
- Simplify scripts incrementally to isolate problematic logic.
- Validate inputs before calling C++ functions to catch type mismatches early.

## Conclusion
HsBaSlicer provides a robust Lua scripting environment for customizing fill patterns, support generation, and export formats. By leveraging PolygonOperations, PolygonFill, Support, and PathOptimize, users can implement sophisticated algorithms while maintaining performance and maintainability. The modular architecture allows seamless integration of external libraries and complex data structures, and the provided examples serve as a solid foundation for further customization.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Lua API Reference Summary
- PolygonOperations: Boolean operations, offset, hulls, area, shape generators, text-to-polygons.
- PolygonFill: Line, zigzag, composite offset, hybrid, offset-only fills.
- Support: Generators for plane, tree, honeycomb, SLA, and Lua-based support; overhang detection; default config.
- PathOptimize: Region ordering optimization for fill paths or polygons.
- External registration: add2DFunction, add3DFunction, addFileFunction, addEventCallback.

### Appendix B: Example Script References
- FDM custom infill: `my_infill.lua`
- FDM custom support: `my_support.lua`
- SLA custom floor: `my_sla_floor.lua`
- SLA custom support: `my_sla_support.lua`
- Test custom fill: `custom_fill.lua`
- Test path optimization: `optimize_paths.lua`