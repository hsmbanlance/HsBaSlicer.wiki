# Coating Pipeline Sample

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
This document explains the Coating and Machine post-processing pipelines as a sample workflow. The COATING pipeline performs non-subtractive surface finishing (paint, plating, inkjet masks), while the MACHINE pipeline performs subtractive stock removal driven by a measured point cloud. Both follow the same layered design: stage logic lives in the Lib kernel, and DllHsBaSlicer exposes only C ABI marshalling. They integrate with the shared progress classification, ParamStore reflection, job submission, and result view infrastructure.

## Project Structure
The relevant files are split across three layers:

- Types and enums: `pipelinetypes/pipeline_types.h` defines the config/result structs, enums, kind values, and default initializers.
- Kernel orchestration: `LibHsBaSlicer/Pipeline/{coating,machine}_pipeline.{hpp,cpp}` implement the native run functions.
- C ABI adapters: `DllHsBaSlicer/{coating,machine}_pipeline.{h,cpp}` validate inputs, wrap callbacks, call the kernel, and convert results.
- Progress classification: `DllHsBaSlicer/progress_stage.{h,cpp}` maps reported text to stable stage identifiers.
- Reflection and job wiring: `fileoperator/param_reflect.hpp`, `DllHsBaSlicer/job_control.cpp`, and `DllHsBaSlicer/pipeline_convert.cpp`.
- Documentation and tests: `docs/en/DllHsBaSlicer/{coating,machine}_pipeline.md`, `docs/en/DllHsBaSlicer/gui_support_api.md`, and tests under `tests/GuiApi` and `tests/ParamStore`.

```mermaid
graph TB
A["Client / REST / GUI"] --> B["DllHsBaSlicer C ABI<br/>coating_pipeline.h / machine_pipeline.h"]
B --> C["DllHsBaSlicer Adapters<br/>coating_pipeline.cpp / machine_pipeline.cpp"]
C --> D["LibHsBaSlicer Kernel<br/>RunCoating / RunMachine"]
D --> E["Progress Classification<br/>progress_stage.cpp"]
C --> F["Geometry Store<br/>geometry_id capture"]
C --> G["Job System<br/>job_control.cpp"]
B --> H["Types & Defaults<br/>pipeline_types.h"]
H --> I["ParamStore Reflection<br/>param_reflect.hpp"]
```

## Core Components
- Coating kernel: `HsBa::Slicer::Kernel::RunCoating` orchestrates part loading, zone partitioning, level slicing at spray pitch, conformal gun path generation, and export of robot program plus optional per-level masks. Its native output is `CoatingOutput`.
- Machine kernel: `HsBa::Slicer::Kernel::RunMachine` aligns scan data, remeshes, computes stock, generates 2.5D tool paths layer-by-layer, and writes the output file. Its native output is `MachineOutput`.
- C ABI headers: `coating_pipeline.h` and `machine_pipeline.h` expose synchronous/asynchronous entry points and result free functions.
- Config/result types: `HsBaCoatingPipelineConfig_t` / `HsBaCoatingPipelineResult_t` and `HsBaMachinePipelineConfig_t` / `HsBaMachinePipelineResult_t` live in `pipeline_types.h`, including defaults and enums.
- Progress classification: `progress_stage.cpp` maps emitted stage texts to stable `HsBaStage_t` identifiers used by GUIs.
- Reflection and job wiring: `param_reflect.hpp` registers fields for ParamStore; `job_control.cpp` clones configs for jobs; `pipeline_convert.cpp` provides string-free helpers.

Key configuration highlights:
- Coating mode: paint/plating/inkjet mask; coat thickness drives plating offset; zones_json partitions by height bands; color_source_path supplies colour channels when zones name colours.
- Machine strategy: ring or zigzag clearing; axis selects slicing plane; voxel_size and outlier_k control reconstruction; stock_allowance sets residual allowance.

## Architecture Overview
Both pipelines share a consistent two-layer architecture:

- Lib kernel owns all algorithmic stages and returns a typed native output.
- Dll adapter validates arguments, wraps callbacks, calls the kernel, captures geometry snapshots, and converts to malloc-owned C results.
- Asynchronous execution delegates to the job system, which deep-copies configs and delivers borrowed results through completion hooks.

```mermaid
sequenceDiagram
participant Client as "Client"
participant ABI as "DllHsBaSlicer C ABI"
participant Adapter as "Adapter Layer"
participant Kernel as "Lib Kernel"
participant Job as "Job System"
participant Progress as "Progress Classifier"
Client->>ABI : HsBaRunCoatingPipeline(config, callback, user_data)
ABI->>Adapter : Validate + MakeHooks
Adapter->>Kernel : RunCoating(cfg, hooks)
Kernel-->>Adapter : CoatingOutput
Adapter->>Progress : Classify stage texts
Adapter-->>Client : HsBaCoatingPipelineResult_t
Client->>ABI : HsBaRunCoatingPipelineAsync(...)
ABI->>Job : SubmitLegacyJob(HSBA_PIPELINE_COATING, ...)
Job-->>Client : Return immediately
Job-->>Client : DeliverCoatingResult(borrowed result)
```

## Detailed Component Analysis

### Coating Pipeline
The coating pipeline emits a robot program and optionally per-level masks. It supports paint, plating, and inkjet masking. Zones are height-bounded; colour sources can drive per-channel masks.

```mermaid
flowchart TD
Start(["Start"]) --> Load["Load model<br/>model_name wins over model_path"]
Load --> Zone["Partition zones<br/>zones_json -> height bands"]
Zone --> Slice["Slice levels<br/>ceil(height / spray_pitch)"]
Slice --> Spray["Generate spray path<br/>conformal helix per zone"]
Spray --> Export["Export robot program<br/>+ optional masks"]
Export --> End(["End"])
```

Key behaviors:
- Model resolution: `model_name` pool lookup wins; otherwise `model_path` is loaded under an internal key.
- Zone handling: empty or NULL `zones_json` yields one zone named `all`; colour source is opened only if a zone names a colour.
- Level slicing: parallel per-level processing; per-level progress reports map to `HSBA_STAGE_SLICING_LAYER`.
- Export: robot program written first; mask failure keeps the file but fails the run.

Configuration fields (selected):
- `mode`: paint/plating/inkjet mask.
- `coat_thickness`: nominal thickness; fallback for zone without explicit offset.
- `zones_json`: JSON array of zones; NULL = single zone.
- `color_source_path`: colour carrier (.obj/.ply/.glb).
- `spray_pitch`, `spray_standoff`, `spray_axis`, `samples_per_turn`, `robot_brand`.
- `output_path`, `export_mask_images`, `export_lua_script`, `capture_geometry`, `cancel_flag`.

Defaults:
- `mode = HSBA_COAT_PAINT`, `coat_thickness = 0.02`, `spray_pitch = 4.0`, `spray_standoff = 20.0`, `samples_per_turn = 64`, `export_mask_images = 1`.

Result fields:
- `success`, `total_layers`, `output_path`, `error_message`, `elapsed_seconds`, `zone_count`, `coat_volume`, `mask_dir`, `geometry_id`, `color_channel_count`.

### Machine Pipeline
The machine pipeline performs subtractive stock removal. It loads the target CAD, aligns and remeshes the scan, computes stock, and generates 2.5D tool paths. Without a scan, it machines a nominal allowance around the target.

```mermaid
flowchart TD
Start(["Start"]) --> Load["Load target model<br/>model_name wins over model_path"]
Load --> Align["Align scan<br/>outlier filter + transform onto +Z"]
Align --> Remesh["Remesh scan<br/>PointCloudToMesh at voxel_size"]
Remesh --> Stock["Compute stock<br/>slice topologies, fix level count"]
Stock --> Toolpath["Generate tool paths<br/>parallel per level"]
Toolpath --> Write["Write output file<br/>SaveMachinePath"]
Write --> End(["End"])
```

Key behaviors:
- Scan input: `scan_name` (pool) preferred; `scan_path` fallback.
- Stage mapping: align/remesh/stock/toolpath/export map to `HSBA_STAGE_ALIGN/REMESH/STOCK/TOOLPATH/EXPORT`.
- Output: `.nc/.gcode` tool path; CAM words injected via `post_process_lua_script`.

Configuration fields (selected):
- `model_name`, `model_path`, `scan_name`, `scan_path`.
- `stock_allowance`, `layer_height`, `cutter_diameter`, `stepover`, `strategy`, `axis`.
- `voxel_size`, `outlier_k`.
- `output_path`, `post_process_lua_script`, `capture_geometry`, `cancel_flag`.

Defaults:
- `stock_allowance = 0.2`, `layer_height = 0.3`, `cutter_diameter = 6.0`, `stepover = 2.0`, `strategy = HSBA_MACHINE_RING`, `axis = HSBA_MACHINE_AXIS_Z`, `voxel_size = 0.0`, `outlier_k = 0`.

Result fields:
- `success`, `total_layers`, `output_path`, `error_message`, `elapsed_seconds`, `scan_point_count`, `removed_volume`, `geometry_id`.

### Progress Classification
Progress text from both pipelines is classified into stable identifiers. New stage texts must be added to the exact/prefix tables so GUIs keep working.

```mermaid
flowchart TD
Text["Reported stage text"] --> Exact{"Exact match?"}
Exact --> |Yes| StageA["Known stage"]
Exact --> |No| Prefix{"Prefix match?"}
Prefix --> |Yes| StageB["Known stage"]
Prefix --> |No| Unknown["HSBA_STAGE_UNKNOWN"]
```

## Dependency Analysis
- Kinds: `HSBA_PIPELINE_MACHINE` and `HSBA_PIPELINE_COATING` are appended at the end of `HsBaPipelineKind`. Insertion in the middle would break positional indexing in the REST executor.
- Reflection: Both configs register their fields in `param_reflect.hpp`, excluding guard fields (`struct_size`, `capture_geometry`, `cancel_flag`) from the wide schema.
- Job cloning: `job_control.cpp` lists the strings that must be cloned for each kind.
- String freeing: `pipeline_convert.cpp` provides free helpers for config strings.

```mermaid
graph LR
Kind["HsBaPipelineKind<br/>MACHINE=9, COATING=10"] --> Executor["REST executor table"]
Kind --> Reflect["ParamStore reflection<br/>param_reflect.hpp"]
Reflect --> Clone["Job clone list<br/>job_control.cpp"]
Clone --> Convert["String free helpers<br/>pipeline_convert.cpp"]
```

## Performance Considerations
- Parallelism: Coating and machine kernels process levels in parallel; this ensures deterministic outputs regardless of thread count because each level writes its own slot.
- Geometry capture: Enabling `capture_geometry` stores per-layer outlines/fills/supports/path_xyz and produces a `geometry_id` for preview; avoid enabling unless needed due to memory overhead.
- Mask export: For coating, mask writing is separate from program export; a mask failure does not remove the already-written program but still marks the run failed.
- Point-cloud preparation: Voxel size and outlier filtering affect remesh cost; larger voxels reduce computation but lower fidelity.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Null configuration: Both synchronous entry points return an error result when the config pointer is null.
- Foreign exceptions: Exceptions escaping backends are caught at the C boundary and converted to error messages; ensure backend failures do not throw across the ABI.
- Missing model: If neither `model_name` nor `model_path` resolves, the pipeline will fail during load; verify upload binding uses `model_path` for REST multipart.
- Colour source: Colour carriers are only opened when a zone names a colour; ensure the correct format (.obj+.mtl, .ply, or .glb/.gltf) is provided.
- Progress classification: If a new stage text appears, add it to the exact/prefix tables in `progress_stage.cpp` to prevent falling back to `HSBA_STAGE_UNKNOWN`.

## Conclusion
The Coating and Machine pipelines extend the existing post-processing framework with clear separation between kernel algorithms and C ABI marshalling. They integrate consistently with progress classification, ParamStore reflection, job submission, and result views. Following the established conventions—appending kinds, using pool-name/file-path dual inputs, and keeping stage texts in the classification table—ensures compatibility across REST, GUI, and scripting integrations.

[No sources needed since this section summarizes without analyzing specific files]