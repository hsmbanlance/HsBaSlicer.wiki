# Multi-Platform Build System

## Update Summary
**Changes Made**
- Enhanced build system with comprehensive test support including static tests and cross-compilation environment detection
- Improved platform compatibility with better Android toolchain integration and modernized build configurations
- Added sophisticated dual licensing strategy with automatic copyleft kernel detection and conditional compilation
- Integrated C++20 module support with FILE_SET installation and modern API design
- Enhanced OpenVDB point cloud processing capabilities with parallel processing support
- Updated Android build system with JDK 21, SDK 34, Gradle 8.7, and NDK r27d for improved performance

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
This document explains the multi-platform build system for HsBaSlicer, focusing on how CMake 3.28+, vcpkg, and platform-specific presets orchestrate a consistent build across Windows, Linux, macOS, Android, iOS, and game consoles. The system has been significantly enhanced with C++20 module support, comprehensive installation capabilities, improved cross-platform compatibility, optimized Android builds with clang-scan-deps for superior incremental build performance, newly added OpenVDB-based point cloud processing capabilities, and advanced dual licensing strategy with conditional copyleft kernel support. It documents the modernized module layout, dependency management, shared vs static library configuration, sophisticated dual licensing strategy that automatically switches between MIT and GPL-3.0-or-later licenses based on copyleft kernel usage, and the integration points that enable the FDM pipeline (preprocess, slice, support, fill, path generation) to be built and linked uniformly using both traditional headers and C++20 modules.

## Project Structure
The repository is organized into feature-based modules with a top-level CMake orchestrating subprojects. Key aspects:
- Top-level CMake configures compiler standards, feature detection, platform flags, and third-party dependencies via vcpkg/pkg-config.
- Subdirectories define libraries and executables (e.g., base, 2D, paths, preprocess, support, meshmodel, convert, LibHsBaSlicer, DllHsBaSlicer, HsBaSlicer).
- ModuleHsBaSlicer provides C++20 module interface for modern consumers.
- PointCloud module provides OpenVDB-based point cloud processing capabilities.
- CMake presets standardize cross-platform builds using Ninja or Xcode generators and integrate vcpkg toolchains.
- Unified output directories place all artifacts under `bin/<configuration>` for consistent deployment.
- Android project uses Gradle to consume prebuilt native artifacts; iOS/macOS use Xcode generator presets.
- Enhanced Android builds now leverage clang-scan-deps for significantly improved incremental compilation performance.
- Sophisticated dual licensing system with automatic copyleft kernel detection and conditional compilation.

```mermaid
graph TB
Root["Top-level CMake 3.28+<br/>Feature checks, options, deps"] --> Base["base (HsBaSlicerBase)"]
Root --> Utils["utils (HsBaSlicerUtils)"]
Root --> TwoD["2D (HsBaSlicer2D)"]
Root --> Paths["paths (HsBaPaths)"]
Root --> Preprocess["preprocess (HsBaPreprocess)"]
Root --> Support["support (HsBaSupport)"]
Root --> Mesh["meshmodel (HsBaSlicerMesh)"]
Root --> Convert["convert"]
Root --> CAD["cadmodel (HsBaSlicerCADModel)"]
Root --> PointCloud["pointcloud (HsBaSlicerPointCloud)"]
Root --> Lib["LibHsBaSlicer (static/shared)"]
Root --> Module["ModuleHsBaSlicer (C++20 module)"]
Root --> Dll["DllHsBaSlicer (shared)"]
Root --> App["HsBaSlicer (app)"]
Root --> Tests["tests / static_tests"]
Root --> Docs["docs"]
Root --> Install["Installation & Export<br/>CMake Package Config + FILE_SET"]
AndroidCI[".github/workflows/build-android.yml<br/>clang-scan-deps enabled"] --> Root
MultiPlatform[".github/workflows/cmake-multi-platform.yml<br/>clang-scan-deps enabled"] --> Root
Copyleft["HSBA_COPL Option<br/>Automatic Detection"] --> Mesh
Copyleft --> CAD
```

## Core Components
- **Enhanced CMake Requirements**: Minimum CMake 3.28 for C++20 module support and FILE_SET functionality.
- Compiler and language standards: Enforces C++20 and conditional C23 where supported.
- **Advanced Feature Detection**: Concepts, ranges, source_location, NTTP, template-template matching, coroutines, explicit this, and C++20 modules.
- Platform detection: Desktop vs mobile vs game console toggles features like logging, dynamic loader, CGAL, OpenCascade, SQL backends, and OpenVDB point cloud processing.
- Dependency resolution: vcpkg-managed packages with platform-scoped features (e.g., sqlpp11 SQLite-only on mobile) and conditional OpenVDB support.
- Library type control: Shared vs static based on VCPKG_TARGET_TRIPLET or user option.
- Unified output directories: All binaries placed in `bin/<configuration>` for consistent deployment.
- **Comprehensive Installation Support**: Full CMake package configuration with export targets, header installation, and FILE_SET for C++20 modules.
- **Optimized Android Builds**: Enhanced with clang-scan-deps for superior incremental compilation performance.
- **Sophisticated Dual Licensing Strategy**: Automatic license switching between MIT and GPL-3.0-or-later based on copyleft kernel usage with runtime reporting.

Key behaviors:
- HSBA_DESKTOP, HSBA_MOBILE, HSBA_GAME_CONSOLE flags gate optional subsystems including OpenVDB point cloud processing.
- Optional bit7z compression and dynamic loader disabled on non-desktop platforms.
- Boolean operations disabled in Debug due to performance/memory constraints.
- Game console detection via VCPKG_TARGET_TRIPLET patterns (xbox, switch, playstation, stadia).
- C++20 Modules: Optional module building with automatic compiler capability detection.
- OpenVDB Integration: Conditional compilation with USE_OPENVDB flag for point cloud features on desktop platforms only.
- HSBA_COPL Management: Tri-state option (AUTO/ON/OFF) with automatic detection of copyleft kernels (CGAL, OpenCascade) and conditional compilation.
- Android Optimization: clang-scan-deps integration enables faster rebuilds by tracking precise file dependencies.

**Updated** Enhanced with CMake 3.28 minimum requirement, optional C++20 module support, OpenVDB point cloud processing, Android clang-scan-deps optimization, and sophisticated dual licensing strategy with automatic copyleft kernel detection.

## Architecture Overview
The build architecture integrates four layers:
- Configuration layer: CMake 3.28+ + CMakePresets + vcpkg configuration with sophisticated dual licensing support.
- Module layer: Feature-based libraries and executables with optional C++20 modules and OpenVDB point cloud processing.
- Platform layer: OS-specific toolchains, generators, and ABI settings.
- Installation layer: CMake package configuration, target export system, and FILE_SET support.
- Enhanced CI layer: Optimized workflows with clang-scan-deps for Android builds.

```mermaid
graph TB
Presets["CMakePresets.json<br/>Windows/Linux/macOS/iOS/Android presets"] --> CMakeRoot["Top-level CMakeLists.txt (3.28+)"]
VcpkgCfg["vcpkg-configuration.json<br/>registries, overlays, triplets"] --> CMakeRoot
VcpkgJson["vcpkg.json<br/>dependencies per platform<br/>dual licensing support"] --> CMakeRoot
BuildAndroid[".github/workflows/build-android.yml<br/>clang-scan-deps enabled"] --> CMakeRoot
CMakeMulti[".github/workflows/cmake-multi-platform.yml<br/>clang-scan-deps enabled"] --> CMakeRoot
CMakeRoot --> Modules["Submodules (base, utils, 2D, paths, preprocess, support, meshmodel, convert, cadmodel)"]
Modules --> PointCloud["pointcloud (OpenVDB-based)<br/>Conditional: USE_OPENVDB"]
Modules --> LibHsBaSlicer["LibHsBaSlicer (static/shared)"]
LibHsBaSlicer --> ModuleHsBaSlicer["ModuleHsBaSlicer (C++20 module)"]
ModuleHsBaSlicer --> DllHsBaSlicer["DllHsBaSlicer (shared)"]
DllHsBaSlicer --> App["HsBaSlicer (executable)"]
CMakeRoot --> Tests["tests/static_tests"]
CMakeRoot --> Docs["docs"]
CMakeRoot --> Install["Installation & Export<br/>Package Config + FILE_SET"]
Install --> ConfigFile["HsBaSlicerConfig.cmake.in"]
Install --> Targets["HsBaSlicerTargets.cmake"]
Install --> Version["HsBaSlicerConfigVersion.cmake"]
Install --> ModulesSet["FILE_SET hsba_slicer_modules"]
Copyleft["HSBA_COPL Detection<br/>MIT/GPL-3.0-or-later"] --> LicenseGen["Generator_Version.ps1<br/>Runtime License Reporting"]
```

## Detailed Component Analysis

### Top-level CMake Configuration
Responsibilities:
- Set minimum CMake version to 3.28 for C++20 module support.
- Configure C++20 and conditional C23.
- Run static feature checks including C++20 modules capability detection.
- Detect platform family and set desktop/mobile/console flags.
- Resolve third-party libraries via pkg-config and find_package.
- Toggle optional features (bit7z, dynamic loader, boolean ops, CAD kernel, SQL backends, OpenVDB point cloud processing).
- Control BUILD_SHARED_LIBS based on VCPKG_TARGET_TRIPLET.
- Include subdirectories for all modules and optional tests/docs.
- Unified output directories: All binaries placed in `bin/<configuration>`.
- Comprehensive installation: Full CMake package configuration with export targets and FILE_SET support.

```mermaid
flowchart TD
Start(["Configure"]) --> Standards["Set C++20 / C23"]
Standards --> Features["Run feature checks + C++20 modules"]
Features --> Platform["Detect platform family"]
Platform --> Copyleft["HSBA_COPL Detection<br/>AUTO/ON/OFF Logic"]
Copyleft --> Deps["Find dependencies (Boost, Clipper2, miniz, protobuf, etc.)"]
Deps --> Options["Apply platform options (bit7z, DLL loader, CGAL, OCCT, SQL, OpenVDB)"]
Options --> Linkage["Decide static vs shared via triplet"]
Linkage --> OutputDirs["Set unified output dirs (bin/<config>)"]
OutputDirs --> Install["Configure installation & export + FILE_SET"]
Install --> Subdirs["Add subdirectories (modules, tests, docs)"]
Subdirs --> End(["Configure complete"])
```

**Updated** Enhanced with CMake 3.28 minimum requirement, C++20 modules support, OpenVDB point cloud processing integration, and sophisticated HSBA_COPL dual licensing system.

### HSBA_COPL Dual Licensing System
Comprehensive dual licensing system with automatic copyleft kernel detection:
- Tri-State Option: HSBA_COPL supports AUTO/ON/OFF modes for flexible copyleft kernel management.
- Automatic Detection: Environment variable checking (VCPKG_MANIFEST_FEATURES, VCPKG_MANIFEST_NO_DEFAULT_FEATURES) followed by package probing.
- Conditional Compilation: CGAL and OpenCascade are only linked when HSBA_COPL is enabled.
- Runtime License Reporting: Effective license determined at configure time and reported via GetVersionInfo().
- Platform-Specific Behavior: Copyleft kernels disabled on mobile and game console platforms.

```mermaid
classDiagram
class HSBA_COPL_System {
+Tri-state option : AUTO/ON/OFF
+Environment variable detection
+Package probing for CGAL/OpenCASCADE
+Conditional compilation flags
+Runtime license reporting
}
class License_Detection {
+Check VCPKG_MANIFEST_FEATURES
+Check VCPKG_MANIFEST_NO_DEFAULT_FEATURES
+find_package(CGAL CONFIG QUIET)
+find_package(OpenCASCADE CONFIG QUIET)
}
class Runtime_License {
+GetVersionInfo() returns license
+HsBaGetVersionJson() returns JSON
+License : "MIT" or "GPL-3.0-or-later"
}
HSBA_COPL_System --> License_Detection : "uses"
HSBA_COPL_System --> Runtime_License : "reports"
```

### OpenVDB Point Cloud Processing Module
Comprehensive OpenVDB-based point cloud processing capabilities:
- Conditional Compilation: Only available on desktop platforms (Windows, Linux, macOS) with USE_OPENVDB flag.
- Advanced Operations: Spatial queries, downsampling, normal computation, statistical filtering, and mesh reconstruction.
- TBB Integration: Parallel processing support for large point clouds using Intel TBB.
- Imath Math Library: High-performance mathematical operations for 3D geometry processing.
- Blosc Compression: Efficient storage and transfer of point cloud data.
- MSVC Optimization: Special handling for large object files with /bigobj flag.

```mermaid
classDiagram
class OpenVdbModel {
+Point cloud operations
+Spatial queries (RadiusSearch, KNN)
+Downsampling and filtering
+Normal computation
+Mesh reconstruction
+Statistical outlier removal
}
class HsBaSlicerPointCloud {
+Static library
+OpenVDB integration
+TBB parallel processing
+Imath math operations
+Blosc compression support
}
OpenVdbModel --> HsBaSlicerPointCloud : "implemented in"
HsBaSlicerPointCloud --> OpenVDB : : openvdb : "links"
HsBaSlicerPointCloud --> TBB : : tbb : "links"
HsBaSlicerPointCloud --> Imath : : Imath : "links"
HsBaSlicerPointCloud --> blosc : "links"
HsBaSlicerPointCloud --> ZLIB : : ZLIB : "links"
```

### C++20 Module System (ModuleHsBaSlicer)
Comprehensive C++20 module support with class-based API:
- Module Interface: Single-file module (hsba_slicer.cppm) providing modern C++ API.
- Automatic Detection: Compiler capability detection for MSVC 19.34+, GCC 14+, Clang 16+.
- Conditional Building: Optional module building controlled by HSBA_SLICER_MODULE option.
- Modern API Design: Class-based RAII interfaces replacing free functions.
- FILE_SET Integration: Proper installation of module interface files.

```mermaid
classDiagram
class ModuleHsBaSlicer {
+Static library with CXX_MODULES FILE_SET
+C++20 module interface (hsba_slicer.cppm)
+Class-based API wrapping LibHsBaSlicer
+Automatic compiler detection
}
class Model {
+RAII model handle
+translate(), rotate(), scale()
+slice(), sliceD()
+info(), raw(), name()
}
class FdmPipeline {
+Full FDM pipeline
+run(), sliceAll(), generateSupports()
+fill(), generatePath()
}
class SlaPipeline {
+SLA pipeline with floor/render
+run(), generateFloor(), renderLayer()
+savePackage()
}
ModuleHsBaSlicer --> Model : "exports"
ModuleHsBaSlicer --> FdmPipeline : "exports"
ModuleHsBaSlicer --> SlaPipeline : "exports"
ModuleHsBaSlicer --> LibHsBaSlicer : "links"
```

### CMake Presets and Toolchains
- Provides named presets for Windows, Linux, macOS, iOS, and Android.
- Uses Ninja as primary generator; Xcode for iOS.
- Integrates vcpkg toolchain file and sets binary/install directories under out/.
- Android preset configures NDK, ABI, API level, and CMAKE_SYSTEM_NAME.
- iOS preset targets arm64 with deployment target 16.3.
- Consistent build directory structure: All presets use `${sourceDir}/out/build/${presetName}`.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant CMake as "CMake CLI"
participant Preset as "CMakePresets.json"
participant Vcpkg as "vcpkg.cmake"
Dev->>CMake : cmake . --preset <name>
CMake->>Preset : Load preset (generator, vars, condition)
Preset-->>CMake : Toolchain file, build type, arch
CMake->>Vcpkg : Use vcpkg toolchain
Vcpkg-->>CMake : Resolved dependencies
CMake-->>Dev : Configure complete (output : out/build/<preset>/bin/<config>)
```

### Enhanced vcpkg Integration and Dual Licensing Strategy
Comprehensive vcpkg integration with sophisticated dual licensing support:
- Centralized dependency list with platform scoping and features.
- Dual licensing strategy: MIT license by default, switches to GPL-3.0-or-later when copyleft kernels are used.
- Registries include default git baseline and Microsoft artifact registry.
- Overlay ports and triplets allow local overrides.
- Platform-specific dependencies: Different dependency sets for desktop, mobile, and game console targets.
- OpenVDB integration: Apache-2.0 licensed dependency for point cloud processing.
- Copyleft feature management: CGAL (GPL-3.0-or-later), libigl[cgal], and OpenCascade (LGPL-2.1-only) included via "copyleft" feature.

```mermaid
graph LR
VcpkgCfg["vcpkg-configuration.json"] --> Reg["Default registry (git baseline)"]
VcpkgCfg --> ArtReg["Microsoft artifact registry"]
VcpkgCfg --> Overlays["overlay-ports / overlay-triplets"]
VcpkgJson["vcpkg.json<br/>MIT license + copyleft feature"] --> Deps["Dependencies by platform/features"]
Deps --> Mobile["Mobile-specific deps (SQLite only)"]
Deps --> Desktop["Desktop-specific deps (MySQL, PostgreSQL, OpenVDB)"]
Deps --> Copyleft["CGAL (GPL), OpenCascade (LGPL)"]
Copyleft --> LicenseSwitch["License switches to GPL-3.0-or-later"]
```

**Updated** Enhanced platform-specific dependency management with mobile vs desktop configurations and sophisticated dual licensing support with automatic copyleft kernel detection.

### Installation and Package Configuration
Comprehensive installation support with CMake package configuration:
- Target export: All libraries exported with HsBaSlicer:: namespace.
- Header installation: Public headers installed to structured include directories.
- FILE_SET support: C++20 module interface files properly installed.
- Package config files: Generated HsBaSlicerConfig.cmake and version files.
- Dependency management: Automatic dependency resolution via find_dependency().
- Cross-platform compatibility: Proper handling of runtime/library/archive destinations.

```mermaid
flowchart TD
Install["install(TARGETS ...)"] --> Export["Export HsBaSlicerTargets"]
Export --> FileSet["Install FILE_SET hsba_slicer_modules"]
FileSet --> Config["configure_package_config_file()"]
Config --> Version["write_basic_package_version_file()"]
Config --> FindDep["find_dependency() calls"]
FindDep --> Usage["External projects use find_package(HsBaSlicer)"]
```

### Deployment Utilities
Enhanced deployment support with specialized tools:
- DLL deployment script: deploy_dlls.cmake for copying PDB debug symbols.
- Configuration-aware copying: Automatically copies logcfg.ini to correct build configuration directory.
- Conditional execution: Skips missing files gracefully (Release mode may not generate PDBs).

```mermaid
flowchart TD
Build["Build completes"] --> DeployScript["deploy_dlls.cmake"]
DeployScript --> CheckFiles["Check if PDB files exist"]
CheckFiles --> Copy["Copy existing PDBs to exe directory"]
Copy --> Done["Deployment complete"]
```

### Enhanced Android Build System with Modern Toolchain
Significantly upgraded Android build system with latest toolchain versions:
- Java JDK 21: Upgraded from JDK 11 to JDK 21 for improved performance and security.
- Android SDK 34: Updated from SDK 31 to SDK 34 with latest APIs and platform support.
- Gradle 8.7: Upgraded from Gradle 7.5.1 to 8.7 for enhanced build performance.
- Android Gradle Plugin 8.3.2: Updated from 7.4.2 to 8.3.2 with modern build features.
- NDK r27d: Latest Android NDK with improved clang-scan-deps integration.
- Enhanced CI/CD: Both workflow files now include comprehensive Android SDK and NDK setup.

```mermaid
flowchart TD
AndroidWorkflow[".github/workflows/build-android.yml"] --> JDK21["OpenJDK 21 Installation"]
AndroidWorkflow --> SDK34["Android SDK 34 Setup"]
AndroidWorkflow --> NDK27d["Android NDK r27d Installation"]
AndroidWorkflow --> Gradle87["Gradle 8.7 Configuration"]
AndroidWorkflow --> AGP832["AGP 8.3.2 Plugin"]
AndroidWorkflow --> ScanDeps["CMAKE_CXX_COMPILER_CLANG_SCAN_DEPS"]
ScanDeps --> NDKTool["Android NDK clang-scan-deps"]
NDKTool --> Incremental["Improved Incremental Builds"]
Incremental --> FasterRebuild["Faster Compilation Times"]
CMakeMulti[".github/workflows/cmake-multi-platform.yml"] --> CMakeConfig2["CMake Configuration"]
CMakeConfig2 --> ScanDeps2["CMAKE_CXX_COMPILER_CLANG_SCAN_DEPS"]
ScanDeps2 --> NDKTool2["Android NDK clang-scan-deps"]
NDKTool2 --> Incremental2["Improved Incremental Builds"]
Incremental2 --> FasterRebuild2["Faster Compilation Times"]
```

### Comprehensive Test Support System
**New** Enhanced test infrastructure with comprehensive coverage and cross-compilation support:
- **Dynamic Tests**: Extensive Boost unit test framework integration covering all major components.
- **Static Tests**: Compile-time validation for constexpr and template functionality.
- **Cross-Compilation Support**: Automatic test disabling during cross-compilation with proper build configuration.
- **Conditional Testing**: Platform-specific test execution with appropriate feature gating.
- **Test Automation**: Post-build test execution with configurable test running behavior.

```mermaid
graph TB
Tests["tests/CMakeLists.txt"] --> Dynamic["Dynamic Unit Tests<br/>Boost Framework"]
StaticTests["static_tests/CMakeLists.txt"] --> Static["Static Compile Tests<br/>Template Validation"]
Dynamic --> CoreTests["Core Functionality Tests<br/>AnyObject, Graph, Pool"]
Dynamic --> ModelTests["Model Tests<br/>Mesh, CAD, PointCloud"]
Dynamic --> PipelineTests["Pipeline Tests<br/>FDM, SLA, SLS"]
Static --> BaseStatic["base_static_tests<br/>Compile-time Validation"]
Static --> UtilsStatic["utils_static_tests<br/>Template Testing"]
CrossComp["Cross-Compilation Detection"] --> TestControl["Test Execution Control"]
TestControl --> EnableTests["Enable Tests on Native"]
TestControl --> DisableTests["Disable Tests on Cross-Compile"]
```

### Module: base (HsBaSlicerBase)
- Static library providing core utilities, coroutine primitives, object pools, thread pool, units, reflection helpers.
- Links Eigen3 and Boost; locale/nowide excluded on mobile/console.
- Exposes magic_enum.
- Platform-specific linking: Conditional linking based on target platform capabilities.

```mermaid
classDiagram
class HsBaSlicerBase {
+Static library
+Coroutines (Task, Generator)
+Object/Thread/Memory pools
+Units, reflection, delegates
}
HsBaSlicerBase --> Eigen3 : "links"
HsBaSlicerBase --> Boost : "links"
HsBaSlicerBase --> magic_enum : "links"
HsBaSlicerBase ..> iconv : "iOS only"
```

**Updated** Enhanced platform-specific linking with iOS iconv support.

### Module: LibHsBaSlicer (Public API surface)
- Builds as static or shared depending on global BUILD_SHARED_LIBS.
- Includes Slice, Preprocess, Support, Fill, Path modules.
- Links against base, utils, mesh, 2D, preprocess, support, paths, and optionally CAD model.
- Applies precompiled headers and export macros when shared.
- Conditional CAD model linking: Only links CAD model on desktop platforms.

```mermaid
graph TB
LHS["LibHsBaSlicer"] --> Base["HsBaSlicerBase"]
LHS --> Utils["HsBaSlicerUtils"]
LHS --> Mesh["HsBaSlicerMesh"]
LHS --> TwoD["HsBaSlicer2D"]
LHS --> Prep["HsBaPreprocess"]
LHS --> Supp["HsBaSupport"]
LHS --> Paths["HsBaPaths"]
LHS -. desktop only .-> CAD["HsBaSlicerCADModel"]
```

### Module: DllHsBaSlicer (System API)
- Shared library exposing C-compatible API for FDM pipeline.
- Links LibHsBaSlicer and underlying modules.
- Defines enums, structs, and functions for synchronous/asynchronous execution and progress callbacks.
- Export macro configuration: Properly configured for both static and shared builds.

```mermaid
classDiagram
class DllHsBaSlicer {
+Exports C API
+FDM pipeline config/result
+Sync/Async run functions
+Progress/result callbacks
}
DllHsBaSlicer --> LibHsBaSlicer : "links"
DllHsBaSlicer --> HsBaSlicerBase : "links"
DllHsBaSlicer --> HsBaSlicerUtils : "links"
DllHsBaSlicer --> HsBaSlicer2D : "links"
DllHsBaSlicer --> HsBaPreprocess : "links"
DllHsBaSlicer --> HsBaSupport : "links"
DllHsBaSlicer --> HsBaPaths : "links"
```

### Coroutines Foundation (Task/Generator)
- Provides Task<T>, Task<void>, CustomAllocatorTask, IExecutor, AsyncExecutor, NoopExecutor, DispatchAwaiter, and Generator<T>.
- Enables asynchronous pipelines with co_await semantics and completion callbacks.

```mermaid
classDiagram
class IExecutor {
+execute(func)
}
class NoopExecutor
class AsyncExecutor
class Task~T, Executor~ {
+then(cb)
+catching(cb)
+finally(cb)
+get_result()
}
class Task~void, Executor~ {
+then(cb)
+catching(cb)
+finally(cb)
+get_result()
}
class CustomAllocatorTask~T, Executor, Allocator~
class Generator~T~ {
+yield_value(value)
+initial_suspend()
+final_suspend()
}
IExecutor <|-- NoopExecutor
IExecutor <|-- AsyncExecutor
Task~T, Executor~ ..> IExecutor : "uses"
Task~void, Executor~ ..> IExecutor : "uses"
CustomAllocatorTask~T, Executor, Allocator~ ..> IExecutor : "uses"
```

### Slice Interface (Existing)
- Exposes safe and unsafe slicing APIs returning polygonal layers at a given height.
- Also provides Lua-scripted variants.

```mermaid
flowchart TD
Model["IModel"] --> Slice["Slice(height) -> Polygons"]
Model --> UnsafeSlice["UnSafeSlice(height) -> UnSafePolygons"]
Model --> SliceLua["SliceLua(script,height) -> Polygons"]
Model --> UnsafeSliceLua["UnSafeSliceLua(script,height) -> UnSafePolygons"]
```

### FDM Pipeline API (C-compatible)
- Defines configuration struct, result struct, progress callback, and sync/async entry points.
- Intended to orchestrate preprocess -> slice -> support -> fill -> path generation internally.

```mermaid
sequenceDiagram
participant Client as "Client"
participant API as "DllHsBaSlicer"
participant Pipe as "Pipeline (internal)"
Client->>API : HsBaRunFdmPipeline(config, callback, user_data)
API->>Pipe : Execute steps (preprocess/slice/support/fill/path)
Pipe-->>API : Progress updates via callback
Pipe-->>API : Result (G-code, stats)
API-->>Client : HsBaFdmPipelineResult_t
Client->>API : HsBaFreePipelineResult(result)
```

### Preprocessing and Support Primitives
- ModelLoader manages named models with automatic format selection and optional CGAL boolean/shell operations.
- FDM support implementations provide plane, tree, and honeycomb strategies.
- Enhanced with OpenVDB: Point cloud operations available when USE_OPENVDB is defined.

```mermaid
classDiagram
class ModelLoader {
+LoadModel(name, filePath)
+GetModel(name)
+InsertModel(name, model)
+RemoveModel(name)
+ContainsModel(name)
+ModelCount()
+GetModelNames()
+Cleanup()
+PointCloudToMesh(sourceName, resultName, voxelSize, particleRadius)
+MergePointClouds(leftName, rightName, resultName)
+DownsamplePointCloud(sourceName, resultName, voxelSize)
+RemovePointCloudOutliers(sourceName, resultName, k, multiplier)
+PointCloudCentroid(sourceName)
+PointCloudNormals(sourceName, k)
+PointCloudCount(sourceName)
}
class FdmPlaneSupport {
+Generate(current_layer, prev_layer, layer_height, config)
}
class FdmTreeSupport {
+Generate(...)
-GenerateBranches(...)
}
class FdmHoneycombSupport {
+Generate(...)
-GenerateHoneycomb(...)
}
```

**Updated** Enhanced with OpenVDB-based point cloud operations when USE_OPENVDB is defined.

### Enhanced Android Integration with Modern Toolchain
Modernized Android build system with latest toolchain versions:
- Gradle Wrapper: Configured with Gradle 8.7 for optimal build performance.
- Android Gradle Plugin 8.3.2: Latest plugin with enhanced build features and optimizations.
- Android SDK 34: Target SDK updated to latest with modern APIs and security patches.
- Java JDK 21: Upgraded from JDK 11 for improved performance and security.
- NDK r27d: Latest NDK with enhanced clang-scan-deps support for faster builds.
- Enhanced CI Integration: Both workflow files now include comprehensive Android SDK and NDK setup with proper caching.

```mermaid
graph TB
Gradle["android/build.gradle<br/>AGP 8.3.2"] --> AppGradle["android/app/build.gradle<br/>SDK 34, JDK 21"]
AppGradle --> JNILibs["jniLibs.srcDirs = src/main/jniLibs"]
AppGradle --> ABIs["abiFilters arm64-v8a"]
AppGradle --> CMakeOut["CMake output: out/build/android-release/bin/Release"]
AndroidCI[".github/workflows/build-android.yml<br/>JDK 21, SDK 34, NDK r27d"] --> CMakeOut
MultiPlatform[".github/workflows/cmake-multi-platform.yml<br/>JDK 21, SDK 34, NDK r27d"] --> CMakeOut
GradleWrapper["gradle-wrapper.properties<br/>Gradle 8.7"] --> AppGradle
SettingsGradle["settings.gradle<br/>Repository configuration"] --> AppGradle
```

## Dependency Analysis
High-level linkage between major components:

```mermaid
graph TB
Base["HsBaSlicerBase"] --> Lib["LibHsBaSlicer"]
Utils["HsBaSlicerUtils"] --> Lib
TwoD["HsBaSlicer2D"] --> Lib
Prep["HsBaPreprocess"] --> Lib
Supp["HsBaSupport"] --> Lib
Mesh["HsBaSlicerMesh"] --> Lib
Paths["HsBaPaths"] --> Lib
CAD["HsBaSlicerCADModel"] -. desktop only .-> Lib
PointCloud["HsBaSlicerPointCloud"] -. desktop only .-> Lib
Lib --> Module["ModuleHsBaSlicer (C++20)"]
Module --> Dll["DllHsBaSlicer"]
Dll --> Install["Installation & Export"]
Install --> External["External Projects"]
AndroidCI[".github/workflows/build-android.yml<br/>JDK 21, SDK 34, NDK r27d"] --> Lib
MultiPlatform[".github/workflows/cmake-multi-platform.yml<br/>JDK 21, SDK 34, NDK r27d"] --> Lib
Copyleft["HSBA_COPL<br/>Conditional Dependencies"] --> Mesh
Copyleft --> CAD
```

**Updated** Added C++20 module layer, enhanced installation/export layer for external project usage, OpenVDB point cloud processing module, modernized Android toolchain with JDK 21, SDK 34, and NDK r27d, and sophisticated HSBA_COPL dual licensing system with conditional dependency management.

## Performance Considerations
- Boolean operations disabled in Debug builds to avoid high memory usage and slow CGAL/IGL performance.
- Model pool size reduced on constrained platforms (mobile/console) to limit memory footprint.
- Dynamic loader and bit7z disabled on non-desktop platforms to reduce runtime overhead and complexity.
- Prefer Release builds for production to optimize slicing and path generation throughput.
- Game console optimizations: Specific feature gating for console platforms to minimize resource usage.
- C++20 modules benefits: Faster compile times and improved build performance for module consumers.
- Android clang-scan-deps optimization: Significantly improved incremental build performance through precise dependency tracking, reducing unnecessary recompilation during development and CI/CD processes.
- Modern toolchain benefits: JDK 21 provides better garbage collection and performance improvements over JDK 11.
- Gradle 8.7 enhancements: Improved build cache, parallel execution, and dependency resolution performance.
- OpenVDB performance: TBB integration enables parallel processing of large point clouds; Blosc compression reduces memory footprint.
- HSBA_COPL optimization: Conditional compilation ensures copyleft kernels are only included when needed, reducing build times and binary sizes for MIT-licensed builds.

**Updated** Added modern toolchain performance benefits including JDK 21 improvements, Gradle 8.7 enhancements, Android SDK 34 optimizations, OpenVDB parallel processing capabilities, and HSBA_COPL conditional compilation optimizations.

## Troubleshooting Guide
Common issues and resolutions:
- Missing C++20 support: Ensure compiler meets requirements; CMake enforces C++20 and will fail early if concepts/ranges/source_location are unavailable.
- CMake 3.28 requirement: Upgrade CMake to 3.28+ for C++20 module support and FILE_SET functionality.
- vcpkg not found: Provide VCPKG_ROOT environment variable or pass -DCMAKE_TOOLCHAIN_FILE explicitly; verify vcpkg-configuration.json registries and baselines.
- Android build fails: Confirm ANDROID_NDK_HOME is set; use android-release preset; ensure ABI matches app module abiFilters.
- Android SDK issues: Verify Android SDK 34 is installed; check sdkmanager configuration; ensure platform-tools are up to date.
- Java JDK 21 problems: Ensure JDK 21 is properly installed and JAVA_HOME is set correctly; verify gradle.properties JVM args.
- Gradle 8.7 compatibility: Check that all plugins are compatible with Gradle 8.7; update deprecated configurations.
- iOS build fails: Verify Xcode generator preset and deployment target >= 16.3; confirm arm64 architecture.
- Debug slowdowns: Switch to Release; boolean operations are intentionally disabled in Debug.
- Installation issues: Ensure proper CMake package configuration files are installed; check namespace usage (HsBaSlicer::).
- Game console builds: Verify VCPKG_TARGET_TRIPLET matches expected patterns (xbox, switch, playstation, stadia).
- DLL deployment: Use deploy_dlls.cmake script for PDB copying; ensure TARGET_BIN and PDB_FILES variables are set correctly.
- C++20 modules not building: Check compiler version (MSVC 19.34+, GCC 14+, Clang 16+) and HSBA_SLICER_MODULE option.
- Module import errors: Ensure consumer project also uses CMake 3.28+ and supports C++20 modules.
- Android clang-scan-deps issues: Verify Android NDK r27d+ is installed; ensure clang-scan-deps path is accessible; check that CMAKE_CXX_COMPILER_CLANG_SCAN_DEPS points to correct NDK toolchain location.
- NDK r27d configuration: Verify NDK path is correctly set; check that clang-scan-deps binary exists at expected location.
- OpenVDB build failures: Ensure desktop platform (not Android/iOS/game console); verify OpenVDB dependencies (TBB, Imath, Blosc, ZLIB) are available.
- USE_OPENVDB compilation errors: Check that USE_OPENVDB is defined; verify OpenVDB is found during configuration; ensure pointcloud module is included in build.
- HSBA_COPL configuration issues: Use -DHSBA_COPL=ON/OFF to force copyleft kernel inclusion/exclusion; check environment variables VCPKG_MANIFEST_FEATURES and VCPKG_MANIFEST_NO_DEFAULT_FEATURES.
- Dual licensing conflicts: Verify copyleft kernel detection logic; check generated version.cpp for correct license determination; ensure vcpkg.json copyleft feature is properly configured.
- CGAL/OpenCascade not found: When HSBA_COPL=AUTO, ensure CGAL and OpenCascade are installed via vcpkg; check find_package results in CMake output.
- Test execution issues: Verify HSBA_SLICER_USE_TESTS option; check cross-compilation detection; ensure test dependencies are available.
- Static tests compilation: Ensure constexpr and template features are supported by compiler; check static_tests CMake configuration.

**Updated** Added troubleshooting for Android SDK 34, Java JDK 21, Gradle 8.7 compatibility, NDK r27d configuration, OpenVDB integration, HSBA_COPL dual licensing system, copyleft kernel management, and comprehensive test support.

## Conclusion
The HsBaSlicer build system leverages modern CMake 3.28+ practices, vcpkg for dependency management, and platform presets to deliver a consistent, extensible, and efficient build across desktop and mobile environments. The recent enhancements introduce C++20 module support through ModuleHsBaSlicer, comprehensive installation capabilities with FILE_SET support, improved cross-platform compatibility including game console targets, significantly optimized Android builds with clang-scan-deps for superior incremental compilation performance, newly integrated OpenVDB-based point cloud processing capabilities, and advanced dual licensing strategy with automatic copyleft kernel detection. The modular design cleanly separates core utilities, geometry kernels, and pipeline stages, while the dual API approach (traditional C ABI in DllHsBaSlicer and modern C++20 modules in ModuleHsBaSlicer) exposes ergonomic interfaces for both legacy and modern applications. The enhanced CMake package configuration enables seamless integration into external projects with proper dependency resolution and module support. The new Android build optimizations through clang-scan-deps integration provide substantial performance improvements in both development and continuous integration environments. The modernized Android toolchain with JDK 21, SDK 34, Gradle 8.7, and AGP 8.3.2 ensures cutting-edge performance, security, and compatibility with the latest Android ecosystem features. The addition of OpenVDB support enables advanced point cloud processing with spatial queries, mesh reconstruction, and parallel processing capabilities, while the sophisticated HSBA_COPL dual licensing strategy ensures compliance with various open-source licensing requirements through automatic detection and conditional compilation of copyleft kernels (CGAL, OpenCascade). The comprehensive test support system provides extensive coverage with both dynamic and static testing capabilities, ensuring code quality across all platforms. The system now provides developers with full control over licensing compliance while maintaining maximum flexibility for different deployment scenarios.

## Appendices

### Quick Build Commands
- Windows (Release): Select windows-release preset and build.
- Linux (Release): cmake . --preset linux-release && cd out/build/linux-release && cmake --build .
- Android (arm64): cmake . --preset android-release && cd out/build/android-release && cmake ..
- iOS (arm64): cmake . --preset ios-release
- Installation: cmake --install out/build/windows-release --prefix ./install
- External project usage: find_package(HsBaSlicer REQUIRED) in consumer CMakeLists.txt
- C++20 modules: Enable HSBA_SLICER_MODULE=ON for module support (requires CMake 3.28+)
- Android with modern toolchain: Ensure JDK 21, Android SDK 34, and NDK r27d are installed; workflows automatically configure clang-scan-deps.
- OpenVDB point cloud processing: Available automatically on desktop platforms; USE_OPENVDB flag enables point cloud operations.
- HSBA_COPL configuration: Use -DHSBA_COPL=ON to force copyleft kernels, -DHSBA_COPL=OFF to disable them, or -DHSBA_COPL=AUTO for automatic detection.
- Test execution: Use ctest to run tests; HSBA_SLICER_RUN_TESTS_AFTER_BUILD controls post-build test execution.
- Static tests: Enable HSBA_SLICER_USE_STATIC_TESTS for compile-time validation.

**Updated** Added modern Android toolchain build instructions with JDK 21, SDK 34, and NDK r27d configuration guidance, plus OpenVDB point cloud processing availability, HSBA_COPL dual licensing configuration options, and comprehensive test support commands.

### CMake Package Configuration
External projects can now easily integrate HsBaSlicer with full C++20 module support:

```cmake
# In your project's CMakeLists.txt (requires CMake 3.28+)
find_package(HsBaSlicer REQUIRED)

# Traditional C API usage
target_link_libraries(your_app PRIVATE HsBaSlicer::DllHsBaSlicer)

# Modern C++20 modules usage (if available)
# target_link_libraries(your_app PRIVATE HsBaSlicer::ModuleHsBaSlicer)
```

The package configuration automatically handles:
- Dependency resolution (Eigen3, magic_enum, Clipper2, Lua, Protobuf, OpenSSL)
- Target namespace (HsBaSlicer::)
- Cross-platform compatibility
- Version checking and compatibility
- C++20 module FILE_SET installation
- OpenVDB point cloud processing (when available)
- HSBA_COPL conditional dependencies (CGAL, OpenCascade when enabled)

### C++20 Module Usage Example
Modern C++20 module consumer example:

```cpp
// Consumer application using C++20 modules
import hsba.slicer;

int main() {
    try {
        // Create model with RAII
        HsBa::Slicer::Model model("test", "model.stl");
        
        // Use FDM pipeline
        HsBa::Slicer::FdmPipeline pipeline;
        auto result = pipeline.run(model);
        
        std::cout << "Generated " << result.total_layers << " layers\n";
    } catch (const HsBa::Slicer::SlicerError& e) {
        std::cerr << "Error: " << e.what() << "\n";
        return 1;
    }
    
    return 0;
}
```

### Android Modern Toolchain Configuration Details
Technical details for Android build system upgrades:

The Android build system has been comprehensively upgraded with the following versions:

- Java JDK 21: Upgraded from JDK 11 for improved performance, security, and modern Java features.
- Android SDK 34: Updated from SDK 31 with latest APIs, security patches, and platform support.
- Gradle 8.7: Upgraded from Gradle 7.5.1 with enhanced build performance and caching.
- Android Gradle Plugin 8.3.2: Updated from 7.4.2 with modern build features and optimizations.
- Android NDK r27d: Latest NDK with enhanced clang-scan-deps support and improved toolchain.

Both workflow files have been updated to include comprehensive setup:
- .github/workflows/build-android.yml: Lines 16, 37, 46, 95
- .github/workflows/cmake-multi-platform.yml: Lines 203, 217, 227, 276

Key Configuration Parameters:
- CMAKE_CXX_COMPILER_CLANG_SCAN_DEPS: Points to $ANDROID_NDK/toolchains/llvm/prebuilt/linux-x86_64/bin/clang-scan-deps
- ANDROID_PLATFORM: Set to android-28 for compatibility
- ABI Filters: arm64-v8a for 64-bit ARM devices
- JVM Args: -Xmx2048m -Dfile.encoding=UTF-8 in gradle.properties

Benefits:
- Performance: JDK 21 provides better garbage collection and JIT compilation
- Security: Latest SDK and NDK include critical security patches
- Compatibility: Support for latest Android APIs and device features
- Build Speed: Gradle 8.7 with improved caching and parallel execution
- Incremental Builds: clang-scan-deps enables precise dependency tracking

### OpenVDB Point Cloud Processing Details
Technical details for OpenVDB integration:

The OpenVDB point cloud processing module provides advanced 3D point cloud operations:

Available Platforms: Desktop only (Windows, Linux, macOS) - disabled on Android, iOS, and game consoles.

Key Dependencies:
- OpenVDB: Core point cloud and volumetric data library
- Intel TBB: Parallel processing framework for large datasets
- Imath: High-performance mathematical operations
- Blosc: Data compression for efficient storage
- ZLIB: Additional compression support
- Boost iostreams: File I/O operations

Capabilities:
- Spatial Queries: Radius search, K-nearest neighbors, nearest neighbor finding
- Point Cloud Operations: Downsampling, filtering, statistical outlier removal
- Geometry Processing: Normal computation, centroid calculation, merging
- Mesh Reconstruction: Level set-based triangle mesh generation
- Data Management: Voxelization, point storage, serialization

Compilation Flags:
- USE_OPENVDB: Defined when OpenVDB is available
- /bigobj: MSVC-specific flag for large object files
- Parallel Processing: TBB-enabled for performance optimization

Integration Points:
- ModelLoader: Point cloud operations exposed through preprocessing API
- Conditional Compilation: All point cloud features guarded by USE_OPENVDB
- Platform Detection: Automatic disablement on unsupported platforms

### HSBA_COPL Dual Licensing Strategy Details
Technical details for conditional licensing system:

The project implements a sophisticated dual licensing system with automatic copyleft kernel detection:

License Determination:
- Default: MIT License for builds without copyleft dependencies
- Conditional: GPL-3.0-or-later when CGAL or OpenCascade are used
- Runtime Detection: License reported via GetVersionInfo() and HsBaGetVersionJson()

Copyleft Dependencies:
- CGAL: GPL-3.0-or-later (computational geometry algorithms)
- OpenCascade: LGPL-2.1-only (CAD modeling kernel)
- OpenVDB: Apache-2.0 (no impact on licensing)

Platform-Specific Behavior:
- Desktop (Windows/Linux/macOS): May include copyleft kernels → GPL license
- Mobile (Android/iOS): Excludes copyleft kernels → MIT license  
- Game Consoles: Excludes copyleft kernels → MIT license

Implementation:
- vcpkg.json: Defines "copyleft" feature with GPL-3.0-or-later license
- Generator_Version.ps1: Parses vcpkg.json to determine effective license
- Runtime API: License information available through version queries
- HSBA_COPL Option: Tri-state (AUTO/ON/OFF) with automatic detection logic

Detection Logic:
1. Check VCPKG_MANIFEST_FEATURES environment variable for "copyleft"
2. Check VCPKG_MANIFEST_NO_DEFAULT_FEATURES for explicit disabling
3. Probe for installed CGAL/OpenCascade packages via find_package
4. Set HSBA_COPL accordingly and apply conditional compilation

Benefits:
- Flexibility: Users can choose appropriate license based on their needs
- Compliance: Automatic license determination prevents legal issues
- Transparency: Runtime license reporting ensures clarity
- Performance: Conditional compilation reduces binary size for MIT builds

### Comprehensive Test Infrastructure Details
Technical details for the enhanced test system:

The test infrastructure provides comprehensive coverage across all major components:

Dynamic Tests (Boost Unit Test Framework):
- Core Functionality: AnyObject, AnyVisit, Coroutines, Memory/Thread/Object Pools
- Data Processing: Graph operations, String utilities, ConfigMap conversions
- Model Testing: Mesh models (IGL, CGAL, OCCT, OpenVDB), Full topology models
- Pipeline Testing: Polygon filling, Image processing, Path generation
- File Operations: ZIP/UNZIP operations, Remote execution, SQL database access
- Platform Integration: Lua scripting, Cipher operations, File operator tests

Static Tests (Compile-time Validation):
- Template Validation: Constexpr functionality and template parameter testing
- Base Library Tests: Core utility function validation at compile time
- Utility Tests: Helper function template instantiation verification

Cross-Compilation Support:
- Automatic Detection: CMAKE_CROSSCOMPILING flag disables test execution
- Conditional Building: Tests are built but not executed during cross-compilation
- Platform Gating: Tests disabled on Android, iOS, and game console platforms

Test Configuration:
- HSBA_SLICER_USE_TESTS: Master switch for all tests (default: ON)
- HSBA_SLICER_RUN_TESTS_AFTER_BUILD: Controls post-build test execution (default: ON)
- HSBA_SLICER_USE_STATIC_TESTS: Enables static compile-time tests (default: ON)

Test Automation:
- CTest Integration: Standard CMake testing framework integration
- Post-build Execution: Automatic test running after successful builds
- Target Grouping: ALL_TEST_TARGETS list for batch test execution
- Conditional Features: CGAL tests only built when HSBA_COPL is enabled