# Polygon Fill Algorithms

## Update Summary
**Changes Made**   
- Enhanced performance optimization documentation incorporating branch prediction optimizations using [[unlikely]] attribute
- Updated contract-based validation section with comprehensive HSBA_PRE macros and C++26 contract specifiers
- Added detailed analysis of critical optimization locations and their performance benefits
- Updated architecture diagrams to reflect contracts.hpp verification components
- Expanded troubleshooting guide with performance-related issues and contract validation failures
- Enhanced configuration parameters section with performance tuning recommendations

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Performance Optimizations](#performance-optimizations)
7. [Contract-Based Validation](#contract-based-validation)
8. [Dependency Analysis](#dependency-analysis)
9. [Performance Considerations](#performance-considerations)
10. [Troubleshooting Guide](#troubleshooting-guide)
11. [Conclusion](#conclusion)
12. [Appendices](#appendices)

## Introduction
This document explains the polygon fill algorithms used by HsBaSlicer's 2D geometry engine and how they integrate into the slicing pipeline. It covers built-in fill strategies, composite and hybrid border fills, Lua-based custom fills, support-related honeycomb patterns, and the RandomizeStartPoints algorithm for staggered extrusion seams. The document also details advanced performance optimizations including branch prediction hints using [[unlikely] attributes, enhanced contract-based validation with C++26 contract specifiers, and their impact on computational efficiency for FDM, SLA, and SLS workflows.

## Project Structure
The fill system is implemented in two layers with enhanced performance and validation:
- A low-level 2D geometry engine under `2D/` that provides offset, line, zigzag, composite, hybrid, and Lua-custom fill functions, plus the RandomizeStartPoints algorithm with branch prediction optimizations.
- A LibHsBaSlicer C++ API wrapper under `LibHsBaSlicer/Fill/` that exposes a simple interface to higher-level pipelines.
- The FDM, TDP, and WAAM pipelines under `DllHsBaSlicer/` consume these APIs during infill generation and path export.
- Support generators under `support/` provide honeycomb patterns for overhang regions, which are conceptually related to fill but operate on support footprints rather than part infill.
- Contract validation framework under `base/` provides C++26 contract specifier support.

```mermaid
graph TB
subgraph "2D Geometry Engine"
PFH["PolygonFill.hpp"]
PFC["PolygonFill.cpp"]
end
subgraph "LibHsBaSlicer API"
LPH["polygon_fill.hpp"]
LPC["polygon_fill.cpp"]
end
subgraph "Pipeline Integration"
FDP["fdm_pipeline.cpp"]
TDP["tdp_pipeline.cpp"]
WAP["waam_pipeline.cpp"]
end
subgraph "Support System"
FSH["FdmSupport.hpp"]
FSC["FdmSupport.cpp"]
SC["SupportConfig.hpp"]
end
subgraph "Validation Framework"
CON["contracts.hpp"]
end
PFH --> PFC
LPH --> LPC
LPC --> PFC
FDP --> LPC
TDP --> LPC
WAP --> LPC
FSC --> FSH
FSC --> SC
CON --> PFH
```

## Core Components
The core fill components now include enhanced performance optimizations and contract validation:
- FillMode enumeration defining Line, SimpleZigzag, and Zigzag strategies.
- Offset-based concentric outline generator.
- Parallel line segment generator.
- Simple zigzag connector producing independent segments.
- Advanced zigzag connector with bridge building across disconnected scanline islands.
- CompositeOffsetFill combining base fill with outward/inward offset borders.
- HybridFill generating closed offset borders plus interior fill only on the final inward island.
- **RandomizeStartPoints algorithm for staggered extrusion seams**.
- LuaCustomFill and LuaCustomFillString enabling user-defined fill scripts.
- **Branch prediction optimizations using [[unlikely] attributes for rare conditions**.
- **Enhanced contract validation using HSBA_PRE macros with C++26 contract specifiers**.
- LibHsBaSlicer wrappers FillPolygon, FillWithBorder, RandomizePathStartPoints, and LuaCustomFillByFile.

Key responsibilities:
- Convert floating-point polygons to integer coordinates for robust geometric operations.
- Compute scanlines or offsets using Clipper2 primitives.
- Build continuous polylines where possible, falling back to extra straight segments when connectivity fails.
- **Stagger extrusion seams by rotating closed contours to deterministic random start points on edge interiors**.
- **Optimize critical paths with branch prediction hints for improved CPU performance**.
- **Validate function contracts at compile-time when supported by the compiler**.
- Provide both pure C++ and Lua-driven fill generation paths.

## Architecture Overview
The fill architecture separates algorithmic logic from pipeline orchestration with enhanced performance and validation:
- The 2D engine computes fill geometries and applies seam randomization with branch prediction optimizations.
- The LibHsBaSlicer API exposes a concise interface for pipelines.
- The FDM, TDP, and WAAM pipelines integrate fill generation with support generation and G-code path export.
- Lua scripting allows advanced customization while reusing built-in polygon operations and path optimization helpers.
- Contract validation ensures parameter correctness through C++26 contract specifiers when available.

```mermaid
sequenceDiagram
participant Pipeline as "FDM/TDP/WAAM Pipeline"
participant LibAPI as "LibHsBaSlicer Fill API"
participant Engine as "2D PolygonFill Engine"
participant Validator as "Contract Validator"
participant Randomizer as "RandomizeStartPoints"
participant Lua as "Lua Custom Fill"
participant Export as "G-code Path Export"
Pipeline->>LibAPI : FillWithBorder(poly, spacing, wall_count, mode, angle)
LibAPI->>Validator : HSBA_PRE(spacing > 0)
Validator-->>Engine : Contract validated
Engine->>Engine : CompositeOffsetFill(...)
Engine-->>LibAPI : Polygons (border + interior fill)
LibAPI-->>Pipeline : PolygonsD (unintegerized)
alt randomize_start_point enabled
Pipeline->>Randomizer : RandomizePathStartPoints(fill_result, layer_seed)
Randomizer-->>Pipeline : Staggered seams
end
alt Lua infill enabled
Pipeline->>LibAPI : LuaCustomFillByFile(poly, script, func)
LibAPI->>Lua : Execute generate_fill(poly)
Lua-->>LibAPI : Polygons (script output)
LibAPI-->>Pipeline : PolygonsD
end
Pipeline->>Export : GenerateGCodePathV2(layer_data)
```

## Detailed Component Analysis

### Fill Mode Enumeration and Strategy Selection
FillMode selects among:
- Line: parallel straight segments.
- SimpleZigzag: connected zigzag with basic bridging.
- Zigzag: advanced zigzag with component-aware bridges along outer ring arcs.

Selection occurs in:
- LibHsBaSlicer FillPolygon dispatcher.
- CompositeOffsetFill and HybridFill internal fillOne closures.

```mermaid
flowchart TD
Start(["Select Fill Mode"]) --> CheckMode{"Mode?"}
CheckMode --> |Line| LineFill["LineFill"]
CheckMode --> |SimpleZigzag| SimpleZigzagFill["SimpleZigzagFill"]
CheckMode --> |Zigzag| ZigzagFill["ZigzagFill"]
LineFill --> End(["Return Polygons"])
SimpleZigzagFill --> End
ZigzagFill --> End
```

### Offset-Based Concentric Outlines
OffsetFill generates concentric outlines by repeatedly applying negative offsets until no more contours remain. Each contour is closed before being added to the result set. This pattern is useful for dense border fills and can be combined with other strategies.

```mermaid
flowchart TD
Start(["OffsetFill Entry"]) --> CheckSpacing{"spacing <= 0?"}
CheckSpacing --> |Yes| ReturnEmpty["Return empty Polygons"]
CheckSpacing --> |No| LoopStart["step = 1"]
LoopStart --> Delta["delta = -spacing * step"]
Delta --> Offsets["Offset(poly, delta)"]
Offsets --> EmptyCheck{"offs.empty()?"}
EmptyCheck --> |Yes| Break["Break loop"]
EmptyCheck --> |No| ClosePaths["Close each contour"]
ClosePaths --> AddToRes["Add to result"]
AddToRes --> IncStep["step++"]
IncStep --> MaxIter{"step > MAX_FILL_ITERATIONS?"}
MaxIter --> |Yes| Break
MaxIter --> |No| LoopStart
Break --> ReturnRes["Return Polygons"]
```

### Parallel Line Segments
LineFilling computes scanlines at a given angle and thickness, intersecting them with the polygon to produce per-row segments. LineFill returns independent two-point segments suitable for extrusion.

Key steps:
- Unintegerize input polygons.
- Compute bounding box and projection axes.
- Sweep lines spaced by spacing.
- Intersect sweep rectangles with polygon.
- Extract segment endpoints along the primary axis.
- Sort segments by start position.

```mermaid
flowchart TD
Start(["LineFilling Entry"]) --> UnInt["UnIntegerization(poly)"]
UnInt --> Bounds["Compute min/max bounds"]
Bounds --> Axes["Compute u,v axes from angle_deg"]
Axes --> Sweep["For t from minProj to maxProj step spacing"]
Sweep --> Rect["Build sweep rectangle"]
Rect --> Intersect["Intersection(poly, rect)"]
Intersect --> Segments["Extract segment endpoints"]
Segments --> Sort["Sort by s_min"]
Sort --> Rows["Collect rows"]
Rows --> End(["Return rows"])
```

### Simple Zigzag Connector
SimpleZigzagFill connects centers of adjacent row segments into a single polyline, allowing connections only within the same row or adjacent rows. It clamps segments to ensure endpoints lie inside the polygon and uses binary search to find first/last interior points.

Behavior highlights:
- Alternating direction per row.
- Avoid duplicate points.
- Emit extra straight segments if connection fails.

```mermaid
flowchart TD
Start(["SimpleZigzagFill Entry"]) --> Rows["LineFilling(rows)"]
Rows --> Clamp["Clamp segment endpoints inside polygon"]
Clamp --> Connect{"Same row or adjacent row?"}
Connect --> |Yes| Append["Append aa, bb to current polyline"]
Connect --> |No| NewPoly["Start new polyline"]
Append --> NextSeg["Next segment"]
NewPoly --> NextSeg
NextSeg --> Done["Convert polylines to Polygons"]
Done --> Extra["Append extraLines"]
Extra --> End(["Return Polygons"])
```

### Advanced Zigzag Connector with Bridges
ZigzagFill improves continuity by computing connectivity across rows using interval overlap and union-find to identify components. When different components appear on adjacent rows, it attempts to build a bridge along the outer ring arc, sampling points at a step derived from lineThickness. If bridging fails, it falls back to midpoint checks and emits extra straight segments.

Complexity considerations:
- Sorting segments per row.
- Flattening segments and computing intervals.
- Union-find across adjacent rows.
- Outer ring distance computation for bridge selection.
- Binary search for interior point clamping.

```mermaid
flowchart TD
Start(["ZigzagFill Entry"]) --> Rows["LineFilling(rows)"]
Rows --> SortRows["Sort each row by s_min"]
SortRows --> Flatten["Flatten segments with indices"]
Flatten --> UF["Union-Find connect adjacent rows by overlap"]
UF --> Components["Assign component IDs"]
Components --> Clamp["Clamp segment endpoints inside polygon"]
Clamp --> BuildPL["Build polylines with adjacency rules"]
BuildPL --> Bridge{"Different component and adjacent row?"}
Bridge --> |Yes| TryBridge["build_bridge(ca, aa)"]
TryBridge --> BridgeOk{"Bridge found?"}
BridgeOk --> |Yes| AppendBridge["Append bridge points"]
BridgeOk --> |No| MidCheck["Midpoint inside?"]
MidCheck --> |Yes| AppendSeg["Append segment"]
MidCheck --> |No| NewPoly["Start new polyline + extraLines"]
Bridge --> |No| AppendSeg
AppendBridge --> NextSeg["Next segment"]
AppendSeg --> NextSeg
NewPoly --> NextSeg
NextSeg --> Convert["Convert polylines to Polygons"]
Convert --> Extra["Append extraLines"]
Extra --> End(["Return Polygons"])
```

### RandomizeStartPoints Algorithm for Staggered Extrusion Seams
The RandomizeStartPoints algorithm addresses the common issue of visible weak lines caused by aligned extrusion seams across layers and nested rings. It rotates closed contours to deterministic random start points sampled uniformly along their perimeters, inserting new split vertices on edges rather than confining seams to original vertices.

Algorithm characteristics:
- **Uniform arc-length sampling**: Uses prefix length tables and binary search to select random positions along polygon edges.
- **Deterministic seeding**: Same seed produces identical results across platforms using mt19937_64.
- **Optional separation constraint**: Can enforce minimum distance between start points of different loops.
- **Edge interpolation**: Supports splitting at arbitrary points along edges, not just vertices.
- **Closed form preservation**: Maintains the duplicated closing vertex format required by downstream processing.

```mermaid
flowchart TD
Start(["RandomizeStartPoints Entry"]) --> Init["Initialize RNG with seed"]
Init --> LoopPaths{"For each path"}
LoopPaths --> CheckDegenerate{"n < 3 or perimeter <= 0?"}
CheckDegenerate --> |Yes| PassThrough["Pass through unchanged"]
CheckDegenerate --> |No| Perimeter["Compute prefix lengths and total perimeter"]
Perimeter --> SampleU["Sample uniform u in [0, perimeter)"]
SampleU --> CheckSeparation{"min_separation > 0?"}
CheckSeparation --> |Yes| Rejection["Rejection sampling up to 32 tries"]
CheckSeparation --> |No| EdgeLoc["Find edge containing u"]
Rejection --> EdgeLoc
EdgeLoc --> LerpPoint["Interpolate point on edge"]
LerpPoint --> Rotate["Rotate loop to start at split point"]
Rotate --> StoreStart["Store start point for separation check"]
StoreStart --> NextPath["Next path"]
PassThrough --> NextPath
NextPath --> ReturnRes["Return rotated paths"]
```

### Composite Offset Fill
CompositeOffsetFill applies the selected fill strategy to:
- The original polygon.
- Multiple outward offset layers.
- Multiple inward offset layers.

This produces concentric borders around the part and fills the interior region(s). It is used by FillWithBorder to create wall-count borders plus internal infill.

```mermaid
flowchart TD
Start(["CompositeOffsetFill Entry"]) --> Base["fillOne(base polygon)"]
Base --> AddBase["Add base fill to result"]
AddBase --> OutLoop{"i from 1 to outwardCount"}
OutLoop --> OutOff["Offset(poly, +offsetStep*i)"]
OutOff --> FillOut["fillOne(outward offset)"]
FillOut --> AddOut["Add outward fill to result"]
AddOut --> InLoop{"i from 1 to inwardCount"}
InLoop --> InOff["Offset(poly, -offsetStep*i)"]
InOff --> FillIn["fillOne(inward offset)"]
FillIn --> AddIn["Add inward fill to result"]
AddIn --> End(["Return Polygons"])
```

### Hybrid Fill
HybridFill generates closed offset borders for outward layers and intermediate inward layers, then fills only the final inward island if it meets minimum area criteria. This approach emphasizes perimeter reinforcement while limiting interior fill to the last viable region.

```mermaid
flowchart TD
Start(["HybridFill Entry"]) --> OutBorders["Generate outward closed borders"]
OutBorders --> MinArea["minArea = lineThickness^2"]
MinArea --> InLoop{"i from 1 to inwardCount-1"}
InLoop --> InOff["Offset(poly, -offsetStep*i)"]
InOff --> Valid{"size >= 3 and area >= minArea?"}
Valid --> |Yes| AddClosed["Add closed border"]
Valid --> |No| Break["Break loop"]
AddClosed --> FinalDelta["finalDelta = -offsetStep*(done+1)"]
Break --> FinalDelta
FinalDelta --> FinalOff["Offset(poly, finalDelta)"]
FinalOff --> FilterIslands["Filter islands by size/area"]
FilterIslands --> FillFinal["fillOne(final islands)"]
FillFinal --> AddFinal["Add final fill to result"]
AddFinal --> End(["Return Polygons"])
```

### Lua Custom Fill Integration
LuaCustomFill and LuaCustomFillString load a Lua state, register polygon operations and fill functions, optionally inject additional registration callbacks (e.g., path optimization), execute a user-provided function, and collect returned tables of polygons or polylines. Errors during loading, function lookup, or execution raise runtime errors.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Engine as "LuaCustomFill"
participant Lua as "Lua State"
participant Script as "User Script"
Caller->>Engine : LuaCustomFill(poly, scriptPath, functionName, lua_reg)
Engine->>Lua : MakeUniqueLuaState()
Engine->>Lua : RegisterLuaPolygonOperations()
Engine->>Lua : RegisterLuaPolygonFillFunctions()
Engine->>Lua : lua_reg(L)
Engine->>Lua : luaL_loadfile(scriptPath)
Engine->>Lua : lua_getglobal(functionName)
Engine->>Lua : PushPolygonsDToLua(poly)
Engine->>Lua : lua_pcall(1,1,0)
Lua-->>Engine : Table of polygons/polylines
Engine->>Engine : Collect pieces and integerize
Engine-->>Caller : Polygons
```

### Honeycomb Support Pattern
Although not part of the main infill system, the honeycomb support pattern demonstrates hexagonal tessellation within an overhang footprint. It constructs flat-top hexagons on a grid, unions them, and intersects with the gapped overhang region.

```mermaid
flowchart TD
Start(["GenerateHoneycomb Entry"]) --> CellSize{"cell_size > 0?"}
CellSize --> |No| ReturnEmpty["Return empty"]
CellSize --> |Yes| Bounds["Compute bounding box"]
Bounds --> Grid["Generate hex cells on grid"]
Grid --> UnionAll["Union all hex cells"]
UnionAll --> Intersect["Intersect with overhang"]
Intersect --> End(["Return PolygonsD"])
```

## Performance Optimizations
**Updated** The polygon fill algorithms incorporate sophisticated performance optimizations to handle large models efficiently:

### Branch Prediction Hints with [[unlikely] Attributes
Critical performance bottlenecks in the fill algorithms are optimized using C++20's [[unlikely] branch prediction attribute to guide the compiler in optimizing code paths for rare conditions:

**Key optimization locations:**
- **Empty polygon handling**: Lines 165, 826, 856, 917, 951, 1308, 1369, 1451, 1514
- **Zero-length segment detection**: Lines 837, 898, 1326
- **Empty polyline checks**: Lines 856, 917, 951, 1308, 1369, 1451, 1514

**Performance benefits:**
- Improved CPU branch prediction accuracy for rare error conditions
- Reduced pipeline stalls in hot loops processing normal fill data
- Better instruction cache utilization for common code paths
- Measurable performance improvements in large model processing

### Critical Optimization Patterns
```cpp
// Example: Handling empty polygons efficiently
if (pc.empty()) [[unlikely]]
{
    continue;  // Rare case - compiler optimizes this branch
}

// Example: Zero-length segment detection
double const len = std::hypot(dx, dy);
if (len <= 1e-12) [[unlikely]]
{
    continue;  // Degenerate segment - very rare condition
}
```

## Contract-Based Validation
**Updated** The polygon fill system now includes comprehensive contract-based validation using C++26 contract specifiers:

### HSBA_PRE Macro Usage
Function contracts are enforced using the HSBA_PRE macro, which maps to native C++26 `pre` specifiers when supported by the compiler:

**Contract examples:**
```cpp
// Positive spacing validation
Polygons OffsetFill(const Polygons& poly, double spacing, ...)
    HSBA_PRE(Contracts::is_positive(spacing));

Polygons LineFill(const Polygons& poly, double spacing, ...)
    HSBA_PRE(Contracts::is_positive(spacing));

Polygons SimpleZigzagFill(const Polygons& poly, double spacing, ...)
    HSBA_PRE(Contracts::is_positive(spacing));

Polygons ZigzagFill(const Polygons& poly, double spacing, ...)
    HSBA_PRE(Contracts::is_positive(spacing));

Polygons CompositeOffsetFill(const Polygons& poly, double spacing, ...)
    HSBA_PRE(Contracts::is_positive(spacing));

Polygons HybridFill(const Polygons& poly, double spacing, ...)
    HSBA_PRE(Contracts::is_positive(spacing));
```

### Contract Validation Benefits
- **Compile-time validation**: Contracts are checked at function entry when supported
- **Graceful fallback**: On compilers without C++26 contract support, contracts expand to nothing
- **Type safety**: Ensures positive spacing values prevent degenerate fill patterns
- **Documentation**: Contracts serve as executable specifications of function requirements

### Contract Predicate Functions
The Contracts namespace provides reusable predicates for common validation scenarios:
- `is_positive`: Validates signed values are strictly greater than zero
- `is_non_negative`: Validates signed values are greater than or equal to zero
- `not_empty`: Validates containers have at least one element
- `valid_index`: Validates array indices are within bounds
- `in_range`: Validates values fall within inclusive ranges
- `not_null`: Validates pointers and smart pointers are non-null
- `is_finite`: Validates floating-point values are finite (not NaN or infinite)

## Dependency Analysis
The fill system depends on:
- Clipper2 for offset, intersection, union, and point-in-polygon tests.
- Integerization utilities for robust geometry processing.
- Lua adapter functions for data conversion and function registration.
- Path optimizer registration via LibHsBaSlicer when invoking Lua custom fills.
- Random number generation via std::mt19937_64 for deterministic seam randomization.
- **Contract validation framework for compile-time parameter checking**.

```mermaid
graph TB
Clipper["Clipper2 Operations"] --> PF["PolygonFill.cpp"]
IntUtils["Integerization / UnIntegerization"] --> PF
LuaAdapter["Lua Adapter Functions"] --> PF
PathOpt["PathOptimizer Registration"] --> LPC["polygon_fill.cpp"]
RNG["std::mt19937_64 RNG"] --> Randomizer["RandomizeStartPoints"]
Contracts["HSBA_PRE Contract Validation"] --> PFH["PolygonFill.hpp"]
PFH --> PF
Randomizer --> PF
```

## Performance Considerations
**Updated** Performance optimizations significantly enhance the fill system's efficiency:

### Branch Prediction Optimizations
- **[[unlikely] attributes**: Applied to rare condition branches to improve CPU branch prediction accuracy
- **Hot path optimization**: Common code paths are optimized for typical fill scenarios
- **Cold path reduction**: Rare error conditions are optimized separately to reduce pipeline stalls

### Iteration Limits and Complexity
- Iteration limits: MAX_FILL_ITERATIONS protects against excessive offset loops; MAX_BINARY_SEARCH_ITERATIONS bounds interior point searches.
- Row handling: LargeRowOffset avoids accidental row collisions when tracking connectivity.
- Complexity:
  - LineFilling scales with number of sweep lines and polygon complexity.
  - ZigzagFill adds sorting, union-find, and bridge construction, increasing cost for complex shapes.
  - Composite/Hybrid fills multiply work by number of offset layers.
  - RandomizeStartPoints adds O(n log n) perimeter computation and optional rejection sampling for separation constraints.
- Parallelism:
  - FDM pipeline parallelizes FillWithBorder calls across layers.
  - Lua custom fills run serially due to interpreter state constraints.
  - Seam randomization occurs after fill generation, adding minimal overhead per layer.
- Memory:
  - Intermediate rows and polylines are constructed per layer; large models may benefit from careful spacing and angle tuning to reduce segment counts.
  - RandomizeStartPoints creates temporary prefix length arrays and chosen start point vectors.

### Contract Validation Impact
- **Compile-time overhead**: Minimal when contracts are supported, none when unsupported
- **Runtime validation**: No runtime cost for contract checks when contracts are disabled
- **Debug builds**: Enhanced validation in debug configurations for development safety

Recommendations:
- Use larger spacing for sparse fills to reduce segment count.
- Prefer Zigzag for better continuity on complex concave shapes, accepting higher compute cost.
- Limit outward/inward offset counts to necessary values.
- Tune lineThickness to balance bridge sampling granularity and performance.
- Enable randomize_start_point for improved surface quality on multi-layer prints, especially with concentric walls.
- Use appropriate min_separation values to avoid clustering of seams in nested ring structures.
- **Leverage [[unlikely] optimizations by ensuring rare conditions are truly rare**.
- **Use contract validation to catch parameter errors early in development**.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Fill pattern discontinuities:
  - Verify spacing and angle settings; very small spacing increases segment count and may expose numerical edge cases.
  - For zigzag patterns, check that rows are adjacent and components are correctly bridged; fallback extraLines indicate failed bridges.
- Corner handling:
  - Adjust join_type (Square, Bevel, Round, Miter) for offset operations to improve corner quality.
  - Ensure lineThickness is reasonable relative to spacing to avoid degenerate bridges.
- Computational complexity:
  - Reduce outward/inward offset counts.
  - Avoid extremely small cell sizes in custom fills or honeycomb patterns.
- Lua script errors:
  - Confirm function name exists and returns a table.
  - Validate polygon coordinate formats passed to and returned from Lua.
- Seam alignment issues:
  - Enable randomize_start_point to stagger extrusion seams across layers.
  - Adjust min_separation parameter to control spacing between seam locations in nested rings.
  - Verify that seeds are properly differentiated across layers (typically using layer index).
- Randomization performance:
  - Large min_separation values may require many rejection sampling attempts; consider reducing the constraint.
  - Very complex polygons with many edges increase perimeter computation time.
- **Performance optimization issues**:
  - **Verify [[unlikely] attributes are used appropriately for genuinely rare conditions**.
  - **Monitor branch prediction statistics if available to validate optimization effectiveness**.
  - **Ensure hot paths contain the most common execution flows**.
- **Contract validation failures**:
  - **Check that spacing parameters are positive when using HSBA_PRE contracts**.
  - **Verify compiler supports C++26 contracts for full validation benefits**.
  - **Review contract predicate usage to ensure correct validation logic**.

Operational references:
- Error reporting in Lua bindings uses l_report to format messages.
- Runtime exceptions thrown by LuaCustomFill include script load and call failures.
- RandomizeStartPoints preserves closed form and winding direction while inserting split vertices.
- **Contract violations trigger preconditions when contracts are enabled**.

## Conclusion
HsBaSlicer's polygon fill system provides a flexible toolkit for generating high-quality infill patterns tailored to different manufacturing processes. Built-in strategies cover parallel lines and zigzag connectors, while composite and hybrid fills enable precise border control. The RandomizeStartPoints algorithm addresses seam alignment issues by staggering extrusion seams across layers and nested rings. Lua scripting extends capabilities for custom strategies and integration with path optimization. The FDM, TDP, and WAAM pipelines orchestrate fill generation alongside support structures and exports toolpaths efficiently. 

**Enhanced performance optimizations** including branch prediction hints with [[unlikely] attributes and comprehensive contract-based validation using C++26 contract specifiers significantly improve computational efficiency and reliability. Proper parameter tuning—spacing, angle, density, wall count, join type, and randomize_start_point—balances print quality, material usage, and computational performance while leveraging modern C++ features for optimal execution.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Parameters and Their Effects
- Spacing: Controls density of fill lines; smaller spacing increases material usage and surface quality but raises computational cost.
- Angle: Rotates fill orientation; alternating angles across layers can improve mechanical properties.
- Density: In FDM pipeline, middle_spacing = fill_spacing / infill_density adjusts effective spacing for target density.
- Wall count: Number of concentric border offsets generated by FillWithBorder.
- Join type: Corner treatment for offset operations; affects visual quality and toolpath smoothness.
- Line thickness: Influences bridge sampling and minimum area thresholds in hybrid fills.
- randomize_start_point: Enables staggered extrusion seams by rotating closed contours to deterministic random start points; available in FDM, TDP, and WAAM pipelines.
- min_separation: Controls minimum distance between seam locations in nested ring structures; best-effort constraint with rejection sampling.

### Relationship Between Fill Algorithms and Toolpath Generation
- Fills are computed per layer and included in LayerPathData alongside outlines and supports.
- Seam randomization can be applied to fill results before inclusion in layer data.
- G-code path generation consumes these layer data structures to produce final toolpaths.
- Spiral mode bypasses infill and support, emitting a continuous helix from outlines.

```mermaid
sequenceDiagram
participant Fill as "Fill Generator"
participant Randomizer as "RandomizeStartPoints"
participant Layers as "LayerPathData"
participant Export as "G-code Exporter"
Fill->>Layers : fills[i] = UnIntegerization(fill_result)
alt randomize_start_point enabled
Layers->>Randomizer : RandomizePathStartPoints(fills[i], layer_seed)
Randomizer-->>Layers : Staggered fills
end
Layers->>Export : GenerateGCodePathV2(layer_path_data)
Export-->>Layers : Toolpaths
```

### FDM, SLA, SLS, TDP, and WAAM Workflow Notes
- FDM: Uses FillWithBorder and optional Lua infill; supports plane/tree/honeycomb support patterns; randomize_start_point staggers extrusion seams.
- SLA: Floor generation differs from FDM infill; support configurations include tip diameter and raft thickness.
- SLS: Export pathways exist but are separate from the 2D fill engine; fill concepts apply to powder bed deposition strategies.
- TDP: Binder jetting process with randomize_start_point for staggered deposition seams.
- WAAM: Wire arc additive manufacturing with randomize_start_point for staggered bead start seams.

Configuration references:
- FDM fill types defined in protocol message enums.
- Support configuration fields define behavior for plane, tree, and honeycomb patterns.
- randomize_start_point field available in FDM, TDP, and WAAM pipeline configurations.

### RandomizeStartPoints Implementation Details
The RandomizeStartPoints algorithm provides sophisticated seam randomization with the following key features:

- Arc-length based sampling: Uniform distribution along polygon perimeter using prefix length tables and binary search.
- Edge interpolation: Supports splitting at arbitrary points along edges, not confined to vertices.
- Deterministic reproducibility: Same seed produces identical results across platforms using mt19937_64.
- Separation constraints: Optional minimum distance enforcement between start points of different loops.
- Geometric preservation: Maintains closed form, winding direction, and vertex order while inserting split vertices.

Helper functions:
- EdgeAtArcPosition: Locates the edge containing a given arc-length position.
- LerpPoint: Performs linear interpolation between two points.
- RotateToEdgeStart: Rotates polygon vertices to start at a specified split point.

### Performance Optimization Techniques
**Updated** The polygon fill system incorporates several advanced performance optimization techniques:

#### Branch Prediction Hints
- **[[unlikely] attributes**: Applied to rare condition branches to optimize CPU branch prediction
- **Hot path optimization**: Common execution paths are optimized for typical scenarios
- **Cold path isolation**: Rare error conditions are separated to minimize impact on performance

#### Contract-Based Validation
- **HSBA_PRE macros**: Compile-time contract validation using C++26 contract specifiers
- **Graceful degradation**: Contracts expand to nothing on unsupported compilers
- **Type-safe validation**: Ensures parameter correctness through static analysis

#### Memory and Computation Efficiency
- **Vector reservation**: Pre-allocating memory for known-size collections
- **Early termination**: Breaking loops when further computation is unnecessary
- **Efficient data structures**: Using appropriate containers for different access patterns