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



## Topic 2 — Role-Based Access Control (RBAC)

**Status:** Lesson taught; topic quiz passed (5/5, 100%). Hands-on SQL lab provided; execution completion not yet confirmed.

### 1. RBAC fundamentals

Role-Based Access Control (RBAC) centralizes authorization through roles rather than granting every permission directly to every user.

Conceptual flow:

```text
Users
  ↓ are granted
Roles
  ↓ receive
Privileges
  ↓ authorize actions on
Snowflake objects
```

- A user is an identity that authenticates to Snowflake.
- A role is a collection of privileges and can be granted to users or other roles.
- Privileges authorize operations on securable objects.
- A user can have multiple roles; the active role context determines the role-based privileges available to the session.

### 2. Standard system-defined account roles

| Role | Main responsibility |
|---|---|
| ACCOUNTADMIN | Highest-level standard account administration role |
| SECURITYADMIN | Security administration and grant management; has MANAGE GRANTS |
| USERADMIN | User and role administration; has CREATE USER and CREATE ROLE |
| SYSADMIN | Creates and manages warehouses, databases, and other objects |
| PUBLIC | Automatically granted to every user; shared baseline role |

ACCOUNTADMIN is the highest-level standard account role and inherits the capabilities of SYSADMIN and SECURITYADMIN through the system role hierarchy. It should be assigned sparingly.

ORGADMIN is an organization-level role, distinct from the standard account roles listed above.

### 3. Role hierarchy and inheritance

A role can be granted to another role. The receiving (parent) role inherits privileges from the granted (child) role.

Example:

```text
SYSADMIN (parent)
  ├── DATA_ENGINEER (child)
  └── DATA_ANALYST (child)
```

Grant syntax:

```sql
GRANT ROLE DATA_ENGINEER TO ROLE SYSADMIN;
```

Interpretation: SYSADMIN inherits privileges granted to DATA_ENGINEER. The grant direction is important.

### 4. Common object privileges

| Privilege | Purpose |
|---|---|
| USAGE on database | Allows use of the database |
| USAGE on schema | Allows use of the schema |
| USAGE on warehouse | Allows use of the warehouse |
| SELECT | Reads rows from a table or view |
| INSERT | Inserts rows |
| UPDATE | Updates rows |
| DELETE | Deletes rows |
| CREATE TABLE | Creates tables in a schema |
| CREATE SCHEMA | Creates schemas in a database |
| CREATE WAREHOUSE | Creates warehouses, subject to account-level authorization |
| OWNERSHIP | Ownership privilege; provides control over the object subject to Snowflake ownership rules |

To query a table using a warehouse, a role generally needs the required access along the object hierarchy (USAGE on database and schema), SELECT on the table or view, and USAGE on the warehouse.

### 5. Hands-on lab — Snowsight and SnowSQL

Run using an administrative role with the required privileges. ACCOUNTADMIN is convenient for a controlled practice account, but production administration should follow least privilege.

Create roles:

```sql
USE ROLE ACCOUNTADMIN;

CREATE ROLE DATA_ANALYST;
CREATE ROLE DATA_ENGINEER;
```

Grant the analyst role to an existing user (replace the placeholder):

```sql
GRANT ROLE DATA_ANALYST TO USER YOUR_USERNAME;
```

Grant database and schema access:

```sql
GRANT USAGE
ON DATABASE DOMAIN2_DB
TO ROLE DATA_ANALYST;

GRANT USAGE
ON SCHEMA DOMAIN2_DB.ADMIN_LAB
TO ROLE DATA_ANALYST;
```

Grant table read access:

```sql
GRANT SELECT
ON TABLE DOMAIN2_DB.ADMIN_LAB.ADMIN_TEST
TO ROLE DATA_ANALYST;
```

Grant warehouse usage (replace with a warehouse that exists in the account):

```sql
GRANT USAGE
ON WAREHOUSE CERTIFICATION_WH
TO ROLE DATA_ANALYST;
```

Test the role:

```sql
USE ROLE DATA_ANALYST;

SELECT *
FROM DOMAIN2_DB.ADMIN_LAB.ADMIN_TEST;
```

Inspect roles and grants:

```sql
SHOW ROLES;
SHOW GRANTS TO ROLE DATA_ANALYST;
SHOW GRANTS TO USER YOUR_USERNAME;
```

### 6. Existing grants versus future grants

Future grants apply to objects created after the future grant is configured. They do not automatically grant privileges on existing objects.

Grant SELECT on existing tables in a schema:

```sql
GRANT SELECT
ON ALL TABLES IN SCHEMA DOMAIN2_DB.ADMIN_LAB
TO ROLE DATA_ANALYST;
```

Grant SELECT on future tables in a schema:

```sql
GRANT SELECT
ON FUTURE TABLES IN SCHEMA DOMAIN2_DB.ADMIN_LAB
TO ROLE DATA_ANALYST;
```

| Syntax | Scope |
|---|---|
| ON ALL TABLES | Existing tables in the specified scope |
| ON FUTURE TABLES | Tables created in the specified scope after the grant |

### 7. Exam traps

- Granting a child role to a parent role causes the parent to inherit the child's privileges.
- A user can have multiple roles.
- Database USAGE alone does not grant SELECT on a table.
- Querying a table with a warehouse generally requires both data-object privileges and warehouse USAGE.
- Future grants do not retroactively apply to existing objects.
- Ownership is not required merely to query a table.
- ACCOUNTADMIN should not be used as the everyday role for all users.
- ORGADMIN is organization-level, not one of the five standard account roles discussed above.

### 8. Key takeaways

- Users are identities; roles are privilege containers.
- Roles can be granted to users and to other roles.
- A parent role inherits privileges from roles granted to it.
- Understand the distinction between database/schema/warehouse USAGE and table SELECT.
- Know the difference between ALL and FUTURE grants.
- Follow least privilege and avoid routine use of ACCOUNTADMIN.

### 9. Topic 2 quiz — results and explanations

**Score: 5/5 (100%). Passed.**

| Question concept | Correct answer | Explanation |
|---|---|---|
| Highest standard account role | ACCOUNTADMIN | Highest-level standard account administration role. |
| User and role administration | USERADMIN | Has CREATE USER and CREATE ROLE capabilities. |
| Grant DATA_ANALYST to SYSADMIN | SYSADMIN inherits DATA_ANALYST privileges | The receiving parent role inherits the granted child role's privileges. |
| Privileges needed to query a table using a warehouse | USAGE on database; USAGE on schema; SELECT on table; USAGE on warehouse | Required access spans the database hierarchy, table, and compute resource. |
| GRANT SELECT ON FUTURE TABLES | Applies to tables created in the future in the specified scope | It does not retroactively affect existing tables. |

**Assessment record:** All five questions correct, including all four selections on the multi-select question. Score 100%; topic completion gate met.

