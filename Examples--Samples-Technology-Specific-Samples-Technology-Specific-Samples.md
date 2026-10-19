# Technology-Specific Samples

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
This document provides technology-specific samples for four manufacturing processes implemented in HsBaSlicer: TDP (Tape Deposition Process / binder jetting), LOM (Laminated Object Manufacturing), SLM (Selective Laser Melting), and WAAM (Wire Arc Additive Manufacturing). For each process, it explains the pipeline entry points, configuration options, material and process parameters, output formats, and how to adapt the generic slicing pipeline to the unique requirements of the technology.

The repository exposes C ABI functions for synchronous and asynchronous execution, protocol buffer definitions for configuration and results, and sample applications that demonstrate minimal usage, custom parameterization, async execution, and spiral/vase-mode behavior where applicable. Export scripts are Lua-based for most technologies; WAAM additionally supports a built-in robot code generator or a custom Lua path script.

## Project Structure
The relevant implementation is split across three layers:
- C ABI headers define the public pipeline API for each technology.
- Protocol buffer files define typed configuration and result messages.
- Sample applications show how to configure and run pipelines, plus Lua export/path scripts.

```mermaid
graph TB
subgraph "C ABI"
TDP_API["tdp_pipeline.h"]
LOM_API["lom_pipeline.h"]
SLM_API["slm_pipeline.h"]
WAAM_API["waam_pipeline.h"]
end
subgraph "Protocol Buffers"
TDP_PROTO["tdp_pipeline.proto"]
LOM_PROTO["lom_pipeline.proto"]
SLM_PROTO["slm_pipeline.proto"]
WAAM_PROTO["waam_pipeline.proto"]
end
subgraph "Samples"
TDP_MAIN["samples/TDP/main.cpp"]
LOM_MAIN["samples/LOM/main.cpp"]
SLM_MAIN["samples/SLM/main.cpp"]
WAAM_MAIN["samples/WAAM/main.cpp"]
TDP_LUA["samples/TDP/scripts/my_tdp_export.lua"]
LOM_LUA["samples/LOM/scripts/my_lom_export.lua"]
SLM_LUA["samples/SLM/scripts/my_slm_export.lua"]
WAAM_LUA["samples/WAAM/scripts/my_waam_path.lua"]
end
TDP_MAIN --> TDP_API
LOM_MAIN --> LOM_API
SLM_MAIN --> SLM_API
WAAM_MAIN --> WAAM_API
TDP_API --> TDP_PROTO
LOM_API --> LOM_PROTO
SLM_API --> SLM_PROTO
WAAM_API --> WAAM_PROTO
TDP_MAIN --> TDP_LUA
LOM_MAIN --> LOM_LUA
SLM_MAIN --> SLM_LUA
WAAM_MAIN --> WAAM_LUA
```

## Core Components
Each technology exposes a consistent C ABI surface:
- A default configuration constructor.
- A synchronous run function returning a result struct.
- An asynchronous run function with progress and completion callbacks.
- A result-freeing function.

| Technology | Default Config Function | Sync Run Function | Async Run Function | Result Free Function |
|---|---|---|---|---|
| TDP | `HsBaCreateDefaultTdpConfig` | `HsBaRunTdpPipeline` | `HsBaRunTdpPipelineAsync` | `HsBaFreeTdpPipelineResult` |
| LOM | `HsBaCreateDefaultLomConfig` | `HsBaRunLomPipeline` | `HsBaRunLomPipelineAsync` | `HsBaFreeLomPipelineResult` |
| SLM | `HsBaCreateDefaultSlmConfig` | `HsBaRunSlmPipeline` | `HsBaRunSlmPipelineAsync` | `HsBaFreeSlmPipelineResult` |
| WAAM | `HsBaCreateDefaultWaamConfig` | `HsBaRunWaamPipeline` | `HsBaRunWaamPipelineAsync` | `HsBaFreeWaamPipelineResult` |

All APIs accept a configuration pointer, an optional progress callback, and optional user data. The synchronous functions return a result object containing success status, layer count, output path, error message, and elapsed time.

## Architecture Overview
The generic pipeline structure is adapted per technology as follows:
- TDP, LOM, and SLM follow a Preprocess → Slice → Export flow, where the export step is driven by a Lua script that packages per-layer geometry and process configuration into a zip archive and optionally registers metadata in a database.
- WAAM follows a Preprocess → Slice → Robot Path Export flow. It can generate built-in robot programs (ABB/KUKA/FANUC) or delegate to a custom Lua path script that returns a complete robot program text.

```mermaid
flowchart TD
Start(["Start"]) --> Preprocess["Preprocess Model"]
Preprocess --> Slice["Slice Geometry"]
Slice --> Tech{"Technology"}
Tech --> |TDP| TDPExport["Lua Export Script<br/>zip + database registration"]
Tech --> |LOM| LOMExport["Lua Export Script<br/>zip + database registration"]
Tech --> |SLM| SLMExport["Lua Export Script<br/>zip + database registration"]
Tech --> |WAAM| WAAMPath["Robot Path Export<br/>Built-in or Lua path script"]
TDPExport --> End(["End"])
LOMExport --> End
SLMExport --> End
WAAMPath --> End
```

## Detailed Component Analysis

### TDP (Tape Deposition Process / Binder Jetting)
TDP is modeled as a powder-bed binder jetting process. The pipeline slices per layer and hands binder-jet outlines and head/curing parameters to a Lua export script. Output is a zip archive whose contents are controlled by the script.

Key configuration fields (from proto):
- Model identity: model name and path.
- Layering: layer height and first layer height.
- Head and binder parameters: head nozzle count, drop spacing, binder saturation, ink curing time, bed temperature.
- Binder mode: full color, single channel, sintering-assisted.
- Export control: Lua script path, Lua function name, output path.
- Spiral mode: expose a continuous rising spiralized deposition path to the export script while still keeping per-layer images.

Typical workflow:
1. Create default config.
2. Set model path and Lua export script/function.
3. Optionally set binder/head parameters and spiral mode.
4. Run sync or async pipeline.
5. Inspect result and free memory.

```mermaid
sequenceDiagram
participant App as "TDP Sample App"
participant API as "HsBaRunTdpPipeline"
participant Pipeline as "TDP Pipeline"
participant Lua as "my_tdp_export.lua"
participant FS as "File System"
App->>API : "Configure + RunSync"
API->>Pipeline : "Preprocess -> Slice"
Pipeline->>Lua : "Invoke export_tdp()"
Lua->>FS : "Write zip + README"
Lua-->>Pipeline : "{success, export_path}"
Pipeline-->>App : "Result{success,total_layers,export_path,elapsed}"
```

Configuration table (selected fields):
| Field | Meaning | Notes |
|---|---|---|
| tdp_pipe_config_model_name | Model identifier | Used for logging/metadata |
| tdp_pipe_config_model_path | STL or mesh input path | Required |
| tdp_pipe_config_layer_height | Layer thickness | Millimeters |
| tdp_pipe_config_first_layer_height | First layer thickness | Millimeters |
| tdp_pipe_config_head_count | Nozzle count | Controls print head resolution |
| tdp_pipe_config_drop_spacing | Drop spacing | Millimeters |
| tdp_pipe_config_binder_saturation | Binder saturation | Range [0,1] |
| tdp_pipe_config_ink_curing_time | Per-layer curing time | Seconds |
| tdp_pipe_config_bed_temperature | Bed temperature | Celsius |
| tdp_pipe_config_binder_mode | Full color / single / sintering | Enum |
| tdp_pipe_config_export_lua_script | Export script path | Required |
| tdp_pipe_config_export_lua_func | Export function name | Required |
| tdp_pipe_config_output_path | Zip output path | Required |
| tdp_pipe_config_spiral_mode | Continuous spiral path | Boolean flag |

Material considerations:
- Binder saturation and curing time affect interlayer bonding and dimensional stability.
- Bed temperature influences powder handling and binder penetration.
- Head count and drop spacing determine resolution and throughput.

Output format:
- Zip archive containing:
  - config.json with process parameters.
  - Per-layer polygon JSON files under layers/.
  - Optional README and database registration entries.

Adapting the generic pipeline:
- Use the TDP C ABI functions.
- Provide a Lua export script that archives config and layer images.
- Enable spiral mode when a continuous rising deposition path is desired.

### LOM (Laminated Object Manufacturing)
LOM models sheet-bonding and contour-cutting. Each “layer” corresponds to a physical sheet thickness; contours are cut then bonded. Cut and bond parameters are passed via the Lua export script’s configuration JSON.

Key configuration fields (from proto):
- Model identity: model name and path.
- Sheet thickness: layer height and first layer height.
- Cutting parameters: cut speed, cut margin, cut power, seal contour, cut mode (contour or halftone).
- Bonding parameters: bond temperature, bond pressure, bond time.
- Export control: Lua script path, Lua function name, output path.

Typical workflow:
1. Create default config.
2. Set model path and Lua export script/function.
3. Configure cut/bond parameters.
4. Run sync or async pipeline.
5. Inspect result and free memory.

```mermaid
sequenceDiagram
participant App as "LOM Sample App"
participant API as "HsBaRunLomPipeline"
participant Pipeline as "LOM Pipeline"
participant Lua as "my_lom_export.lua"
participant FS as "File System"
App->>API : "Configure + RunSync"
API->>Pipeline : "Preprocess -> Slice"
Pipeline->>Lua : "Invoke export_lom()"
Lua->>FS : "Write zip + README"
Lua-->>Pipeline : "{success, export_path}"
Pipeline-->>App : "Result{success,total_layers,export_path,elapsed}"
```

Configuration table (selected fields):
| Field | Meaning | Notes |
|---|---|---|
| lom_pipe_config_model_name | Model identifier | Used for logging/metadata |
| lom_pipe_config_model_path | STL or mesh input path | Required |
| lom_pipe_config_layer_height | Sheet thickness | Millimeters |
| lom_pipe_config_first_layer_height | First sheet thickness | Millimeters |
| lom_pipe_config_cut_speed | Laser cut speed | Millimeters per second |
| lom_pipe_config_cut_margin | Contour offset | Millimeters |
| lom_pipe_config_cut_power | Laser cut power | Range [0,1] |
| lom_pipe_config_seal_contour | Seal part edge | Boolean flag |
| lom_pipe_config_cut_mode | Contour or halftone | Enum |
| lom_pipe_config_bond_temperature | Bonding temperature | Celsius |
| lom_pipe_config_bond_pressure | Bonding pressure | Megapascals |
| lom_pipe_config_bond_time | Bonding time per layer | Seconds |
| lom_pipe_config_export_lua_script | Export script path | Required |
| lom_pipe_config_export_lua_func | Export function name | Required |
| lom_pipe_config_output_path | Zip output path | Required |

Material considerations:
- Cut power and speed must match sheet material properties.
- Bond temperature, pressure, and time must be tuned to adhesive behavior.
- Halftone cutting may reduce material waste but affects structural integrity.

Output format:
- Zip archive containing:
  - config.json with sheet, cut, and bond parameters.
  - Per-sheet contour JSON files under layers/.
  - Optional README and database registration entries.

Adapting the generic pipeline:
- Use the LOM C ABI functions.
- Provide a Lua export script that archives config and per-sheet contours.
- Choose cut mode based on part geometry and material constraints.

### SLM (Selective Laser Melting)
SLM mirrors the SLS flow without floor/raft/support structures and adds metal-specific parameters such as powder material, energy source, and shielding gas. The output is controlled by a Lua export script that packages per-layer polygons and process configuration into a zip archive.

Key configuration fields (from proto):
- Model identity: model name and path.
- Layering: layer height and first layer height.
- Laser/scan parameters: laser power, scan speed, hatch spacing, hatch rotation, bed temperature.
- Metal-specific parameters: material (iron/aluminum/titanium/unknown), light source (laser/e-beam), protect gas (argon/helium/nitrogen/co2/unknown).
- Export control: Lua script path, Lua function name, output path.

Typical workflow:
1. Create default config.
2. Set model path and Lua export script/function.
3. Configure laser/scan and metal parameters.
4. Run sync or async pipeline.
5. Inspect result and free memory.

```mermaid
sequenceDiagram
participant App as "SLM Sample App"
participant API as "HsBaRunSlmPipeline"
participant Pipeline as "SLM Pipeline"
participant Lua as "my_slm_export.lua"
participant FS as "File System"
App->>API : "Configure + RunSync"
API->>Pipeline : "Preprocess -> Slice"
Pipeline->>Lua : "Invoke export_slm()"
Lua->>FS : "Write zip + README"
Lua-->>Pipeline : "{success, export_path}"
Pipeline-->>App : "Result{success,total_layers,export_path,elapsed}"
```

Configuration table (selected fields):
| Field | Meaning | Notes |
|---|---|---|
| slm_pipe_config_model_name | Model identifier | Used for logging/metadata |
| slm_pipe_config_model_path | STL or mesh input path | Required |
| slm_pipe_config_layer_height | Layer thickness | Millimeters |
| slm_pipe_config_first_layer_height | First layer thickness | Millimeters |
| slm_pipe_config_laser_power | Laser power | Watts |
| slm_pipe_config_scan_speed | Scan speed | Millimeters per second |
| slm_pipe_config_hatch_spacing | Hatch spacing | Millimeters |
| slm_pipe_config_hatch_rotation | Hatch rotation angle | Degrees |
| slm_pipe_config_bed_temperature | Powder bed temperature | Celsius |
| slm_pipe_config_material | Metal powder material | Enum |
| slm_pipe_config_light_source | Energy source | Enum |
| slm_pipe_config_protect_gas | Shielding gas | Enum |
| slm_pipe_config_export_lua_script | Export script path | Required |
| slm_pipe_config_export_lua_func | Export function name | Required |
| slm_pipe_config_output_path | Zip output path | Required |

Material considerations:
- Material selection affects thermal conductivity and melting behavior.
- Laser power and scan speed must balance melt pool size and cooling rate.
- Hatch spacing and rotation influence density and residual stress distribution.
- Shielding gas choice impacts oxidation and porosity.

Output format:
- Zip archive containing:
  - config.json with slicing, laser, and metal process parameters.
  - Per-layer polygon JSON files under layers/.
  - Optional README and database registration entries.

Adapting the generic pipeline:
- Use the SLM C ABI functions.
- Provide a Lua export script that archives config and per-layer polygons.
- Tune metal-specific parameters according to material datasheets.

### WAAM (Wire Arc Additive Manufacturing)
WAAM deposits metal bead-by-bead along per-layer contours and outputs a robot language program rather than a layer zip archive. Built-in generators support ABB, KUKA, and FANUC controllers; alternatively, a custom Lua path script can replace the built-in generator.

Key configuration fields (from proto):
- Model identity: model name and path.
- Layering: layer height and first layer height.
- Bead and motion parameters: bead width, travel speed.
- Welding parameters: wire feed speed, arc current, arc voltage, gas flow rate, interpass temperature.
- Material/process/environment: material (steel/aluminum/titanium/copper/unknown), welding process (arc/laser/unknown), protection (shielding gas/vacuum/unknown), protect gas type.
- Robot controller: ABB RAPID, KUKA KRL, FANUC TP, or unknown (requires Lua path script).
- Path generation: optional Lua path script and function.
- Output path: robot program file path.
- Spiral mode: merge outer walls into one continuous rising bead (vase mode).

Typical workflow:
1. Create default config.
2. Set model path and robot type.
3. Configure welding and environment parameters.
4. Optionally provide a custom Lua path script.
5. Run sync or async pipeline.
6. Inspect result and free memory.

```mermaid
sequenceDiagram
participant App as "WAAM Sample App"
participant API as "HsBaRunWaamPipeline"
participant Pipeline as "WAAM Pipeline"
participant Generator as "Built-in or Lua Path Script"
participant FS as "File System"
App->>API : "Configure + RunSync"
API->>Pipeline : "Preprocess -> Slice"
Pipeline->>Generator : "Generate robot program"
Generator->>FS : "Write robot program text"
Generator-->>Pipeline : "Output path"
Pipeline-->>App : "Result{success,total_layers,output_path,elapsed}"
```

Configuration table (selected fields):
| Field | Meaning | Notes |
|---|---|---|
| waam_pipe_config_model_name | Model identifier | Used for logging/metadata |
| waam_pipe_config_model_path | STL or mesh input path | Required |
| waam_pipe_config_layer_height | Bead/layer height | Millimeters |
| waam_pipe_config_first_layer_height | First layer height | Millimeters |
| waam_pipe_config_bead_width | Deposited bead width | Millimeters |
| waam_pipe_config_travel_speed | Torch travel speed | Millimeters per second |
| waam_pipe_config_wire_feed_speed | Wire feed speed | Meters per minute |
| waam_pipe_config_arc_current | Welding current | Amperes |
| waam_pipe_config_arc_voltage | Arc voltage | Volts |
| waam_pipe_config_gas_flow_rate | Shielding gas flow | Liters per minute |
| waam_pipe_config_interpass_temperature | Interpass temperature | Celsius |
| waam_pipe_config_material | Feedstock material | Enum |
| waam_pipe_config_welding_process | Welding process | Enum |
| waam_pipe_config_protection | Atmosphere protection | Enum |
| waam_pipe_config_protect_gas | Shielding gas type | Enum |
| waam_pipe_config_robot_type | Target robot controller | Enum |
| waam_pipe_config_path_lua_script | Custom path script path | Optional |
| waam_pipe_config_path_lua_func | Custom path script function | Optional |
| waam_pipe_config_output_path | Robot program output path | Required |
| waam_pipe_config_spiral_mode | Continuous rising bead | Boolean flag |

Material considerations:
- Material and welding process determine heat input and metallurgical outcomes.
- Protection method and gas type affect oxidation and weld quality.
- Interpass temperature controls microstructure and residual stress.

Output format:
- Robot program text file (e.g., ABB RAPID, KUKA KRL, FANUC TP) or custom text generated by a Lua path script.

Adapting the generic pipeline:
- Use the WAAM C ABI functions.
- Select a built-in robot generator or supply a Lua path script.
- Enable spiral mode for vase-like parts to produce a single continuous weld bead.

## Dependency Analysis
The following diagram shows how sample applications depend on C ABI headers and Lua scripts, and how protocol buffers define the underlying configuration types.

```mermaid
graph LR
TDP_MAIN["samples/TDP/main.cpp"] --> TDP_H["tdp_pipeline.h"]
LOM_MAIN["samples/LOM/main.cpp"] --> LOM_H["lom_pipeline.h"]
SLM_MAIN["samples/SLM/main.cpp"] --> SLM_H["slm_pipeline.h"]
WAAM_MAIN["samples/WAAM/main.cpp"] --> WAAM_H["waam_pipeline.h"]
TDP_H --> TDP_P["tdp_pipeline.proto"]
LOM_H --> LOM_P["lom_pipeline.proto"]
SLM_H --> SLM_P["slm_pipeline.proto"]
WAAM_H --> WAAM_P["waam_pipeline.proto"]
TDP_MAIN --> TDP_LUA["samples/TDP/scripts/my_tdp_export.lua"]
LOM_MAIN --> LOM_LUA["samples/LOM/scripts/my_lom_export.lua"]
SLM_MAIN --> SLM_LUA["samples/SLM/scripts/my_slm_export.lua"]
WAAM_MAIN --> WAAM_LUA["samples/WAAM/scripts/my_waam_path.lua"]
```

## Performance Considerations
- Layer height and first layer height directly impact build time and surface quality. Smaller layers increase accuracy but raise total layer count.
- For TDP, higher head counts and smaller drop spacing improve resolution at the cost of throughput; binder saturation and curing time influence cycle time.
- For LOM, cut speed and power must be balanced against material thickness; excessive power can damage adjacent sheets.
- For SLM, laser power and scan speed govern melt pool dynamics; hatch spacing and rotation affect density and thermal gradients.
- For WAAM, travel speed, wire feed speed, and arc parameters determine deposition rate and bead geometry; interpass temperature management reduces distortion.
- Spiral/vase mode reduces retraction and restart overhead by producing a continuous path, improving efficiency for suitable geometries.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Missing or invalid Lua export/script paths: Ensure export_lua_script/export_lua_func (TDP/LOM/SLM) or path_lua_script/path_lua_func (WAAM) are correctly set and accessible.
- Incorrect output paths: Verify write permissions and directory existence for zip archives or robot program files.
- Asynchronous pipeline not completing: Confirm that the completion callback is invoked and that the result is freed to avoid leaks.
- Database registration failures: In Lua export scripts, SQLite operations are wrapped in pcall; warnings indicate skipped registration, which does not prevent zip creation.
- Spiral mode incompatibility: Spiral mode requires suitable geometry; unsupported shapes may produce unexpected toolpaths.

## Conclusion
HsBaSlicer provides a unified pipeline interface adapted for TDP, LOM, SLM, and WAAM. TDP, LOM, and SLM use Lua-driven export scripts to package per-layer geometry and process configuration into zip archives, while WAAM generates robot program text through built-in generators or custom Lua path scripts. Configuration is strongly typed via protocol buffers, and sample applications demonstrate basic usage, custom parameterization, asynchronous execution, and spiral/vase-mode operation. By selecting appropriate process parameters and export strategies, users can tailor the generic pipeline to each manufacturing technology’s unique requirements.

[No sources needed since this section summarizes without analyzing specific files]