# Domain 1 — Snowflake AI Data Cloud Features and Architecture

**Status:** In progress  
**Current coverage:** Snowflake architecture; virtual warehouses; nodes and multi-cluster warehouses; micro-partitions and pruning.  
**Pending:** Continue the official COF-C03 objective checklist, diagnostics/Query Profile, remaining architecture and platform concepts, topic quizzes, and full domain assessment.

## 1. Domain learning checklist

We will validate each objective against the current COF-C03 exam guide before marking it complete. The notes below record concepts actually taught so far; they are not a claim that the entire domain is complete.

- [x] Snowflake's major architecture layers
- [x] Virtual warehouses and compute scaling fundamentals
- [x] Warehouse cache vs persisted query result cache
- [x] Nodes, clusters, and multi-cluster warehouse concept
- [x] Micro-partitions, metadata, and partition pruning
- [ ] Complete remaining Domain 1 objectives
- [ ] Query Profile and pruning diagnostics lab
- [ ] Domain-end assessment (90% target)

## 2. Topic 1 — Snowflake architecture

### 2.1 Three major layers

Snowflake architecture is commonly explained through three layers:

1. **Database storage:** Persistent data storage. Snowflake manages the underlying organization and optimization of stored data.
2. **Query processing:** Virtual warehouses provide compute resources to execute queries, load data, and perform supported processing.
3. **Cloud services:** Coordinates and manages the platform, including authentication, access control, metadata, query parsing/optimization, and transaction coordination.

### 2.2 Conceptual diagram

```text
                 Users / Applications
                         |
                 Snowsight / Drivers
                         |
                  Cloud Services
       (authentication, metadata, optimizer,
          access control, coordination)
                    /          \
                   /            \
          Virtual Warehouse   Metadata
             (Compute)        & Control
                  |
          Query execution
                  |
           Database Storage
        (persistent micro-partitions)
```

This is a conceptual view, not a physical deployment diagram. Cloud services coordinate work; warehouses execute compute; storage persists table data.

### 2.3 Query lifecycle — simplified

1. A user submits SQL through Snowsight, SnowSQL, or a driver.
2. Cloud services authenticate/authorize the request and parse and optimize the SQL.
3. The optimizer uses metadata to plan access to data.
4. A virtual warehouse executes the plan when compute is required.
5. Results are returned; eligible query results may be reused through the persisted result cache.

Not every query necessarily needs warehouse compute: a valid persisted result-cache hit can return a prior result without executing the query again.

### 2.4 Exam distinctions

| Component | Primary responsibility | Remember |
|---|---|---|
| Storage | Persistent table data | Independent of warehouse size |
| Virtual warehouse | Query/compute execution | Can be started, stopped, resized |
| Cloud services | Coordination and management | Authentication, metadata, optimization, access control |

**Exam traps**
- Do not say a virtual warehouse stores the permanent table data.
- Do not confuse Cloud Services with the compute layer.
- Compute can be suspended without deleting stored data.
- Result cache is not the same thing as a warehouse's local data cache.

### 2.5 Snowsight inspection starter

Run in a worksheet:

```sql
SELECT CURRENT_ACCOUNT(),
       CURRENT_REGION(),
       CURRENT_ROLE(),
       CURRENT_WAREHOUSE(),
       CURRENT_DATABASE(),
       CURRENT_SCHEMA();

SELECT CURRENT_VERSION();

SHOW WAREHOUSES;
SHOW DATABASES;
SHOW SCHEMAS;
```

### 2.6 SnowSQL connection and command starter

SnowSQL is a command-line client. A connection profile can be configured locally; do not commit credentials, private keys, tokens, or connection secrets to this repository.

Example interactive commands after connecting:

```sql
SELECT CURRENT_USER(), CURRENT_ROLE(), CURRENT_WAREHOUSE();
SHOW WAREHOUSES;
SELECT CURRENT_VERSION();
```

The SQL statements are the same whether submitted through Snowsight or SnowSQL. The client and connection setup differ.

### 2.7 Topic 1 quiz result

**Score: 5/5 (100%)** — passed the topic quiz.

## 3. Topic 2 — Virtual warehouses

### 3.1 What a virtual warehouse is

A virtual warehouse is a named compute resource used to execute queries and supported data-processing operations. It is separate from persistent database storage.

### 3.2 Warehouse sizing

Snowflake warehouse sizes include:

```text
X-Small → Small → Medium → Large → X-Large
         → 2X-Large → 3X-Large → 4X-Large
         → 5X-Large → 6X-Large
```

Moving to a larger size is **vertical scaling**: more compute capacity is allocated to a cluster. The exact performance improvement depends on workload, query shape, data volume, and bottlenecks; doubling size does not guarantee half the runtime.

### 3.3 Scaling dimensions

- **Vertical scaling:** Resize a warehouse to a larger or smaller size. This can help a query that can use additional compute.
- **Horizontal scaling / multi-cluster:** Configure multiple clusters in one multi-cluster warehouse. This primarily helps concurrency and queueing by allowing more workloads to run at once; it does not automatically make one query faster.

### 3.4 Nodes, clusters, and warehouses

Use this mental model:

```text
Virtual Warehouse
   |
   +-- Cluster 1
   |     +-- underlying compute nodes/resources
   |
   +-- Cluster 2 (when multi-cluster scales out)
         +-- underlying compute nodes/resources
```

- A **node** is an underlying compute machine/instance concept, with CPU and memory.
- A **cluster** is a group of compute resources working together.
- A **warehouse** is the Snowflake compute service/resource configured by the user.
- Do not assume a publicly fixed node count for each warehouse size. Snowflake abstracts the underlying infrastructure.

Multi-cluster warehouses are an Enterprise Edition capability. The configured min/max cluster count and scaling policy influence how clusters are added or removed.

### 3.5 Auto-suspend and auto-resume

- **AUTO_SUSPEND:** Automatically suspends an idle warehouse after the configured interval.
- **AUTO_RESUME:** Allows a suspended warehouse to start when a workload needs it.
- Suspending compute does not delete database data.
- Choose auto-suspend based on workload frequency and latency/cost needs; very short settings may cause repeated resume cycles.

### 3.6 Scaling policies

For multi-cluster warehouses:
- **Standard:** Prioritizes responsiveness to workload/concurrency demand.
- **Economy:** Prioritizes keeping clusters busy and can reduce credit consumption at the expense of waiting longer before adding clusters.

Know the trade-off: responsiveness versus utilization/cost.

### 3.7 Caching distinctions

| Cache | What it represents | Key point |
|---|---|---|
| Persisted query result cache | Reusable results from an eligible prior query | Can avoid warehouse compute for a cache hit |
| Warehouse data cache | Data cached on warehouse compute resources | Depends on warehouse/cache availability; suspension can affect it |

Do not treat these as the same cache. Result reuse has eligibility conditions; not every changed query can reuse a prior result.

### 3.8 Snowsight lab — create and inspect a warehouse

Use a role with permission to create warehouses. Review credit settings and account policies before running; suspend or drop lab resources when finished.

```sql
CREATE WAREHOUSE IF NOT EXISTS CERTIFICATION_WH
  WAREHOUSE_SIZE = 'XSMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

SHOW WAREHOUSES LIKE 'CERTIFICATION_WH';

ALTER WAREHOUSE CERTIFICATION_WH
  SET WAREHOUSE_SIZE = 'SMALL';

ALTER WAREHOUSE CERTIFICATION_WH SUSPEND;
ALTER WAREHOUSE CERTIFICATION_WH RESUME;

ALTER WAREHOUSE CERTIFICATION_WH SUSPEND;
```

To remove the lab warehouse when no longer needed:

```sql
DROP WAREHOUSE IF EXISTS CERTIFICATION_WH;
```

### 3.9 SnowSQL practice

After connecting with a role authorized to manage the warehouse, execute the same SQL statements from the terminal. SnowSQL is a client; warehouse behavior is server-side.

### 3.10 Topic 2 quiz status

**Pending — not submitted.** A six-question quiz was offered, but no answers were submitted. We must complete it before recording a score.

## 4. Supplementary clarification — nodes and multi-cluster

The learner completed a three-question clarification check on nodes and multi-cluster warehouses.

**Score: 3/3 (100%).**

Key reminder: multi-cluster scaling primarily addresses concurrency/queueing; resizing a warehouse addresses additional compute capacity for executing workloads. Neither guarantees a proportional speedup for every query.

## 5. Topic 3 — Micro-partitions, metadata, and pruning

### 5.1 Micro-partitions

Snowflake automatically divides table data into micro-partitions. They are:
- Immutable storage units managed by Snowflake.
- Columnar and compressed.
- Commonly around 50–500 MB of uncompressed data (typical range, not a user-configurable target).
- Created and maintained automatically as data is loaded or changed.

Users do not manually create or manage individual micro-partitions.

### 5.2 Metadata and pruning

Snowflake maintains metadata about micro-partitions, including value ranges such as minimum and maximum values for columns. The optimizer can use this metadata to skip partitions that cannot contain rows matching a filter.

```text
Table
 |
 +-- Micro-partition A: order_date min/max
 +-- Micro-partition B: order_date min/max
 +-- Micro-partition C: order_date min/max
                 |
       WHERE order_date = ...
                 |
       Metadata eliminates partitions
       that cannot match (pruning)
                 |
       Scan only candidate partitions
```

**Partition pruning** reduces the amount of data scanned. It is not the same as an index lookup; Snowflake uses micro-partition metadata and other optimization mechanisms.

### 5.3 Clustering

Clustering describes how data values are organized across micro-partitions. A well-clustered table for a frequently filtered column can improve pruning.

A **clustering key** is an expression (or set of expressions) chosen to influence clustering for a table. It is not required for every table. Consider it for large tables with workloads that repeatedly filter or join on suitable columns and where natural clustering is insufficient.

**Automatic Clustering** is a Snowflake-managed service that can reorganize micro-partitions to maintain the desired clustering for tables with clustering keys. It consumes credits; assess benefit against maintenance cost.

### 5.4 Lab — create and query sample orders

The e-commerce practice dataset includes customers, products, and orders. A small sample orders table was used for this lesson.

```sql
CREATE DATABASE IF NOT EXISTS CERTIFICATION_DB;
CREATE SCHEMA IF NOT EXISTS CERTIFICATION_DB.ECOMMERCE;

CREATE OR REPLACE TABLE CERTIFICATION_DB.ECOMMERCE.ORDERS (
  ORDER_ID NUMBER,
  CUSTOMER_ID NUMBER,
  PRODUCT_ID NUMBER,
  ORDER_DATE DATE,
  QUANTITY NUMBER,
  AMOUNT NUMBER(10,2)
);

INSERT INTO CERTIFICATION_DB.ECOMMERCE.ORDERS
  (ORDER_ID, CUSTOMER_ID, PRODUCT_ID, ORDER_DATE, QUANTITY, AMOUNT)
VALUES
  (1001, 1, 101, '2025-01-02', 1, 25.00),
  (1002, 2, 102, '2025-01-03', 2, 50.00),
  (1003, 3, 103, '2025-01-04', 1, 15.00),
  (1004, 4, 104, '2025-01-05', 3, 90.00),
  (1005, 5, 105, '2025-01-06', 1, 40.00),
  (1006, 1, 102, '2025-01-07', 2, 50.00),
  (1007, 2, 103, '2025-01-08', 1, 15.00),
  (1008, 3, 104, '2025-01-09', 2, 60.00);

SELECT *
FROM CERTIFICATION_DB.ECOMMERCE.ORDERS
WHERE ORDER_DATE >= '2025-01-05';
```

Inspect clustering information:

```sql
SELECT SYSTEM$CLUSTERING_INFORMATION(
  'CERTIFICATION_DB.ECOMMERCE.ORDERS'
);
```

This small sample is for learning syntax and behavior. It is too small to demonstrate meaningful production clustering benefits.

### 5.5 Topic 3 quiz result

**Score: 5/5 (100%)** — passed the topic quiz.

## 6. Domain 1 — must-remember summary (living draft)

This summary will be expanded and finalized only after all Domain 1 objectives and the domain assessment are complete.

- Storage persists data; virtual warehouses provide compute; Cloud Services coordinates and manages the platform.
- A warehouse can be suspended without deleting stored table data.
- Vertical scaling changes warehouse size; multi-cluster scaling adds clusters to help concurrency.
- Auto-suspend controls idle shutdown; auto-resume starts a suspended warehouse when needed.
- Persisted query result cache and warehouse data cache are different mechanisms.
- Snowflake automatically stores table data in immutable, compressed, columnar micro-partitions.
- Micro-partition metadata supports pruning; pruning skips partitions that cannot satisfy a predicate.
- Clustering keys are workload-dependent, not mandatory for every table.
- Automatic Clustering can maintain clustering and consumes credits.

## 7. Domain 1 — syntax cookbook (living draft)

### Account/session context

```sql
SELECT CURRENT_ACCOUNT(),
       CURRENT_REGION(),
       CURRENT_ROLE(),
       CURRENT_WAREHOUSE(),
       CURRENT_DATABASE(),
       CURRENT_SCHEMA(),
       CURRENT_VERSION();
```

### Inspect objects

```sql
SHOW DATABASES;
SHOW SCHEMAS;
SHOW TABLES;
SHOW WAREHOUSES;
DESCRIBE WAREHOUSE CERTIFICATION_WH;
```

### Create and manage a warehouse

```sql
CREATE WAREHOUSE IF NOT EXISTS my_wh
  WAREHOUSE_SIZE = 'XSMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

ALTER WAREHOUSE my_wh SET WAREHOUSE_SIZE = 'SMALL';
ALTER WAREHOUSE my_wh SUSPEND;
ALTER WAREHOUSE my_wh RESUME;
DROP WAREHOUSE IF EXISTS my_wh;
```

### Inspect clustering

```sql
SELECT SYSTEM$CLUSTERING_INFORMATION('DB_NAME.SCHEMA_NAME.TABLE_NAME');
```

## 8. Labs and completion record

| Lab | Interface | Status |
|---|---|---|
| Inspect account/session context and Snowflake objects | Snowsight / SnowSQL | Provided; execution confirmation pending |
| Create, resize, suspend, and resume a warehouse | Snowsight / SnowSQL | Provided; execution confirmation pending |
| Create/query e-commerce orders table | Snowsight | Provided; execution confirmation pending |
| Inspect clustering information | Snowsight | Provided; execution confirmation pending |
| Query Profile and pruning diagnosis | Snowsight | Not yet taught |

## 9. Domain-end assessment

**Not yet attempted.** We will run a fresh original exam-style assessment after finishing all Domain 1 objectives. Target: at least 90%, with explanations and remediation for every missed or guessed answer.
