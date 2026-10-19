# Deployment Troubleshooting & FAQ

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
This document is the deployment troubleshooting and FAQ guide for HsBaSlicer. It focuses on build failures, dependency resolution with vcpkg, platform-specific issues, runtime performance and memory diagnostics, distribution packaging strategies, licensing implications, supported platforms, migration guidance, known limitations, and roadmap items. The content is derived from the repository’s CMake configuration, vcpkg manifests, presets, documentation, and tests.

HsBaSlicer is a modular, cross-platform C++ framework for 3D-printing slicers. It exposes:
- A shared-library C ABI entry point (`DllHsBaSlicer`) for external languages.
- A static/shared library API (`LibHsBaSlicer`) for full slicing workflows.
- Optional copyleft kernels (CGAL, OpenCascade) that change the effective license to GPL-3.0-or-later when enabled.

## Project Structure
The project uses a layered structure:
- Core libraries under `base`, `utils`, `cipher`, `2D`, `paths`, `support`, `meshmodel`, `cadmodel`, `pointcloud`, `preprocess`, `pipelinetypes`, `convert`.
- Public APIs under `LibHsBaSlicer` (C++) and `DllHsBaSlicer` (C ABI).
- Build orchestration via top-level `CMakeLists.txt`, `CMakePresets.json`, and vcpkg manifests.
- Documentation under `docs`, including platform and dependency notes.

```mermaid
graph TB
Root["Repository Root"] --> Lib["LibHsBaSlicer<br/>C++ slicing API"]
Root --> Dll["DllHsBaSlicer<br/>C ABI dynamic/static wrapper"]
Root --> Core["Core Modules<br/>base/utils/cipher/2D/paths/support/meshmodel/cadmodel/pointcloud/preprocess/pipelinetypes/convert"]
Root --> Docs["Documentation<br/>en/zh"]
Root --> Presets["CMakePresets.json"]
Root --> VCPKG["vcpkg.json / vcpkg-configuration.json"]
Root --> License["LICENSE.txt"]
```

## Core Components
Key components relevant to deployment and operation:
- `DllHsBaSlicer`: Exposes C ABI pipelines; built as SHARED on desktop, STATIC on iOS.
- `LibHsBaSlicer`: Full C++ slicing pipeline API.
- Copyleft kernel integration: CGAL and OpenCascade are conditionally linked based on the `copyleft` feature and platform availability.
- Dynamic loading: Runtime DLL loader is enabled on desktop and disabled on non-desktop platforms.
- Compression: bit7z is optional and disabled on non-desktop platforms.

```mermaid
classDiagram
class DllHsBaSlicer {
+ "C ABI pipeline functions"
+ "Dynamic/static build depending on platform"
}
class LibHsBaSlicer {
+ "Full slicing workflow API"
+ "Slice/Fill/Path/Support modules"
}
class CopyleftKernels {
+ "CGAL (GPL)"
+ "OpenCascade (LGPL)"
}
class RuntimeLoader {
+ "HSBA_USE_DLL_LOADER"
+ "Desktop enabled, non-desktop disabled"
}
class Compression {
+ "bit7z optional"
+ "Disabled on non-desktop"
}
DllHsBaSlicer --> LibHsBaSlicer : "uses"
DllHsBaSlicer --> CopyleftKernels : "conditionally links"
DllHsBaSlicer --> RuntimeLoader : "platform-gated"
DllHsBaSlicer --> Compression : "optional"
```

## Architecture Overview
At build time, CMake detects compiler capabilities, platform, and dependencies. At configure time, it decides whether to enable copyleft kernels, dynamic loading, compression, and which targets to install/export. At runtime, the application loads the appropriate pipeline interfaces through the C ABI or C++ API.

```mermaid
flowchart TD
Start(["Configure"]) --> Detect["Detect Platform<br/>Windows/Linux/macOS/Android/iOS"]
Detect --> Deps["Resolve Dependencies<br/>vcpkg.json + pkg-config"]
Deps --> Copyleft{"Copyleft Kernels Enabled?"}
Copyleft --> |Yes| LinkCopyleft["Link CGAL/OpenCascade<br/>License becomes GPL-3.0-or-later"]
Copyleft --> |No| MITBuild["MIT Build"]
LinkCopyleft --> Features["Enable USE_CGAL/USE_OCCT"]
MITBuild --> Features
Features --> Loader["Enable HSBA_USE_DLL_LOADER<br/>Desktop only"]
Loader --> Compress["Enable HSBA_USE_BIT7Z<br/>Desktop only"]
Compress --> Targets["Build Targets<br/>DllHsBaSlicer/LibHsBaSlicer/etc."]
Targets --> Install["Install & Export<br/>find_package(HsBaSlicer)"]
```

## Detailed Component Analysis

### Build System and Presets
- Top-level CMake requires C++20 features and enforces minimum compiler capabilities.
- Presets define Windows/Linux/macOS/Android/iOS configurations, including coverage builds.
- Coverage preset enables gcov instrumentation and thresholds for core vs other modules.

```mermaid
flowchart TD
PStart(["CMakePresets.json"]) --> Win["windows-base<br/>x64-debug/release"]
PStart --> Lin["linux-debug/release<br/>linux-coverage"]
PStart --> Mac["macos-debug/release"]
PStart --> And["android-release (arm64)"]
PStart --> Ios["ios-release (arm64)"]
Lin --> Cov["HSBA_COVERAGE=ON<br/>Thresholds: core 45%, other 25%"]
```

### Dependency Resolution with vcpkg
- `vcpkg.json` declares dependencies and the `copyleft` feature enabling CGAL, libigl[cgal], and OpenCascade.
- `vcpkg-configuration.json` pins the registry baseline and overlay locations.
- Desktop platforms get the full dependency set; Android/iOS exclude certain packages.

```mermaid
graph LR
VCFG["vcpkg-configuration.json"] --> VMAN["vcpkg.json"]
VMAN --> Deps["Dependencies<br/>Boost, Clipper2, Eigen3, OpenSSL,<br/>Protobuf, RapidJSON, tinyxml2, yaml-cpp,<br/>lua, miniz, bit7z, opencv, openvdb, sqlpp11, magic-enum"]
VMAN --> Feature["Feature: copyleft<br/>CGAL, libigl[cgal], OpenCascade"]
Deps --> Platforms["Platform Conditions<br/>windows/linux/osx/android/ios"]
```

### Licensing Model
- Conditional dual license: MIT unless copyleft kernels are linked, then GPL-3.0-or-later.
- Effective license is determined at configure time and exposed via version info.

```mermaid
flowchart TD
LStart(["Build Config"]) --> CheckCopyleft{"CGAL/OpenCascade Linked?"}
CheckCopyleft --> |Yes| GPL["GPL-3.0-or-later"]
CheckCopyleft --> |No| MIT["MIT"]
GPL --> VersionInfo["Version Info Reports 'GPL-3.0-or-later'"]
MIT --> VersionInfo
```

### Distribution Packaging Strategies
- Static linking: Use `BUILD_SHARED_LIBS=OFF` or triplets like `linux-static`; internal static libraries must be included in export sets.
- Dynamic loading: On desktop, `HSBA_USE_DLL_LOADER` is ON; on Android/iOS, it is OFF and `HSBA_NO_DLL_LOADER` is defined.
- Distribution packaging: Use `cmake --install` to produce an install tree; downstream projects use `find_package(HsBaSlicer CONFIG REQUIRED)` and link against `HsBaSlicer::DllHsBaSlicer` or `HsBaSlicer::LibHsBaSlicer`.

```mermaid
flowchart TD
DStart(["Distribution Strategy"]) --> Static["Static Linking<br/>BUILD_SHARED_LIBS=OFF"]
DStart --> Dynamic["Dynamic Loading<br/>Desktop: HSBA_USE_DLL_LOADER=ON"]
DStart --> Install["Install Tree<br/>cmake --install"]
Install --> Downstream["Downstream find_package(HsBaSlicer)"]
```

## Dependency Analysis
The following table summarizes key dependencies and their platform support as documented:

| Component | Windows | Linux | macOS | Android | iOS |
|-----------|---------|-------|-------|---------|-----|
| boost-log | ✓ | ✓ | ✓ | ✗ | ✗ |
| boost-locale | ✓ | ✓ | ✓ | ✗ | ✗ |
| boost-dll | ✓ | ✓ | ✓ | ✗ | ✗ |
| boost-nowide | ✓ | ✓ | ✓ | ✗ | ✗ |
| boost-date-time | ✓ | ✓ | ✓ | ✓ | ✓ |
| opencv | ✓ | ✓ | ✓ | ✓ | ✗ |
| opencascade | ✓ | ✓ | ✓ | ✗ | ✗ |
| sqlpp11 (MySQL/PG) | ✓ | ✓ | ✓ | ✗ | ✗ |
| openvdb | ✓ | ✓ | ✓ | ✗ | ✗ |

## Performance Considerations
- Debug builds disable boolean operations and warn about high memory usage due to CGAL/IGL.
- Coverage builds instrument all targets; CI caps parallelism to avoid OOM on heavy translation units.
- Memory pools and object pools reduce allocation overhead; tests demonstrate disabling CRT leak checks where third-party libraries manage memory differently.

Recommendations:
- Prefer Release builds for production slicing workloads.
- Avoid Debug builds when using CGAL boolean operations if memory is constrained.
- Use coverage builds only for analysis; they increase binary size and execution time.

## Troubleshooting Guide

### Common Build Issues

#### Compiler Requirements Failures
Symptoms:
- Errors indicating missing C++ concepts, ranges, source_location, or template-template matching.

Resolution:
- Ensure a C++20-capable compiler and update toolchain.
- Verify CMake version meets minimum requirements.

#### vcpkg Dependency Resolution Problems
Symptoms:
- Missing packages, failed installs, or platform-incompatible dependencies.

Resolution:
- Confirm vcpkg bootstrapped and updated.
- For Android/iOS, rely on reduced dependency sets; do not force excluded packages.
- Disable default features to avoid copyleft kernels if you need an MIT build.

#### Platform-Specific Build Failures
Symptoms:
- Android/iOS builds failing due to unsupported dependencies (e.g., OpenCV, OpenCascade, MySQL/PostgreSQL).

Resolution:
- Use provided presets for Android/iOS.
- Exclude complex libraries not suitable for mobile.

### Runtime Issues

#### Dynamic Loading Failures
Symptoms:
- Application cannot load plugin libraries on non-desktop platforms.

Resolution:
- On Android/iOS, dynamic loading is disabled by design; ensure plugins are statically linked or use supported mechanisms.

#### Performance Bottlenecks
Symptoms:
- Slow slicing times, high CPU/memory usage.

Resolution:
- Use Release builds.
- Avoid Debug mode with CGAL boolean operations.
- Profile with coverage builds and analyze hotspots.

#### Memory Leak Detection
Symptoms:
- False positives from third-party memory managers (e.g., OpenVDB).

Resolution:
- Tests disable CRT leak checks in debug builds for specific modules.
- Use platform-native tools (Valgrind, AddressSanitizer) alongside project-specific diagnostics.

### Deployment Scenarios

#### Static Linking
Use cases:
- Embedded/mobile environments where dynamic loading is restricted.
- Simplified distribution without runtime dependency management.

Steps:
- Set `BUILD_SHARED_LIBS=OFF` or use triplets like `linux-static`.
- Ensure all required internal static libraries are exported.

#### Dynamic Loading
Use cases:
- Desktop applications needing plugin extensibility.

Steps:
- Keep `HSBA_USE_DLL_LOADER=ON` on desktop.
- Ensure runtime libraries are discoverable by the host application.

#### Distribution Packaging
Use cases:
- Delivering installable packages for downstream consumers.

Steps:
- Run `cmake --install` to produce an install tree.
- Provide CMake config files so downstream can `find_package(HsBaSlicer)`.

### Diagnostic Tools and Techniques
- Coverage builds: Instrumented Debug builds with gcov/gcovr; CI gates coverage thresholds.
- Compile commands: Enable `CMAKE_EXPORT_COMPILE_COMMANDS` for IDE/tooling integration.
- Logging: Configure logging via `logcfg.ini` copied into the output directory during configure.

### Frequently Asked Questions

#### What platforms are supported?
- Desktop: Windows, Linux, macOS.
- Mobile: Android (NDK), iOS (Xcode).
- Game consoles: Supported via triplets; some features disabled.

#### How does licensing work?
- MIT if no copyleft kernels are linked.
- GPL-3.0-or-later if CGAL or OpenCascade are linked.
- Effective license is reported at runtime via version info.

#### What are performance expectations?
- Release builds recommended for production.
- Debug builds may disable boolean operations and warn about high memory usage.
- Coverage builds are for analysis, not production.

#### How do I migrate between versions?
- Use `find_package(HsBaSlicer CONFIG REQUIRED)` and link against namespaced targets (`HsBaSlicer::*`).
- Review installed headers and CMake config files after `cmake --install`.

### Known Limitations and Workarounds
- Dynamic loading disabled on non-desktop platforms; use static linking or supported plugin mechanisms.
- bit7z disabled on non-desktop platforms; rely on miniz or alternative compression if needed.
- Boolean operations disabled in Debug builds; use Release for geometry-heavy workflows.

### Future Roadmap Items
- Expand game console support with tailored logger and feature toggles.
- Improve mobile compression options beyond miniz/bit7z constraints.
- Enhance coverage baselines as tests evolve.

[No sources needed since this section provides general guidance]

## Conclusion
This guide consolidates common build and runtime issues for HsBaSlicer, clarifies dependency and licensing behavior, and outlines deployment strategies. Use the provided presets and CMake options to tailor builds for your target platform, and consult the dependency matrix and licensing notes to plan your distribution model.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Windows Symbol Deployment Helper
A helper script copies PDB symbols next to executables when building on Windows.

Usage:
- `-DTARGET_BIN=<exe_path>`
- `-DPDB_FILES=<pdb1;pdb2;...>`