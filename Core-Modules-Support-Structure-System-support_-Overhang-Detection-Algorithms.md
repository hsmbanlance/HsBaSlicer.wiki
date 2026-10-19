# Overhang Detection Algorithms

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
This document explains the Overhang Detection system used by HsBaSlicer to identify regions that require support structures between adjacent layers. It focuses on the mathematical algorithms, geometric operations, and integration points for both FDM and SLA workflows. The detector computes overhang areas using layer height and an angle threshold, then supports downstream generators (plane, tree, honeycomb, sacrificial) produce per-layer support cross-sections.

## Project Structure
The overhang detection logic is implemented in a small, focused module under the support directory. It exposes:
- A core detector class for computing overhang polygons from two adjacent layers.
- A shared configuration structure for all support generators.
- Multiple generator implementations (FDM plane/tree/honeycomb, SLA sacrificial).
- A Lua-based custom generator interface.
- Library APIs that select and run the appropriate generator based on configuration.

```mermaid
graph TB
OD["OverhangDetector<br/>Compute overhang polygons"] --> FDMS["FdmPlaneSupport / FdmTreeSupport / FdmHoneycombSupport"]
OD --> SLAS["SlaSacrificialSupport"]
OD --> LS["LuaSupport"]
CFG["SupportConfig<br/>overhang_angle_threshold, layer_height, ..."] --> OD
CFG --> FDMS
CFG --> SLAS
API["LibHsBaSlicer API<br/>GenerateFdmSupport / GenerateAllFdmSupport"] --> FDMS
LUA["LuaAdapter<br/>Support.detect_overhang / Support.generate"] --> OD
```

## Core Components
- OverhangDetector: Computes overhang regions between current and previous layer contours using difference and erosion with a bridge distance derived from layer height and angle threshold.
- SupportConfig: Shared parameters including overhang angle threshold, layer height, gap, diameter, density, pattern, and geometry-specific options.
- ISupport: Abstract interface for per-layer support generators.
- FDM generators: Plane (columns), Tree (branch tips), Honeycomb (hexagonal fill).
- SLA generator: Sacrificial thin columns sampled from overhang regions.
- LuaSupport: Custom scriptable generator exposing polygon helpers and built-in Support functions.

Key responsibilities:
- Detect overhangs mathematically via 2D polygon operations.
- Provide consistent configuration across FDM and SLA pipelines.
- Expose detection and generation through C++ and Lua interfaces.

## Architecture Overview
The overhang detection pipeline integrates into both FDM and SLA workflows:
- Layer contours are passed to a generator.
- Generators call OverhangDetector to compute overhang polygons.
- Generators apply gap and pattern-specific geometry to produce support cross-sections.
- LibHsBaSlicer API selects the generator based on configuration.
- Lua scripts can replace or augment built-in behavior.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant API as "LibHsBaSlicer API"
participant Gen as "ISupport Generator"
participant OD as "OverhangDetector"
participant Clipper as "Clipper2Lib"
Caller->>API : GenerateFdmSupport(current_layer, prev_layer, layer_height, config)
API->>Gen : Generate(...)
Gen->>OD : Detect(current_layer, prev_layer, layer_height, angle)
OD->>Clipper : Difference(current - prev)
OD->>Clipper : Offset(-bridge) erosion
OD-->>Gen : overhang polygons
Gen->>Clipper : Offset(gap), Inflate(pattern)
Gen-->>API : support polygons
API-->>Caller : support polygons
```

## Detailed Component Analysis

### OverhangDetector: Mathematics and Geometry
- Angle-to-distance conversion:
  - Maximum horizontal bridge distance = layer_height / tan(angle_rad).
  - Angles >= 90 degrees imply no overhang; angles <= 0 degrees treat everything as overhang.
- Geometric workflow:
  - Compute difference between current and previous layers to find unsupported regions.
  - If no difference exists, return empty.
  - Erode the difference by max_bridge distance using negative offset to filter small bridges.
  - Return eroded polygons as overhang regions requiring support.

```mermaid
flowchart TD
Start(["Detect Entry"]) --> CheckPrev{"prev_layer empty?"}
CheckPrev --> |Yes| ReturnCurrent["Return current_layer"]
CheckPrev --> |No| Diff["Difference(current - prev)"]
Diff --> EmptyDiff{"diff empty?"}
EmptyDiff --> |Yes| ReturnEmpty["Return {}"]
EmptyDiff --> |No| Bridge["max_bridge = layer_height / tan(angle)"]
Bridge --> BridgeZero{"max_bridge <= 0?"}
BridgeZero --> |Yes| ReturnDiff["Return diff"]
BridgeZero --> |No| Erode["Offset(diff, -bridge)"]
Erode --> EmptyEroded{"eroded empty?"}
EmptyEroded --> |Yes| ReturnEmpty
EmptyEroded --> |No| ReturnEroded["Return eroded"]
```

Complexity considerations:
- Polygon difference and offset operations depend on the number of vertices and complexity of shapes.
- Integerization before offset improves numerical stability but adds conversion overhead.

### SupportConfig: Parameters and Defaults
Shared configuration fields include:
- overhang_angle_threshold: default 45.0 degrees.
- layer_height: default 0.2 mm.
- support_gap: default 0.5 mm.
- support_diameter: default 2.0 mm.
- support_density: default 0.3.
- support_pattern: 0=Plane, 1=Tree, 2=Honeycomb.
- Additional geometry-specific fields for tree and honeycomb patterns.

FDM and SLA extend this base with specialized fields such as interface layers, tip diameter, and raft thickness.

### FDM Support Generators
- FdmPlaneSupport:
  - Uses overhang regions, applies gap, inflates by half support diameter to create column cross-sections.
- FdmTreeSupport:
  - Samples branch tips within overhang region at spacing proportional to support diameter, unions circles.
- FdmHoneycombSupport:
  - Generates hexagonal cells across bounding box, intersects with overhang region.

```mermaid
classDiagram
class ISupport {
+Generate(current_layer, prev_layer, layer_height, config) PolygonsD
+GenerateAll(layers, config) vector<PolygonsD>
}
class FdmPlaneSupport {
+Generate(...)
}
class FdmTreeSupport {
+Generate(...)
-GenerateBranches(overhang, layer_height, config)
}
class FdmHoneycombSupport {
+Generate(...)
-GenerateHoneycomb(overhang, config)
}
class OverhangDetector {
+Detect(...)
+MaxBridgeDistance(layer_height, angle_deg)
}
FdmPlaneSupport --> ISupport : "implements"
FdmTreeSupport --> ISupport : "implements"
FdmHoneycombSupport --> ISupport : "implements"
FdmPlaneSupport --> OverhangDetector : "uses"
FdmTreeSupport --> OverhangDetector : "uses"
FdmHoneycombSupport --> OverhangDetector : "uses"
```

Implementation notes:
- All FDM generators first detect overhangs, apply gap via negative offset, then inflate or sample according to pattern.
- Tree and honeycomb strategies use sampling grids and geometric intersections.

### SLA Support Generator
- SlaSacrificialSupport:
  - Detects overhangs, applies gap, samples circular support points at spacing derived from support diameter.
  - Uses small tip diameter for easy removal and unions circles to form support cross-sections.

```mermaid
sequenceDiagram
participant Gen as "SlaSacrificialSupport"
participant OD as "OverhangDetector"
participant Clipper as "Clipper2Lib"
Gen->>OD : Detect(current_layer, prev_layer, layer_height, angle)
OD-->>Gen : overhang polygons
Gen->>Clipper : Offset(-gap)
Gen->>Gen : SampleSupportPoints(tip_radius, spacing)
Gen->>Clipper : Union(circles)
Gen-->>Gen : support polygons
```

### Lua Integration
- LuaSupport:
  - Provides a scriptable environment with polygon helpers and Support module functions.
  - Supports inline scripts or file-based scripts, optional function name.
- LuaAdapter:
  - Exposes Support.generate and Support.detect_overhang to Lua scripts.
  - Translates between Lua tables and C++ polygon types.

```mermaid
sequenceDiagram
participant Script as "Lua Script"
participant LEnv as "LuaSupport"
participant Adapter as "LuaAdapter"
participant OD as "OverhangDetector"
Script->>LEnv : generate()
LEnv->>Adapter : Support.detect_overhang(current_layer, prev_layer, layer_height, angle)
Adapter->>OD : Detect(...)
OD-->>Adapter : overhang polygons
Adapter-->>Script : overhang polygons
Script->>LEnv : generate_support()
LEnv->>Adapter : Support.generate(generator, current_layer, prev_layer, layer_height, config)
Adapter-->>Script : support polygons
```

## Dependency Analysis
- OverhangDetector depends on 2D polygon operations (difference, offset) provided by Clipper2Lib wrappers.
- FDM and SLA generators depend on OverhangDetector and Clipper2Lib for gap application and pattern generation.
- LuaSupport depends on Lua runtime and LuaAdapter for polygon manipulation and Support module exposure.
- LibHsBaSlicer API selects generator implementation based on configuration.

```mermaid
graph LR
OD["OverhangDetector"] --> Clipper["Clipper2Lib"]
FDM["Fdm*Support"] --> OD
SLA["SlaSacrificialSupport"] --> OD
LUA["LuaSupport"] --> ADP["LuaAdapter"]
ADP --> OD
API["LibHsBaSlicer API"] --> FDM
API --> SLA
```

## Performance Considerations
- Use integerization before offset operations to improve numerical stability and performance.
- Avoid unnecessary conversions between floating-point and integer polygon representations.
- For large models:
  - Prefer sparse sampling strategies (tree/honeycomb) to reduce union/intersection costs.
  - Tune support_diameter and spacing to balance coverage and computational load.
- Early exits when overhang regions are empty or fully covered reduce downstream work.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- No supports generated:
  - Verify overhang_angle_threshold is set appropriately (e.g., 45 degrees).
  - Ensure layer_height matches slicing settings.
  - Confirm prev_layer is not empty for non-first layers.
- Excessive supports:
  - Increase overhang_angle_threshold to reduce sensitivity.
  - Adjust support_gap to avoid overly aggressive inflation.
- Missing supports in complex geometries:
  - Check that difference operation returns non-empty polygons.
  - Validate that erosion does not eliminate small overhangs unintentionally.
- Lua script errors:
  - Inspect error messages from LuaSupport load/runtime exceptions.
  - Ensure Support.detect_overhang and Support.generate are called with correct argument types.

## Conclusion
The Overhang Detection system in HsBaSlicer combines simple yet robust mathematics with efficient 2D polygon operations to identify regions needing support. It integrates seamlessly with FDM and SLA workflows, offering multiple generator strategies and extensibility via Lua scripting. Proper configuration of angle thresholds, layer heights, and geometric parameters ensures reliable support generation across diverse model complexities.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Examples
- FDM example (C++):
  - Set overhang_angle_threshold, layer_height, support_density, and support_pattern.
  - Call GenerateAllFdmSupport with layer contours.
- SLA example (Lua):
  - Use Support.detect_overhang to get overhang regions.
  - Configure Support.default_config(), adjust fields like support_gap and support_diameter.
  - Call Support.generate to obtain support polygons.