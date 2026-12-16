# Domain 2 — Account Management and Data Governance

**Status:** Not yet taught.

This file will be completed progressively as lessons are delivered. No topic, lab, or assessment will be marked complete until taught and verified.

## Learning objectives checklist

To be populated and validated against the current official COF-C03 exam guide.

## Topic-by-topic notes

Each topic will include:
- Concept and terminology
- Internal Snowflake behavior
- Diagram/workflow
- Snowsight and SnowSQL examples where applicable
- Comparisons and exam traps
- Hands-on lab
- Key takeaways
- Topic quiz and score

## Labs

Pending instruction.

## Domain-end summary — must remember

To be completed after all domain topics. This section will contain concise exam-critical facts and distinctions.

## Domain-end syntax cheat sheet

To be completed after all domain topics, with runnable SQL examples and notes on required privileges/roles.

## Domain assessment

Not attempted. Fresh original exam-style assessment required; target score at least 90%.


## Topic 1 — Snowflake account structure

**Status:** Lesson taught; knowledge check passed. Hands-on lab provided; completion not yet confirmed.

### 1. Organization
An organization is the top-level construct used to manage and view multiple Snowflake accounts belonging to an organization. Common account patterns include development, test, production, and analytics accounts.

**Exam distinction:** An organization manages accounts; it is not a database, schema, warehouse, or object container.

### 2. Account
A Snowflake account is the environment users connect to. It contains or manages account-scoped resources such as users, roles, virtual warehouses, databases, security policies, integrations, and account settings.

### 3. Database and schema hierarchy
A database is a logical container for schemas. A schema is a logical container for database objects such as tables, views, stages, sequences, functions, procedures, streams, and tasks.

Logical hierarchy:

`Organization → Account → Database → Schema → Database object`

Example from the e-commerce lab:

`CERT_D1_DB.ECOMMERCE.ORDERS`

Fully qualified object naming convention:

`DATABASE_NAME.SCHEMA_NAME.OBJECT_NAME`

A virtual warehouse is an account-level compute resource; it is not contained inside a database or schema.

### 4. Users and roles — introductory distinction
A user represents an identity that authenticates to Snowflake. A role is a collection of privileges that determines what the active user can do. Detailed RBAC, role hierarchy, grants, and ownership are covered in Topic 2.

### 5. Concept diagram

```text
Organization
  ├── Account: Development
  │     ├── Databases → Schemas → Objects
  │     ├── Users and Roles
  │     └── Virtual Warehouses
  ├── Account: Test
  └── Account: Production
```

Within an account:

```text
Database
  └── Schema
       ├── Table
       ├── View
       ├── Stage
       ├── Sequence
       ├── Function / Procedure
       ├── Stream
       └── Task
```

### 6. Snowsight and SnowSQL lab

The following SQL can be run in a Snowsight worksheet or through SnowSQL, subject to the active role's privileges.

Inspect the current session:

```sql
SELECT
    CURRENT_ORGANIZATION_NAME(),
    CURRENT_ACCOUNT(),
    CURRENT_ACCOUNT_NAME(),
    CURRENT_REGION(),
    CURRENT_USER(),
    CURRENT_ROLE();
```

Inspect databases:

```sql
SHOW DATABASES;
```

Create a practice database and schema:

```sql
CREATE DATABASE DOMAIN2_DB;
CREATE SCHEMA DOMAIN2_DB.ADMIN_LAB;
USE DATABASE DOMAIN2_DB;
USE SCHEMA ADMIN_LAB;
```

Create and populate a test table:

```sql
CREATE TABLE ADMIN_TEST (
    ID NUMBER,
    DESCRIPTION VARCHAR(100)
);

INSERT INTO ADMIN_TEST
VALUES
    (1, 'Account management'),
    (2, 'Data governance');
```

Inspect the objects and query the table:

```sql
SHOW SCHEMAS IN DATABASE DOMAIN2_DB;
SHOW TABLES IN SCHEMA DOMAIN2_DB.ADMIN_LAB;

SELECT *
FROM DOMAIN2_DB.ADMIN_LAB.ADMIN_TEST;
```

**Lab completion:** SQL exercise supplied. Awaiting user's confirmation that it was executed successfully.

### 7. Exam traps and comparisons

| Statement | Correct interpretation |
|---|---|
| An organization manages multiple accounts. | Correct. |
| A schema contains databases. | Incorrect; a database contains schemas. |
| A table belongs to a schema. | Correct. |
| A warehouse is inside a database. | Incorrect; it is an account-level compute resource. |
| A user and a role are interchangeable. | Incorrect; users are identities and roles carry privileges. |
| A database is a compute resource. | Incorrect; it is a logical data container. |

### 8. Key takeaways

- Organization is the top-level construct for managing accounts.
- Users connect to a Snowflake account.
- Databases contain schemas; schemas contain database objects.
- The fully qualified object name is DATABASE.SCHEMA.OBJECT.
- Virtual warehouses provide compute and are separate from the database hierarchy.
- Users authenticate; roles provide the privileges used for authorization.

### 9. Topic 1 quiz — results and explanations

**Score: 5/5 (100%). Passed.**

| Question concept | Correct answer | Explanation |
|---|---|---|
| Top-level organizational construct | Organization | Organizations provide management across Snowflake accounts. |
| Database object hierarchy | Account → Database → Schema → Table | A table is an object in a schema within a database. |
| Warehouse placement | Account level | Warehouses are not nested inside databases or schemas. |
| Fully qualified table name | DATABASE.SCHEMA.TABLE | Three-part object naming identifies the database, schema, and object. |
| User versus role | User is an identity; role carries privileges | Authentication identifies the user; authorization is governed by role privileges. |

**Assessment record:** All five answers correct; 100%. Topic completion gate met.

