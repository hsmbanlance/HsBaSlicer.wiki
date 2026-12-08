# Machine Pipeline Sample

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
This document explains the MACHINE and COATING post-processing pipeline sample: subtractive machining (grind/mill) and non-subtractive coating (paint/plating/inkjet). It focuses on how the two new pipeline kinds are layered as a Lib kernel plus a Dll C ABI, how their configuration and results are wired through `pipelinetypes`, and how the provided sample program exercises both synchronous and asynchronous entry points.

The design keeps all stage logic in `LibHsBaSlicer` kernels and restricts `DllHsBaSlicer` to argument validation, callback bridging, result marshalling, geometry snapshot registration, and async job submission. The MACHINE pipeline produces 2.5D tool paths; the COATING pipeline produces a robot program plus optional per-level masks.

## Project Structure
The machine/coating sample spans three layers:

- Kernel layer (`LibHsBaSlicer/Pipeline`) — orchestrates model loading, alignment/remeshing or zone partitioning, level slicing, path generation, export, progress reporting, cancellation, and geometry capture.
- C ABI layer (`DllHsBaSlicer`) — exposes `HsBaCreateDefault*Config`, synchronous run, asynchronous run, and result free for each kind.
- Types layer (`pipelinetypes/pipeline_types.h`) — defines enums, config structs, result structs, default initializers, and the `HsBaPipelineKind` enum that includes `HSBA_PIPELINE_MACHINE` and `HSBA_PIPELINE_COATING`.

```mermaid
graph TB
subgraph "Kernel"
MK["Machine kernel<br/>RunMachine"]
CK["Coating kernel<br/>RunCoating"]
end
subgraph "C ABI"
MA["HsBaRunMachinePipeline / Async"]
CA["HsBaRunCoatingPipeline / Async"]
end
subgraph "Types"
PT["HsBaMachinePipelineConfig_t / Result_t"]
PC["HsBaCoatingPipelineConfig_t / Result_t"]
PK["HsBaPipelineKind<br/>MACHINE = 9<br/>COATING = 10"]
end
subgraph "Sample"
SM["samples/Machine/main.cpp"]
end
SM --> MA
SM --> CA
MA --> MK
CA --> CK
MK --> PT
CK --> PC
PT --> PK
PC --> PK
```

## Core Components
Two independent pipeline kinds extend the existing kind table at the tail:

| Kind | Enum | Wire name | Purpose | Primary inputs | Primary outputs |
|---|---|---|---|---|---|
| Subtractive post-processing | `HSBA_PIPELINE_MACHINE = 9` | `machine` | Grind/mill a printed part using target CAD and an optional measured point cloud | `model_name`/`model_path`, optional `scan_name`/`scan_path` | Tool-path file (`.nc`), planned removal volume, layer count |
| Coating post-processing | `HSBA_PIPELINE_COATING = 10` | `coating` | Paint, plate, or inkjet colour without removing material | `model_name`/`model_path`, optional `zones_json`, optional `color_source_path` | Robot program text, optional mask directory, coat volume budget |

Both kinds share the same contract shape: a `struct_size`-guarded config, a progress callback, a cooperative cancel flag, and a result with `success`, `total_layers`, `output_path`, `error_message`, `elapsed_seconds`, and a `geometry_id` when `capture_geometry` is enabled.

Key defaults from the inline initializers:

- MACHINE: `stock_allowance = 0.2`, `layer_height = 0.3`, `cutter_diameter = 6.0`, `stepover = 2.0`, `strategy = HSBA_MACHINE_RING`, `axis = HSBA_MACHINE_AXIS_Z`, `voxel_size = 0.0`, `outlier_k = 0`.
- COATING: `mode = HSBA_COAT_PAINT`, `coat_thickness = 0.02`, `spray_pitch = 4.0`, `spray_standoff = 20.0`, `spray_axis = HSBA_MACHINE_AXIS_Z`, `samples_per_turn = 64`, `export_mask_images = 1`.

## Architecture Overview
The architecture follows the established Kernel + C ABI split. Kernels expose native functions returning rich output structs; Dll adapters translate between C callbacks and C++ lambdas, copy strings into malloc-owned buffers, register geometry snapshots, and submit async jobs.

```mermaid
sequenceDiagram
participant Host as "Host application"
participant Dll as "DllHsBaSlicer adapter"
participant Kernel as "LibHsBaSlicer kernel"
participant IO as "Model pool / exporters"
Host->>Dll : HsBaRunMachinePipeline(config, callback, user_data)
Dll->>Dll : Validate config, build Hooks
Dll->>Kernel : RunMachine(cfg, hooks)
Kernel->>IO : LoadModel / ResolveScan
Kernel->>Kernel : Align, Remesh, Stock, Toolpath
Kernel-->>Dll : MachineOutput
Dll->>Dll : ToCResult, CaptureLayerGeometry
Dll-->>Host : HsBaMachinePipelineResult_t
```

For the coating pipeline, the sequence is analogous but uses `RunCoating` and `ToCResult` for the coating result.

```mermaid
sequenceDiagram
participant Host as "Host application"
participant Dll as "DllHsBaSlicer adapter"
participant Kernel as "LibHsBaSlicer kernel"
participant Export as "Coating exporter"
Host->>Dll : HsBaRunCoatingPipeline(config, callback, user_data)
Dll->>Dll : Validate config, build Hooks
Dll->>Kernel : RunCoating(cfg, hooks)
Kernel->>Kernel : LoadModel, Zone, Slice, Spray
Kernel->>Export : SaveCoatingProgram + WriteCoatingMasks
Kernel-->>Dll : CoatingOutput
Dll->>Dll : ToCResult, CaptureLayerGeometry
Dll-->>Host : HsBaCoatingPipelineResult_t
```

## Detailed Component Analysis

### MACHINE pipeline kernel
The MACHINE kernel implements subtractive post-processing. Its planning frame rotates the chosen axis onto +Z so a single slicing primitive serves X/Y/Z orientations. The measured scan is used only to locate where material exists; the final program stays tied to the CAD datum by mapping passes back into the part frame.

Core stages:

1. **LoadModel** — resolve `model_name` or `model_path`; fail if neither is present.
2. **Align** — optionally filter outliers under a private key, then rotate the CAD copy so the requested axis aligns with +Z.
3. **Remesh** — rebuild the scan into a mesh when available; otherwise plan only the nominal allowance band.
4. **Stock and Toolpath** — slice both topologies, compute the removal band, shrink it by the cutter radius, tile rings or zigzag passes, and accumulate preview outlines.
5. **WriteFile** — write the tool path and, when requested, capture per-level geometry.

```mermaid
flowchart TD
Start(["RunMachine"]) --> Load["Resolve target model"]
Load --> Scan{"Scan supplied?"}
Scan --> |Yes| Filter["Optional outlier filtering"]
Scan --> |No| Rotate["Rotate CAD onto +Z"]
Filter --> Rotate
Rotate --> Topo["Build slice topologies"]
Topo --> Levels["ParallelForLayers: slice, band, tiling"]
Levels --> AnyPass{"Any pass generated?"}
AnyPass --> |Yes| Write["SaveMachinePath"]
AnyPass --> |No| Success["Success with zero layers"]
Write --> Done(["Return MachineOutput"])
Success --> Done
```

Important implementation details:

- Pool keys owned by the run include target, scan, filtered scan, stock mesh, and rotated CAD. They are removed on every exit path.
- Stepover is clamped to the tool radius and floored at 0.001 mm.
- When no scan is present, the nominal allowance band is still machined, which makes the pipeline useful for reworking known-good prints.
- Progress percentages move from 0 through model load, alignment, remesh, stock computation, toolpath generation, and export.
- Cancellation is cooperative via `cancel_flag`; cancelled runs set `cancelled = true` and prefix the error message with `Cancelled:`.

### COATING pipeline kernel
The COATING kernel performs non-subtractive post-processing. It partitions the part into height-bounded zones, slices at the spray pitch, builds conformal gun paths, and exports a robot program plus optional masks. Plating grows the part by the coat thickness; paint and inkjet modes do not remove material.

Core stages:

1. **LoadModel** — resolve `model_name` or `model_path`; fail if neither is present.
2. **Zone** — parse `zones_json`; fall back to one zone spanning the whole part. If any zone names a colour, bind the colour source and resolve channels.
3. **Slice** — slice levels at the spray pitch in parallel.
4. **Spray** — for each zone, offset the contour by coat thickness and standoff, resample the outer silhouette into a rising helix, accumulate masks, and compute the geometric coat volume.
5. **Export** — write the robot program; if masks were requested, write per-level masks and per-channel directories.

```mermaid
flowchart TD
Start(["RunCoating"]) --> Load["Resolve part model"]
Load --> Axis["Rotate approach axis onto +Z"]
Axis --> Zones["Parse zones_json"]
Zones --> Colors{"Any coloured zone?"}
Colors --> |Yes| Bind["Bind color source and resolve channels"]
Colors --> |No| Slice
Bind --> Slice["ParallelForLayers: slice at spray pitch"]
Slice --> Spray["Build per-zone rising helix passes"]
Spray --> Masks{"Masks requested?"}
Masks --> |Yes| WriteMasks["WriteCoatingMasks + channel masks"]
Masks --> |No| Program
WriteMasks --> Program["SaveCoatingProgram"]
Program --> Done(["Return CoatingOutput"])
```

Important implementation details:

- A malformed zone entry is skipped rather than aborting; only a non-array document is rejected.
- Colour sources may be `.obj` with `.mtl`, `.ply`, or `.glb/.gltf` when the optional dependency is present. Unknown formats raise an explicit error.
- Where a colour bounds only vertical walls within a slab, the whole cross-section counts as its area because the gun follows exactly what was painted.
- `samples_per_turn` is floored at 3; `spray_pitch` ≤ 0 falls back to 4.0 mm.
- Mask writing failures after the program is written still mark the run failed, avoiding silent half-delivery.

### C ABI adapters
Each adapter validates the config pointer, bridges the C progress callback into a native `std::function`, calls the kernel, converts the native output into a malloc-owned result, and registers geometry snapshots when requested. Asynchronous entry points wrap the call in a legacy job submission and deliver a borrowed result to the caller’s completion callback.

```mermaid
classDiagram
class MachineAdapter {
+HsBaCreateDefaultMachineConfig()
+HsBaRunMachinePipeline(config, callback, user_data)
+HsBaRunMachinePipelineAsync(config, callback, user_data, result_callback, result_user_data)
+HsBaFreeMachinePipelineResult(result)
}
class CoatingAdapter {
+HsBaCreateDefaultCoatingConfig()
+HsBaRunCoatingPipeline(config, callback, user_data)
+HsBaRunCoatingPipelineAsync(config, callback, user_data, result_callback, result_user_data)
+HsBaFreeCoatingPipelineResult(result)
}
class MachineKernel {
+RunMachine(cfg, hooks) MachineOutput
}
class CoatingKernel {
+RunCoating(cfg, hooks) CoatingOutput
}
MachineAdapter --> MachineKernel : "calls"
CoatingAdapter --> CoatingKernel : "calls"
```

Memory ownership rules:

- Synchronous returns own `output_path` and `error_message`; callers must use the matching `HsBaFree*PipelineResult`.
- Asynchronous completion callbacks receive a borrowed snapshot; the job releases it immediately after the callback returns. Do not call the free function from the async callback.

### Configuration and result contracts
The C ABI types live in `pipelinetypes/pipeline_types.h`. Both configs begin with `struct_size`, followed by input fields, parameters, output settings, and finally GUI support fields appended last. Defaults are provided by inline initializers.

Relevant fields for MACHINE:

- Inputs: `model_name`, `model_path`, `scan_name`, `scan_path`.
- Parameters: `stock_allowance`, `layer_height`, `cutter_diameter`, `stepover`, `strategy`, `axis`, `voxel_size`, `outlier_k`.
- Output: `output_path`, `post_process_lua_script`, `capture_geometry`, `cancel_flag`.

Relevant fields for COATING:

- Inputs: `model_name`, `model_path`, `zones_json`, `color_source_path`.
- Parameters: `mode`, `coat_thickness`, `spray_pitch`, `spray_standoff`, `spray_axis`, `samples_per_turn`, `robot_brand`.
- Output: `output_path`, `export_mask_images`, `export_lua_script`, `capture_geometry`, `cancel_flag`.

Results add `total_layers`, `output_path`, `error_message`, `elapsed_seconds`, and kind-specific counters such as `scan_point_count` and `removed_volume` for MACHINE, and `zone_count`, `coat_volume`, `mask_dir`, and `color_channel_count` for COATING.

### Sample program usage
`samples/Machine/main.cpp` demonstrates four patterns:

1. Basic nominal allowance plan without a scan.
2. Zigzag strategy along a side axis with larger tool and stepover.
3. Inline Lua post-processor injecting CAM words such as tool change, spindle start, and coolant.
4. Asynchronous run with `capture_geometry` and a polling status variable.

The inline script receives motion primitives and must return the finished program text. Spindle, tool change, and coolant semantics are intentionally left to the host script rather than emitted by the planner.

## Dependency Analysis
The machine/coating pipelines depend on shared infrastructure:

- Model pool APIs for resolving published models and loading files under private keys.
- Mesh slicing and polygon operations for computing bands, offsets, and fills.
- Point-cloud reconstruction when a scan is supplied.
- Exporters for machine tool paths and coating programs/masks.
- Geometry snapshot registration for GUI previews.
- Parallel layer iteration for deterministic multi-threaded plans.

```mermaid
graph LR
Types["pipelinetypes/pipeline_types.h"] --> MKernel["machine_pipeline.cpp"]
Types --> CKernel["coating_pipeline.cpp"]
MKernel --> Slicing["mesh_slice.hpp"]
MKernel --> Polygons["2D/PolygonFill.hpp"]
MKernel --> Preprocess["model_preprocess.hpp"]
MKernel --> MExport["machine_export.hpp"]
CKernel --> Slicing
CKernel --> Preprocess
CKernel --> CExport["coating_export.hpp"]
MKernel --> Snapshot["geometry_store.hpp"]
CKernel --> Snapshot
```

Coupling notes:

- Kernels depend on `kernel_types.hpp` for `Hooks` and `GeometryCapture`.
- Dll adapters depend on `geometry_store.hpp` for snapshot registration and `job_control.h` for async submission.
- Neither kernel modifies the caller’s published models; they load files under private keys and clean them up on every exit path.

## Performance Considerations
- Level loops use `ParallelForLayers`, so per-layer work is distributed while keeping deterministic slot writes.
- In MACHINE, the band is shrunk by the cutter radius before tiling, reducing unnecessary passes and preventing over-cutting.
- Stepover is clamped to the tool radius and floored at 0.001 mm to avoid degenerate spacing.
- COATING computes the geometric coat volume from the difference between coated and original areas, giving a fast budget estimate without simulating deposition physics.
- Geometry capture is opt-in via `capture_geometry`; enabling it adds outline, fill, and path arrays but avoids overhead when not needed.
- Asynchronous entry points offload execution to the job machinery, so hosts remain responsive.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common failure modes and their signals:

- Missing target model: both kernels throw an invalid-argument error when neither `model_name` nor `model_path` resolves.
- No point-cloud backend: MACHINE reports a `NotSupportedError` when a scan is given but the build lacks point-cloud support.
- Invalid zones JSON: COATING rejects a non-array document; malformed entries are skipped instead.
- Colour source problems: COATING requires a supported format and colours when any zone names a colour; unknown formats and missing colours raise explicit errors.
- Cancellation: cancelled runs set `success = false`, `cancelled = true`, and prefix the error message with `Cancelled:`.
- Foreign exceptions: anything escaping a backend crosses the C boundary as a generic pipeline error string; the kernel itself never throws across the boundary.
- Memory leaks: always free synchronous results with the matching `HsBaFree*PipelineResult`. Never free the async callback’s borrowed result.

## Conclusion
The MACHINE and COATING samples demonstrate a consistent extension pattern: append new kinds at the tail of the kind enum, implement stage logic in the Lib kernel, expose a thin C ABI in the Dll, wire proto/reflect/ParamStore/job/REST/WebUI/Testing/Documentation around the same config/result shapes, and keep geometry capture and cancellation uniform across all pipelines. MACHINE plans 2.5D tool paths driven by CAD and optional scans; COATING generates conformal spray paths and optional masks without removing material. Together they provide a reusable foundation for subtractive and additive post-processing workflows.

[No sources needed since this section summarizes without analyzing specific files]