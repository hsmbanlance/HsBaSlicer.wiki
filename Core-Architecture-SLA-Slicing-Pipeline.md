# SLA Slicing Pipeline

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
This document explains the SLA Slicing Pipeline, a C/C++ library that converts 3D models into layer images and packaging for resin (SLA/DLP/LCD) printing. The pipeline provides:
- A stable C API for synchronous and asynchronous execution
- Model preprocessing and slicing to 2D contours
- Floor/raft generation with optional Lua customization
- Support generation with built-in or Lua-driven strategies
- Export to a zip archive containing configuration JSON and per-layer images

The design emphasizes modularity, configurability, and extensibility via Lua scripts for floor, support, and export logic.

## Project Structure
At a high level, the SLA pipeline is exposed through a C interface in DllHsBaSlicer and implemented by composing LibHsBaSlicer modules for preprocessing, slicing, floor generation, support generation, and export.

```mermaid
graph TB
subgraph "C API"
A["DllHsBaSlicer/sla_pipeline.h"]
B["DllHsBaSlicer/sla_pipeline.cpp"]
end
subgraph "LibHsBaSlicer"
C["Preprocess/model_preprocess.hpp"]
D["Slice/mesh_slice.hpp"]
E["Floor/sla_floor.hpp"]
F["Floor/sla_floor.cpp"]
G["Support/* (ISupport, SlaSupport, Config)"]
end
subgraph "Geometry & Base"
H["2D/FloatPolygons.hpp"]
I["base/IModel.hpp"]
end
subgraph "Samples"
J["samples/SLA/main.cpp"]
end
A --> B
B --> C
B --> D
B --> E
B --> G
E --> F
F --> H
C --> I
D --> I
J --> A
```

## Core Components
- C API surface:
  - Configuration struct covering model, slice, exposure, lift/retract, floor/raft, support, Lua hooks, and output image settings
  - Result struct with success flag, total layers, exported path, error message, and elapsed time
  - Progress and result callbacks for async usage
  - Functions to create default config, run sync/async pipeline, and free results
- Internal pipeline orchestration:
  - Builds internal config from C struct
  - Executes stages: Preprocess -> Slice -> Floor -> Support -> Export
  - Emits progress updates and timing
- Floor/raft module:
  - Computes footprint using convex/concave hull options
  - Generates border loops and fill patterns
  - Supports Lua-based custom floor generation
  - Renders polygons to images and packages them into a zip
- Support module:
  - Abstract ISupport interface with default all-layers generator
  - SLA sacrificial support implementation using overhang detection and point sampling
- Geometry primitives:
  - Double-precision polygon types and operations (union, difference, offset, etc.)
- Model abstraction:
  - IModel interface for loading, transforming, querying bounding box/volume, and mesh access

## Architecture Overview
The SLA pipeline composes several subsystems behind a simple C API. Internally it uses coroutines to drive stage progression and progress reporting.

```mermaid
sequenceDiagram
participant App as "Application"
participant API as "C API (sla_pipeline)"
participant Pipe as "Pipeline Orchestrator"
participant Prep as "Preprocess"
participant Slice as "Mesh Slice"
participant Floor as "Floor/Raft"
participant Supp as "Support"
participant Export as "Export (ImagesPath)"
App->>API : HsBaRunSlaPipeline(config, progress_cb, user_data)
API->>Pipe : BuildSlaConfig() + RunSlaPipelineAsync()
Pipe->>Prep : LoadModel(name/path)
Prep-->>Pipe : IModel*
Pipe->>Slice : UnSafeSlice(z) loop over layers
Slice-->>Pipe : PolygonsD outlines
Pipe->>Floor : GenerateFloorRaft(bottom_layer)
Floor-->>Pipe : PolygonsD floor
Pipe->>Supp : GenerateAllSlaSupport(outlines) or Lua
Supp-->>Pipe : vector<PolygonsD> supports
Pipe->>Export : SaveSlaPackage(pkg, zip_path)
Export-->>Pipe : bool ok
Pipe-->>API : InternalSlaResult
API-->>App : HsBaSlaPipelineResult_t
```

## Detailed Component Analysis

### C API Surface and Orchestration
- Configuration fields include model paths, slice heights, exposure/lift parameters, floor/raft geometry, support thresholds and pattern, Lua script/function names, and output image format/size.
- Sync entry builds an internal config, runs a coroutine-based pipeline, and returns a C-compatible result.
- Async entry wraps the same pipeline and invokes a completion callback with the result.
- Memory ownership: exported strings in the result must be freed by the caller via the provided free function.

```mermaid
classDiagram
class HsBaSlaPipelineConfig {
+string model_name
+string model_path
+float layer_height
+float first_layer_height
+float bottom_exposure_time
+float normal_exposure_time
+float bottom_lift_distance
+float lift_distance
+float lift_speed
+float retract_speed
+float floor_raft_offset
+float floor_border_width
+float floor_fill_spacing
+float floor_fill_angle
+int floor_border_count
+bool floor_use_convex_hull
+bool enable_support
+float overhang_angle
+float support_gap
+float support_diameter
+float support_density
+int support_pattern
+string support_lua_script
+string support_lua_func
+string floor_lua_script
+string floor_lua_func
+string export_lua_script
+string export_lua_func
+string output_path
+string image_type
+int image_width
+int image_height
}
class HsBaSlaPipelineResult {
+bool success
+int total_layers
+string export_path
+string error_message
+double elapsed_seconds
}
class C_API {
+CreateDefaultSlaConfig()
+RunSlaPipeline(config, progress_cb, user_data)
+RunSlaPipelineAsync(config, progress_cb, user_data, result_cb, result_ud)
+FreeSlaPipelineResult(result)
}
C_API --> HsBaSlaPipelineConfig : "reads"
C_API --> HsBaSlaPipelineResult : "returns"
```

### Preprocessing and Slicing
- Preprocessing loads a model into a pool and exposes transforms and metadata (bounding box, volume).
- Slicing produces double-precision polygons per layer; unsafe slicing is normalized to clean polygons for downstream use.

```mermaid
flowchart TD
Start(["Start"]) --> Load["LoadModel(name, path)"]
Load --> Valid{"Model loaded?"}
Valid --> |No| Error["Set error and return"]
Valid --> |Yes| Info["GetModelInfo() bbox/volume"]
Info --> Layers["Compute total layers from height and first layer height"]
Layers --> Loop["For each layer z: UnSafeSlice(model, z)"]
Loop --> Normalize["NormalizeUnSafePolygons()"]
Normalize --> Out(["Layer outlines"])
```

### Floor/Raft Generation
- Footprint computation can use convex hull, concave hull simulation, or direct footprint.
- Border loops are generated by composite offsets; interior fill uses zigzag fill at configured spacing and angle.
- Lua integration allows custom floor generation by passing bottom layer polygons and a config table.

```mermaid
flowchart TD
In(["Bottom layer Polygons"]) --> Footprint["ComputeFootprint()<br/>convex/concave/direct"]
Footprint --> Outer["Offset outward by raft_offset + border_width"]
Outer --> Borders["Generate border loops<br/>composite inward offsets"]
Outer --> FillRegion["Carve interior region<br/>offset by border_width * border_count"]
FillRegion --> Zigzag["ZigzagFill(fill_region, spacing, angle)"]
Borders --> Merge["Merge borders + fill"]
Zigzag --> Merge
Merge --> Out(["Floor Polygons"])
```

### Support Generation
- Abstract ISupport defines a single-layer generator and a default all-layers iterator.
- SLA sacrificial support detects overhangs between consecutive layers, applies gap, samples points on a grid within gapped regions, and unions small circles to form support cross-sections.

```mermaid
classDiagram
class ISupport {
<<interface>>
+Generate(current_layer, prev_layer, layer_height, config) PolygonsD
+GenerateAll(layers, config) vector<PolygonsD>
}
class SlaSacrificialSupport {
+Generate(current_layer, prev_layer, layer_height, sla_config) PolygonsD
-SampleSupportPoints(overhang, tip_radius, spacing) PolygonsD
}
ISupport <|-- SlaSacrificialSupport
```

### Export and Packaging
- The pipeline renders polygons to images (PNG/JPG/SVG), writes a configuration JSON, and packages everything into a zip.
- Both built-in and Lua-customized export are supported.

```mermaid
sequenceDiagram
participant Pipe as "Pipeline"
participant Floor as "Floor Module"
participant Img as "RenderToBuffer()"
participant Zip as "ImagesPath.Save()"
Pipe->>Floor : RenderPolygonsToImage(layer_polys, width, height, ext)
Floor->>Img : ToImage(polys, w, h, pixel_size, tmp_path)
Img-->>Floor : file bytes
Floor-->>Pipe : image buffer
Pipe->>Zip : AddImage("layers/layer_i.ext", buffer)
Pipe->>Zip : AddImage("floor/floor_raft.ext", buffer)
Pipe->>Zip : AddImage("supports/layer_i.ext", buffer)
Pipe->>Zip : Save(output_zip)
```

### Usage Examples
- The sample demonstrates basic usage, custom parameters, Lua customization, and async execution. It shows how to set model paths, process/exposure parameters, floor/support options, and handle results.

## Dependency Analysis
Key dependencies and relationships:
- C API depends on internal orchestrator which composes preprocess, slice, floor, support, and export modules.
- Floor and support modules rely on 2D polygon operations and integerization utilities.
- Model abstraction decouples geometry backends from the pipeline.

```mermaid
graph LR
API["C API (sla_pipeline)"] --> ORCH["Orchestrator (RunSlaPipelineAsync)"]
ORCH --> PREP["Preprocess (LoadModel/GetModel)"]
ORCH --> SLICE["Slice (UnSafeSlice + Normalize)"]
ORCH --> FLOOR["Floor (GenerateFloorRaft + Lua)"]
ORCH --> SUPP["Support (ISupport + SlaSacrificialSupport)"]
ORCH --> EXPORT["Export (SaveSlaPackage)"]
FLOOR --> GEO["2D FloatPolygons"]
SUPP --> GEO
PREP --> MODEL["IModel"]
SLICE --> MODEL
```

## Performance Considerations
- Layer count calculation scales linearly with model height divided by layer thickness; ensure reasonable layer heights to avoid excessive layers.
- Slicing iterates per layer; consider batching or parallelization if extending the pipeline.
- Floor and support generation involve polygon offsets and fills; large footprints increase computational cost.
- Image rendering occurs per layer; choose appropriate image dimensions and formats to balance quality and size.
- Use async mode to keep UI responsive while processing long jobs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Model load failures: verify model name/path and supported formats; check error messages returned in the result.
- Invalid model height: ensure non-zero Z extent; adjust first layer height and layer height to produce at least one layer.
- Empty slices or supports: confirm overhang threshold, support gap, and diameter values; inspect intermediate outputs if available.
- Export failures: validate output path permissions and disk space; ensure image extension matches renderer capabilities.
- Lua errors: confirm script paths and function names exist; review Lua runtime errors reported during script load/call.

## Conclusion
The SLA Slicing Pipeline offers a robust, configurable, and extensible solution for generating resin-print-ready layer data. Its modular architecture separates concerns across preprocessing, slicing, floor/raft generation, support creation, and packaging, while providing both synchronous and asynchronous interfaces and Lua hooks for customization.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary
- Configuration: model, slice, exposure/lift, floor/raft, support, Lua hooks, output image settings
- Results: success, total layers, exported path, error message, elapsed seconds
- Callbacks: progress percent/stage, async result delivery