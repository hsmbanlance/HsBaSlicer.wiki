# Mesh Processing (meshmodel/, preprocess/)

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
This document explains the mesh processing subsystem that combines `meshmodel/` and `preprocess/`. It covers the 3D model abstraction, four concrete model representations, file loading, validation and repair, boolean operations, geometric analysis tools, slicing integration, trade-offs between representations, performance considerations for large meshes, and error handling strategies for corrupted or invalid input data.

The system is built around a single interface: `IModel`. Concrete implementations provide different capabilities:

- `IglModel`: lightweight triangle mesh backed by Eigen and libigl; fast I/O, transforms, normals, primitives, and CGAL-backed boolean fallbacks.
- `CgalModel`: CGAL polyhedron with exact-predicates kernel, Nef-based boolean operations, surface geodesic/helix/spiral tools, and robust primitive/extrusion construction.
- `FullTopoModel`: topology-reconstructed mesh dedicated to slicing; exposes vertex/edge/face relationships, Euler characteristic, safe/unsafe/fast slicing, and Lua scripting hooks.
- `OcctModel`: OpenCASCADE BRep CAD model supporting STEP/IGES/VRML/BRep, tessellation, volume, boolean operations, thick-solid shell creation, and extrusion from polygons.
- `ModelLoader`: unified loader that dispatches to format-specific kernels, manages a named model pool, and provides optional advanced operations such as boolean operations, thick solids, and point-cloud reconstruction when enabled at build time.

## Project Structure
The relevant source tree is organized by capability rather than by layer:

```mermaid
graph TB
base["base/IModel.hpp<br/>Interface + ModelFormat"] --> igl["meshmodel/IglModel.*<br/>libigl mesh"]
base --> cgal["meshmodel/CgalModel.*<br/>CGAL polyhedron"]
base --> occt["cadmodel/OcctModel.*<br/>OpenCASCADE BRep"]
igl --> fulltopo["meshmodel/FullTopoModel.*<br/>Slicing topology"]
cgal --> fulltopo
occt --> fulltopo
preprocess["preprocess/ModelLoader.*<br/>Loader + Pool + Advanced Ops"] --> igl
preprocess --> occt
preprocess --> cgal
```

## Core Components
The core components are the abstract model interface and its concrete implementations plus the loader.

| Component | Role | Key Capabilities | Typical Use Case |
|---|---|---|---|
| `IModel` | Abstract 3D model interface | Load/Save, transforms, bounding box, volume, triangle mesh extraction | Common API for all model types |
| `IglModel` | Triangle mesh model | STL/OBJ/PLY/OFF I/O, affine transforms, normals, primitives, boolean via CGAL fallback | Fast mesh editing, visualization, slicing input |
| `CgalModel` | CGAL polyhedral model | Exact predicates, Nef booleans, geodesic path/distance, projection, spiral/helix, robust extrusion | High-quality geometry, boolean-heavy workflows |
| `FullTopoModel` | Topology-reconstructed slicing model | Vertex/edge/face adjacency, Euler check, safe/unsafe/fast slice, Lua slice scripts | Slicing pipeline, contour extraction |
| `OcctModel` | OpenCASCADE CAD model | STEP/IGES/VRML/BRep I/O, tessellation, volume, boolean, thick solid, extrude | CAD import/export, precise solids |
| `ModelLoader` | Unified loader and pool | Format dispatch, named pool, optional boolean/thick-solid/point-cloud ops | Pipeline entry point for models |

## Architecture Overview
The architecture separates concerns into three layers:

1. **Interface Layer**: `IModel` defines the contract for loading, saving, transforming, querying, and extracting triangle meshes.
2. **Representation Layer**: `IglModel`, `CgalModel`, `OcctModel`, and `FullTopoModel` implement specific data structures and algorithms.
3. **Pipeline Integration Layer**: `ModelLoader` selects the correct representation based on file extension, stores models in a named pool, and exposes higher-level operations.

```mermaid
classDiagram
class IModel {
+Load(fileName) bool
+Save(fileName, format) bool
+Translate(translation) void
+Rotate(rotation) void
+Scale(scale) void
+Transform(transform) void
+BoundingBox(min, max) void
+Volume() float
+TriangleMesh() pair
}
class IglModel {
+ComputeNormals() void
+ComputeVertexNormals() MatrixXf
+ComputeFaceNormals() MatrixXf
+CreateBox(size) IglModel
+CreateSphere(radius, subdivisions) IglModel
+CreateCylinder(radius, height, segments) IglModel
+CreateCone(radius, height, segments) IglModel
+CreateTorus(majorRadius, minorRadius, majorSegments, minorSegments) IglModel
+CreatePrime(poly, direction) IglModel
+CreatePrime(paths, direction) IglModel
}
class CgalModel {
+GeodesicPath(source, target) vector
+GeodesicDistance(source) vector
+ProjectPointOnSurface(point) Vector3f
+SurfaceSpiral(axisOrigin, axisDirection, turns, samplesPerTurn, startRadius, endRadius) vector
+SurfaceHelix(axisOrigin, axisDirection, turns, pitch, radius, samplesPerTurn) vector
+CreateBox(size) CgalModel
+CreateSphere(radius, subdivisions) CgalModel
+CreateCylinder(radius, height, segments) CgalModel
+CreateCone(radius, height, segments) CgalModel
+CreateTorus(majorRadius, minorRadius, majorSegments, minorSegments) CgalModel
+CreatePrime(poly, direction) CgalModel
+CreatePrime(paths, direction) CgalModel
}
class FullTopoModel {
+CheckTopo() bool
+EulerCharacteristic() int
+Slice(height, tolerance) Polygons
+UnSafeSlice(height, tolerance) UnSafePolygons
+SliceFast(height) Polygons
+SliceLua(script, height, ext_regs) Polygons
+SliceLua(script, funcName, height, ext_regs) Polygons
+SliceLua(script_file, funcName, height, ext_regs) Polygons
+UnSafeSliceLua(script, height, ext_regs) UnSafePolygons
}
class OcctModel {
+AddShape(model) void
+UnionAll() bool
+CreateBox(size) OcctModel
+CreateSphere(radius, subdivisions) OcctModel
+CreateCylinder(radius, height, segments) OcctModel
+CreateCone(radius, height, segments) OcctModel
+CreateTorus(majorRadius, minorRadius, majorSegments, minorSegments) OcctModel
+CreatePrime(poly, direction) OcctModel
+CreatePrime(paths, direction) OcctModel
}
class ModelLoader {
+LoadModel(name, filePath) shared_ptr<IModel>
+GetModel(name) shared_ptr<IModel>
+InsertModel(name, model) shared_ptr<IModel>
+RemoveModel(name) void
+ContainsModel(name) bool
+ModelCount() size_t
+GetModelNames() vector<string>
+Cleanup() size_t
+BooleanUnion(leftName, rightName, resultName) shared_ptr<IModel>
+BooleanIntersection(leftName, rightName, resultName) shared_ptr<IModel>
+BooleanDifference(leftName, rightName, resultName) shared_ptr<IModel>
+BooleanXor(leftName, rightName, resultName) shared_ptr<IModel>
+ThickSolidModel(sourceName, resultName, thickness) shared_ptr<IModel>
}
IglModel ..|> IModel
CgalModel ..|> IModel
OcctModel ..|> IModel
ModelLoader --> IModel : "manages"
```

## Detailed Component Analysis

### Model Abstraction Hierarchy
`IModel` is the only required contract. Implementations must support:

- File I/O through `Load` and `Save`.
- Transformations through `Translate`, `Rotate`, `Scale`, and multiple `Transform` overloads.
- Geometry queries through `BoundingBox` and `Volume`.
- Mesh export through `TriangleMesh`.

`ModelFormat` enumerates supported formats across mesh, BRep, and point cloud categories. The loader uses this enumeration to route files to the appropriate backend.

```mermaid
flowchart TD
Start(["Call IModel.Load"]) --> CheckNull["Check filename validity"]
CheckNull --> Backend{"Backend implementation"}
Backend --> |IglModel| ReadMesh["Read triangle mesh"]
Backend --> |CgalModel| ReadPolyhedron["Read polygon mesh"]
Backend --> |OcctModel| ReadBRep["Read STEP/IGES/VRML/BRep"]
ReadMesh --> Validate["Validate vertices/faces"]
ReadPolyhedron --> Triangulate["Triangulate faces if needed"]
ReadBRep --> Tessellate["Tessellate faces"]
Validate --> End(["Return success/failure"])
Triangulate --> End
Tessellate --> End
```

### IglModel: Interactive Triangle Mesh
`IglModel` stores vertices, faces, and optional normals as Eigen matrices. It supports:

- Loading and saving STL, OBJ, PLY, OFF.
- Affine transformations applied row-wise to vertex matrices.
- Face and vertex normal computation.
- Primitive factories for box, sphere, cylinder, cone, and torus.
- Extrusion from closed polygons using Clipper2 triangulation.
- Boolean operations via libigl CGAL helpers with a fallback to `CgalModel` Nef polyhedra when float precision causes failures.

Key behaviors:

- `Load` converts UTF-8 filenames to local encoding before calling libigl.
- `Save` throws `NotSupportedError` for unsupported formats.
- `Volume` computes signed volume per triangle and returns absolute sum.
- Boolean functions validate inputs and return empty meshes on failure instead of throwing.

```mermaid
sequenceDiagram
participant App as "Application"
participant Loader as "ModelLoader"
participant Igl as "IglModel"
participant CGAL as "CGAL Fallback"
App->>Loader : LoadModel("name", "file.stl")
Loader->>Igl : Load(filePath)
Igl-->>Loader : true/false
Loader-->>App : shared_ptr<IModel>
App->>Loader : BooleanUnion("left", "right", "result")
Loader->>Igl : ToIglModel(left)
Loader->>Igl : ToIglModel(right)
Loader->>Igl : Union(left_igl, right_igl)
alt libigl boolean succeeds
Igl-->>Loader : IglModel
else libigl boolean fails
Igl->>CGAL : Nef boolean via CgalModel
CGAL-->>Igl : Result mesh
end
Loader-->>App : shared_ptr<IModel>
```

### CgalModel: Computational Geometry Operations
`CgalModel` wraps a CGAL `Polyhedron_3` with an exact-predicates kernel. It provides:

- Robust loading and saving of mesh formats.
- Consistent face triangulation after load.
- Affine transformations through CGAL’s transformation utilities.
- Volume calculation via CGAL.
- Conversion to libigl-style triangle mesh.
- Nef-based boolean operations: union, intersection, difference, XOR.
- Primitives and extrusions with explicit winding and orientation fixes.
- Surface geodesic path and distance computation.
- Point projection onto the mesh surface.
- Spiral and helix generation around an axis.

Important details:

- Construction from vertex/face arrays attempts direct conversion, then repairs via CGAL polygon soup orientation and mesh building.
- `CreatePrime` triangulates base polygons, builds top/bottom caps and side quads, and ensures positive volume by checking and reversing face orientation when necessary.
- Boolean operations convert both operands to Nef polyhedra, perform set operations, and convert back to polyhedra.

```mermaid
flowchart TD
Start(["CgalModel::CreatePrime(paths, direction)"]) --> ValidatePaths["Validate paths not empty"]
ValidatePaths --> NormalizeWinding["Normalize outer CCW / hole CW"]
NormalizeWinding --> TriangulateBase["Clipper2 triangulate base polygons"]
TriangulateBase --> BuildVertices["Build bottom and top vertices"]
BuildVertices --> BuildFaces["Build bottom cap, top cap, side faces"]
BuildFaces --> ConvertToCgal["Convert to CgalModel via IglModel"]
ConvertToCgal --> ForceTriangulate["Force triangulation"]
ForceTriangulate --> CheckVolume["Check signed volume"]
CheckVolume --> |Negative| ReverseOrientation["Reverse face orientations"]
CheckVolume --> |Positive| ReturnModel["Return CgalModel"]
ReverseOrientation --> ReturnModel
```

### FullTopoModel: Topological Data Structures for Slicing
`FullTopoModel` reconstructs full topology from a mesh and is designed for slicing. It exposes:

- Vertex, edge, and face structures with adjacency lists.
- Topology completeness check.
- Euler characteristic calculation.
- Safe slicing returning only closed contours.
- Unsafe slicing including open contours.
- Fast slicing that assumes topological completeness.
- Lua-based slicing where scripts receive V, E, F, and height.

Construction:

- From `IModel`: extracts triangle mesh, builds vertex list, triangle list, and rebuilds edges and faces.
- From raw vertex/triangle vectors: directly builds topology.
- Optional normal computation uses libigl face normals.

Slicing algorithm overview:

1. Compute intersections of each triangle edge with the slicing plane.
2. Build raw adjacency of intersection points.
3. Merge nearby points using grid hashing and union-find.
4. Traverse adjacency to extract closed loops.
5. Return either safe closed polygons or unsafe polylines.

```mermaid
flowchart TD
Start(["FullTopoModel::Slice(height, tolerance)"]) --> IntersectEdges["Intersect triangle edges with plane"]
IntersectEdges --> BuildRawAdj["Build raw adjacency of integerized keys"]
BuildRawAdj --> GridHash["Grid hash near points"]
GridHash --> UnionFind["Union-Find merge nearby keys"]
UnionFind --> BuildAdj["Build merged adjacency"]
BuildAdj --> Traverse["Traverse adjacency to extract loops"]
Traverse --> FilterClosed["Filter closed polygons"]
FilterClosed --> ReturnPolygons["Return Polygons"]
```

### OcctModel: CAD Kernel Integration via OpenCascade
`OcctModel` wraps an OpenCASCADE `TopoDS_Shape` and implements `IModel`. It supports:

- Reading STEP, IGES, VRML, BRep.
- Writing STEP, IGES, VRML, BRep.
- Adding shapes into a compound.
- Affine transformations via OCCT transforms.
- Bounding box iteration over vertices.
- Tessellation to triangle mesh.
- Volume via GProp.
- Boolean union, intersection, difference, XOR.
- Thick-solid shell creation.
- Primitives and extrusion from polygons.

Important behaviors:

- `Load` routes to format-specific readers and throws `IOError` on read failures.
- `Save` delegates mesh formats to `IglModel` after tessellation.
- `TriangleMesh` iterates faces, applies triangulation location transforms, and adjusts orientation for reversed faces.
- Boolean operations use OCCT boolean APIs.
- `ThickSolid` supports simple thickness and opening-face exclusion.

```mermaid
sequenceDiagram
participant App as "Application"
participant Occt as "OcctModel"
participant Reader as "OCCT Reader"
participant Writer as "OCCT Writer"
App->>Occt : Load("file.step")
Occt->>Reader : STEPControl_Reader.ReadFile
Reader-->>Occt : TransferRoot + Shapes
Occt-->>App : true/false
App->>Occt : Save("output.obj", OBJ)
Occt->>Occt : TriangleMesh()
Occt->>Writer : IglModel.Save(OBJ)
Writer-->>Occt : success
Occt-->>App : success
```

### ModelLoader: File Format Support and Pipeline Entry Point
`ModelLoader` is the central entry point for loading models into the pipeline. It:

- Validates unique names.
- Determines format from file extension.
- Loads mesh formats into `IglModel`.
- Loads BRep formats into `OcctModel` when OCCT is available.
- Loads point cloud formats into `OpenVdbModel` when OpenVDB is available.
- Stores models in a named object pool.
- Provides advanced operations guarded by compile-time macros.

Advanced operations:

- Boolean operations prefer OCCT booleans when both operands are `OcctModel`; otherwise they fall back to `IglModel` booleans requiring CGAL.
- Thick-solid operations require `OcctModel`.
- Point cloud operations require `OpenVdbModel`.

```mermaid
flowchart TD
Start(["ModelLoader::LoadModel(name, filePath)"]) --> CheckPool["Check name uniqueness"]
CheckPool --> DetectFormat["Detect format from extension"]
DetectFormat --> IsPointCloud{"Point cloud?"}
IsPointCloud --> |Yes| LoadVDB["Load OpenVdbModel"]
IsPointCloud --> |No| IsMesh{"Mesh?"}
IsMesh --> |Yes| LoadIGL["Load IglModel"]
IsMesh --> |No| IsBrep{"BRep?"}
IsBrep --> |Yes| LoadOCCT["Load OcctModel"]
IsBrep --> |No| Error["Throw InvalidArgumentError"]
LoadVDB --> InsertPool["Insert into NamedObjectPool"]
LoadIGL --> InsertPool
LoadOCCT --> InsertPool
InsertPool --> Return["Return shared_ptr<IModel>"]
```

## Dependency Analysis
The dependencies form a layered structure:

- `IModel` has no internal dependencies beyond Eigen and standard library.
- `IglModel` depends on libigl and optionally CGAL for boolean fallbacks.
- `CgalModel` depends on CGAL and libigl for mesh conversion.
- `FullTopoModel` depends on Eigen, libigl for normals, and Lua for scripting.
- `OcctModel` depends on OpenCASCADE and can delegate mesh saving to `IglModel`.
- `ModelLoader` depends on format detection, model implementations, and optional CGAL/OpenVDB/OCCT features.

```mermaid
graph LR
IModel --> Eigen["Eigen"]
IglModel --> libigl["libigl"]
IglModel --> CGAL["CGAL (optional)"]
CgalModel --> CGAL
CgalModel --> libigl
FullTopoModel --> libigl
FullTopoModel --> Lua["Lua"]
OcctModel --> OCCT["OpenCASCADE"]
OcctModel --> IglModel
ModelLoader --> IModel
ModelLoader --> IglModel
ModelLoader --> OcctModel
ModelLoader --> CGAL
ModelLoader --> OpenVDB["OpenVDB (optional)"]
```

## Performance Considerations
- **Large triangle meshes**: `IglModel` stores data in Eigen matrices; transformations are vectorized but may allocate temporary matrices. Prefer move constructors when constructing from temporary vertex/face arrays.
- **Boolean operations**: libigl boolean operations on float meshes can fail silently due to winding-number inconsistencies; the code promotes to double and falls back to CGAL Nef polyhedra. For large meshes, expect significant CPU and memory usage.
- **CGAL operations**: Nef-based booleans and surface geodesic computations are robust but expensive. Avoid chaining many boolean operations without intermediate simplification.
- **Topology reconstruction**: `FullTopoModel` rebuilds vertex/edge/face adjacency; this is O(F) during construction and beneficial for repeated slicing because topology is precomputed.
- **Slicing**: Safe and unsafe slicing build adjacency maps and use union-find; complexity grows with the number of intersected edges. Tolerance controls point merging and affects robustness versus precision.
- **CAD tessellation**: `OcctModel::TriangleMesh` iterates faces and triangulations; tessellation quality and density affect downstream mesh algorithms.
- **Named model pool**: `ModelLoader` uses a fixed-capacity pool controlled by `HSBA_MODEL_POOL_SIZE`. When CGAL is available, capacity defaults to 10; otherwise it is smaller. Excess models should be removed explicitly.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and their likely causes:

| Symptom | Likely Cause | Resolution |
|---|---|---|
| `Load` returns false | Unsupported format, corrupted file, or missing backend | Verify extension, check file integrity, ensure required feature flags are enabled |
| `Save` throws `NotSupportedError` | Format not supported by the backend | Use a supported `ModelFormat` or convert through another model type |
| Boolean operation returns empty mesh | Float precision issues or inconsistent winding | Prefer `OcctModel` for CAD inputs; rely on CGAL fallback; simplify meshes before boolean |
| `CreatePrime` throws runtime error | Invalid polygon, failed triangulation, or unexpected triangulation output | Ensure closed polygon with at least three points; verify winding and coordinates |
| `FullTopoModel::CheckTopo` fails | Incomplete or inconsistent topology | Rebuild from clean mesh; inspect original mesh for duplicate or missing indices |
| Slicing produces open contours | Non-manifold geometry or degenerate triangles | Use `UnSafeSlice` to inspect; repair mesh or increase tolerance carefully |
| Point cloud to mesh fails | Reconstruction parameters too aggressive or sparse data | Adjust voxel size and particle radius; filter outliers first |
| Model pool insertion fails | Duplicate name or pool full | Use unique names; call `Cleanup` or remove unused models |

## Conclusion
The mesh processing module provides a flexible, layered system for 3D model handling:

- Use `IglModel` for fast mesh I/O, basic geometry, and moderate boolean operations.
- Use `CgalModel` for robust computational geometry, surface analysis, and high-quality boolean results.
- Use `FullTopoModel` when slicing requires stable topology and efficient repeated contour extraction.
- Use `OcctModel` for CAD workflows, precise solids, and thick-solid shell operations.
- Use `ModelLoader` as the pipeline entry point to select the correct backend, manage models, and invoke advanced operations conditionally.

For large meshes, prioritize representation choice, avoid unnecessary conversions, and tune tolerances and reconstruction parameters carefully. For corrupted or invalid inputs, rely on the explicit error types and validation logic provided by each backend.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Concrete Usage Examples

#### Loading Different File Formats
- Load a mesh file into `IglModel`:
  - Call `ModelLoader::LoadModel("my_mesh", "model.stl")`.
  - If the file is OBJ, PLY, or OFF, the same call works.
- Load a CAD file into `OcctModel`:
  - Call `ModelLoader::LoadModel("my_cad", "part.step")`.
  - Supported BRep formats include STEP, IGES, VRML, and BREP.
- Load a point cloud into `OpenVdbModel`:
  - Call `ModelLoader::LoadModel("cloud", "data.xyz")` when OpenVDB is enabled.

#### Performing Mesh Operations
- Boolean union of two meshes:
  - Call `ModelLoader::BooleanUnion("left", "right", "union_result")`.
  - If both models are `OcctModel`, OCCT boolean is used; otherwise, `IglModel` boolean with CGAL fallback is used.
- Create a prism from a polygon:
  - Call `IglModel::CreatePrime(polygon, direction)` or `CgalModel::CreatePrime(polygon, direction)`.
  - For multi-contour polygons with holes, use the `PolygonsD` overload.

#### Integrating with the Slicing Pipeline
- Convert any `IModel` to `FullTopoModel`:
  - Construct `FullTopoModel` from an `IModel` or from extracted vertex/triangle data.
- Slice at a given height:
  - Call `FullTopoModel::Slice(height)` for closed contours.
  - Call `FullTopoModel::UnSafeSlice(height)` to include open contours.
  - Call `FullTopoModel::SliceFast(height)` when topology is known to be complete.
- Run custom Lua slicing logic:
  - Call `FullTopoModel::SliceLua(script, height)` or provide a function name and script file.