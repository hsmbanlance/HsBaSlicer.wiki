# Colored Mesh System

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

The colored mesh system is the per-face colour carrier used by the non-subtractive coating pipeline. It exists outside the shared `IModel` interface so that colour handling does not leak into slicing, support generation, path planning, or any other pipeline. The class reads only formats that can carry per-face colour without adding a new geometry abstraction: Wavefront `.obj` with its `.mtl` library, `.ply` with vertex or face colour properties, and — when the build enables the optional cgltf reader — `.glb` / `.gltf`.

Its purpose is narrow but important: turn an authored surface colour into a palette of ink channels, then answer two questions for every horizontal slice of the part:

- Which XY area at this height belongs to a channel?
- Does a channel merely stand along vertical walls at this height?

The first question produces a mask polygon; the second answers the case where a painted wall reaches a layer but projects no area. Both are needed because a spray gun follows the surface it coats, while an inkjet head needs a raster mask.

This document explains how the data structure is organized, how each supported format is converted into faces plus channel indices, how slab coverage is computed, and how the coating kernel consumes the result.

## Project Structure

The colored mesh implementation lives in one public header and one implementation file under the mesh model module. Its only consumer in the current codebase is the coating pipeline kernel, which loads it lazily when at least one zone names a colour.

```mermaid
graph TB
subgraph "Mesh Model Layer"
CM["ColoredMesh<br/>per-face colour carrier"]
CC["ColorChannel<br/>name + RGB"]
FP["FloatPolygons<br/>2D projection output"]
end
subgraph "Coating Kernel"
CPK["coating_pipeline.hpp/.cpp<br/>RunCoating"]
ZONE["Zone table<br/>height band + colour"]
EXPORT["coating_export<br/>robot program + masks"]
end
subgraph "C ABI Layer"
CABI["coating_pipeline.h/.cpp<br/>HsBaRunCoatingPipeline"]
end
subgraph "Tests"
TEST["colored_mesh_test.cpp"]
end
CC --> CM
CM --> FP
CPK --> CM
CPK --> EXPORT
CABI --> CPK
TEST --> CM
```

## Core Components

### ColorChannel

A single ink channel stores the human-readable name and the normalized diffuse colour. Names come from `.mtl` material blocks; generated names use the `#rrggbb` form produced from the rounded byte value of each component. Colours are clamped to `[0, 1]`, so out-of-range input never corrupts the palette.

| Field | Type | Meaning |
|---|---|---|
| `name` | `std::string` | Material name from `.mtl`, or `#rrggbb` label for formats without named materials |
| `rgb` | `Eigen::Vector3f` | Diffuse colour in `[0, 1]` |

### ColoredMesh

The class holds row-major vertex positions, triangle indices, a per-triangle channel index, and the ordered palette. Faces without colour receive the sentinel `kNoChannel = -1`, which lets a colourless zone behave exactly as before colours existed.

| Member | Purpose |
|---|---|
| `vertices_` | Per-vertex positions in source units |
| `faces_` | Triangle vertex indices |
| `faceChannel_` | Channel index per triangle |
| `channels_` | Ordered palette |
| `fileName_` | Source path for diagnostics |
| `channelFaces_` | Lazily built cache of triangle indices per channel |

Public behaviour falls into four groups:

1. **Loading** — `Load`, `Supports`, `SupportedFormats`.
2. **Palette lookup** — `FindChannel(name)`, `FindChannel(rgb, tolerance)`, `ResolveChannel(spec, tolerance)`, `ChannelColor(channel)`.
3. **Slab queries** — `ChannelSlabFootprint`, `ChannelCrossesSlab`, `ChannelFaces`, `HasColors`, `ChannelCount`.
4. **Transforms** — `Translate`, `Rotate`, `Scale`, `Transform`, `BoundingBox`.

`ChannelFaces` is intentionally cached: a caller walking one channel per coating level should not rescan the whole mesh on every call.

### CoatingOutput

The kernel returns a plain struct rather than throwing for expected pipeline failures. Success, cancellation, elapsed time, layer count, zone count, coat volume, export path, mask directory, and per-channel mask metadata all travel through it. Geometry capture is opt-in and only populated when requested.

| Field | Meaning |
|---|---|
| `success` | Whether the run completed normally |
| `cancelled` | Whether a cancel request stopped the run |
| `total_layers` | Number of coating levels |
| `zone_count` | Zones the part was partitioned into |
| `coat_volume` | Geometric deposit budget in mm³ |
| `export_path` | Written robot program |
| `mask_dir` | Directory holding `layer_%04d.png` masks |
| `color_channel_count` | Ink channels written under `mask_dir` |
| `geometry` | Captured outlines, fills, supports, heights, and path points |

## Architecture Overview

The system has three layers.

1. **Data layer** — `ColoredMesh` owns geometry, faces, and the colour palette. It knows nothing about slicing, robots, or jobs.
2. **Kernel layer** — `RunCoating` orchestrates model loading, zone parsing, slicing, spray path construction, and export. It loads `ColoredMesh` only when a zone names a colour.
3. **C ABI layer** — `HsBaRunCoatingPipeline` validates arguments, bridges progress callbacks, calls the kernel, and converts the native result into malloc-owned strings.

```mermaid
sequenceDiagram
participant Caller as "C API caller"
participant Adapter as "DllHsBaSlicer coating_pipeline.cpp"
participant Kernel as "LibHsBaSlicer RunCoating"
participant Colors as "ColoredMesh"
participant Export as "coating_export"
Caller->>Adapter : HsBaRunCoatingPipeline(config, callback, user_data)
Adapter->>Adapter : Validate config pointer
Adapter->>Kernel : RunCoating(config, hooks)
Kernel->>Kernel : LoadModel or LoadModel(path)
Kernel->>Kernel : ParseZones(zones_json)
alt At least one zone names a colour
Kernel->>Colors : Supports(source)
Kernel->>Colors : Load(source)
Kernel->>Colors : ResolveChannel(zone.color, tolerance)
end
Kernel->>Kernel : SliceLayer per pitch
Kernel->>Kernel : Build spray turns
Kernel->>Export : SaveCoatingProgram(program, output_path)
opt Masks requested
Kernel->>Export : WriteCoatingMasks(masks, zs, mask_dir)
Kernel->>Export : WriteCoatingChannelMasks(channel_masks, zs, mask_dir)
end
Kernel-->>Adapter : CoatingOutput
Adapter-->>Caller : HsBaCoatingPipelineResult_t
```

## Detailed Component Analysis

### Class Design

`ColoredMesh` deliberately does not extend `IModel`. Colour is consumed only by the coating pipeline, so keeping it separate avoids polluting the shared model interface, the geometry pool, and every other pipeline. The class also keeps the cgltf dependency optional: when the build has no cgltf, `Supports` never routes `.glb` / `.gltf` there, and `LoadGltf` becomes a stub that always returns false.

```mermaid
classDiagram
class ColorChannel {
+string name
+Vector3f rgb
}
class ColoredMesh {
+static int kNoChannel
+bool Load(fileName) bool
+static bool Supports(fileName) bool
+static string_view SupportedFormats()
+const MatrixXf& Vertices()
+const MatrixXi& Faces()
+const vector<int>& FaceChannel()
+const vector<int>& ChannelFaces(channel)
+const vector<ColorChannel>& Channels()
+bool HasColors()
+int ChannelCount()
+int FindChannel(name)
+int FindChannel(rgb, tolerance)
+int ResolveChannel(spec, tolerance)
+Vector3f ChannelColor(channel)
+PolygonsD ChannelSlabFootprint(channel, zMin, zMax)
+bool ChannelCrossesSlab(channel, zMin, zMax)
+void Translate(translation)
+void Rotate(rotation)
+void Scale(scale)
+void Transform(transform)
+void BoundingBox(min, max)
+static bool ParseColor(spec, rgb)
-bool LoadObj(path)
-bool LoadPly(path)
-bool LoadGltf(path)
-int AddChannel(name, rgb)
-vector<int> faceChannel_
-vector<ColorChannel> channels_
-vector<vector<int>> channelFaces_
}
ColoredMesh --> ColorChannel : "owns palette"
```

### Format Loading Pipeline

`Load` dispatches by extension after rejecting unsupported files. OBJ uses libigl's OBJ reader plus a hand-written `.mtl` scanner; PLY is scanned manually before calling libigl so the property type divisor can be applied correctly; glTF is handled only when `USE_GLTF` is defined.

```mermaid
flowchart TD
Start(["Load(fileName)"]) --> CheckSupport{"Supports(fileName)?"}
CheckSupport --> |No| ReturnFalse["Return false"]
CheckSupport --> |Yes| Reset["Reset to empty mesh"]
Reset --> DetectFormat{"Extension"}
DetectFormat --> |OBJ| LoadObj["LoadObj"]
DetectFormat --> |GLB/GLTF| LoadGltf["LoadGltf"]
DetectFormat --> |PLY| LoadPly["LoadPly"]
LoadObj --> ObjOk{"Geometry loaded?"}
LoadGltf --> GltfOk{"Triangles present?"}
LoadPly --> PlyOk{"Header parsed and faces present?"}
ObjOk --> |No| ReturnFalse
GltfOk --> |No| ReturnFalse
PlyOk --> |No| ReturnFalse
ObjOk --> |Yes| SetPath["Set fileName_"]
GltfOk --> |Yes| SetPath
PlyOk --> |Yes| SetPath
SetPath --> ReturnTrue["Return true"]
```

#### OBJ + MTL

The OBJ reader triangulates polygons while preserving the original face range, then maps those ranges to material blocks. Material names are lowercased and truncated at the first whitespace to match libigl's `usemtl` tokenization. If a material block has no `kd`, `ka` is used as a fallback. A file with geometry but no `usemtl` still succeeds; it simply carries no colours.

| Step | Behaviour |
|---|---|
| Read vertices, normals, face lists | libigl `readOBJ` |
| Triangulate polygons | `polygon_corners` + `polygons_to_triangles` |
| Collect material blocks | Scan `mtllib` lines and parse `newmtl` / `kd` / `ka` |
| Map faces to materials | `FM` ranges → `channelByPolygon` → `faceChannel_` |
| Missing material | Face gets `kNoChannel` |

#### PLY

PLY loading is split into two phases. First, the header is scanned without libigl so the property type divisor can be determined and malformed headers fail cleanly instead of dereferencing null handles. Second, the full file is read and colour columns are resolved against the header order.

Per-face colour wins over per-vertex colour. When neither is present, the load succeeds but produces no channels.

| Property group | Accepted names |
|---|---|
| Primary | `red`, `green`, `blue` |
| Secondary | `diffuse_red`, `diffuse_green`, `diffuse_blue` |
| Tertiary | `r`, `g`, `b` |

Integer types are divided by 255 unless they are 16-bit, which is divided by 65535. Floating-point types are already normalized.

#### glTF

glTF support is behind `USE_GLTF`. The loader unpacks position and optional `COLOR_0` attributes, walks the scene graph breadth-first, applies the y-up-to-z-up rotation once, and assigns each primitive a channel. A named material becomes a named channel; a nameless material becomes a colour-keyed channel. Vertex colour is the fallback when a primitive has no material.

| Aspect | Detail |
|---|---|
| Up-axis conversion | `(x, y, z) → (x, -z, y)` |
| Primitive filter | Only triangles produce surfaces |
| Attribute lookup | Position attribute 0, color attribute 0 |
| Index handling | Out-of-range indices skip the triangle |
| No cgltf build | `LoadGltf` returns false |

### Slab Coverage Logic

Two complementary functions describe whether a channel participates in a horizontal slab.

`ChannelSlabFootprint` clips each triangle of the channel against `z >= zMin` and `z < zMax`, projects the surviving polygon onto XY, discards degenerate results, and returns the projected polygons. A minimum projected area constant filters clipping noise.

`ChannelCrossesSlab` performs the same per-face z-range test but returns a boolean. It exists because a colour painted on a vertical wall crosses a slab even though its projection has zero area. The coating kernel uses both: if the footprint is empty but the channel crosses the slab, the whole cross-section counts as the inked area.

```mermaid
flowchart TD
Query(["ChannelSlabFootprint(channel, zMin, zMax)"]) --> BoundsCheck{"Valid channel,<br/>faces, and zMax > zMin?"}
BoundsCheck --> |No| Empty["Return empty PolygonsD"]
BoundsCheck --> |Yes| LoopFaces["Loop channel faces"]
LoopFaces --> FaceBounds["Compute min/max Z of triangle"]
FaceBounds --> Intersects{"Intersects slab?"}
Intersects --> |No| NextFace["Next face"]
Intersects --> |Yes| Clip["Clip triangle against zMin and zMax"]
Clip --> Project["Project to XY"]
Project --> Area{"Signed area > threshold?"}
Area --> |No| NextFace
Area --> |Yes| AddPolygon["Add projected polygon"]
AddPolygon --> NextFace
NextFace --> Done(["Return projected polygons"])
```

### Palette Resolution

Three lookup paths exist:

1. `FindChannel(name)` — case-insensitive exact match against the palette.
2. `FindChannel(rgb, tolerance)` — nearest Euclidean distance within tolerance.
3. `ResolveChannel(spec, tolerance)` — try name first, then parse a colour literal.

Colour literals accept `#rrggbb`, `rrggbb`, or one to three numeric components separated by commas, semicolons, or spaces. Values larger than 1 are treated as 0–255. Single-component literals repeat the value across all channels.

### Coating Pipeline Integration

The coating kernel parses zones from JSON, binds colour sources only when needed, slices at the spray pitch, builds conformal spray turns, and exports both the robot program and optional masks.

Key integration points:

- Zone parsing accepts `name`, `offset`, `z_from`, `z_to`, `color`, and `tolerance`. Malformed entries are skipped; only a non-array document fails.
- `BindColorSources` throws if a zone names a colour but no colour source is set, if the source extension is unsupported, if loading fails, or if the source has no colours.
- Spray turns resample the outer contour of the coated envelope into a fixed number of samples per revolution and ramp height so consecutive levels join into one continuous helix.
- Coat volume is accumulated as the difference between the offset envelope area and the part area, multiplied by the pitch.
- Mask directories live next to the robot program under `<stem>_masks`; per-channel directories sit alongside the parent stack.

```mermaid
flowchart TD
Start(["RunCoating"]) --> Load["Load model from name or path"]
Load --> HeightCheck{"Height > 0?"}
HeightCheck --> |No| Fail["InvalidArgumentError"]
HeightCheck --> |Yes| Zones["ParseZones"]
Zones --> WantColors{"Any zone names a colour?"}
WantColors --> |Yes| Bind["BindColorSources"]
WantColors --> |No| Pitch["Compute pitch and total layers"]
Bind --> Pitch
Pitch --> Slice["ParallelForLayers: SliceLayer"]
Slice --> Spray["Build spray turns per zone"]
Spray --> Volume["Accumulate coat volume"]
Volume --> Preview{"capture_geometry?"}
Preview --> |Yes| Capture["Fill geometry.outlines/fills/path_xyz"]
Preview --> |No| Export
Capture --> Export["SaveCoatingProgram"]
Export --> Masks{"Masks requested?"}
Masks --> |Yes| WriteMasks["WriteCoatingMasks + WriteCoatingChannelMasks"]
Masks --> |No| Result
WriteMasks --> Result["Return CoatingOutput"]
```

### C ABI Contract

The C layer exposes default configuration creation, synchronous and asynchronous execution, and result freeing. Asynchronous runs delegate to the job machinery; the completion callback receives a borrowed copy that the job releases, so callers must not call `HsBaFreeCoatingPipelineResult` on it. Synchronous runs return a malloc-owned result that the caller must free.

| Function | Responsibility |
|---|---|
| `HsBaCreateDefaultCoatingConfig` | Return default `HsBaCoatingPipelineConfig_t` |
| `HsBaRunCoatingPipeline` | Validate, wrap hooks, call kernel, convert result |
| `HsBaRunCoatingPipelineAsync` | Submit legacy job with async thunk |
| `HsBaFreeCoatingPipelineResult` | Free `output_path`, `error_message`, `mask_dir` |

## Dependency Analysis

`ColoredMesh` depends on Eigen matrices, the 2D polygon type used for projections, and format-specific readers. The coating kernel depends on the mesh slice topology builder, the coating exporter, model preprocessing helpers, and parallel layer iteration. The C ABI depends on the kernel header, geometry store, and job control.

```mermaid
graph LR
ColoredMesh["ColoredMesh"]
Eigen["Eigen matrices"]
FloatPolygons["FloatPolygons"]
Igl["libigl OBJ/PLY"]
Cgltf["cgltf (optional)"]
CoatingKernel["coating_pipeline kernel"]
CoatingExport["coating_export"]
MeshSlice["mesh_slice"]
CAbi["DllHsBaSlicer coating_pipeline"]
GeometryStore["geometry_store"]
JobControl["job_control"]
ColoredMesh --> Eigen
ColoredMesh --> FloatPolygons
ColoredMesh --> Igl
ColoredMesh --> Cgltf
CoatingKernel --> ColoredMesh
CoatingKernel --> CoatingExport
CoatingKernel --> MeshSlice
CAbi --> CoatingKernel
CAbi --> GeometryStore
CAbi --> JobControl
```

## Performance Considerations

Several design choices reduce repeated work:

- **Channel face cache.** `ChannelFaces` builds the per-channel triangle list once and reuses it. Callers iterating one channel per level avoid rescanning the mesh.
- **Lazy colour loading.** `BindColorSources` is called only when at least one zone names a colour. A colourless run pays no loading cost.
- **Early slab rejection.** `ChannelSlabFootprint` skips triangles whose z-range does not intersect the slab before allocating or clipping.
- **Minimum area filter.** Projected polygons smaller than the configured threshold are discarded as clipping noise.
- **Parallel slicing.** Levels are sliced through `ParallelForLayers`, with cooperative cancellation checked between batches.
- **Resampled turns.** The silhouette is resampled to a fixed sample count per revolution, avoiding arbitrary vertex density from the source mesh.

The dominant costs are format parsing for large meshes, per-level slicing, and mask writing. Coat volume accumulation and channel mask union operations scale with the number of levels and zones rather than with the raw triangle count, since they operate on integerized 2D contours.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

Common failure modes and their causes:

| Symptom | Likely cause | Where it is reported |
|---|---|---|
| `Load` returns false | Extension not supported, file unreadable, or geometry missing | `Load` |
| `Supports` returns false | File extension is not OBJ, PLY, or enabled glTF | `Supports` |
| Zone colour rejected | Colour source missing, unsupported, empty, or colour not found | `BindColorSources` |
| No spray pass built | Zones cover no cross-section of the part | `RunPipeline` |
| Mask write fails | Output directory cannot be created or image writer fails | `RunPipeline` |
| Cancelled run | Cancel flag set during slicing or zone loop | `CancelledError` |
| Foreign exception at C boundary | Backend threw something other than the pipeline error taxonomy | `HsBaRunCoatingPipeline` catch block |

The test suite verifies OBJ+MTL channel resolution, bounding box computation, horizontal coverage area, vertical-only colour presence, and out-of-slab rejection. These cases are useful references when diagnosing unexpected mask or coverage behaviour.

## Conclusion

The colored mesh system isolates per-face colour from the shared model interface and delivers exactly what the coating pipeline needs: a palette, fast channel lookups, and reliable slab coverage queries. It supports the formats that realistically carry colour, keeps optional dependencies behind a compile-time guard, and integrates with the coating kernel through a small, explicit contract. The coating kernel then turns that colour information into robot programs, per-level masks, and per-channel mask stacks while preserving backward compatibility for colourless runs.

[No sources needed since this section summarizes without analyzing specific files]