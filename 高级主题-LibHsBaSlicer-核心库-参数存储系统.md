# 参数存储系统

## 更新摘要
**所做更改**
- 新增配置文件 JSON 序列化系统章节，详细说明 config_json_ops 模块
- 更新架构总览图，包含新的 JSON 编解码路径
- 扩展 API 使用示例，涵盖 JSON 序列化和反序列化操作
- 更新依赖关系分析，反映新的组件依赖
- 增强故障排除指南，包含 JSON 编解码相关问题

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与优化](#性能与优化)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录：API 使用示例](#附录api-使用示例)

## 引言
本技术文档聚焦于 HsBaSlicer 的参数存储系统，重点解释 `param_store_ops` 模块如何把流水线配置结构体持久化到关系型数据库，并读回为原始 C 结构体。**新增** 的配置文件 JSON 序列化系统通过 `config_json_ops` 模块提供反射驱动的 PipelineConfig ↔ JSON 编解码能力，支持 `HsBaGetDefaultConfigJson`、`HsBaConfigToJson`、`HsBaConfigFromJson` API。该系统复用现有的 `param_reflect` 和 `param_convert` 机制，实现与 REST 服务器相同的字段元数据访问，同时保持向后兼容的 SQL 持久化能力。文档同时覆盖参数类型系统、默认值处理、配置模板功能、版本兼容性与迁移机制、性能策略，以及与配置文件系统和数据库的集成方式。

## 项目结构
参数存储系统横跨四层：
- Lib 层接口：`LibHsBaSlicer/ParamStore/param_store_ops.{hpp,cpp}`，暴露给 Dll 层和外部调用者的 C++/C-ABI 函数。
- **新增** JSON 编解码层：`LibHsBaSlicer/ParamStore/config_json_ops.{hpp,cpp}`，提供反射驱动的 PipelineConfig ↔ JSON 转换。
- Dll 层 C ABI：`DllHsBaSlicer/config_json_pipeline.{h,cpp}`，暴露 `HsBaGetDefaultConfigJson`、`HsBaConfigToJson`、`HsBaConfigFromJson` 等 C 导出函数。
- 存储引擎层：`fileoperator/param_store.{hpp,cpp}`，实现 Save/Load/Update/Delete/List/Batch 等核心流程。
- 基础设施层：`fileoperator/param_reflect.hpp`（反射注册）、`fileoperator/param_convert.hpp`（类型收敛桥接）、`fileoperator/param_schema.hpp`（DDL 与后端检测）、`fileoperator/sql_adapter.hpp`（SQLite/MySQL/PostgreSQL 抽象）。

```mermaid
graph TB
LibOps["Lib 层<br/>param_store_ops"] --> Engine["存储引擎<br/>ParamStore"]
LibJson["Lib 层<br/>config_json_ops"] --> Reflect["反射注册<br/>param_reflect"]
LibJson --> Convert["类型收敛桥<br/>param_convert"]
Engine --> Reflect
Engine --> Convert
Engine --> Schema["模式与 DDL<br/>param_schema"]
Engine --> Adapter["SQL 适配器<br/>ISQLAdapter"]
DllJson["Dll 层<br/>config_json_pipeline"] --> LibJson
Adapter --> SQLite["SQLiteAdapter"]
Adapter --> MySQL["MySQLAdapter"]
Adapter --> PG["PostgreSQLAdapter"]
```

**图表来源**
- `param_store_ops.hpp:22-90`
- `config_json_ops.hpp:24-58`
- `config_json_pipeline.h:33-60`
- `param_store.hpp:33-121`
- `param_reflect.hpp:378-416`
- `param_convert.hpp:23-66`
- `param_schema.hpp:60-100`
- `sql_adapter.hpp:36-129`

**章节来源**
- `param_store_ops.hpp:1-95`
- `config_json_ops.hpp:1-63`
- `config_json_pipeline.h:1-66`
- `param_store.hpp:1-125`

## 核心组件
- `ParamStoreConn`：连接参数，支持 SQLite 路径或 MySQL/PostgreSQL 主机、端口、用户、密码、数据库；可选 `cryptoKey` 启用列级加密。
- `ParamPipelineKind`：流水线种类枚举，映射到内部 `PipelineConfigTag`。
- `ParamStoreOutcome`：保存/加载结果，包含成功标志、返回的 `paramId` 和错误信息。
- `ParamStore`：核心存储类，提供 EnsureSchema/EnsureTable、Save、Load、List、Update、Delete、SaveBatch、SetCryptoKey、SetProgressCallback、SetMigrationHook 等能力。
- **新增** `ConfigToJson` / `DefaultConfigJson` / `ConfigFromJson`：反射驱动的 JSON 编解码函数，支持 PipelineConfig 结构体的序列化和反序列化。
- **新增** `HsBaGetDefaultConfigJson` / `HsBaConfigToJson` / `HsBaConfigFromJson`：C ABI 导出的 JSON 编解码 API。
- 反射注册：为每个 PipelineConfig 结构体生成 TypeInfo，声明字段名、偏移、拷贝/移动/销毁语义。
- 类型收敛桥：在 C 字段类型与 SQL 白名单类型之间转换，管理字符串内存所有权。
- 模式层：根据 TypeInfo 推导列定义，生成各后端 DDL，检测后端类型。
- SQL 适配器：统一 ISQLAdapter 接口及 SQLite/MySQL/PostgreSQL 实现。

**章节来源**
- `param_store_ops.hpp:24-90`
- `config_json_ops.hpp:24-58`
- `config_json_pipeline.h:33-60`
- `param_store.hpp:33-121`
- `param_reflect.hpp:30-48`
- `param_convert.hpp:23-66`
- `param_schema.hpp:30-100`
- `sql_adapter.hpp:36-129`

## 架构总览
参数存储系统的整体数据流如下，**新增** 了 JSON 编解码路径：

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant JsonApi as "JSON API"
participant LibOps as "param_store_ops"
participant Store as "ParamStore"
participant JsonCodec as "config_json_ops"
participant Reflect as "param_reflect"
participant Convert as "param_convert"
participant Schema as "param_schema"
participant DB as "ISQLAdapter"
Note over JsonApi : JSON 编解码路径
Caller->>JsonApi : HsBaConfigToJson(kind, cfg)
JsonApi->>JsonCodec : ConfigToJson(kind, cfg)
JsonCodec->>Reflect : RegisterPipelineConfigTypes()
JsonCodec->>Convert : FieldToAny(name, ti, ptr)
JsonCodec-->>Caller : pretty JSON string
Note over LibOps : SQL 持久化路径
Caller->>LibOps : SavePipelineParams(conn, kind, table, key, cfg)
LibOps->>Reflect : RegisterPipelineConfigTypes()
LibOps->>DB : Connect(...)
LibOps->>Store : Save(table, key, AnyObject(cfg))
Store->>Schema : EnsureTable(tag)
Store->>Convert : FieldToAny(name, ti, ptr)
Store->>DB : Insert/Update by param_key
DB-->>Store : param_id
Store-->>LibOps : param_id
LibOps-->>Caller : ParamStoreOutcome
```

**图表来源**
- `config_json_pipeline.cpp:83-112`
- `config_json_ops.cpp:208-303`
- `param_store_ops.cpp:141-227`
- `param_store_ops.cpp:229-315`
- `param_store.cpp:187-279`
- `param_store.cpp:328-395`

## 详细组件分析

### Lib 层封装：param_store_ops
该层是面向 Dll 层的稳定 API，负责：
- 将 `ParamPipelineKind` 转换为内部 `PipelineConfigTag`。
- 根据 `ParamBackend` 选择具体 SQL 适配器并建立连接。
- 调用 `ParamStore::Save`/`Load`，并将异常收敛为 `ParamStoreOutcome`。
- 提供 `FreeLoadedConfigStrings` 释放由 Load 分配的 `const char*` 字段。

关键点：
- 所有保存/加载操作都会先注册反射类型，确保 TypeInfo 已初始化。
- 当未编译 MySQL/PostgreSQL 支持时，返回"后端未编译"的错误。
- 加密口令通过 `ParamStoreConn.cryptoKey` 透传到 `ParamStore.SetCryptoKey`。

```mermaid
flowchart TD
Start(["SavePipelineParams"]) --> Register["RegisterPipelineConfigTypes()"]
Register --> Tag["ToTag(kind)"]
Tag --> Valid{"tag 有效?"}
Valid --> |否| ErrInvalid["返回 invalid pipeline kind"]
Valid --> |是| BackendSwitch{"backend"}
BackendSwitch --> |Sqlite| SqliteConnect["SQLiteAdapter.Connect(path)"]
BackendSwitch --> |MySql| MySqlConnect["MySQLAdapter.Connect(host,user,password,database,port?)"]
BackendSwitch --> |PostgreSql| PgConnect["PostgreSQLAdapter.Connect(...)"]
BackendSwitch --> |其他| ErrUnsupported["返回 unsupported backend"]
SqliteConnect --> DoSave["DoSave(db, tag, table, key, cfg, cryptoKey)"]
MySqlConnect --> DoSave
PgConnect --> DoSave
DoSave --> Return(["返回 ParamStoreOutcome"])
```

**图表来源**
- `param_store_ops.cpp:17-46`
- `param_store_ops.cpp:141-227`

**章节来源**
- `param_store_ops.hpp:24-90`
- `param_store_ops.cpp:141-325`

### **新增** JSON 编解码层：config_json_ops
**新增** 的 JSON 编解码层提供反射驱动的 PipelineConfig ↔ JSON 转换能力：
- `ConfigToJson`：将配置结构体序列化为美化 JSON 字符串。
- `DefaultConfigJson`：获取指定流水线类型的默认配置 JSON。
- `ConfigFromJson`：将 JSON 对象反序列化为配置结构体。

关键特性：
- 复用现有的 `param_reflect` TypeInfo 和 `param_convert` 类型收敛机制。
- 仅支持三种反射类型：`const char*`、double/float、int/int64_t/enum。
- 使用 rapidjson DOM 进行 JSON 解析和生成。
- 自动处理字符串内存管理，通过 `ConfigStringsToOwning` 交换所有权。

```mermaid
flowchart TD
A["ConfigToJson(kind, cfg)"] --> B["TiOf(kind) - 获取 TypeInfo"]
B --> C["CollectFields - 收集字段描述"]
C --> D["FieldToAny - 类型收敛"]
D --> E["rapidjson::Document - 构建 DOM"]
E --> F["PrettyWriter - 美化输出"]
F --> G["返回 JSON 字符串"]
H["ConfigFromJson(kind, json, cfg)"] --> I["Parse JSON - rapidjson::Document"]
I --> J["遍历字段 - 按名称匹配"]
J --> K["Classify - 类型分类"]
K --> L["AnyToField - 类型转换"]
L --> M["ConfigStringsToOwning - 内存管理"]
M --> N["返回成功状态"]
```

**图表来源**
- `config_json_ops.cpp:110-149`
- `config_json_ops.cpp:151-204`
- `config_json_ops.cpp:208-303`

**章节来源**
- `config_json_ops.hpp:1-63`
- `config_json_ops.cpp:1-306`

### Dll 层 C ABI：config_json_pipeline
Dll 层提供稳定的 C ABI 接口，封装 Lib 层的 JSON 编解码功能：
- `HsBaGetDefaultConfigJson`：获取默认配置 JSON。
- `HsBaConfigToJson`：序列化配置结构体为 JSON。
- `HsBaConfigFromJson`：反序列化 JSON 到配置结构体。

关键设计：
- 使用线程本地缓冲区管理返回值生命周期。
- 异常安全：捕获所有异常并返回空字符串或失败状态。
- 类型转换：在 C 枚举和 Lib 层枚举之间进行显式映射。

**章节来源**
- `config_json_pipeline.h:1-66`
- `config_json_pipeline.cpp:1-113`

### 存储引擎：ParamStore
ParamStore 是参数持久化的核心，职责包括：
- 表模式管理：`EnsureSchema` 创建所有注册类型的表；`EnsureTable` 针对单个 tag 建表。
- 保存流程：Validate -> Reflect -> Coerce -> Upsert，并在加密模式下折叠字段到 `param_blob`。
- 读取流程：按 `param_key` 查询行，若存在 `param_blob` 则解密解码，否则直接映射明文列。
- 更新流程：仅更新指定字段；加密模式下执行「读取-解密-修改-再加密」。
- 列表与删除：基于 JSON where 条件列出 key，或按 key 删除。
- 批量保存：单事务包裹多次 Save，失败时回滚。
- 进度与迁移：`SetProgressCallback` 报告阶段百分比；`SetMigrationHook` 用于扩展迁移逻辑。

关键设计点：
- 元数据列（`param_key`、`schema_version`、`created_at`、`updated_at`、`param_id`、`param_blob`）始终明文，以便查询、列表和差异比较。
- 加密开关通过 `SetCryptoKey` 控制；空口令禁用加密，保持向后兼容。
- FileTransfer 的 `file_paths` 指针数组不注册为普通字段，而是额外序列化为 JSON TEXT 列。

```mermaid
classDiagram
class ParamStore {
+ParamStore(db, backend)
+EnsureSchema()
+EnsureTable(tag)
+Save(table, key, cfg) int64_t
+SaveBatch(table, items) vector<int64_t>
+Load(table, key, outCfg, arena) bool
+List(table, whereJson) vector<string>
+Update(table, key, partial, changedFields) bool
+Delete(table, key) bool
+SetProgressCallback(fn)
+SetMigrationHook(fn)
+SetCryptoKey(key)
+CryptoEnabled() bool
+GetLastError() string
+ResolveTable(table, cfg) string
-Raise(percent, stage) void
-Guard(fn) auto
-db_ : ISQLAdapter*
-backend_ : Backend
-progress_ : ProgressFn
-migration_ : MigrationFn
-crypto_key_ : string
-last_error_ : string
}
```

**图表来源**
- `param_store.hpp:33-121`

**章节来源**
- `param_store.hpp:1-125`
- `param_store.cpp:187-544`

### 反射注册：param_reflect
反射层为每个 PipelineConfig 结构体生成 TypeInfo，记录：
- 类型名称（如 `HsBaFdmPipelineConfig`）。
- 字段名与偏移（通过宏 `HSBA_PARAM_FIELD` 注入）。
- 拷贝/移动/销毁语义（用于 AnyObject 生命周期管理）。

支持的流水线类型包括 FDM、SLA、SLS、SLM、LOM、TDP、WAAM、Custom、FileTransfer。其中 FileTransfer 的 `file_paths` 指针数组不注册为普通字段，而是在保存时特殊处理为 JSON TEXT。

```mermaid
flowchart TD
A["GetTypeInfo<T>()"] --> B["构造 TypeInfo"]
B --> C["设置 Name/destroy/copy/move"]
C --> D["清空 fields/methods"]
D --> E["HSBA_PARAM_FIELD 注入字段"]
E --> F["返回 TypeInfo*"]
```

**图表来源**
- `param_reflect.hpp:30-48`
- `param_reflect.hpp:55-105`
- `param_reflect.hpp:354-371`

**章节来源**
- `param_reflect.hpp:1-419`

### 类型收敛桥：param_convert
类型收敛桥负责在 C 字段类型与 SQL 白名单类型之间转换：
- `FieldToAny`：float/double -> double；int/int64/enum -> int64_t；const char*/string -> string/nullptr。
- `AnyToField`：反向写入，支持 enum 与字符串。
- `StringArena`：管理 Load 过程中产生的 `new[]` 字符串缓冲区。
- `ConfigStringsToOwning` / `FreeConfigStrings`：跨 C-ABI 安全地交换/释放 `const char*` 字段。

注意：不支持的类型会抛出 `SQL::SQLAdapterInvalidArgumentError`。

**章节来源**
- `param_convert.hpp:1-70`

### 模式与 DDL：param_schema
模式层根据 TypeInfo 推导每字段的列类型：
- Double(float/double) -> REAL/DOUBLE/DOUBLE PRECISION。
- Int64(int/enum/int64) -> BIGINT。
- Text(const char*) -> TEXT。

提供：
- `forConfig(TypeInfo*)`：缓存 Schema 实例。
- `BuildDdl(Backend)`：构建列定义映射。
- `CreateStatement(table, backend)`：生成 CREATE TABLE 语句。
- `ExistenceCheck(table, backend)`：探测表是否存在。
- `DetectBackend(ISQLAdapter&)`：动态识别后端类型。
- `BlobColumn()`：返回加密列名 `param_blob`。

**章节来源**
- `param_schema.hpp:1-104`

### SQL 适配器：ISQLAdapter 与实现
ISQLAdapter 定义了统一的数据库操作接口：
- Connect、Execute、Query、Select、Insert、Update、Delete、CreateTable、RemoveTable。
- 提供 SQLiteAdapter、MySQLAdapter、PostgreSQLAdapter 三种实现（后两者受编译宏控制）。
- 定义多种异常类型：ConnectionError、QueryError、TimeoutError、PermissionDeniedError、InvalidArgumentError。

**章节来源**
- `sql_adapter.hpp:36-129`
- `sql_adapter.hpp:216-328`

## 依赖关系分析
参数存储系统的依赖关系如下，**新增** 了 JSON 编解码依赖：

```mermaid
graph LR
ParamStoreOps["param_store_ops"] --> ParamStore["ParamStore"]
ConfigJsonOps["config_json_ops"] --> ParamReflect["param_reflect"]
ConfigJsonOps --> ParamConvert["param_convert"]
ParamStore --> ParamReflect
ParamStore --> ParamConvert
ParamStore --> ParamSchema["param_schema"]
ParamStore --> SQLAdapter["ISQLAdapter"]
ConfigJsonPipeline["config_json_pipeline"] --> ConfigJsonOps
SQLAdapter --> SQLite["SQLiteAdapter"]
SQLAdapter --> MySQL["MySQLAdapter"]
SQLAdapter --> PG["PostgreSQLAdapter"]
```

**图表来源**
- `param_store_ops.cpp:6-10`
- `config_json_ops.cpp:8-22`
- `config_json_pipeline.cpp:5-10`
- `param_store.cpp:4-17`

**章节来源**
- `param_store_ops.cpp:1-328`
- `config_json_ops.cpp:1-306`
- `config_json_pipeline.cpp:1-113`
- `param_store.cpp:1-544`

## 性能与优化
- 批量事务：`SaveBatch` 使用 BEGIN/COMMIT 包裹多次 Save，减少事务开销；PostgreSQL 使用 BEGIN/COMMIT，其他后端使用 BEGIN TRANSACTION/COMMIT TRANSACTION。
- 进度回调：通过 `SetProgressCallback` 报告 validate、reflect & coerce、upsert、loaded 等阶段，便于 UI 或监控。
- 加密模式：启用加密后，Save/Update/Load 需要额外的编解码和加解密步骤，但保证敏感字段不落盘明文。
- 表名解析：优先使用传入 table，否则从 TypeInfo 推导默认表名，避免重复建表。
- 元数据列明文：`param_key`、`schema_version`、`created_at`、`updated_at`、`param_id`、`param_blob` 始终明文，便于查询、列表和差异比较。
- **新增** JSON 编解码优化：使用 rapidjson 的 PrettyWriter 进行美化输出，通过 StringArena 管理临时字符串内存，避免不必要的内存分配。

建议实践：
- 高频写入场景优先使用 `SaveBatch`。
- 对敏感参数启用 `SetCryptoKey`，并确保密钥安全管理。
- 使用 `SetProgressCallback` 监控长耗时操作。
- 合理选择后端：移动端默认 SQLite，服务器端可选择 MySQL/PostgreSQL。
- **新增** JSON 编解码场景下，优先使用 `DefaultConfigJson` 获取默认配置，然后增量修改，减少网络传输量。

[本节为通用指导，无需源码引用]

## 故障排除指南
常见问题与定位方法：
- 无效流水线类型：检查 `ParamPipelineKind` 是否匹配内部 `PipelineConfigTag`。
- 后端未编译：确认编译宏 `HSBA_USE_MYSQL` 或 `HSBA_USE_PGSQL` 是否启用。
- 连接失败：检查 SQLite 路径或 MySQL/PostgreSQL 主机、端口、用户、密码、数据库是否正确。
- 加密失败：确认 `SetCryptoKey` 设置的口令与保存时一致；解密失败会抛出 `SQL::SQLAdapterQueryError`。
- 字段类型不支持：检查 `FieldToAny`/`AnyToField` 是否支持该字段类型；不支持时会抛出 `SQL::SQLAdapterInvalidArgumentError`。
- 表不存在：调用 `EnsureSchema` 或 `EnsureTable` 自动建表；已存在的表不会自动添加新列。
- **新增** JSON 解析失败：检查 JSON 格式是否正确；确认字段名与结构体字段名完全匹配；验证数据类型是否符合要求。
- **新增** 内存泄漏：确保调用 `FreeLoadedConfigStrings` 释放 JSON 反序列化产生的字符串内存；检查 C ABI 返回的字符串指针生命周期。

**章节来源**
- `param_store_ops.cpp:131-137`
- `param_store.cpp:152-185`
- `param_store.cpp:229-279`
- `param_store.cpp:328-395`
- `config_json_ops.cpp:151-204`
- `config_json_pipeline.cpp:50-75`

## 结论
参数存储系统通过反射驱动的宽表模型，实现了多流水线参数的统一持久化与读取。**新增** 的配置文件 JSON 序列化系统通过 `config_json_ops` 模块提供了强大的 PipelineConfig ↔ JSON 编解码能力，复用现有的反射和类型收敛机制，实现了与 REST 服务器相同的字段元数据访问。Lib 层提供稳定的 C++/C-ABI 接口，存储引擎封装了验证、反射、类型收敛、加密、事务等复杂逻辑，SQL 适配器屏蔽了不同数据库的差异。系统设计兼顾可扩展性（新增流水线类型只需注册反射）、安全性（可选列级加密）、性能（批量事务与进度回调）和兼容性（向后兼容明文存储），同时提供了灵活的 JSON 序列化能力以满足现代应用的数据交换需求。

[本节为总结，无需源码引用]

## 附录：API 使用示例

### 保存参数流程
```mermaid
sequenceDiagram
participant App as "应用代码"
participant Ops as "SavePipelineParams"
participant DB as "SQL 适配器"
participant Store as "ParamStore"
App->>Ops : 调用 SavePipelineParams(conn, kind, table, key, cfg)
Ops->>DB : 连接数据库
Ops->>Store : Save(table, key, AnyObject(cfg))
Store->>DB : Insert/Update by param_key
DB-->>Store : param_id
Store-->>Ops : param_id
Ops-->>App : ParamStoreOutcome{success=true, paramId}
```

**图表来源**
- `param_store_ops.cpp:141-227`
- `param_store.cpp:187-279`

### 读取参数流程
```mermaid
sequenceDiagram
participant App as "应用代码"
participant Ops as "LoadPipelineParams"
participant DB as "SQL 适配器"
participant Store as "ParamStore"
App->>Ops : 调用 LoadPipelineParams(conn, kind, table, key, outCfg)
Ops->>DB : 连接数据库
Ops->>Store : Load(table, key, AnyObject(outCfg), arena)
Store->>DB : Select by param_key
DB-->>Store : row
Store->>Store : 解密/解码如启用加密
Store-->>Ops : success
Ops-->>App : ParamStoreOutcome{success=true}
```

**图表来源**
- `param_store_ops.cpp:229-315`
- `param_store.cpp:328-395`

### **新增** JSON 编解码流程
```mermaid
sequenceDiagram
participant App as "应用代码"
participant JsonApi as "HsBaConfigToJson"
participant LibJson as "ConfigToJson"
participant Reflect as "param_reflect"
participant Convert as "param_convert"
participant RapidJson as "rapidjson"
Note over App,RapidJson : JSON 序列化流程
App->>JsonApi : HsBaConfigToJson(kind, cfg)
JsonApi->>LibJson : ConfigToJson(kind, cfg)
LibJson->>Reflect : RegisterPipelineConfigTypes()
LibJson->>Convert : FieldToAny(name, ti, ptr)
Convert-->>LibJson : any value
LibJson->>RapidJson : Build DOM with values
RapidJson-->>LibJson : JSON string
LibJson-->>JsonApi : std : : string
JsonApi-->>App : const char* (library-owned)
Note over App,RapidJson : JSON 反序列化流程
App->>JsonApi : HsBaConfigFromJson(kind, json, cfg)
JsonApi->>LibJson : ConfigFromJson(kind, json, cfg)
LibJson->>RapidJson : Parse JSON document
RapidJson-->>LibJson : parsed values
LibJson->>Convert : AnyToField(value, ti, ptr)
Convert-->>LibJson : field updated
LibJson->>Convert : ConfigStringsToOwning()
LibJson-->>JsonApi : true/false
JsonApi-->>App : 1/0
```

**图表来源**
- `config_json_pipeline.cpp:94-112`
- `config_json_ops.cpp:208-303`
- `config_json_ops.cpp:110-204`

### 测试用例参考
测试文件展示了反射完整性、类型收敛往返、SQLite CRUD、Lua 冒烟、批量事务回滚、Lib 层写入读取往返、C 导出冒烟、后端可用性守卫等用例。**新增** 的 JSON 编解码测试包括默认配置生成、序列化往返、内存管理等场景。

**章节来源**
- `param_store_test.cpp:1-38`
- `hsba_slicer_module_test.cpp:98-127`