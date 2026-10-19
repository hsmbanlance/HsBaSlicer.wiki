# Core Utilities API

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
This document describes the Core Utilities API surface that applications use to:
- Check library version information at runtime.
- Understand and configure cross-platform export macros for both the shared DLL and the static C++ library.
- Configure build-time version metadata generation.
- Access foundational utilities such as string helpers, template helpers, and memory pools.

It focuses on practical integration guidance: how to initialize the library, how to query versions safely across platforms, and how to handle platform-specific considerations when integrating HsBaSlicer into different environments.

## Project Structure
The core utilities relevant to this document span three layers:
- Version metadata generation (build time).
- Library version query APIs (runtime).
- Export/import macros and foundational utilities.

```mermaid
graph TB
subgraph "Build Time"
VCM["version/CMakeLists.txt"]
VPS["version/Generator_Version.ps1"]
VCPP["generated version.cpp"]
end
subgraph "Version Metadata"
VHDR["version/version.hpp"]
end
subgraph "Library Layer"
LVIH["LibHsBaSlicer/version_info.hpp"]
LVICPP["LibHsBaSlicer/version_info.cpp"]
LEXP["LibHsBaSlicer/export.h"]
end
subgraph "DLL Layer"
DVIH["DllHsBaSlicer/version_info.h"]
DVICPP["DllHsBaSlicer/version_info.cpp"]
DEXP["DllHsBaSlicer/dllexport.h"]
end
subgraph "Foundational Utilities"
STR["base/string_helper.hpp"]
TMP["base/template_helper.hpp"]
MEM["base/memory_pool.hpp"]
end
VCM --> VPS --> VCPP
VCPP --> VHDR
VHDR --> LVICPP
LVICPP --> LVIH
LVICPP --> LEXP
DVICPP --> DVIH
DVICPP --> LVICPP
DVIH --> DEXP
STR -. used by serialization .-> LVICPP
TMP -. used by version structs .-> VHDR
MEM -. optional allocator usage .-> TMP
```

## Core Components
This section summarizes the key APIs and macros you will interact with.

- Version metadata model
  - Provides a structured view of product name, license, version, build type, build platform, configure timestamp, vcpkg triplet, and third-party libraries.
  - Implemented via a generated source file produced during configuration.

- Library version query API (C++)
  - Returns pretty-printed JSON or XML strings containing version information.
  - Uses the version metadata model and utility serializers.

- C ABI version query API (DLL)
  - Exposes C functions to get JSON/XML version strings and free them.
  - Bridges to the C++ library implementation and handles memory ownership.

- Export/import macros
  - HSBA_SLICER_LIB_API for the static C++ library.
  - HSBA_SLICER_API for the shared DLL C ABI.

- Foundational utilities
  - String helpers: case conversion, trimming, splitting, regex split.
  - Template helpers: fixed-size compile-time strings, enum utilities, named pointers, async invoke helpers.
  - Memory pools: custom allocators for performance-critical containers.

How to check library versions
- From C++ applications linking against LibHsBaSlicer: call the JSON/XML getters and parse the returned strings.
- From external languages or C consumers: call the C ABI functions and free the returned buffers.

How to configure library builds
- Ensure PowerShell is available so the generator script can produce version metadata.
- Set vcpkg target triplet to control platform detection and dependency enumeration.
- Optionally enable copyleft feature to include GPL/LGPL dependencies in the generated inventory.

Cross-platform compatibility
- Use HSBA_SLICER_LIB_API when building or consuming the static library.
- Use HSBA_SLICER_API when building or consuming the shared DLL.
- Non-Windows platforms do not require symbol decoration.

Initialization
- Call the provided initialization function before running pipelines or using other features.

## Architecture Overview
The version system spans build time and runtime:

- Build time
  - CMake invokes a PowerShell generator to create version.cpp with build metadata and third-party library inventory.
  - The generated code implements GetVersionInfo() returning a VersionInfo struct.

- Runtime
  - LibHsBaSlicer exposes GetVersionJson()/GetVersionXml() using the version metadata and serializers.
  - DllHsBaSlicer exposes C ABI functions that wrap the C++ API and manage memory.

```mermaid
sequenceDiagram
participant App as "Application"
participant DLL as "DllHsBaSlicer"
participant LIB as "LibHsBaSlicer"
participant VER as "Version Metadata"
App->>DLL : "HsBaGetVersionJson()"
DLL->>LIB : "GetVersionJson()"
LIB->>VER : "GetVersionInfo()"
VER-->>LIB : "VersionInfo"
LIB-->>DLL : "JSON string"
DLL-->>App : "char* (must be freed)"
App->>DLL : "HsBaFreeVersionString(ptr)"
```

## Detailed Component Analysis

### Version Information System
The version system provides a single source of truth for build-time metadata and runtime queries.

Key elements
- VersionInfo struct: product name, license, version, build type, build platform, configure time, vcpkg triplet, and third-party libraries.
- GetVersionInfo(): returns VersionInfo populated from build-time data.
- Generator script: parses vcpkg.json, determines platform from triplet, enumerates dependencies, and writes version.cpp.

```mermaid
classDiagram
class ThirdLibraries {
+name : string_view
+license : string_view
+mainPage : string_view
}
class VersionInfo {
+librariesName : string_view
+license : string_view
+version : string_view
+buildType : string_view
+buildPlatform : string_view
+configureTime : string_view
+vcpkgTargetTriplet : string_view
+thirdLibraries : InplaceVector<ThirdLibraries,100>
}
class VersionAPI {
+GetVersionInfo() VersionInfo
}
VersionInfo --> ThirdLibraries : "contains"
VersionAPI --> VersionInfo : "returns"
```

Build-time generation flow
- CMake configures the generator with build type, vcpkg triplet, and copyleft flag.
- PowerShell script determines target platform, reads vcpkg.json, computes project license based on presence of copyleft dependencies, and emits version.cpp.

```mermaid
flowchart TD
Start(["CMake configure"]) --> ReadCfg["Read CMake variables<br/>Build Type, Triplet, Copyleft"]
ReadCfg --> FindPS["Find PowerShell executable"]
FindPS --> RunGen["Run Generator_Version.ps1"]
RunGen --> ParseVCPKG["Parse vcpkg.json"]
ParseVCPKG --> DetectPlatform["Detect target platform from triplet"]
DetectPlatform --> EnumDeps["Enumerate dependencies and licenses"]
EnumDeps --> DecideLicense["Decide project license (MIT/GPL)"]
DecideLicense --> EmitCpp["Emit version.cpp with GetVersionInfo()"]
EmitCpp --> End(["Build continues"])
```

Runtime query flow
- Application calls C ABI function to obtain JSON/XML.
- DLL layer duplicates the string and returns it; caller must free it.
- Lib layer serializes VersionInfo to JSON/XML.

```mermaid
sequenceDiagram
participant App as "Application"
participant DLL as "DllHsBaSlicer : : version_info"
participant LIB as "LibHsBaSlicer : : version_info"
participant SER as "Serializers"
participant VER as "Version : : GetVersionInfo"
App->>DLL : "HsBaGetVersionJson()"
DLL->>LIB : "GetVersionJson()"
LIB->>SER : "write_pretty_json(info)"
SER-->>LIB : "JSON string"
LIB-->>DLL : "std : : string"
DLL-->>App : "char*"
App->>DLL : "HsBaFreeVersionString(char*)"
```

Practical usage notes
- Always free strings returned by HsBaGetVersionJson/HsBaGetVersionXml using HsBaFreeVersionString.
- Prefer JSON for machine parsing and XML for human-readable diagnostics.
- Inspect VersionInfo fields to determine build type, platform, and third-party dependencies.

### Library Export Macros
Two macro families are used depending on whether you are building/consuming the static library or the shared DLL.

- HSBA_SLICER_LIB_API
  - Defined in LibHsBaSlicer/export.h.
  - On Windows: dllexport when building the library (HSBA_SLICER_EXPORTS), dllimport when consuming.
  - On non-Windows: empty macro.

- HSBA_SLICER_API
  - Defined in DllHsBaSlicer/dllexport.h.
  - On Windows: dllexport when building the DLL (HSBA_SLICER_EXPORTS), dllimport when consuming.
  - On non-Windows: empty macro.

Integration checklist
- When building LibHsBaSlicer, ensure HSBA_SLICER_EXPORTS is defined if needed by your build system.
- When building DllHsBaSlicer, ensure HSBA_SLICER_EXPORTS is defined.
- Consumers should include the appropriate header and link against the correct target.

```mermaid
flowchart TD
A["Compile target"] --> B{"Windows?"}
B --> |Yes| C{"HSBA_SLICER_EXPORTS defined?"}
C --> |Yes| D["Use dllexport"]
C --> |No| E["Use dllimport"]
B --> |No| F["No decoration (empty macro)"]
```

### Foundational Utilities
These utilities support common tasks across the codebase and are useful when integrating HsBaSlicer.

- String helpers (base/string_helper.hpp)
  - to_lower/to_upper with locale support.
  - trim/trim_left/trim_right.
  - split by delimiter or regular expression.

- Template helpers (base/template_helper.hpp)
  - TemplateString: fixed-size compile-time string with conversions and formatting.
  - Enum utilities: EnumName, EnumFromName, validation helpers.
  - NamedRawPtr/NamedPtr: typed pointers with compile-time names.
  - AsyncInvoke and lambda helpers.

- Memory pools (base/memory_pool.hpp)
  - MemoryPool<T, PoolSize>: instance-scoped pool with thread-safe allocation/deallocation.
  - StaticMemoryPool<T, PoolSize>: global pool with static storage.

Usage tips
- Use string helpers for robust input normalization and parsing.
- Prefer TemplateString for compile-time identifiers and safe conversions.
- Use memory pools for high-frequency allocations in hot paths.

## Dependency Analysis
The following diagram shows how the components depend on each other.

```mermaid
graph LR
GEN["Generator_Version.ps1"] --> META["version.cpp (generated)"]
META --> MODEL["version/version.hpp"]
MODEL --> LIBAPI["LibHsBaSlicer/version_info.*"]
LIBAPI --> SER["utils/struct_json.hpp / struct_xml.hpp"]
DLLAPI["DllHsBaSlicer/version_info.*"] --> LIBAPI
DLLAPI --> MACRO_D["DllHsBaSlicer/dllexport.h"]
LIBAPI --> MACRO_L["LibHsBaSlicer/export.h"]
```

Coupling and cohesion
- The version metadata module is cohesive and isolated; it only depends on base utilities and generated code.
- The DLL layer has minimal coupling, delegating serialization to the library layer.
- Export macros are independent and reused across modules.

Potential circular dependencies
- None observed between version, DLL, and library layers.

External dependencies
- vcpkg.json drives third-party dependency enumeration.
- PowerShell is required at configure time.

## Performance Considerations
- Version queries return small JSON/XML strings; overhead is negligible compared to pipeline execution.
- Avoid frequent repeated queries in tight loops; cache results where appropriate.
- For heavy workloads, prefer precomputed constants or application-level caching of VersionInfo fields.
- Memory pools can reduce allocation pressure in hot paths; use StaticMemoryPool for global state and MemoryPool for scoped resources.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions

- Missing PowerShell during configuration
  - Symptom: CMake fails to generate version.cpp.
  - Resolution: Install PowerShell (pwsh or powershell) and rerun configuration.

- Incorrect platform or triplet
  - Symptom: buildPlatform or vcpkgTargetTriplet is unexpected.
  - Resolution: Verify vcpkg target triplet and ensure Generator_Version.ps1 detects the intended platform.

- Uninitialized exported symbols on Windows
  - Symptom: Link errors or missing symbols.
  - Resolution: Ensure HSBA_SLICER_EXPORTS is defined when building the corresponding target and that the correct export header is included.

- Memory leaks from version strings
  - Symptom: Leaked char* from HsBaGetVersionJson/HsBaGetVersionXml.
  - Resolution: Always call HsBaFreeVersionString after use.

- Initialization order
  - Symptom: Unexpected behavior when calling pipeline functions before setup.
  - Resolution: Call the provided initialization function before invoking any pipeline or logging functionality.

## Conclusion
The Core Utilities API provides a clean separation between build-time version metadata generation and runtime version querying. It offers portable export macros for both static and shared libraries and includes foundational utilities for string manipulation, templated helpers, and memory management. By following the initialization and version-checking patterns described here, integrators can reliably embed HsBaSlicer across platforms while maintaining clear build-time configuration and safe runtime behavior.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Quick Reference: Version Query Functions

- C++ API (LibHsBaSlicer)
  - GetVersionJson(): returns UTF-8 JSON string.
  - GetVersionXml(): returns UTF-8 XML string.

- C ABI (DllHsBaSlicer)
  - HsBaGetVersionJson(): returns dynamically allocated UTF-8 JSON string.
  - HsBaGetVersionXml(): returns dynamically allocated UTF-8 XML string.
  - HsBaFreeVersionString(): frees a string obtained from the above functions.

- Version metadata model
  - VersionInfo: product name, license, version, build type, build platform, configure time, vcpkg triplet, third-party libraries.