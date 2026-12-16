# Domain 1 — Snowflake AI Data Cloud Features and Architecture

**Final assessment: PASSED — 29/30 (96.67%).** Set 1: 9/10; Set 2: 10/10; Set 3: 10/10.
**Learning sequence:** architecture → warehouses → micro-partitions → clustering and Query Profile → editions → database objects and data types → tools/connectivity/Snowpark → Cortex/ML/Notebooks/Streamlit/Git/Iceberg → programmable objects → streams/tasks/pipes.

## Contents and study order

1. Topics 1–10, in the order taught
2. Domain summary and syntax cookbook
3. Consolidated end-to-end capstone lab
4. Assessment results and remediation
5. Official references and coverage notes

> Exam alignment: This is the complete learning record for the topics taught in this preparation sequence. Some modern platform material may be supplementary depending on the current official COF-C03 study guide. Check the current official guide before the exam.

## 1. Domain learning checklist

We will validate each objective against the current COF-C03 exam guide before marking it complete. The notes below record concepts actually taught so far; they are not a claim that the entire domain is complete.

- [x] Snowflake's major architecture layers
- [x] Virtual warehouses and compute scaling fundamentals
- [x] Warehouse cache vs persisted query result cache
- [x] Nodes, clusters, and multi-cluster warehouse concept
- [x] Micro-partitions, metadata, and partition pruning
- [x] Snowflake editions and feature availability\n- [ ] Complete remaining Domain 1 objectives
- [x] Clustering depth, Query Profile concepts, and pruning diagnostics walkthrough
- [x] Domain-end assessment — 29/30 (96.67%)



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



### 2.8 Visual revision — architecture and query lifecycle

### 2.8.1 Snowflake's three-layer architecture

```text
             PEOPLE / APPLICATIONS
          Snowsight | SnowSQL | Drivers
                       |
                       v
        +-------------------------------+
        |         CLOUD SERVICES        |
        | Login/authentication          |
        | Access control and metadata   |
        | Query parsing and optimization|
        | Coordination                  |
        +-------------------------------+
                 |             |
          query plan       metadata
                 |             |
                 v             |
        +-------------------------------+
        |       VIRTUAL WAREHOUSE       |
        |       QUERY PROCESSING        |
        |  Compute cluster(s) execute   |
        |  SQL, DML, and supported work |
        +-------------------------------+
                       |
                 reads/writes
                       |
                       v
        +-------------------------------+
        |       DATABASE STORAGE       |
        | Compressed columnar data      |
        | Immutable micro-partitions    |
        +-------------------------------+
```

Remember: the diagram is conceptual. Cloud Services, compute, and storage are logically distinct layers; the platform manages their underlying infrastructure.

### 2.8.2 Query execution lifecycle

```text
Submit SQL
   |
   v
Authenticate and authorize
   |
   v
Parse SQL and build query plan
   |
   v
Optimizer uses metadata
   |
   +---- eligible persisted result cache hit? ---- Yes ---> Return result
   |                         |
   |                         No
   v
Warehouse executes query plan
   |
   v
Read required micro-partitions
   |
   v
Return result to client
```



### 2.9 Topic 1 knowledge check — questions, answers, and explanations

### Q1. Which Snowflake layer provides the compute resources that execute a SQL query?

A. Database storage  
B. Virtual warehouse  
C. Cloud Services  
D. Micro-partition metadata  

**Answer: B — Virtual warehouse.** The warehouse supplies compute for query execution. Cloud Services coordinates and optimizes requests; storage persists table data.

### Q2. A warehouse is suspended. What happens to permanent table data?

A. It is deleted  
B. It moves into the result cache  
C. It remains stored  
D. It is copied into Cloud Services  

**Answer: C — It remains stored.** Compute lifecycle and persistent storage lifecycle are separate.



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



### 3.12 Topic 2 knowledge check — questions, answers, and explanations

### Q3. What does changing a warehouse from X-Small to Large represent?

A. Scaling out by adding clusters  
B. Scaling up by increasing compute per cluster  
C. Increasing the number of databases  
D. Rebuilding micro-partitions  

**Answer: B — Scaling up.** Warehouse size controls compute resources available per cluster.

### Q4. What is the main purpose of a multi-cluster warehouse?

A. Make every individual query run on all clusters  
B. Increase concurrent workload capacity and reduce queueing  
C. Increase permanent storage  
D. Replace Cloud Services  

**Answer: B — Increase concurrency.** Multi-cluster warehouses can add clusters to handle concurrent workloads. They do not automatically parallelize one query across all clusters.

### Q5. Which statement about physical node counts is safest for the SnowPro Core exam?

A. Every X-Small always has exactly one node  
B. Every size doubles the physical node count in every cloud  
C. Snowflake publishes a fixed node count for each size and region  
D. Warehouse size describes compute resources per cluster; a fixed physical node count should not be assumed  

**Answer: D.** Snowflake documents compute sizing and credit rates, not a universal fixed node count for every warehouse size.

### Q6. For Gen1 Standard warehouses, how many credits per full hour does one X-Large cluster consume?

A. 4  
B. 8  
C. 16  
D. 32  

**Answer: C — 16 credits/hour.** The Gen1 Standard rate doubles at each successive size: X-Small 1, Small 2, Medium 4, Large 8, X-Large 16.

### Q7. Which cache can allow an eligible repeated query to return results without executing the query on a warehouse?

A. Persisted query result cache  
B. Warehouse local data cache only  
C. Micro-partition cache  
D. Automatic Clustering  

**Answer: A — Persisted query result cache.** It stores eligible query results for reuse subject to Snowflake's rules.

### Q10. Which statement about warehouse billing is correct for the documented Gen1 Standard rates?

A. A suspended warehouse continues consuming warehouse credits  
B. Billing is per second, with a 60-second minimum each time compute is provisioned/resumed  
C. All warehouse sizes cost one credit per hour  
D. Multi-cluster warehouses are billed only for one cluster regardless of active clusters  

**Answer: B.** Warehouse compute is billed while running; each active cluster contributes based on its size and runtime. A 60-second minimum applies when compute is provisioned.



## 4. Supplementary clarification — nodes and multi-cluster

The learner completed a three-question clarification check on nodes and multi-cluster warehouses.

**Score: 3/3 (100%).**

Key reminder: multi-cluster scaling primarily addresses concurrency/queueing; resizing a warehouse addresses additional compute capacity for executing workloads. Neither guarantees a proportional speedup for every query.



### 3.11 Warehouse sizes, compute scale, and credits

### 3.11.1 Standard Gen1 warehouse size reference

The following credit rates are for **Gen1 Standard warehouses**, for one running cluster, per full hour. They are a useful certification reference, not a universal price table for every warehouse generation/type/resource constraint. Snowflake's current documentation should be checked for the exact warehouse generation and configuration in use.

| Size | Relative compute scale* | Gen1 Standard credits/hour |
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

*Relative compute scale is a simplified doubling model compared with X-Small. It does **not** mean a published number of nodes, CPUs, or physical servers. Actual query speedup is workload-dependent.*

Snowflake documents warehouse size as the amount of compute resources available **per cluster**. Each successive size generally doubles the compute resources and Gen1 Standard credit rate. Billing is per second with a 60-second minimum each time compute is provisioned/resumed; multi-cluster cost also depends on how many clusters run and for how long.


### 3.11.2 Why there is no reliable public node-count chart

Do not memorize or invent a table such as “X-Small = N nodes, Small = 2N nodes.” Snowflake abstracts the underlying infrastructure and its official warehouse sizing documentation describes compute capacity and credits, not a fixed customer-visible node count for every size. Underlying implementation can vary by warehouse generation, cloud, region, and service configuration.

**Exam-safe answer:** warehouse size determines the compute resources available to each cluster. The documented size progression generally doubles compute capacity and credit consumption at each step. It does not give you a guaranteed physical node count.


### 3.11.3 Warehouse size versus cluster count

These are two different dimensions:

- **Size** = how much compute capacity is in each cluster.
- **Cluster count** = how many clusters the multi-cluster warehouse can run.

Conceptual illustration only — the boxes below represent clusters, not individual nodes:

```text
Single-cluster warehouse (X-Small)
+----------------------------------+
| Warehouse                        |
|   +--------------------------+   |
|   | Cluster 1                |   |
|   | X-Small compute capacity |   |
|   +--------------------------+   |
+----------------------------------+

Multi-cluster warehouse (X-Small, 3 active clusters)
+---------------------------------------------------+
| Warehouse                                         |
|  +----------------+ +----------------+ +--------+ |
|  | Cluster 1      | | Cluster 2      | |Cluster3| |
|  | X-Small        | | X-Small        | |X-Small | |
|  +----------------+ +----------------+ +--------+ |
+---------------------------------------------------+
```

A multi-cluster warehouse with three X-Small clusters is not the same as one X-Large cluster. The first provides more concurrent cluster capacity; the second provides a larger single cluster. Workload behavior determines which is useful.


### 3.11.4 Scale up versus scale out

```text
SCALE UP (vertical)                    SCALE OUT (horizontal)

Before: X-Small, 1 cluster             Before: X-Small, 1 cluster
       [ XS ]                                  [ XS ]

After:  X-Large, 1 cluster             After:  X-Small, multiple clusters
       [       XL       ]                    [ XS ] [ XS ] [ XS ]

Bigger single cluster                  More clusters to serve concurrency
May help a compute-heavy query         Helps concurrent workloads/queueing
Does not guarantee linear speedup      Does not automatically speed one query
```


### 3.11.5 Example cost calculation

For a Gen1 Standard X-Large warehouse, the documented rate is 16 credits per full hour for one cluster.

- One X-Large cluster for one hour: 16 credits.
- Two X-Large clusters for one hour: 32 credits.
- Three X-Large clusters for one hour: 48 credits.

This is a simplified full-hour calculation. Actual billing is per second after the 60-second minimum and depends on the actual running time of each cluster.


### 3.11.6 Useful warehouse SQL

```sql
-- Create a small standard warehouse
CREATE WAREHOUSE IF NOT EXISTS CERTIFICATION_WH
  WAREHOUSE_SIZE = XSMALL
  MIN_CLUSTER_COUNT = 1
  MAX_CLUSTER_COUNT = 1
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

-- Inspect configuration
SHOW WAREHOUSES LIKE 'CERTIFICATION_WH';
DESCRIBE WAREHOUSE CERTIFICATION_WH;

-- Scale up: change compute capacity per cluster
ALTER WAREHOUSE CERTIFICATION_WH
  SET WAREHOUSE_SIZE = XLARGE;

-- Scale back down
ALTER WAREHOUSE CERTIFICATION_WH
  SET WAREHOUSE_SIZE = XSMALL;

-- Suspend when finished
ALTER WAREHOUSE CERTIFICATION_WH SUSPEND;
```

Multi-cluster configuration example (requires an edition that supports multi-cluster warehouses and appropriate privileges):

```sql
CREATE WAREHOUSE IF NOT EXISTS CONCURRENCY_WH
  WAREHOUSE_SIZE = XSMALL
  MIN_CLUSTER_COUNT = 1
  MAX_CLUSTER_COUNT = 3
  SCALING_POLICY = STANDARD
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

-- Inspect and then suspend when the lab is complete
SHOW WAREHOUSES LIKE 'CONCURRENCY_WH';
ALTER WAREHOUSE CONCURRENCY_WH SUSPEND;
```

Do not run both examples blindly in a production account. Warehouse creation and multi-cluster operation can incur credits.




## 4. Topic 3 — Micro-partitions, metadata, and pruning

### 4.1 Micro-partitions

Snowflake automatically divides table data into micro-partitions. They are:
- Immutable storage units managed by Snowflake.
- Columnar and compressed.
- Commonly around 50–500 MB of uncompressed data (typical range, not a user-configurable target).
- Created and maintained automatically as data is loaded or changed.

Users do not manually create or manage individual micro-partitions.

### 4.2 Metadata and pruning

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

### 4.3 Clustering

Clustering describes how data values are organized across micro-partitions. A well-clustered table for a frequently filtered column can improve pruning.

A **clustering key** is an expression (or set of expressions) chosen to influence clustering for a table. It is not required for every table. Consider it for large tables with workloads that repeatedly filter or join on suitable columns and where natural clustering is insufficient.

**Automatic Clustering** is a Snowflake-managed service that can reorganize micro-partitions to maintain the desired clustering for tables with clustering keys. It consumes credits; assess benefit against maintenance cost.

### 4.4 Lab — create and query sample orders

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

### 4.5 Topic 3 quiz result

**Score: 5/5 (100%)** — passed the topic quiz.



### 4.6 Visual revision — micro-partition pruning

### 4.6 Micro-partition pruning

```text
ORDERS table
  |
  +-- MP-1: dates Jan 01–Jan 05
  +-- MP-2: dates Jan 06–Jan 10
  +-- MP-3: dates Jan 11–Jan 15
  +-- MP-4: dates Jan 16–Jan 20

Query: WHERE order_date = '2025-01-08'
  |
  v
Use partition metadata (min/max)
  |
  +-- MP-1 cannot match -> skip
  +-- MP-2 may match     -> scan
  +-- MP-3 cannot match -> skip
  +-- MP-4 cannot match -> skip
```

This is an illustrative example, not a promise that every table has neatly separated date ranges. Actual pruning depends on the table's data organization, predicates, and metadata.



### 4.6 Topic 3 knowledge check — questions, answers, and explanations

### Q8. What information helps Snowflake prune micro-partitions?

A. The user's browser history  
B. Micro-partition metadata such as column value ranges  
C. Warehouse name  
D. The number of roles in the account  

**Answer: B.** Metadata can show that a partition cannot contain values matching a predicate, allowing it to be skipped.

### Q9. Which statement about clustering keys is correct?

A. Every table must have one  
B. They are mandatory to enable micro-partitioning  
C. They can help improve pruning for suitable large-table workloads  
D. They define the number of warehouse nodes  

**Answer: C.** Clustering keys are workload-dependent and should be evaluated against maintenance cost.



## 4. Topic 4 — Clustering depth, Query Profile, and pruning diagnostics

### 4.1 Why clustering matters

Snowflake automatically organizes table data into micro-partitions. It records metadata about values in those micro-partitions and can use that metadata to skip partitions that cannot contain rows matching a query predicate.

Clustering becomes relevant when a large table's natural data organization does not support effective pruning for common query patterns. For example, if workloads frequently filter on ORDER_DATE, organizing data more effectively around ORDER_DATE can reduce the number of micro-partitions scanned.

A clustering key can influence data organization for suitable workloads. It is not a traditional row-level index and is not necessary for every table.

### 4.2 Clustering depth and overlap

Clustering depth is a measure of the overlap of micro-partition value ranges for the specified clustering columns.

Conceptual illustration:

```text
LOWER OVERLAP — generally better pruning potential

MP-1: [ 1 -------- 10 ]
MP-2:              [ 11 ------- 20 ]
MP-3:                           [ 21 ------- 30 ]

HIGHER OVERLAP — potentially more partitions scanned

MP-1: [ 1 ---------------------- 30 ]
MP-2:       [ 5 ---------------- 35 ]
MP-3:            [ 8 ------------------- 40 ]
```

- Lower clustering depth generally indicates less overlap.
- Higher clustering depth generally indicates more overlap.
- Depth is not the same as the number of micro-partitions.
- Lower depth does not guarantee every query will be faster.
- Choose clustering columns based on actual filter/join patterns and table characteristics.

### 4.3 Inspect clustering information

Snowsight and SnowSQL:

```sql
USE DATABASE CERTIFICATION_DB;
USE SCHEMA ECOMMERCE;

SELECT SYSTEM$CLUSTERING_INFORMATION(
  'ORDERS',
  '(ORDER_DATE)'
);

SELECT SYSTEM$CLUSTERING_INFORMATION(
  'ORDERS',
  '(CUSTOMER_ID, ORDER_DATE)'
);
```

The function returns clustering information, including depth and overlap details. Interpret the output in the context of table size, data distribution, and workload. The sample e-commerce table has only eight rows, so it is too small to demonstrate meaningful production clustering benefits.

### 4.4 Query Profile and pruning diagnostics

Query Profile in Snowsight shows the operators used to execute a query. For table scans, inspect:

- **Partitions scanned:** micro-partitions accessed by the scan.
- **Partitions total:** total micro-partitions considered by that scan.
- **Bytes scanned:** data read by the query.
- **Rows produced:** rows output by an operator.
- **Operator time:** where execution time is spent.

A useful diagnostic calculation is:

```text
Pruning ratio = 1 - (Partitions scanned / Partitions total)
```

Example: if a table scan accesses 100 of 1,000 partitions:

```text
1 - (100 / 1,000) = 0.90 = 90% not scanned
```

This is a diagnostic calculation, not an official Snowflake performance score. Always compare like-for-like queries and consider bytes scanned, rows returned, execution time, cache effects, and workload conditions.

### 4.5 Snowsight hands-on lab

Run a baseline query:

```sql
SELECT *
FROM CERTIFICATION_DB.ECOMMERCE.ORDERS
WHERE ORDER_DATE >= '2025-01-01'
  AND ORDER_DATE <  '2025-02-01';
```

Then:
1. Open Query History in Snowsight.
2. Select the query just executed.
3. Open Query Profile.
4. Locate the TableScan operator.
5. Record partitions scanned and partitions total.
6. Note bytes scanned and execution time.
7. Calculate the approximate pruning ratio using the formula above, where the scan exposes the required values.

The sample table is tiny, so this lab teaches where to inspect metrics; it is not a meaningful performance benchmark.

### 4.6 SnowSQL hands-on lab

```sql
USE WAREHOUSE CERTIFICATION_WH;
USE DATABASE CERTIFICATION_DB;
USE SCHEMA ECOMMERCE;

SELECT COUNT(*)
FROM ORDERS
WHERE ORDER_DATE >= '2025-01-01'
  AND ORDER_DATE <  '2025-02-01';

SELECT SYSTEM$CLUSTERING_INFORMATION(
  'ORDERS',
  '(ORDER_DATE)'
);

SELECT
  QUERY_ID,
  QUERY_TEXT,
  EXECUTION_STATUS,
  TOTAL_ELAPSED_TIME,
  BYTES_SCANNED
FROM TABLE(
  INFORMATION_SCHEMA.QUERY_HISTORY(
    END_TIME_RANGE_START => DATEADD('hour', -1, CURRENT_TIMESTAMP()),
    RESULT_LIMIT => 20
  )
)
ORDER BY START_TIME DESC;
```

Query Profile's graphical operator view is available in Snowsight. SnowSQL can submit SQL and query history statements, but it does not provide the same graphical profile visualization.

### 4.7 Exam traps and key takeaways

| Concept | Exam reminder |
|---|---|
| Clustering depth | Measures micro-partition overlap for clustering columns |
| Lower depth | Generally means less overlap and better pruning potential |
| Partition pruning | Skips partitions that cannot satisfy a predicate |
| Query Profile | Shows execution operators and scan statistics |
| Partitions scanned | Partitions accessed by a table scan |
| Partitions total | Total partitions in that table scan |
| Clustering key | Can help organize data for common access patterns; not an index |
| Automatic Clustering | Snowflake-managed reclustering for eligible clustered tables; consumes credits |

**Exam trap:** A clustering key does not create a traditional B-tree index. Snowflake uses micro-partition metadata and pruning. A clustering key also does not guarantee that every query will become faster.

### 4.8 Topic 4 quiz — questions, answers, and explanations

**Assessment result: 6/6 (100%) — passed.** All six answers were correct.

#### Q1. What does clustering depth primarily indicate?

A. Number of rows in a table  
B. Degree of micro-partition overlap  
C. Number of warehouse clusters  
D. Query execution time  

**Answer: B — Degree of micro-partition overlap.** Clustering depth indicates how much micro-partition value ranges overlap for the specified clustering columns.

#### Q2. Generally, which clustering depth is preferable?

A. Lower depth  
B. Higher depth  
C. Exactly 100  
D. Depth has no relationship to overlap  

**Answer: A — Lower depth.** Lower depth generally means less overlap and better pruning potential.

#### Q3. What does micro-partition pruning do?

A. Deletes unused partitions  
B. Skips partitions that cannot contain matching rows  
C. Resizes the warehouse  
D. Creates indexes  

**Answer: B — Skips partitions that cannot contain matching rows.** Snowflake uses micro-partition metadata to avoid scanning partitions that cannot satisfy a filter.

#### Q4. Which tool helps inspect query operators and partitions scanned?

A. COPY INTO  
B. Query Profile  
C. CREATE ROLE  
D. PUT  

**Answer: B — Query Profile.** Query Profile exposes the execution plan and operator-level statistics, including scan information.

#### Q5. A query scans 200 of 1,000 partitions. What percentage were pruned?

A. 20%  
B. 40%  
C. 80%  
D. 90%  

**Answer: C — 80%.** Pruned percentage = 1 − (200 / 1,000) = 80%.

#### Q6. Which statement about clustering keys is correct?

A. They create traditional B-tree indexes  
B. They guarantee every query becomes faster  
C. They can improve micro-partition organization for common filter patterns  
D. They replace virtual warehouses  

**Answer: C.** Clustering keys can improve pruning for suitable workloads, but they do not guarantee faster queries and can incur maintenance costs.

**Score: 6/6 (100%).** No remediation required for this topic.

### 4.9 Lab completion status

The Snowsight and SnowSQL instructions have been provided. Actual execution by the learner has not yet been confirmed; do not mark the labs as completed until confirmed.

---


## 5. Topic 5 — Snowflake editions and feature availability

### 5.1 Edition overview

Snowflake editions provide different levels of platform capabilities, security, availability, and isolation.

1. **Standard:** Core Snowflake platform capabilities and foundational security.
2. **Enterprise:** Adds advanced capabilities, including multi-cluster warehouses and selected performance features.
3. **Business Critical:** Adds enhanced security and data protection capabilities for sensitive workloads, plus business continuity features.
4. **Virtual Private Snowflake (VPS):** A separate Snowflake environment designed to provide a higher level of isolation.

This is an exam-oriented summary, not a complete feature entitlement matrix. Feature availability can have additional configuration, cloud, region, and account prerequisites. Verify the current Snowflake documentation for a specific feature.

### 5.2 Important edition distinctions

| Capability | Minimum edition commonly tested |
|---|---|
| Multi-cluster warehouses | Enterprise |
| Materialized views | Enterprise |
| Search Optimization Service | Enterprise |
| Query Acceleration Service | Enterprise |
| Enhanced security/data protection capabilities | Business Critical |
| Failover/failback capabilities | Business Critical |
| Separate isolated Snowflake environment | VPS |

Treat this as a focused study comparison, not a substitute for the current official feature matrix. Do not infer that every advanced feature has identical prerequisites.

### 5.3 Scenario-based understanding

- A workload needs multi-cluster warehouses for concurrency: Enterprise or higher.
- An organization needs enhanced protection for sensitive workloads: Business Critical or VPS, subject to applicable feature and compliance requirements.
- An organization needs a separate isolated Snowflake environment: VPS.
- A business continuity design requires failover/failback capabilities: Business Critical or VPS, with the appropriate replication/failover configuration.

### 5.4 Conceptual edition progression

```text
Standard
   |
   | Adds advanced enterprise features
   v
Enterprise
   |
   | Adds enhanced protection and
   | business continuity capabilities
   v
Business Critical
   |
   | Separate isolated environment
   v
Virtual Private Snowflake (VPS)
```

This is a conceptual comparison of capabilities, not an automatic account-upgrade process.

### 5.5 Snowsight hands-on lab — identify account edition

Inspect account information in Snowsight. Depending on your role and account setup, the organization usage view may also be available:

```sql
SELECT
  ACCOUNT_NAME,
  EDITION
FROM SNOWFLAKE.ORGANIZATION_USAGE.ACCOUNTS
WHERE ACCOUNT_NAME = CURRENT_ACCOUNT();
```

The view requires appropriate privileges. If access is denied, use the account details shown in Snowsight or ask an account administrator. Do not assume a permission error means the account has no edition.

### 5.6 SnowSQL hands-on lab

SnowSQL can submit the same SQL after connecting with a role authorized to read the organization usage view:

```sql
SELECT
  ACCOUNT_NAME,
  EDITION
FROM SNOWFLAKE.ORGANIZATION_USAGE.ACCOUNTS
WHERE ACCOUNT_NAME = CURRENT_ACCOUNT();
```

The client does not change the edition or feature entitlements; these are account-level platform properties.

### 5.7 Exam traps and key takeaways

- Multi-cluster warehouses are an Enterprise Edition capability and are available in higher editions.
- VPS is a separate isolated Snowflake environment, not a warehouse size.
- Business Critical focuses on enhanced security/data protection and business continuity capabilities.
- Materialized views and selected performance features have Enterprise-level edition requirements.
- Do not assume that edition alone enables a feature: configuration, privileges, cloud/region availability, and service-specific requirements may also apply.

### 5.8 Topic 5 quiz — questions, answers, and explanations

**Assessment result: 5/5 (100%) — passed.** All five answers were correct.

#### Q1. Which edition first supports multi-cluster virtual warehouses?

A. Standard  
B. Enterprise  
C. Business Critical only  
D. VPS only  

**Answer: B — Enterprise.** Multi-cluster warehouses are available in Enterprise Edition and higher.

#### Q2. Which edition is designed for organizations needing enhanced data protection for sensitive workloads?

A. Standard  
B. Enterprise  
C. Business Critical  
D. None  

**Answer: C — Business Critical.** Business Critical adds enhanced security and data protection capabilities beyond Enterprise.

#### Q3. Which option provides a separate Snowflake environment isolated from other Snowflake accounts?

A. Standard  
B. Enterprise  
C. Business Critical  
D. VPS  

**Answer: D — VPS.** Virtual Private Snowflake provides a separate environment with a higher level of isolation.

#### Q4. Which editions support failover and failback?

A. Standard only  
B. Enterprise only  
C. Business Critical and VPS  
D. All editions  

**Answer: C — Business Critical and VPS.** These editions support the relevant business continuity capabilities when configured appropriately.

#### Q5. A company wants materialized views. What is the minimum edition in the current feature matrix?

A. Standard  
B. Enterprise  
C. Business Critical  
D. VPS  

**Answer: B — Enterprise.** Materialized views are an Enterprise-level capability and are available in higher editions.

**Score: 5/5 (100%).** No remediation required for this topic.

### 5.9 Lab completion status

The account-edition inspection steps have been provided. Actual execution and the edition observed in the learner's account have not yet been confirmed.

---


## 11. Topic 6 — Databases, schemas, tables, views, and data types

### Object hierarchy
Account → Database → Schema → Objects (tables, views, stages, and other schema objects).
Fully qualified names use DATABASE.SCHEMA.OBJECT, for example CERTIFICATION_DB.ECOMMERCE.ORDERS.

```sql
CREATE DATABASE IF NOT EXISTS CERTIFICATION_DB;
CREATE SCHEMA IF NOT EXISTS CERTIFICATION_DB.TOPIC6_LAB;
USE DATABASE CERTIFICATION_DB;
USE SCHEMA TOPIC6_LAB;
SHOW DATABASES;
SHOW SCHEMAS IN DATABASE CERTIFICATION_DB;
SHOW TABLES IN SCHEMA CERTIFICATION_DB.TOPIC6_LAB;
```

### Tables, views, and table types
- Tables store data in Snowflake-managed storage.
- A standard view stores a SQL query definition, not a separate copy of result rows.
- A materialized view stores precomputed results and has separate maintenance/cost considerations.
- Permanent tables are persistent; Time Travel and Fail-safe depend on retention and applicable rules.
- Transient tables have no Fail-safe and limited Time Travel retention.
- Temporary tables are session-scoped and dropped when the session ends.
- External tables reference data in external storage through an external stage; they do not store those file rows as regular Snowflake table data.

```sql
CREATE TABLE CUSTOMERS (
  CUSTOMER_ID NUMBER,
  CUSTOMER_NAME VARCHAR(100),
  EMAIL VARCHAR(200)
);
CREATE VIEW CUSTOMER_EMAILS AS
SELECT CUSTOMER_ID, EMAIL FROM CUSTOMERS;
CREATE TRANSIENT TABLE STAGING_ORDERS (ORDER_ID NUMBER);
CREATE TEMPORARY TABLE SESSION_ORDERS (ORDER_ID NUMBER);
```

### Common data types
| Category | Types | Use |
|---|---|---|
| Exact numeric | NUMBER(p,s), INTEGER | Exact numbers and financial values |
| Approximate numeric | FLOAT | Floating-point calculations |
| Strings | VARCHAR, STRING, TEXT, CHAR | Text |
| Date/time | DATE, TIME, TIMESTAMP_NTZ, TIMESTAMP_LTZ, TIMESTAMP_TZ | Dates and times |
| Logical | BOOLEAN | TRUE/FALSE/NULL |
| Binary | BINARY | Binary values |
| Semi-structured | VARIANT, OBJECT, ARRAY | Flexible values, key-value objects, ordered collections |
| Spatial | GEOGRAPHY, GEOMETRY | Geographic and geometric data |

NUMBER is exact; FLOAT is approximate. NTZ has no time-zone semantics. LTZ is stored in UTC and operated on/displayed using the session time zone. TZ stores timestamp with time-zone offset information.

### Semi-structured data
VARIANT can hold flexible semi-structured values; OBJECT represents key-value pairs; ARRAY represents ordered collections.

```sql
CREATE TABLE RAW_ORDERS (ORDER_ID NUMBER, ORDER_DETAILS VARIANT);
INSERT INTO RAW_ORDERS
SELECT 1001, PARSE_JSON('{"customer":"Ravi","items":["Laptop","Mouse"],"total":75000}');
SELECT ORDER_DETAILS:customer::VARCHAR,
       ORDER_DETAILS:total::NUMBER
FROM RAW_ORDERS;
```

Colon notation accesses a field; double-colon notation casts the extracted value.

### NULLs and constraints
Use IS NULL / IS NOT NULL, not equals NULL. On standard Snowflake tables, NOT NULL and CHECK are enforced; PRIMARY KEY, UNIQUE, and FOREIGN KEY constraints are generally informational and not enforced. Hybrid tables have different constraint behavior.

```sql
SELECT * FROM CUSTOMERS WHERE EMAIL IS NULL;
CREATE TABLE CUSTOMER_CHECK (
  CUSTOMER_ID NUMBER NOT NULL,
  AGE NUMBER CHECK (AGE >= 0)
);
```

### Snowsight and SnowSQL lab
```sql
CREATE SCHEMA IF NOT EXISTS TOPIC6_LAB;
USE SCHEMA TOPIC6_LAB;
CREATE OR REPLACE TABLE CUSTOMER_PROFILE (
  CUSTOMER_ID NUMBER(10,0), CUSTOMER_NAME VARCHAR(100),
  SIGNUP_DATE DATE, IS_ACTIVE BOOLEAN, PROFILE VARIANT
);
INSERT INTO CUSTOMER_PROFILE
SELECT 101, 'Ravi', '2026-01-15'::DATE, TRUE,
       PARSE_JSON('{"city":"Nellore","membership":"Gold"}');
CREATE OR REPLACE VIEW ACTIVE_CUSTOMERS AS
SELECT CUSTOMER_ID, CUSTOMER_NAME, PROFILE:city::VARCHAR AS CITY
FROM CUSTOMER_PROFILE WHERE IS_ACTIVE = TRUE;
SELECT * FROM ACTIVE_CUSTOMERS;
DESCRIBE TABLE CUSTOMER_PROFILE;
SHOW VIEWS IN SCHEMA TOPIC6_LAB;
```
Run in Snowsight and through SnowSQL with appropriate privileges. Expected view result: Ravi, Nellore. Actual lab execution has not been confirmed.

### Topic 6 quiz result and remediation
**Score: 6/8 (75%) — below the 90% completion target.**
- Q1 B — DATABASE.SCHEMA.TABLE.
- Q2 A — standard view stores its query definition, not a separate result copy.
- Q3 C — temporary tables are session-scoped. Submitted answer incorrect.
- Q4 B — VARIANT stores flexible semi-structured values.
- Q5 B — NUMBER(10,2) is exact and appropriate for currency; FLOAT is approximate. Submitted answer incorrect.
- Q6 C — use IS NULL.
- Q7 C — PRIMARY KEY is generally not enforced on standard tables.
- Q8 B — TIMESTAMP_LTZ uses UTC storage and the session time zone for operations/display.
Remediation: temporary versus transient tables; exact NUMBER versus approximate FLOAT. Re-test before the Domain 1 assessment.

### Topic 6 exam traps
A standard view is not a materialized view; temporary is session-scoped while transient is not; transient has no Fail-safe; external tables reference external files; NUMBER is exact while FLOAT is approximate; use IS NULL; standard-table primary/unique/foreign key constraints are generally informational.

---

## 12. Topic 7 — Snowflake tools, interfaces, connectors, drivers, and Snowpark

### Connectivity landscape
Users and applications interact with Snowflake through Snowsight, command-line tools, language connectors, and database drivers. These are client access methods, not replacements for Snowflake storage, compute, or Cloud Services layers.

### Tool comparison
| Tool/component | Main purpose |
|---|---|
| Snowsight | Browser-based interface for worksheets, exploration, monitoring, administration |
| SnowSQL | Legacy command-line SQL client; executes SQL scripts and supports data workflows |
| Snowflake CLI | Newer command-line interface for modern development and management workflows |
| Python Connector | Python application connectivity and SQL execution |
| JDBC Driver | Java application connectivity |
| ODBC Driver | ODBC-compatible application connectivity |
| .NET Driver | .NET application connectivity |
| Node.js Driver | Node.js application connectivity |
| Snowpark | APIs for data-processing applications using Python, Java, and Scala |
| SnowCD | Connectivity diagnostic tool |

### Snowsight
Snowsight is the browser-based UI for worksheets, object exploration, Query History, Query Profile, warehouse monitoring, and supported administration.
```sql
SELECT CURRENT_VERSION(), CURRENT_USER(), CURRENT_ROLE(),
       CURRENT_WAREHOUSE(), CURRENT_DATABASE(), CURRENT_SCHEMA();
```

### SnowSQL and Snowflake CLI
SnowSQL is Snowflake's legacy command-line SQL client:
```bash
snowsql -a <account_identifier> -u <username>
snowsql -c myconnection -f script.sql
```
Snowflake CLI is the newer CLI for broader modern development and project workflows. Do not conflate it with SnowSQL or Snowsight.

### Connectors and drivers
A connector or driver enables an application to communicate with Snowflake through a supported programming interface. Match the technology to the application: Python Connector for Python; JDBC for Java; ODBC for ODBC-compatible tools; .NET and Node.js drivers for their respective environments. Use secure authentication and secret management; never commit credentials.

Python example:
```python
import snowflake.connector
conn = snowflake.connector.connect(
    account="your_account", user="your_user",
    password="retrieve_securely",
    warehouse="CERTIFICATION_WH",
    database="CERTIFICATION_DB", schema="ECOMMERCE"
)
cur = conn.cursor()
cur.execute("SELECT CURRENT_DATABASE()")
print(cur.fetchone())
```

### Snowpark
Snowpark provides language APIs for data processing in Snowflake. DataFrame transformations are generally executed in Snowflake rather than requiring all source data to be downloaded locally.
```python
df = session.table("ORDERS")
result = (df.filter("STATUS = 'COMPLETED'")
            .group_by("CUSTOMER_ID").count())
result.show()
```

### SnowCD
SnowCD is the Snowflake Connectivity Diagnostic tool. It helps investigate connectivity problems between a client environment and Snowflake. It is not a SQL editor, connector, or query optimizer.

### Snowsight and SnowSQL hands-on lab
Snowsight worksheet:
```sql
SELECT CURRENT_VERSION();
SELECT CURRENT_USER();
SELECT CURRENT_ROLE();
SELECT CURRENT_WAREHOUSE();
SELECT CURRENT_DATABASE();
SELECT CURRENT_SCHEMA();
SHOW DATABASES;
SHOW WAREHOUSES;
```
Open Query History and inspect query details and Query Profile.

SnowSQL terminal:
```bash
snowsql -c myconnection
```
Then execute:
```sql
SELECT CURRENT_VERSION();
SHOW DATABASES;
SHOW WAREHOUSES;
```
The same SQL can be run from either interface; connection setup and user experience differ. Query Profile's graphical operator view is in Snowsight.

### Topic 7 quiz result and remediation
**Score: 5/6 (83%) — below the 90% topic completion target.**
1. B — Snowsight. Correct: browser-based interface.
2. C — SnowCD. Submitted answer D (SnowSQL) was incorrect. SnowCD diagnoses connectivity; SnowSQL is a legacy command-line SQL client.
3. B — JDBC. Correct for Java applications.
4. B — Snowpark data-processing APIs. Correct.
5. B — SnowSQL is a legacy command-line SQL client. Correct.
6. A — Python Connector. Correct for Python applications.
Remediation: distinguish SnowCD (connectivity diagnostics) from SnowSQL (command-line SQL client). Retest before the Domain 1 assessment.

### Topic 7 exam traps and takeaways
Snowsight is the browser UI; SnowSQL is a legacy command-line SQL client; Snowflake CLI is the newer CLI; SnowCD diagnoses connectivity; JDBC is for Java; Python Connector is for Python; Snowpark provides language APIs for processing data in Snowflake.

Lab instructions were provided; actual Snowsight/SnowSQL execution and successful Python connection have not been confirmed.

---

## Topic 8 — Section 1: Snowflake Cortex AI

**Coverage:** Cortex AI purpose and use cases; AI functions for sentiment, summarization, translation, extraction, completion, and embeddings; distinction between Cortex AI and traditional ML; permissions, regional availability, and usage costs.

**Hands-on lab status:** Learner confirmed successful execution in their Snowflake account of the `CORTEX_REVIEW_LAB` setup and `AI_SENTIMENT` query. This is a learner-confirmed execution.

**Knowledge check:** 5/5 (100%) — passed.

| Question | Correct answer | Explanation |
|---|---|---|
| 1 | B — AI_SENTIMENT | Analyzes sentiment expressed in text. |
| 2 | C — AI_EMBED | Creates vector embeddings used in similarity and semantic search use cases. |
| 3 | A — AI_SUMMARIZE | Produces a concise summary of supported input content. |
| 4 | B — Database and account privileges/roles | Cortex AI functions require the applicable account-level privilege and an appropriate database role. |
| 5 | C — Availability and preview status vary | Function availability and feature status can vary by region and function. |

**Section status:** Complete. Next section: Snowflake ML.




## Topic 8 — Section 2: Snowflake ML

**Coverage:** ML lifecycle; feature engineering; Feature Store; Model Registry; Notebooks; ML Jobs; ML Observability; Snowpark ML Python workflow; inference.

**Knowledge check:** 5/5 (100%) — passed.

| Question | Correct answer | Explanation |
|---|---|---|
| 1 | B — Feature Store | Manages reusable feature definitions and values. |
| 2 | C — Model Registry | Stores and manages trained model versions, metrics, and metadata. |
| 3 | B — Inference | Applies a trained model to new input data to make predictions. |
| 4 | A — Feature engineering | Transforms raw data into useful model input variables. |
| 5 | B — ML Observability | Monitors deployed model behavior and drift. |

**Lab status:** SQL feature-view lab was provided. Execution has not yet been explicitly confirmed by the learner.

**Section status:** Knowledge check passed. Next: Snowflake Notebooks and Streamlit in Snowflake.



**Lab completion update:** Learner requested that the `CUSTOMER_FEATURES` SQL feature-view lab be marked completed. Status updated to completed at learner request.




## Topic 8 — Section 3: Snowflake Notebooks and Streamlit in Snowflake

**Coverage:** Notebook purpose, SQL/Python cells, sessions and runtimes; Streamlit application purpose and architecture; comparison of notebooks and Streamlit; sample SQL/Python use cases.

**Knowledge check:** 5/5 (100%) — passed.

| Question | Correct answer | Explanation |
|---|---|---|
| 1 | B — Interactive SQL and Python development | Snowflake Notebooks provide an interactive development environment for SQL, Python, analytics, and ML workflows. |
| 2 | A — Build interactive data applications | Streamlit in Snowflake supports Python-based interactive data apps. |
| 3 | B — Individual unit of code or content | Notebook cells contain executable code or other notebook content. |
| 4 | B — Interactive sales dashboard with filters | Streamlit is suited to dashboards and interactive data applications. |
| 5 | B — Notebooks for development; Streamlit for data apps | They have distinct primary purposes. |

**Hands-on SQL lab status:** Learner replied "done" to the instruction to run the customer sales aggregation query and submit the quiz; marked completed based on learner confirmation.

**Section status:** Passed. Next: Git integration and Apache Iceberg tables.




## Topic 8 — Section 4: Git integration and Apache Iceberg

**Coverage:** Git integration purpose; Git workspaces versus Git repository clones; fetch operation; Iceberg open table format; data, metadata, manifests, snapshots, catalogs; Snowflake-managed versus external catalogs; catalog-linked databases.

**Hands-on exploration status:** Learner confirmed completion of the read-only exploration commands:
```sql
SHOW ICEBERG TABLES;
SHOW EXTERNAL VOLUMES;
```
These commands inspect account objects and may return no rows when no Iceberg tables or external volumes are configured. They do not create or configure an Iceberg integration.

**Knowledge check:** 9/10 (90%) — PASSED.

| Q | Correct answer | Result | Explanation |
|---|---|---|---|
| 1 | B — Connect Snowflake to version-controlled code repositories | Correct | Git integration connects Snowflake development workflows with remote source-code repositories. |
| 2 | B — Git workspace | Correct | A Git workspace is the recommended interactive development experience for working with repository files in Snowsight. |
| 3 | A — Read-only | Incorrect | A Git repository clone is read-only in Snowflake. Use a Git workspace for interactive editing and development. |
| 4 | B — An open table format | Correct | Apache Iceberg is an open table format that enables interoperability across compatible query engines. |
| 5 | B — Consistent versions of a table | Correct | Iceberg snapshots represent table states at points in time and support snapshot-based operations. |
| 6 | B — Track data files and associated metadata | Correct | Manifest files describe data files and related metadata used to plan table reads. |
| 7 | B — Connect to an external catalog and discover its namespaces/tables | Correct | A catalog-linked database exposes supported objects discovered through an external catalog integration. |
| 8 | A — Snowflake manages the catalog metadata | Correct | With Snowflake as the catalog, Snowflake manages the Iceberg table metadata within the supported configuration. |
| 9 | B — Fetch remote repository changes into the Snowflake clone | Correct | ALTER GIT REPOSITORY ... FETCH synchronizes remote repository information into the Snowflake repository clone; it does not commit or push changes. |
| 10 | B — Git versions code; Iceberg structures analytical tables | Correct | Git is source-code version control; Iceberg is an open table format for analytical data. |

**Remediation note:** The only missed concept was the read-only nature of a Git repository clone. Remember: Git workspace = interactive development; Git repository clone = read-only repository content available to Snowflake objects and workflows.

**Section status:** Passed. Topic 8 sections 1–4 now have recorded knowledge-check results. This does not by itself complete Domain 1; remaining official COF-C03 objectives and the Domain 1 assessment are still pending.



## Topic 9 — Programmable objects: sequences, UDFs, UDTFs, and stored procedures

**Learner status:** COMPLETED — hands-on lab reported completed; knowledge assessment 8/8 (100%). Completion gate satisfied.

### 1. Sequences

A sequence generates numeric values, commonly used for identifiers. Example:

```sql
CREATE OR REPLACE SEQUENCE ORDER_SEQ START = 1001 INCREMENT = 1;
SELECT ORDER_SEQ.NEXTVAL;
```

Use `sequence_name.NEXTVAL` to request a value. Sequences do not guarantee gap-free numbering, and generated values should not be treated as transaction commit order. A sequence is separate from a table and does not itself enforce a primary key.

### 2. Scalar user-defined functions (UDFs)

A scalar UDF encapsulates reusable logic and returns a value:

```sql
CREATE OR REPLACE FUNCTION CALCULATE_TAX(AMOUNT NUMBER(10,2))
RETURNS NUMBER(10,2)
LANGUAGE SQL
AS
$$
  AMOUNT * 0.10
$$;

SELECT CALCULATE_TAX(1000);
```

UDFs can be called in SQL expressions and queries. Snowflake supports multiple implementation languages, including SQL, JavaScript, Python, Java, and Scala, subject to language/runtime feature constraints.

### 3. User-defined table functions (UDTFs)

A UDTF returns a tabular result (rows and columns), rather than one scalar value. Example:

```sql
CREATE OR REPLACE FUNCTION SPLIT_PRODUCTS(INPUT_TEXT VARCHAR)
RETURNS TABLE (PRODUCT_ID VARCHAR)
LANGUAGE SQL
AS
$$
  SELECT VALUE::VARCHAR
  FROM TABLE(SPLIT_TO_TABLE(INPUT_TEXT, ','))
$$;

SELECT *
FROM TABLE(SPLIT_PRODUCTS('101,102,103'));
```

Remember the `TABLE(function(...))` invocation pattern in the FROM clause.

### 4. Stored procedures

Stored procedures encapsulate procedural logic and can execute multiple statements. Invoke them using `CALL`:

```sql
CREATE OR REPLACE PROCEDURE GET_ORDER_COUNT()
RETURNS NUMBER
LANGUAGE SQL
AS
$$
DECLARE
  TOTAL_ORDERS NUMBER;
BEGIN
  SELECT COUNT(*) INTO :TOTAL_ORDERS
  FROM ORDERS;
  RETURN TOTAL_ORDERS;
END;
$$;

CALL GET_ORDER_COUNT();
```

Procedures are useful for workflows and coordinated operations; they are not interchangeable with scalar UDFs. Snowflake supports multiple procedure languages, including SQL (Snowflake Scripting), JavaScript, Python, Java, and Scala, with language-specific constraints.

### Comparison and exam memory aid

| Object | Purpose | Invocation |
|---|---|---|
| Sequence | Generate numeric values | `MY_SEQ.NEXTVAL` |
| Scalar UDF | Return a value | `MY_FUNCTION(...)` |
| UDTF | Return rows/table | `TABLE(MY_FUNCTION(...))` |
| Stored procedure | Execute procedural operations | `CALL MY_PROCEDURE(...)` |

- NEXTVAL = sequence value.
- Scalar UDF = reusable calculation/value.
- TABLE() = table function/rows.
- CALL = stored procedure.

### Hands-on lab

Learner reported completing the Topic 9 lab in Snowflake. Lab included creating/testing a sequence, scalar SQL UDF, SQL UDTF using SPLIT_TO_TABLE, and SQL stored procedure; inspecting objects with SHOW SEQUENCES, SHOW USER FUNCTIONS, and SHOW PROCEDURES.

### Topic 9 assessment — 8/8 (100%), PASSED

All answers correct.

| Q | Correct answer | Explanation |
|---|---|---|
| 1 | B — Sequence | A sequence generates numeric values. |
| 2 | B — MY_SEQ.NEXTVAL | NEXTVAL requests the next sequence value. |
| 3 | A — One value | A scalar UDF returns one value per invocation. |
| 4 | C — UDTF | A UDTF returns a table-like result containing rows and columns. |
| 5 | B — TABLE(function()) | Invoke a table function in the FROM clause with TABLE(). |
| 6 | C — CALL | CALL invokes a stored procedure. |
| 7 | A, B, D | Procedures can execute multiple SQL statements, are invoked using CALL, and can implement workflows; they are not interchangeable with scalar UDFs. |
| 8 | B — Scalar UDF | A reusable calculation used inside a SELECT expression is a scalar UDF use case. |

**Topic 9 status:** PASSED — lab completed; assessment 8/8 (100%). Continue with the remaining coverage topics before the Domain 1 final assessment.



## Topic 10 — Streams, Tasks and Pipes

**Learner lab status:** COMPLETED — learner confirmed hands-on lab completion.
**Initial assessment:** 7/10 (70%) — NOT YET PASSED. Completion target is at least 90%; for this 10-question assessment, 9/10 is required. Remediation and a fresh retest are required before marking the topic passed.

### Lesson summary

#### Streams — change data capture

A stream exposes change data from a source table using an offset/bookmark into the source table's change-tracking history; it is not a separate permanent copy of all changed rows.

- Standard stream: tracks inserts, updates and deletes.
- Append-only stream: tracks inserted rows only.
- Insert-only stream: designed for insert-only sources, commonly external tables.
- Metadata columns include METADATA$ACTION, METADATA$ISUPDATE and METADATA$ROW_ID.
- An update is generally represented as a DELETE record for the old row and an INSERT record for the new row; METADATA$ISUPDATE identifies update-related records.
- A normal SELECT from a stream does not advance its offset. A committed DML transaction that consumes stream data advances the offset.
- Stream change availability depends on source-table change tracking and retention; a stream is not an unlimited historical change log.

Example:
```sql
CREATE STREAM ORDERS_STREAM ON TABLE ORDERS;
SELECT * FROM ORDERS_STREAM;
```

Append-only example:
```sql
CREATE STREAM ORDERS_APPEND_STREAM
ON TABLE ORDERS APPEND_ONLY = TRUE;
```

#### Tasks — SQL automation

Tasks execute SQL on a schedule, when a condition is met, or as part of a task graph.

- Newly created tasks are suspended by default; use ALTER TASK ... RESUME to enable scheduled execution.
- Use ALTER TASK ... SUSPEND to suspend future scheduled execution.
- Tasks can use a user-managed virtual warehouse or Snowflake-managed serverless compute.
- Task graphs express dependencies between tasks.
- A conditional task can use SYSTEM$STREAM_HAS_DATA('stream_name') to test for stream data.

Example:
```sql
CREATE OR REPLACE TASK PROCESS_CHANGED_ORDERS
  WAREHOUSE = CERTIFICATION_WH
  SCHEDULE = '1 MINUTE'
  WHEN SYSTEM$STREAM_HAS_DATA('ORDERS_STREAM')
AS
  INSERT INTO ORDERS_AUDIT
  SELECT ORDER_ID, STATUS, METADATA$ACTION, METADATA$ISUPDATE
  FROM ORDERS_STREAM;

ALTER TASK PROCESS_CHANGED_ORDERS RESUME;
```

Serverless tasks use Snowflake-managed compute and do not specify a user-managed WAREHOUSE property. USER_TASK_MANAGED_INITIAL_WAREHOUSE_SIZE can be used as an initial sizing hint for serverless task compute.

#### Pipes and Snowpipe — continuous file ingestion

A pipe is a Snowflake object that defines a COPY INTO statement for Snowpipe. Snowpipe provides continuous, serverless file ingestion from supported cloud storage using event notifications or REST-based ingestion.

Example pattern:
```sql
CREATE PIPE ORDERS_PIPE
  AUTO_INGEST = TRUE
AS
COPY INTO ORDERS
FROM @ORDERS_STAGE
FILE_FORMAT = (TYPE = CSV SKIP_HEADER = 1);
```

AUTO_INGEST requires appropriate cloud event-notification configuration, storage integration, permissions and stage configuration; the pipe statement alone does not configure all cloud-side prerequisites.

Useful inspection commands:
```sql
SHOW PIPES;
SELECT SYSTEM$PIPE_STATUS('ORDERS_PIPE');
ALTER PIPE ORDERS_PIPE REFRESH;
```

Snowpipe uses Snowflake-managed serverless ingestion compute rather than requiring a user-managed warehouse for its standard ingestion execution.

#### Combined architecture

Cloud storage -> Snowpipe/pipe loads files -> target table -> stream exposes table changes -> conditional/scheduled task executes transformation SQL -> downstream target/analytics table.

Keep the roles distinct: pipe loads files, stream tracks changes, task executes SQL.

### Hands-on lab record

Learner confirmed the lab is completed. Lab covered:
- Creating ORDERS_CDC_LAB and ORDERS_CDC_STREAM.
- Inserting rows and inspecting stream metadata.
- Updating a row and observing update-related DELETE/INSERT records.
- Consuming stream changes into ORDERS_CDC_AUDIT.
- Creating and inspecting a suspended conditional task.
- Exploring stages and pipes with SHOW STAGES and SHOW PIPES.

### Initial assessment — 7/10 (70%), remediation required

| Q | Learner answer | Correct answer | Explanation |
|---|---|---|---|
| 1 | B | B — Track changes made to a source table | A stream exposes change data using a source-table offset. |
| 2 | C | B — Append-only | Append-only streams track inserted rows only. Insert-only streams are designed for insert-only sources, commonly external tables. |
| 3 | A | C — DELETE and INSERT records | An update is generally represented by the old row image as DELETE and the new row image as INSERT; metadata identifies update-related records. |
| 4 | B | B — Committed consuming DML transaction | A SELECT does not advance the stream offset; committed DML that consumes changes does. |
| 5 | C | C — Suspended | New tasks are created suspended. |
| 6 | B | B — ALTER TASK ... RESUME | RESUME enables the task. |
| 7 | C | C — Snowpipe | Snowpipe supports continuous file ingestion. |
| 8 | B | B — COPY INTO statement | A pipe defines the COPY INTO loading statement. |
| 9 | B | A, B, C | Tasks can use user-managed warehouses or serverless compute and can be connected in task graphs. |
| 10 | B | B — Pipe, stream and conditional task | Pipe ingests files, stream tracks changes, and task executes SQL when its condition is met. |

**Remediation priorities:** append-only vs insert-only streams; update representation in standard streams; task compute options and task graph capabilities.

**Topic 10 status:** Lab completed; assessment not passed yet. Do not count this topic as passed until a fresh assessment reaches at least 9/10.


### Fresh Topic 10 assessment — PASSED

**Score:** 10/10 (100%). **Status:** PASSED; exceeds the 90% completion gate.

Learner responses: Q1 B, Q2 B, Q3 C, Q4 C, Q5 B, Q6 B, Q7 C, Q8 B, Q9 A/B/C, Q10 B. All correct.

Answer key and explanations:
1. **B — Track changes made to a source table.** A stream exposes change data using an offset into source-table change tracking.
2. **B — Append-only stream.** It tracks inserted rows only.
3. **C — DELETE plus INSERT.** An update is generally represented by the old row image as DELETE and the new row image as INSERT.
4. **C — The offset does not advance.** A SELECT does not consume stream data; committed consuming DML advances the offset.
5. **B — Suspended.** Newly created tasks are suspended by default.
6. **B — ALTER TASK task_name RESUME.** RESUME enables scheduled task execution.
7. **C — SYSTEM$STREAM_HAS_DATA().** This function checks whether a stream has change data and can be used in a task condition.
8. **B — A COPY INTO statement.** A pipe defines the COPY INTO statement used by Snowpipe.
9. **A, B, C.** Tasks support user-managed warehouses, Snowflake-managed serverless compute, and task graphs. They are not restricted to user-managed warehouses.
10. **B — Pipe loads files, stream tracks table changes, task processes changes.** These are distinct responsibilities in a common ingestion/processing pipeline.

**Topic 10 final status:** Lesson completed; hands-on lab completed (learner-confirmed); focused remediation cleared; fresh assessment 10/10 (100%). Topic PASSED.


## 6. Domain 1 — must-remember summary (living draft)

This summary will be expanded and finalized only after all Domain 1 objectives and the domain assessment are complete.

- Storage persists data; virtual warehouses provide compute; Cloud Services coordinates and manages the platform.
- A warehouse can be suspended without deleting stored table data.
- Vertical scaling changes warehouse size; multi-cluster scaling adds clusters to help concurrency.
- Auto-suspend controls idle shutdown; auto-resume starts a suspended warehouse when needed.
- Persisted query result cache and warehouse data cache are different mechanisms.
- Snowflake automatically stores table data in immutable, compressed, columnar micro-partitions.
- Micro-partition metadata supports pruning; pruning skips partitions that cannot satisfy a predicate.\n- Clustering depth describes micro-partition overlap; Query Profile helps diagnose scan and execution behavior.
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
| Inspect clustering information | Snowsight | Provided; execution confirmation pending |\n| Inspect account edition | Snowsight / SnowSQL | Provided; execution confirmation pending |
| Query Profile and pruning diagnosis | Snowsight | Not yet taught |




## 9. Domain-end assessment

**Not yet attempted.** We will run a fresh original exam-style assessment after finishing all Domain 1 objectives. Target: at least 90%, with explanations and remediation for every missed or guessed answer.





## 10. Domain 1 final revision — current taught material

### Must remember

1. Three layers: Storage, Query Processing (virtual warehouses), Cloud Services.
2. Warehouse = compute; it is not the permanent data storage layer.
3. Warehouse size is compute capacity **per cluster**.
4. Size progression: XS, S, M, L, XL, 2XL, 3XL, 4XL, 5XL, 6XL.
5. Gen1 Standard credit progression per hour: 1, 2, 4, 8, 16, 32, 64, 128, 256, 512.
6. Do not confuse compute size with physical node count. No universal fixed node-count table should be memorized.
7. Scale up = bigger cluster; scale out = more clusters.
8. Multi-cluster primarily supports concurrency/queueing.
9. Auto-suspend stops idle compute; auto-resume starts it when needed.
10. Persisted query result cache and warehouse data cache are different.
11. Micro-partitions are automatically managed, immutable, compressed, columnar storage units.
12. Metadata supports partition pruning.
13. Clustering keys are optional and should be justified by workload; Automatic Clustering consumes credits.

### Syntax quick reference

```sql
-- Warehouse creation
CREATE WAREHOUSE my_wh
  WAREHOUSE_SIZE = XSMALL
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

-- Resize
ALTER WAREHOUSE my_wh SET WAREHOUSE_SIZE = LARGE;

-- Suspend / resume
ALTER WAREHOUSE my_wh SUSPEND;
ALTER WAREHOUSE my_wh RESUME;

-- Multi-cluster settings
ALTER WAREHOUSE my_wh SET
  MIN_CLUSTER_COUNT = 1
  MAX_CLUSTER_COUNT = 3
  SCALING_POLICY = STANDARD;

-- Inspect
SHOW WAREHOUSES;
DESCRIBE WAREHOUSE my_wh;

-- Clustering information
SELECT SYSTEM$CLUSTERING_INFORMATION('DB.SCHEMA.TABLE');
```




## 14. Official documentation references

- [Overview of warehouses](https://docs.snowflake.com/en/user-guide/warehouses-overview)
- [Warehouse sizing and query performance](https://docs.snowflake.com/en/user-guide/performance-query-warehouse-size)
- [Warehouse considerations](https://docs.snowflake.com/en/user-guide/warehouses-considerations)
- [CREATE WAREHOUSE SQL reference](https://docs.snowflake.com/en/sql-reference/sql/create-warehouse)
- [Snowflake key concepts](https://docs.snowflake.com/en/user-guide/intro-key-concepts)


---

## COF-C03 Domain 1 — Objective coverage audit (16 December 2026)

**Reference:** Snowflake's current COF-C03 certification page describes the exam as validating use of the Snowflake AI Data Cloud architecture, account and warehouse management, loading/unloading/transformation, structured/semi-structured/unstructured data, performance monitoring/optimization, data collaboration/protection, and connectivity. The official page links the current exam study guide. The detailed guide content is not fully exposed in the public page text retrieved for this audit, so this checklist is a conservative learning-coverage map, not a verbatim reproduction of every scored objective. Confirm against the downloadable official COF-C03 Study Guide before exam registration. Official page: https://learn.snowflake.com/en/certifications/snowpro-core-c03/

### Coverage confirmed in lessons and assessments

- [x] Core AI Data Cloud architecture and the storage, compute, and Cloud Services layers.
- [x] Virtual warehouses: sizing, scale-up vs scale-out, multi-cluster, auto-suspend/resume, scaling policies, cache distinctions, and credit concepts.
- [x] Micro-partitions, metadata, pruning, clustering concepts, and Query Profile fundamentals.
- [x] Snowflake editions and feature availability (lesson/quiz).
- [x] Database/schema/table hierarchy; table and view concepts; common data types; standard, transient, temporary, and external table distinctions.
- [x] Snowsight, SnowSQL, Snowflake CLI distinction, connectors/drivers, SnowCD, and Snowpark concepts.
- [x] Cortex AI, Snowflake ML, Notebooks, Streamlit in Snowflake, Git integration, and Apache Iceberg (modern platform sections; some feature details may be supplementary depending on the exam guide).
- [x] Topic 2 fresh virtual warehouse assessment passed 10/10 (100%).

### Remaining coverage to teach or explicitly verify before the Domain 1 final assessment

- [ ] Complete catalog/object types not yet taught in a structured, assessed lesson: sequences; UDFs and UDTFs; stored procedures; streams; tasks; pipes. Some of these also overlap with loading, transformation, and automation domains; teach them in the domain where the current official guide places them and cross-reference here where appropriate.
- [ ] Clarify Snowflake platform/data-cloud ecosystem concepts and native collaboration/discovery surfaces only to the extent the current COF-C03 guide includes them; avoid duplicating Domain 5 material.
- [ ] Confirm whether data storage monitoring, storage usage views, and additional object/catalog metadata are scored Domain 1 objectives or better mapped to another domain using the current official guide.
- [ ] Review any specific Domain 1 objective wording/feature list in the downloadable official COF-C03 Study Guide before declaring coverage complete.

### Audit conclusion

**Domain 1 is not yet ready for its final assessment.** Topic quizzes passed so far are evidence of topic-level learning, not proof that every current COF-C03 Domain 1 objective has been covered. We will first teach and assess the missing object/catalog concepts, verify the remaining items against the official study guide, then run the fresh Domain 1 assessment. Keep modern feature coverage clearly labelled as exam-core only where the official guide confirms it; otherwise treat it as supplementary platform knowledge.

**Official certification reference:** https://learn.snowflake.com/en/certifications/snowpro-core-c03/



## 13. Domain 1 progress update

| Topic | Result | Status |
|---|---:|---|
| Topic 1 — Architecture | 5/5 (100%) | Passed |
| Topic 2 — Warehouses | Quiz pending | Not complete |
| Topic 3 — Micro-partitions | 5/5 (100%) | Passed |
| Topic 4 — Clustering depth and Query Profile | 6/6 (100%) | Passed |
| Topic 5 — Editions | 5/5 (100%) | Passed |
| Topic 6 — Objects and data types | 6/8 (75%) | Remediation needed |
| Topic 7 — Tools and connectivity | 5/6 (83%) | Remediation needed |

Domain 1 remains in progress. Topic quizzes below 90% require remediation/retest. Labs remain unconfirmed until the learner reports successful execution. The Domain 1 final assessment has not yet been attempted.



## Topic 2 — Virtual Warehouses: Assessment Attempt 1

- Assessment: 8 questions
- Score: 7/8 (87.5%)
- Status: Retest required; completion threshold is 90%.
- Correct: Q1–Q5, Q7–Q8.
- Incorrect: Q6 (multi-select caching concepts).

### Remediation — Snowflake caching

- Result cache: stores a previously computed query result and can reuse it when Snowflake's reuse conditions are met.
- Warehouse data cache: retains table data on warehouse-local SSD to reduce repeated remote reads.
- These are distinct caching mechanisms.
- Suspending a warehouse drops its local data cache; after resume, local cache may need to warm again.
- Exam reminder: do not confuse result reuse with warehouse-local data caching.

### Assessment record
Attempt 1: 7/8 (87.5%). Below the 90% completion gate. Focused retest pending.



## Topic 2 — Virtual Warehouses: Focused Retest Attempt 1

- Focused retest: 3 questions.
- Score: 1/3 (33.3%).
- Status: Not passed; Topic 2 remains remediation required.
- Correct: warehouse data cache stores table data on warehouse-local storage.
- Incorrect: persisted query result cache reuse; warehouse-local cache behavior after suspension.

### Focused remediation record
- Persisted query result cache: can return an eligible previously computed query result without re-executing the query.
- Warehouse data cache: caches table data on warehouse-local SSD for reuse by warehouse compute.
- Suspending a warehouse drops its local data cache; after resume it may need to warm again.
- Do not mark Topic 2 complete until a fresh retest reaches at least 90%.


## Topic 6 — Objects and Data Types: Focused Remediation

### Gap 1 — Temporary versus transient tables

| Feature | Temporary table | Transient table |
|---|---|---|
| Lifetime | Current session only | Persists until explicitly dropped |
| On session end | Automatically dropped | Remains |
| Fail-safe | No | No |
| Typical use | Session-specific intermediate data | Persistent staging/intermediate data where Fail-safe is not required |

Temporary is about session scope; transient is a persistent table type with no Fail-safe. Do not use the terms interchangeably.

### Gap 2 — NUMBER versus FLOAT

| Type | Numeric behavior | Appropriate examples |
|---|---|---|
| NUMBER(p,s) | Exact decimal precision and scale | Currency and exact decimal quantities |
| FLOAT | Approximate binary floating-point | Scientific measurements and approximate calculations |

For money and exact decimal arithmetic, prefer NUMBER(p,s). FLOAT is approximate and can introduce representation/rounding differences.

### Topic 6 remediation check — questions and explanations

1. Which table remains after the session that created it ends: TEMPORARY or TRANSIENT?
   **Answer: TRANSIENT.** A temporary table is session-scoped and is automatically dropped when that session ends.

2. Which type is appropriate for an exact currency amount such as 1250.75: NUMBER(12,2) or FLOAT?
   **Answer: NUMBER(12,2).** NUMBER is exact decimal; FLOAT is approximate.

3. A staging table must persist across sessions but does not need Fail-safe. Which type is a suitable choice: TEMPORARY, TRANSIENT, or PERMANENT?
   **Answer: TRANSIENT.** It persists until dropped and does not have Fail-safe.

4. A query needs to find rows where EMAIL is missing. Which predicate is correct?
   **Answer: EMAIL IS NULL.** NULL is tested with IS NULL, not = NULL.

5. On a standard Snowflake table, is a PRIMARY KEY generally enforced?
   **Answer: No.** Standard-table PRIMARY KEY, UNIQUE, and FOREIGN KEY constraints are generally informational; NOT NULL and CHECK are enforced. Hybrid tables differ.

### Topic 6 next step
A fresh topic assessment is required after this focused review. Topic 6 remains at 6/8 (75%) until the learner submits and passes a new assessment with at least 90%.


### Topic 6 focused remediation check — Attempt 1

- Score: 5/5 (100%).
- Status: Remediation check passed; proceed to a fresh full topic assessment.
- Q1 B — TRANSIENT persists after the creating session ends; TEMPORARY is session-scoped.
- Q2 B — NUMBER(12,2) represents exact decimal currency values; FLOAT is approximate.
- Q3 C — TRANSIENT is suitable for persistent staging where Fail-safe is not required.
- Q4 B — EMAIL IS NULL is the correct NULL predicate.
- Q5 B — PRIMARY KEY constraints on standard Snowflake tables are generally informational, not enforced.

A focused remediation check is not a replacement for the fresh Topic 6 topic assessment. Topic 6 remains pending the full assessment completion gate (at least 90%).


### Topic 6 — Fresh full assessment (Attempt 1)

- Assessment: 10 original exam-style questions.
- Score: 10/10 (100%).
- Status: PASSED — meets the 90% topic completion gate.
- Q1 B — Fully qualified object name is DATABASE.SCHEMA.TABLE.
- Q2 B — A standard view primarily stores its SQL query definition.
- Q3 C — A temporary table is dropped when its creating session ends.
- Q4 B — VARIANT supports flexible semi-structured values.
- Q5 B — NUMBER(12,2) is exact decimal and appropriate for currency.
- Q6 C — IS NULL is the correct NULL predicate.
- Q7 B — PRIMARY KEY, UNIQUE, and FOREIGN KEY constraints on standard tables are generally informational.
- Q8 B — TIMESTAMP_LTZ uses UTC storage and session time zone behavior for operations/display.
- Q9 A — Standard views store a query definition; materialized views store precomputed results.
- Q10 B — External tables reference data in external storage through an external stage.

Topic 6 is complete. The lab instructions have been provided, but actual execution in the learner's account remains unconfirmed.



## Topic 7 — Focused remediation retest (passed)

**Assessment:** SnowCD vs SnowSQL distinction  
**Score:** 3/3 (100%) — remediation passed.

| Question | Learner answer | Result | Explanation |
|---|---|---|---|
| 1. Which tool diagnoses network/connectivity problems? | B — SnowCD | Correct | SnowCD helps diagnose connectivity to Snowflake endpoints and network configuration. |
| 2. Which tool executes SQL scripts from a terminal? | C — SnowSQL | Correct | SnowSQL is the command-line SQL client used to connect and execute SQL. |
| 3. What is the key distinction? | C — SnowCD diagnoses connectivity; SnowSQL is the SQL command-line client | Correct | These tools serve different purposes: diagnostics versus SQL execution. |

**Status:** Focused remediation cleared. Topic 7 still requires a fresh comprehensive assessment before it is marked passed. The pass threshold for the next 10-question assessment is 9/10 (90%).




## Topic 7 — Comprehensive assessment (passed)

**Assessment:** Snowflake interfaces, tools, connectors, drivers, and Snowpark  
**Score:** 10/10 (100%) — passed (required: 9/10).

| Q | Correct answer | Explanation |
|---|---|---|
| 1 | B — Snowsight | Browser-based interface for worksheets, SQL execution, and monitoring. |
| 2 | C — SnowCD | Connectivity diagnostic utility for investigating network paths and endpoint reachability. |
| 3 | C — SnowSQL | Command-line SQL client for terminal-based SQL execution and scripting. |
| 4 | A — JDBC | Standard Java database connectivity interface. |
| 5 | B — Snowflake Connector for Python | Enables Python applications and scripts to connect to Snowflake. |
| 6 | C — Snowpark | Programming-language APIs for data processing, with supported workloads executed in Snowflake. |
| 7 | A — ODBC | Widely supported database connectivity interface used by BI and other applications. |
| 8 | B — Connect external applications programmatically | Drivers and connectors provide application-to-Snowflake connectivity; they do not replace authorization. |
| 9 | B — SnowCD | A useful next diagnostic step for investigating connectivity from an application environment. |
| 10 | B — Snowsight is browser-based; SnowSQL is command-line | They are distinct user interfaces with different interaction models. |

**Status:** Topic 7 passed. The earlier 5/6 first attempt and 3/3 focused remediation remain part of the learning record; this fresh comprehensive assessment is the completion result.




## Domain 1 progress update — Topic 7 complete

| Topic | Latest completion result | Status |
|---|---:|---|
| Topic 7 — Tools, interfaces, connectors, and Snowpark | Comprehensive assessment 10/10 (100%); focused remediation 3/3 | Passed |




## Topic 2 — Virtual Warehouses: Fresh caching assessment (passed)

**Assessment:** Fresh 10-question assessment covering persisted query result cache, warehouse-local data cache, suspension behavior, vertical scaling, multi-cluster scaling, scaling policies, and warehouse sizing.

**Score:** 10/10 (100%) — PASSED. Completion threshold: 9/10 (90%).

| Q | Learner answer | Result | Explanation |
|---|---|---|---|
| 1 | B — Results from eligible previously executed queries | Correct | The persisted query result cache can reuse eligible prior query results without recomputing them. |
| 2 | B — Warehouse data cache | Correct | Warehouse-local SSD cache retains table data to reduce repeated remote reads. |
| 3 | C — It is dropped; it may need to warm again after resume | Correct | Suspending a warehouse drops its local data cache; the cache can warm again as queries read data after resume. |
| 4 | A and C — Eligible repeated queries may return without warehouse execution; reuse is subject to eligibility rules | Correct | Persisted result caching is distinct from warehouse-local data caching and is subject to reuse conditions. Warehouse suspension does not simply clear the persisted result cache. |
| 5 | A — Persisted query result cache | Correct | An eligible repeated query may reuse its previously computed result. |
| 6 | B — The warehouse-local data cache had to warm again | Correct | The first query after resume may need to fetch data; subsequent queries may benefit from warmed local cache. |
| 7 | A — Increase compute resources per cluster | Correct | Resizing from X-Small to Large is vertical scaling: more compute capacity per cluster. |
| 8 | A and C — Handle concurrent workloads/reduce queueing; add clusters based on workload and scaling policy | Correct | Multi-cluster warehouses scale out to serve concurrency. They do not guarantee that one query will run faster and do not add storage. |
| 9 | B — Standard | Correct | Standard scaling policy generally prioritizes responsiveness to workload demand; Economy prioritizes utilization and may wait longer before adding clusters. |
| 10 | C — Warehouse size defines compute resources per cluster; do not assume a universal physical node count | Correct | Snowflake abstracts underlying infrastructure; warehouse size describes compute capacity per cluster, not a universal published physical node count. |

**Remediation outcome:** The previously weak caching concepts are now cleared by a fresh full assessment. Persisted query result cache stores reusable query results; warehouse data cache stores table data locally on warehouse compute. Warehouse suspension drops the local data cache.

**Topic 2 status:** PASSED — fresh assessment 10/10 (100%). The earlier 7/8 attempt and 1/3 focused retest remain in the learning history; this fresh assessment is the completion result.




## End-to-end capstone lab — E-commerce analytics on Snowflake

**Goal:** Practise the core Domain 1 concepts in one workflow: compute, database objects, data types, SQL transformations, semi-structured data, views, micro-partition diagnostics, programmable objects, streams, tasks, and metadata inspection.

**Time:** 90–120 minutes. **Cost control:** use X-Small and auto-suspend. Suspend/drop resources when finished.

### Architecture

~~~text
Snowsight / SnowSQL
       |
Cloud Services: authentication, metadata, optimizer
       |
CERT_D1_WH (X-Small compute)
       |
CERT_D1_DB / ECOMMERCE
       |-- CUSTOMERS, PRODUCTS, ORDERS
       |-- ORDER_SUMMARY_V
       |-- ORDERS_STREAM
       |-- COUNT_ORDERS_TASK (optional)
       |
Micro-partitions -> metadata/pruning -> Query Profile
~~~

### Step 1 — Create compute and database objects

Run with a role that has the required privileges.

~~~sql
CREATE WAREHOUSE IF NOT EXISTS CERT_D1_WH
  WAREHOUSE_SIZE = 'XSMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

CREATE DATABASE IF NOT EXISTS CERT_D1_DB;
CREATE SCHEMA IF NOT EXISTS CERT_D1_DB.ECOMMERCE;

USE WAREHOUSE CERT_D1_WH;
USE DATABASE CERT_D1_DB;
USE SCHEMA ECOMMERCE;

SELECT CURRENT_ROLE(), CURRENT_WAREHOUSE(),
       CURRENT_DATABASE(), CURRENT_SCHEMA();

SHOW WAREHOUSES LIKE 'CERT_D1_WH';
SHOW DATABASES LIKE 'CERT_D1_DB';
SHOW SCHEMAS IN DATABASE CERT_D1_DB;
~~~

**Checkpoint:** Explain which architecture layer authenticates and optimizes, which executes SQL, and which persists table data.

### Step 2 — Create tables and insert representative e-commerce data

~~~sql
CREATE OR REPLACE TABLE CUSTOMERS (
  CUSTOMER_ID NUMBER(10,0),
  CUSTOMER_NAME VARCHAR(100),
  EMAIL VARCHAR(200),
  SIGNUP_DATE DATE,
  IS_ACTIVE BOOLEAN,
  PROFILE VARIANT
);

CREATE OR REPLACE TABLE PRODUCTS (
  PRODUCT_ID NUMBER(10,0),
  PRODUCT_NAME VARCHAR(100),
  CATEGORY VARCHAR(50),
  UNIT_PRICE NUMBER(12,2)
);

CREATE OR REPLACE TABLE ORDERS (
  ORDER_ID NUMBER(10,0),
  CUSTOMER_ID NUMBER(10,0),
  ORDER_DATE DATE,
  STATUS VARCHAR(30),
  ORDER_TOTAL NUMBER(12,2),
  ORDER_METADATA VARIANT
);

INSERT INTO CUSTOMERS VALUES
(1,'Asha Rao','asha@example.com','2025-01-10',TRUE,PARSE_JSON('{"tier":"gold","city":"Hyderabad"}')),
(2,'Ravi Kumar','ravi@example.com','2025-02-15',TRUE,PARSE_JSON('{"tier":"silver","city":"Chennai"}')),
(3,'Mina Das','mina@example.com','2025-03-20',FALSE,PARSE_JSON('{"tier":"bronze","city":"Pune"}'));

INSERT INTO PRODUCTS VALUES
(101,'Laptop','Electronics',75000.00),
(102,'Headphones','Electronics',2500.00),
(103,'Desk','Furniture',12000.00);

INSERT INTO ORDERS VALUES
(1001,1,'2025-04-01','SHIPPED',77500.00,PARSE_JSON('{"channel":"web","priority":true}')),
(1002,2,'2025-04-02','PROCESSING',2500.00,PARSE_JSON('{"channel":"mobile"}')),
(1003,1,'2025-04-03','SHIPPED',12000.00,PARSE_JSON('{"channel":"web"}')),
(1004,3,'2025-04-04','CANCELLED',75000.00,PARSE_JSON('{"channel":"store"}')),
(1005,2,'2025-04-05','SHIPPED',2500.00,PARSE_JSON('{"channel":"mobile"}'));
~~~

**Checkpoint:** Query PROFILE:tier::STRING from CUSTOMERS. Explain why VARIANT is suitable for semi-structured attributes and why NUMBER(12,2) is preferable to FLOAT for exact currency.

### Step 3 — Transform data and create a view

~~~sql
SELECT o.ORDER_ID, c.CUSTOMER_NAME, o.ORDER_DATE,
       o.STATUS, o.ORDER_TOTAL,
       o.ORDER_METADATA:channel::STRING AS SALES_CHANNEL
FROM ORDERS o
JOIN CUSTOMERS c ON c.CUSTOMER_ID = o.CUSTOMER_ID
WHERE o.ORDER_DATE >= '2025-04-01'
ORDER BY o.ORDER_DATE;

CREATE OR REPLACE VIEW ORDER_SUMMARY_V AS
SELECT STATUS, COUNT(*) AS ORDER_COUNT,
       SUM(ORDER_TOTAL) AS TOTAL_VALUE
FROM ORDERS
GROUP BY STATUS;

SELECT * FROM ORDER_SUMMARY_V ORDER BY STATUS;
~~~

**Checkpoint:** A standard view stores its query definition; a materialized view stores precomputed results.

### Step 4 — Inspect micro-partitions, pruning, and Query Profile

~~~sql
SELECT COUNT(*) FROM ORDERS
WHERE ORDER_DATE = '2025-04-03';

SELECT SYSTEM$CLUSTERING_INFORMATION(
  'CERT_D1_DB.ECOMMERCE.ORDERS',
  '(ORDER_DATE)'
);
~~~

In Snowsight, open Query History, select the filtered query, and inspect Query Profile. Find the TableScan operator and note partitions scanned versus total partitions when displayed.

**Checkpoint:** Explain how metadata enables pruning, what clustering depth/overlap indicates, and why this tiny dataset is not a meaningful performance benchmark. For a larger table, compare selective filters and inspect actual scan metrics.

### Step 5 — Create programmable objects

~~~sql
CREATE OR REPLACE SEQUENCE ORDER_SEQ
  START = 2000 INCREMENT = 1;
SELECT ORDER_SEQ.NEXTVAL;

CREATE OR REPLACE FUNCTION ADD_TAX(AMOUNT NUMBER(12,2))
RETURNS NUMBER(12,2)
LANGUAGE SQL
AS
$$ AMOUNT * 1.10 $$;

SELECT ADD_TAX(100.00);

CREATE OR REPLACE PROCEDURE GET_ORDER_COUNT()
RETURNS NUMBER
LANGUAGE SQL
AS
$$
DECLARE N NUMBER;
BEGIN
  SELECT COUNT(*) INTO :N FROM ORDERS;
  RETURN N;
END;
$$;

CALL GET_ORDER_COUNT();
~~~

**Checkpoint:** Sequence uses NEXTVAL; scalar UDF returns a value; UDTF returns rows and is invoked through TABLE(...); stored procedure is invoked with CALL.

### Step 6 — Track changes with a stream

~~~sql
CREATE OR REPLACE STREAM ORDERS_STREAM ON TABLE ORDERS;

UPDATE ORDERS
SET STATUS = 'DELIVERED'
WHERE ORDER_ID = 1001;

SELECT ORDER_ID, STATUS,
       METADATA$ACTION,
       METADATA$ISUPDATE,
       METADATA$ROW_ID
FROM ORDERS_STREAM;
~~~

A SELECT inspects stream data but does not consume/advance its offset. A committed DML statement that consumes stream records advances the offset. Updates are represented through old/new row change records.

### Step 7 — Optional task automation

Run only if your role has task privileges. A newly created task is suspended by default. Resume it only when you are ready to test, then suspend it.

~~~sql
CREATE OR REPLACE TASK COUNT_ORDERS_TASK
  WAREHOUSE = CERT_D1_WH
  SCHEDULE = '5 MINUTE'
AS
  INSERT INTO ORDER_CHANGES
  SELECT ORDER_ID, STATUS, 'SNAPSHOT', FALSE
  FROM ORDERS
  WHERE ORDER_ID = -1;

SHOW TASKS LIKE 'COUNT_ORDERS_TASK';
-- Optional:
ALTER TASK COUNT_ORDERS_TASK RESUME;
EXECUTE TASK COUNT_ORDERS_TASK;
ALTER TASK COUNT_ORDERS_TASK SUSPEND;
~~~

Before running the task, create its target table:

~~~sql
CREATE TABLE IF NOT EXISTS ORDER_CHANGES (
  ORDER_ID NUMBER,
  NEW_STATUS VARCHAR(30),
  CHANGE_ACTION VARCHAR(20),
  IS_UPDATE BOOLEAN
);
~~~

For stream-triggered processing, study WHEN SYSTEM$STREAM_HAS_DATA('ORDERS_STREAM'). Tasks can use a user-managed warehouse or Snowflake-managed serverless compute.

### Step 8 — Inspect stages, pipes, and objects

~~~sql
SHOW STAGES;
SHOW PIPES;
SHOW FILE FORMATS;
SHOW TABLES IN SCHEMA CERT_D1_DB.ECOMMERCE;
SHOW STREAMS IN SCHEMA CERT_D1_DB.ECOMMERCE;
SHOW TASKS IN SCHEMA CERT_D1_DB.ECOMMERCE;
~~~

Optional CSV extension: upload the supplied customers.csv, products.csv, and orders.csv to an internal stage through Snowsight, define a CSV file format, and use COPY INTO to load staging tables. Snowpipe pipes define a COPY INTO statement and support automated continuous ingestion; auto-ingest also requires cloud event-notification configuration.

### Step 9 — Suspend and clean up

~~~sql
ALTER WAREHOUSE CERT_D1_WH SUSPEND;

-- Run only after reviewing results and when you no longer need the lab:
DROP DATABASE IF EXISTS CERT_D1_DB;
DROP WAREHOUSE IF EXISTS CERT_D1_WH;
~~~

Dropping the database removes its lab objects. Do not run cleanup until you have finished reviewing the lab.

### Capstone completion checklist

- [ ] Created warehouse, database, and schema; explained the three architecture layers.
- [ ] Created tables using NUMBER, VARCHAR, DATE, BOOLEAN, and VARIANT.
- [ ] Queried relational and semi-structured data.
- [ ] Created and queried a standard view.
- [ ] Inspected clustering information and Query Profile.
- [ ] Created and called a sequence, scalar UDF, and stored procedure.
- [ ] Created a stream and inspected change metadata.
- [ ] Explored task scheduling, stages, and pipe metadata.
- [ ] Suspended and cleaned up lab resources.

**Self-review:** Why does a multi-cluster warehouse mainly help concurrency? How does warehouse data cache differ from persisted query result cache? Why is there no universal fixed physical node count per warehouse size? What are the distinct roles of a pipe, stream, and task?

## Domain 1 final assessment — result and remediation

- **Set 1:** 9/10 (90%) — passed.
- **Set 2:** 10/10 (100%) — passed.
- **Set 3:** 10/10 (100%) — passed.
- **Final score:** **29/30 (96.67%) — Domain 1 PASSED.**

The only missed response was the Set 1 multi-select question about multi-cluster warehouses. Correct concept: multi-cluster warehouses add clusters to improve concurrency and help manage queuing; they do not automatically make an individual query faster. This distinction was reviewed in feedback.

**Completion gate:** Domain 1 final assessment exceeded the required 90%. Proceed to Domain 2.
