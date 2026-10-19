# API Reference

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
This document is the comprehensive API reference for HsBaSlicer, focusing on:
- The C ABI exported by DllHsBaSlicer for FDM, SLA, SLS, LOM, TDP (3DP), WAAM, and fully custom Lua-driven pipelines.
- The LibHsBaSlicer C++ library architecture and its core slicing, mesh processing, path generation, support generation, and utility modules.
- Protocol buffer definitions used for cross-language communication.
- Error handling patterns, usage examples, versioning guidance, deprecation policy, and migration notes.

HsBaSlicer is a modular, cross-platform C++ framework for 3D-printing slicers intended for research and production-level pipelines. It exposes both a C ABI shared library and a C++ static/shared library target, with installable CMake configuration and proto-generated bindings.

## Project Structure
The repository organizes APIs into clear layers:
- DllHsBaSlicer: C ABI entry points for each pipeline type.
- pipelinetypes: C-compatible structs, enums, and default initializers for all pipeline configurations and results.
- LibHsBaSlicer: Core C++ slicing capabilities (preprocess, slice, support, fill, floor, path generation, transfer).
- proto: Protobuf messages mirroring pipeline configs/results for multi-language clients.

```mermaid
graph TB
Client["External Client<br/>Java / C# / Python / ..."] --> DLL["DllHsBaSlicer<br/>C ABI"]
DLL --> Types["pipelinetypes<br/>C-compatible types"]
DLL --> Core["LibHsBaSlicer<br/>C++ core"]
Core --> Pre["Preprocess"]
Core --> Slice["Slice"]
Core --> Support["Support"]
Core --> Fill["Fill"]
Core --> Floor["Floor"]
Core --> Path["Path"]
Core --> Transfer["Transfer"]
Proto["Proto Messages"] --> DLL
Proto --> Core
```

## Core Components
This section documents the C ABI endpoints exposed by DllHsBaSlicer. Each pipeline provides:
- A default config creator.
- A synchronous run function.
- An asynchronous run function.
- A result-free function.

All functions are annotated with HSBA_SLICER_API for symbol export/import.

```mermaid
classDiagram
class FdmApi {
+HsBaCreateDefaultConfig()
+HsBaRunFdmPipeline(config, callback, user_data)
+HsBaRunFdmPipelineAsync(config, callback, user_data, result_callback, result_user_data)
+HsBaFreePipelineResult(result)
}
class SlaApi {
+HsBaCreateDefaultSlaConfig()
+HsBaRunSlaPipeline(config, callback, user_data)
+HsBaRunSlaPipelineAsync(config, callback, user_data, result_callback, result_user_data)
+HsBaFreeSlaPipelineResult(result)
}
class SlsApi {
+HsBaCreateDefaultSlsConfig()
+HsBaRunSlsPipeline(config, callback, user_data)
+HsBaRunSlsPipelineAsync(config, callback, user_data, result_callback, result_user_data)
+HsBaFreeSlsPipelineResult(result)
}
class LomApi {
+HsBaCreateDefaultLomConfig()
+HsBaRunLomPipeline(config, callback, user_data)
+HsBaRunLomPipelineAsync(config, callback, user_data, result_callback, result_user_data)
+HsBaFreeLomPipelineResult(result)
}
class TdpApi {
+HsBaCreateDefaultTdpConfig()
+HsBaRunTdpPipeline(config, callback, user_data)
+HsBaRunTdpPipelineAsync(config, callback, user_data, result_callback, result_user_data)
+HsBaFreeTdpPipelineResult(result)
}
class WaamApi {
+HsBaCreateDefaultWaamConfig()
+HsBaRunWaamPipeline(config, callback, user_data)
+HsBaRunWaamPipelineAsync(config, callback, user_data, result_callback, result_user_data)
+HsBaFreeWaamPipelineResult(result)
}
class CustomApi {
+HsBaCreateDefaultCustomConfig()
+HsBaRunCustomPipeline(config, callback, user_data)
+HsBaRunCustomPipelineAsync(config, callback, user_data, result_callback, result_user_data)
+HsBaFreeCustomPipelineResult(result)
}
```

## Architecture Overview
Each pipeline follows a consistent flow:
- Preprocess model loading.
- Slice geometry into layers.
- Optional support generation.
- Optional fill or floor generation.
- Export to target format (G-code, layer images zip, robot program, or Lua-defined output).

```mermaid
flowchart TD
Start(["Start Pipeline"]) --> Load["Load Model"]
Load --> Slice["Slice Layers"]
Slice --> Support{"Support Needed?"}
Support --> |Yes| GenSupport["Generate Support"]
Support --> |No| NextStage["Next Stage"]
GenSupport --> NextStage
NextStage --> Format{"Target Format"}
Format --> |FDM G-code| Gcode["Generate G-code Paths"]
Format --> |SLA Images| Slax["Generate Layer Images + Zip"]
Format --> |SLS/LOM/TDP| LuaExport["Lua Export Script"]
Format --> |WAAM Robot| Robot["Robot Program Output"]
Gcode --> End(["End"])
Slax --> End
LuaExport --> End
Robot --> End
```

## Detailed Component Analysis

### FDM Pipeline API (DllHsBaSlicer)
- Default config: HsBaCreateDefaultConfig returns HsBaFdmPipelineConfig_t with defaults.
- Sync run: HsBaRunFdmPipeline executes Preprocess -> Slice -> Support -> Fill -> Path Generation.
- Async run: HsBaRunFdmPipelineAsync uses coroutines; completion delivered via HsBaResultCallback.
- Result free: HsBaFreePipelineResult releases gcode_content and error_message.

Key configuration fields include model_name/model_path, layer_height/first_layer_height, fill parameters, support parameters, path/print settings, firmware selection, nozzle/filament specs, temperatures, retraction, optional Lua scripts for support/infill, and output_path.

Result fields include success, total_layers, gcode_content, error_message, elapsed_seconds.

```mermaid
sequenceDiagram
participant App as "Client App"
participant FDM as "HsBaRunFdmPipeline"
participant Core as "LibHsBaSlicer Core"
participant Lua as "Optional Lua Scripts"
participant FS as "File System"
App->>FDM : Call with HsBaFdmPipelineConfig_t
FDM->>Core : Preprocess -> Slice -> Support -> Fill -> Path
Core->>Lua : Invoke support/infill if configured
Core->>FS : Write G-code if output_path set
Core-->>FDM : HsBaFdmPipelineResult_t
FDM-->>App : Return result
```

### SLA Pipeline API (DllHsBaSlicer)
- Default config: HsBaCreateDefaultSlaConfig returns HsBaSlaPipelineConfig_t with defaults.
- Sync run: HsBaRunSlaPipeline executes Preprocess -> Slice -> Floor -> Support -> Export (zip).
- Async run: HsBaRunSlaPipelineAsync completes via HsBaSlaResultCallback.
- Result free: HsBaFreeSlaPipelineResult releases export_path and error_message.

Configuration includes model inputs, slice settings, exposure/lift/retract parameters, floor/raft options, support parameters, Lua customization for support/floor/export, image format/size, and output_path.

Result fields include success, total_layers, export_path, error_message, elapsed_seconds.

```mermaid
sequenceDiagram
participant App as "Client App"
participant SLA as "HsBaRunSlaPipeline"
participant Core as "LibHsBaSlicer Core"
participant Lua as "Optional Lua Scripts"
participant FS as "File System"
App->>SLA : Call with HsBaSlaPipelineConfig_t
SLA->>Core : Preprocess -> Slice -> Floor -> Support -> Export
Core->>Lua : Invoke support/floor/export if configured
Core->>FS : Write zip/images if output_path set
Core-->>SLA : HsBaSlaPipelineResult_t
SLA-->>App : Return result
```

### SLS Pipeline API (DllHsBaSlicer)
- Default config: HsBaCreateDefaultSlsConfig returns HsBaSlsPipelineConfig_t with defaults.
- Sync run: HsBaRunSlsPipeline executes Preprocess -> Slice -> Export (Lua script required).
- Async run: HsBaRunSlsPipelineAsync completes via HsBaSlsResultCallback.
- Result free: HsBaFreeSlsPipelineResult releases export_path and error_message.

Configuration includes model inputs, slice settings, laser/power/scan/hatch/bed temperature, required export_lua_script/export_lua_func, and output_path.

Result fields include success, total_layers, export_path, error_message, elapsed_seconds.

```mermaid
sequenceDiagram
participant App as "Client App"
participant SLS as "HsBaRunSlsPipeline"
participant Core as "LibHsBaSlicer Core"
participant Lua as "Export Lua Script"
participant FS as "File System"
App->>SLS : Call with HsBaSlsPipelineConfig_t
SLS->>Core : Preprocess -> Slice -> Export
Core->>Lua : Execute export_sls (or configured function)
Core->>FS : Write output file if output_path set
Core-->>SLS : HsBaSlsPipelineResult_t
SLS-->>App : Return result
```

### LOM Pipeline API (DllHsBaSlicer)
- Default config: HsBaCreateDefaultLomConfig returns HsBaLomPipelineConfig_t with defaults.
- Sync run: HsBaRunLomPipeline executes Preprocess -> Slice -> Export (Lua script required).
- Async run: HsBaRunLomPipelineAsync completes via HsBaLomResultCallback.
- Result free: HsBaFreeLomPipelineResult releases export_path and error_message.

Configuration includes model inputs, sheet thickness/first layer, cut speed/margin/power, bond temperature/pressure/time, seal_contour, cut_mode, required export_lua_script/export_lua_func, and output_path.

Result fields include success, total_layers, export_path, error_message, elapsed_seconds.

```mermaid
sequenceDiagram
participant App as "Client App"
participant LOM as "HsBaRunLomPipeline"
participant Core as "LibHsBaSlicer Core"
participant Lua as "Export Lua Script"
participant FS as "File System"
App->>LOM : Call with HsBaLomPipelineConfig_t
LOM->>Core : Preprocess -> Slice -> Export
Core->>Lua : Execute export_lom (or configured function)
Core->>FS : Write output file if output_path set
Core-->>LOM : HsBaLomPipelineResult_t
LOM-->>App : Return result
```

### TDP (3DP) Pipeline API (DllHsBaSlicer)
- Default config: HsBaCreateDefaultTdpConfig returns HsBaTdpPipelineConfig_t with defaults.
- Sync run: HsBaRunTdpPipeline executes Preprocess -> Slice -> Export (Lua script required).
- Async run: HsBaRunTdpPipelineAsync completes via HsBaTdpResultCallback.
- Result free: HsBaFreeTdpPipelineResult releases export_path and error_message.

Configuration includes model inputs, slice settings, head_count, drop_spacing, binder_saturation, ink_curing_time, bed_temperature, binder_mode, required export_lua_script/export_lua_func, output_path, and spiral_mode.

Result fields include success, total_layers, export_path, error_message, elapsed_seconds.

```mermaid
sequenceDiagram
participant App as "Client App"
participant TDP as "HsBaRunTdpPipeline"
participant Core as "LibHsBaSlicer Core"
participant Lua as "Export Lua Script"
participant FS as "File System"
App->>TDP : Call with HsBaTdpPipelineConfig_t
TDP->>Core : Preprocess -> Slice -> Export
Core->>Lua : Execute export_tdp (or configured function)
Core->>FS : Write output file if output_path set
Core-->>TDP : HsBaTdpPipelineResult_t
TDP-->>App : Return result
```

### WAAM Pipeline API (DllHsBaSlicer)
- Default config: HsBaCreateDefaultWaamConfig returns HsBaWaamPipelineConfig_t with defaults.
- Sync run: HsBaRunWaamPipeline executes Preprocess -> Slice -> Robot path export.
- Async run: HsBaRunWaamPipelineAsync completes via HsBaWaamResultCallback.
- Result free: HsBaFreeWaamPipelineResult releases output_path and error_message.

Configuration includes model inputs, bead/layer height, travel speed, wire feed speed, arc current/voltage, gas flow rate, material, welding process, protection method, shielding gas, interpass temperature, robot_type, optional path_lua_script/path_lua_func, output_path, and spiral_mode.

Result fields include success, total_layers, output_path, error_message, elapsed_seconds.

```mermaid
sequenceDiagram
participant App as "Client App"
participant WAAM as "HsBaRunWaamPipeline"
participant Core as "LibHsBaSlicer Core"
participant Lua as "Optional Path Lua Script"
participant FS as "File System"
App->>WAAM : Call with HsBaWaamPipelineConfig_t
WAAM->>Core : Preprocess -> Slice -> Robot Path
Core->>Lua : Generate robot code if path_lua_script set
Core->>FS : Write robot program if output_path set
Core-->>WAAM : HsBaWaamPipelineResult_t
WAAM-->>App : Return result
```

### Custom Lua Pipeline API (DllHsBaSlicer)
- Default config: HsBaCreateDefaultCustomConfig returns HsBaCustomPipelineConfig_t with defaults.
- Sync run: HsBaRunCustomPipeline executes a fully Lua-driven workflow defined by pipeline_lua_script or pipeline_lua_source, exposing the global HsBa table with slicing building blocks.
- Async run: HsBaRunCustomPipelineAsync completes via HsBaCustomResultCallback.
- Result free: HsBaFreeCustomPipelineResult releases output_path, result_string, and error_message.

Configuration includes pipeline_lua_script/pipeline_lua_source, entry_func, config_json, optional model_name/model_path, and output_path.

Result fields include success, total_layers, output_path, result_string, error_message, elapsed_seconds.

```mermaid
sequenceDiagram
participant App as "Client App"
participant Custom as "HsBaRunCustomPipeline"
participant LuaEnv as "Lua Environment"
participant FS as "File System"
App->>Custom : Call with HsBaCustomPipelineConfig_t
Custom->>LuaEnv : Load script/source, call entry_func
LuaEnv->>FS : Write outputs as defined by script
LuaEnv-->>Custom : Return result_string, output_path, layers
Custom-->>App : HsBaCustomPipelineResult_t
```

## Dependency Analysis
The C ABI depends on:
- dllexport.h for symbol visibility.
- pipelinetypes/pipeline_types.h for POD config/result types and default initializers.
- LibHsBaSlicer core modules for actual processing.

```mermaid
graph LR
DLLEXP["dllexport.h"] --> FDH["fdm_pipeline.h"]
DLLEXP --> SLAH["sla_pipeline.h"]
DLLEXP --> SLSH["sls_pipeline.h"]
DLLEXP --> LOH["lom_pipeline.h"]
DLLEXP --> TDH["tdp_pipeline.h"]
DLLEXP --> WAH["waam_pipeline.h"]
DLLEXP --> CUH["custom_pipeline.h"]
TYPES["pipeline_types.h"] --> FDH
TYPES --> SLAH
TYPES --> SLSH
TYPES --> LOH
TYPES --> TDH
TYPES --> WAH
TYPES --> CUH
```

## Performance Considerations
- Use async APIs when integrating with UI threads to avoid blocking.
- Prefer setting output_path to write directly to disk instead of holding large strings in memory.
- For FDM, enabling spiral_mode reduces per-layer infill/support computation at the cost of continuous outer-wall deposition.
- For SLA, selecting PNG vs JPEG affects output size and processing time.
- For SLM/SLS/LOM/TDP/WAAM, tuning hatch spacing, scan speed, and bed temperature impacts throughput and quality.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing export_lua_script for SLS/LOM/TDP: Ensure the required Lua export script is provided; otherwise the pipeline cannot produce output.
- Null callbacks: Progress callbacks can be NULL; result callbacks must not be NULL for async runs.
- Memory leaks: Always call the corresponding HsBaFree*PipelineResult function after using results.
- Invalid paths: Validate model_path and output_path before calling pipeline functions.
- Lua errors: Check error_message in results; inspect Lua script paths and function names.

Error handling pattern:
- Check result.success.
- If false, read error_message and log it.
- Free allocated strings using the appropriate HsBaFree* function.

## Conclusion
HsBaSlicer provides a robust, extensible set of slicing pipelines through a stable C ABI and a rich C++ library. Clients should prefer async APIs for responsiveness, configure pipelines via the provided default creators, and leverage Lua scripting for customization. Proper error handling and resource cleanup are essential for reliable integration.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Protocol Buffer Definitions
Cross-language clients may use the following proto messages to construct pipeline configurations and parse results:
- FDM: msg_fdm_pipeline_config, msg_fdm_pipe_result
- SLA: sla_pipe_config, sla_pipe_result
- SLS: sls_pipe_config, sls_pipe_result
- LOM: lom_pipe_config, lom_pipe_result
- TDP: tdp_pipe_config, tdp_pipe_result
- WAAM: waam_pipe_config, waam_pipe_result

These messages mirror the C ABI structs and enums, enabling serialization across languages.

```mermaid
erDiagram
MSG_FDM_PIPELINE_CONFIG {
string fdm_pipe_config_model_name
string fdm_pipe_config_model_path
float fdm_pipe_config_layer_height
float fdm_pipe_config_first_layer_height
double fdm_pipe_config_fill_space
msg_fdm_filltype fdm_pipe_config_fill_type
double fdm_pipe_config_fill_angle
int32 fdm_pipe_config_wall_count
int32 fdm_pipe_config_top_layer_count
int32 fdm_pipe_config_bottom_layer_count
bool fdm_pipe_config_support_enable
float fdm_pipe_config_support_angle
float fdm_pipe_config_support_gap
float fdm_pipe_config_support_support_diameter
float fdm_pipe_config_support_density
msg_fdm_support_pattern fdm_pipe_config_support_pattern
int32 fdm_pipe_config_interface_layers
float fdm_pipe_config_interface_density
float fdm_pipe_config_line_width
float fdm_pipe_config_print_speed
float fdm_pipe_config_travel_speed
float fdm_pipe_config_extrusion_multiplier
msg_fdm_gcode_firmware fdm_pipe_config_gcode_firmware
float fdm_pipe_config_nozzle_diameter
float fdm_pipe_config_filament_diameter
float fdm_pipe_config_nozzle_temp
float fdm_pipe_config_bed_temp
float fdm_pipe_config_retract_length
float fdm_pipe_config_retract_speed
float fdm_pipe_config_first_layer_speed
string fdm_pipe_config_support_lua_script
string fdm_pipe_config_support_lua_func
string fdm_pipe_config_infill_lua_script
string fdm_pipe_config_infill_lua_func
string fdm_pipe_config_output_path
bool fdm_pipe_config_spiral_mode
}
MSG_FDM_PIPE_RESULT {
bool fdm_pipe_result_success
int32 fdm_pipe_result_total_layers
string fdm_pipe_result_gcode_content
string fdm_pipe_result_error_message
double fdm_pipe_result_elapsed_seconds
}
```

### Versioning, Deprecation Policy, and Migration Notes
- Version information is available via installed headers and runtime queries as described in the README.
- When upgrading:
  - Compare struct layouts and enum values between versions.
  - Update proto definitions if field numbers change.
  - Review deprecations in header comments and README installation/export sections.
- Migration steps:
  - Replace deprecated config fields with new ones.
  - Adjust Lua script interfaces if pipeline stages changed.
  - Rebuild dependent applications against updated headers and libraries.