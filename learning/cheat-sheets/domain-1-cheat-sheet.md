# Domain 1 — AI Data Cloud Features and Architecture
## Quick-reference cheat sheet

Use this as a last-minute revision aid alongside the full lesson file. It is a compact summary, not a replacement for the complete notes or official exam guide.

## 1. Architecture

| Layer | Responsibility | Remember |
|---|---|---|
| Database storage | Persistent table data in managed micro-partitions | Independent of warehouse lifecycle |
| Query processing | Virtual warehouses execute compute workloads | Resize, suspend, resume, scale clusters |
| Cloud Services | Authentication, access control, metadata, parsing, optimization, coordination | Management/control plane |

Query path: submit SQL → authenticate/authorize → parse/optimize → metadata/pruning → warehouse executes if required → return results. An eligible persisted result-cache hit can avoid warehouse execution.

## 2. Virtual warehouses

- Warehouse = compute, not persistent storage.
- Vertical scaling = resize a cluster (X-Small through 6X-Large).
- Horizontal scaling = multi-cluster warehouse; improves concurrency/queueing, not automatically single-query speed.
- AUTO_SUSPEND suspends idle compute; AUTO_RESUME resumes on demand.
- Standard scaling policy favors responsiveness; Economy favors utilization/cost.
- Warehouse size is compute per cluster; cluster count is number of clusters.
- Snowflake does not publish a universal fixed physical node count per size. Do not invent one.

### Gen1 Standard warehouse credits — one cluster, full hour

| Size | Relative compute | Credits/hour |
|---|---:|---:|
| X-Small | 1× | 1 |
| Small | 2× | 2 |
| Medium | 4× | 4 |
| Large | 8× | 8 |
| X-Large | 16× | 16 |
| 2X-Large | 32× | 32 |
| 3X-Large | 64× | 64 |
| 4X-Large | 128× | 128 |
| 5X-Large | 256× | 256 |
| 6X-Large | 512× | 512 |

These are Gen1 Standard reference rates, not universal across all warehouse generations/types. Billing is per second with a 60-second minimum when compute is provisioned/resumed. Each active cluster contributes to usage.

## 3. Caching

| Cache | What it stores | Key distinction |
|---|---|---|
| Persisted query result cache | Eligible prior query results | May return result without warehouse execution |
| Warehouse data cache | Table data cached on warehouse compute | Suspension can discard local cache; cache may need warming |

Do not confuse result reuse with local warehouse data caching.

## 4. Micro-partitions and pruning

- Snowflake automatically stores table data in compressed, columnar micro-partitions.
- Typical micro-partition size is approximately 50–500 MB uncompressed.
- Metadata such as min/max values helps eliminate irrelevant partitions.
- Partition pruning reduces scanned data and often improves query efficiency.
- Clustering keys can improve locality for very large tables with recurring selective filters.
- Automatic Clustering consumes credits; don't add clustering keys without a workload-based reason.
- Lower overlap/depth is generally better for pruning.

Useful diagnostic:

    SELECT SYSTEM$CLUSTERING_INFORMATION(
      'DATABASE_NAME.SCHEMA_NAME.TABLE_NAME'
    );

Query Profile: inspect TableScan, partitions scanned versus total, bytes scanned, rows, operator time and expensive operators.

## 5. Databases, schemas, tables and views

Hierarchy: Organization → Account → Database → Schema → Objects.

Fully qualified object name: DATABASE.SCHEMA.OBJECT.

| Object | Key point |
|---|---|
| Permanent table | Standard persistence; Time Travel and Fail-safe eligibility |
| Transient table | No Fail-safe; reduced recovery protection |
| Temporary table | Session-scoped; disappears at session end |
| Standard view | Stores query definition, not a materialized copy of rows |
| Materialized view | Stores maintained results; additional storage/maintenance cost |
| External table | Queries data stored externally |
| Iceberg table | Open table format using external or Snowflake-managed catalog integration |

Data types: NUMBER/DECIMAL for exact numeric values; FLOAT for approximate values; VARCHAR, BOOLEAN, DATE, TIME, TIMESTAMP variants, BINARY, VARIANT, OBJECT, ARRAY and supported spatial types.

## 6. Semi-structured data

- VARIANT stores semi-structured values.
- OBJECT is key/value structure; ARRAY is ordered collection.
- Colon and path syntax accesses nested fields.
- FLATTEN expands arrays/objects into rows.
- PARSE_JSON parses JSON text; TRY_PARSE_JSON returns NULL on parse failure.

    SELECT payload:customer:id::NUMBER
    FROM events;

    SELECT f.value
    FROM events,
         LATERAL FLATTEN(INPUT => payload:items) f;

## 7. Tools and connectivity

| Tool | Purpose |
|---|---|
| Snowsight | Browser UI, worksheets, monitoring, administration |
| SnowSQL | Command-line SQL client |
| Snowflake CLI | Newer command-line developer/deployment tooling |
| Python Connector | Python application connectivity |
| JDBC / ODBC / .NET / Node.js | Application drivers |
| Snowpark | DataFrame APIs and processing in Snowflake |
| SnowCD | Connectivity diagnostics |

SnowSQL is a client, not the warehouse or database engine. Do not commit credentials, private keys or tokens.

## 8. Programmable and pipeline objects

| Object | Role |
|---|---|
| Sequence | Generates numeric values |
| UDF | Returns a value; scalar UDF returns one value per invocation |
| UDTF | Returns a table/result set |
| Stored procedure | Executes procedural logic; can perform operations |
| Stream | Change-tracking offset/bookmark on a source object |
| Task | Schedules or conditionally executes SQL/procedure logic |
| Pipe / Snowpipe | Defines continuous file loading with COPY INTO |

Stream reminders:
- Stream is not an independent table copy.
- SELECT does not consume the stream offset.
- Committed DML consuming the stream advances its offset.
- Updates can appear as DELETE + INSERT with metadata columns.
- SYSTEM$STREAM_HAS_DATA checks whether a stream has change data.

Task reminders:
- Newly created tasks are suspended until resumed.
- Tasks can use a warehouse or serverless compute.
- Task graphs support dependencies.

## 9. Modern platform concepts

- Cortex AI: SQL/Python AI capabilities such as sentiment, summarization, translation and embeddings; availability, permissions and costs vary by function/region.
- Snowflake ML: feature engineering, Feature Store, Model Registry, model training/inference and observability.
- Notebooks: interactive SQL/Python development.
- Streamlit in Snowflake: Python-based interactive data apps.
- Git integration: fetch retrieves remote repository updates; it does not commit or push changes by itself.
- Iceberg: open table format with data files, metadata, manifests and snapshots; distinguish Snowflake-managed versus external catalog arrangements.

## 10. High-value exam traps

1. Storage and compute are separate.
2. Multi-cluster helps concurrency, not necessarily one query's runtime.
3. Result cache and warehouse data cache are different.
4. Pruning avoids scanning irrelevant micro-partitions.
5. A standard view stores a definition; a materialized view stores maintained results.
6. Temporary is session-scoped; transient is not.
7. NUMBER is exact; FLOAT is approximate.
8. Stream is a change offset, not a second copy of the table.
9. SELECT from a stream does not consume it; committed DML can advance it.
10. A task is created suspended.
11. Snowpipe is continuous file ingestion; COPY INTO is the SQL load command.
12. Never assume a fixed physical node count for a warehouse size.

## 11. Quick SQL syntax bank

    SHOW WAREHOUSES;
    CREATE WAREHOUSE WH_XS WAREHOUSE_SIZE = XSMALL AUTO_SUSPEND = 60 AUTO_RESUME = TRUE;
    ALTER WAREHOUSE WH_XS SUSPEND;
    ALTER WAREHOUSE WH_XS RESUME;

    SHOW DATABASES;
    SHOW SCHEMAS;
    SHOW TABLES;

    SELECT SYSTEM$CLUSTERING_INFORMATION('DB.SCHEMA.TABLE');

    CREATE STREAM ORDERS_STREAM ON TABLE ORDERS;
    SELECT SYSTEM$STREAM_HAS_DATA('ORDERS_STREAM');

    CREATE TASK COUNT_TASK
      WAREHOUSE = WH_XS
      SCHEDULE = '5 MINUTE'
      AS INSERT INTO TARGET_TABLE SELECT COUNT(*) FROM SOURCE_TABLE;

    ALTER TASK COUNT_TASK RESUME;
    SHOW TASKS;
    SHOW PIPES;

## Full notes
See [Domain 1 complete learning record](../domain-1-ai-data-cloud-features-and-architecture.md).

**Assessment record:** Domain 1 final assessment passed — 29/30 (96.67%).