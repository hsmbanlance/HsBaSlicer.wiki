# Custom Algorithms

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Testing Strategies](#testing-strategies)
9. [Troubleshooting Guide](#troubleshooting-guide)
10. [Conclusion](#conclusion)

## Introduction
This document explains how to implement custom algorithms in HsBaSlicer using its strategy-based extension points. It focuses on three main areas:

- **Support generation**: Implementing new support strategies by extending the `ISupport` interface, including FDM and SLA examples.
- **Fill patterns**: Extending or replacing polygon infill behavior through built-in fill functions and Lua-based custom fills.
- **Path optimization**: Creating specialized region ordering and path routing algorithms using `RegionPathOptimizer`.

The goal is to show how these components fit into the slicing pipeline, how parameters are validated, how algorithms are registered and invoked, and how to test, benchmark, and manage memory for custom implementations.

## Project Structure
Custom algorithm development spans several modules:

| Area | Primary Files | Purpose |
|---|---|---|
| Support strategy interface | `support/ISupport.hpp`, `support/ISupport.cpp` | Defines the abstract support generator contract and default layer iteration. |
| FDM support implementations | `support/FdmSupport.hpp`, `LibHsBaSlicer/support/fdm_support.cpp` | Concrete FDM strategies and C API wrapper. |
| SLA support implementation | `support/SlaSupport.hpp` | Thin-column sacrificial support strategy. |
| Fill pattern system | `2D/PolygonFill.hpp`, `2D/PolygonFill.cpp` | Built-in offset, line, zigzag, composite, hybrid, and Lua custom fills. |
| Path optimization | `LibHsBaSlicer/Path/path_optimizer.hpp`, `LibHsBaSlicer/Path/path_optimizer.cpp` | Region-based TSP-style optimizer with Lua bindings. |
| Pipeline integration | `types/hsba_pipeline.d.lua`, `samples/SLA/scripts/my_sla_floor.lua`, `tests/PolygonFill/optimize_paths.lua` | Lua entry points and sample scripts. |
| Tests | `tests/Support/fdm_support_lib_test.cpp`, `tests/PolygonFill/polygon_fill_test.cpp` | Validation of support and path optimization behavior. |

```mermaid
graph TB
User["User Algorithm Code"] --> ISupport["ISupport Strategy"]
User --> PolygonFill["PolygonFill System"]
User --> PathOpt["RegionPathOptimizer"]
ISupport --> FdmWrapper["FDM/SLA Wrapper"]
PolygonFill --> LuaFill["Lua Custom Fill"]
PathOpt --> LuaOpt["Lua Path Optimization"]
FdmWrapper --> Layers["Layer Polygons"]
LuaFill --> Layers
LuaOpt --> Layers
```

## Core Components
The core extensibility surface consists of three strategy-oriented systems:

### Support Generation Strategy (`ISupport`)
`ISupport` defines a per-layer support generation contract:

| Member | Responsibility |
|---|---|
| `Generate(current_layer, prev_layer, layer_height, config)` | Produces support polygons for one layer. |
| `GenerateAll(layers, config)` | Default loop over layers; subclasses may override for batch optimizations. |

Concrete strategies include:

| Class | Mode | Description |
|---|---|---|
| `FdmPlaneSupport` | FDM | Column supports from overhang regions. |
| `FdmTreeSupport` | FDM | Tree-like branching supports. |
| `FdmHoneycombSupport` | FDM | Hexagonal honeycomb overhang fill. |
| `SlaSacrificialSupport` | SLA | Thin sacrificial columns for resin printing. |

The C API wrapper selects an implementation based on configuration and calls its `Generate` method.

### Fill Pattern System (`PolygonFill`)
`PolygonFill` provides multiple fill strategies:

| Function | Input | Output | Notes |
|---|---|---|---|
| `OffsetFill` | Polygons + spacing | Polygons | Offset-based borders and internal fill. |
| `LineFill` | Polygons + spacing + angle + thickness | Polygons | Parallel-line fill. |
| `SimpleZigzagFill` | Polygons + spacing + angle + thickness | Polygons | Basic zigzag. |
| `ZigzagFill` | Polygons + spacing + angle + thickness | Polygons | Improved corner handling. |
| `CompositeOffsetFill` | Polygons + spacing + offsets + mode + angle + thickness | Polygons | Border rings plus internal fill. |
| `HybridFill` | Polygons + spacing + offsets + mode + angle + thickness | Polygons | Outward/inward offset rings plus final interior fill. |
| `LuaCustomFill` / `LuaCustomFillString` | Polygons + script + function name | Polygons | Custom fill via Lua. |

The Lua environment exposes `generate_fill(polys)` as the standard entry point for custom FDM fills.

### Path Optimization Strategy (`RegionPathOptimizer`)
`RegionPathOptimizer` treats independent regions as graph vertices and solves a visit order that minimizes travel cost. Two modes exist:

| Mode | Timing | Region Input | Gates | Output |
|---|---|---|---|---|
| Polygon mode | Before fill | Polygon outlines | All polygon vertices | Ordered polygons for subsequent filling. |
| Fill-result mode | After fill | Fill paths (multi-point polylines supported) | Head/tail endpoints | Complete optimized fill paths. |

Key operations:

| Method | Purpose |
|---|---|
| `addRegion(id, paths)` | Add post-fill path region. |
| `addPolygonRegion(id, polygons)` | Add pre-fill polygon region. |
| `addRoute(from, to, cost)` | Override inter-region air-move cost. |
| `optimizeOrder()` | Solve region visit order. |
| `buildPaths()` | Build complete fill paths (fill-result mode). |
| `buildPolygons()` | Build ordered polygons (polygon mode). |

## Architecture Overview
The custom algorithm architecture follows a strategy pattern layered over the slicing pipeline:

```mermaid
classDiagram
class ISupport {
+Generate(current_layer, prev_layer, layer_height, config) PolygonsD
+GenerateAll(layers, config) std : : vector<PolygonsD>
}
class FdmPlaneSupport {
+Generate(current_layer, prev_layer, layer_height, config) PolygonsD
}
class FdmTreeSupport {
+Generate(current_layer, prev_layer, layer_height, config) PolygonsD
-GenerateBranches(overhang, layer_height, config) PolygonsD
}
class FdmHoneycombSupport {
+Generate(current_layer, prev_layer, layer_height, config) PolygonsD
-GenerateHoneycomb(overhang, config) PolygonsD
}
class SlaSacrificialSupport {
+Generate(current_layer, prev_layer, layer_height, config) PolygonsD
+Generate(current_layer, prev_layer, layer_height, sla_config) PolygonsD
-SampleSupportPoints(overhang, tip_radius, spacing) PolygonsD
}
class RegionPathOptimizer {
+addRegion(id, paths) void
+addPolygonRegion(id, polygons) void
+addRoute(from, to, cost) void
+optimizeOrder() std : : vector<int>
+buildPaths() PolygonsD
+buildPolygons() PolygonsD
}
class PolygonFill {
+OffsetFill(poly, spacing, join_type) Polygons
+LineFill(poly, spacing, angle_deg, lineThickness) Polygons
+SimpleZigzagFill(poly, spacing, angle_deg, lineThickness) Polygons
+ZigzagFill(poly, spacing, angle_deg, lineThickness) Polygons
+CompositeOffsetFill(...) Polygons
+HybridFill(...) Polygons
+LuaCustomFill(poly, scriptPath, functionName, lineThickness, lua_reg) Polygons
+LuaCustomFillString(poly, script, functionName, lineThickness, lua_reg) Polygons
}
ISupport <|-- FdmPlaneSupport
ISupport <|-- FdmTreeSupport
ISupport <|-- FdmHoneycombSupport
ISupport <|-- SlaSacrificialSupport
```

## Detailed Component Analysis

### Support Algorithm Lifecycle
The support lifecycle has two levels:

1. **C API selection**: The wrapper chooses a concrete `ISupport` implementation based on configuration.
2. **Per-layer execution**: Each implementation receives current and previous layer contours and produces support polygons.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Wrapper as "GenerateFdmSupport"
participant Strategy as "ISupport Implementation"
participant Layer as "Layer Contours"
Caller->>Wrapper : "current_layer, prev_layer, layer_height, config"
Wrapper->>Wrapper : "Select strategy by support_pattern"
Wrapper->>Strategy : "Generate(current_layer, prev_layer, layer_height, config)"
Strategy-->>Wrapper : "Support polygons"
Wrapper-->>Caller : "Support polygons"
```

#### Implementing a New FDM Support Generator
To add a new FDM support strategy:

1. Create a class inheriting from `ISupport`.
2. Override `Generate`.
3. Use existing overhang detection and polygon utilities where appropriate.
4. If needed, expose a new strategy selector in the wrapper.

Recommended structure:

| Step | Action |
|---|---|
| Define class | Extend `ISupport` in a dedicated header. |
| Implement `Generate` | Compute overhangs, generate support geometry, return `PolygonsD`. |
| Validate parameters | Check layer height, diameter, gap, and cell size against reasonable ranges. |
| Integrate with wrapper | Add the new strategy to the selection logic if it should be selectable by configuration. |
| Test | Add unit tests covering first layer, empty predecessor, large overhangs, and invalid inputs. |

#### Implementing a New SLA Support Generator
SLA support differs from FDM because it targets sacrificial thin columns rather than structural overhang fills. A new SLA strategy should:

- Sample support points from overhang regions.
- Generate tapered circular cross-sections.
- Respect SLA-specific configuration such as tip radius and base adhesion.

```mermaid
flowchart TD
Start(["Start SLA Support"]) --> DetectOverhang["Detect Overhang Regions"]
DetectOverhang --> SamplePoints["Sample Support Points"]
SamplePoints --> GenerateColumns["Generate Tapered Columns"]
GenerateColumns --> ValidateGeometry{"Valid Geometry?"}
ValidateGeometry --> |No| ReturnEmpty["Return Empty or Minimal Support"]
ValidateGeometry --> |Yes| ReturnResult["Return Support Polygons"]
```

### Fill Pattern Extension Strategy
HsBaSlicer supports both C++ fill functions and Lua-driven custom fills.

#### Built-in Fill Functions
Use built-in functions when the desired pattern can be expressed as:

- Offset borders.
- Parallel lines.
- Zigzag patterns.
- Composite or hybrid combinations.

#### Lua Custom Fill Pattern
For complex or experimental patterns:

1. Write a Lua function named `generate_fill(polys)`.
2. Return a table of polygons or polylines.
3. Call `LuaCustomFill` or `LuaCustomFillString`.
4. Register additional Lua helpers through the optional `lua_reg` callback.

```mermaid
flowchart TD
Input["Input Polygons"] --> Convert["Convert to Float Polygons"]
Convert --> LuaState["Create Lua State"]
LuaState --> Register["Register Polygon Operations and Fill Functions"]
Register --> LoadScript["Load Lua Script"]
LoadScript --> CallFunction["Call generate_fill(polys)"]
CallFunction --> ParseResult["Parse Returned Table"]
ParseResult --> Integerize["Integerize Output Polygons"]
Integerize --> Output["Return Polygons"]
```

#### Example: Custom FDM Fill Pattern
A typical custom FDM fill script:

- Receives `polys`, the current layer polygons after wall deduction.
- Uses `PolygonOperations` for boolean operations.
- Uses `PolygonFill` for built-in fills.
- Returns a union of border and internal fill.

Reference example:

### Specialized Path Optimization Algorithms
Path optimization is designed around independent regions. You can extend behavior by:

- Using the built-in TSP-based optimizer.
- Providing manual route costs.
- Writing a Lua script that wraps `PathOptimize`.

```mermaid
sequenceDiagram
participant Client as "Client or Lua Script"
participant Optimizer as "RegionPathOptimizer"
participant Graph as "AreaGraph"
participant Output as "Ordered Paths or Polygons"
Client->>Optimizer : "addRegion or addPolygonRegion"
Client->>Optimizer : "addRoute (optional)"
Client->>Optimizer : "optimizeOrder()"
Optimizer->>Graph : "Build area graph and solve TSP"
Graph-->>Optimizer : "Tour and entry gates"
Optimizer->>Output : "buildPaths or buildPolygons"
Output-->>Client : "Optimized result"
```

#### Implementing a Custom Path Optimization Strategy
Two approaches exist:

| Approach | When to Use | How |
|---|---|---|
| C++ `RegionPathOptimizer` | High-performance or deterministic pipelines. | Construct optimizer, add regions, call `optimizeOrder`, then `buildPaths` or `buildPolygons`. |
| Lua script | Rapid experimentation or user-defined strategies. | Use `PathOptimize.new()` and register custom logic in `optimize_paths` or `optimize_polygons`. |

Reference Lua example:

### Parameter Validation and Error Handling
Parameter validation should happen early:

- For support generators: validate layer height, support diameter, gap, cell size, and overhang geometry.
- For fill patterns: validate spacing, angle, thickness, and polygon validity.
- For path optimization: validate region IDs, avoid mixing polygon and path modes, and handle unreachable regions.

Common error signals in the codebase include:

| Area | Error Behavior |
|---|---|
| Support generation | Selection defaults to plane support when unknown pattern is used. |
| Lua custom fill | Throws runtime errors for missing Lua state, missing function, or invalid return type. |
| Path optimization | Throws runtime errors when mixing region types or calling wrong builder method. |

### Integration with the Pipeline System
Custom algorithms integrate with the pipeline through:

1. **C API wrappers**: e.g., `GenerateFdmSupport`, `GenerateAllSlaSupport`.
2. **Lua pipeline functions**: e.g., `HsBa.fdmSupport`, `HsBa.slaSupport`, `HsBa.floor`.
3. **Custom pipeline configuration**: e.g., `HsBaRunCustomPipeline`.
4. **Parameter reflection**: pipeline configs are reflected for serialization and UI binding.

```mermaid
graph TB
Config["Pipeline Configuration"] --> Reflect["Param Reflection"]
Config --> CApi["C API Entry"]
Config --> LuaEnv["Lua Pipeline Environment"]
CApi --> Algorithm["Custom Algorithm"]
LuaEnv --> Algorithm
Algorithm --> Output["Layer Data or G-code"]
```

## Dependency Analysis
The custom algorithm subsystem has clear dependency boundaries:

```mermaid
graph LR
Base["Base Types<br/>FloatPolygons, Point2D"] --> Support["ISupport"]
Base --> Fill["PolygonFill"]
Base --> PathOpt["RegionPathOptimizer"]
Support --> FdmImpl["FdmPlane/FdmTree/FdmHoneycomb"]
Support --> SlaImpl["SlaSacrificial"]
Fill --> LuaFill["Lua Custom Fill"]
PathOpt --> LuaOpt["Lua Path Optimize"]
Support --> Wrapper["FDM/SLA Wrapper"]
```

## Performance Considerations
When implementing custom algorithms:

- **Support generation**: Prefer vectorized polygon operations and avoid unnecessary copies. Reuse configuration objects where possible.
- **Fill patterns**: Large offset counts and small spacing increase polygon complexity. Use `lineThickness` and minimum area checks to prune degenerate regions.
- **Path optimization**: TSP solving scales poorly with many regions. Cluster distant regions, limit region count, or use polygon-mode optimization before filling.
- **Lua integration**: Minimize Lua-C++ boundary crossings. Batch polygon conversions and avoid creating many temporary Lua tables.

[No sources needed since this section provides general guidance]

## Testing Strategies
Custom algorithms should be tested across three dimensions: correctness, performance, and integration.

### Unit Testing
- Validate single-layer and multi-layer support generation.
- Verify fill output topology: number of polygons, connectivity, and expected bounds.
- Confirm path optimizer preserves region identity and reduces travel distance.

### Regression Testing
- Keep reference outputs for representative models.
- Test edge cases: first layer, empty predecessor, very small features, disconnected regions.

### Benchmarking
- Measure time per layer for support and fill.
- Measure total travel distance or air-move reduction from path optimization.
- Compare Lua vs C++ implementations when applicable.

## Troubleshooting Guide
Common issues and resolutions:

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Support generation returns empty results | No overhang detected or invalid configuration | Check overhang detection thresholds, layer height, and support diameter. |
| Lua custom fill crashes | Missing function, invalid return type, or malformed polygon table | Ensure the function exists and returns a table of `{x, y}` points. |
| Path optimizer throws mode mismatch | Mixed `addRegion` and `addPolygonRegion` calls | Use only one mode per optimizer instance. |
| Path optimizer returns insertion order | TSP failed or fewer than two regions | Inspect region count and graph connectivity. |
| Pipeline fails during custom execution | Missing registration or invalid config | Verify common object types are installed and config fields match expected schema. |

## Conclusion
HsBaSlicer’s custom algorithm framework is built around clear strategy interfaces and pluggable pipeline integration points. To implement a new algorithm:

- Choose the correct extension point: `ISupport` for support generation, `PolygonFill` for infill patterns, or `RegionPathOptimizer` for path optimization.
- Follow the existing contracts: input/output types, parameter semantics, and error signaling.
- Provide robust parameter validation and edge-case handling.
- Integrate through C APIs, Lua scripts, or custom pipeline configurations.
- Test thoroughly with unit tests, regression tests, and performance benchmarks.

This approach allows HsBaSlicer to remain extensible while keeping core slicing logic stable and predictable.