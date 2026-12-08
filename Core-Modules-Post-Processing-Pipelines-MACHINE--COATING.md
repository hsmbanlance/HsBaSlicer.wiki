# Post-Processing Pipelines (MACHINE & COATING)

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

MACHINE and COATING are two post-processing pipeline kinds that extend the existing additive and robot-language pipelines with a subtractive, scan-driven machining path and a non-subtractive coating path. They do not replace an older `POSTPROCESS` kind; instead they occupy the tail of the `HsBaPipelineKind` enumeration as `HSBA_PIPELINE_MACHINE = 9` and `HSBA_PIPELINE_COATING = 10`, followed by `HSBA_PIPELINE_KIND_COUNT`.

The design follows the repository's established Kernel + C ABI split: all stage logic lives in `LibHsBaSlicer/Pipeline/*_pipeline.{hpp,cpp}`, while `DllHsBaSlicer/*_pipeline.h` only publishes `extern "C"` entries that marshal a configuration struct into the kernel and return a `malloc`-owned result. The same kernel is also consumed by the C++ module wrapper in `ModuleHsBaSlicer/hsba_slicer.cppm`, which exposes `MachinePipeline` and `CoatingPipeline` classes.

| Kind | Enum | Wire name | Input | Output |
| --- | --- | --- | --- | --- |
| MACHINE | `HSBA_PIPELINE_MACHINE = 9` | `machine` | Target CAD/mesh + measured point cloud | 2.5D tool-path file (`.nc` / `.gcode` / `.tap`) |
| COATING | `HSBA_PIPELINE_COATING = 10` | `coating` | Part model + optional zone table + optional colour source | Robot program text + per-level mask directory |

Both kinds reuse the shared progress callback contract, the shared cancellation flag convention, and the shared layer-geometry capture mechanism used by FDM, SLA, SLS, SLM, LOM, TDP and WAAM.

## Project Structure

The two pipelines span four layers that must stay consistent:

```mermaid
graph TB
subgraph "Wire and reflection"
Proto["proto/*.proto"]
Types["pipelinetypes/pipeline_types.h"]
Reflect["fileoperator/param_reflect.cpp"]
end
subgraph "C ABI boundary"
DllMachine["DllHsBaSlicer/machine_pipeline.h"]
DllCoating["DllHsBaSlicer/coating_pipeline.h"]
Progress["DllHsBaSlicer/progress_stage.*"]
end
subgraph "Kernel implementation"
LibMachine["LibHsBaSlicer/Pipeline/machine_pipeline.*"]
LibCoating["LibHsBaSlicer/Pipeline/coating_pipeline.*"]
end
subgraph "Host integration"
Rest["restapi/pipeline_executor.cpp"]
Job["DllHsBaSlicer/job_control.cpp"]
Module["ModuleHsBaSlicer/hsba_slicer.cppm"]
end
Proto --> Types
Types --> DllMachine
Types --> DllCoating
DllMachine --> LibMachine
DllCoating --> LibCoating
Rest --> DllMachine
Rest --> DllCoating
Job --> DllMachine
Job --> DllCoating
Module --> LibMachine
Module --> LibCoating
Reflect --> Types
Progress --> Types
```

### Layer responsibilities

| Layer | Responsibility | Key files |
| --- | --- | --- |
| Protocol buffer schema | Stable wire format for REST/proto round-trip | `proto/machine_pipeline.proto`, `proto/coating_pipeline.proto` |
| C ABI type definitions | POD config/result structs, enums, default initializers, `HsBaPipelineKind` | `pipelinetypes/pipeline_types.h` |
| Reflection and persistence | Field tables, short names, database table names | `fileoperator/param_reflect.cpp` |
| C ABI entry points | Default factories, synchronous/asynchronous run, result free | `DllHsBaSlicer/machine_pipeline.h`, `DllHsBaSlicer/coating_pipeline.h` |
| Kernel orchestration | Stage sequence, geometry operations, cancellation, geometry capture | `LibHsBaSlicer/Pipeline/machine_pipeline.hpp`, `LibHsBaSlicer/Pipeline/coating_pipeline.hpp` |
| REST dispatch | Kind table, proto conversion, job submission | `restapi/pipeline_executor.cpp` |
| Job control | Config cloning, field selection, cancellation propagation | `DllHsBaSlicer/job_control.cpp` |
| C++ module wrapper | `MachinePipeline` / `CoatingPipeline` classes | `ModuleHsBaSlicer/hsba_slicer.cppm` |
| Progress classification | Human-readable text → stable `HsBaStage_t` | `DllHsBaSlicer/progress_stage.cpp`, `DllHsBaSlicer/progress_stage.h` |

## Core Components

### Configuration and result contracts

Both pipelines define their own config/result pair plus dedicated progress and async-result callbacks. The structs begin with `struct_size` so older hosts can still call newer libraries without reading newly appended fields.

| Member | MACHINE | COATING |
| --- | --- | --- |
| Config struct | `HsBaMachinePipelineConfig_t` | `HsBaCoatingPipelineConfig_t` |
| Result struct | `HsBaMachinePipelineResult_t` | `HsBaCoatingPipelineResult_t` |
| Progress callback | `HsBaMachineProgressCallback` | `HsBaCoatingProgressCallback` |
| Async result callback | `HsBaMachineResultCallback` | `HsBaCoatingResultCallback` |
| Default factory | `HsBaMachineConfigDefault()` | `HsBaCoatingConfigDefault()` |
| Kernel output | `MachineOutput` | `CoatingOutput` |
| Export function | `SaveMachinePath` | `SaveCoatingProgram`, `WriteCoatingMasks`, `WriteCoatingChannelMasks` |

The kernel outputs differ from the C ABI results: `MachineOutput` and `CoatingOutput` use `std::string` and never throw expected failures, while the C ABI results use `char*` owned by `malloc` and released through `HsBaFreeMachinePipelineResult` / `HsBaFreeCoatingPipelineResult`.

### Pipeline kind registration

`HsBaPipelineKind` is appended at the end: `HSBA_PIPELINE_MACHINE = 9`, `HSBA_PIPELINE_COATING = 10`, `HSBA_PIPELINE_KIND_COUNT = 11`. Inserting a new kind between existing values would silently re-point every later index in `restapi/pipeline_executor.cpp`, which is why the file contains `static_assert` guards for positions 4 through 10.

The REST kind table maps each enum to its wire name, default factory, run function, result-free function, proto converters and string-free function. Both new kinds are registered through the `HSBA_DEFINE_KIND` macro and appear at indices 9 and 10 of the returned array.

### Progress stages

The `HsBaStage` enumeration was extended from `HSBA_STAGE_CANCELLED = 18` to include the post-processing stages:

| Value | Meaning |
| --- | --- |
| `HSBA_STAGE_ALIGN = 19` | Scan/target registration started |
| `HSBA_STAGE_REMESH = 20` | Point-cloud reconstruction into a mesh in progress |
| `HSBA_STAGE_STOCK = 21` | Machining stock / coating allowance computation |
| `HSBA_STAGE_TOOLPATH = 22` | Milling or spray tool-path generation in progress |
| `HSBA_STAGE_ZONE = 23` | Coating zone partitioning in progress |
| `HSBA_STAGE_SPRAY = 24` | Spray/deposition path emission in progress |

`DllHsBaSlicer/progress_stage.cpp` is the single place that maps reported progress text to these enumerators. `HsBaStageFromText` returns `HSBA_STAGE_UNKNOWN` when no rule matches, and `HsBaStageName` returns a stable snake_case identifier such as `scan.align`, `stock.compute`, `toolpath.start`, `zone.partition` and `spray.start`.

## Architecture Overview

```mermaid
sequenceDiagram
participant Host as "REST / GUI / Sample"
participant KindTable as "restapi/pipeline_executor.cpp"
participant Dll as "DllHsBaSlicer/*_pipeline.h"
participant Kernel as "LibHsBaSlicer/Pipeline/*_pipeline.*"
participant Writer as "LibHsBaSlicer/Path/*_export.*"
Host->>KindTable : Submit job for machine or coating
KindTable->>Dll : HsBaRunMachinePipeline / HsBaRunCoatingPipeline
Dll->>Kernel : RunMachine(cfg, hooks) / RunCoating(cfg, hooks)
Kernel->>Kernel : LoadModel -> Align/Zone -> Remesh/Stock/Slice -> Toolpath/Spray
Kernel->>Writer : SaveMachinePath / SaveCoatingProgram
Writer-->>Kernel : export_path
Kernel-->>Dll : MachineOutput / CoatingOutput
Dll-->>Host : HsBaMachinePipelineResult_t / HsBaCoatingPipelineResult_t
```

## Detailed Component Analysis

### MACHINE pipeline

#### Purpose and inputs

MACHINE performs subtractive post-processing on a printed part. It loads the target CAD/mesh, optionally aligns and remeshes a measured point cloud, derives the material that must be removed, generates 2.5D tool paths level by level, and writes a motion-only G-code/NC file. CAM semantics such as spindle start, coolant and tool change are intentionally left to the Lua post-processor rather than modelled in the kernel.

| Field | Default | Notes |
| --- | --- | --- |
| `model_name` | NULL | Target pool name; wins over `model_path` |
| `model_path` | NULL | Target model file; also the REST multipart binding field |
| `scan_name` | NULL | Measured point-cloud pool name |
| `scan_path` | NULL | Measured point-cloud file path |
| `stock_allowance` | 0.2 | Surface material left untouched after machining |
| `layer_height` | 0.3 | Depth of cut per machining level |
| `cutter_diameter` | 6.0 | Cutter/grinding tool diameter |
| `stepover` | 2.0 | Radial pass spacing |
| `strategy` | `HSBA_MACHINE_RING` | RING or ZIGZAG |
| `axis` | `HSBA_MACHINE_AXIS_Z` | Leveling axis |
| `voxel_size` | 0.0 | Reconstruction voxel edge |
| `outlier_k` | 0 | Statistical outlier neighbour count |
| `output_path` | NULL | Tool-path file path |
| `post_process_lua_script` | NULL | Inline Lua source injecting CAM words |
| `capture_geometry` | 0 | Per-level contour and cutter-centre capture |
| `cancel_flag` | NULL | Cooperative cancellation flag |

#### Stage sequence

```mermaid
flowchart TD
Start(["RunMachine"]) --> Load["LoadModel<br/>target CAD"]
Load --> HasScan{"Scan provided?"}
HasScan --> |Yes| Align["Align<br/>centroid + axis rotation"]
HasScan --> |No| Stock["Stock<br/>nominal allowance band"]
Align --> Remesh["Remesh<br/>point cloud to mesh"]
Remesh --> Stock
Stock --> Levels["Compute levels<br/>ceil(height / layer_height)"]
Levels --> Toolpath["Toolpath<br/>ring or zigzag passes"]
Toolpath --> Write["WriteFile<br/>SaveMachinePath"]
Write --> End(["MachineOutput"])
```

#### Geometry rules

1. The removal band is derived from the measured cross-section minus the keep surface; if nothing was measured or the measurement already satisfies tolerance, the plan falls back to removing only the nominal allowance around the CAD profile.
2. Cutter centres are obtained by offsetting the band inward by one tool radius; bands too thin to offset keep their own outline.
3. Every loop of a level is tiled as one set, and islands are never tiled independently.
4. Motion uses clearance-plane `G0`, plunge at `plunge_feed`, feed at `cut_feed`, and lifts between levels.
5. Only motion words are emitted; spindle, coolant and tool changes belong to the Lua post-processor.

#### C ABI and async behaviour

`HsBaCreateDefaultMachineConfig` initializes the struct. `HsBaRunMachinePipeline` runs synchronously and returns a `malloc`-owned result that must be released with `HsBaFreeMachinePipelineResult`. `HsBaRunMachinePipelineAsync` starts a non-blocking job; the completion callback receives a borrowed snapshot that the job releases after the callback returns, so the callback must not call the free function.

### COATING pipeline

#### Purpose and inputs

COATING is non-subtractive. The part either grows by the coat thickness in plating mode or stays geometrically unchanged in paint and inkjet modes. The output is a spray-robot program plus, optionally, one raster mask per coating level. Colour handling is isolated in `ColoredMesh`, which is not added to `IModel` so the five existing model implementations remain unaffected.

| Field | Default | Notes |
| --- | --- | --- |
| `model_name` | NULL | Part pool name |
| `model_path` | NULL | Part model file; also the REST multipart binding field |
| `mode` | `HSBA_COAT_PAINT` | PAINT / PLATING / INKJET_MASK |
| `coat_thickness` | 0.02 | Nominal coat thickness |
| `zones_json` | NULL | Zone table JSON |
| `color_source_path` | NULL | Colour source mesh |
| `spray_pitch` | 4.0 | Gun-pass height spacing |
| `spray_standoff` | 20.0 | Nozzle distance from the surface |
| `spray_axis` | `HSBA_MACHINE_AXIS_Z` | Approach axis |
| `samples_per_turn` | 64 | Resampling density per turn |
| `robot_brand` | NULL | Controller language |
| `output_path` | NULL | Robot program path |
| `export_mask_images` | 1 | Emit per-level masks |
| `export_lua_script` | NULL | Optional Lua export override |
| `capture_geometry` | 0 | Per-level contour and gun polyline capture |
| `cancel_flag` | NULL | Cooperative cancellation flag |

#### Stage sequence

```mermaid
flowchart TD
Start(["RunCoating"]) --> Load["LoadModel<br/>part model"]
Load --> Zone["Zone<br/>height-bounded partition"]
Zone --> Slice["Slicing<br/>levels at spray pitch"]
Slice --> Spray["Spray<br/>conformal helix passes"]
Spray --> Export["Export<br/>robot program + masks"]
Export --> End(["CoatingOutput"])
```

#### Zone table semantics

`zones_json` is parsed into height bands. An empty table becomes one zone spanning the part. A malformed document is rejected, but a single bad entry is skipped so a typo does not abort the whole run. A zone carrying `color` is the exception: an unresolved colour is reported rather than dropped.

| Key | Fallback | Notes |
| --- | --- | --- |
| `name` | empty | Bookkeeping only |
| `offset` | `coat_thickness` | Per-zone thickness |
| `z_from` | bbox bottom | Band lower bound |
| `z_to` | bbox top | Band upper bound |
| `color` | none | Material name, hex literal, or RGB triplet |
| `tolerance` | 0.05 | Colour matching tolerance |

#### Mask and channel output

When masks are requested, `<program name>_masks/layer_%04d.png` is written next to the program. For coloured zones, one sub-directory per ink channel is created under the same directory together with `channels.json`. A single-head driver sees exactly the same parent image set as a colourless run when no zone names a colour.

### Class and data-flow view

```mermaid
classDiagram
class HsBaMachinePipelineConfig_t {
+unsigned struct_size
+const char* model_name
+const char* model_path
+const char* scan_name
+const char* scan_path
+float stock_allowance
+float layer_height
+float cutter_diameter
+float stepover
+HsBaMachineStrategy_t strategy
+HsBaMachineAxis_t axis
+float voxel_size
+int outlier_k
+const char* output_path
+const char* post_process_lua_script
+int capture_geometry
+const void* cancel_flag
}
class HsBaMachinePipelineResult_t {
+int success
+int total_layers
+char* output_path
+char* error_message
+double elapsed_seconds
+int scan_point_count
+float removed_volume
+long long geometry_id
}
class HsBaCoatingPipelineConfig_t {
+unsigned struct_size
+const char* model_name
+const char* model_path
+HsBaCoatingMode_t mode
+float coat_thickness
+const char* zones_json
+const char* color_source_path
+float spray_pitch
+float spray_standoff
+HsBaMachineAxis_t spray_axis
+int samples_per_turn
+const char* robot_brand
+const char* output_path
+int export_mask_images
+const char* export_lua_script
+int capture_geometry
+const void* cancel_flag
}
class HsBaCoatingPipelineResult_t {
+int success
+int total_layers
+char* output_path
+char* error_message
+double elapsed_seconds
+int zone_count
+float coat_volume
+char* mask_dir
+long long geometry_id
+int color_channel_count
}
class MachineOutput {
+bool success
+int total_layers
+std : : string export_path
+std : : string error
+double elapsed_seconds
+bool cancelled
+GeometryCapture geometry
+int scan_point_count
+float removed_volume
}
class CoatingOutput {
+bool success
+int total_layers
+std : : string export_path
+std : : string error
+double elapsed_seconds
+bool cancelled
+GeometryCapture geometry
+int zone_count
+float coat_volume
+std : : string mask_dir
+int color_channel_count
}
HsBaMachinePipelineConfig_t --> MachineOutput : "RunMachine produces"
HsBaCoatingPipelineConfig_t --> CoatingOutput : "RunCoating produces"
MachineOutput --> HsBaMachinePipelineResult_t : "DLL marshals"
CoatingOutput --> HsBaCoatingPipelineResult_t : "DLL marshals"
```

## Dependency Analysis

```mermaid
graph LR
Types["pipeline_types.h"]
ProtoM["proto/machine_pipeline.proto"]
ProtoC["proto/coating_pipeline.proto"]
Reflect["fileoperator/param_reflect.cpp"]
Exec["restapi/pipeline_executor.cpp"]
Job["DllHsBaSlicer/job_control.cpp"]
DllM["DllHsBaSlicer/machine_pipeline.h"]
DllC["DllHsBaSlicer/coating_pipeline.h"]
LibM["LibHsBaSlicer/Pipeline/machine_pipeline.hpp"]
LibC["LibHsBaSlicer/Pipeline/coating_pipeline.hpp"]
Module["ModuleHsBaSlicer/hsba_slicer.cppm"]
Progress["DllHsBaSlicer/progress_stage.cpp"]
ProtoM --> Types
ProtoC --> Types
Types --> Reflect
Types --> Exec
Types --> DllM
Types --> DllC
Reflect --> Exec
Exec --> DllM
Exec --> DllC
Job --> DllM
Job --> DllC
DllM --> LibM
DllC --> LibC
Module --> LibM
Module --> LibC
Progress --> Types
```

### Coupling observations

- `restapi/pipeline_executor.cpp` depends on both headers and the shared `HsBaPipelineKind` ordering; it is the central integration point for REST, proto conversion and job submission.
- `DllHsBaSlicer/job_control.cpp` clones the config and explicitly lists the fields that should be persisted or displayed for each kind.
- `fileoperator/param_reflect.cpp` registers `PipelineConfigTag::Machine` and `PipelineConfigTag::Coating` with their short names and database table names.
- `ModuleHsBaSlicer/hsba_slicer.cppm` wraps the kernel directly, setting `capture_geometry = 1` and forwarding progress and cancellation.
- `DllHsBaSlicer/progress_stage.cpp` is decoupled from the kernels except for the shared `HsBaStage_t` definition; adding a new reported text requires only a new row.

## Performance Considerations

- **Level parallelism**: Both pipelines compute levels in parallel. MACHINE reports that per-level work is written into fixed slots so single-thread and multi-thread runs produce identical files. COATING computes `ceil(height / spray_pitch)` levels in parallel as well.
- **Point-cloud cost**: MACHINE's remesh stage depends on the point-cloud backend. Without OpenVDB or the corresponding build option, a run that requests a scan fails during reconstruction rather than silently producing an empty program.
- **Geometry capture overhead**: Enabling `capture_geometry` stores per-level outlines, removal bands, coated areas or gun polylines. It is intended for preview and debugging; leave it disabled for production throughput.
- **Mask rendering cost**: COATING writes one PNG per level and, for coloured runs, one additional stack per ink channel. The raster side is capped at 8192 pixels and a pixel represents 0.2 mm, so very large parts increase memory and disk I/O.
- **Cancellation latency**: Cancellation is cooperative through `cancel_flag`. Long-running geometry or export steps check the flag, but there is no hard interrupt guarantee inside third-party mesh or image code.
- **Precision**: All length fields are `float` following the millimetre-float convention across `IModel`. The library does not promise micron-level accuracy; allowances and depths of cut are intended for the 0.05 mm range.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### MACHINE errors

| Situation | Error indicator |
| --- | --- |
| Neither `model_name` nor `model_path` | `Pipeline error: MACHINE needs a target: give model_name (model pool) or model_path (file)` |
| Scan given without a point-cloud backend | `Pipeline error: MACHINE was given a scan but this build has no point cloud backend` |
| Model has no height or `layer_height <= 0` | `Pipeline error: MACHINE needs a model with height and a positive layer_height` |
| `cutter_diameter <= 0` | `Pipeline error: MACHINE needs a positive cutter_diameter` |
| Tool path could not be written | `Pipeline error: failed to write the tool path: <detail>` |
| Cancel flag raised | `Cancelled: pipeline cancelled` |

A Lua post-processor that neither returns a string nor sets `result` causes the run to fail with a message stating that the script returned no program text.

### COATING errors

| Situation | Error indicator |
| --- | --- |
| Neither `model_name` nor `model_path` | `Pipeline error: COATING needs a part: give model_name (model pool) or model_path (file)` |
| Model has no height | `Pipeline error: COATING needs a model with height` |
| `zones_json` is not an array | `Pipeline error: zones_json must be a JSON array of zone objects` |
| Every zone misses the part | `Pipeline error: no spray pass could be built: the zones cover no cross-section of the part` |
| Colour zone without a colour source | `Pipeline error: COATING zones name a colour but no colour source is set: give color_source_path (or model_path)` |
| Unreadable or colourless colour source | `Pipeline error: failed to read the colour source: <path>` or `…: the colour source carries no colours: <path>` |
| Zone asks for a missing colour | `Pipeline error: zone "<name>" asks for colour "<colour>" which the colour source does not contain` |
| Channel masks cannot be written | `Pipeline error: failed to write the colour channel masks: <detail>` |
| Program cannot be written | `Pipeline error: failed to write the spray program: <detail>` |
| Masks cannot be written | `Pipeline error: failed to write the zone masks: <detail>` |

Note that a mask-write failure keeps the program on disk and leaves `output_path` valid, whereas a programme-write failure means the run did not produce usable output.

### Validation and tests

| Test area | What it verifies |
| --- | --- |
| `tests/GuiApi/machine_pipeline_test.cpp` | Default config fields, nominal band without scan, strategy differences, Lua injection, cancellation, geometry snapshots, backend absence, async borrowed result |
| `tests/GuiApi/coating_pipeline_test.cpp` | Default config, paint/plating/inkjet behaviour, zone filtering, export override, cancellation, side-axis coating, repeated-run determinism, colour channels, async borrowed result |
| `tests/ParamStore/param_store_test.cpp` | Both configs expose 14 reflected fields, correct tags, correct table names, and exclude `struct_size`, `capture_geometry` and `cancel_flag` |
| `tests/RestApi/config_roundtrip_test.cpp` | JSON and proto round-trips for all documented fields and enum spellings |
| `tests/RestApi/upload_store_test.cpp` | `BindUploadedModel` writes `model_path`; coating additionally binds `color_source_path` |
| `webui/test/server.test.js` and `webui/test/e2e.test.js` | Colour upload gating, channel splitting, and rejection of a colour part for non-coating kinds |

## Conclusion

MACHINE and COATING complete the post-processing surface of HsBaSlicer by separating subtractive machining from non-subtractive coating into two independent pipeline kinds. Their design deliberately preserves the existing Kernel + C ABI split, appends rather than renumbers the pipeline kind enumeration, and routes point-cloud input through the same model-pool-plus-file-path dual track used elsewhere.

The most important integration points are:

1. `pipelinetypes/pipeline_types.h` defines the stable C ABI types, enums, defaults and kind enumeration.
2. `restapi/pipeline_executor.cpp` wires both kinds into the REST job system with position-dependent `static_assert` guards.
3. `DllHsBaSlicer/job_control.cpp` selects the persisted fields for each kind.
4. `fileoperator/param_reflect.cpp` registers the reflection metadata and database table names.
5. `DllHsBaSlicer/progress_stage.cpp` is the single mapping from reported progress text to `HsBaStage_t`.
6. `LibHsBaSlicer/Pipeline/*_pipeline.{hpp,cpp}` owns the stage sequences, geometry rules and cancellation contract.
7. `ModuleHsBaSlicer/hsba_slicer.cppm` exposes the same kernels through the C++ module API.

Future additions should follow the same pattern: append kind values, add a config/result pair, register the kind in the executor table, register the reflection entry, extend the progress-stage table, and add tests covering defaults, validation, cancellation, proto round-trip and async ownership.

[No sources needed since this section summarizes without analyzing specific files]