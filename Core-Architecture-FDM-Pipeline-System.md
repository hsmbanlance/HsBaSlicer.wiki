# FDM Pipeline System

## Update Summary
**Changes Made**
- Added comprehensive documentation for the new ParallelForLayers helper function enabling layer-wise parallel processing
- Updated thread pool architecture section to document the ThreadPool class and its integration with coroutines
- Enhanced error handling section to cover the comprehensive exception hierarchy and pipeline-level error propagation
- Added environment variable configuration for controlling parallel execution (HSBA_PIPELINE_THREADS)
- Updated performance considerations to reflect the new parallel processing capabilities
- Enhanced troubleshooting guide with parallel processing-specific issues and solutions

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Parallel Processing Architecture](#parallel-processing-architecture)
7. [Error Handling System](#error-handling-system)
8. [Dependency Analysis](#dependency-analysis)
9. [Performance Considerations](#performance-considerations)
10. [Troubleshooting Guide](#troubleshooting-guide)
11. [Conclusion](#conclusion)

## Introduction
This document describes the FDM (Fused Deposition Modeling) pipeline system implemented in HsBaSlicer. The system provides a complete end-to-end workflow: model preprocessing, slicing, support generation, infill, and G-code path generation. It exposes both C++ APIs in LibHsBaSlicer and a C-compatible API in DllHsBaSlicer. Internally, it leverages C++20 coroutines for asynchronous execution and **enhanced parallel processing capabilities** for improved performance.

The design emphasizes:
- Clear separation between low-level modules (preprocess, slice, support, fill, paths) and high-level orchestration (pipeline).
- A C-compatible interface for cross-language integration.
- Coroutine-based Task abstraction to simplify async composition and error handling.
- Independent model management per pipeline instance to avoid conflicts during concurrent execution.
- **Enhanced** Multi-firmware GCode output support with Marlin, RepRap, and Klipper compatibility.
- **Enhanced** Thread-safe parallel processing for independent layer operations.
- **Enhanced** Comprehensive error handling with custom exception hierarchy.
- **Enhanced** Environment-based configuration for parallel execution control.

[No sources needed since this section summarizes without analyzing specific files]

## Project Structure
At a high level:
- base: Core types, interfaces (e.g., IModel), coroutine utilities, **thread pool**, and **error handling**.
- 2D, paths, preprocess, support, meshmodel, cadmodel: Domain-specific modules.
- LibHsBaSlicer: Public C++ library exposing preprocessing, slicing, support, fill, and path generation.
- DllHsBaSlicer: Dynamic library exporting a C-compatible API that orchestrates the full FDM pipeline using coroutines and **parallel processing**.
- Top-level CMakeLists.txt configures features, dependencies, and subprojects.

```mermaid
graph TB
A["Top-level CMakeLists.txt"] --> B["LibHsBaSlicer/CMakeLists.txt"]
A --> C["DllHsBaSlicer/CMakeLists.txt"]
B --> D["LibHsBaSlicer/* (Preprocess, Slice, Support, Fill, Path)"]
C --> E["DllHsBaSlicer/fdm_pipeline.*"]
C --> F["DllHsBaSlicer/pipeline_parallel.hpp"]
D --> G["base/* (IModel, coroutine, thread_pool, error)"]
D --> H["paths/* (PointsPath, GCodePath)"]
D --> I["support/* (SupportConfig)"]
E --> J["LibHsBaSlicer Public API"]
J --> K["LibHsBaSlicer Internal Modules"]
K --> L["preprocess/ModelLoader.*"]
```

## Core Components
- Preprocessing: Load, transform, query models via a small pool-like facade.
- Slicing: Convert 3D models into 2D polygons at specified Z heights.
- Support: Generate layer-wise supports based on overhang detection and configuration.
- Infill: Fill polygonal layers with various patterns and borders.
- **Enhanced** Path Generation: Convert outlines, fills, and supports into G-code point sequences with multi-firmware support and **parallel processing optimization**.
- Pipeline Orchestration: Compose steps into a single task with progress callbacks and error handling, **now utilizing parallel execution for independent stages**.

Key public headers:
- Preprocess: `model_preprocess.hpp:1-88`
- Support: `fdm_support.hpp:1-36`
- Fill: `polygon_fill.hpp:1-36`
- Path: `path_generator.hpp:1-74`
- Slice: `mesh_slice.hpp:1-28`

## Architecture Overview
The FDM pipeline composes multiple stages into a single Task. The C API exposes synchronous and asynchronous entry points. Internally, a coroutine-based function executes each stage sequentially while emitting progress updates, **with parallel execution for independent layer operations**.

**Enhanced** The architecture now includes parallel processing capabilities through the ParallelForLayers helper, which distributes independent layer operations across multiple threads while maintaining thread safety and proper progress reporting.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant CAPI as "DllHsBaSlicer (C API)"
participant Pipeline as "RunPipelineAsync (Task)"
participant Parallel as "ParallelForLayers"
participant ThreadPool as "ThreadPool"
participant Stage as "Stage Workers"
Caller->>CAPI : HsBaRunFdmPipeline(config, callback, user_data)
CAPI->>Pipeline : BuildConfig + RunPipelineAsync()
Pipeline->>Parallel : ParallelForLayers(total_layers, work, on_progress)
Parallel->>ThreadPool : Create pool(nthreads)
loop For each block of layers
Parallel->>ThreadPool : Submit tasks(work(i))
ThreadPool->>Stage : Execute work(i) concurrently
Stage-->>ThreadPool : Complete work(i)
ThreadPool-->>Parallel : All tasks complete
Parallel->>on_progress : Report completed blocks
end
Pipeline-->>CAPI : InternalResult
CAPI-->>Caller : HsBaFdmPipelineResult_t
```

## Detailed Component Analysis

### C-Compatible Pipeline API (DllHsBaSlicer)
Responsibilities:
- Define C enums/structs for configuration and results.
- Provide default configuration builder.
- Implement synchronous and asynchronous run functions.
- Manage memory ownership for returned strings.

Key elements:
- Enums: fill mode, support pattern, **updated** GCode firmware type.
- Config struct: model, slicing, fill, support, path, output options, **updated** GCode firmware and printer parameters.
- Result struct: success flag, total layers, G-code content, error message, elapsed time.
- Callbacks: progress and result callbacks.

Enhanced configuration structure with new parameters for top/bottom layer control, infill density adjustment, and **new** GCode firmware selection with printer configuration.

```mermaid
classDiagram
class HsBaFdmPipelineConfig {
+string model_name
+string model_path
+float layer_height
+float first_layer_height
+double fill_spacing
+HsBaFillMode_t fill_mode
+double fill_angle
+int wall_count
+int top_layer_count
+int bottom_layer_count
+double infill_density
+bool enable_support
+float overhang_angle
+float support_gap
+float support_diameter
+float support_density
+HsBaSupportPattern_t support_pattern
+int interface_layers
+float interface_density
+float line_width
+float print_speed
+float travel_speed
+float extrusion_multiplier
+HsBaGCodeFirmware_t gcode_firmware
+float nozzle_diameter
+float filament_diameter
+float nozzle_temp
+float bed_temp
+float retract_length
+float retract_speed
+float first_layer_speed
+string output_path
}
class HsBaFdmPipelineResult {
+int success
+int total_layers
+char* gcode_content
+char* error_message
+double elapsed_seconds
}
class CAPI {
+HsBaCreateDefaultConfig()
+HsBaRunFdmPipeline(config, callback, user_data)
+HsBaRunFdmPipelineAsync(config, callback, user_data, result_callback, result_user_data)
+HsBaFreePipelineResult(result)
}
CAPI --> HsBaFdmPipelineConfig : "consumes"
CAPI --> HsBaFdmPipelineResult : "produces"
```

### Enhanced GCode Path Generation System
**Updated** The path generation system has been significantly enhanced with a new GCodePath class that provides firmware-specific G-code output and advanced printer configuration.

#### GCodePath Class Architecture
The new GCodePath class inherits from LayersPath and adds firmware-specific G-code generation capabilities:

- **Multi-Firmware Support**: Generates standard G-code for Marlin, RepRap/RRF, and Klipper firmware
- **Printer Configuration**: Comprehensive printer parameter management including nozzle, filament, temperature, and retraction settings
- **Lua Post-Processing**: Optional Lua script support for custom G-code modifications
- **Layer Processing**: Efficient layer-by-layer G-code generation with proper Z-axis movement and extrusion calculations

#### Firmware-Specific Features
Each firmware target has specialized header/footer generation and command sets:

- **Marlin**: Standard M104/M109/M140/M190 temperature commands, G92 E0 reset
- **RepRap/RRF**: Additional M106 fan control, explicit M82/M83 extrusion mode switching  
- **Klipper**: SET_PRESSURE_ADVANCE, M220/M221 speed/flow factors, SET_FAN_SPEED commands

#### Printer Configuration Parameters
The GCodePrinterConfig structure provides comprehensive printer parameter control:

- **Physical Parameters**: nozzle_diameter, filament_diameter, layer_height, line_width
- **Temperature Settings**: nozzle_temp, bed_temp
- **Speed Settings**: print_speed, travel_speed, first_layer_speed, retract_speed
- **Extrusion Control**: extrusion_multiplier, relative_extrusion, enable_retraction
- **Retraction Settings**: retract_length, retract_speed

```mermaid
classDiagram
class GCodePath {
+GCodePrinterConfig printer_config_
+ToGCode(GCodeFirmware firmware) string
+SaveGCode(path, firmware) void
+ToGCode(firmware, script, lua_reg) string
+printerConfig() const GCodePrinterConfig&
-GenerateHeader(firmware) string
-GenerateFooter(firmware) string
-GenerateLayerGCode(layer_idx, firmware) string
-CalcExtrusion(segment_length) double
}
class GCodePrinterConfig {
+float nozzle_diameter
+float filament_diameter
+float nozzle_temp
+float bed_temp
+float retract_length
+float retract_speed
+float print_speed
+float travel_speed
+float first_layer_speed
+float layer_height
+float line_width
+float extrusion_multiplier
+bool relative_extrusion
+bool enable_retraction
}
class GCodeFirmware {
<<enumeration>>
Marlin
RepRap
Klipper
}
GCodePath --> GCodePrinterConfig : "uses"
GCodePath --> GCodeFirmware : "generates for"
```

### Coroutine-Based Pipeline Orchestration
Responsibilities:
- Convert C config to internal C++ config.
- Execute stages: load model, compute layers, slice, generate supports, fill, build G-code.
- Report progress through a callback.
- Capture timing and errors.

Implementation highlights:
- Uses Utils::Task<T> from coroutine.hpp for async composition.
- Progress is reported at key milestones.
- Converts unsafe slices to safe float polygons where needed.
- Produces a final GCodePath and serializes to firmware-specific string.
- Creates independent ModelLoader instance per pipeline execution to avoid model name conflicts.
- **Enhanced** Utilizes ParallelForLayers for independent layer operations to improve performance.

Enhanced fill algorithm with configurable top/bottom layer counts and adjustable infill density for middle layers. **Enhanced** Now uses GenerateGCodePathV2 with printer configuration for firmware-specific output and parallel processing for independent stages.

```mermaid
flowchart TD
Start(["Start"]) --> BuildCfg["Build internal config"]
BuildCfg --> CreateModelLoader["Create local ModelLoader instance"]
CreateModelLoader --> LoadModel["Load model and get info"]
LoadModel --> CalcLayers{"Valid height?"}
CalcLayers --> |No| ErrInvalid["Set error and return"]
CalcLayers --> |Yes| ParallelSlice["ParallelForLayers: Slice all layers"]
ParallelSlice --> Supports{"Enable support?"}
Supports --> |Yes| GenSupports["GenerateAllFdmSupport(outlines)"]
Supports --> |No| SkipSupports["Skip supports"]
GenSupports --> ParallelFill["ParallelForLayers: Fill all layers"]
SkipSupports --> ParallelFill
ParallelFill --> LayerType{"Layer type?"}
LayerType --> |Top/Bottom| SolidFill["Solid fill with wall_count"]
LayerType --> |Middle| DensityFill["Density-adjusted fill spacing"]
SolidFill --> GenPaths["GenerateGCodePathV2(layer_data, config, printer_config)"]
DensityFill --> GenPaths
GenPaths --> FirmwareSelect{"Select firmware"}
FirmwareSelect --> Marlin["Marlin firmware"]
FirmwareSelect --> RepRap["RepRap firmware"]
FirmwareSelect --> Klipper["Klipper firmware"]
Marlin --> ToGCode["ToGCode(Marlin)"]
RepRap --> ToGCode
Klipper --> ToGCode
ToGCode --> Success{"Success?"}
Success --> |Yes| Done(["Return result"])
Success --> |No| ErrPath["Set error and return"]
```

### Independent ModelLoader Architecture
Responsibilities:
- Provide isolated model management per pipeline instance.
- Prevent model name conflicts during concurrent pipeline executions.
- Ensure proper resource cleanup when pipeline completes.

The pipeline now creates a local ModelLoader instance within the coroutine scope, eliminating dependency on global thread-local storage and preventing conflicts when running multiple pipelines simultaneously.

```mermaid
classDiagram
class ModelLoader {
+LoadModel(name, filePath)
+GetModel(name)
+InsertModel(name, model)
+RemoveModel(name)
+ContainsModel(name)
+ModelCount()
+Cleanup()
}
class PipelineCoroutine {
+RunPipelineAsync(cfg)
+Local ModelLoader instance
}
class GlobalModelLoader {
+thread_local ModelLoader
+Legacy API compatibility
}
PipelineCoroutine --> ModelLoader : "creates local instance"
GlobalModelLoader --> ModelLoader : "wraps thread_local"
```

### Version Information Module
**New Section** The version information system has been centralized into a unified module providing consistent version data across the application.

Responsibilities:
- Provide centralized version information retrieval.
- Support multiple output formats (JSON, XML).
- Maintain consistency between C++ and C APIs.
- Abstract underlying version data source.

Key components:
- LibHsBaSlicer/public API: `GetVersionJson()`, `GetVersionXml()`
- DllHsBaSlicer/C API: `HsBaGetVersionJson()`, `HsBaGetVersionXml()`, `HsBaFreeVersionString()`
- Centralized version data source: `HsBa::Slicer::Version::GetVersionInfo()`

```mermaid
classDiagram
class VersionModule {
+GetVersionJson() std : : string
+GetVersionXml() std : : string
}
class CAPI {
+HsBaGetVersionJson() char*
+HsBaGetVersionXml() char*
+HsBaFreeVersionString(char*)
}
class VersionSource {
+GetVersionInfo() VersionInfo
}
CAPI --> VersionModule : "delegates to"
VersionModule --> VersionSource : "uses"
```

### Enhanced Configuration Parameters
The pipeline now supports advanced configuration options for better control over print quality and material usage:

- **top_layer_count**: Number of solid layers at the top of the model
- **bottom_layer_count**: Number of solid layers at the bottom of the model  
- **infill_density**: Density factor (0-1) that adjusts fill spacing for middle layers
- **gcode_firmware**: Target firmware type (Marlin, RepRap, Klipper)
- **nozzle_diameter**: Nozzle diameter in millimeters
- **filament_diameter**: Filament diameter in millimeters
- **nozzle_temp**: Nozzle temperature in Celsius
- **bed_temp**: Bed temperature in Celsius
- **retract_length**: Retraction distance in millimeters
- **retract_speed**: Retraction speed in mm/s
- **first_layer_speed**: First layer printing speed in mm/s

These parameters allow fine-tuning between print quality, strength, material consumption, and firmware compatibility.

### Preprocessing Module (LibHsBaSlicer)
Responsibilities:
- Load models by name and file path.
- Apply transformations (translate, rotate, scale).
- Query model info (bounding box, volume).
- Remove models from internal storage.

Public API surface:
- LoadModel(name, filePath) -> shared_ptr<IModel>
- TranslateModel/RotateModel/ScaleModel(name, ...)
- GetModelInfo(name) -> ModelInfo
- GetModel(name), RemoveModel(name)

Data structures:
- ModelInfo: bbox_min, bbox_max, volume.

### Slicing Module (LibHsBaSlicer)
Responsibilities:
- Slice a model at a given Z height into 2D polygons.
- Provide both safe (closed only) and unsafe (may include open contours) variants.

Public API surface:
- Slice(model, height) -> Polygons
- UnSafeSlice(model, height) -> UnSafePolygons

Notes:
- Unsafe slicing is suitable for FDM workflows where open contours can be handled downstream.

### Support Generation Module (LibHsBaSlicer)
Responsibilities:
- Generate per-layer support polygons based on overhangs and configuration.
- Provide batch generation across all layers.

Public API surface:
- GenerateFdmSupport(current_layer, prev_layer, layer_height, config) -> PolygonsD
- GenerateAllFdmSupport(layers, config) -> vector<PolygonsD>
- GenerateAllLuaSupport(layers, config, script, functionName) -> vector<PolygonsD>

Configuration:
- Derived from Support::FdmSupportConfig (extends SupportConfig).

### Enhanced Infill Module (LibHsBaSlicer)
Responsibilities:
- Fill polygonal layers with configurable spacing, border count, and pattern.
- Support density-based spacing adjustment for middle layers.
- Separate handling for top/bottom solid layers vs middle infill layers.

Public API surface:
- FillPolygon(poly, spacing, mode, angle_deg) -> Polygons
- FillWithBorder(poly, spacing, border_count, fill_mode, angle_deg) -> Polygons
- LuaCustomFillByFile(poly, scriptPath, functionName, lineThickness) -> Polygons

Patterns:
- Line, SimpleZigzag, Zigzag.

Enhanced with intelligent layer-type detection and density-based spacing calculation.

### Enhanced Path Generation Module (LibHsBaSlicer)
**Updated** The path generation module now provides two complementary approaches:

#### Legacy PointsPath System
- Basic G-code point sequence generation
- Simple serialization to string or file
- Suitable for basic FDM applications

#### New GCodePath System (V2)
- **GenerateGCodePathV2**: Creates firmware-specific G-code paths with printer configuration
- **Multi-firmware support**: Marlin, RepRap, Klipper with optimized command sets
- **Advanced printer configuration**: Comprehensive parameter management
- **Lua post-processing**: Custom G-code modification capabilities
- **Efficient layer processing**: Optimized for large models with many layers

#### Key Functions
- `GenerateGCodePath`: Legacy function returning PointsPath (backward compatible)
- `GenerateGCodePathV2`: New function returning GCodePath with printer configuration
- `PolygonsToGPoints`: Helper function for converting polygons to G-point sequences

### Module Interface (ModuleHsBaSlicer)
**Updated** The C++20 module interface has been enhanced to integrate the new GCodePath system:

- **FdmPipeline::generatePath**: Now returns `std::unique_ptr<GCodePath>` instead of PointsPath
- **FdmPipeline::run**: Uses `ToGCode(firmware)` for firmware-specific output
- **Type exports**: Exports GCodeFirmware enum and GCodePrinterConfig struct
- **Seamless integration**: Maintains backward compatibility while enabling new features

### Coroutine Utilities (base)
Responsibilities:
- Provide Task<T>, Task<void>, CustomAllocatorTask, Generator<T>.
- Offer executors (NoopExecutor, AsyncExecutor) and awaiters.
- Support then(), catching(), finally() chaining and completion callbacks.

Usage in pipeline:
- RunPipelineAsync returns Task<InternalResult>.
- Synchronous API calls task.get_result().
- Asynchronous API uses task.then(...) to deliver results.

Optimized with const reference parameter passing for improved performance in coroutine-based architecture.

## Parallel Processing Architecture

### ParallelForLayers Helper Function
**New Section** The ParallelForLayers function provides a thread-safe way to execute independent layer operations in parallel, optimizing performance for slicing and filling stages.

Key features:
- **Thread Pool Integration**: Uses ThreadPool to distribute work across available CPU cores
- **Environment Configuration**: HSBA_PIPELINE_THREADS environment variable controls worker count
- **Block Processing**: Processes layers in blocks to minimize progress callback overhead
- **Exception Safety**: Properly propagates exceptions from worker threads to caller
- **Fallback Behavior**: Automatically falls back to serial execution on constrained platforms

```mermaid
flowchart TD
Start(["ParallelForLayers"]) --> CheckEnv["Check HSBA_PIPELINE_THREADS env var"]
CheckEnv --> CalcThreads["Calculate nthreads = min(hw_concurrency, total_layers)"]
CalcThreads --> SerialCheck{"nthreads <= 1 || total_layers <= 1?"}
SerialCheck --> |Yes| SerialLoop["Serial loop with progress callbacks"]
SerialCheck --> |No| CreatePool["Create ThreadPool(nthreads)"]
CreatePool --> BlockCalc["Calculate block_size = ceil(total_layers / (nthreads * 4))"]
BlockCalc --> ProcessBlocks["Process blocks of layers"]
ProcessBlocks --> SubmitTasks["Submit tasks to ThreadPool"]
SubmitTasks --> WaitComplete["Wait for all tasks in block"]
WaitComplete --> ProgressCallback["Call on_progress(completed_layers)"]
ProgressCallback --> MoreBlocks{"More blocks?"}
MoreBlocks --> |Yes| ProcessBlocks
MoreBlocks --> |No| Complete(["Complete"])
```

### ThreadPool Implementation
**New Section** The ThreadPool class provides a robust foundation for concurrent task execution with proper synchronization and resource management.

Key capabilities:
- **Task Queue Management**: Thread-safe queue with mutex protection
- **Worker Thread Lifecycle**: Automatic thread creation and cleanup
- **Future Integration**: Returns std::future objects for result retrieval
- **Exception Handling**: Proper exception propagation from worker threads
- **Resource Monitoring**: PendingTasks() and ActiveTasks() methods for monitoring

```mermaid
classDiagram
class ThreadPool {
+submit(F&& f, Args&&... args) future
+PendingTasks() size_t
+ActiveTasks() size_t
+WaitAll() void
~ThreadPool()
-WorkerLoop() void
-queue_mutex_ mutex
-conditions condition_variable
-workers_ vector<thread>
-tasks_ queue<function>
-active_tasks_ atomic<size_t>
-stop_ atomic<bool>
}
class Future {
+get() ReturnType
+then(callback) Future
}
ThreadPool --> Future : "returns"
```

## Error Handling System

### Custom Exception Hierarchy
**New Section** The error handling system provides a comprehensive hierarchy of custom exceptions that inherit from std::runtime_error, offering detailed error categorization throughout the pipeline.

Exception types:
- **RuntimeError**: Base exception for runtime errors
- **OutOfRangeError**: Invalid index or range access
- **InvalidArgumentError**: Invalid function arguments
- **IOError**: File I/O operations failures
- **NotImplementedError**: Feature not yet implemented
- **NullValueError**: Null pointer dereference attempts
- **NotSupportedError**: Unsupported operation or platform
- **NotFoundError**: Resource not found
- **AlreadyExistsError**: Duplicate resource creation
- **PermissionDeniedError**: Access permission violations
- **TimeoutError**: Operation timeout
- **InterruptedError**: Operation interruption
- **CancelledError**: Operation cancellation
- **OutOfMemoryError**: Memory allocation failures

### Pipeline-Level Error Propagation
**New Section** The FDM pipeline implements comprehensive error handling with proper exception propagation and recovery mechanisms.

Key features:
- **Try-Catch Wrapping**: Entire pipeline wrapped in try-catch for RuntimeError
- **Graceful Degradation**: Partial results preserved when possible
- **Detailed Error Messages**: Contextual error information included in results
- **Consistent Error Format**: All errors formatted as "Pipeline error: <details>"
- **Timing Preservation**: Elapsed time calculated even on error conditions

```mermaid
flowchart TD
Start(["Pipeline Execution"]) --> TryBlock["try { ... }"]
TryBlock --> Stage1["Stage 1: Model Loading"]
Stage1 --> Stage2["Stage 2: Slicing (Parallel)"]
Stage2 --> Stage3["Stage 3: Support Generation"]
Stage3 --> Stage4["Stage 4: Filling (Parallel)"]
Stage4 --> Stage5["Stage 5: Path Generation"]
Stage5 --> Success["Success: Return result"]
TryBlock --> CatchError["catch (const RuntimeError& e)"]
CatchError --> SetError["Set result.success = false"]
SetError --> FormatError["Format error message"]
FormatError --> RecordTime["Record elapsed time"]
RecordTime --> ReturnError["Return error result"]
```

## Dependency Analysis
High-level dependency relationships:
- DllHsBaSlicer depends on LibHsBaSlicer and several domain libraries.
- LibHsBaSlicer composes preprocess, slice, support, fill, and path modules.
- All modules depend on base types (IModel, coroutines) and shared geometry/path types.
- **Enhanced** Pipeline now strictly uses LibHsBaSlicer public API, maintaining clear architectural boundaries.
- **Enhanced** GCodePath system integrates with existing path infrastructure while providing enhanced functionality.
- **Enhanced** Parallel processing relies on ThreadPool and proper synchronization primitives.

```mermaid
graph LR
Dll["DllHsBaSlicer"] --> Lib["LibHsBaSlicer Public API"]
Lib --> Pre["Preprocess"]
Lib --> Slc["Slice"]
Lib --> Sup["Support"]
Lib --> Fil["Fill"]
Lib --> Pth["Paths"]
Lib --> Base["base (IModel, coroutine, thread_pool, error)"]
Pth --> PP["paths/pointspath.hpp"]
Pth --> GP["paths/gcodepath.hpp"]
Pth --> LP["paths/layerspath.hpp"]
Sup --> SC["support/SupportConfig.hpp"]
Lib --> VI["version_info.hpp"]
VI --> VS["version.hpp"]
Dll --> PAR["pipeline_parallel.hpp"]
PAR --> TP["thread_pool.hpp"]
```

## Performance Considerations
- Coroutines: Use Task<T> to avoid blocking threads; prefer asynchronous flows when integrating with UI or other services.
- Layer-wise processing: Keep per-layer work minimal; consider parallelizing independent layers if future extensions require it.
- Geometry conversions: Minimize repeated integerization/unintegerization; reuse intermediate results where possible.
- Memory management: Prefer RAII and move semantics; ensure C strings are freed via HsBaFreePipelineResult.
- Configuration tuning: Adjust fill spacing, wall count, and support density to balance quality and speed.
- Independent ModelLoader instances prevent global state contention but increase memory usage per pipeline.
- Const reference parameter passing reduces unnecessary copies in coroutine-based operations.
- Density-based infill spacing calculation optimizes material usage while maintaining structural integrity.
- **Enhanced** GCodePath generation is optimized for large models with efficient layer processing and minimal string concatenation.
- **Enhanced** Firmware-specific optimizations reduce unnecessary commands and improve G-code efficiency.
- **Enhanced** Centralized version information module reduces redundant version data lookups across the application.
- **Enhanced** ParallelForLayers enables multi-core utilization for independent layer operations, potentially providing significant speedup on multi-core systems.
- **Enhanced** ThreadPool provides efficient task distribution with minimal overhead through proper synchronization.
- **Enhanced** Environment-based configuration (HSBA_PIPELINE_THREADS) allows fine-tuning of parallel execution for different hardware configurations.
- **Enhanced** Block processing in parallel execution reduces progress callback overhead while maintaining responsive progress reporting.

## Troubleshooting Guide
Common issues and remedies:
- Invalid model height: Ensure model bounds yield positive height after transformation; check first_layer_height vs layer_height.
- Empty slices: Verify model integrity and slicing Z positions; consider using UnSafeSlice if open contours are expected.
- Missing supports: Check enable_support flag and overhang threshold; adjust support gap and diameter.
- Excessive fill time: Reduce fill spacing or switch to faster fill modes; reduce wall_count.
- Memory leaks: Always call HsBaFreePipelineResult after use; avoid holding raw char* beyond scope.
- Model loading conflicts: Each pipeline now uses independent ModelLoader instances, eliminating global model name conflicts.
- Infill quality issues: Adjust top_layer_count, bottom_layer_count, and infill_density parameters for optimal results.
- **Enhanced** GCode firmware compatibility: Ensure selected firmware matches your printer's firmware type (Marlin, RepRap, Klipper).
- **Enhanced** Printer configuration validation: Verify nozzle diameter, filament diameter, and temperature settings match your hardware.
- **Enhanced** Lua post-processing errors: Check Lua script syntax and available variables when using custom G-code modification.
- **Enhanced** Version information access: Use centralized version_info module APIs instead of direct internal access.
- **Enhanced** Parallel processing issues: 
  - Set HSBA_PIPELINE_THREADS=1 to force serial execution for debugging
  - Monitor system CPU usage to verify parallel execution is working
  - Check for thread-safety issues in custom Lua scripts used during parallel stages
  - Validate that layer operations are truly independent before enabling parallel processing
- **Enhanced** ThreadPool-related problems:
  - Ensure sufficient system resources for thread creation
  - Monitor active task counts to detect potential deadlocks
  - Verify proper cleanup of ThreadPool instances to prevent resource leaks
- **Enhanced** Error handling improvements:
  - Check detailed error messages for specific failure points in the pipeline
  - Use the comprehensive exception hierarchy to identify error categories
  - Verify that error propagation maintains context information for debugging

## Conclusion
The FDM pipeline system integrates preprocessing, slicing, support generation, infill, and path generation into a cohesive, coroutine-driven workflow. It offers a clean C-compatible API for broad integration while leveraging modern C++ features internally for performance and clarity. The modular design enables targeted improvements and testing per stage, and the progress/callback mechanism facilitates responsive applications.

Recent enhancements include strict adherence to LibHsBaSlicer public API boundaries, preventing direct access to internal implementations and improving maintainability. The centralized version information module provides consistent version data access across the application. Independent model management per pipeline instance prevents conflicts during concurrent execution, and advanced configuration options provide precise control over print quality and material usage. The optimized coroutine-based architecture with const reference parameter passing ensures efficient resource utilization and improved performance.

**Enhanced** The most significant enhancement is the introduction of comprehensive parallel processing capabilities through the ParallelForLayers helper and ThreadPool implementation. This system enables multi-core utilization for independent layer operations like slicing and filling, potentially providing substantial performance improvements on multi-core systems. The parallel processing is designed with proper thread safety, exception handling, and progress reporting to maintain reliability while maximizing throughput.

The enhanced error handling system provides detailed exception categorization and robust error propagation throughout the pipeline, ensuring reliable failure handling and informative error reporting. Environment-based configuration allows fine-tuning of parallel execution behavior for different hardware configurations and debugging scenarios.

The dual-path architecture ensures smooth migration while enabling cutting-edge functionality for modern 3D printing workflows, combining the proven stability of the existing PointsPath approach with the advanced capabilities of the new GCodePath system. The combination of parallel processing, comprehensive error handling, and flexible configuration makes the FDM pipeline system highly performant, reliable, and adaptable to diverse printing requirements.