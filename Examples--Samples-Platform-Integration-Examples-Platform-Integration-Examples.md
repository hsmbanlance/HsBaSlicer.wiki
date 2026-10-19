# Platform Integration Examples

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
This document provides platform-specific integration examples for HsBaSlicer, focusing on:
- Android JNI integration with Java-to-C++ communication, memory management across language boundaries, and UI thread safety.
- iOS integration through a Swift/Objective-C bridging header, native app integration, and mobile-specific considerations.
- Desktop application integration patterns for Qt and wxWidgets.
- Build configuration, deployment strategies, and common pitfalls.

The guidance is grounded in the repository’s Android example, iOS example, DllHsBaSlicer C ABI headers, pipeline type definitions, and official desktop integration documentation.

## Project Structure
HsBaSlicer exposes a stable C ABI through `DllHsBaSlicer`, while higher-level libraries and modules are built around it. Platform entry points differ by target:
- Android uses a JNI function that calls into the shared library initialization and pipeline examples.
- iOS exposes a C function via a bridging header for Swift/Objective-C to call.
- Desktop applications link against the shared library or use provided integration guides.

```mermaid
graph TB
subgraph "Android"
A_Main["MainActivity.java"]
A_JNI["JNI Entry<br/>Java_com_..._runPipelineExamples"]
end
subgraph "iOS"
I_Swift["ViewController.swift"]
I_Bridge["HsBaSlicerBridge.h"]
end
subgraph "Desktop"
D_Qt["Qt / wxWidgets App"]
end
subgraph "HsBaSlicer Core"
C_Init["initialize()"]
C_FDM["FDM Pipeline API"]
C_Lua["Lua Registration API"]
C_Types["Pipeline Types & Callbacks"]
end
A_Main --> A_JNI
I_Swift --> I_Bridge
D_Qt --> C_FDM
A_JNI --> C_Init
I_Bridge --> C_Init
C_Init --> C_FDM
C_FDM --> C_Types
C_FDM --> C_Lua
```

## Core Components
- C ABI export/import macros:
  - `HSBA_SLICER_API` for the shared library (DLL/SO/DYLIB).
  - `HSBA_SLICER_LIB_API` for the static/shared C++ library.
- Initialization:
  - `initialize()` registers Lua functions, pipelines, and one-time runtime setup; safe to call once at load time.
- FDM Pipeline API:
  - Default config creation, synchronous run, asynchronous run, and result freeing.
- Pipeline types and callbacks:
  - Structured configs/results per process (FDM, SLA, SLS, etc.).
  - Progress/result callback signatures for async usage.
- Lua extension registration:
  - Register custom Lua functions and event callbacks for pipeline stages.

Key responsibilities:
- `dllexport.h` and `export.h` define cross-platform symbol visibility.
- `initialize.h` defines the single entry point for library initialization.
- `fdm_pipeline.h` defines the primary slicing workflow API surface.
- `pipeline_types.h` defines all C-compatible structs, enums, and callback types.
- `lua_register.h` enables extensibility via Lua.

## Architecture Overview
The integration architecture separates platform code from the core slicing engine:
- Platform layers (Android, iOS, Desktop) call into the stable C ABI.
- The C ABI delegates to internal C++ implementations and Lua-driven extensions.
- Memory ownership crosses the boundary via explicit free functions and UTF-8 string handling.

```mermaid
sequenceDiagram
participant Android as "Android MainActivity"
participant JNI as "JNI Entry"
participant iOS as "iOS ViewController"
participant Bridge as "Bridging Header"
participant Core as "initialize()"
participant FDM as "FDM Pipeline API"
participant Types as "Pipeline Types"
Android->>JNI : Load library + call runPipelineExamples()
JNI->>Core : initialize()
Core-->>JNI : Ready
JNI->>FDM : Run pipeline examples
iOS->>Bridge : Call HsBaRunPipelineExamples()
Bridge->>Core : initialize()
Core-->>Bridge : Ready
Bridge->>FDM : Run pipeline examples
FDM->>Types : Use config/result/callbacks
```

## Detailed Component Analysis

### Android JNI Integration
Android integrates via a JNI function that loads the native library and invokes pipeline examples. The example Activity demonstrates loading the library and calling the native method.

Key points:
- Library loading: `System.loadLibrary("HsBaSlicer")`.
- Native method declaration: `runPipelineExamples()`.
- Example flow: UI thread calls native method (example only; production should use background threads).

```mermaid
flowchart TD
Start(["Android App Start"]) --> LoadLib["Load 'HsBaSlicer' native library"]
LoadLib --> CallNative["Call runPipelineExamples()"]
CallNative --> JNIEntry["JNI Entry: Java_com_..._runPipelineExamples"]
JNIEntry --> Init["initialize()"]
Init --> RunEx["RunAllPipelineExamples()"]
RunEx --> End(["Complete"])
```

Memory management across the JNI boundary:
- Config fields like `model_name` and `model_path` must remain valid during the pipeline execution.
- Result strings (`gcode_content`, `error_message`) are allocated by the library and must be freed using the corresponding free function after copying.

Build and packaging:
- The Android skeleton explains building native libs and placing `.so` files under `jniLibs`.
- CI verifies the presence of required files and symbols.

### iOS Integration (Swift/Objective-C Bridging)
iOS integrates via a bridging header exposing a C function for Swift/Objective-C. The example shows a simple UI that triggers the pipeline on a background queue and updates the UI on the main queue.

Key points:
- Bridging header declares `HsBaRunPipelineExamples()`.
- Swift calls the C function on a global background queue and marshals results back to the main queue.
- The function internally initializes the library and runs pipeline examples.

```mermaid
sequenceDiagram
participant Swift as "ViewController.swift"
participant Bridge as "HsBaSlicerBridge.h"
participant Core as "initialize()"
participant FDM as "FDM Pipeline API"
Swift->>Bridge : HsBaRunPipelineExamples()
Bridge->>Core : initialize()
Core-->>Bridge : Ready
Bridge->>FDM : Run pipeline examples
FDM-->>Swift : Results (via callbacks if used)
```

Mobile-specific optimizations:
- Avoid blocking the UI thread; use background queues.
- Keep delegate/function references alive when crossing language boundaries (especially important for Unity/UE integrations documented below).
- On iOS, the library is typically static; ensure correct linking and symbol availability.

### Desktop Application Integration (Qt and wxWidgets)
The desktop integration guide provides comprehensive instructions for integrating DllHsBaSlicer pipelines with Qt and wxWidgets.

General rules:
- Call `initialize()` once at startup before any pipeline call.
- Never run sync APIs on the UI thread; use worker threads.
- Progress/result callbacks fire on library threads; marshal back to the UI thread before touching widgets.
- String lifetimes: `const char*` fields in config structs must stay valid while the pipeline runs; dynamic strings inside results are released by `HsBaFree*PipelineResult()`.

Qt integration highlights:
- CMake project setup using `find_package(HsBaSlicer CONFIG REQUIRED)` or direct artifact paths.
- Worker thread wrapper using `QThread` + signals/slots.
- Main window usage showing progress bar updates and file output.
- Optional shortcut using `QtConcurrent::run`.

wxWidgets integration highlights:
- CMake setup including wxWidgets components.
- Marshalling via `CallAfter` to update UI safely.
- Thread-safe progress updates and result handling.

SLA/SLS pipelines follow the same pattern as FDM, with different config and result types.

Lua extension registration:
- Register custom Lua functions via `lua_register.h` before running pipelines.
- Functions are injected when each stage creates its Lua environment.

```mermaid
flowchart TD
Start(["Desktop App Startup"]) --> Init["initialize()"]
Init --> Setup["Setup CMake + Linking"]
Setup --> Worker["Create Worker Thread"]
Worker --> RunFDM["Run FDM Pipeline (Sync/Async)"]
RunFDM --> Progress["Progress Callback -> Marshal to UI"]
Progress --> UpdateUI["Update Progress Bar / Status"]
RunFDM --> Result["Copy Result Strings"]
Result --> FreeRes["HsBaFreePipelineResult()"]
FreeRes --> SaveOutput["Write G-code / Export File"]
SaveOutput --> End(["App Continues"])
```

### Game Engine Integration (Unity and Unreal Engine)
The game engine integration guide covers Unity (C# P/Invoke) and Unreal Engine (C++ plugin + Blueprint), including per-platform library placement, struct mapping, async callbacks, and Lua extension registration.

Key points:
- Per-platform artifacts: Windows DLL, Linux SO, macOS DYLIB, Android SO, iOS static library.
- Unity:
  - Binding declarations with `[StructLayout(LayoutKind.Sequential)]` and delegates.
  - High-level wrapper with async execution and main-thread marshalling.
  - MonoBehaviour usage demonstrating progress updates and result handling.
  - Notes on delegate lifecycle, IL2CPP struct layout, and Android/iOS placement.
- Unreal Engine:
  - ThirdParty module layout and build configuration.
  - C++ wrapper with async execution and GameThread marshalling.
  - Usage from Blueprint and packaging notes.

```mermaid
sequenceDiagram
participant Unity as "Unity C#"
participant UE as "Unreal Engine C++"
participant Lib as "DllHsBaSlicer"
participant Lua as "Lua Extensions"
Unity->>Lib : Initialize + SliceFdmAsync(config, progress, result)
UE->>Lib : Initialize + SliceFdmAsync(config, progress, result)
Lib->>Lib : Internal pipeline execution
Lib-->>Unity : Progress callbacks (marshal to main thread)
Lib-->>UE : Progress callbacks (marshal to GameThread)
Lib-->>Unity : Result callback (free result)
Lib-->>UE : Result callback (free result)
Unity->>Lua : Register custom functions (optional)
UE->>Lua : Register custom functions (optional)
```

## Dependency Analysis
The integration stack depends on clearly defined C ABI headers and platform-specific entry points.

```mermaid
graph LR
DLLEXP["dllexport.h"] --> FDM["fdm_pipeline.h"]
INIT["initialize.h"] --> FDM
TYPES["pipeline_types.h"] --> FDM
LUA["lua_register.h"] --> FDM
ANDROID["Android MainActivity.java"] --> JNI["HsBaSlicer.cpp JNI Entry"]
IOS["iOS ViewController.swift"] --> BRIDGE["HsBaSlicerBridge.h"]
DESKTOP["Qt/wxWidgets App"] --> FDM
JNI --> INIT
BRIDGE --> INIT
```

## Performance Considerations
- Always run blocking pipeline calls off the UI thread to avoid freezing the interface.
- Use asynchronous APIs where available to improve responsiveness.
- Minimize data copies across language boundaries; keep UTF-8 strings valid for the duration of the call.
- Reuse configuration objects where possible to reduce allocation overhead.
- For mobile platforms, prefer background execution and avoid heavy work on the main thread.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Android:
  - Ensure the native library is loaded and placed correctly under `jniLibs`.
  - Avoid calling blocking methods on the UI thread in production.
- iOS:
  - Verify the bridging header declares the expected function.
  - Ensure the static library is linked and symbols are available.
- Desktop:
  - If the DLL is not found at runtime, place it next to the executable or configure post-build copy commands.
  - Progress bar freezes indicate sync API on the UI thread; move to a worker thread.
  - Crashes updating widgets inside callbacks indicate missing marshalling to the UI thread.
  - Non-ASCII path failures indicate incorrect encoding; pass UTF-8 encoded paths.
  - Garbled result strings or crashes indicate premature freeing of results; copy first, then free.

## Conclusion
HsBaSlicer provides a robust, cross-platform C ABI for integrating slicing pipelines into Android, iOS, and desktop applications. By following the platform-specific examples and adhering to the guidelines for initialization, threading, memory management, and Lua extension registration, developers can build responsive and reliable applications that leverage HsBaSlicer’s capabilities across diverse environments.

[No sources needed since this section summarizes without analyzing specific files]