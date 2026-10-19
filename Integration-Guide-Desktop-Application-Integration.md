# Desktop Application Integration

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
This guide explains how to integrate HsBaSlicer into desktop applications built with Qt or wxWidgets. It focuses on safe UI threading, progress reporting, cross-platform build and deployment, event handling, resource management, error handling, and performance optimization for long-running slicing operations. The guidance is based on the provided integration documentation and the C ABI headers exposed by DllHsBaSlicer.

## Project Structure
For desktop GUI integration, you primarily interact with:
- DllHsBaSlicer C ABI headers that define pipeline configuration, result, and callback types.
- The official Qt/wxWidgets integration document showing worker-thread patterns and marshalling strategies.
- Base concurrency utilities (thread pool, coroutines) used internally by pipelines.
- Top-level CMake configuration and vcpkg manifest for dependency management.

```mermaid
graph TB
App["Desktop GUI App<br/>Qt or wxWidgets"] --> API["DllHsBaSlicer C API<br/>Initialize + Pipeline Run"]
API --> Types["Pipeline Types<br/>Config / Result / Callbacks"]
API --> Events["Event Source Registration<br/>Zipper / DB events"]
API --> Core["Internal Slicing Core<br/>Coroutines + Thread Pool"]
Core --> IO["File I/O / Lua Export"]
```

## Core Components
- Initialization: Call `initialize()` once at process startup before any pipeline call.
- FDM pipeline: Create default config, run sync or async, free results.
- SLS pipeline: Requires an export Lua script; similar run/free pattern.
- Event registration: Register zipper and database event callbacks for progress and diagnostics.
- Progress/result callbacks: Fired from library threads; marshal back to UI thread.

Key responsibilities:
- Config lifetime: `const char*` fields must remain valid during the pipeline execution.
- Result ownership: Copy strings before calling the corresponding `HsBaFree*PipelineResult`.
- Threading: Never block the UI thread; use worker threads and marshal updates.

## Architecture Overview
The recommended desktop integration pattern is:
- Initialize the DLL once.
- Start a worker thread per slicing job.
- Call synchronous or asynchronous pipeline APIs.
- Update UI via signals/slots (Qt) or `CallAfter` (wxWidgets).
- Free pipeline results after copying data.

```mermaid
sequenceDiagram
participant UI as "GUI Thread"
participant Worker as "Worker Thread"
participant API as "DllHsBaSlicer API"
participant Core as "Slicing Core"
UI->>API : initialize()
UI->>Worker : start job
Worker->>API : HsBaRunFdmPipeline(config, progress_cb, user_data)
API->>Core : run pipeline stages
Core-->>API : progress(percent, stage)
API-->>Worker : progress_cb(percent, stage, user_data)
Worker-->>UI : emit signal / CallAfter(update)
Core-->>API : result(success, gcode_content, error_message)
API-->>Worker : return result
Worker->>API : HsBaFreePipelineResult(&result)
Worker-->>UI : finished(success, gcode, error)
```

## Detailed Component Analysis

### Qt Integration Pattern
- Use QThread and signals/slots to move blocking calls off the UI thread.
- Keep UTF-8 model paths alive while the pipeline runs.
- In the progress callback, only emit signals; slots update widgets on the UI thread.
- After the pipeline returns, copy result strings, then call `HsBaFreePipelineResult`.

Recommended flow:
1. Initialize once.
2. Create worker object and move it to a QThread.
3. Connect progress and finished signals to UI controls.
4. On completion, write output files and show status.

```mermaid
flowchart TD
Start(["Start Slice"]) --> Init["initialize() once"]
Init --> NewThread["Create QThread + Worker"]
NewThread --> SetModel["Set model_name/model_path (UTF-8)"]
SetModel --> RunSync["Run FDM pipeline (blocking on worker)"]
RunSync --> Progress["Progress callback emits signal"]
Progress --> UpdateUI["Slot updates progress bar/status"]
RunSync --> Done["Finished with result"]
Done --> CopyResults["Copy gcode_content/error_message"]
CopyResults --> FreeResult["HsBaFreePipelineResult"]
FreeResult --> EmitFinish["Emit finished(success, gcode, error)"]
EmitFinish --> End(["UI handles file write/status"])
```

### wxWidgets Integration Pattern
- Use `std::thread` (or wxThread) to run the pipeline off the UI thread.
- Marshal all UI updates using `CallAfter`.
- Convert UTF-8 strings to `wxString` before updating labels or writing files.
- Always copy result strings before freeing them.

Recommended flow:
1. Initialize once.
2. Store UTF-8 model path in panel member.
3. Launch worker thread and call pipeline.
4. In progress callback, use `CallAfter` to update gauge and status.
5. On completion, marshal final result and write output if successful.

```mermaid
flowchart TD
Start(["Start Slice"]) --> Init["initialize() once"]
Init --> StorePath["Store UTF-8 model path"]
StorePath --> Launch["Launch std::thread"]
Launch --> Run["Run FDM pipeline"]
Run --> ProgressCB["OnProgress callback"]
ProgressCB --> CallAfter1["CallAfter(update gauge/status)"]
Run --> Finish["Copy result strings"]
Finish --> Free["HsBaFreePipelineResult"]
Free --> CallAfter2["CallAfter(set 100%, status, write file)"]
CallAfter2 --> End(["Done"])
```

### SLA / SLS Pipelines
- SLA outputs layer images packaged into a zip; configure image type and dimensions.
- SLS requires an export Lua script; without it, the pipeline cannot produce output.
- Both follow the same run/free pattern as FDM, with different config/result types.

```mermaid
classDiagram
class FDM {
+config : HsBaFdmPipelineConfig_t
+run() : HsBaFdmPipelineResult_t
+free(result) : void
}
class SLA {
+config : HsBaSlaPipelineConfig_t
+run() : HsBaSlaPipelineResult_t
+free(result) : void
}
class SLS {
+config : HsBaSlsPipelineConfig_t
+run() : HsBaSlsPipelineResult_t
+free(result) : void
}
```

### Lua Extension Function Registration
- Register custom Lua functions per stage using the provided registration helpers.
- Function pointers must remain valid for the process lifetime.
- Event callbacks can be registered for zipper and database events.

```mermaid
flowchart TD
Reg["Register Lua Functions<br/>Per Stage"] --> Add2D["Add 2D functions"]
Reg --> Add3D["Add 3D functions"]
Reg --> AddFile["Add File functions"]
Add2D --> Stages["Support/Fill/SLA Output"]
Add3D --> Stages2["Slice/Support"]
AddFile --> Stages3["SLS/SLA Output"]
Reg --> Events["Register Event Callbacks<br/>zipper.on_add / db.on_query"]
```

## Dependency Analysis
HsBaSlicer depends on many third-party libraries managed through vcpkg and CMake. For desktop builds, key dependencies include Boost, Clipper2, miniz/bit7z, Protobuf, RapidJSON, Eigen3, OpenSSL, OpenCV (optional), libigl, OpenVDB (optional), sqlpp11, Lua, tinyxml2, yaml-cpp, and magic_enum.

```mermaid
graph LR
App["Your App"] --> HSBA["HsBaSlicer"]
HSBA --> Boost["Boost"]
HSBA --> Clipper2["Clipper2"]
HSBA --> Miniz["miniz / bit7z"]
HSBA --> Protobuf["Protobuf"]
HSBA --> RapidJSON["RapidJSON"]
HSBA --> Eigen["Eigen3"]
HSBA --> OpenSSL["OpenSSL"]
HSBA --> OpenCV["OpenCV (optional)"]
HSBA --> LibIGL["libigl"]
HSBA --> OpenVDB["OpenVDB (optional)"]
HSBA --> SQLPP["sqlpp11"]
HSBA --> Lua["Lua"]
HSBA --> TinyXML["tinyxml2"]
HSBA --> YAML["yaml-cpp"]
HSBA --> Enum["magic_enum"]
```

## Performance Considerations
- Avoid running synchronous pipeline APIs on the UI thread; they block until completion.
- Prefer worker threads and lightweight progress updates; avoid heavy work in callbacks.
- Reuse worker threads where possible to reduce overhead.
- Use the internal ThreadPool and coroutine infrastructure when integrating advanced workflows.
- Be mindful of memory allocation: copy result strings before freeing; avoid unnecessary conversions.

```mermaid
flowchart TD
Start(["Long-running slice"]) --> Offload["Offload to worker thread"]
Offload --> BatchUpdates["Batch progress updates"]
BatchUpdates --> Memory["Copy results before free"]
Memory --> Cleanup["Release resources promptly"]
Cleanup --> End(["Responsive UI"])
```

## Troubleshooting Guide
Common issues and resolutions:
- Missing DLL at runtime (Windows): ensure the DLL is copied next to the executable.
- UI freezes: synchronous API called on UI thread; move to worker thread.
- Crashes updating widgets inside callbacks: callbacks run on library threads; marshal to UI thread.
- Non-ASCII path failures: pass UTF-8 encoded paths.
- Garbled result strings or crashes: free pipeline results too early; copy first, then free.

Additional notes:
- Error messages are returned in result structs; inspect success flag and error_message.
- Internal exceptions are wrapped and surfaced via result structures.

## Conclusion
Integrating HsBaSlicer into Qt or wxWidgets applications requires careful separation of UI and worker threads, correct handling of UTF-8 strings, and disciplined resource management. Follow the documented patterns for initialization, progress reporting, and result cleanup. Use the provided C ABI headers and event registration mechanisms to extend behavior safely across platforms.

## Appendices

### Build and Deployment Notes
- Requirements: CMake >= 3.28, C++20 compiler, vcpkg, PowerShell (Windows).
- Windows: Visual Studio 2022+ recommended; use presets like windows-release.
- Linux/macOS: Install system dependencies, bootstrap vcpkg, configure with toolchain file.
- Ensure platform-specific build flags and dynamic loader options are set appropriately.