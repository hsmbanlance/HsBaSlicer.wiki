# Android Integration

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
This document explains how to integrate HsBaSlicer into an Android application. It covers the JNI bridge between Java and C++, memory management across language boundaries, resource cleanup, error handling patterns, Gradle configuration for packaging native libraries, NDK setup requirements, and mobile-specific optimizations such as background processing and performance tuning.

The repository provides:
- A minimal Android app skeleton that loads a shared library named `HsBaSlicer`.
- A C++ entry point that exposes a JNI function invoked from Java.
- Pipeline examples (FDM, SLA, SLS) that demonstrate calling slicing functions and freeing returned resources.
- Build scripts and CI workflows that cross-compile the native code for ARM64 using CMake, vcpkg, and the Android NDK.

## Project Structure
At a high level, the Android integration consists of:
- Java layer: an Activity that loads the native library and calls a JNI method.
- Native layer: a shared library built on Android that wraps pipeline example logic and depends on the DllHsBaSlicer C ABI.
- Build system: Gradle for APK packaging and CMake for cross-compilation to ARM64.

```mermaid
graph TB
subgraph "Android App"
MA["MainActivity.java"]
GRADLE["app/build.gradle"]
end
subgraph "Native Layer"
HS_CPP["HsBaSlicer.cpp<br/>JNI + pipeline examples"]
HS_CMAKE["HsBaSlicer/CMakeLists.txt<br/>Android SHARED target"]
DLL_CMAKE["DllHsBaSlicer/CMakeLists.txt<br/>C ABI pipelines"]
end
subgraph "Build & CI"
AND_README["android/README.md"]
PRESETS["CMakePresets.json"]
CI_BUILD[".github/workflows/build-android.yml"]
CI_MULTI[".github/workflows/cmake-multi-platform.yml"]
end
MA --> HS_CPP
HS_CPP --> DLL_CMAKE
HS_CMAKE --> HS_CPP
GRADLE --> MA
AND_README --> HS_CMAKE
PRESETS --> HS_CMAKE
CI_BUILD --> HS_CMAKE
CI_MULTI --> HS_CMAKE
```

## Core Components
- MainActivity.java: Loads the native library via System.loadLibrary and declares a native method that triggers pipeline examples.
- HsBaSlicer.cpp: Provides the JNI entry function for Android, initializes the slicer, and runs FDM/SLA/SLS pipeline examples.
- HsBaSlicer CMakeLists.txt: Builds the Android shared library and copies dependent .so files into the same output directory.
- DllHsBaSlicer CMakeLists.txt: Defines the C ABI pipeline targets that the Android wrapper links against.
- Gradle configuration: Declares ABI filters and jniLibs source set for packaging.

Key responsibilities:
- Java side: UI thread coordination, exception handling around native calls, and library loading.
- Native side: initialization, pipeline execution, progress logging, result handling, and memory cleanup.
- Build side: cross-compilation to arm64-v8a and packaging into the APK.

## Architecture Overview
The runtime flow starts in Java, crosses the JNI boundary into C++, and executes pipeline examples that call into the DllHsBaSlicer C ABI.

```mermaid
sequenceDiagram
participant Java as "MainActivity.java"
participant JNI as "JNI Bridge"
participant Native as "HsBaSlicer.cpp"
participant API as "DllHsBaSlicer C ABI"
Java->>JNI : loadLibrary("HsBaSlicer")
Java->>JNI : runPipelineExamples()
JNI->>Native : Java_com_hsmbanlance_hsbaslicer_example_MainActivity_runPipelineExamples(env, thiz)
Native->>Native : initialize()
Native->>API : RunFdmExample / RunSlaExample / RunSlsExample
API-->>Native : results with success/error fields
Native->>Native : free pipeline results
Native-->>JNI : return
JNI-->>Java : return
```

## Detailed Component Analysis

### JNI Bridge and Lifecycle
- Java declares a native method and loads the library in a static initializer.
- The C++ file exports a JNI function following the naming convention for the package and class.
- On Android, the JNI function initializes the slicer and runs all pipeline examples.

```mermaid
flowchart TD
Start(["App Launch"]) --> LoadLib["Load native library"]
LoadLib --> CallJNI["Call runPipelineExamples()"]
CallJNI --> JNIEntry["JNI entry function"]
JNIEntry --> Init["initialize()"]
Init --> RunAll["RunAllPipelineExamples()"]
RunAll --> End(["Return to Java"])
```

### Memory Management Across Language Boundaries
- Pipeline examples allocate result structures and strings through the C ABI.
- Each example explicitly frees returned resources after use.
- Best practice: always check success flags and free non-null pointers before returning to Java.

```mermaid
flowchart TD
Enter(["Enter pipeline example"]) --> CreateCfg["Create default config"]
CreateCfg --> SetParams["Set model and parameters"]
SetParams --> Run["Run pipeline"]
Run --> Check{"success?"}
Check --> |Yes| UseResult["Use result fields"]
UseResult --> FreeRes["Free pipeline result"]
Check --> |No| LogErr["Log error message"]
LogErr --> FreeRes
FreeRes --> Exit(["Exit safely"])
```

### Error Handling Patterns
- Each pipeline returns a result structure containing a success flag and optional error_message.
- Examples log errors when success is false and still ensure cleanup.
- In Java, exceptions thrown by native calls are caught and displayed to the user.

```mermaid
flowchart TD
Call["Call pipeline"] --> Result{"result.success"}
Result --> |true| Success["Process outputs"]
Result --> |false| Failure["Read error_message and log"]
Success --> Cleanup["Free resources"]
Failure --> Cleanup
Cleanup --> Return["Return to caller"]
```

### Gradle Build Configuration for APK Packaging
- The app module sets the namespace, compileSdk, minSdk, and targetSdk.
- jniLibs source set points to src/main/jniLibs.
- abiFilters restricts packaged ABIs to arm64-v8a.

```mermaid
flowchart TD
Gradle["Gradle app module"] --> NS["namespace"]
Gradle --> SDK["compileSdk/targetSdk/minSdk"]
Gradle --> JNILIBS["jniLibs.srcDirs = ['src/main/jniLibs']"]
Gradle --> ABI["abiFilters 'arm64-v8a'"]
```

### Cross-Compilation to ARM64 with CMake and NDK
- The project uses CMake with vcpkg and the Android NDK toolchain.
- Presets and CI workflows configure:
  - VCPKG_TARGET_TRIPLET=arm64-android
  - ANDROID_ABI=arm64-v8a
  - ANDROID_PLATFORM=android-28 (or android-21 in the skeleton README)
- The HsBaSlicer Android target builds as a SHARED library and outputs to android_libs/<ABI>.

```mermaid
flowchart TD
Configure["CMake configure"] --> Toolchain["vcpkg.cmake + android.toolchain.cmake"]
Toolchain --> Flags["ANDROID_ABI=arm64-v8a<br/>ANDROID_PLATFORM=android-28"]
Flags --> Build["cmake --build"]
Build --> Output["android_libs/arm64-v8a/*.so"]
```

### Calling Slicing Functions from Java
- The Java Activity loads the library and invokes the JNI method.
- The JNI method initializes the slicer and runs FDM/SLA/SLS examples.
- For production, wrap long-running operations in background threads and report progress back to the UI.

```mermaid
sequenceDiagram
participant UI as "Android UI Thread"
participant BG as "Background Worker"
participant JNI as "JNI"
participant CPP as "HsBaSlicer.cpp"
UI->>BG : start worker
BG->>JNI : runPipelineExamples()
JNI->>CPP : Java_com_..._runPipelineExamples(...)
CPP-->>JNI : complete
JNI-->>BG : return
BG-->>UI : update status or show error
```

### Handling Large Mesh Data Efficiently
- Avoid passing large meshes as Java objects; instead, keep data in native memory and pass handles or paths.
- Reuse buffers where possible and avoid unnecessary copies.
- Stream or chunk processing if supported by the pipeline APIs.
- Monitor memory usage and release intermediate results promptly.

[No sources needed since this section provides general guidance]

### Integrating with Android UI Components
- Display progress updates from native code via callbacks or periodic polling.
- Disable UI during heavy work and re-enable upon completion.
- Show user-friendly messages for errors and allow retry.

[No sources needed since this section provides general guidance]

## Dependency Analysis
The Android shared library depends on utility, logging, and the DllHsBaSlicer C ABI. The DllHsBaSlicer target links multiple internal libraries.

```mermaid
graph LR
HsBaSlicer["HsBaSlicer (SHARED)"] --> Utils["HsBaSlicerUtils"]
HsBaSlicer --> Log["HsBaSlicerLog"]
HsBaSlicer --> Dll["DllHsBaSlicer"]
Dll --> LibHs["LibHsBaSlicer"]
Dll --> Types["HsBaPipelineTypes"]
Dll --> Base["HsBaSlicerBase"]
Dll --> Mesh["HsBaSlicerMesh"]
Dll --> TwoD["HsBaSlicer2D"]
Dll --> Pre["HsBaPreprocess"]
Dll --> Sup["HsBaSupport"]
Dll --> Paths["HsBaPaths"]
Dll --> FileOp["HsBaSlicerFileOperator"]
Dll --> Ver["HsBaVersion"]
Dll --> Conv["HsBaSlicerConverter"]
Dll --> Proto["HsBaSlicerProto"]
```

## Performance Considerations
- Background processing: run slicing on a background thread to keep the UI responsive.
- Memory constraints: minimize allocations, reuse buffers, and free results immediately after use.
- Threading: consider parallelizing independent stages if supported by the pipeline APIs.
- I/O: write large outputs incrementally and avoid keeping entire G-code in memory.
- Logging: reduce verbose logging in Release builds to lower overhead.
- ProGuard/R8: disable minification for native-heavy apps or add appropriate rules to preserve required symbols.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- UnsatisfiedLinkError: Ensure the correct ABI is packaged and loaded. Verify abiFilters matches the device architecture and that the .so exists under jniLibs/arm64-v8a.
- Missing dependencies at runtime: Confirm that dependent .so files are copied next to the main library. The Android build script copies DllHsBaSlicer artifacts into the same output directory.
- Crash on exit: Always free pipeline results and other allocated resources before returning to Java.
- Slow startup: Initialize only once and reuse the initialized state across calls.
- Build failures: Validate ANDROID_NDK path, ANDROID_PLATFORM, and ANDROID_ABI settings in CMake presets and CI workflows.

## Conclusion
The Android integration for HsBaSlicer centers on a small JNI bridge that delegates to well-defined C ABI pipeline functions. Correctness hinges on proper initialization, careful memory management, and robust error handling. The Gradle and CMake configurations provide a clear path to cross-compile for ARM64 and package the resulting libraries into an APK. For production applications, move heavy work off the UI thread, manage memory carefully, and instrument progress and errors for a smooth user experience.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Android Skeleton Usage
- Build native libs for Android using CMake with vcpkg and the Android NDK toolchain.
- Copy produced .so files into the app’s jniLibs directory.
- Open the android folder in Android Studio and run or build the APK.

### CI and Presets
- CMakePresets defines an Android preset targeting arm64-v8a and android-28.
- CI workflows install Android command-line tools, configure CMake, and copy built .so files into the app’s jniLibs directory.