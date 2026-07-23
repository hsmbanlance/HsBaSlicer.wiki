# Pipeline Conversion API

## Update Summary
**Changes Made**
- Added comprehensive SLS (Selective Laser Sintering) pipeline support to the conversion API
- Updated all architectural diagrams to include SLS components
- Added new sections covering SLS serialization/deserialization, data models, and integration patterns
- Enhanced memory management documentation with SLS-specific cleanup functions
- Updated dependency analysis to reflect SLS protobuf schema and converter implementations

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
This document describes the Pipeline Conversion API that bridges C-compatible pipeline configuration and result structures with protobuf messages for FDM, SLA, and SLS printing pipelines. It explains how to serialize and deserialize configurations and results, memory ownership rules, and the end-to-end data flow from C structs to protobuf wire format and back.

**Updated** Added comprehensive support for Selective Laser Sintering (SLS) pipeline processing alongside existing FDM and SLA capabilities.

## Project Structure
The conversion layer is implemented across three main areas:
- Public C API for serialization/deserialization (DLL interface)
- Internal converters between C structs and protobuf messages
- Protobuf schema definitions for FDM, SLA, and SLS pipelines

```mermaid
graph TB
subgraph "Public C API"
PC_H["pipeline_convert.h"]
PC_CPP["pipeline_convert.cpp"]
end
subgraph "Converters"
M2C_HPP["Msg2PipelineConfig.hpp"]
M2C_CPP["Msg2PipelineConfig.cpp"]
C2M_HPP["PipelineConfig2Msg.hpp"]
C2M_CPP["PipelineConfig2Msg.cpp"]
end
subgraph "Protobuf Schemas"
FDM_PROTO["fdm_pipeline.proto"]
SLA_PROTO["sla_pipeline.proto"]
SLS_PROTO["sls_pipeline.proto"]
end
subgraph "Pipeline Types"
FDM_H["fdm_pipeline.h"]
SLA_H["sla_pipeline.h"]
SLS_H["sls_pipeline.h"]
TYPES_H["pipeline_types.h"]
end
PC_H --> PC_CPP
PC_CPP --> M2C_HPP
PC_CPP --> C2M_HPP
M2C_CPP --> TYPES_H
C2M_CPP --> TYPES_H
M2C_CPP --> FDM_PROTO
M2C_CPP --> SLA_PROTO
M2C_CPP --> SLS_PROTO
C2M_CPP --> FDM_PROTO
C2M_CPP --> SLA_PROTO
C2M_CPP --> SLS_PROTO
```

## Core Components
- Public C API functions for FDM, SLA, and SLS:
  - Config and result serialization to/from protobuf bytes
  - Memory cleanup helpers for converted config strings
- Converters:
  - From protobuf message to C struct (allocates string fields via malloc)
  - From C struct to protobuf message
- Protobuf schemas:
  - FDM pipeline config/result messages and enums
  - SLA pipeline config/result messages and enums
  - SLS pipeline config/result messages and enums

Key responsibilities:
- Validate inputs and return clear success/failure codes
- Manage memory ownership explicitly (caller frees allocated buffers)
- Provide symmetric conversions for both directions across all three pipeline types

**Updated** Added SLS pipeline support with dedicated serialization functions and memory management utilities.

## Architecture Overview
End-to-end flow for converting a C config to protobuf bytes and back across all supported pipeline types:

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant API as "pipeline_convert.cpp"
participant ConvIn as "Msg2PipelineConfig.cpp"
participant ConvOut as "PipelineConfig2Msg.cpp"
participant Proto as "protobuf messages"
Note over Caller,API : Serialize C -> Proto bytes (FDM/SLA/SLS)
Caller->>API : HsBa[Fdm|Sla|Sls]ConfigToProtoBytes(config, &out_data, &out_size)
API->>ConvOut : [Fdm|Sla|Sls]ConfigToMsg(config, msg)
ConvOut-->>API : msg populated
API->>Proto : msg.SerializeToArray(buf, size)
API-->>Caller : out_data, out_size
Note over Caller,API : Deserialize Proto bytes -> C
Caller->>API : HsBa[Fdm|Sla|Sls]ConfigFromProtoBytes(proto_data, proto_size, &config)
API->>Proto : msg.ParseFromArray(proto_data, proto_size)
API->>ConvIn : MsgTo[Fdm|Sla|Sls]Config(msg, &config)
ConvIn-->>API : config with malloc'd strings
API-->>Caller : config
```

## Detailed Component Analysis

### FDM Serialization/Deserialization API
- Functions:
  - HsBaFdmConfigToProtoBytes / HsBaFdmConfigFromProtoBytes
  - HsBaFdmResultToProtoBytes / HsBaFdmResultFromProtoBytes
  - HsBaFreeFdmConfigStrings
- Behavior:
  - Validates pointers and sizes
  - Parses or serializes using protobuf
  - Allocates output buffer with malloc; caller must free
  - Converts between C structs and protobuf messages

```mermaid
flowchart TD
Start([Entry]) --> CheckArgs["Validate input pointers and sizes"]
CheckArgs --> |Invalid| ReturnZero["Return 0"]
CheckArgs --> |Valid| BuildOrParse["Build or parse protobuf message"]
BuildOrParse --> Serialize["Serialize to array"]
Serialize --> Success{"Serialization success?"}
Success --> |No| FreeBuf["Free buffer and return 0"]
Success --> |Yes| OutParams["Set out_data, out_size and return 1"]
ReturnZero --> End([Exit])
FreeBuf --> End
OutParams --> End
```

### SLA Serialization/Deserialization API
- Functions:
  - HsBaSlaConfigToProtoBytes / HsBaSlaConfigFromProtoBytes
  - HsBaSlaResultToProtoBytes / HsBaSlaResultFromProtoBytes
  - HsBaFreeSlaConfigStrings
- Behavior:
  - Same validation and allocation semantics as FDM
  - Maps SLA-specific fields including image type and dimensions

```mermaid
flowchart TD
Start([Entry]) --> CheckArgs["Validate input pointers and sizes"]
CheckArgs --> |Invalid| ReturnZero["Return 0"]
CheckArgs --> |Valid| BuildOrParse["Build or parse protobuf message"]
BuildOrParse --> Serialize["Serialize to array"]
Serialize --> Success{"Serialization success?"}
Success --> |No| FreeBuf["Free buffer and return 0"]
Success --> |Yes| OutParams["Set out_data, out_size and return 1"]
ReturnZero --> End([Exit])
FreeBuf --> End
OutParams --> End
```

### SLS Serialization/Deserialization API
- Functions:
  - HsBaSlsConfigToProtoBytes / HsBaSlsConfigFromProtoBytes
  - HsBaSlsResultToProtoBytes / HsBaSlsResultFromProtoBytes
  - HsBaFreeSlsConfigStrings
- Behavior:
  - Same validation and allocation semantics as FDM/SLA
  - Maps SLS-specific laser parameters and powder bed settings
  - Requires export Lua script configuration for custom output formats

```mermaid
flowchart TD
Start([Entry]) --> CheckArgs["Validate input pointers and sizes"]
CheckArgs --> |Invalid| ReturnZero["Return 0"]
CheckArgs --> |Valid| BuildOrParse["Build or parse protobuf message"]
BuildOrParse --> Serialize["Serialize to array"]
Serialize --> Success{"Serialization success?"}
Success --> |No| FreeBuf["Free buffer and return 0"]
Success --> |Yes| OutParams["Set out_data, out_size and return 1"]
ReturnZero --> End([Exit])
FreeBuf --> End
OutParams --> End
```

### Data Models and Mapping
- FDM model mapping:
  - Config fields include model info, slice parameters, fill settings, support options, path/printing parameters, Lua customization hooks, and output path
  - Result includes success flag, total layers, G-code content, error message, and elapsed time
- SLA model mapping:
  - Config fields include model info, slice/exposure/lift/retract parameters, floor/raft settings, support options, Lua customization hooks, output path, and image export settings
  - Result includes success flag, total layers, export path, error message, and elapsed time
- SLS model mapping:
  - Config fields include model info, slice parameters, laser power/scan speed/hatch spacing, bed temperature, export Lua configuration, and output path
  - Result includes success flag, total layers, export path, error message, and elapsed time

```mermaid
classDiagram
class FdmConfig {
+string model_name
+string model_path
+float layer_height
+float first_layer_height
+double fill_spacing
+enum fill_mode
+double fill_angle
+int wall_count
+int top_layer_count
+int bottom_layer_count
+double infill_density
+int enable_support
+float overhang_angle
+float support_gap
+float support_diameter
+float support_density
+enum support_pattern
+int interface_layers
+float interface_density
+float line_width
+float print_speed
+float travel_speed
+float extrusion_multiplier
+string support_lua_script
+string support_lua_func
+string infill_lua_script
+string infill_lua_func
+string output_path
}
class FdmResult {
+int success
+int total_layers
+string gcode_content
+string error_message
+double elapsed_seconds
}
class SlaConfig {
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
+int floor_use_convex_hull
+int enable_support
+float overhang_angle
+float support_gap
+float support_diameter
+float support_density
+enum support_pattern
+string support_lua_script
+string support_lua_func
+string floor_lua_script
+string floor_lua_func
+string export_lua_script
+string export_lua_func
+string output_path
+enum image_type
+int image_width
+int image_height
}
class SlaResult {
+int success
+int total_layers
+string export_path
+string error_message
+double elapsed_seconds
}
class SlsConfig {
+string model_name
+string model_path
+float layer_height
+float first_layer_height
+float laser_power
+float scan_speed
+float hatch_spacing
+float hatch_rotation
+float bed_temperature
+string export_lua_script
+string export_lua_func
+string output_path
}
class SlsResult {
+int success
+int total_layers
+string export_path
+string error_message
+double elapsed_seconds
}
```

### Memory Management and Ownership
- Output buffers from ToProtoBytes are allocated with malloc; callers must free them after use.
- When deserializing from proto bytes into C structs, string fields are allocated with malloc; callers must free these strings using provided cleanup helpers or their own logic.
- Dedicated cleanup helpers exist for freeing config string fields:
  - HsBaFreeFdmConfigStrings
  - HsBaFreeSlaConfigStrings
  - HsBaFreeSlsConfigStrings

```mermaid
flowchart TD
Start([Deserialize Entry]) --> Parse["Parse protobuf message"]
Parse --> MapFields["Map fields to C struct"]
MapFields --> DupStrings["Duplicate string fields (malloc)"]
DupStrings --> ReturnStruct["Return C struct with owned strings"]
ReturnStruct --> Cleanup["Call HsBaFree*ConfigStrings when done"]
Cleanup --> End([Exit])
```

### Integration with Pipeline Execution
- The same C structs used by the conversion API are consumed by the pipeline execution APIs:
  - FDM: HsBaRunFdmPipeline, HsBaRunFdmPipelineAsync
  - SLA: HsBaRunSlaPipeline, HsBaRunSlaPipelineAsync
  - SLS: HsBaRunSlsPipeline, HsBaRunSlsPipelineAsync
- Results returned by pipeline execution can be serialized to protobuf via the conversion API for transport or storage.

```mermaid
sequenceDiagram
participant App as "Application"
participant Convert as "Conversion API"
participant Exec as "Pipeline Execution"
App->>Convert : HsBa[Fdm|Sla|Sls]ConfigFromProtoBytes(...)
Convert-->>App : HsBa[Fdm|Sla|Sls]PipelineConfig_t
App->>Exec : HsBaRun[Fdm|Sla|Sls]Pipeline(&cfg, ...)
Exec-->>App : HsBa[Fdm|Sla|Sls]PipelineResult_t
App->>Convert : HsBa[Fdm|Sla|Sls]ResultToProtoBytes(&result, &buf, &size)
Convert-->>App : buf, size
```

## Dependency Analysis
High-level dependencies among components:

```mermaid
graph LR
A["pipeline_convert.cpp"] --> B["Msg2PipelineConfig.cpp"]
A --> C["PipelineConfig2Msg.cpp"]
B --> D["pipeline_types.h"]
C --> D
B --> E["fdm_pipeline.pb.h"]
B --> F["sla_pipeline.pb.h"]
B --> G["sls_pipeline.pb.h"]
C --> E
C --> F
C --> G
E --> H["fdm_pipeline.proto"]
F --> I["sla_pipeline.proto"]
G --> J["sls_pipeline.proto"]
```

## Performance Considerations
- Avoid repeated allocations by reusing buffers where possible at the application level.
- Prefer batch operations if sending multiple configs/results over the same connection.
- Be mindful of large payloads (e.g., G-code content) when serializing; consider streaming or chunking strategies outside this API.
- Use async pipeline execution APIs to overlap work while serialization occurs.
- For SLS pipelines, note that export Lua scripts may generate variable-sized outputs affecting serialization performance.

**Updated** Added SLS-specific performance considerations regarding variable output sizes from Lua export scripts.

## Troubleshooting Guide
Common issues and resolutions:
- Invalid arguments: Ensure non-null pointers and positive sizes for all input buffers.
- Serialization failures: Verify that the underlying protobuf message can be serialized; check available memory.
- Memory leaks: Always free buffers returned by ToProtoBytes and call the appropriate HsBaFree*ConfigStrings for deserialized configs.
- Error propagation: Inspect error_message fields in results and handle success flags appropriately.
- SLS-specific issues: Ensure export_lua_script is properly configured as it's required for SLS pipeline execution.

**Updated** Added SLS-specific troubleshooting guidance regarding required export Lua script configuration.

## Conclusion
The Pipeline Conversion API provides a robust, explicit-memory-management bridge between C-compatible pipeline structures and protobuf messages for FDM, SLA, and SLS workflows. By following the documented ownership rules and leveraging the provided helpers, applications can reliably serialize and deserialize pipeline configurations and results across process boundaries or languages.

**Updated** The API now comprehensively supports all three major additive manufacturing processes: Fused Deposition Modeling (FDM), Stereolithography (SLA), and Selective Laser Sintering (SLS), providing unified serialization capabilities across diverse printing technologies.