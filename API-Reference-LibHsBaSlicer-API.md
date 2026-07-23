# LibHsBaSlicer API

## Update Summary
**Changes Made**
- Updated project structure section to reflect enhanced static library organization with proper header file exposure
- Added new section documenting the improved public API installation and export configuration
- Enhanced dependency analysis to include the new export macro system
- Updated build configuration details to reflect the enhanced LibHsBaSlicer static library setup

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
This document describes the LibHsBaSlicer API and the FDM pipeline exposed by DllHsBaSlicer. It covers:
- The C++ library surface for preprocessing, slicing, support generation, polygon filling, and path generation.
- The C-compatible API for synchronous and asynchronous execution of a complete FDM pipeline using C++20 coroutines internally.
- Data types, configuration structures, and how components interact to produce G-code from 3D models.

The project provides a layered architecture where low-level geometry and mesh modules are wrapped into a high-level slicer API, and a dynamic library exposes a stable C interface for cross-language integration.

[No sources needed since this section summarizes without analyzing specific files]

## Project Structure
At a high level:
- base: Core interfaces (IModel), utilities, and coroutine primitives.
- 2D: Polygon math and boolean operations over Polygons/PolygonsD.
- paths: Path abstractions and G-code point sequences.
- support: Support generation configurations and algorithms.
- preprocess: Model loading and transformation helpers.
- LibHsBaSlicer: Public C++ API for preprocessing, slicing, support, fill, and path generation with enhanced static library support.
- DllHsBaSlicer: C-compatible entry points and the FDM pipeline orchestrator.

```mermaid
graph TB
subgraph "C++ Library"
A["LibHsBaSlicer<br/>Preprocess / Slice / Support / Fill / Path"]
B["base<br/>IModel, coroutines"]
C["2D<br/>FloatPolygons, IntPolygon"]
D["paths<br/>PointsPath"]
E["support<br/>SupportConfig"]
F["export.h<br/>HSBA_SLICER_LIB_API"]
end
subgraph "Dynamic Library"
G["DllHsBaSlicer<br/>fdm_pipeline.h/.cpp"]
end
A --> B
A --> C
A --> D
A --> E
A --> F
G --> A
```

## Core Components
- Preprocessing API: Load model, transform, query info, remove from pool.
- Slicing API: Safe and unsafe Z-slice functions returning polygons at a given height.
- Support API: Generate per-layer or all-layer supports based on layer outlines and config.
- Fill API: Fill polygons with various modes and optional borders.
- Path Generation API: Convert outlines/fills/supports into G-code point sequences.
- Pipeline API (C): Create default config, run synchronously or asynchronously, free results.

Key data types:
- IModel: Abstract 3D model interface with load/save, transforms, bounding box, volume, triangle mesh access.
- Polygons/PolygonsD: Integer/double precision polygon collections used across the pipeline.
- PointsPath: G-code point list with units and serialization.
- SupportConfig/FdmSupportConfig: Parameters controlling support generation.
- FdmPathConfig: Print parameters for path generation.

## Architecture Overview
The FDM pipeline is orchestrated by DllHsBaSlicer and implemented as a C++20 coroutine Task. It composes the following stages:
1. Preprocess: Load model and compute total layers.
2. Slice: Produce layer outlines via safe/unsafe slicing.
3. Support: Generate supports for each layer if enabled.
4. Fill: Compute fills with border for each layer.
5. Path Generation: Merge outlines, fills, and supports into a PointsPath and serialize to G-code.

Progress callbacks report stage progress; errors are captured and returned in the result structure.

```mermaid
sequenceDiagram
participant Client as "Client"
participant DLL as "DllHsBaSlicer"
participant Pipe as "Pipeline : : RunPipelineAsync"
participant Pre as "Preprocess"
participant Slice as "Slice"
participant Sup as "Support"
participant Fill as "Fill"
participant Path as "Path Generator"
Client->>DLL : HsBaRunFdmPipeline(config, callback, user_data)
DLL->>Pipe : BuildConfig + RunPipelineAsync()
Pipe->>Pre : LoadModel(name, path)
Pre-->>Pipe : shared_ptr<IModel>
Pipe->>Pre : GetModelInfo(name)
Pre-->>Pipe : ModelInfo
loop For each layer
Pipe->>Slice : UnSafeSlice(model, z)
Slice-->>Pipe : UnSafePolygons
end
alt enable_support
Pipe->>Sup : GenerateAllFdmSupport(outlines, config)
Sup-->>Pipe : vector<PolygonsD>
else disabled
Pipe-->>Pipe : skip support
end
loop For each layer
Pipe->>Fill : FillWithBorder(int_polys, spacing, walls, mode, angle)
Fill-->>Pipe : Polygons -> PolygonsD
end
Pipe->>Path : GenerateGCodePath(layer_data, path_config)
Path-->>Pipe : unique_ptr<PointsPath>
Pipe-->>DLL : InternalResult
DLL-->>Client : HsBaFdmPipelineResult_t
```

## Detailed Component Analysis

### Enhanced Static Library Configuration
**Updated** The LibHsBaSlicer static library now includes enhanced configuration with proper export macros and header organization for external consumption.

Key improvements:
- Conditional compilation for both STATIC and SHARED library builds
- Export macro system via `HSBA_SLICER_LIB_API` for Windows DLL import/export
- Comprehensive precompiled headers (`pch_headers.hpp`) for faster compilation
- Proper dependency linking against core libraries (base, utils, mesh, 2D, preprocess, support, paths)

Build configuration features:
- Automatic platform detection for CAD kernel availability (OCCT)
- Conditional compilation for Android/iOS/game console platforms
- Integration with existing export infrastructure from DllHsBaSlicer

### Preprocessing API
Responsibilities:
- Load a model file into an internal pool and return a shared pointer to IModel.
- Apply translation, rotation, and scaling transformations.
- Query model info such as bounding box and volume.
- Remove models from the pool when no longer needed.

Data types:
- ModelInfo: Bounding box min/max and volume.

Usage notes:
- Errors include invalid arguments (duplicate names, unsupported formats) and runtime failures (file I/O).

### Slicing API
Responsibilities:
- Provide safe and unsafe Z-slice functions that return polygons at a specified height.
- Offer Lua-based variants for custom slicing scripts.

Data types:
- Polygons: Integer polygon sets.
- UnSafePolygons: Polygon sets that may contain unclosed paths.

Notes:
- Unsafe slicing includes non-closed contours; use safe slicing when closed contours are required.

### Support API
Responsibilities:
- Generate per-layer support polygons given current and previous layer outlines.
- Generate supports for all layers at once.

Configuration:
- FdmSupportConfig extends general support settings with interface layers and density.

### Fill API
Responsibilities:
- Fill a polygon set with configurable spacing, mode, and angle.
- Fill with border to enforce wall thickness around the interior fill.

Modes:
- Line, SimpleZigzag, Zigzag.

### Path Generation API
Responsibilities:
- Convert layer data (outlines, fills, supports) into a PointsPath object.
- Provide helper to convert PolygonsD to GPoint sequences with extrusion control.

Configuration:
- FdmPathConfig: Layer height, line width, print/travel speeds, extrusion multiplier, units.

Output:
- PointsPath can be serialized to G-code strings or saved to files.

### FDM Pipeline (C API)
Responsibilities:
- Provide C-compatible enums and structs for configuration and results.
- Expose synchronous and asynchronous entry points to run the full FDM pipeline.
- Manage memory for returned strings and provide a free function.

Key elements:
- HsBaFdmPipelineConfig_t: All printing, slicing, support, and output options.
- HsBaFdmPipelineResult_t: Success flag, total layers, G-code content, error message, elapsed time.
- Progress callback: Reports percentage and stage description.
- Async callback: Receives final result when completed.

Internal orchestration:
- Uses Utils::Task to implement asynchronous flow with co_await semantics.
- Converts between integer and double-precision polygons as needed.
- Computes total layers from model bounding box and first/regular layer heights.

```mermaid
classDiagram
class HsBaFdmPipelineConfig_t {
+model_name
+model_path
+layer_height
+first_layer_height
+fill_spacing
+fill_mode
+fill_angle
+wall_count
+enable_support
+overhang_angle
+support_gap
+support_diameter
+support_density
+support_pattern
+interface_layers
+interface_density
+line_width
+print_speed
+travel_speed
+extrusion_multiplier
+output_path
}
class HsBaFdmPipelineResult_t {
+success
+total_layers
+gcode_content
+error_message
+elapsed_seconds
}
class HsBaCreateDefaultConfig
class HsBaRunFdmPipeline
class HsBaRunFdmPipelineAsync
class HsBaFreePipelineResult
HsBaRunFdmPipeline --> HsBaFdmPipelineConfig_t : "reads"
HsBaRunFdmPipeline --> HsBaFdmPipelineResult_t : "returns"
HsBaRunFdmPipelineAsync --> HsBaFdmPipelineConfig_t : "reads"
HsBaRunFdmPipelineAsync --> HsBaFdmPipelineResult_t : "callback returns"
HsBaFreePipelineResult --> HsBaFdmPipelineResult_t : "frees"
```

### Coroutine Infrastructure
The pipeline uses a Task<T> abstraction backed by C++20 coroutines:
- Initial suspension dispatches onto an executor.
- Final suspension yields control back to the caller.
- get_result blocks until completion and rethrows exceptions.
- then/catching/finally allow chaining callbacks.

This enables clean composition of pipeline stages while keeping the C API simple.

## Dependency Analysis
Build-time dependencies:
- LibHsBaSlicer links against core libraries: base, utils, mesh, 2D, preprocess, support, paths, and optionally CAD model.
- DllHsBaSlicer depends on LibHsBaSlicer and the same core libraries.

Runtime dependency graph:
- DllHsBaSlicer -> LibHsBaSlicer -> (preprocess, slice, support, fill, path) -> base, 2D, paths, support configs.

```mermaid
graph LR
DLL["DllHsBaSlicer"] --> LIB["LibHsBaSlicer"]
LIB --> PRE["Preprocess"]
LIB --> SLI["Slice"]
LIB --> SUP["Support"]
LIB --> FIL["Fill"]
LIB --> PATH["Path"]
PRE --> BASE["base"]
SLI --> BASE
SUP --> BASE
FIL --> BASE
PATH --> BASE
LIB --> TWO["2D"]
LIB --> PATHMOD["paths"]
LIB --> SUPCFG["support configs"]
LIB --> EXPORT["export.h"]
```

## Performance Considerations
- Use safe slicing unless you specifically need unclosed contours; it avoids extra processing to close paths.
- Adjust fill spacing and wall count to balance quality and speed.
- Disable support generation when not needed to reduce computation.
- Tune print/travel speeds and extrusion multiplier for desired throughput.
- The coroutine-based pipeline allows future parallelization across layers if needed.
- Precompiled headers significantly improve build times for large projects.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Model loading fails: Verify file path and supported format; ensure the model has positive height.
- Invalid model height: Check bounding box and layer height settings; adjust first layer height if necessary.
- Empty layers: Ensure model intersects the build volume and layer heights are reasonable.
- Memory leaks: Always call the free function to release G-code and error strings returned by the pipeline.
- Progress not reported: Ensure progress callback is provided and invoked; check that the pipeline reaches reporting points.
- Build issues with static library: Ensure proper export macro configuration for your target platform.

## Conclusion
LibHsBaSlicer provides a cohesive C++ API for preprocessing, slicing, support generation, polygon filling, and path generation. The enhanced static library configuration with proper export macros and header organization enables better external consumption and cross-platform compatibility. DllHsBaSlicer wraps these capabilities into a stable C interface and orchestrates them through a coroutine-based pipeline. The design balances simplicity for consumers with flexibility for advanced users, enabling both synchronous and asynchronous workflows while maintaining clear separation of concerns across modules.

[No sources needed since this section summarizes without analyzing specific files]