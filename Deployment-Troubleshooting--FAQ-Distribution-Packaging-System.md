# Distribution Packaging System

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
This document describes the distribution packaging system for two post-processing pipeline kinds: MACHINE (subtractive machining/grinding driven by a measured point cloud) and COATING (paint/plating/inkjet, non-subtractive). Both are exposed through a stable C ABI in DllHsBaSlicer and implemented as kernels in LibHsBaSlicer. The REST API layer dispatches jobs to these pipelines, supports multipart model upload, config conversion between proto/text, job lifecycle management, geometry inspection, package download, parameter persistence, and authorization.

The design follows an established contract: stage logic lives in the kernel, while the DLL only marshals configuration and results across the C boundary. Kinds are appended at the end of the enum and table so that positional indexing remains safe.

## Project Structure
The relevant parts of the repository are organized into three layers:

- Types and ABI contracts: `pipelinetypes/pipeline_types.h` defines all pipeline kind enums, config/result structs, progress callbacks, and default initializers.
- C ABI adapters: `DllHsBaSlicer/*_pipeline.{h,cpp}` validate arguments, wrap progress callbacks, call the kernel, convert native outputs into malloc-owned C results, and register geometry snapshots.
- Kernel orchestration: `LibHsBaSlicer/Pipeline/*_pipeline.{hpp,cpp}` implement the actual stage sequences, geometry operations, and export.
- REST integration: `restapi/pipeline_executor.cpp` builds a per-kind operation table; `restapi/routes.cpp` registers HTTP endpoints and handles multipart submission, config conversion, job queueing, result retrieval, geometry/package access, parameters, and auth.
- Progress classification: `DllHsBaSlicer/progress_stage.cpp` maps free-form stage text to stable stage identifiers used by GUIs.

```mermaid
graph TB
Client["Client"] --> Routes["REST routes<br/>routes.cpp"]
Routes --> Executor["Kind dispatcher<br/>pipeline_executor.cpp"]
Executor --> MachineABI["Machine C ABI<br/>machine_pipeline.cpp/.h"]
Executor --> CoatingABI["Coating C ABI<br/>coating_pipeline.cpp/.h"]
MachineABI --> MachineKernel["Machine kernel<br/>machine_pipeline.cpp/.hpp"]
CoatingABI --> CoatingKernel["Coating kernel<br/>coating_pipeline.cpp/.hpp"]
MachineKernel --> ExportM["Machine exporter"]
CoatingKernel --> ExportC["Coating exporter"]
Routes --> JobMgr["Job manager / uploads"]
Routes --> ParamStore["Param store"]
```

## Core Components
- Pipeline kinds and wire names:
  - `HSBA_PIPELINE_MACHINE = 9`, wire name `"machine"`.
  - `HSBA_PIPELINE_COATING = 10`, wire name `"coating"`.
  - `HSBA_PIPELINE_KIND_COUNT = 11`.
- Config/result types:
  - `HsBaMachinePipelineConfig_t` / `HsBaMachinePipelineResult_t`: target CAD + optional scan, stock allowance, cutter/stepover, strategy/axis, voxel/outlier filters, output path, Lua post-process injection, capture_geometry, cancel_flag. Result includes total_layers, output_path, error_message, elapsed_seconds, scan_point_count, removed_volume, geometry_id.
  - `HsBaCoatingPipelineConfig_t` / `HsBaCoatingPipelineResult_t`: part model, mode (paint/plating/inkjet), coat thickness, zones JSON, color source path, spray pitch/standoff/axis/samples_per_turn, robot brand, output path, mask export, Lua export override, capture_geometry, cancel_flag. Result includes zone_count, coat_volume, mask_dir, color_channel_count, geometry_id.
- Default initializers:
  - `HsBaMachineConfigDefault()` sets defaults such as stock_allowance=0.2, layer_height=0.3, cutter_diameter=6.0, stepover=2.0, strategy=ring, axis=Z, voxel_size=0, outlier_k=0, export_mask_images=1.
  - `HsBaCoatingConfigDefault()` sets defaults such as mode=paint, coat_thickness=0.02, spray_pitch=4.0, spray_standoff=20.0, samples_per_turn=64, export_mask_images=1.
- Progress stages:
  - New stages added from 19 onward: ALIGN=19, REMESH=20, STOCK=21, TOOLPATH=22, ZONE=23, SPRAY=24. Text mapping is centralized in `progress_stage.cpp`.

## Architecture Overview
The runtime flow for both new kinds mirrors existing ones:

- REST route receives request, validates kind, deserializes config, binds uploaded model/color, optionally enables geometry capture, submits to job queue.
- Job executor selects the kind’s operation table entry, calls the C ABI run function.
- C ABI adapter wraps progress callback, invokes the kernel, converts native output to C result, captures geometry snapshot if requested.
- Kernel performs staged processing and writes outputs; errors surface via success/error fields and cancellation via a "Cancelled:" prefix.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Routes as "routes.cpp"
participant Exec as "pipeline_executor.cpp"
participant MABI as "machine_pipeline.cpp"
participant MKer as "machine_pipeline.cpp (kernel)"
participant CABI as "coating_pipeline.cpp"
participant CKer as "coating_pipeline.cpp (kernel)"
Client->>Routes : POST /api/jobs or /api/jobs/{kind}
Routes->>Exec : RunPipeline(kind, config)
alt machine
Exec->>MABI : HsBaRunMachinePipeline(...)
MABI->>MKer : RunMachine(cfg, hooks)
MKer-->>MABI : MachineOutput
MABI-->>Exec : SliceOutcome
else coating
Exec->>CABI : HsBaRunCoatingPipeline(...)
CABI->>CKer : RunCoating(cfg, hooks)
CKer-->>CABI : CoatingOutput
CABI-->>Exec : SliceOutcome
end
Exec-->>Routes : outcome
Routes-->>Client : 202/200 with status/result
```

## Detailed Component Analysis

### MACHINE Pipeline (Subtractive Post-Processing)
- C ABI:
  - `HsBaCreateDefaultMachineConfig()`, `HsBaRunMachinePipeline(...)`, `HsBaRunMachinePipelineAsync(...)`, `HsBaFreeMachinePipelineResult(...)`.
  - Async uses a thunk and delegates to the legacy job machinery; the completion callback receives a borrowed result owned by the job.
- Kernel:
  - `RunMachine(cfg, hooks)` orchestrates LoadModel → Align → Remesh → Stock → Toolpath → WriteFile.
  - Planning frame is rotated onto +Z; paths are mapped back to the part frame. If no scan is provided, the nominal allowance band is machined.
  - Strategy options: ring (offset fill) or zigzag; tool radius shrinks the band before tiling so passes do not cut into finished surfaces.
  - Outputs: `.nc`/`.gcode` tool path file; optional Lua post-process script injects CAM words (spindle/tool change).
  - Geometry capture: outlines (CAD cross-section), fills (band to remove), continuous path (tool centres), per-layer z heights.

```mermaid
flowchart TD
Start(["RunMachine"]) --> Load["LoadModel<br/>resolve target CAD"]
Load --> Align["Align<br/>optional scan load + outlier filter"]
Align --> Remesh["Remesh<br/>point cloud to mesh"]
Remesh --> Stock["Stock<br/>compute removal band per level"]
Stock --> Toolpath["Toolpath<br/>ring/zigzag passes per level"]
Toolpath --> Write["WriteFile<br/>SaveMachinePath"]
Write --> End(["Success/Failure/Cancellation"])
```

### COATING Pipeline (Paint/Plating/Inkjet)
- C ABI:
  - `HsBaCreateDefaultCoatingConfig()`, `HsBaRunCoatingPipeline(...)`, `HsBaRunCoatingPipelineAsync(...)`, `HsBaFreeCoatingPipelineResult(...)`.
  - Async uses a thunk and delegates to the legacy job machinery; the completion callback receives a borrowed result owned by the job.
- Kernel:
  - `RunCoating(cfg, hooks)` orchestrates LoadModel → Zone → Spray → Export (+ masks).
  - Zones are height-banded; each zone produces a rising helix pass around the part silhouette at configured standoff.
  - Color support: optional color source mesh resolves zone colors to palette channels; per-channel mask stacks are written under the same directory when requested.
  - Outputs: robot program plus optional per-level mask images; geometric coat volume budget computed from offset area difference.
  - Geometry capture: outlines (part or coated envelope depending on mode), fills (masks), continuous gun path.

```mermaid
flowchart TD
Start(["RunCoating"]) --> Load["LoadModel<br/>resolve part"]
Load --> Zone["Zone<br/>parse zones_json, bind color source"]
Zone --> Spray["Spray<br/>slice levels, build turns, compute volumes"]
Spray --> Preview["Preview capture<br/>outlines/fills/path"]
Preview --> Export["Export<br/>SaveCoatingProgram + masks"]
Export --> End(["Success/Failure/Cancellation"])
```

### REST Integration for Post-Processing Kinds
- Kind registration:
  - `pipeline_executor.cpp` defines per-kind operations via a macro and appends MACHINE and COATING entries at indices 9 and 10. Positional array is guarded by static_asserts.
- Multipart submission:
  - `routes.cpp` accepts `config` and `model` parts; for COATING, an optional `color` part is accepted and bound to `color_source_path`. Model path is injected into the reflected `model_path` field.
- Config conversion:
  - `/api/config/convert` supports proto↔text conversion using the kind-specific reflectors.
- Job lifecycle:
  - Submit returns 202 with Location; GET status, GET result (inline content or downloadable file), DELETE, and cancellation are supported.
- Geometry and packages:
  - Geometry summary, per-layer rings, continuous path, and package listing/download are available when geometry capture was enabled or the pipeline produced an archive.
- Parameters:
  - Save/load pipeline parameters via ParamStore; connection filled from server config.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Routes as "routes.cpp"
participant Exec as "pipeline_executor.cpp"
participant Pool as "UploadStore"
participant Jobs as "JobManager"
Client->>Routes : POST /api/jobs{?kind=} multipart(config,model[,color])
Routes->>Pool : Store model(+color), adopt
Routes->>Routes : DeserializeConfig + BindUploadedModel(+Color)
Routes->>Jobs : Submit(kind, config, arena, id)
Jobs-->>Routes : id
Routes-->>Client : 202 + Location
Client->>Routes : GET /api/jobs/{id}/result
Routes->>Jobs : Outcome(id)
Jobs-->>Routes : inline_content or output_path
Routes-->>Client : 200 body or file
```

## Dependency Analysis
- Enum ordering and table alignment:
  - `HsBaPipelineKind` values are appended at the end; `pipeline_executor.cpp` asserts positions and indexes a `std::array` by position. Inserting a kind in the middle would break later entries.
- Reflection and serialization:
  - Each kind has `TypeInfo`, `from_proto`, `to_proto`, and `free_strings` functions wired through the macro-generated namespace.
- Progress text mapping:
  - Stage strings emitted by kernels map to stable IDs via exact and prefix rules in `progress_stage.cpp`; new stages must be added there.

```mermaid
classDiagram
class HsBaPipelineKind {
<<enum>>
+FDM
+SLA
+SLS
+SLM
+LOM
+TDP
+WAAM
+CUSTOM
+FILETRANSFER
+MACHINE
+COATING
+KIND_COUNT
}
class KindOps {
+name : string
+typeinfo()
+create()
+destroy()
+run()
+from_proto()
+to_proto()
+free_strings()
+set_capture()
+set_cancel()
}
class PipelineExecutor {
+KindTable()
+ParseKind(name)
+RunPipeline(kind, cfg, cb, ud)
+ConfigFromProto(...)
+ConfigToProto(...)
}
HsBaPipelineKind --> KindOps : "indexed by value"
PipelineExecutor --> KindOps : "uses"
```

## Performance Considerations
- Parallel layer processing:
  - Both kernels use `ParallelForLayers` to tile independent levels across threads, ensuring deterministic single-thread behavior while leveraging concurrency.
- Geometry capture overhead:
  - Enabling `capture_geometry` increases memory usage due to storing outlines, fills, and continuous paths; it should be requested only when needed (e.g., via `?geometry=1`).
- Point cloud remeshing:
  - For MACHINE, remeshing and statistical outlier filtering can be expensive; set `voxel_size` and `outlier_k` appropriately to balance quality and speed.
- Mask generation:
  - For COATING, exporting per-level masks and per-color channel masks adds I/O; disable when not required (`export_mask_images=0`) to reduce runtime.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Common errors and diagnostics:
  - Missing inputs:
    - MACHINE requires a target model (`model_name` or `model_path`). Without a scan, the nominal allowance band is still machined.
    - COATING requires a part model; if zones reference colors, a color source must be provided.
  - Configuration validation:
    - Invalid `zones_json` (not an object array) throws an argument error.
    - Negative offsets or inverted bands are skipped; empty zones fall back to one zone over the whole part.
  - Cancellation:
    - Kernels throw a cancellation error; the C ABI callers detect the "Cancelled:" prefix to distinguish from failures.
  - REST responses:
    - 400 for invalid config/body, 404 for unknown kind/job/output, 409 for cancelled/not-finished-successfully, 413 for oversized files, 429 for full job queue, 503 for disabled uploads or paramstore.
  - Progress labels:
    - Ensure new stage texts are added to `progress_stage.cpp` tables so GUIs classify them correctly.

## Conclusion
The MACHINE and COATING post-processing pipelines extend the distribution packaging system with subtractive and non-subtractive workflows. They adhere to the established Kernel/DLL split, expose stable C ABIs, integrate fully with the REST API’s job lifecycle, config conversion, geometry inspection, and parameter persistence, and maintain backward compatibility through tail-only enum growth and centralized progress text mapping. Proper configuration of inputs, strategies, and geometry capture ensures predictable performance and reliable outputs for downstream manufacturing systems.