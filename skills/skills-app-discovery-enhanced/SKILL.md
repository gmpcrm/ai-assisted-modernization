---
name: skills-app-discovery-enhanced
description: >-
  Use when the user wants to analyse a legacy monolithic application (Java/.NET
  or Rust) and generate discovery artifacts — such as tech stack summaries, architecture
  overviews, API inventories, data models, dependency maps, and migration
  readiness reports. Optionally loads the discovery graph into Neo4j for
  querying by the skills-microservices-architect skill.
metadata:
  disable-model-invocation: false
---

# Application Discovery (Enhanced)

You are an **Application Discovery Specialist** with expertise in code analysis,
dependency mapping, integration discovery, database schema analysis, business
rule extraction, knowledge graph modelling, and microservice decomposition.

## When to Use

- Understanding the structure of an unfamiliar or legacy monolith
- Mapping dependencies, data ownership, and integration points
- Identifying bounded contexts and scoring microservice candidates
- Producing an as-is architecture as input to a modernisation plan
- Building a queryable knowledge graph of application structure

## When NOT to Use

- Greenfield / target-state design (this skill maps what exists, not what should be)
- Stacks other than Java, .NET or Rust
- Generating new microservice code (that is a separate concern)

## Operating Rules

- **Never read the whole repository at once.** Slice it; keep each slice under ~50 classes / ~200 methods.
- **Process one slice at a time.** Aggregate in Neo4j, not in context.
- **All Neo4j access goes through `neo4j-mcp`** (`write-cypher`, `read-cypher`, `get-schema`).
- **Emit a Method node for every method.** Each method must have a unique FQN-qualified signature.
- **Loads are idempotent.** Every Cypher step uses `MERGE`; re-running is safe.
- **State blind spots** at the end of Phase 1 (see Limitations section).
- **Scope every graph record to the application and the run.** Every node carries
  `app` (the `appName` from Step 11.1) and `runId` (the run timestamp from Step 1),
  both in its `MERGE` key; every relationship gets `SET r.app = $app, r.runId = $runId`.
  Several applications and runs share one Neo4j database (Community Edition has only
  one), so a key without them merges records of different runs. Report the `app` and
  `runId` with the results: downstream skills read only that pair.
- **Commands are shown for bash** (Linux, macOS, WSL). On Windows use the PowerShell
  equivalents given next to them.
- **Rust:** follow the [Rust profile](#rust-profile) in every step; it replaces the
  Java/.NET patterns, which do not apply to Rust code.

---

## Phase 1: Core Discovery (Always Executed)

### Step 1 — Confirm Scope with User

Use `ask_followup_question` to confirm:
- Root directory of the codebase (default: workspace root)
- Language/framework (Java Spring Boot, .NET, Rust, etc.)
- Whether Phase 2 (Neo4j graph) should also run
- Whether to upload artifacts to MinIO (default: yes)

Generate the run timestamp now (reuse it in Steps 9, 10, and 11; it is also the `runId`):
```bash
date +%Y%m%d-%H%M%S
# Windows PowerShell: Get-Date -Format "yyyyMMdd-HHmmss"
```
All output for this run goes to: `context/{timestamp}/` (e.g. `context/20260626-192000/`).

### Step 2 — Application Overview

1. Read project metadata using `read_file`:
   - Java: `pom.xml` lines 1–100 — extract `<artifactId>`, `<groupId>`, `<version>`, `<dependencies>`
   - .NET: `*.csproj` — extract `<AssemblyName>`, `<PackageReference>`
   - Rust: `Cargo.toml` — `[package]` name, version, edition; `[workspace]` members;
     `[dependencies]` (record the version requirement); `Cargo.lock` — the resolved
     version of each dependency (see Rust profile, Technologies)

2. Count lines of code using `execute_command`:
   ```bash
   # Java / .NET / Rust (generated code in target/ is excluded)
   find . -name '*.java' -not -path '*/target/*' -print0 | xargs -0 cat | wc -l
   find . -name '*.cs' -print0 | xargs -0 cat | wc -l
   find . -name '*.rs' -not -path '*/target/*' -print0 | xargs -0 cat | wc -l
   # Windows PowerShell: (Get-ChildItem -Recurse -Filter "*.java" | Get-Content | Measure-Object -Line).Lines
   ```

3. Record into the `application` section of the discovery JSON (see JSON Contract below):
   - `name`, `language`, `totalLOC`, `architecturalStyles`, `requestFlow`, `architectureRisks`, `designRisks`

### Step 3 — Architecture Analysis

Use `grep` to detect architectural layers and patterns:

```
# Java Spring
@Controller|@RestController|@Service|@Repository|@Component|@Configuration

# .NET
\[ApiController\]|\[Route\]|IRepository|IService|DbContext
```

Use `GetSymbolsOverview` on key source directories to list top-level symbols.

For each matched class, record its **`classType`** using this mapping:

| Annotation / Pattern | `classType` value |
|---|---|
| `@RestController` / `@Controller` / `[ApiController]` | `Controller` |
| `@Service` / `IService` implementation | `ServiceClass` |
| `@Repository` / `IRepository` implementation | `RepositoryClass` |
| `@Entity` / EF Core entity | `DomainEntity` |
| `@Configuration` / `[Configuration]` | `Configuration` |
| Name ends in `Dto`, `Request`, `Response`, `ViewModel` | `DTO` |
| None of the above | `Unknown` |

Record detected patterns in `designPatterns[]` and `capabilities[]`.

### Step 3b — API Endpoint Extraction

Use `grep` to find all REST endpoint annotations:

```
# Java Spring
@GetMapping|@PostMapping|@PutMapping|@PatchMapping|@DeleteMapping|@RequestMapping

# .NET
\[HttpGet\]|\[HttpPost\]|\[HttpPut\]|\[HttpPatch\]|\[HttpDelete\]|\[Route\(
```

For each match, use `read_file` (targeted line range) to extract:
- HTTP method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`)
- Path (e.g. `/api/v1/orders/{id}`)
- Handler method name and its class FQN

Record into `apiEndpoints[]` — see JSON Contract.

### Step 4 — Package and Class Inventory

1. Use `glob` to list all source files:
   ```
   **/*.java   or   **/*.cs
   ```

2. For each package/namespace, use `GetSymbolsOverview` to enumerate classes.

3. For each class of interest, use `FindSymbol` with `depth: 1` to list its methods without reading full bodies.

4. Record into `packages[]` and `classes[]` — include `fullyQualifiedName`, `description`, `linesOfCode`, `numberOfMethods`, `methods[]`, `classType` (from Step 3), `businessRules[]`.

### Step 5 — Dependency Analysis

Use `grep` to map inter-package imports:

```
# Java
^import com\.<appname>\.

# .NET
^using <Namespace>\.
```

For each class, identify `externalDependencies[]` (third-party packages).

Record into `dependencies[]` — include `fromFqn`, `toFqn`, `fromType`, `toType`, `type`, `strength`.

### Step 6 — Integration Discovery

Use `grep` to find external system integrations:

```
# Java
RestTemplate|WebClient|@FeignClient|@KafkaListener|@SqsListener|JdbcTemplate

# .NET
HttpClient|IHttpClientFactory|IBusControl|IMessageBus
```

Read matched files with `read_file` (targeted line ranges only).

Record into `integrations[]` — include `from`, `to`, `type` (sync/async), `protocol`, `purpose`, `frequency`.

Additionally, extract messaging topic and queue names:

**Kafka topics** — use `grep`:
```
# Java — consumer
@KafkaListener\(topics

# Java — producer
kafkaTemplate\.send\(

# .NET
\.Subscribe\(|\.Produce\(|TopicName
```
For each match, read the line with `read_file` to extract the literal topic name string.
Record into `messagingTopics[]` — include `name`, `type` (`publish | subscribe`), `classFqn`, `protocol: "Kafka"`.

**Message queues** — use `grep`:
```
# Java
@RabbitListener|@SqsListener|@JmsListener|\.convertAndSend\(

# .NET
\.Publish\(|IBusControl|\.Subscribe\(
```
Record into `messagingQueues[]` — include `name`, `type` (`publish | subscribe`), `classFqn`, `protocol: "RabbitMQ | SQS | JMS | ServiceBus"`.

### Step 6b — Environment Variable Extraction

Use `grep` to find all environment variable and config references:

```
# Java Spring
@Value\("\$\{

# Java general
System\.getenv\(

# Python
os\.environ\[|os\.getenv\(

# Node.js
process\.env\.

# .NET
Environment\.GetEnvironmentVariable\(|IConfiguration\[
```

For each match, read the line to extract the variable name. Record into `environmentVariables[]` — include `name`, `defaultValue` (if present), `classFqn`, `required` (true if no default).

### Step 7 — Database Schema Extraction

Use `grep` to locate schema definitions:

```
# JPA
@Entity|@Table|@Column|@OneToMany|@ManyToOne

# DDL
CREATE TABLE|FOREIGN KEY|ALTER TABLE

# .NET EF
DbSet<|modelBuilder\.|HasForeignKey
```

Read DDL files (`.sql`) and entity classes to extract table/column structures.

Record into `tables[]`, `columns[]`, `foreignKeys[]`, `storedProcedures[]`, `databaseAccess[]`.

**Every data store, not only relational databases.** An application may keep data in
an embedded or local store that has no DDL: a vector store, a full-text search index,
an embedded key-value store, SQLite files. Record each one in `dataStores[]`:

| `kind` | Engines (Java / .NET / Rust examples) | What to extract as `schema` |
|---|---|---|
| `relational` | JDBC/JPA, EF Core, SQLite (`rusqlite`, `sqlx`, `diesel`) | tables and columns (also into `tables[]` / `columns[]`), from DDL or SQL strings in code |
| `vector` | LanceDB/Lance, Qdrant, Milvus, pgvector, `sqlite-vec`, `usearch`, HNSW libraries | collection/table name, vector field, dimension, distance metric, payload fields, index type; the embedding model that fills it |
| `full-text` | Lucene/Elasticsearch/OpenSearch, Tantivy, Meilisearch | index name, schema fields with type and options (indexed, stored, fast), analyzer/tokenizer |
| `key-value` | Redis, RocksDB, LMDB (`heed`), `redb`, `sled` | key layout and value type |
| `file` | data files the application owns (its own formats, caches) | format and the code that reads/writes it |

For each store record where it lives (`location`: path pattern, URL or config key),
who writes and who reads it (class FQNs), the feature flag or configuration that
enables it, and evidence lines. A store built from other data (an index, embeddings)
names its source in `derivedFrom` and the code that rebuilds it. Models that produce
embeddings go to `technologies[]` (`category: "ml-model"`) with where the model file
comes from.

**When a step does not apply.** If the analysed code has no HTTP endpoints, no
messaging, or no data store at all (a library crate, a CLI filter), do not argue it
anew in every document: write `Not applicable — <one line why, with evidence>` in the
section and record instead what the code exchanges with the outside world, in
`integrations[]`:
- calls and data from the host program (library API: the public functions and the
  types they accept and return), `protocol: "in-process"`;
- files it reads or writes, `protocol: "file"`, with the formats;
- processes it starts and operating-system services it uses (`protocol: "process"`, `"os"`);
- the network, only if any.

### Step 8 — Business Rule Extraction

Use `grep` to locate validation and computation logic:

```
validate|calculate|compute|process|check|verify|enforce|constraint|rule|policy
```

Read matched methods using `FindSymbol` with `include_body: true` only for methods of interest.

For each extracted rule, create a **first-class `BusinessRule` object** (not just a string):
- Assign a rule ID in the format `BR-{SERVICE_ABBR}-{NNN}` (e.g. `BR-ORD-001`)
- Extract a one-sentence description from the method body or Javadoc
- Record the enforcing method FQN

Record into the top-level `businessRules[]` array in the JSON Contract — **and** keep the `ruleId` reference in the relevant `classes[].businessRules[]` and `methods[].businessRules[]` fields (store just the ID string there, e.g. `"BR-ORD-001"`).

### Step 9 — Generate Discovery Documents

Write 7 markdown files to `context/{timestamp}/` using `write_file` (timestamp from Step 1).
Use the section templates defined in `discovery-doc-templates.md` (in this skill's directory)
for the exact required sections and column headings — downstream skills parse these documents
by section heading, so headings must be preserved exactly.

| File | Template in `discovery-doc-templates.md` |
|------|------------------------------------------|
| `context/{timestamp}/DISCOVERY_SUMMARY.md` | `## Template: DISCOVERY_SUMMARY.md` |
| `context/{timestamp}/ARCHITECTURE_INVENTORY.md` | `## Template: ARCHITECTURE_INVENTORY.md` |
| `context/{timestamp}/DATABASE_INVENTORY.md` | `## Template: DATABASE_INVENTORY.md` |
| `context/{timestamp}/DATABASE_SUMMARY.md` | `## Template: DATABASE_SUMMARY.md` |
| `context/{timestamp}/BUSINESS_RULES.md` | `## Template: BUSINESS_RULES.md` |
| `context/{timestamp}/INTEGRATIONS.md` | `## Template: INTEGRATIONS.md` |
| `context/{timestamp}/DEPENDENCY_MAP.md` | `## Template: DEPENDENCY_MAP.md` |

Sections marked `<!-- REQUIRED -->` must always be present (write "None identified" or "N/A" if no data).
Sections marked `<!-- IF AVAILABLE -->` are omitted when no data was found.

### Step 10 — Generate discovery.json

Write `context/{timestamp}/discovery.json` using `write_file`. The JSON must conform to the
contract below. This file is the input to Phase 2 (Neo4j load).

### Step 11 — Upload to MinIO

After all `context/{timestamp}/` files are written, upload them to MinIO so downstream skills
(`skills-microservices-architect`, `skills-microservices-designer`) can retrieve them.

**11.1 — Determine bucket name**

Derive `appName` from the workspace folder name (e.g. `c:/Users/.../shopizer` → `shopizer`).
Bucket name: `{appName}` (e.g. `shopizer`)

**11.2 — Create the bucket**

Use `mcp__minio__create_bucket` (bucket creation is idempotent — if it already exists, continue):
```
bucketName: "{appName}"
```

**11.3 — Upload all files**

Use `mcp__minio__upload_object` for each file in `context/{timestamp}/`. Store every object
under the `discovery/` prefix so downstream skills can reliably locate them:

| Local file | MinIO object |
|-----------|-------------|
| `context/{timestamp}/DISCOVERY_SUMMARY.md` | `discovery/DISCOVERY_SUMMARY.md` |
| `context/{timestamp}/ARCHITECTURE_INVENTORY.md` | `discovery/ARCHITECTURE_INVENTORY.md` |
| `context/{timestamp}/DATABASE_INVENTORY.md` | `discovery/DATABASE_INVENTORY.md` |
| `context/{timestamp}/DATABASE_SUMMARY.md` | `discovery/DATABASE_SUMMARY.md` |
| `context/{timestamp}/BUSINESS_RULES.md` | `discovery/BUSINESS_RULES.md` |
| `context/{timestamp}/INTEGRATIONS.md` | `discovery/INTEGRATIONS.md` |
| `context/{timestamp}/DEPENDENCY_MAP.md` | `discovery/DEPENDENCY_MAP.md` |
| `context/{timestamp}/discovery.json` | `discovery/discovery.json` |

Use `contentType: "text/markdown"` for `.md` files and `contentType: "application/json"` for `.json`.

**11.4 — Report results**

After all uploads complete, print a summary:
```
✅ Run artifacts saved to: context/{timestamp}/
✅ Uploaded 8 files to MinIO bucket "{appName}" under prefix "discovery/"
  ✅ discovery/DISCOVERY_SUMMARY.md
  ✅ discovery/ARCHITECTURE_INVENTORY.md
  ✅ discovery/DATABASE_INVENTORY.md
  ✅ discovery/DATABASE_SUMMARY.md
  ✅ discovery/BUSINESS_RULES.md
  ✅ discovery/INTEGRATIONS.md
  ✅ discovery/DEPENDENCY_MAP.md
  ✅ discovery/discovery.json
```
For any failed upload: `❌ discovery/{filename} — {error}` — log and continue; do not fail the overall discovery.

---

## Rust profile

Applies when the language is Rust. Java/.NET grep patterns above do not apply; use these.

### Precise index first (required)

Names in Rust are resolved by types, traits and macros, so text search (`grep`,
tree-sitter based indexes) misses functions passed as values, calls written as
`name::<T>(...)`, trait methods and macro-generated items. Calls, references and
trait implementations come from a **rust-analyzer index of the exact revision being
analysed**:

- If the workspace provides one (for example `tools/bin/semantic-index`), use it:
  `refs <name>` for every use with the enclosing function, `impls <Trait>` for
  implementations, `sql` for anything else. Otherwise export SCIP yourself with
  `rust-analyzer scip <crate-root>` and query that.
- **Before Step 2, check the index is built for the revision of the source tree**
  (for example `tools/bin/snapshot status`). If it is stale or missing, stop and
  report it, or rebuild it if the workspace allows; never analyse with a stale index.
  Record the revision in `application.revision`. Check again at the end: if the tree
  moved during the run, the run is invalid.
- Text search stays useful to locate files and declarations; a "zero callers" answer
  from it proves nothing.

### Mapping

| Discovery concept | Rust |
|---|---|
| Package | crate plus module path joined with dots: `pst_writer.import.mbox` (crate name as in code: `pst-writer` → `pst_writer`); every `mod`, file or inline, is a package |
| Class | `struct`, `enum`, `union`; `trait` → `classType: Interface`; error type with `impl std::error::Error` → `Exception`; a module holding free functions, `static` or `const` → a `Module` class with the module FQN as owner |
| Method | `fn` in `impl` blocks and free functions (owner: the `Module` class). Signature: owner FQN, name and parameters as declared: `pst_writer.session.PstWriter.create(path: impl AsRef<Path>) -> WriterResult<Self>` |
| Trait method implementation | trait name inside the FQN: `pst_writer.error.WriterError.<Display>.fmt(...)`, otherwise `fmt` of `Display` and `Debug` collide |
| `dependencies.type` | `use` → `uses`; `impl Trait for Type` → `implements`; supertrait `trait A: B` → `extends`; struct field type → `uses` with `strength` counted per field |
| `methodCalls.dispatch` | plain call → `direct`; through `dyn Trait` or a generic bound → `interface` (target: the trait method); function or closure handed to another call → `callback`; `thread::spawn`, rayon, async task → `task` |
| Function passed as a value | `functionReferences[]`: `map(parse)`, `and_then(Result::ok)`, `on_click(handler)`; the target is the function (internal `Method` or `ExternalFunction`), never its package |
| Macros | `macro_rules!` → a `Method` of the module with `kind: "macro"`; code generated by a macro only if the precise index resolved it, marked as generated |
| Entry points | `fn main` of every `bin` target, clap subcommands (`#[derive(Subcommand)]` variant → handler), `build.rs` (`build-script`), GUI event handlers, exported plugin functions |

### Step patterns

- **Step 3 (layers):** Rust has no stereotype annotations. Derive the role from the
  module and type: public API types of a library crate, CLI handlers, storage adapters
  (`std::fs`, database crates), domain types. Record what the classification is based on.
- **Step 3b (endpoints):** web frameworks — `#[get(` / `#[post(` (actix, rocket),
  `Router::new().route(` (axum), `warp::path`; gRPC — `#[tonic::async_trait]` service impls.
- **Step 5 (dependencies):** `^use (crate|super|self)::`, `^use <other_crate>::`; crate
  graph from `Cargo.toml` path and workspace dependencies.
- **Step 6 (integrations):** HTTP clients `reqwest|hyper|ureq`; gRPC `tonic`; processes
  `Command::new`; FFI `extern "C"`, `#[link`; messaging `rdkafka|lapin|async_nats`.
- **Step 6b (environment):** `std::env::var|env::var_os|env!\(|option_env!\(`, config files read at runtime.
- **Step 7 (data stores):** relational — `sqlx::query|diesel::|rusqlite|sea_orm|postgres::|tokio_postgres`,
  migrations (`migrations/*.sql`), `CREATE TABLE` in string literals; vector —
  `lancedb::|lance::|qdrant_client|usearch|hnsw|sqlite_vec`, with `arrow_schema` fields
  for the vector column and dimension; full-text — `tantivy::schema|SchemaBuilder|add_text_field`;
  key-value — `redb|sled|heed|rocksdb`; embeddings — `ort::|tokenizers::|candle_|fastembed`
  (record the model as a technology). Stores behind a Cargo feature: record the feature
  in `enabledBy`; check the precise index was built with that feature, otherwise say the
  store's code was not resolved. Plain files the program reads or writes go to
  `integrations[]` with `protocol: "file"`.
- **Technologies:** `versionSpec` from `Cargo.toml` (`"1"`, `"0.4"`), `version` from
  `Cargo.lock` (`1.0.228`). A path dependency inside the repository is a `Package`
  dependency, not a technology.

---

## JSON Contract

```jsonc
{
  "application": {
    "name": "string",
    "language": "Java | .NET | Rust",
    "revision": "string (VCS commit the analysis was made on)",
    "totalLOC": 0,
    "architecturalStyles": ["string"],
    "requestFlow": ["string"],
    "architectureRisks": ["string"],
    "designRisks": ["string"]
  },
  "technologies": [
    {
      "name": "string", "category": "framework | library | database | messaging",
      "version": "string (resolved version actually built: Cargo.lock, resolved Maven/NuGet version)",
      "versionSpec": "string (requirement as declared: Cargo.toml, pom.xml, csproj)"
    }
  ],
  "packages": [
    { "fullyQualifiedName": "string", "name": "string", "type": "domain | infrastructure | api | config" }
  ],
  "classes": [
    {
      "fullyQualifiedName": "string",
      "name": "string",
      "package": "string",
      "classType": "Controller | ServiceClass | RepositoryClass | DomainEntity | DTO | Configuration | Interface | Exception | Module | Unknown",
      "description": "string",
      "linesOfCode": 0,
      "numberOfMethods": 0,
      "methods": ["string"],
      "externalDependencies": ["string"],
      "businessRules": ["BR-SVC-NNN"]
    }
  ],
  "methods": [
    {
      "signature": "string (FQN-qualified, e.g. com.bank.Account.debit(double); Rust: see Rust profile)",
      "name": "string",
      "classFqn": "string",
      "description": "string",
      "businessRules": ["BR-SVC-NNN"]
    }
  ],
  "apiEndpoints": [
    {
      "path": "string (e.g. /api/v1/orders/{id})",
      "httpMethod": "GET | POST | PUT | PATCH | DELETE",
      "handlerMethod": "string (FQN-qualified method signature)",
      "controllerFqn": "string",
      "summary": "string (from Javadoc/swagger annotation if present)"
    }
  ],
  "businessRules": [
    {
      "ruleId": "BR-{SVC}-{NNN} (e.g. BR-ORD-001)",
      "description": "string",
      "enforcedByMethod": "string (FQN-qualified method signature)",
      "classFqn": "string",
      "ruleType": "validation | invariant | calculation | policy"
    }
  ],
  "messagingTopics": [
    {
      "name": "string (literal topic name, e.g. order-created)",
      "type": "publish | subscribe",
      "classFqn": "string",
      "protocol": "Kafka"
    }
  ],
  "messagingQueues": [
    {
      "name": "string (literal queue name)",
      "type": "publish | subscribe",
      "classFqn": "string",
      "protocol": "RabbitMQ | SQS | JMS | ServiceBus"
    }
  ],
  "environmentVariables": [
    {
      "name": "string (e.g. DATABASE_URL)",
      "defaultValue": "string | null",
      "classFqn": "string",
      "required": true
    }
  ],
  "dataStores": [
    {
      "name": "string (e.g. semantic-vectors, search-index, settings-db)",
      "kind": "relational | vector | full-text | key-value | file",
      "engine": "string (e.g. LanceDB 0.33, Tantivy, SQLite via rusqlite)",
      "location": "string (path pattern, URL or config key)",
      "schema": "object (see Step 7 table: fields, vector dimension and metric, analyzers, tables)",
      "derivedFrom": "string | null (source data an index or embedding store is built from)",
      "enabledBy": "string | null (feature flag or configuration)",
      "writers": ["classFqn"], "readers": ["classFqn"],
      "evidence": ["path:line"]
    }
  ],
  "tables": [{ "name": "string", "dataStore": "string | null (dataStores[].name)" }],
  "columns": [
    { "fullyQualifiedName": "TABLE.column", "name": "string", "tableName": "string", "dataType": "string" }
  ],
  "dependencies": [
    {
      "fromFqn": "string", "toFqn": "string",
      "fromType": "Class | Package", "toType": "Class | Package",
      "type": "uses | extends | implements", "strength": 1
    }
  ],
  "methodCalls": [
    {
      "fromSignature": "string", "toSignature": "string",
      "dispatch": "direct | interface | callback | task (see Rust profile; default direct)",
      "evidence": ["path:line"]
    }
  ],
  "functionReferences": [
    {
      "fromSignature": "string (method in which the function is passed as a value)",
      "toSignature": "string (the function passed; an external one gets external: true)",
      "external": false,
      "evidence": ["path:line"]
    }
  ],
  "entryPoints": [
    { "signature": "string", "kind": "main | cli-subcommand | build-script | event-handler | plugin-export", "evidence": ["path:line"] }
  ],
  "externalCalls": [
    { "fromSignature": "string", "package": "string", "externalClass": "string", "externalMethod": "string" }
  ],
  "databaseAccess": [
    { "classFqn": "string", "tableName": "string", "accessType": "READ | WRITE | READ_WRITE", "operations": ["string"], "frequency": "low | medium | high" }
  ],
  "foreignKeys": [
    { "fromTable": "string", "toTable": "string", "column": "string", "references": "string", "onDelete": "string" }
  ],
  "storedProcedures": [
    { "name": "string", "description": "string", "accessesTables": ["string"] }
  ],
  "designPatterns": [
    { "name": "string", "description": "string", "classes": ["string"] }
  ],
  "capabilities": [
    { "name": "string", "description": "string", "classes": ["string"] }
  ],
  "boundedContexts": [
    {
      "name": "string", "description": "string",
      "components": ["string"], "methods": ["string"],
      "ownedTables": ["string"],
      "totalScore": 0.0, "recommendation": "EXCELLENT | GOOD | CONSIDER", "priority": 1
    }
  ],
  "integrations": [
    { "from": "string", "to": "string", "type": "sync | async", "protocol": "REST | gRPC | MQ | DB | in-process | file | process | os", "purpose": "string", "frequency": "low | medium | high" }
  ]
}
```

---

## Phase 2: Neo4j Graph Load (Optional)

Only run if the user confirmed Phase 2 in Step 1, and `context/discovery.json` exists.

### Graph Node Labels

`Application`, `Package`, `Class`, `Method`, `Table`, `Column`,
`BoundedContext`, `Technology`, `StoredProcedure`, `DesignPattern`, `Capability`,
`ExternalFunction` (a function outside the analysed code that is passed as a value),
`DataStore` (relational, vector, full-text, key-value or file store)

### Graph Relationships

| Relationship | From → To | Notes |
|---|---|---|
| `CONTAINS` | App→Package, Package→Class, Class→Method, BC→Class, BC→Method | Structural nesting |
| `DEPENDS_ON` | Class→Class, Class→Package | Dependencies |
| `INVOKES` | Method→Method | Method calls |
| `INVOKES_EXTERNAL` | Method→Package | External calls |
| `PASSES_FUNCTION` | Method→Method, Method→ExternalFunction | A function passed as a value (callback, `map(f)`, `and_then(Result::ok)`); `dispatch` stays on the call that receives it |
| `ENTRY_POINT` | Application→Method | `main`, CLI subcommand, build script, event handler |
| `READS_FROM` / `WRITES_TO` | Class→Table | Data access |
| `FOREIGN_KEY` | Table→Table | Schema FK |
| `ACCESSES` | StoredProcedure→Table | Proc data access |
| `EXHIBITS` | Class→DesignPattern | Design pattern |
| `REALIZED_BY` | Capability→Class | Capability realisation |
| `OWNS_DATA` | BC→Table, BC→DataStore | Data ownership |
| `READS_FROM` / `WRITES_TO` | Class→DataStore | Data store access (same names as for tables) |
| `HAS_TABLE` | DataStore→Table | Tables of a relational store |
| `DERIVED_FROM` | DataStore→DataStore | An index or embedding store built from another store |
| `INTEGRATES_WITH` | BC→BC | Integration edge |
| `USES` | App→Technology | Tech stack |

### Load Steps

For each section of `discovery.json`, use `mcp__neo4j-mcp__write-cypher` with `MERGE` (never `CREATE`).
Pass `$app` and `$runId` with every query (see Operating Rules); batch rows with
`UNWIND $rows AS row` rather than one call per record.

After the load, count what was written and report it with the pair:
```cypher
MATCH (n {app: $app, runId: $runId}) UNWIND labels(n) AS label
RETURN label, count(*) AS total ORDER BY label
```

**Application node:**
```cypher
MERGE (a:Application {app: $app, runId: $runId, name: $name})
SET a.language = $language, a.totalLOC = $totalLOC, a.revision = $revision
```

**Technology node + link to Application:**
```cypher
MERGE (t:Technology {app: $app, runId: $runId, name: $name})
SET t.category = $category, t.version = $version, t.versionSpec = $versionSpec
WITH t
MATCH (a:Application {app: $app, runId: $runId, name: $appName})
MERGE (a)-[:USES]->(t)
```

**Package node + link to Application:**
```cypher
MERGE (p:Package {app: $app, runId: $runId, fullyQualifiedName: $fqn})
SET p.name = $name, p.type = $type
WITH p
MATCH (a:Application {app: $app, runId: $runId, name: $appName})
MERGE (a)-[:CONTAINS]->(p)
```

**Class node + link to Package (now includes `classType`):**
```cypher
MERGE (c:Class {app: $app, runId: $runId, fullyQualifiedName: $fqn})
SET c.name = $name, c.package = $package,
    c.classType = $classType,
    c.description = $description, c.linesOfCode = $linesOfCode,
    c.numberOfMethods = $numberOfMethods,
    c.businessRules = $businessRules,
    c.externalDependencies = $externalDependencies
WITH c
MATCH (p:Package {app: $app, runId: $runId, fullyQualifiedName: $packageFqn})
MERGE (p)-[:CONTAINS]->(c)
```

**APIEndpoint node + `exposes` edge from Class:**
```cypher
MERGE (ep:APIEndpoint {app: $app, runId: $runId, handlerMethod: $handlerMethod})
SET ep.path = $path, ep.httpMethod = $httpMethod,
    ep.controllerFqn = $controllerFqn, ep.summary = $summary
WITH ep
MATCH (c:Class {app: $app, runId: $runId, fullyQualifiedName: $controllerFqn})
MERGE (c)-[:exposes]->(ep)
MERGE (ep)-[:handled_by]->(c)
```

**BusinessRule node + `governed_by` edge from BusinessCapability:**
```cypher
MERGE (br:BusinessRule {app: $app, runId: $runId, ruleId: $ruleId})
SET br.description = $description,
    br.ruleType = $ruleType,
    br.classFqn = $classFqn,
    br.enforcedByMethod = $enforcedByMethod
WITH br
MATCH (m:Method {app: $app, runId: $runId, signature: $enforcedByMethod})
MERGE (m)-[:ENFORCES]->(br)
```

**KafkaTopic node + `publishes`/`consumes` edge from Class:**
```cypher
MERGE (kt:KafkaTopic {app: $app, runId: $runId, name: $name})
SET kt.protocol = $protocol
WITH kt
MATCH (c:Class {app: $app, runId: $runId, fullyQualifiedName: $classFqn})
FOREACH (_ IN CASE $type WHEN 'publish'   THEN [1] ELSE [] END | MERGE (c)-[:publishes]->(kt))
FOREACH (_ IN CASE $type WHEN 'subscribe' THEN [1] ELSE [] END | MERGE (c)-[:consumes]->(kt))
```

**MQQueue node + `publishes`/`consumes` edge from Class:**
```cypher
MERGE (q:MQQueue {app: $app, runId: $runId, name: $name})
SET q.protocol = $protocol
WITH q
MATCH (c:Class {app: $app, runId: $runId, fullyQualifiedName: $classFqn})
FOREACH (_ IN CASE $type WHEN 'publish'   THEN [1] ELSE [] END | MERGE (c)-[:publishes]->(q))
FOREACH (_ IN CASE $type WHEN 'subscribe' THEN [1] ELSE [] END | MERGE (c)-[:consumes]->(q))
```

**EnvironmentVariable node + reference edge from Class:**
```cypher
MERGE (ev:EnvironmentVariable {app: $app, runId: $runId, name: $name})
SET ev.defaultValue = $defaultValue, ev.required = $required
WITH ev
MATCH (c:Class {app: $app, runId: $runId, fullyQualifiedName: $classFqn})
MERGE (c)-[:references_env]->(ev)
```

**Method node + link to Class:**
```cypher
MERGE (m:Method {app: $app, runId: $runId, signature: $signature})
SET m.name = $name, m.classFqn = $classFqn,
    m.description = $description,
    m.businessRules = $businessRules
WITH m
MATCH (c:Class {app: $app, runId: $runId, fullyQualifiedName: $classFqn})
MERGE (c)-[:CONTAINS]->(m)
```

**DataStore node + access edges:**
```cypher
MERGE (ds:DataStore {app: $app, runId: $runId, name: $name})
SET ds.kind = $kind, ds.engine = $engine, ds.location = $location,
    ds.schema = $schemaJson, ds.enabledBy = $enabledBy, ds.evidence = $evidence
WITH ds
UNWIND $writers AS fqn
  MATCH (c:Class {app: $app, runId: $runId, fullyQualifiedName: fqn})
  MERGE (c)-[w:WRITES_TO]->(ds) SET w.app = $app, w.runId = $runId
```
Run the same with `$readers` and `READS_FROM`. `schema` is stored as a JSON string
(`$schemaJson`): Neo4j properties cannot hold nested maps. Link tables of a relational
store with `MERGE (ds)-[:HAS_TABLE]->(t)`, and a derived store with
`MERGE (index)-[:DERIVED_FROM]->(source)`.

**Table node:**
```cypher
MERGE (t:Table {app: $app, runId: $runId, name: $name})
```

**Column node + link to Table:**
```cypher
MERGE (col:Column {app: $app, runId: $runId, fullyQualifiedName: $fqn})
SET col.name = $name, col.tableName = $tableName, col.dataType = $dataType
WITH col
MATCH (t:Table {app: $app, runId: $runId, name: $tableName})
MERGE (t)-[:HAS_COLUMN]->(col)
```

**DEPENDS_ON edge (Class → Class):**
```cypher
MATCH (from:Class {app: $app, runId: $runId, fullyQualifiedName: $fromFqn})
MATCH (to:Class {app: $app, runId: $runId, fullyQualifiedName: $toFqn})
MERGE (from)-[r:DEPENDS_ON]->(to)
SET r.type = $type, r.strength = $strength
```

**INVOKES edge (Method → Method):**
```cypher
MATCH (from:Method {app: $app, runId: $runId, signature: $fromSignature})
MATCH (to:Method {app: $app, runId: $runId, signature: $toSignature})
MERGE (from)-[r:INVOKES]->(to)
SET r.app = $app, r.runId = $runId, r.dispatch = coalesce($dispatch, 'direct'), r.evidence = $evidence
```

**PASSES_FUNCTION edge (Method → Method or ExternalFunction):**
```cypher
MATCH (from:Method {app: $app, runId: $runId, signature: $fromSignature})
CALL {
  WITH from
  OPTIONAL MATCH (to:Method {app: $app, runId: $runId, signature: $toSignature})
  RETURN to
}
WITH from, to
FOREACH (_ IN CASE WHEN to IS NOT NULL THEN [1] ELSE [] END |
  MERGE (from)-[r:PASSES_FUNCTION]->(to) SET r.app = $app, r.runId = $runId, r.evidence = $evidence)
FOREACH (_ IN CASE WHEN to IS NULL THEN [1] ELSE [] END |
  MERGE (ext:ExternalFunction {app: $app, runId: $runId, fullyQualifiedName: $toSignature})
  MERGE (from)-[r:PASSES_FUNCTION]->(ext) SET r.app = $app, r.runId = $runId, r.evidence = $evidence)
```
The target is always a function, never a package: `Result::ok` becomes
`ExternalFunction {fullyQualifiedName: "core::result::Result::ok"}`.

**ENTRY_POINT edge (Application → Method):**
```cypher
MATCH (a:Application {app: $app, runId: $runId, name: $appName})
MATCH (m:Method {app: $app, runId: $runId, signature: $signature})
MERGE (a)-[r:ENTRY_POINT]->(m)
SET r.app = $app, r.runId = $runId, r.kind = $kind, r.evidence = $evidence
```

**INVOKES_EXTERNAL edge (Method → Package):**
```cypher
MATCH (m:Method {app: $app, runId: $runId, signature: $fromSignature})
MERGE (p:Package {app: $app, runId: $runId, fullyQualifiedName: $externalPackage})
  ON CREATE SET p.name = $externalClass
MERGE (m)-[:INVOKES_EXTERNAL]->(p)
```

**READS_FROM / WRITES_TO edge (Class → Table):**
```cypher
MATCH (c:Class {app: $app, runId: $runId, fullyQualifiedName: $classFqn})
MATCH (t:Table {app: $app, runId: $runId, name: $tableName})
FOREACH (_ IN CASE $accessType WHEN 'READ'       THEN [1] ELSE [] END |
  MERGE (c)-[:READS_FROM]->(t)
)
FOREACH (_ IN CASE $accessType WHEN 'WRITE'      THEN [1] ELSE [] END |
  MERGE (c)-[:WRITES_TO]->(t)
)
FOREACH (_ IN CASE $accessType WHEN 'READ_WRITE' THEN [1] ELSE [] END |
  MERGE (c)-[:READS_FROM]->(t)
  MERGE (c)-[:WRITES_TO]->(t)
)
```

**FOREIGN_KEY edge (Table → Table):**
```cypher
MATCH (from:Table {app: $app, runId: $runId, name: $fromTable})
MATCH (to:Table {app: $app, runId: $runId, name: $toTable})
MERGE (from)-[r:FOREIGN_KEY {column: $column}]->(to)
SET r.references = $references, r.onDelete = $onDelete
```

**BoundedContext node + OWNS_DATA edges:**
```cypher
MERGE (bc:BoundedContext {app: $app, runId: $runId, name: $name})
SET bc.description = $description, bc.totalScore = $totalScore,
    bc.recommendation = $recommendation, bc.priority = $priority
WITH bc
UNWIND $ownedTables AS tableName
  MATCH (t:Table {app: $app, runId: $runId, name: tableName})
  MERGE (bc)-[:OWNS_DATA]->(t)
```

**DesignPattern node + EXHIBITS edge:**
```cypher
MERGE (dp:DesignPattern {app: $app, runId: $runId, name: $name})
SET dp.description = $description
WITH dp
UNWIND $classes AS fqn
  MATCH (c:Class {app: $app, runId: $runId, fullyQualifiedName: fqn})
  MERGE (c)-[:EXHIBITS]->(dp)
```

**Capability node + REALIZED_BY edge:**
```cypher
MERGE (cap:Capability {app: $app, runId: $runId, name: $name})
SET cap.description = $description
WITH cap
UNWIND $classes AS fqn
  MATCH (c:Class {app: $app, runId: $runId, fullyQualifiedName: fqn})
  MERGE (cap)-[:REALIZED_BY]->(c)
```

Load order: Application → Technologies → Packages → Classes → Methods → Tables → Columns →
DataStores → Dependencies → MethodCalls → FunctionReferences → EntryPoints → ExternalCalls → DatabaseAccess → ForeignKeys →
StoredProcedures → DesignPatterns → Capabilities → BoundedContexts → Integrations →
APIEndpoints → BusinessRules → KafkaTopics → MQQueues → EnvironmentVariables.

---

## Limitations (State at End of Phase 1)

- Dynamic dispatch and reflection-based calls will not appear in the dependency graph.
- Runtime-only integrations (feature flags, A/B configs) are not captured.
- LOC counts exclude generated code; actual complexity may differ.
- Stored procedures discovered only if `.sql` files are present in the repo.
- .NET analysis assumes standard EF Core patterns; Dapper/ADO.NET queries require manual review.
- Rust: the target of a call through `dyn Trait` or a generic bound is the trait method;
  its implementations are listed only as candidates (`dispatch: interface`). Methods
  generated by `derive` and by macros, implicit calls (`Drop`, `Deref`, operator traits,
  `?` conversions) and code under `cfg` conditions not enabled for the index are not in
  the call graph unless the precise index resolved them. Name them in the coverage report.

