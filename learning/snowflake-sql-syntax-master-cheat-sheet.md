# Snowflake SQL Syntax Master Cheat Sheet
## Consolidated command and syntax reference

**Purpose:** One searchable quick-reference for commonly used Snowflake SQL, Snowflake Scripting, administration, data loading, governance and platform commands.

**Scope note:** Snowflake SQL is extensive and evolves continuously. This is a broad practical master reference, not a literal inventory of every grammar production, function, parameter, connector API or preview feature. Check the current Snowflake SQL reference before using less-common or release-sensitive syntax. Placeholders such as `<name>` and `<value>` must be replaced. Examples are templates; adapt privileges, editions, cloud configuration and object names to your account.

---

# 1. SQL statement families

| Family | Purpose | Common statements |
|---|---|---|
| DDL | Define/change objects | CREATE, ALTER, DROP, TRUNCATE, COMMENT |
| DML | Change table data | INSERT, UPDATE, DELETE, MERGE |
| Query/DQL | Read data | SELECT, WITH, SHOW, DESCRIBE |
| DCL | Access control | GRANT, REVOKE |
| TCL | Transaction control | BEGIN, COMMIT, ROLLBACK |

# 2. Session, context and account information

```sql
SELECT CURRENT_USER();
SELECT CURRENT_ROLE();
SELECT CURRENT_SECONDARY_ROLES();
SELECT CURRENT_WAREHOUSE();
SELECT CURRENT_DATABASE();
SELECT CURRENT_SCHEMA();
SELECT CURRENT_ACCOUNT();
SELECT CURRENT_ACCOUNT_NAME();
SELECT CURRENT_ORGANIZATION_NAME();
SELECT CURRENT_REGION();
SELECT CURRENT_SESSION();
SELECT CURRENT_VERSION();

USE ROLE <role_name>;
USE WAREHOUSE <warehouse_name>;
USE DATABASE <database_name>;
USE SCHEMA <schema_name>;
USE SECONDARY ROLES ALL;
USE SECONDARY ROLES NONE;

ALTER SESSION SET QUERY_TAG = 'project=demo;purpose=training';
ALTER SESSION UNSET QUERY_TAG;
SHOW PARAMETERS IN SESSION;
SHOW PARAMETERS IN ACCOUNT;
```

# 3. Create, alter, drop and inspect objects

General patterns:

```sql
CREATE [OR REPLACE] <object_type> <object_name> ...;
CREATE <object_type> IF NOT EXISTS <object_name> ...;
ALTER <object_type> <object_name> ...;
DROP <object_type> [IF EXISTS] <object_name>;
UNDROP <object_type> <object_name>;
SHOW <object_type_plural>;
DESCRIBE <object_type> <object_name>;
```

Use `OR REPLACE` carefully: replacement semantics can affect object identity, grants, dependencies and data depending on object type.

# 4. Organization, accounts, databases and schemas

```sql
SHOW ORGANIZATIONS;
SHOW ACCOUNTS;

CREATE DATABASE <db>;
CREATE DATABASE IF NOT EXISTS <db>;
CREATE OR REPLACE DATABASE <db>;
CREATE DATABASE <db> CLONE <source_db>;
CREATE DATABASE <db> FROM SHARE <provider_account>.<share_name>;

ALTER DATABASE <db> RENAME TO <new_db>;
ALTER DATABASE <db> SET DATA_RETENTION_TIME_IN_DAYS = 7;
DROP DATABASE IF EXISTS <db>;
UNDROP DATABASE <db>;
SHOW DATABASES;
DESCRIBE DATABASE <db>;

CREATE SCHEMA <db>.<schema>;
CREATE SCHEMA IF NOT EXISTS <schema>;
CREATE SCHEMA <schema> CLONE <source_schema>;
ALTER SCHEMA <schema> RENAME TO <new_schema>;
DROP SCHEMA IF EXISTS <schema>;
UNDROP SCHEMA <schema>;
SHOW SCHEMAS IN DATABASE <db>;
DESCRIBE SCHEMA <db>.<schema>;
```

Fully qualified name: `DATABASE.SCHEMA.OBJECT`.

# 5. Virtual warehouses and compute

```sql
CREATE WAREHOUSE <wh>
  WAREHOUSE_SIZE = XSMALL
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE
  COMMENT = 'Training warehouse';

CREATE OR REPLACE WAREHOUSE <wh>
  WAREHOUSE_SIZE = LARGE
  MIN_CLUSTER_COUNT = 1
  MAX_CLUSTER_COUNT = 3
  SCALING_POLICY = STANDARD
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE;

ALTER WAREHOUSE <wh> SET WAREHOUSE_SIZE = MEDIUM;
ALTER WAREHOUSE <wh> SET AUTO_SUSPEND = 120;
ALTER WAREHOUSE <wh> SET AUTO_RESUME = TRUE;
ALTER WAREHOUSE <wh> SUSPEND;
ALTER WAREHOUSE <wh> RESUME;
ALTER WAREHOUSE <wh> ABORT ALL QUERIES;
ALTER WAREHOUSE <wh> SET RESOURCE_MONITOR = <monitor>;
DROP WAREHOUSE IF EXISTS <wh>;

SHOW WAREHOUSES;
DESCRIBE WAREHOUSE <wh>;
SHOW PARAMETERS IN WAREHOUSE <wh>;
```

Notes:
- Vertical scale: change `WAREHOUSE_SIZE`.
- Multi-cluster: set `MIN_CLUSTER_COUNT` and `MAX_CLUSTER_COUNT` (edition/feature dependent).
- Auto-suspend/resume manages idle compute.
- Multi-cluster primarily helps concurrency/queueing; it does not guarantee a single query runs faster.

# 6. Tables and data types

## 6.1 Create and alter tables

```sql
CREATE TABLE <table_name> (
  ID NUMBER(38,0) NOT NULL,
  NAME VARCHAR(200),
  AMOUNT NUMBER(12,2),
  IS_ACTIVE BOOLEAN,
  CREATED_AT TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP(),
  ATTRIBUTES VARIANT,
  CONSTRAINT PK_<table> PRIMARY KEY (ID)
);

CREATE TABLE <table_name> LIKE <source_table>;
CREATE TABLE <table_name> CLONE <source_table>;
CREATE TABLE <table_name> AS SELECT ...;
CREATE TEMPORARY TABLE <table_name> (...);
CREATE TRANSIENT TABLE <table_name> (...);

ALTER TABLE <table_name> ADD COLUMN <col> VARCHAR;
ALTER TABLE <table_name> DROP COLUMN <col>;
ALTER TABLE <table_name> RENAME COLUMN <old> TO <new>;
ALTER TABLE <table_name> ALTER COLUMN <col> SET NOT NULL;
ALTER TABLE <table_name> ALTER COLUMN <col> DROP NOT NULL;
ALTER TABLE <table_name> SWAP WITH <other_table>;
TRUNCATE TABLE <table_name>;
DROP TABLE IF EXISTS <table_name>;
UNDROP TABLE <table_name>;
SHOW TABLES IN SCHEMA <db>.<schema>;
DESCRIBE TABLE <table_name>;
```

## 6.2 Common data types

| Type family | Types/examples |
|---|---|
| Exact numeric | NUMBER, DECIMAL, NUMERIC, INT, INTEGER, BIGINT |
| Approximate numeric | FLOAT, FLOAT4, FLOAT8, DOUBLE |
| Text | VARCHAR, STRING, TEXT, CHAR |
| Boolean | BOOLEAN |
| Date/time | DATE, TIME, TIMESTAMP_NTZ, TIMESTAMP_LTZ, TIMESTAMP_TZ |
| Binary | BINARY |
| Semi-structured | VARIANT, OBJECT, ARRAY |
| Geospatial | GEOGRAPHY, GEOMETRY |
| Vector | VECTOR (supported dimensions/types depend on feature availability) |

Prefer NUMBER for exact decimal/currency arithmetic; FLOAT is approximate.

# 7. Views and materialized views

```sql
CREATE [OR REPLACE] VIEW <view_name> AS
SELECT ...;

CREATE SECURE VIEW <view_name> AS
SELECT ...;

CREATE MATERIALIZED VIEW <mv_name> AS
SELECT ...;

ALTER VIEW <view_name> SET SECURE;
ALTER VIEW <view_name> RENAME TO <new_name>;
DROP VIEW <view_name>;
SHOW VIEWS;
DESCRIBE VIEW <view_name>;
```

A standard view stores a query definition. A materialized view stores maintained results and has additional storage/maintenance considerations. Secure views protect definition/metadata exposure; they do not replace grants or row/column policies.

# 8. SELECT, filtering, joins and set operations

```sql
SELECT <select_list>
FROM <table_or_view>
WHERE <predicate>
GROUP BY <expression>
HAVING <aggregate_predicate>
QUALIFY <window_predicate>
ORDER BY <expression> [ASC|DESC]
LIMIT <n> OFFSET <n>;

SELECT DISTINCT <columns> FROM <table>;
SELECT TOP <n> * FROM <table>;
SELECT * EXCLUDE (<col>) FROM <table>;
SELECT * RENAME (<old> AS <new>) FROM <table>;
SELECT * REPLACE (<expr> AS <col>) FROM <table>;

SELECT ... FROM A INNER JOIN B ON A.ID = B.ID;
SELECT ... FROM A LEFT JOIN B ON A.ID = B.ID;
SELECT ... FROM A RIGHT JOIN B ON A.ID = B.ID;
SELECT ... FROM A FULL OUTER JOIN B ON A.ID = B.ID;
SELECT ... FROM A CROSS JOIN B;
SELECT ... FROM A JOIN B USING (ID);

SELECT ... FROM A
UNION [ALL]
SELECT ... FROM B;

SELECT ... FROM A
INTERSECT
SELECT ... FROM B;

SELECT ... FROM A
MINUS
SELECT ... FROM B;
```

Other query forms:

```sql
WITH cte AS (
  SELECT ... FROM <table>
)
SELECT * FROM cte;

WITH RECURSIVE hierarchy AS (
  SELECT ...
  UNION ALL
  SELECT ...
  FROM <table> t JOIN hierarchy h ON ...
)
SELECT * FROM hierarchy;

SELECT ...
FROM <table>
QUALIFY ROW_NUMBER() OVER (
  PARTITION BY <key>
  ORDER BY <timestamp> DESC
) = 1;

SELECT ...
FROM <table>
SAMPLE (10);

SELECT ...
FROM <table>
PIVOT (SUM(<measure>) FOR <category> IN ('A','B'));

SELECT ...
FROM <table>
UNPIVOT (<value> FOR <column_name> IN (<col1>, <col2>));
```

# 9. Aggregates, window functions and analytic syntax

```sql
SELECT
  COUNT(*),
  COUNT(DISTINCT <col>),
  SUM(<col>),
  AVG(<col>),
  MIN(<col>),
  MAX(<col>),
  MEDIAN(<col>),
  APPROX_COUNT_DISTINCT(<col>)
FROM <table>;

SELECT
  <key>,
  ROW_NUMBER() OVER (PARTITION BY <key> ORDER BY <date> DESC) AS RN,
  RANK() OVER (ORDER BY <metric> DESC) AS RANK_NO,
  DENSE_RANK() OVER (ORDER BY <metric> DESC) AS DENSE_RANK_NO,
  LAG(<value>) OVER (PARTITION BY <key> ORDER BY <date>) AS PREV_VALUE,
  LEAD(<value>) OVER (PARTITION BY <key> ORDER BY <date>) AS NEXT_VALUE,
  SUM(<amount>) OVER (
    PARTITION BY <key>
    ORDER BY <date>
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
  ) AS RUNNING_TOTAL
FROM <table>;
```

# 10. DML — insert, update, delete, merge

```sql
INSERT INTO <table> (col1, col2)
VALUES (value1, value2), (value3, value4);

INSERT INTO <target> (col1, col2)
SELECT col1, col2 FROM <source>;

UPDATE <table>
SET <col> = <value>
WHERE <condition>;

DELETE FROM <table>
WHERE <condition>;

MERGE INTO <target> t
USING <source> s
ON t.ID = s.ID
WHEN MATCHED THEN
  UPDATE SET t.VALUE = s.VALUE
WHEN NOT MATCHED THEN
  INSERT (ID, VALUE) VALUES (s.ID, s.VALUE);

COPY INTO <table> FROM ...; -- see loading section
```

# 11. Semi-structured data — VARIANT, OBJECT, ARRAY, FLATTEN

```sql
SELECT PARSE_JSON('{"customer":{"id":101},"items":[1,2]}');

SELECT payload:customer:id::NUMBER AS CUSTOMER_ID
FROM <table>;

SELECT payload:items[0] AS FIRST_ITEM
FROM <table>;

SELECT OBJECT_CONSTRUCT('id', ID, 'name', NAME) FROM <table>;
SELECT ARRAY_CONSTRUCT(1, 2, 3);
SELECT ARRAY_AGG(<expr>) FROM <table>;
SELECT OBJECT_AGG(<key>, <value>) FROM <table>;

SELECT f.VALUE, f.INDEX, f.PATH, f.KEY
FROM <table> t,
LATERAL FLATTEN(INPUT => t.PAYLOAD:items) f;

SELECT TRY_PARSE_JSON(<varchar_column>) FROM <table>;
SELECT TO_VARIANT(<expression>);
SELECT AS_VARCHAR(<variant_expression>);
SELECT AS_NUMBER(<variant_expression>);
```

# 12. Stages and file formats

## 12.1 File formats

```sql
CREATE FILE FORMAT <ff>
  TYPE = CSV
  FIELD_DELIMITER = ','
  SKIP_HEADER = 1
  FIELD_OPTIONALLY_ENCLOSED_BY = '"'
  EMPTY_FIELD_AS_NULL = TRUE
  NULL_IF = ('NULL', 'null');

CREATE FILE FORMAT <json_ff>
  TYPE = JSON
  STRIP_OUTER_ARRAY = TRUE;

CREATE FILE FORMAT <parquet_ff>
  TYPE = PARQUET;

ALTER FILE FORMAT <ff> SET SKIP_HEADER = 1;
DROP FILE FORMAT <ff>;
SHOW FILE FORMATS;
DESCRIBE FILE FORMAT <ff>;
```

## 12.2 Internal and external stages

```sql
CREATE STAGE <stage_name>;
CREATE STAGE <stage_name> FILE_FORMAT = <ff>;

CREATE OR REPLACE STAGE <external_stage>
  URL = 'azure://<storage-account>.blob.core.windows.net/<container>/'
  STORAGE_INTEGRATION = <integration>;

ALTER STAGE <stage_name> SET DIRECTORY = (ENABLE = TRUE);
DROP STAGE <stage_name>;
SHOW STAGES;
DESCRIBE STAGE <stage_name>;

LIST @<stage_name>;
LS @<stage_name>; -- SnowSQL client command

PUT file://<local_path> @<stage_name> AUTO_COMPRESS = TRUE;
GET @<stage_name>/<path> file://<local_directory>;
REMOVE @<stage_name>/<path>;
```

PUT/GET are client-side commands supported by SnowSQL and applicable clients; they are not ordinary server-side SQL statements in every interface.

# 13. Loading data — COPY INTO and Snowpipe

## 13.1 COPY INTO table

```sql
COPY INTO <target_table>
FROM @<stage_name>/<path>
FILE_FORMAT = (FORMAT_NAME = <file_format>)
PATTERN = '.*[.]csv'
ON_ERROR = 'ABORT_STATEMENT';

COPY INTO <target_table>
FROM @<stage_name>
FILE_FORMAT = (TYPE = CSV SKIP_HEADER = 1)
MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE;

COPY INTO <target_table>
FROM @<stage_name>
VALIDATION_MODE = RETURN_ERRORS;

SELECT *
FROM TABLE(VALIDATE(<target_table>, JOB_ID => '<copy_query_id>'));

COPY_HISTORY is available through Information Schema / Account Usage history interfaces.
```

## 13.2 COPY INTO location — unload

```sql
COPY INTO @<stage_name>/exports/orders_
FROM (SELECT * FROM <table>)
FILE_FORMAT = (TYPE = CSV FIELD_OPTIONALLY_ENCLOSED_BY = '"')
HEADER = TRUE
SINGLE = FALSE
OVERWRITE = TRUE;
```

## 13.3 Snowpipe

```sql
CREATE PIPE <pipe_name> AUTO_INGEST = TRUE AS
COPY INTO <target_table>
FROM @<stage_name>
FILE_FORMAT = (FORMAT_NAME = <file_format>);

SHOW PIPES;
DESC PIPE <pipe_name>;
SELECT SYSTEM$PIPE_STATUS('<pipe_name>');
ALTER PIPE <pipe_name> REFRESH;
DROP PIPE <pipe_name>;
```

Auto-ingest requires cloud event notification configuration and supported integration setup. Snowpipe uses serverless compute.

# 14. Streams — change data capture

```sql
CREATE STREAM <stream_name> ON TABLE <source_table>;
CREATE STREAM <append_stream> ON TABLE <source_table> APPEND_ONLY = TRUE;
CREATE STREAM <insert_stream> ON TABLE <source_table> SHOW_INITIAL_ROWS = TRUE;

SHOW STREAMS;
DESCRIBE STREAM <stream_name>;
SELECT * FROM <stream_name>;
SELECT SYSTEM$STREAM_HAS_DATA('<stream_name>');

CREATE TABLE <target> LIKE <source>;
INSERT INTO <target>
SELECT * FROM <stream_name>;

DROP STREAM <stream_name>;
```

Stream metadata columns include `METADATA$ACTION`, `METADATA$ISUPDATE`, and `METADATA$ROW_ID`. A stream tracks an offset/change set; it is not an independent copy. A committed DML transaction consuming stream records advances the offset; SELECT alone does not consume it.

# 15. Tasks and task graphs

```sql
CREATE TASK <task_name>
  WAREHOUSE = <warehouse>
  SCHEDULE = '5 MINUTE'
  WHEN SYSTEM$STREAM_HAS_DATA('<stream_name>')
AS
  INSERT INTO <target>
  SELECT * FROM <stream_name>;

CREATE TASK <serverless_task>
  SCHEDULE = 'USING CRON 0 8 * * * UTC'
  USER_TASK_MANAGED_INITIAL_WAREHOUSE_SIZE = 'XSMALL'
AS
  CALL <procedure_name>();

ALTER TASK <task_name> RESUME;
ALTER TASK <task_name> SUSPEND;
ALTER TASK <task_name> SET SCHEDULE = '10 MINUTE';
EXECUTE TASK <task_name>;

SHOW TASKS;
DESCRIBE TASK <task_name>;
SELECT * FROM TABLE(INFORMATION_SCHEMA.TASK_HISTORY());
SELECT * FROM SNOWFLAKE.ACCOUNT_USAGE.TASK_HISTORY;

CREATE TASK <child_task>
  WAREHOUSE = <warehouse>
  AFTER <root_task>
AS
  CALL <procedure_name>();
```

Tasks are created suspended. Resume the root task to start a task graph. Serverless task syntax and allowed properties depend on the task configuration.

# 16. Sequences, UDFs and stored procedures

## 16.1 Sequence

```sql
CREATE SEQUENCE <seq> START = 1 INCREMENT = 1;
SELECT <seq>.NEXTVAL;
SELECT <seq>.NEXTVAL FROM TABLE(GENERATOR(ROWCOUNT => 5));
SHOW SEQUENCES;
DROP SEQUENCE <seq>;
```

## 16.2 SQL scalar UDF

```sql
CREATE FUNCTION <function_name>(x NUMBER)
RETURNS NUMBER
LANGUAGE SQL
AS
$$
  x * 1.18
$$;

SELECT <function_name>(100);
DROP FUNCTION <function_name>(NUMBER);
```

## 16.3 SQL stored procedure / Snowflake Scripting

```sql
CREATE OR REPLACE PROCEDURE <procedure_name>(p_id NUMBER)
RETURNS VARCHAR
LANGUAGE SQL
EXECUTE AS CALLER
AS
$$
DECLARE
  v_count NUMBER;
BEGIN
  SELECT COUNT(*) INTO :v_count
  FROM <table>
  WHERE ID = :p_id;

  RETURN 'Rows=' || v_count;
END;
$$;

CALL <procedure_name>(101);
SHOW PROCEDURES;
DROP PROCEDURE <procedure_name>(NUMBER);
```

Snowflake Scripting building blocks:

```sql
DECLARE
  v_total NUMBER DEFAULT 0;
BEGIN
  LET v_message := 'Hello';
  v_total := 10;

  IF (v_total > 0) THEN
    RETURN v_message;
  ELSE
    RETURN 'Empty';
  END IF;
END;
```

## 16.4 JavaScript/Python procedure and UDF

Snowflake supports multiple handler languages. General patterns:

```sql
CREATE FUNCTION <py_udf>(x NUMBER)
RETURNS NUMBER
LANGUAGE PYTHON
RUNTIME_VERSION = '3.11'
HANDLER = 'compute'
AS
$$
def compute(x):
    return x * 2
$$;

CREATE PROCEDURE <py_proc>()
RETURNS VARCHAR
LANGUAGE PYTHON
RUNTIME_VERSION = '3.11'
HANDLER = 'run'
AS
$$
def run(session):
    return "done"
$$;
```

Runtime versions, packages, handler signatures and supported features change; verify current documentation before deployment.

# 17. Transactions

```sql
BEGIN;
BEGIN TRANSACTION;

INSERT INTO <table> VALUES (...);
UPDATE <table> SET ... WHERE ...;

COMMIT;
ROLLBACK;
ROLLBACK TO SAVEPOINT <savepoint_name>;

SHOW TRANSACTIONS;
```

Snowflake supports transaction semantics with important DDL auto-commit behavior. Do not assume DDL can be rolled back like ordinary DML. Review transaction documentation for implicit commits and stored-procedure transaction rules.

# 18. Time Travel, Fail-safe, clone and recovery

```sql
SELECT * FROM <table> AT (OFFSET => -3600);
SELECT * FROM <table> AT (TIMESTAMP => '2026-01-01 10:00:00'::TIMESTAMP);
SELECT * FROM <table> BEFORE (STATEMENT => '<query_id>');

CREATE TABLE <clone_table> CLONE <source_table>;
CREATE TABLE <clone_table> CLONE <source_table>
  AT (OFFSET => -3600);

UNDROP TABLE <table>;
UNDROP SCHEMA <schema>;
UNDROP DATABASE <database>;
```

Time Travel is customer-accessible within retention. Fail-safe is Snowflake-assisted recovery for eligible permanent data after Time Travel; it is not a query clause or normal self-service restore command.

# 19. Cloning

```sql
CREATE DATABASE <clone_db> CLONE <source_db>;
CREATE SCHEMA <clone_schema> CLONE <source_schema>;
CREATE TABLE <clone_table> CLONE <source_table>;

CREATE TABLE <clone_table> CLONE <source_table>
  AT (TIMESTAMP => '<timestamp>'::TIMESTAMP);
```

Cloning is generally zero-copy initially through metadata references; subsequent changes create additional storage as needed. Object-type and privilege behavior can vary.

# 20. RBAC — roles, grants and revokes

```sql
CREATE ROLE <role>;
CREATE USER <user>
  PASSWORD = '<secure-secret>'
  DEFAULT_ROLE = <role>
  DEFAULT_WAREHOUSE = <warehouse>;

GRANT ROLE <role> TO USER <user>;
GRANT ROLE <child_role> TO ROLE <parent_role>;

GRANT USAGE ON WAREHOUSE <wh> TO ROLE <role>;
GRANT USAGE ON DATABASE <db> TO ROLE <role>;
GRANT USAGE ON SCHEMA <db>.<schema> TO ROLE <role>;
GRANT SELECT ON TABLE <db>.<schema>.<table> TO ROLE <role>;
GRANT SELECT ON ALL TABLES IN SCHEMA <db>.<schema> TO ROLE <role>;
GRANT SELECT ON FUTURE TABLES IN SCHEMA <db>.<schema> TO ROLE <role>;

GRANT OWNERSHIP ON TABLE <table> TO ROLE <role> COPY CURRENT GRANTS;

REVOKE SELECT ON TABLE <table> FROM ROLE <role>;
REVOKE ROLE <role> FROM USER <user>;

SHOW ROLES;
SHOW USERS;
SHOW GRANTS TO ROLE <role>;
SHOW GRANTS ON TABLE <table>;
SHOW GRANTS OF ROLE <role>;
DESCRIBE USER <user>;
```

Typical table query prerequisites: warehouse USAGE, database USAGE, schema USAGE, and SELECT on the object.

# 21. Masking policies, row access policies and tags

## 21.1 Masking policy

```sql
CREATE MASKING POLICY <mask_policy>
AS (val VARCHAR)
RETURNS VARCHAR ->
  CASE
    WHEN IS_ROLE_IN_SESSION('PII_READER') THEN val
    ELSE '********'
  END;

ALTER TABLE <table>
  MODIFY COLUMN <sensitive_col>
  SET MASKING POLICY <mask_policy>;

ALTER TABLE <table>
  MODIFY COLUMN <sensitive_col>
  UNSET MASKING POLICY;

DROP MASKING POLICY <mask_policy>;
SHOW MASKING POLICIES;
```

## 21.2 Row access policy

```sql
CREATE ROW ACCESS POLICY <row_policy>
AS (region VARCHAR)
RETURNS BOOLEAN ->
  CASE
    WHEN IS_ROLE_IN_SESSION('REGION_ADMIN') THEN TRUE
    WHEN CURRENT_ROLE() = 'EAST_ANALYST' AND region = 'EAST' THEN TRUE
    ELSE FALSE
  END;

ALTER TABLE <table>
  ADD ROW ACCESS POLICY <row_policy> ON (<region_column>);

ALTER TABLE <table>
  DROP ROW ACCESS POLICY <row_policy>;

SHOW ROW ACCESS POLICIES;
```

## 21.3 Tags and classification

```sql
CREATE TAG <tag_name> COMMENT = 'Classification label';

ALTER TABLE <table> SET TAG <tag_name> = 'CONFIDENTIAL';
ALTER TABLE <table> MODIFY COLUMN <col>
  SET TAG <tag_name> = 'PII';

ALTER TABLE <table> UNSET TAG <tag_name>;
SHOW TAGS;
```

Tag-based masking:

```sql
ALTER TAG <tag_name> SET MASKING POLICY <mask_policy>;
```

Tags classify metadata; they do not independently enforce access restrictions.

# 22. Authentication, network rules and policies

## 22.1 Authentication policy

```sql
CREATE AUTHENTICATION POLICY <policy>
  AUTHENTICATION_METHODS = ('PASSWORD', 'SAML', 'OAUTH')
  MFA_ENROLLMENT = REQUIRED;

ALTER USER <user> SET AUTHENTICATION POLICY <policy>;
ALTER ACCOUNT SET AUTHENTICATION POLICY <policy>;
SHOW AUTHENTICATION POLICIES;
```

Exact allowed methods and property values are subject to current Snowflake syntax and account integrations. Test user-level policies before account-wide enforcement.

## 22.2 Network rule and network policy

```sql
CREATE NETWORK RULE <rule>
  MODE = INGRESS
  TYPE = IPV4
  VALUE_LIST = ('<approved-ip>/32');

CREATE NETWORK POLICY <policy>
  ALLOWED_NETWORK_RULE_LIST = ('<rule>')
  BLOCKED_NETWORK_RULE_LIST = ()
  COMMENT = 'Approved ingress';

ALTER USER <user> SET NETWORK_POLICY = <policy>;
ALTER ACCOUNT SET NETWORK_POLICY = <policy>;

SHOW NETWORK RULES;
SHOW NETWORK POLICIES;
DESCRIBE NETWORK POLICY <policy>;
```

Use real approved corporate egress ranges only. Documentation IPs are not valid production allowlists.

# 23. Resource monitors and budgets

```sql
CREATE RESOURCE MONITOR <monitor>
  WITH CREDIT_QUOTA = 100
  FREQUENCY = MONTHLY
  START_TIMESTAMP = IMMEDIATELY
  TRIGGERS
    ON 80 PERCENT DO NOTIFY
    ON 100 PERCENT DO SUSPEND;

ALTER WAREHOUSE <wh> SET RESOURCE_MONITOR = <monitor>;
ALTER ACCOUNT SET RESOURCE_MONITOR = <monitor>;
SHOW RESOURCE MONITORS;
DESCRIBE RESOURCE MONITOR <monitor>;
DROP RESOURCE MONITOR <monitor>;
```

Actions: NOTIFY, SUSPEND, SUSPEND_IMMEDIATE. Resource monitors primarily monitor warehouse credits; Snowflake Budgets cover supported broader service consumption.

# 24. Secure sharing and listings

Provider-side:

```sql
CREATE SHARE <share>;
GRANT USAGE ON DATABASE <db> TO SHARE <share>;
GRANT USAGE ON SCHEMA <db>.<schema> TO SHARE <share>;
GRANT SELECT ON TABLE <db>.<schema>.<table> TO SHARE <share>;
ALTER SHARE <share> ADD ACCOUNTS = <consumer_account_identifier>;
SHOW SHARES;
DESCRIBE SHARE <share>;
```

Consumer-side:

```sql
CREATE DATABASE <imported_db>
  FROM SHARE <provider_account>.<share>;

GRANT IMPORTED PRIVILEGES ON DATABASE <imported_db>
  TO ROLE <consumer_role>;

SHOW DATABASES;
```

Additional commands:

```sql
ALTER SHARE <share> REMOVE ACCOUNTS = <consumer_account_identifier>;
DROP SHARE <share>;
SHOW IMPORTED PRIVILEGES;
```

Shares expose supported provider objects read-only to consumers. Provider pays storage; consumer pays compute for its queries. Cross-region/cross-cloud distribution depends on listings and supported auto-fulfillment configuration.

# 25. Replication and failover groups

Illustrative templates; require eligible editions, organization/account setup, supported regions and privileges.

```sql
CREATE REPLICATION GROUP <rep_group>
  OBJECT_TYPES = DATABASES
  ALLOWED_DATABASES = <db>
  ALLOWED_ACCOUNTS = <org>.<target_account>
  REPLICATION_SCHEDULE = '10 MINUTE';

CREATE REPLICATION GROUP <rep_group>
  AS REPLICA OF <org>.<source_account>.<rep_group>;

ALTER REPLICATION GROUP <rep_group> REFRESH;

CREATE FAILOVER GROUP <failover_group>
  OBJECT_TYPES = USERS, ROLES, WAREHOUSES, DATABASES
  ALLOWED_DATABASES = <db>
  ALLOWED_ACCOUNTS = <org>.<target_account>
  REPLICATION_SCHEDULE = '10 MINUTE';

CREATE FAILOVER GROUP <failover_group>
  AS REPLICA OF <org>.<source_account>.<failover_group>;

ALTER FAILOVER GROUP <failover_group> REFRESH;
ALTER FAILOVER GROUP <failover_group> PRIMARY;

SHOW REPLICATION GROUPS;
SHOW FAILOVER GROUPS;
DESCRIBE FAILOVER GROUP <failover_group>;
```

Replication is refresh-based, not necessarily synchronous. A secondary is normally read-only until promotion. Failover promotes the secondary; failback is a controlled return after recovery and synchronization.

# 26. Query performance and diagnostics

```sql
EXPLAIN USING TABULAR
SELECT ...;

SELECT *
FROM TABLE(INFORMATION_SCHEMA.QUERY_HISTORY(
  END_TIME_RANGE_START => DATEADD('hour', -1, CURRENT_TIMESTAMP()),
  RESULT_LIMIT => 100
));

SELECT *
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
ORDER BY START_TIME DESC
LIMIT 100;

SELECT SYSTEM$CLUSTERING_INFORMATION('<db>.<schema>.<table>');
SELECT SYSTEM$ESTIMATE_QUERY_ACCELERATION('<query_id>');
```

Snowsight Query Profile is the visual operator-level diagnostic. Review partitions scanned/total, bytes scanned, spill, queueing, operator time and expensive joins/scans. Function availability and exact arguments should be checked in current docs.

# 27. Monitoring, access history and object metadata

```sql
SELECT * FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
ORDER BY EVENT_TIMESTAMP DESC;

SELECT * FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY
ORDER BY QUERY_START_TIME DESC;

SELECT * FROM SNOWFLAKE.ACCOUNT_USAGE.OBJECT_DEPENDENCIES;

SELECT * FROM SNOWFLAKE.ACCOUNT_USAGE.TAG_REFERENCES;

SELECT * FROM TABLE(INFORMATION_SCHEMA.POLICY_REFERENCES(
  REF_ENTITY_NAME => '<db>.<schema>.<object>',
  REF_ENTITY_DOMAIN => 'TABLE'
));

SHOW PARAMETERS IN ACCOUNT;
SHOW PARAMETERS IN DATABASE <db>;
SHOW GRANTS TO ROLE <role>;
SHOW GRANTS ON <object_type> <object_name>;
```

Account Usage views have view-specific latency. ACCESS_HISTORY requires Enterprise Edition or higher and does not represent every possible statement/activity.

# 28. Functions and expressions quick index

| Category | Common functions/operators |
|---|---|
| Null handling | COALESCE, IFNULL, NVL, NULLIF, ZEROIFNULL |
| Conditional | CASE, IFF, DECODE |
| Cast/convert | CAST, TRY_CAST, TO_VARCHAR, TO_NUMBER, TO_DATE |
| String | CONCAT, ||, UPPER, LOWER, TRIM, SPLIT, SPLIT_PART, REGEXP_REPLACE |
| Date/time | CURRENT_DATE, CURRENT_TIMESTAMP, DATEADD, DATEDIFF, DATE_TRUNC, LAST_DAY |
| Numeric | ROUND, TRUNC, CEIL, FLOOR, ABS, MOD |
| Arrays/objects | ARRAY_CONSTRUCT, OBJECT_CONSTRUCT, ARRAY_AGG, OBJECT_AGG, FLATTEN |
| Semi-structured | PARSE_JSON, TRY_PARSE_JSON, TO_VARIANT, GET, GET_PATH |
| Hash/encoding | HASH, SHA2, MD5, BASE64_ENCODE, BASE64_DECODE |
| Window | ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, FIRST_VALUE, LAST_VALUE |
| Approximate | APPROX_COUNT_DISTINCT, APPROX_PERCENTILE |

# 29. Useful SHOW, DESCRIBE and INFORMATION_SCHEMA patterns

```sql
SHOW DATABASES;
SHOW SCHEMAS;
SHOW TABLES;
SHOW VIEWS;
SHOW WAREHOUSES;
SHOW USERS;
SHOW ROLES;
SHOW GRANTS;
SHOW STAGES;
SHOW FILE FORMATS;
SHOW PIPES;
SHOW STREAMS;
SHOW TASKS;
SHOW SHARES;

DESCRIBE TABLE <table>;
DESCRIBE VIEW <view>;
DESCRIBE WAREHOUSE <warehouse>;
DESCRIBE STAGE <stage>;

SELECT *
FROM <db>.INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = '<schema>';

SELECT *
FROM <db>.INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = '<table>';
```

# 30. SnowSQL and command-line reminders

SnowSQL is a client. Its client commands are distinct from server-side SQL.

```bash
snowsql -a <account_identifier> -u <username>
snowsql -c <connection_name>
snowsql -f script.sql
snowsql -q "SELECT CURRENT_VERSION();"
```

Common SnowSQL client commands:

```text
!help
!connect <connection_name>
!disconnect
!source <file_path>
!set variable_substitution=true
!define variable=value
!print <text>
!exit
```

PUT/GET are SnowSQL-supported client commands for local file transfer to/from stages. Store credentials securely; do not hard-code passwords or private keys in scripts or Git.

# 31. Snowpark SQL-adjacent reminders

Snowpark is a programming API, not a replacement SQL dialect. Typical Python pattern:

```python
from snowflake.snowpark import Session
from snowflake.snowpark.functions import col

session = Session.builder.configs(connection_parameters).create()
df = session.table("DB.SCHEMA.TABLE")
result = df.filter(col("STATUS") == "ACTIVE").select("ID", "STATUS")
result.show()
session.close()
```

Snowpark DataFrame operations are often lazily evaluated until an action such as show, collect or write is invoked.

# 32. Common command patterns to memorize

| Need | Command/pattern |
|---|---|
| Current context | CURRENT_ROLE(), CURRENT_WAREHOUSE(), CURRENT_DATABASE(), CURRENT_SCHEMA() |
| Inspect object | SHOW, DESCRIBE |
| Recover dropped object | UNDROP |
| Historical data | AT / BEFORE |
| Fast copy environment | CLONE |
| Load staged files | COPY INTO table |
| Unload query/table | COPY INTO @stage |
| Continuous file ingestion | PIPE / Snowpipe |
| Capture table changes | STREAM |
| Schedule SQL | TASK |
| Run procedural logic | CALL procedure |
| Generate key values | SEQUENCE.NEXTVAL |
| Column protection | MASKING POLICY |
| Row filtering | ROW ACCESS POLICY |
| Label/classify | TAG |
| Control object privileges | GRANT / REVOKE |
| Limit warehouse credits | RESOURCE MONITOR |
| Share data | CREATE SHARE |
| Cross-account DR | REPLICATION GROUP / FAILOVER GROUP |
| Investigate SQL execution | QUERY_HISTORY |
| Investigate object access | ACCESS_HISTORY |
| Inspect dependencies | OBJECT_DEPENDENCIES |

# 33. Safety and syntax reminders

1. Always qualify object names when working across databases/schemas.
2. Verify current role and warehouse before running DDL or expensive queries.
3. Use a WHERE clause carefully with UPDATE and DELETE.
4. Do not run DROP, CREATE OR REPLACE, ALTER ACCOUNT or account-wide policy changes casually.
5. Use least-privilege roles; avoid using ACCOUNTADMIN for routine development.
6. Test network/authentication policies on a limited user before account-wide rollout.
7. Treat stage URLs, storage integrations, keys and credentials as sensitive.
8. Confirm edition, region and cloud support for advanced features.
9. Validate less-common syntax against current official docs; Snowflake adds and changes features.
10. Keep this cheat sheet updated as new domains and lessons are completed.

## Official reference

- Snowflake SQL command reference: https://docs.snowflake.com/en/sql-reference-commands
- Snowflake SQL language reference: https://docs.snowflake.com/en/sql-reference
- Snowflake functions reference: https://docs.snowflake.com/en/sql-reference-functions
- Snowflake Scripting: https://docs.snowflake.com/en/developer-guide/snowflake-scripting/index
- Snowflake COPY INTO: https://docs.snowflake.com/en/sql-reference/sql/copy-into-table

## Learning repository links

- [Domain 1 complete lessons](domain-1-ai-data-cloud-features-and-architecture.md)
- [Domain 2 complete lessons](domain-2-account-management-and-data-governance.md)
- [Domain 1 quick-reference cheat sheet](cheat-sheets/domain-1-cheat-sheet.md)
- [Domain 2 quick-reference cheat sheet](cheat-sheets/domain-2-cheat-sheet.md)
