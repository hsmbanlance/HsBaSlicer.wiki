# Serialization Utilities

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
This document explains the serialization utilities provided by the project, focusing on:
- Generic JSON, XML, and YAML serializers for aggregate and reflectable types
- Static reflection integration to enable zero-boilerplate serialization
- Protocol Buffers definitions and conversion helpers between Eigen and protobuf messages
- Encoding conversion utilities used across serialization paths

The goal is to help developers understand how to serialize/deserialize C++ structures efficiently and safely, and how these components fit into the broader system architecture.

## Project Structure
Serialization-related code spans several directories:
- utils: generic struct serializers (JSON/XML/YAML), concepts, and helper headers
- base: static reflection, model format detection, encoding conversion
- convert: bidirectional conversions between Eigen and protobuf messages
- proto: protocol buffer schema files and build configuration

```mermaid
graph TB
subgraph "Serialization Utils"
J["struct_json.hpp"]
X["struct_xml.hpp"]
Y["struct_yaml.hpp"]
C["struct_concepts.hpp"]
end
subgraph "Base"
R["static_reflect.hpp"]
MFH["ModelFormat.hpp"]
MFC["ModelFormat.cpp"]
ECH["encoding_convert.hpp"]
ECC["encoding_convert.cpp"]
end
subgraph "Convert"
E2Mh["Eigen2Msg.hpp"]
E2Mc["Eigen2Msg.cpp"]
M2Eh["Msg2Eigen.hpp"]
M2Ec["Msg2Eigen.cpp"]
end
subgraph "Proto"
Pp["point.proto"]
Pv["vector.proto"]
Pt["path.proto"]
Tf["transform.proto"]
Bo["boolean_operation.proto"]
Bc["base_config.proto"]
PC["CMakeLists.txt"]
end
J --> C
X --> C
Y --> C
J --> R
X --> R
Y --> R
E2Mc --> E2Mh
M2Ec --> M2Eh
E2Mh --> Pp
E2Mh --> Pv
E2Mh --> Pt
E2Mh --> Tf
M2Ec --> Pp
M2Ec --> Pv
M2Ec --> Pt
M2Ec --> Tf
PC --> Pp
PC --> Pv
PC --> Pt
PC --> Tf
PC --> Bo
PC --> Bc
MFH --> MFC
ECH --> ECC
```

## Core Components
- JSON serializer: supports aggregates, reflectable types, enums, strings, arithmetic, ranges, and optional-like types via concept-based dispatch. Provides stream/file/string APIs.
- XML serializer: similar capabilities as JSON but using TinyXML2; handles nested elements and arrays with <array>/<item> structure.
- YAML serializer: uses yaml-cpp; provides node-level and string/stream/file APIs.
- Concepts and reflection: Aggregte and Reflectable concepts unify type selection; StaticReflect enables compile-time field introspection without RTTI.
- Model format utilities: detect mesh/BRep/CSG/point-cloud formats from file extensions and provide string representations.
- Encoding conversion: cross-platform UTF-8/local encoding conversion and Windows console helpers.
- Protobuf conversion: bidirectional helpers between Eigen vectors/matrices/transforms and protobuf messages defined in proto/*.proto.

## Architecture Overview
The serialization layer composes three pillars:
- Type introspection: StaticReflect + concepts guide compile-time dispatch
- Format backends: RapidJSON, TinyXML2, yaml-cpp
- Cross-language data exchange: Protobuf schemas and Eigen converters

```mermaid
classDiagram
class StructJson {
+to_json(value)
+from_json(json)
+write_json(...)
+read_json(...)
}
class StructXml {
+to_xml(value)
+from_xml(element)
+write_xml(...)
+read_xml(...)
}
class StructYaml {
+to_yaml(value)
+from_yaml(node)
+write_yaml(...)
+read_yaml(...)
}
class Concepts {
+Aggregte<T>
+Reflectable<T>
}
class StaticReflect {
+Reflector<T>
+FieldInfo
+MethodInfo
}
class ProtoConvert {
+Eigen2Msg(...)
+Msg2Eigen(...)
}
class ModelFormat {
+ToString(format)
+ModelTypeFromExtName(name)
+IsMeshFormat(...)
}
class Encoding {
+utf8_to_local(str)
+local_to_utf8(str)
+encoding_convert(str,from,to)
}
StructJson --> Concepts : "uses"
StructXml --> Concepts : "uses"
StructYaml --> Concepts : "uses"
StructJson --> StaticReflect : "reflectable dispatch"
StructXml --> StaticReflect : "reflectable dispatch"
StructYaml --> StaticReflect : "reflectable dispatch"
ProtoConvert --> StaticReflect : "optional usage"
ModelFormat --> Encoding : "platform helpers"
```

## Detailed Component Analysis

### JSON Serializer (RapidJSON)
Key behaviors:
- Concept-driven dispatch over Aggregte, Reflectable, enums, strings, arithmetic, ranges, and optional-like types
- Custom allocators supported for performance-sensitive paths
- Stream, string, and file I/O helpers with parse error reporting

```mermaid
flowchart TD
Start(["to_json(value)"]) --> CheckType{"Type category?"}
CheckType --> |Reflectable| Reflect["Iterate fields via Reflector<T>"]
CheckType --> |Aggregate| PFR["Use Boost.PFR names_as_array"]
CheckType --> |CustomConvertible| Custom["Call value.to_json(doc,alloc)"]
Reflect --> AddMembers["Add members recursively"]
PFR --> AddMembers
Custom --> Done(["Document ready"])
AddMembers --> Done
```

### XML Serializer (TinyXML2)
Key behaviors:
- Mirrors JSON semantics with element trees
- Arrays serialized as <array><item>...</item></array>
- Optional fields can be marked null via attributes

```mermaid
sequenceDiagram
participant App as "Caller"
participant Xml as "StructXml"
participant Doc as "tinyxml2 : : XMLDocument"
participant Elem as "XMLElement"
App->>Xml : to_xml(value, root_name)
Xml->>Doc : create root element
Xml->>Elem : add child elements per field
alt Reflectable
Xml->>Xml : iterate fields via Reflector<T>
else Aggregate
Xml->>Xml : use Boost.PFR names
end
Xml-->>App : unique_ptr<XMLDocument>
```

### YAML Serializer (yaml-cpp)
Key behaviors:
- Node-based API with emitter for text output
- File/stream/string read/write helpers
- Throws on invalid node types during deserialization

```mermaid
flowchart TD
A["write_yaml(value)"] --> B["to_yaml(value) -> YAML::Node"]
B --> C["YAML::Emitter << node"]
C --> D{"emitter.good() ?"}
D --> |No| E["throw RuntimeError"]
D --> |Yes| F["return string or write to stream"]
```

### Concepts and Static Reflection
Concepts constrain template dispatch; StaticReflect provides compile-time field/method metadata.

```mermaid
classDiagram
class Concepts {
+Aggregte<T>
+Reflectable<T>
}
class StaticReflect_Reflector_T_ {
+ClassName()
+FieldCount()
+GetField(i)
+MethodName(i)
}
class FieldInfo {
+Name
+Pointer
+Get(obj)
}
class MethodInfo {
+Name
+Pointer
+Invoke(obj,args...)
}
Concepts <.. StaticReflect_Reflector_T_ : "concept constraint"
StaticReflect_Reflector_T_ --> FieldInfo : "iterates"
StaticReflect_Reflector_T_ --> MethodInfo : "iterates"
```

### Model Format Detection
Provides mapping from file extensions to internal format enums and classification helpers.

```mermaid
flowchart TD
S["Input filename"] --> E["Extract extension"]
E --> M["Regex match against known patterns"]
M --> F["Return ModelFormat enum"]
F --> C{"Classification?"}
C --> |Mesh| Mesh["true/false"]
C --> |BRep| Brep["true/false"]
C --> |CSG| Csg["true/false"]
C --> |PointCloud| Pcd["true/false"]
```

### Encoding Conversion
Cross-platform helpers for UTF-8/local conversions and Windows console code page management.

```mermaid
flowchart TD
In["String in 'from' encoding"] --> Check["from == to?"]
Check --> |Yes| Out["Return original"]
Check --> |No| Platform{"Platform?"}
Platform --> |Android/iOS| Iconv["iconv-based conversion"]
Platform --> |Other| Boost["boost.locale conversion"]
Iconv --> Out
Boost --> Out
```

### Protobuf Definitions and Eigen Conversions
Protobuf schemas define geometry primitives and transforms; conversion functions bridge Eigen and protobuf.

```mermaid
erDiagram
MSG_POINT2 {
float x
float y
}
MSG_POINT3 {
float x
float y
float z
}
MSG_VECTOR2 {
float x
float y
}
MSG_VECTOR3 {
float x
float y
float z
}
MSG_PATH2 {
repeated msg_point2 point
}
MSG_PATH3 {
repeated msg_point3 point
}
MSG_TRANSFORM2 {
repeated float matrix
}
MSG_TRANSFORM3 {
repeated float matrix
}
MSG_BOOLEAN_OPERATION {
enum boolop_union
enum boolop_intersection
enum boolop_difference
enum boolop_xor
enum boolop_unknown
}
MSG_BASE_CONFIG {
int32 version
enum technology_type
enum profiles_format
enum output_type
string output_filename
}
```

```mermaid
sequenceDiagram
participant App as "Application"
participant E2M as "Eigen2Msg"
participant Msg as "protobuf message"
participant M2E as "Msg2Eigen"
App->>E2M : EigenVector3f2Msg(eigen, msg)
E2M-->>Msg : set fields
App->>M2E : MsgPoint3f2Eigen(msg, eigen)
M2E-->>App : fill eigen vector
```

## Dependency Analysis
- JSON/XML/YAML serializers depend on:
  - Concepts (Aggregte, Reflectable)
  - StaticReflect for reflectable types
  - Third-party libraries: RapidJSON, TinyXML2, yaml-cpp
- Protobuf conversion depends on generated headers from proto/*.proto and Eigen
- ModelFormat depends on filesystem and regex utilities
- Encoding conversion depends on platform-specific implementations (Windows API, boost.locale, iconv)

```mermaid
graph LR
Json["struct_json.hpp"] --> Concepts["struct_concepts.hpp"]
Xml["struct_xml.hpp"] --> Concepts
Yaml["struct_yaml.hpp"] --> Concepts
Json --> Reflect["static_reflect.hpp"]
Xml --> Reflect
Yaml --> Reflect
Convert["Eigen2Msg / Msg2Eigen"] --> Proto["*.pb.h from proto/*"]
ModelFmt["ModelFormat.*"] --> Enc["encoding_convert.*"]
```

## Performance Considerations
- Prefer custom allocator variants for JSON when serializing large objects repeatedly
- Use compact JSON writer for network payloads; pretty-print only for debugging
- For XML, avoid deep nesting where possible; consider streaming if memory is constrained
- YAML emitter errors are thrown early; validate inputs before emitting
- Protobuf conversions are linear in number of points/matrix size; batch operations when possible
- ModelFormat regex matching runs once per filename; cache results if processing many files

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- JSON parse errors: check input string validity and ensure object structure matches target type
- XML missing root/array elements: verify document structure and that array elements are named correctly
- YAML invalid node types: ensure nodes are maps when expecting map-backed types
- Unsupported field/item types: extend serializers by adding overloads or implementing custom conversion interfaces
- Encoding mismatches: use utf8_to_local/local_to_utf8 around file I/O on platforms with non-UTF-8 locales
- Protobuf dimension mismatches: validate matrix sizes before converting to Eigen matrices

## Conclusion
The serialization utilities provide a cohesive, type-safe, and high-performance foundation for persisting and exchanging structured data across multiple formats. By leveraging compile-time reflection and strong concepts, they minimize boilerplate while supporting complex nested structures. The protobuf conversion layer integrates seamlessly with geometry-heavy workflows, and encoding helpers ensure robustness across platforms.

[No sources needed since this section summarizes without analyzing specific files]