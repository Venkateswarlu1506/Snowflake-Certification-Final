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



## Topic 3 — Users and Authentication

**Status:** Lesson taught; hands-on lab reported complete by user. Initial topic quiz: 4/5 (80%). One remediation item remains before the 90% completion gate is met.

### 1. User fundamentals

A Snowflake user represents an identity that can authenticate to an account. User properties can include login name, display name, email, user type, default role, default warehouse, and default namespace.

Creating a user does not automatically grant access to data objects. Authorization depends on roles and privileges.

### 2. User administration SQL

Create a user (illustrative; use a secure unique credential strategy and do not put secrets in source control):

```sql
USE ROLE USERADMIN;

CREATE USER ASHA
  PASSWORD = 'Use_A_Strong_Unique_Password'
  LOGIN_NAME = 'asha'
  DISPLAY_NAME = 'Asha Rao'
  EMAIL = 'asha@example.com'
  DEFAULT_ROLE = 'DATA_ANALYST'
  DEFAULT_WAREHOUSE = 'CERTIFICATION_WH'
  MUST_CHANGE_PASSWORD = TRUE;
```

Grant a role:

```sql
GRANT ROLE DATA_ANALYST TO USER ASHA;
```

Inspect users:

```sql
SHOW USERS;
DESCRIBE USER ASHA;
```

Alter user settings:

```sql
ALTER USER ASHA SET DEFAULT_ROLE = DATA_ANALYST;
ALTER USER ASHA SET DISABLED = TRUE;
ALTER USER ASHA SET DISABLED = FALSE;
```

Drop a practice user only when it is safe to do so:

```sql
DROP USER ASHA;
```

### 3. Authentication versus authorization

- Authentication answers: who are you? Examples include password, MFA, SSO, and key-pair authentication.
- Authorization answers: what can you do? It is controlled by active roles, privileges, and ownership.

A user may authenticate successfully but still be unable to query a table because the active role lacks the necessary privileges.

### 4. Authentication methods

**Password authentication:** Uses a username and password. Follow account password policy and protect credentials.

**MFA:** Requires an additional authentication factor beyond the primary credential. MFA is not synonymous with SSO. Current MFA requirements and supported methods depend on Snowflake's current behavior and authentication policy configuration.

**SSO:** Delegates authentication to an identity provider. SAML 2.0 is commonly used for browser-based SSO; Snowflake also supports OIDC-based federation. The identity provider authenticates the user and returns a trusted assertion/token to Snowflake.

**Key-pair authentication:** Common for programmatic connections. The client holds the private key and uses it to sign an authentication token. The corresponding public key is registered on the Snowflake user. Never register or disclose the private key.

### 5. Key-pair SQL and rotation

Register a public key:

```sql
ALTER USER SERVICE_USER
SET RSA_PUBLIC_KEY = '<public_key_content>';
```

Register a second public key for rotation:

```sql
ALTER USER SERVICE_USER
SET RSA_PUBLIC_KEY_2 = '<new_public_key_content>';
```

The second public-key property supports key rotation. The private key remains securely with the client. Registering a public key does not mean registering the private key.

### 6. User types

Common user types include:

| Type | Typical use |
|---|---|
| PERSON | Human users |
| SERVICE | Application and automated workload identities |
| SERVICE_AGENT | Agent-based service workloads |
| LEGACY_SERVICE | Compatibility with older service-user configurations |

Example:

```sql
CREATE USER ANALYST_USER
  TYPE = PERSON
  DEFAULT_ROLE = DATA_ANALYST;

CREATE USER ETL_SERVICE_USER
  TYPE = SERVICE
  DEFAULT_ROLE = DATA_ENGINEER;
```

Choose an appropriate programmatic authentication method for non-interactive service identities.

### 7. Authentication policies

Authentication policies can restrict permitted authentication methods and related authentication behavior. They can be applied to users or at account scope. Account-wide policy changes should be carefully tested to avoid unintended login disruption.

Illustrative policy:

```sql
CREATE AUTHENTICATION POLICY HUMAN_USER_POLICY
  AUTHENTICATION_METHODS = ('PASSWORD', 'SAML', 'OIDC')
  MFA_ENROLLMENT = 'REQUIRED';
```

Apply to a user:

```sql
ALTER USER ANALYST_USER
  SET AUTHENTICATION POLICY HUMAN_USER_POLICY;
```

Account-level application (administrative change; do not run casually in a practice account):

```sql
ALTER ACCOUNT
  SET AUTHENTICATION POLICY HUMAN_USER_POLICY;
```

Inspect policies:

```sql
SHOW AUTHENTICATION POLICIES IN ACCOUNT;
DESCRIBE AUTHENTICATION POLICY HUMAN_USER_POLICY;
```

MFA defaults and enforcement behavior have evolved; use current Snowflake documentation rather than older blanket claims about whether MFA is optional or automatically enforced for every authentication method.

### 8. Hands-on lab — user administration

User reported completing the lab.

Create practice roles:

```sql
USE ROLE USERADMIN;

CREATE ROLE IF NOT EXISTS D2_ANALYST_ROLE;
CREATE ROLE IF NOT EXISTS D2_SERVICE_ROLE;
```

Create a human user (use an appropriate secure authentication setup for the account):

```sql
CREATE USER D2_ANALYST_USER
  TYPE = PERSON
  LOGIN_NAME = 'D2_ANALYST_USER'
  DISPLAY_NAME = 'Domain 2 Analyst'
  EMAIL = 'your-email@example.com'
  DEFAULT_ROLE = D2_ANALYST_ROLE
  MUST_CHANGE_PASSWORD = TRUE;
```

Create a service user:

```sql
CREATE USER D2_ETL_SERVICE
  TYPE = SERVICE
  DEFAULT_ROLE = D2_SERVICE_ROLE;
```

Grant roles:

```sql
GRANT ROLE D2_ANALYST_ROLE TO USER D2_ANALYST_USER;
GRANT ROLE D2_SERVICE_ROLE TO USER D2_ETL_SERVICE;
```

Inspect:

```sql
SHOW USERS LIKE 'D2_%';
DESCRIBE USER D2_ANALYST_USER;
DESCRIBE USER D2_ETL_SERVICE;
SHOW AUTHENTICATION POLICIES IN ACCOUNT;
```

SnowSQL key-pair connection example:

```ini
[connections.keypair]
accountname = YOUR_ACCOUNT_IDENTIFIER
username = D2_ETL_SERVICE
authenticator = SNOWFLAKE_JWT
private_key_file = /secure/path/rsa_key.p8
```

Connect with:

```bash
snowsql -c keypair
```

Keep the private key on the client and out of GitHub and shared documents.

### 9. Exam traps and key takeaways

- Authentication verifies identity; authorization determines permitted actions.
- A user does not automatically receive table privileges when created.
- Register the public key with Snowflake; keep the private key on the client.
- RSA_PUBLIC_KEY_2 supports key rotation.
- SSO delegates authentication to an identity provider; MFA is an additional factor, not another name for SSO.
- Authentication policies control allowed authentication behavior.
- Service identities are intended for application and automated workloads.
- Do not casually apply restrictive account-wide authentication policies.

### 10. Topic 3 quiz — initial results and remediation

**Initial score: 4/5 (80%). Not yet passed the 90% completion gate.**

| Question concept | User answer | Correct answer | Explanation |
|---|---|---|---|
| Authentication versus authorization | Correct | Authentication verifies identity; authorization determines permitted actions | Successful login does not guarantee object privileges. |
| Key registered for key-pair authentication | Both private and public keys | Public key only | The private key is retained securely by the client and signs the token. |
| Unattended application authentication | Service user with programmatic authentication | Same | Dedicated service identities are appropriate for automated workloads. |
| Correct authentication statements | SAML SSO; authentication policies; RSA_PUBLIC_KEY_2 | Same | MFA is not identical to SSO; creating a user does not grant SELECT on all tables. |
| Successful login but insufficient privileges | Missing role privileges | Same | Check the active role and object privileges. |

**Remediation focus:** Public/private key handling. Re-test this distinction before marking Topic 3 passed.


#### Topic 3 remediation retest — focused key-pair authentication
- Result: **3/3 (100%)**.
- All remediation answers correct:
  1. Private key remains securely on the client/application side.
  2. Public-key rotation uses `RSA_PUBLIC_KEY` and `RSA_PUBLIC_KEY_2`.
  3. Snowflake verifies the authentication token using the registered public key.
- Status: Focused remediation passed. The original topic quiz remains 4/5 (80%); Topic 3 completion is pending a fresh assessment with at least 90% (9/10 or better).


#### Topic 3 — Fresh completion assessment
- Result: **10/10 (100%) — PASSED**.
- Answers: 1B, 2B, 3B, 4B, 5B, 6A/B/C/D, 7B, 8B, 9A, 10A/B/C.
- All answers correct. This fresh assessment satisfies the ≥90% topic completion gate.
- Combined record: initial quiz 4/5 (80%); focused key-pair remediation 3/3 (100%); fresh assessment 10/10 (100%). Topic 3 status: **PASSED**.


## Topic 4 — Network Security

### Learning objectives
Understand network policies, network rules, IP allow/block lists, policy attachment and precedence, ingress/egress, private connectivity, inspection commands, and safe administration.

### 1. Network security layers
Network security asks whether a connection originates from an allowed network location/path. Authentication verifies identity; authorization determines permitted actions. Network controls complement, rather than replace, authentication and RBAC.

Conceptual connection path:
Client/application -> network controls -> authentication -> authorization -> Snowflake resources.
Exact enforcement points can vary by connection method and security configuration.

### 2. Network policies
A network policy controls inbound access to the Snowflake service and internal stages based on request origin. Legacy policies can use ALLOWED_IP_LIST and BLOCKED_IP_LIST. New configurations should generally use network rules with policies.
Example legacy syntax (for learning/legacy administration only):
```sql
CREATE NETWORK POLICY CORP_NETWORK_POLICY
  ALLOWED_IP_LIST = ('203.0.113.10/32', '198.51.100.0/24')
  BLOCKED_IP_LIST = ('198.51.100.25/32')
  COMMENT = 'Example corporate network';
```
These are documentation-only IP ranges, not real corporate addresses.

### 3. Network rules
Network rules are schema-level objects grouping related network identifiers. A rule does not itself decide allow/block; the policy assigns it to an allowed or blocked list.
Important properties:
- MODE: INGRESS or EGRESS (depending on the feature/use).
- TYPE: identifier type, such as IPV4, IPV6 (AWS-specific support), AWSVPCEID, AZURELINKID, GCPPSCID.
- VALUE_LIST: identifiers or CIDR ranges.
- COMMENT: purpose documentation.
Example:
```sql
USE DATABASE DOMAIN2_DB;
USE SCHEMA ADMIN_LAB;

CREATE OR REPLACE NETWORK RULE CORP_INGRESS_RULE
  MODE = INGRESS
  TYPE = IPV4
  VALUE_LIST = ('203.0.113.10/32', '198.51.100.0/24')
  COMMENT = 'Approved corporate source IP ranges';

CREATE OR REPLACE NETWORK POLICY CORP_RULE_POLICY
  ALLOWED_NETWORK_RULE_LIST = ('CORP_INGRESS_RULE')
  COMMENT = 'Allow approved corporate ingress';
```
Network rules support IPv4 CIDR ranges, supported IPv6 formats/platforms, and cloud private endpoint identifiers. Exact supported combinations depend on cloud and feature.

### 4. Applying policies and precedence
A policy must be attached to enforce restrictions. Examples:
```sql
ALTER ACCOUNT SET NETWORK_POLICY = CORP_RULE_POLICY;
ALTER USER ANALYST_USER SET NETWORK_POLICY = CORP_RULE_POLICY;
```
Do not execute these activation statements in the training lab with documentation-only IPs.
Precedence: security-integration policy > user policy > account policy. The most specific applicable policy overrides the more general policy. One policy can be associated with an account at a time; a user can have one policy at a time.
Blocked identifiers take precedence over overlapping allowed identifiers. An allowlist restricts access to listed identifiers for that identifier type; other origins of that type are not automatically allowed.

### 5. Ingress, egress, private connectivity
- Ingress: traffic into Snowflake; network policies protect inbound service/internal-stage access.
- Egress: traffic from Snowflake to an external destination; external network access uses network rules and an external access integration.
- Private connectivity options include AWS PrivateLink, Azure Private Link, and Google Cloud Private Service Connect. Private connectivity does not replace authentication or object privileges.

### 6. Inspection and troubleshooting
```sql
SHOW NETWORK POLICIES;
SHOW NETWORK RULES;
DESCRIBE NETWORK POLICY CORP_RULE_POLICY;
DESCRIBE NETWORK RULE CORP_INGRESS_RULE;
SHOW PARAMETERS LIKE 'NETWORK_POLICY' IN ACCOUNT;
SHOW PARAMETERS LIKE 'NETWORK_POLICY' IN USER ANALYST_USER;
```
An unattached policy is not enforcing inbound restrictions. Account-wide activation can interrupt access for users whose source does not match. Verify the real public egress IP/private endpoint identifiers and recovery access before activation.

### 7. Snowsight and SnowSQL lab
1. Use an authorized role (typically SECURITYADMIN or higher for account activation; object privileges also matter).
2. Select DOMAIN2_DB.ADMIN_LAB.
3. Create CORP_INGRESS_RULE and CORP_RULE_POLICY using the examples above.
4. Run SHOW NETWORK RULES and SHOW NETWORK POLICIES.
5. DESCRIBE both objects and inspect their properties.
6. Do not attach the sample policy to the account/user: documentation IPs are not the learner's actual source IP.
The same SQL runs in Snowsight and SnowSQL; SnowSQL connects with `snowsql -c myconnection`.

### 8. Key takeaways / exam traps
- Policy controls access; rule groups network identifiers.
- New designs should generally use network rules, not direct legacy IP lists.
- A policy must be attached to take effect.
- Precedence: security integration > user > account.
- Blocked wins over allowed on overlap.
- Ingress is inbound; egress is outbound.
- External network access is not the same as an inbound network policy.
- Private connectivity is not authentication or authorization.
- Avoid locking yourself out when activating account-wide policies.

### Topic 4 assessment
Pending — administer an original exam-style assessment after the lesson; completion gate is at least 90%.


#### Topic 4 — Network Security initial assessment
- Score: **7/10 (70%)** — below the 90% completion gate; remediation required.
- Submitted answers by question: 1B, 2A, 3C, 4C, 5A, 6B, 7B, 8A, 9A, 10B/C.
- Correct answers: 1B, 2B, 3C, 4C, 5B, 6B, 7B, 8B, 9A, 10B/C.
- Incorrect Q2: Network rule groups network identifiers; network policy determines whether they are allowed or blocked.
- Incorrect Q5: Blocked identifiers take precedence over overlapping allowed identifiers.
- Incorrect Q8: Network rules are schema-level objects, not account-level roles.
- Status: Review these three distinctions, then complete a fresh assessment with at least 9/10.


#### Topic 4 — Focused remediation attempt 1
- Score: **1/3 (33.3%)** — remediation not yet mastered; no fresh full assessment issued.
- Responses: Q1 A (incorrect; correct B), Q2 B (correct), Q3 A (incorrect; correct B).
- Q1 reinforcement: a network rule groups network identifiers; the network policy references rules and determines allow/block.
- Q2 mastered: blocked identifiers take precedence over overlapping allowed identifiers.
- Q3 reinforcement: a network rule is a schema-level object, created within a database schema; it is not an account-level role.
- Next step: repeat focused concept review and take another short remediation check before issuing a fresh 10-question assessment.


#### Topic 4 — Focused concept check attempt 2
- Score: **4/5 (80%)**.
- Responses: Q1 A (incorrect; correct B), Q2 B, Q3 C, Q4 B, Q5 B.
- Only missed Q1: the network rule stores/groups network identifiers (e.g. IP ranges); the network policy references rules and decides whether they are allowed or blocked.
- Other concepts now answered correctly: policy allow/block function, schema-level network-rule scope, policy-rule relationship, and blocked-over-allowed precedence.
- Readiness decision: **not yet ready for the fresh 10-question assessment** because the network-rule-versus-policy distinction remains inconsistent across attempts. Do one short targeted check on this distinction, then proceed to the fresh assessment if mastered.


#### Topic 4 — Final targeted check
- Score: **3/3 (100%)**.
- Responses: Q1 B (network rule stores/groups IP identifiers), Q2 A (network policy decides allow/block), Q3 A (create the network rule first).
- Targeted distinction mastered. Readiness decision: ready for a fresh 10-question Topic 4 assessment. Topic remains incomplete until scoring at least 9/10 on that fresh assessment.


## Topic 4 — Network Security: Fresh Assessment and Completion

**Fresh assessment score: 10/10 (100%) — PASSED.** The learner selected the correct answer for every question. No incorrect answers; no remediation required.

| Question | Correct answer | Concept verified |
|---|---|---|
| 1 | B — Network rule | A network rule groups network identifiers such as IP ranges or supported private endpoint identifiers. |
| 2 | B — Network policy | A network policy determines which identified sources are allowed or blocked. |
| 3 | C — Database schema | Network rules are schema-level objects. |
| 4 | C — Security-integration-level policy | Where applicable, the more specific security-integration policy takes precedence over user- and account-level policies. |
| 5 | B — Blocked wins | A matching blocked identifier takes precedence over an overlapping allowed identifier. |
| 6 | B — INGRESS | INGRESS describes traffic entering Snowflake. |
| 7 | B — Network rule and external access integration | Controlled outbound access uses network rules together with an external access integration. |
| 8 | A — Attach the policy | A network policy must be assigned at a supported scope before it enforces the intended restrictions. |
| 9 | A — Azure Private Link | Private connectivity options include Azure Private Link (alongside supported AWS and GCP options). |
| 10 | B and C | Network policies control inbound access; network rules can identify supported private endpoint origins. |

### Assessment review and remediation

- Result: **10/10 (100%)**.
- Incorrect answers: **None**.
- Remediation: **Not required**.
- Readiness gate: **Passed** (at least 90%).
- Topic 4 status: **Complete**.

### Topic 4 final takeaways

1. Remember the distinction: **network rule = identifiers; network policy = allow/block decision**.
2. Network rules are created in a database schema.
3. Blocked identifiers take precedence when an identifier overlaps an allowed entry.
4. INGRESS is inbound; outbound integrations use the appropriate external access controls.
5. Private connectivity supplements, rather than replaces, authentication and RBAC.
6. Do not attach illustrative documentation IP ranges to a real account; verify approved source ranges first to avoid locking out legitimate access.


## Topic 5 — Data Governance: Quiz and Lab Completion

**Quiz score: 5/5 (100%) — PASSED.** The learner answered all five questions correctly. No incorrect answers and no remediation required.

| Question | Correct answer | Explanation |
|---|---|---|
| 1 | B — Masking policy | Controls the value returned from a protected column. |
| 2 | C — Row access policy | Determines whether each row is visible through a Boolean policy result. |
| 3 | B — Row access policy first | Row access filtering is evaluated before masking policy evaluation. |
| 4 | B — Classification identifies and categorizes sensitive data | Classification alone does not mask or restrict access. |
| 5 | A and C | Tags support data classification; Access History helps audit data access. Masking does not grant SELECT, and a secure view does not automatically grant direct access to its base table. |

### Lab completion

- Learner confirmed **"done"** after the Topic 5 hands-on lab.
- Lab status: **Reported complete by learner**.
- Quiz status: **Passed — 5/5 (100%)**.
- Topic 5 status: **Complete**, subject to the Domain 2 overall assessment gate.

### Topic 5 key review

- RBAC controls object access; masking controls visible column values; row access controls visible rows.
- Row access policy evaluation precedes masking policy evaluation.
- Tags classify objects and can be used with tag-based masking.
- Classification identifies potentially sensitive data; it does not itself protect it.
- Secure views protect view definitions and metadata exposure; they do not replace RBAC or other governance controls.
- Access History supports auditing data access; Account Usage views can have latency.


# Topic 5 — Data Governance (Complete Lesson)

**Status:** Complete  
**Quiz:** 5/5 (100%)  
**Lab:** Learner reported completion  
**Remediation:** Not required

## Learning objectives

By the end of this topic, understand:
- How RBAC, masking, and row filtering work together.
- How to create, attach, and test masking and row access policies.
- How tags and sensitive-data classification support governance.
- What secure views protect and what they do not replace.
- How to inspect governance metadata and audit access.

## 1. Data governance foundations

Data governance is the set of controls and processes used to manage data access, protection, classification, and accountability.

| Control | Purpose |
|---|---|
| RBAC | Controls whether a role can access a securable object |
| Masking policy | Controls the value returned for a protected column |
| Row access policy | Controls which rows are visible |
| Tags | Labels and classifies objects or columns |
| Classification | Helps identify potentially sensitive data |
| Secure view | Protects view definition and metadata exposure |
| Access History | Helps audit data access |

Example employee table:

| EMPLOYEE_ID | NAME | SALARY | DEPARTMENT |
|---:|---|---:|---|
| 101 | Ravi | 90000 | IT |
| 102 | Priya | 75000 | HR |
| 103 | Kiran | 85000 | IT |

- A masking policy may return `*****` instead of a salary.
- A row access policy may filter the result to IT rows only.
- RBAC still determines whether the role has SELECT and other required privileges.

**Core distinction:** RBAC = object access; masking = visible column value; row access = visible records.

## 2. Dynamic data masking

A masking policy is a schema-level policy object that defines the value returned when a protected column is queried. It does not need to overwrite the stored table value.

### Example: mask email except for a privileged role

```sql
CREATE OR REPLACE MASKING POLICY EMAIL_MASK
AS (EMAIL_VALUE VARCHAR)
RETURNS VARCHAR ->
  CASE
    WHEN IS_ROLE_IN_SESSION('DATA_PRIVILEGED')
      THEN EMAIL_VALUE
    ELSE '********'
  END;
```

Attach the policy:

```sql
ALTER TABLE CUSTOMERS
  MODIFY COLUMN EMAIL
  SET MASKING POLICY EMAIL_MASK;
```

Test:

```sql
SELECT CUSTOMER_ID, EMAIL
FROM CUSTOMERS;
```

Snowflake evaluates the policy in the query session context. A role satisfying the policy condition sees the original value; other roles receive the masked value.

### Masking policy concepts

- Dynamic masking changes the returned value based on policy logic and query context.
- The policy return type must be compatible with the protected column.
- `IS_ROLE_IN_SESSION()` considers whether the specified role is active in the current session role hierarchy; it can account for inherited roles.
- A policy can be reused on compatible columns.
- Creating, owning, and applying policies require appropriate privileges.
- A masking policy does **not** grant SELECT on the protected table.

### Conceptual flow

```mermaid
flowchart TD
  A[Query selects protected column] --> B[Snowflake evaluates masking policy]
  B --> C{Privileged role active?}
  C -->|Yes| D[Return original value]
  C -->|No| E[Return masked value]
```

## 3. Row-level security with row access policies

A row access policy determines whether each row is visible. It returns a BOOLEAN result for the row being evaluated.

### Example: region-based visibility

```sql
CREATE OR REPLACE ROW ACCESS POLICY REGION_POLICY
AS (REGION_NAME VARCHAR)
RETURNS BOOLEAN ->
  CASE
    WHEN IS_ROLE_IN_SESSION('SALES_ADMIN')
      THEN TRUE
    WHEN IS_ROLE_IN_SESSION('EAST_ANALYST')
      THEN REGION_NAME = 'EAST'
    WHEN IS_ROLE_IN_SESSION('WEST_ANALYST')
      THEN REGION_NAME = 'WEST'
    ELSE FALSE
  END;
```

Attach the policy:

```sql
ALTER TABLE SALES
  ADD ROW ACCESS POLICY REGION_POLICY ON (REGION);
```

Rows for which the policy returns TRUE are visible; rows returning FALSE are filtered out.

### Mapping-table pattern

For maintainability, production policies can use an entitlement mapping table rather than hardcoding every role and region in the policy.

| ROLE_NAME | REGION |
|---|---|
| EAST_ANALYST | EAST |
| WEST_ANALYST | WEST |
| NORTH_ANALYST | NORTH |

The policy checks the mapping table to determine which regions the current role is entitled to see. Updating the mapping can change entitlements without rewriting policy logic.

**Important:** Row visibility is not the same as write authorization. A row access policy is not a general-purpose control that prevents unauthorized inserts. Use appropriate privileges and write controls for DML.

## 4. Interaction between row access and masking policies

When both policy types protect a query, Snowflake evaluates the row access policy before masking policies.

```mermaid
flowchart TD
  A[Query against protected table] --> B[Evaluate row access policy]
  B --> C[Filter rows not permitted]
  C --> D[Evaluate masking policy on protected columns]
  D --> E[Return filtered and masked result]
```

For example, an East-region analyst may see only East-region sales rows, with customer email addresses masked.

A column cannot be included in both the row access policy signature and a masking policy signature on the same protected object. Design policy signatures to avoid this conflict.

## 5. Tags and tag-based governance

A tag is a schema-level object with a name and a value. Tags help classify and track data objects and columns.

Examples:

| Tag | Example value |
|---|---|
| DATA_CLASSIFICATION | CONFIDENTIAL |
| PII | SENSITIVE |
| DATA_OWNER | FINANCE_TEAM |
| RETENTION_CATEGORY | 7_YEARS |

Create and apply a tag:

```sql
CREATE OR REPLACE TAG DATA_CLASSIFICATION
  COMMENT = 'Classification of business data';

ALTER TABLE CUSTOMERS
  SET TAG DATA_CLASSIFICATION = 'CONFIDENTIAL';

ALTER TABLE CUSTOMERS
  MODIFY COLUMN EMAIL
  SET TAG DATA_CLASSIFICATION = 'PII';
```

Inspect tags:

```sql
SHOW TAGS;

SELECT *
FROM SNOWFLAKE.ACCOUNT_USAGE.TAG_REFERENCES;
```

### Tag-based masking

Snowflake supports associating a masking policy with a tag:

```sql
ALTER TAG DATA_CLASSIFICATION
  SET MASKING POLICY EMAIL_MASK;
```

This illustrates attribute-based access control (ABAC): protection can be associated with a data attribute rather than requiring administrators to attach a policy individually to each column.

Tag-based policy behavior depends on policy signature compatibility, supported data types, tag propagation, and feature availability. Do not assume every policy type or tag-based policy feature has identical availability.

## 6. Sensitive-data classification

Classification helps identify potentially sensitive data, such as names, email addresses, phone numbers, physical addresses, government identifiers, and financial information.

Typical workflow:

```mermaid
flowchart TD
  A[Customer data tables] --> B[Run supported classification]
  B --> C[Review suggested semantic and privacy categories]
  C --> D[Apply governance tags]
  D --> E[Attach appropriate protection policies]
  E --> F[Audit and periodically review]
```

Classification helps identify and categorize sensitive data. It does **not**, by itself, mask data, encrypt columns, or restrict access. Apply the appropriate governance controls after reviewing classification results.

## 7. Secure views

A secure view is designed to protect the view definition and reduce exposure of sensitive information through view metadata.

```sql
CREATE OR REPLACE SECURE VIEW CUSTOMER_PUBLIC_V AS
SELECT
    CUSTOMER_ID,
    CUSTOMER_NAME,
    REGION
FROM CUSTOMERS;
```

Grant access to the view:

```sql
GRANT SELECT ON VIEW CUSTOMER_PUBLIC_V
TO ROLE DATA_ANALYST;
```

A user with access to the view does not automatically receive direct access to the underlying table. Secure views do not replace RBAC, masking policies, or row access policies where those controls are needed.

| Object | Main purpose |
|---|---|
| Standard view | Presents a reusable query |
| Secure view | Protects view definition and metadata exposure |
| Masking policy | Controls returned column values |
| Row access policy | Controls visible rows |

## 8. Access History and governance auditing

The `SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY` view helps audit data access, including information about objects and columns referenced by queries, subject to availability and latency.

```sql
SELECT *
FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY
ORDER BY QUERY_START_TIME DESC
LIMIT 20;
```

Other useful metadata views include:

| View | Purpose |
|---|---|
| ACCESS_HISTORY | Audit data access |
| POLICY_REFERENCES | Identify objects associated with policies |
| TAG_REFERENCES | Identify objects associated with tags |
| MASKING_POLICIES | Inventory masking policies |
| ROW_ACCESS_POLICIES | Inventory row access policies |
| OBJECT_DEPENDENCIES | Understand object dependencies |

Example policy inspection:

```sql
SELECT *
FROM SNOWFLAKE.ACCOUNT_USAGE.POLICY_REFERENCES
ORDER BY POLICY_NAME;
```

Account Usage views can have latency; they are not necessarily real-time monitoring sources.

## 9. Hands-on lab — Protect customer data

**Environment:** Use the existing practice database and schema `DOMAIN2_DB.ADMIN_LAB`. The lab creates isolated objects and does not change account-wide network or authentication settings.

### Step A — Create sample data

```sql
USE ROLE SYSADMIN;
USE DATABASE DOMAIN2_DB;
USE SCHEMA ADMIN_LAB;

CREATE OR REPLACE TABLE GOV_CUSTOMERS (
    CUSTOMER_ID NUMBER,
    CUSTOMER_NAME VARCHAR,
    EMAIL VARCHAR,
    REGION VARCHAR
);

INSERT INTO GOV_CUSTOMERS VALUES
(1, 'Ravi', 'ravi@example.com', 'EAST'),
(2, 'Priya', 'priya@example.com', 'WEST'),
(3, 'Kiran', 'kiran@example.com', 'EAST'),
(4, 'Anu', 'anu@example.com', 'NORTH');
```

### Step B — Create practice roles

Use an administrative role authorized to create roles:

```sql
USE ROLE USERADMIN;

CREATE ROLE IF NOT EXISTS GOV_EAST_ANALYST;
CREATE ROLE IF NOT EXISTS GOV_WEST_ANALYST;
CREATE ROLE IF NOT EXISTS GOV_DATA_ADMIN;
```

Optional test-user grant (replace the placeholder with an existing username):

```sql
GRANT ROLE GOV_EAST_ANALYST TO USER YOUR_TEST_USER;
```

### Step C — Grant object privileges

```sql
USE ROLE SECURITYADMIN;

GRANT USAGE ON DATABASE DOMAIN2_DB
TO ROLE GOV_EAST_ANALYST;
GRANT USAGE ON SCHEMA DOMAIN2_DB.ADMIN_LAB
TO ROLE GOV_EAST_ANALYST;
GRANT SELECT ON TABLE DOMAIN2_DB.ADMIN_LAB.GOV_CUSTOMERS
TO ROLE GOV_EAST_ANALYST;

GRANT USAGE ON DATABASE DOMAIN2_DB
TO ROLE GOV_WEST_ANALYST;
GRANT USAGE ON SCHEMA DOMAIN2_DB.ADMIN_LAB
TO ROLE GOV_WEST_ANALYST;
GRANT SELECT ON TABLE DOMAIN2_DB.ADMIN_LAB.GOV_CUSTOMERS
TO ROLE GOV_WEST_ANALYST;

GRANT USAGE ON DATABASE DOMAIN2_DB
TO ROLE GOV_DATA_ADMIN;
GRANT USAGE ON SCHEMA DOMAIN2_DB.ADMIN_LAB
TO ROLE GOV_DATA_ADMIN;
GRANT SELECT ON TABLE DOMAIN2_DB.ADMIN_LAB.GOV_CUSTOMERS
TO ROLE GOV_DATA_ADMIN;
```

### Step D — Create and attach the masking policy

```sql
USE ROLE SYSADMIN;
USE DATABASE DOMAIN2_DB;
USE SCHEMA ADMIN_LAB;

CREATE OR REPLACE MASKING POLICY GOV_EMAIL_MASK
AS (VAL VARCHAR)
RETURNS VARCHAR ->
  CASE
    WHEN IS_ROLE_IN_SESSION('GOV_DATA_ADMIN')
      THEN VAL
    ELSE 'MASKED'
  END;

ALTER TABLE GOV_CUSTOMERS
  MODIFY COLUMN EMAIL
  SET MASKING POLICY GOV_EMAIL_MASK;
```

### Step E — Create and attach the row access policy

```sql
CREATE OR REPLACE ROW ACCESS POLICY GOV_REGION_POLICY
AS (REGION_NAME VARCHAR)
RETURNS BOOLEAN ->
  CASE
    WHEN IS_ROLE_IN_SESSION('GOV_DATA_ADMIN')
      THEN TRUE
    WHEN IS_ROLE_IN_SESSION('GOV_EAST_ANALYST')
      THEN REGION_NAME = 'EAST'
    WHEN IS_ROLE_IN_SESSION('GOV_WEST_ANALYST')
      THEN REGION_NAME = 'WEST'
    ELSE FALSE
  END;

ALTER TABLE GOV_CUSTOMERS
  ADD ROW ACCESS POLICY GOV_REGION_POLICY
  ON (REGION);
```

### Step F — Create and apply a classification tag

```sql
CREATE OR REPLACE TAG GOV_DATA_CLASSIFICATION;

ALTER TABLE GOV_CUSTOMERS
  SET TAG GOV_DATA_CLASSIFICATION = 'CONFIDENTIAL';

ALTER TABLE GOV_CUSTOMERS
  MODIFY COLUMN EMAIL
  SET TAG GOV_DATA_CLASSIFICATION = 'PII';
```

### Step G — Test the policies

```sql
USE ROLE GOV_EAST_ANALYST;

SELECT *
FROM DOMAIN2_DB.ADMIN_LAB.GOV_CUSTOMERS;
```

Expected: only EAST rows are visible and EMAIL is masked.

Repeat with `GOV_WEST_ANALYST`; expected: only WEST rows and masked email. Test `GOV_DATA_ADMIN` after ensuring the role has the required object privileges; expected: all rows and original email values.

A role referenced in a policy does not automatically grant that role to a user, and does not grant table access. Configure RBAC privileges and policy conditions separately.

### Step H — Inspect governance metadata

```sql
SHOW MASKING POLICIES;
SHOW ROW ACCESS POLICIES;
SHOW TAGS;

SELECT *
FROM SNOWFLAKE.ACCOUNT_USAGE.POLICY_REFERENCES
WHERE REF_ENTITY_NAME = 'GOV_CUSTOMERS';

SELECT *
FROM SNOWFLAKE.ACCOUNT_USAGE.TAG_REFERENCES
WHERE OBJECT_NAME = 'GOV_CUSTOMERS';
```

### Snowsight and SnowSQL execution

- **Snowsight:** Open a worksheet, choose the correct role/database/schema, and run the lab in steps. Inspect objects through the object explorer and governance metadata queries.
- **SnowSQL:** Connect using the configured connection and run the same SQL statements. Use `SHOW`, `DESCRIBE`, and SELECT queries to inspect results.
- Run each step in order; policy creation and attachment require suitable privileges.
- Use only a practice database. Do not apply these sample policies to production tables without validating role membership, policy logic, and recovery access.

### Lab completion checklist

- [ ] Created GOV_CUSTOMERS and inserted four sample records.
- [ ] Created the three practice roles.
- [ ] Granted database, schema, and table privileges.
- [ ] Created and attached GOV_EMAIL_MASK.
- [ ] Created and attached GOV_REGION_POLICY.
- [ ] Created table and column tags.
- [ ] Tested East, West, and Admin role outcomes.
- [ ] Inspected policy and tag references.

Learner reported the lab complete on this study session.

## 10. Key takeaways

1. RBAC controls object access; masking controls visible column values; row access controls visible rows.
2. Masking does not overwrite the underlying stored data.
3. A masking policy does not grant SELECT.
4. A row access policy returns a Boolean decision for each row.
5. Row access policy evaluation precedes masking policy evaluation.
6. Tags label and classify objects; tag-based masking can connect attributes to protection.
7. Classification identifies sensitive data; it does not automatically protect it.
8. Secure views protect view definitions and metadata exposure; they do not replace RBAC.
9. Access History supports data-access auditing; Account Usage views can have latency.
10. A policy condition referring to a role does not grant that role to a user or grant object privileges.

## 11. Exam traps

- Do not confuse column masking with row filtering.
- Do not confuse object privileges with policy conditions.
- Do not assume classification automatically masks or encrypts data.
- Do not assume a secure view grants direct access to its base table.
- Remember row access evaluation precedes masking evaluation.
- Remember policy signatures and protected column data types must be compatible.
- Do not treat Account Usage metadata as necessarily real-time.

## 12. Topic 5 quiz — Questions, answers, and explanations

**Learner result: 5/5 (100%). All answers correct.**

### Q1. A user can query a customer table but should see masked email addresses. Which feature is most appropriate?

A. Row access policy  
B. Masking policy  
C. Network policy  
D. Resource monitor

**Correct answer: B — Masking policy.** It controls the value returned from a protected column.

### Q2. Which Snowflake feature determines whether an individual row is visible to a user?

A. Object tag  
B. Secure view  
C. Row access policy  
D. Authentication policy

**Correct answer: C — Row access policy.** It returns a Boolean decision for each row.

### Q3. A table has both a row access policy and a masking policy. Which is evaluated first?

A. Masking policy  
B. Row access policy  
C. RBAC is evaluated after both  
D. They are never evaluated together

**Correct answer: B — Row access policy.** Row filtering is evaluated before masking.

### Q4. Which statement about classification is correct?

A. It automatically grants access to sensitive columns  
B. It identifies and categorizes potentially sensitive data  
C. It encrypts all classified columns  
D. It replaces masking policies

**Correct answer: B.** Classification helps identify sensitive data; separate controls are needed to protect it.

### Q5. Which statements are correct? Select all that apply.

A. Tags can help classify data objects and columns  
B. A masking policy grants SELECT privilege  
C. Access History helps audit data access  
D. A secure view automatically grants access to its base table

**Correct answers: A and C.** Tags support classification and Access History supports auditing. Masking does not grant SELECT, and querying a secure view does not automatically grant direct base-table access.

## 13. Assessment and remediation record

| Assessment | Result | Status |
|---|---:|---|
| Topic 5 quiz | 5/5 (100%) | Passed |
| Incorrect answers | 0 | None |
| Remediation | Not required | Complete |
| Hands-on lab | Learner reported complete | Complete |

**Topic 5 completion gate:** Passed the topic quiz with 100%, exceeding the 90% target. Domain 2 remains in progress until the remaining topics and domain assessment are completed.


---

# Topic 6 — Data Protection and Recovery

## Learning objectives

By the end of this topic, the learner should be able to distinguish Time Travel from Fail-safe, use historical queries and recovery syntax, explain retention differences among permanent/transient/temporary tables, describe Snowflake's encryption hierarchy, and explain customer-managed keys and Tri-Secret Secure.

## 1. Continuous Data Protection

Continuous Data Protection (CDP) is Snowflake's collection of safeguards against accidental or malicious changes, operational mistakes, and infrastructure or software failures. It includes access controls, authentication, network controls, encryption, Time Travel, and Fail-safe.

CDP is not a single SQL command or one feature. Think of it as layered protection:

```mermaid
flowchart TD
  A[Identity and authentication] --> B[RBAC and least privilege]
  B --> C[Network controls]
  C --> D[Encryption]
  D --> E[Time Travel]
  E --> F[Fail-safe]
```

**Exam distinction:** RBAC and network policies reduce the chance of unauthorized access. Encryption protects confidentiality of stored data. Time Travel and Fail-safe address recovery. These controls solve different problems and complement one another.

## 2. Time Travel

Time Travel allows querying historical data and recovering eligible objects within their configured retention period. Common use cases include:
- Inspecting data before an accidental UPDATE or DELETE.
- Restoring a dropped table with UNDROP.
- Creating a clone from a historical point.
- Comparing current data with an earlier state.

### Retention rules to remember

| Table type | Time Travel retention | Fail-safe |
|---|---|---|
| Permanent | 1 day by default; up to 90 days where supported by edition/configuration | 7 days after Time Travel for eligible permanent tables |
| Transient | 0 or 1 day; maximum 1 day | No |
| Temporary | 0 or 1 day; maximum 1 day | No |

Standard Edition supports up to 1 day of Time Travel. Enterprise Edition and higher can support extended retention up to 90 days for eligible permanent tables. The effective setting is object-specific and may be inherited/overridden through database, schema, and table settings.

### Historical query syntax

```sql
-- Query a table as it existed at a timestamp
SELECT *
FROM DOMAIN2_DB.ADMIN_LAB.D2_RECOVERY_LAB
AT (TIMESTAMP => '2026-12-17 10:00:00'::TIMESTAMP);

-- Query relative to the current time (one hour ago)
SELECT *
FROM DOMAIN2_DB.ADMIN_LAB.D2_RECOVERY_LAB
AT (OFFSET => -3600);

-- Query the state immediately before a particular statement
SELECT *
FROM DOMAIN2_DB.ADMIN_LAB.D2_RECOVERY_LAB
BEFORE (STATEMENT => 'YOUR_QUERY_ID');
```

Use AT to specify a point in history. BEFORE (STATEMENT => ...) is useful when a known statement caused the unwanted change. Replace the placeholder with the actual query ID.

### Restore and clone

```sql
-- Restore a dropped table while it remains recoverable
UNDROP TABLE DOMAIN2_DB.ADMIN_LAB.D2_RECOVERY_LAB;

-- Create an independent table object based on historical data
CREATE TABLE DOMAIN2_DB.ADMIN_LAB.D2_RECOVERY_COPY
CLONE DOMAIN2_DB.ADMIN_LAB.D2_RECOVERY_LAB
BEFORE (STATEMENT => 'YOUR_QUERY_ID');
```

A zero-copy clone initially shares underlying micro-partitions; subsequent changes are tracked separately. A historical clone is a useful recovery technique when you want to inspect or validate the recovered state before replacing a production object.

## 3. Fail-safe

Fail-safe is a separate, Snowflake-managed recovery mechanism that follows the Time Travel period for eligible permanent tables. It provides a 7-day period during which Snowflake may assist with recovery in qualifying circumstances.

Important properties:
- It is not a customer-operated historical query feature.
- Customers do not use AT/BEFORE SQL to browse Fail-safe data.
- It is not configurable as a customer retention setting.
- Transient and temporary tables do not have Fail-safe.
- It is not a substitute for customer-managed backup and disaster-recovery planning.

### Time Travel versus Fail-safe

```mermaid
flowchart LR
  A[Current table state] --> B[Time Travel retention]
  B --> C[Fail-safe: 7 days for eligible permanent tables]
  C --> D[No normal customer SQL recovery]
```

**Exam trap:** Time Travel is customer-accessible through supported SQL operations. Fail-safe is Snowflake-operated, assisted recovery. Do not reverse these descriptions.

## 4. Encryption and key hierarchy

Snowflake encrypts customer data by default. Encryption protects data at rest; it does not determine which user or role may query a column. Access control and masking are separate controls.

The conceptual hierarchical key structure is:

```mermaid
flowchart TD
  A[Root key / cloud-provider HSM protection] --> B[Account master key]
  B --> C[Table master key]
  C --> D[File encryption keys]
  D --> E[Encrypted data files]
```

Snowflake manages key hierarchy and key rotation as part of its service. The hierarchy is a conceptual model for understanding layered key protection; implementation details can vary by cloud platform and service architecture.

**Encryption versus masking**
- Encryption protects stored data and controls cryptographic access to ciphertext.
- Dynamic data masking changes the value returned to a querying role.
- RBAC determines whether the role can access the object in the first place.

## 5. Customer-managed keys and Tri-Secret Secure

Snowflake supports customer-managed key options on supported cloud platforms, using the cloud provider's key-management service, such as Azure Key Vault, AWS KMS, or Google Cloud KMS.

Tri-Secret Secure (TSS) combines a Snowflake-managed key with a customer-managed key to form a composite master key. The customer's key-management control is an additional element in the protection model; it does not replace Snowflake's own key management or normal authentication and authorization.

Key points:
- TSS is available on Business Critical Edition or higher, subject to supported cloud/region and configuration.
- The customer-managed key remains in the customer's cloud key-management service.
- Revoking, disabling, or losing access to the customer-managed key can affect Snowflake's ability to decrypt protected data and can interrupt data access.
- Key lifecycle and version-retention procedures must be managed carefully. Do not delete key versions without confirming the documented impact and recovery requirements.

## 6. Internal stage encryption

Files stored in Snowflake stages are protected using Snowflake's encryption mechanisms. Internal stages use server-side encryption; client-side encryption options are also available for supported loading/unloading workflows. Distinguish stage-file encryption from table-data encryption and from masking policies.

## 7. Hands-on lab — Time Travel recovery

### Purpose

Simulate an accidental data change, inspect the pre-change version, create a historical clone, and practice dropped-table recovery. Run in a non-production lab schema.

### Snowsight and SnowSQL setup

The following SQL can be run in either Snowsight Worksheets or SnowSQL after connecting with a role that has the required database/schema/table privileges.

```sql
USE DATABASE DOMAIN2_DB;
USE SCHEMA ADMIN_LAB;

CREATE OR REPLACE TABLE D2_RECOVERY_LAB (
    ORDER_ID NUMBER,
    CUSTOMER_NAME VARCHAR(100),
    ORDER_AMOUNT NUMBER(10,2)
)
DATA_RETENTION_TIME_IN_DAYS = 1;

INSERT INTO D2_RECOVERY_LAB VALUES
    (101, 'Asha', 125.50),
    (102, 'Ravi', 250.00),
    (103, 'Mina', 75.25);

SELECT * FROM D2_RECOVERY_LAB ORDER BY ORDER_ID;

-- Simulate an accidental update
UPDATE D2_RECOVERY_LAB
SET ORDER_AMOUNT = 0
WHERE ORDER_ID = 102;

SELECT * FROM D2_RECOVERY_LAB ORDER BY ORDER_ID;
```

### Find the UPDATE query ID

In Snowsight, open Query History, locate the UPDATE statement, and copy its query ID. Alternatively, run:

```sql
SELECT QUERY_ID, QUERY_TEXT, START_TIME
FROM TABLE(INFORMATION_SCHEMA.QUERY_HISTORY())
WHERE QUERY_TEXT ILIKE 'UPDATE D2_RECOVERY_LAB%'
ORDER BY START_TIME DESC
LIMIT 5;
```

### Inspect and clone the historical state

```sql
-- Replace the placeholder with the UPDATE query ID
SELECT *
FROM D2_RECOVERY_LAB
BEFORE (STATEMENT => 'YOUR_QUERY_ID');

CREATE OR REPLACE TABLE D2_RECOVERY_COPY
CLONE D2_RECOVERY_LAB
BEFORE (STATEMENT => 'YOUR_QUERY_ID');

SELECT * FROM D2_RECOVERY_COPY ORDER BY ORDER_ID;
```

Verify that order 102 has its original amount in the historical clone. Keep the original lab table unchanged until you have validated the clone.

### Practice UNDROP and inspect retention

```sql
DROP TABLE D2_RECOVERY_COPY;
UNDROP TABLE D2_RECOVERY_COPY;

SHOW TABLES LIKE 'D2_RECOVERY%';

SHOW PARAMETERS LIKE 'DATA_RETENTION_TIME_IN_DAYS'
IN TABLE D2_RECOVERY_LAB;
```

Optional storage metadata inspection (Account Usage views can have latency):

```sql
SELECT TABLE_NAME, RETENTION_TIME, FAILSAFE_BYTES, TIME_TRAVEL_BYTES
FROM SNOWFLAKE.ACCOUNT_USAGE.TABLE_STORAGE_METRICS
WHERE TABLE_NAME = 'D2_RECOVERY_LAB';
```

### Lab checklist

- [ ] Created D2_RECOVERY_LAB and inserted three rows.
- [ ] Captured the UPDATE query ID.
- [ ] Queried the table BEFORE the UPDATE.
- [ ] Created and validated D2_RECOVERY_COPY as a historical clone.
- [ ] Dropped and successfully UNDROPped the clone.
- [ ] Inspected the table retention setting.
- [ ] Understood why Fail-safe is not queried using Time Travel SQL.

### Snowsight versus SnowSQL

| Task | Snowsight | SnowSQL |
|---|---|---|
| Execute SQL | Worksheet editor and Run | Enter SQL at the prompt or use a SQL file |
| Find query ID | Query History UI | INFORMATION_SCHEMA.QUERY_HISTORY() |
| Inspect results | Results grid | Text/table output |
| Inspect object metadata | Object explorer or SQL | SHOW / DESCRIBE commands |

## 8. Topic 6 key takeaways

1. Time Travel is the customer-facing historical query and recovery feature.
2. Fail-safe is a separate 7-day Snowflake-assisted recovery period for eligible permanent tables after Time Travel.
3. Transient and temporary tables do not have Fail-safe.
4. Standard Edition supports up to 1 day of Time Travel; extended retention up to 90 days requires Enterprise Edition or higher and an eligible permanent table.
5. UNDROP restores eligible dropped objects within the applicable recovery window.
6. Historical clones allow validation of an earlier state without immediately replacing the current table.
7. Encryption is enabled by default; encryption is not the same as masking or RBAC.
8. TSS combines Snowflake-managed and customer-managed key protection; carefully manage the customer key lifecycle.

## 9. Exam traps

- Do not claim Fail-safe is 7 days of customer-queryable history.
- Do not say transient or temporary tables have Fail-safe.
- Do not claim all editions support 90-day Time Travel.
- Do not confuse AT (OFFSET => ...) with BEFORE (STATEMENT => ...).
- Do not assume UNDROP can recover an object indefinitely; retention and recovery windows matter.
- Do not confuse encryption at rest with dynamic masking.
- Do not say the customer-managed key replaces Snowflake's key or that TSS removes the need for authentication.
- Do not revoke or delete a customer-managed key without understanding the consequences for data availability.

## 10. Topic 6 knowledge check — answers and explanations

### Q1. Which Snowflake feature allows a user to query historical table data within its retention period?

A. Fail-safe  
B. Time Travel  
C. Tri-Secret Secure  
D. Network policy

**Correct answer: B — Time Travel.** Time Travel supports historical queries and recovery operations within the configured retention period.

### Q2. Which statement best describes Fail-safe?

A. Customers query it using AT (OFFSET => ...).  
B. It is configurable from 0 to 90 days on every table.  
C. It provides a 7-day Snowflake-assisted recovery period for eligible permanent tables after Time Travel.  
D. It applies to temporary tables.

**Correct answer: C.** Fail-safe is Snowflake-managed assisted recovery, not normal customer SQL history. It does not apply to transient or temporary tables.

### Q3. Which table types do not have Fail-safe? Select all that apply.

A. Permanent  
B. Transient  
C. Temporary  
D. All table types

**Correct answers: B and C.** Transient and temporary tables do not have Fail-safe. Eligible permanent tables do.

### Q4. Which statements about Tri-Secret Secure are correct? Select all that apply.

A. It combines Snowflake-managed key protection with a customer-managed key.  
B. It is available on every Snowflake edition.  
C. The customer-managed key is held in a supported cloud key-management service.  
D. It removes the need for Snowflake encryption.

**Correct answers: A and C.** TSS adds customer-controlled key protection to Snowflake's key management. It is not an all-edition feature and does not remove Snowflake encryption.

### Q5. Which sequence best represents the conceptual encryption key hierarchy?

A. Root → File → Account → Table  
B. Account → Root → File → Table  
C. Root → Account master key → Table master key → File keys  
D. File → Table → Account → Root

**Correct answer: C.** The hierarchy provides layered key protection from the root through account and table keys to file encryption keys.

## 11. Assessment and completion record

| Item | Result | Status |
|---|---:|---|
| Topic 6 knowledge check | 5/5 (100%) | Passed |
| Incorrect answers | 0 | No remediation required |
| Topic quiz gate | 100% against a 90% target | Passed |
| Hands-on lab | Learner reported “done”; execution details not independently verified | Reported complete |

**Topic 6 completion gate:** Knowledge check passed at 100%. Domain 2 remains in progress until the remaining topics and the domain-end assessment are completed.



---

# Topic 7 — Data Sharing and Collaboration

## Learning objectives

Explain Snowflake Secure Data Sharing; distinguish provider and consumer responsibilities; create and consume shares; compare direct shares, listings, Data Exchanges, reader accounts and Data Clean Rooms; and use secure views to expose only approved data.

## 1. Secure Data Sharing fundamentals

A Snowflake share is a named object that packages the privileges and database objects a provider makes available to consumer accounts. In normal Secure Data Sharing, data is queried in place rather than copied into a separate consumer-owned table. Provider changes are reflected when consumers query the shared data. Shared objects are read-only to consumers, and the provider can revoke access.

```mermaid
flowchart TD
 P[Provider account: owns data] -->|Grants selected object privileges| S[Share]
 S -->|Makes share available| C[Consumer account]
 C -->|Creates imported database| D[Read-only shared database]
 D --> Q[Consumer queries with its warehouse]
```

### Provider and consumer responsibilities

| Provider | Consumer |
|---|---|
| Owns source database and objects | Creates a database from the share |
| Creates and manages the share | Grants local roles access to imported database |
| Grants database/schema/object privileges to share | Queries shared objects |
| Adds/removes consumer accounts | Cannot modify provider's shared tables |
| Can revoke access | Pays compute for its own queries |

Cost principle: provider pays storage for its source data; consumer pays compute for queries it runs against shared data. Normal secure sharing does not create a second consumer storage copy of the shared table.

## 2. Provider-side share creation

The provider grants a sequence of privileges: database USAGE, schema USAGE, then SELECT on the chosen table or view. The share itself is not a role and does not grant access to every object automatically.

```sql
USE ROLE ACCOUNTADMIN;

CREATE SHARE ECOMMERCE_SHARE;

GRANT USAGE ON DATABASE DOMAIN2_DB
TO SHARE ECOMMERCE_SHARE;

GRANT USAGE ON SCHEMA DOMAIN2_DB.ADMIN_LAB
TO SHARE ECOMMERCE_SHARE;

GRANT SELECT ON TABLE DOMAIN2_DB.ADMIN_LAB.GOV_CUSTOMERS
TO SHARE ECOMMERCE_SHARE;

SHOW SHARES;
DESC SHARE ECOMMERCE_SHARE;
SHOW GRANTS TO SHARE ECOMMERCE_SHARE;
```

Add an actual consumer account only when its identifier is known and the provider account is configured for sharing:

```sql
ALTER SHARE ECOMMERCE_SHARE
ADD ACCOUNTS = CONSUMER_ACCOUNT_IDENTIFIER;
```

Replace the placeholder with a real account identifier; never execute the placeholder literally. Privileges can also be granted through supported database-role sharing patterns.

## 3. Consumer-side import

The consumer creates a database from the provider's share:

```sql
CREATE DATABASE IMPORTED_ECOMMERCE
FROM SHARE PROVIDER_ACCOUNT_IDENTIFIER.ECOMMERCE_SHARE;

GRANT IMPORTED PRIVILEGES
ON DATABASE IMPORTED_ECOMMERCE
TO ROLE ANALYST_ROLE;

USE ROLE ANALYST_ROLE;

SELECT *
FROM IMPORTED_ECOMMERCE.ADMIN_LAB.GOV_CUSTOMERS;
```

The provider controls what the share exposes. The consumer controls which local roles may use the imported database. Creating the imported database does not automatically give every consumer user access.

A consumer creates one imported database per share and can consume multiple different shares.

## 4. Direct shares, listings and Data Exchanges

| Mechanism | Main purpose | Important distinction |
|---|---|---|
| Direct share | Share directly with one or more Snowflake accounts | Same-region sharing |
| Listing | Publish a data product or Native App with descriptive metadata | Can support cross-region/cross-cloud distribution through auto-fulfillment |
| Data Exchange | Curated hub for a selected group of invited organizations | Participants publish and consume listings within the group |

```mermaid
flowchart TD
 A[Provider data] --> B{Collaboration model}
 B --> C[Direct share: same region]
 B --> D[Listing: private or public distribution]
 D --> E[Auto-fulfillment for supported cross-region/cloud delivery]
 D --> F[Data Exchange: invited participant group]
```

Listings support richer product metadata and distribution workflows than a simple direct share. Auto-fulfillment can replicate/fulfill data to supported regions and cloud platforms. Do not confuse this with a direct share being inherently cross-region.

## 5. Reader accounts

A provider can create a reader account for a consumer that does not have its own Snowflake account. The reader account is created and owned by the provider. It can query data shared with it, but it is not equivalent to a full Snowflake account with unrestricted capabilities. The provider is responsible for reader-account usage costs.

## 6. Data Clean Rooms

A normal share makes selected objects queryable by a consumer within the granted permissions. A Data Clean Room is designed for controlled collaboration and analysis: the provider can constrain the analyses that collaborators are permitted to run, reducing unrestricted exposure of underlying datasets.

Example: a retailer and advertising partner measure campaign overlap without granting each other unrestricted access to customer-level records.

## 7. Secure views for sharing

A provider should expose only the columns and rows required by the consumer. A secure view can be granted to a share instead of granting direct access to a base table.

```sql
CREATE OR REPLACE SECURE VIEW
DOMAIN2_DB.ADMIN_LAB.SHARED_CUSTOMER_SUMMARY AS
SELECT CUSTOMER_ID, REGION
FROM DOMAIN2_DB.ADMIN_LAB.GOV_CUSTOMERS;

GRANT SELECT ON VIEW
DOMAIN2_DB.ADMIN_LAB.SHARED_CUSTOMER_SUMMARY
TO SHARE ECOMMERCE_SHARE;
```

Inspect the source table first if column names differ:

```sql
DESCRIBE TABLE DOMAIN2_DB.ADMIN_LAB.GOV_CUSTOMERS;
```

A secure view can help protect view-definition details and limit exposed data. It does not replace correct RBAC, masking policies, or row access policies.

## 8. Hands-on lab — provider-side share

This lab prepares a share in the learner's account. Full provider-to-consumer testing requires a second Snowflake account or a valid consumer account identifier. Do not add an unknown account identifier.

### Step A — create a share-ready secure view

```sql
USE ROLE ACCOUNTADMIN;
USE DATABASE DOMAIN2_DB;
USE SCHEMA ADMIN_LAB;

CREATE OR REPLACE SECURE VIEW D2_SHARED_CUSTOMER_SUMMARY AS
SELECT CUSTOMER_ID, REGION
FROM GOV_CUSTOMERS;

SELECT * FROM D2_SHARED_CUSTOMER_SUMMARY;
```

If the source table has different columns, run DESCRIBE TABLE and adjust the projection to match the actual table.

### Step B — create the share and grant access

```sql
CREATE OR REPLACE SHARE D2_CUSTOMER_SHARE;

GRANT USAGE ON DATABASE DOMAIN2_DB
TO SHARE D2_CUSTOMER_SHARE;

GRANT USAGE ON SCHEMA DOMAIN2_DB.ADMIN_LAB
TO SHARE D2_CUSTOMER_SHARE;

GRANT SELECT ON VIEW
DOMAIN2_DB.ADMIN_LAB.D2_SHARED_CUSTOMER_SUMMARY
TO SHARE D2_CUSTOMER_SHARE;

SHOW SHARES;
DESC SHARE D2_CUSTOMER_SHARE;
SHOW GRANTS TO SHARE D2_CUSTOMER_SHARE;
```

### Step C — optional consumer account

Only if a valid second account identifier is available and sharing is enabled:

```sql
ALTER SHARE D2_CUSTOMER_SHARE
ADD ACCOUNTS = CONSUMER_ACCOUNT_IDENTIFIER;
```

Consumer-side workflow, to run in the consumer account:

```sql
CREATE DATABASE D2_IMPORTED_CUSTOMERS
FROM SHARE PROVIDER_ACCOUNT_IDENTIFIER.D2_CUSTOMER_SHARE;

GRANT IMPORTED PRIVILEGES
ON DATABASE D2_IMPORTED_CUSTOMERS
TO ROLE ANALYST_ROLE;

SELECT *
FROM D2_IMPORTED_CUSTOMERS.ADMIN_LAB.D2_SHARED_CUSTOMER_SUMMARY;
```

### Step D — inspect and clean up

```sql
SHOW SHARES;
DESC SHARE D2_CUSTOMER_SHARE;
SHOW GRANTS TO SHARE D2_CUSTOMER_SHARE;

-- Optional cleanup after testing:
DROP SHARE D2_CUSTOMER_SHARE;
```

### Snowsight workflow

1. Open Data Sharing / External Sharing in Snowsight.
2. Inspect shares created by the account.
3. Open the share to review shared objects and consumers.
4. Compare with SHOW SHARES, DESC SHARE and SHOW GRANTS TO SHARE.
5. Menu labels can vary across Snowsight versions. If share creation is unavailable, record the error; do not change account settings blindly.

### SnowSQL workflow

Connect to the provider account with a role that has the required privileges, run the same provider-side SQL statements, and inspect output using SHOW and DESC commands. Use a separate SnowSQL connection to the consumer account for the import workflow.

### Lab checklist

- [ ] Created a secure view exposing only selected columns.
- [ ] Created D2_CUSTOMER_SHARE.
- [ ] Granted database USAGE to the share.
- [ ] Granted schema USAGE to the share.
- [ ] Granted SELECT on the secure view to the share.
- [ ] Inspected the share and grants.
- [ ] Understood the consumer import and local role grant.
- [ ] Added a consumer only if a valid second account was available.

## 9. Key takeaways

1. A share makes selected database objects available to consumer accounts.
2. Provider owns and manages the share; consumer imports and queries it.
3. Normal Secure Data Sharing queries data in place and does not create a separate consumer table copy.
4. Shared objects are read-only to consumers.
5. Provider pays storage; consumer pays compute for its queries.
6. Direct shares are for same-region accounts.
7. Listings provide product metadata and can support cross-region/cross-cloud fulfillment.
8. Data Exchanges provide a curated collaboration hub for invited participants.
9. Reader accounts are created and owned by the provider for consumers without their own Snowflake account.
10. Data Clean Rooms constrain collaboration analyses.
11. Secure views can limit which columns/rows are exposed but do not replace governance controls.

## 10. Exam traps

- Consumer cannot UPDATE, INSERT, DELETE or DROP provider's shared table.
- Direct share should not be confused with cross-region listing auto-fulfillment.
- Consumer pays its query compute; provider continues paying source storage.
- Reader account is provider-created and provider-owned; provider bears usage costs.
- Clean Room is controlled analysis, not unrestricted data access.
- Imported database creation does not automatically grant all local consumer roles access.
- A share needs database and schema USAGE plus object-level privilege such as SELECT.

## 11. Initial topic quiz — answers and explanations

### Q1. Which statement best describes Snowflake Secure Data Sharing?

A. It copies provider tables into consumer storage.  
B. It allows consumers to query provider data in place without creating a separate data copy.  
C. It automatically grants all consumer users access.  
D. It allows consumers to modify provider tables.

**Correct: B.** Normal secure sharing lets consumers query the provider's data in place; shared objects are read-only to consumers.

### Q2. Which sharing mechanism is appropriate for sharing data with an account in another region?

A. Direct share only  
B. Temporary table  
C. Listing with cross-cloud auto-fulfillment  
D. Internal stage

**Correct: C.** Listings with auto-fulfillment support cross-region/cross-cloud distribution where supported. Direct shares are same-region.

### Q3. Who pays for storage and compute in normal secure sharing?

A. Provider pays both.  
B. Consumer pays both.  
C. Provider pays storage; consumer pays compute for its queries.  
D. Snowflake pays both.

**Correct: C.** Provider owns and stores the source data; consumer runs its own warehouse queries.

### Q4. Which statements about reader accounts are correct? Select all that apply.

A. They are created and owned by the provider.  
B. They allow consumers without their own Snowflake account to query shared data.  
C. They provide the same unrestricted capabilities as a full Snowflake account.  
D. The provider is responsible for their usage costs.

**Correct: A, B and D.** Reader accounts are provider-created and provider-funded for consumers without their own Snowflake account. They are not equivalent to full accounts.

### Q5. Which feature is best when organizations want controlled analysis without unrestricted access to underlying data?

A. Direct share  
B. Data Clean Room  
C. Transient table  
D. Time Travel

**Correct: B.** Clean Rooms constrain the permitted collaboration analysis.

### Initial score

Learner responses: 1B, 2A, 3C, 4B, 5A.  
Score: **2/5 (40%)**. Correct Q1 and Q3. Incorrect concepts: cross-region listings, reader-account ownership/cost (partial multi-select), and Clean Rooms.

## 12. Remediation quiz — answers and explanations

### R1. Provider wants to share data with a Snowflake account in a different region. Which mechanism?

A. Direct share only  
B. Listing with auto-fulfillment  
C. Temporary table  
D. Reader account

**Correct: B.** Listings with auto-fulfillment support cross-region/cross-cloud distribution.

### R2. Who creates and owns a reader account?

A. Consumer  
B. Provider  
C. Marketplace consumer  
D. End user

**Correct: B.** The provider creates and owns it.

### R3. Who pays for reader-account usage?

A. Consumer  
B. Provider  
C. Neither  
D. Always Snowflake

**Correct: B.** Provider is responsible for reader-account usage costs.

### R4. Which feature enables controlled analysis between organizations?

A. Direct share  
B. Data Clean Room  
C. Time Travel  
D. Transient table

**Correct: B.** Clean Rooms constrain the analyses collaborators can run.

### R5. Which statement about a normal secure share is correct?

A. Consumer can update provider tables.  
B. Provider data is normally queried in place.  
C. Consumer always pays provider storage.  
D. Share automatically grants all consumer roles access.

**Correct: B.** Secure sharing avoids a separate consumer copy; local consumer roles still need privileges on the imported database.

**Remediation score: 5/5 (100%).** Learner passed the focused remediation.

## 13. Fresh topic assessment — answers and explanations

### Q1. What is the primary purpose of a Snowflake share?

A. Copy data into another account  
B. Provide controlled access to selected database objects  
C. Transfer database ownership  
D. Create a backup

**Correct: B.** A share packages object access for consumer accounts.

### Q2. What happens when a provider updates data in a shared table?

A. Consumer must reload the data  
B. Consumer sees the updated data through the share  
C. Share becomes invalid  
D. Consumer receives a physical copy

**Correct: B.** The consumer queries provider data in place and sees current provider data.

### Q3. Which privilege is required on a database before granting its objects to a share?

A. SELECT  
B. OWNERSHIP  
C. USAGE  
D. INSERT

**Correct: C.** Database USAGE is required; the schema also needs USAGE, and the table/view needs SELECT. SELECT is not a substitute for database USAGE.

### Q4. Which statement about consumer access is correct?

A. Every consumer user automatically gets access  
B. Consumer grants local roles access to the imported database  
C. Consumer must become ACCOUNTADMIN  
D. Provider must create every consumer user

**Correct: B.** Consumer controls local role access to the imported database.

### Q5. Which mechanism supports cross-region sharing through auto-fulfillment?

A. Direct share  
B. Listing  
C. Temporary table  
D. Internal stage

**Correct: B.** Listings support auto-fulfillment across supported regions/clouds.

### Q6. Who pays for compute when a consumer queries shared data?

A. Provider  
B. Consumer  
C. Marketplace  
D. Both always split the cost

**Correct: B.** Consumer runs its own warehouse queries and pays the compute cost.

### Q7. Provider wants to share with a company that has no Snowflake account. What can provider create?

A. Reader account  
B. Materialized view  
C. Transient database  
D. Network rule

**Correct: A.** A reader account is created and owned by the provider.

### Q8. Which statements about normal secure sharing are correct? Select all that apply.

A. Shared objects are read-only to consumers.  
B. Data is normally queried in place.  
C. Consumers automatically own shared tables.  
D. Provider can revoke access.

**Correct: A, B and D.** Shared data remains provider-owned; consumers query it read-only, and provider controls the share.

### Q9. Which feature is designed for controlled collaboration and analysis without unrestricted exposure?

A. Data Clean Room  
B. Direct share  
C. Time Travel  
D. Fail-safe

**Correct: A.** Clean Rooms provide governed collaboration analysis.

### Q10. Which statements about listings are correct? Select all that apply.

A. They can publish data products with descriptive metadata.  
B. They can support cross-region sharing through auto-fulfillment.  
C. They are identical to reader accounts.  
D. They can be used for public or private distribution.

**Correct: A, B and D.** Listings support data-product publishing and public/private distribution; they are not reader accounts.

### Fresh assessment score

Learner responses: 1B, 2B, 3B, 4B, 5B, 6B, 7A, 8ABD, 9A, 10ABD.  
Score: **9/10 (90%)**. Only Q3 was incorrect; learner selected B (OWNERSHIP), while the correct answer is C (USAGE). Remember database USAGE → schema USAGE → table/view SELECT.

## 14. Completion record

| Item | Result | Status |
|---|---:|---|
| Initial quiz | 2/5 (40%) | Remediated |
| Focused remediation | 5/5 (100%) | Passed |
| Fresh assessment | 9/10 (90%) | Passed |
| Lab | Learner confirmed provider-side lab completed | Complete |
| Topic completion gate | Fresh assessment meets 90% threshold | Passed |

**Topic 7 knowledge gate passed.** Domain 2 remains in progress until remaining topics and the domain-end assessment are completed.


# Topic 8 — Governance Monitoring, Auditing and Access History

## Learning objectives
- Distinguish operational query/login history from data-access lineage.
- Use QUERY_HISTORY, LOGIN_HISTORY, ACCESS_HISTORY, POLICY_REFERENCES and TAG_REFERENCES for different audit questions.
- Understand direct objects versus base objects in access lineage.
- Understand Account Usage latency and edition/privilege considerations.
- Apply least-privilege monitoring access through Snowflake database roles.
- Investigate a governance scenario by correlating query, access, policy, tag and login records.

## 1. Monitoring layers

Snowflake monitoring can be approached through:
1. Snowsight operational surfaces such as Query History and Login History.
2. Database-scoped INFORMATION_SCHEMA views and table functions for operational inspection.
3. SNOWFLAKE.ACCOUNT_USAGE views for account-wide historical analysis.

| Capability | INFORMATION_SCHEMA | ACCOUNT_USAGE |
|---|---|---|
| Scope | Database context | Account-wide |
| Freshness | Often more current | View-specific ingestion latency |
| Best use | Recent operational inspection | Historical reporting and audits |
| Retention | Function/view dependent | Many history views retain up to one year |

Do not assume every Account Usage view has the same latency. ACCESS_HISTORY, QUERY_HISTORY and metadata views have different documented refresh windows. If a just-run query is not yet in Account Usage, check Snowsight Query History or the relevant Information Schema function.

## 2. QUERY_HISTORY — SQL execution

QUERY_HISTORY answers: who ran which SQL, using which role and warehouse, and what was its execution status?

Useful columns include QUERY_ID, QUERY_TEXT, USER_NAME, ROLE_NAME, WAREHOUSE_NAME, START_TIME, EXECUTION_STATUS, TOTAL_ELAPSED_TIME, BYTES_SCANNED and ROWS_PRODUCED.

```sql
SELECT
    QUERY_ID, USER_NAME, ROLE_NAME, WAREHOUSE_NAME,
    QUERY_TEXT, EXECUTION_STATUS, START_TIME
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE START_TIME >= DATEADD('DAY', -7, CURRENT_TIMESTAMP())
ORDER BY START_TIME DESC
LIMIT 100;
```

## 3. LOGIN_HISTORY — authentication events

LOGIN_HISTORY answers: who attempted to log in, when, from which client IP, and whether authentication succeeded?

Useful columns include EVENT_TIMESTAMP, USER_NAME, CLIENT_IP, IS_SUCCESS, ERROR_CODE, ERROR_MESSAGE, FIRST_AUTHENTICATION_FACTOR and SECOND_AUTHENTICATION_FACTOR.

```sql
SELECT
    EVENT_TIMESTAMP, USER_NAME, CLIENT_IP, IS_SUCCESS,
    ERROR_CODE, ERROR_MESSAGE
FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
WHERE EVENT_TIMESTAMP >= DATEADD('DAY', -7, CURRENT_TIMESTAMP())
ORDER BY EVENT_TIMESTAMP DESC;
```

Remember: LOGIN_HISTORY is about authentication; QUERY_HISTORY is about SQL execution.

## 4. ACCESS_HISTORY — recorded data access and lineage

ACCESS_HISTORY helps audit recorded data access and modification. Important columns include QUERY_ID, QUERY_START_TIME, USER_NAME, DIRECT_OBJECTS_ACCESSED, BASE_OBJECTS_ACCESSED, OBJECTS_MODIFIED, POLICIES_REFERENCED and OBJECT_MODIFIED_BY_DDL.

- Direct objects: objects explicitly referenced by the query, such as a view queried by the user.
- Base objects: underlying objects involved in producing the result, such as tables behind a view.
- POLICIES_REFERENCED: policy information associated with recorded access.
- OBJECTS_MODIFIED: objects changed by recorded activity.

```sql
SELECT
    QUERY_ID, QUERY_START_TIME, USER_NAME,
    DIRECT_OBJECTS_ACCESSED, BASE_OBJECTS_ACCESSED,
    POLICIES_REFERENCED, OBJECTS_MODIFIED
FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY
WHERE QUERY_START_TIME >= DATEADD('DAY', -7, CURRENT_TIMESTAMP())
ORDER BY QUERY_START_TIME DESC;
```

Important limitations: ACCESS_HISTORY requires Enterprise Edition or higher; it does not record every possible activity and failed queries do not appear as Access History events. Use QUERY_HISTORY to investigate failed SQL execution. Access History can have ingestion latency.

## 5. POLICY_REFERENCES — policy attachment inventory

POLICY_REFERENCES helps identify where policies are attached to objects/columns. It answers: which object is protected by which policy?

```sql
SELECT
    POLICY_NAME, POLICY_KIND,
    REF_DATABASE_NAME, REF_SCHEMA_NAME, REF_ENTITY_NAME,
    REF_COLUMN_NAME, REF_ENTITY_DOMAIN
FROM SNOWFLAKE.ACCOUNT_USAGE.POLICY_REFERENCES
WHERE REF_DATABASE_NAME = 'DOMAIN2_DB'
ORDER BY REF_SCHEMA_NAME, REF_ENTITY_NAME;
```

Distinguish:
- POLICY_REFERENCES: where a policy is attached.
- ACCESS_HISTORY.POLICIES_REFERENCED: policy information associated with a particular recorded access event.

## 6. TAG_REFERENCES — tag inventory

Tags are metadata labels for classification, ownership, domain, sensitivity and governance workflows. A tag alone does not deny access or mask data.

```sql
CREATE OR REPLACE TAG
    DOMAIN2_DB.ADMIN_LAB.DATA_CLASSIFICATION
    COMMENT = 'Business data classification';

ALTER TABLE DOMAIN2_DB.ADMIN_LAB.GOV_CUSTOMERS
SET TAG DOMAIN2_DB.ADMIN_LAB.DATA_CLASSIFICATION = 'CONFIDENTIAL';

SELECT
    TAG_NAME, TAG_VALUE, OBJECT_DATABASE,
    OBJECT_SCHEMA, OBJECT_NAME, COLUMN_NAME
FROM SNOWFLAKE.ACCOUNT_USAGE.TAG_REFERENCES
WHERE OBJECT_DATABASE = 'DOMAIN2_DB'
ORDER BY OBJECT_SCHEMA, OBJECT_NAME;
```

Tag-based masking is a separate policy mechanism; tagging by itself is not enforcement.

## 7. Least-privilege monitoring roles

Snowflake provides database roles in the shared SNOWFLAKE database for delegated monitoring access. Examples include GOVERNANCE_VIEWER, SECURITY_VIEWER, USAGE_VIEWER and OBJECT_VIEWER. Check current role grants and view documentation for the precise coverage needed.

Example governance grant:

```sql
USE ROLE ACCOUNTADMIN;
GRANT DATABASE ROLE SNOWFLAKE.GOVERNANCE_VIEWER
TO ROLE DATA_AUDITOR;
GRANT ROLE DATA_AUDITOR TO USER AUDITOR_USER;
```

This avoids granting ACCOUNTADMIN merely to let an auditor inspect governance metadata. The recipient still needs appropriate role assignment and access to the relevant view.

## 8. Integrated investigation scenario

When investigating a query against a confidential customer table:
1. Use QUERY_HISTORY to identify the SQL, user, role, warehouse, status and query ID.
2. Use ACCESS_HISTORY to inspect recorded direct/base objects and associated policy information.
3. Use POLICY_REFERENCES to confirm where policies are attached.
4. Use TAG_REFERENCES to inspect classification metadata.
5. Use LOGIN_HISTORY if the authentication source or login event is also in question.

Conceptual flow:

```mermaid
flowchart TD
  A[Audit question] --> B[QUERY_HISTORY: who ran SQL?]
  B --> C[ACCESS_HISTORY: what data was accessed?]
  C --> D[POLICY_REFERENCES: where are policies attached?]
  C --> E[TAG_REFERENCES: how is data classified?]
  B --> F[LOGIN_HISTORY: how did the user authenticate?]
```

## 9. Hands-on lab — Domain 2 governance audit

Run in Snowsight Worksheets or SnowSQL. Account Usage visibility depends on privileges, edition and view latency.

### Step A — inspect query activity

```sql
SELECT QUERY_ID, USER_NAME, ROLE_NAME, QUERY_TEXT,
       EXECUTION_STATUS, START_TIME
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE QUERY_TEXT ILIKE '%GOV_CUSTOMERS%'
ORDER BY START_TIME DESC
LIMIT 20;
```

### Step B — inspect login events

```sql
SELECT EVENT_TIMESTAMP, USER_NAME, CLIENT_IP,
       IS_SUCCESS, ERROR_MESSAGE
FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
ORDER BY EVENT_TIMESTAMP DESC
LIMIT 20;
```

### Step C — inspect recorded data access

```sql
SELECT QUERY_ID, USER_NAME, DIRECT_OBJECTS_ACCESSED,
       BASE_OBJECTS_ACCESSED, POLICIES_REFERENCED
FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY
ORDER BY QUERY_START_TIME DESC
LIMIT 20;
```

### Step D — inspect attached policies

```sql
SELECT *
FROM SNOWFLAKE.ACCOUNT_USAGE.POLICY_REFERENCES
WHERE REF_DATABASE_NAME = 'DOMAIN2_DB';
```

### Step E — inspect tags

```sql
SELECT *
FROM SNOWFLAKE.ACCOUNT_USAGE.TAG_REFERENCES
WHERE OBJECT_DATABASE = 'DOMAIN2_DB';
```

### Step F — inspect monitoring grants

```sql
SHOW DATABASE ROLES IN DATABASE SNOWFLAKE;
SHOW GRANTS TO ROLE DATA_AUDITOR;
```

If DATA_AUDITOR does not exist, create it using a role with CREATE ROLE privilege, then grant the appropriate Snowflake database role using a sufficiently privileged grantor.

### Snowsight workflow
- Open Query History and filter by user, time range or query text.
- Open Login History to inspect authentication events.
- Use a Worksheet to query ACCOUNT_USAGE views.
- Inspect Governance & Security areas for available policy and tag monitoring surfaces.
- Compare the audit query's object and policy metadata with the policy/tag inventory.

### SnowSQL workflow
- Connect using an appropriately privileged role.
- Execute the same SELECT statements from a .sql script or prompt.
- Use SHOW DATABASE ROLES and SHOW GRANTS to inspect monitoring permissions.
- If Account Usage data is not yet visible, wait for view ingestion or use a more immediate Information Schema query where available.

### Lab completion record
Lab SQL and Snowsight/SnowSQL instructions were provided. Learner did not separately confirm execution of this Topic 8 lab; status remains **provided — execution not confirmed**.

## 10. Topic 8 key takeaways
- QUERY_HISTORY = SQL execution.
- LOGIN_HISTORY = authentication events.
- ACCESS_HISTORY = recorded data-access lineage and modification details.
- POLICY_REFERENCES = policy attachment inventory.
- TAG_REFERENCES = tag attachment inventory.
- Tags classify; tags alone do not enforce access.
- Account Usage views have view-specific latency.
- ACCESS_HISTORY requires Enterprise Edition or higher and does not record every failed query.
- Prefer least-privilege monitoring database roles over broad ACCOUNTADMIN grants.

## 11. Topic 8 exam traps
1. Do not confuse LOGIN_HISTORY with QUERY_HISTORY.
2. Do not confuse policy attachment inventory with policy references in a particular access record.
3. Direct objects are not necessarily the same as underlying base objects.
4. A tag is not a masking policy or access-denial mechanism.
5. Account Usage is not guaranteed real-time.
6. ACCESS_HISTORY is not a universal log of every failed query.
7. Do not assume every auditor needs ACCOUNTADMIN.

## 12. Topic 8 initial quiz — questions, answers and explanations

### Q1. Which view helps identify SQL statements executed by users?
A. LOGIN_HISTORY  
B. QUERY_HISTORY  
C. TAG_REFERENCES  
D. POLICY_REFERENCES  
**Correct: B.** QUERY_HISTORY records SQL execution metadata.

### Q2. Which view helps investigate underlying data objects accessed?
A. ACCESS_HISTORY  
B. LOGIN_HISTORY  
C. WAREHOUSE_METERING_HISTORY  
D. USERS  
**Correct: A.** ACCESS_HISTORY can include direct and base objects accessed.

### Q3. Which view identifies where a masking or row access policy is attached?
A. QUERY_HISTORY  
B. POLICY_REFERENCES  
C. LOGIN_HISTORY  
D. TAG_REFERENCES  
**Correct: B.** POLICY_REFERENCES reports policy-to-object references.

### Q4. Which statements are correct? Select all that apply.
A. Tags automatically block unauthorized access.  
B. LOGIN_HISTORY records authentication events.  
C. ACCOUNT_USAGE views can have latency.  
D. Tags can help classify data.  
**Correct: B, C and D.** Tags do not independently block access; login history records authentication, and Account Usage can be delayed.

### Q5. Which ACCESS_HISTORY statements are correct? Select all that apply.
A. It can include policies referenced by recorded queries.  
B. It is available in every Snowflake edition.  
C. It can include direct and base objects accessed.  
D. It records every failed query.  
**Correct: A and C.** Access History requires Enterprise Edition or higher and does not record every failed query.

**Initial quiz result: 3/5 (60%).** Q4 and Q5 required remediation.

## 13. Topic 8 focused remediation

### R1. Which statements about tags are correct?
A. Tags automatically deny access to confidential data.  
B. Tags can classify objects and columns.  
C. Tags can support governance and policy automation.  
D. A tag alone is equivalent to a masking policy.  
**Correct: B and C.** Tags provide metadata classification and can support governance workflows, but do not protect data by themselves.

### R2. Which ACCESS_HISTORY statements are correct?
A. It can include direct and base objects accessed.  
B. It records every failed query.  
C. It can include policies referenced by recorded queries.  
D. It replaces QUERY_HISTORY.  
**Correct: A and C.** Access History records data-access lineage and policy information, but does not capture every failed query and does not replace Query History.

### R3. Why might a new query not immediately appear in ACCOUNT_USAGE?
A. Account Usage views can have ingestion latency.  
B. Only ACCOUNTADMIN queries are recorded.  
C. Account Usage updates only once a year.  
D. Queries must be manually inserted.  
**Correct: A.** Account Usage views have view-specific latency.

**Remediation result: 3/3 (100%).**

## 14. Topic 8 fresh 10-question assessment

### Q1. Which view records SQL execution details such as query text and status?
A. LOGIN_HISTORY  
B. QUERY_HISTORY  
C. ACCESS_HISTORY  
D. TAG_REFERENCES  
**Correct: B.** QUERY_HISTORY records SQL execution details.

### Q2. Which view investigates login attempts and client IP addresses?
A. ACCESS_HISTORY  
B. QUERY_HISTORY  
C. LOGIN_HISTORY  
D. POLICY_REFERENCES  
**Correct: C.** LOGIN_HISTORY records authentication events and client details.

### Q3. Which view identifies direct and underlying objects involved in recorded data access?
A. ACCESS_HISTORY  
B. TAG_REFERENCES  
C. LOGIN_HISTORY  
D. WAREHOUSE_EVENTS  
**Correct: A.** ACCESS_HISTORY can include direct and base objects accessed.

### Q4. Which view identifies where a masking policy is attached?
A. QUERY_HISTORY  
B. POLICY_REFERENCES  
C. LOGIN_HISTORY  
D. TAG_REFERENCES  
**Correct: B.** POLICY_REFERENCES reports policy-to-object references.

### Q5. Which tag statements are correct? Select all that apply.
A. Tags can classify data.  
B. Tags automatically deny SELECT privileges.  
C. Tags can be applied to objects and columns.  
D. Tags alone are equivalent to masking policies.  
**Correct: A and C.** Tags classify and label data; they do not independently enforce access restrictions.

### Q6. Which ACCOUNT_USAGE statements are correct? Select all that apply.
A. Views can have ingestion latency.  
B. All views update instantly.  
C. It supports account-wide historical analysis.  
D. It replaces all Information Schema functions.  
**Correct: A and C.** Account Usage provides account-wide historical views, but latency varies and it does not replace Information Schema.

### Q7. Which database role is intended for governance monitoring access?
A. SNOWFLAKE.GOVERNANCE_VIEWER  
B. SNOWFLAKE.PUBLIC  
C. SNOWFLAKE.USERADMIN  
D. SNOWFLAKE.SYSADMIN  
**Correct: A.** GOVERNANCE_VIEWER provides access to governance-related monitoring views.

### Q8. Which ACCESS_HISTORY statements are correct? Select all that apply.
A. It can include policies referenced by recorded queries.  
B. It records every failed query.  
C. It can include objects modified by queries.  
D. It is available in every Snowflake edition.  
**Correct: A and C.** It includes access and modification details for recorded activity, but does not capture every failed query and requires Enterprise Edition or higher.

### Q9. An auditor wants to know which user ran a query and which warehouse executed it. Which view?
A. QUERY_HISTORY  
B. TAG_REFERENCES  
C. POLICY_REFERENCES  
D. LOGIN_HISTORY  
**Correct: A.** QUERY_HISTORY includes user and warehouse information.

### Q10. A newly executed query is missing from an ACCOUNT_USAGE view. What is the best explanation?
A. The query was automatically deleted.  
B. Account Usage ingestion latency may delay its appearance.  
C. Only ACCOUNTADMIN queries are recorded.  
D. The database must be recreated.  
**Correct: B.** Account Usage views are not necessarily real-time.

**Learner responses:** 1B, 2C, 3A, 4B, 5AC, 6AC, 7A, 8AC, 9A, 10B.  
**Fresh assessment result: 10/10 (100%).** All ten answers were correct; Topic 8 passed the 90% gate.

## 15. Topic 8 completion record

| Component | Result | Status |
|---|---:|---|
| Initial quiz | 3/5 (60%) | Remediated |
| Focused remediation | 3/3 (100%) | Passed |
| Fresh assessment | 10/10 (100%) | Passed |
| Lab instructions | Snowsight and SnowSQL | Provided; execution unconfirmed |
| Topic completion gate | Fresh assessment ≥90% | Passed |

**Topic 8 passed.**

## 16. Domain 2 coverage review — learning-track inventory

This learning track has covered the following account-management, governance, protection and collaboration themes:

| Topic | Coverage | Learning record |
|---|---|---|
| 1. Account structure | Organization/account/object hierarchy, context and object naming | Quiz 5/5 |
| 2. RBAC | System roles, role hierarchy, privileges, future grants | Quiz 5/5 |
| 3. Users and authentication | User administration, MFA, SSO, key-pair authentication, authentication policies | Initial 4/5; remediation and fresh 10/10 |
| 4. Network security | Network rules/policies, ingress/egress, private connectivity | Initial 7/10; remediation and fresh 10/10 |
| 5. Data governance | Masking, row access, tags, classification, secure views and governance metadata | Quiz 5/5 |
| 6. Data protection and recovery | Time Travel, Fail-safe, encryption and customer-managed keys | Quiz 5/5 |
| 7. Data sharing and collaboration | Secure shares, listings, reader accounts, clean rooms | Initial 2/5; remediation 5/5; fresh 9/10 |
| 8. Governance monitoring and auditing | Query/login/access history, policy/tag references, monitoring roles | Initial 3/5; remediation 3/3; fresh 10/10 |

### Coverage strengths
- Account hierarchy, RBAC and least privilege.
- User authentication methods and network restrictions.
- Dynamic masking, row-level security, tags and classification.
- Recovery, retention, encryption and customer-managed key concepts.
- Secure sharing, listings, reader accounts and clean-room concepts.
- Audit views and the distinction between execution, authentication, access lineage and policy inventory.

### Final validation still required
This is a curriculum coverage review of the lessons delivered in this project, not a claim that these eight topics exactly reproduce the official exam's numbered domains or every detailed objective. The official COF-C03 overview describes broad skills: AI Data Cloud architecture, account and warehouse management, loading/unloading/transformation, structured/semi-structured/unstructured data, performance monitoring/optimization, data collaboration/protection and connectivity. We must cross-check the downloadable current study guide objective list before claiming exact objective-by-objective completion.

Potential cross-domain topics to verify against the current study guide and the rest of the course include:
- Replication, failover/failback and account/database availability concepts.
- Resource monitors, usage monitoring and account-level cost controls.
- Object dependencies and DDL auditing.
- Any additional governance or security objective explicitly listed in the current COF-C03 guide.

**Domain 2 learning-track status:** all eight planned topics have passed their topic-level knowledge gates. The Domain 2 end assessment has not yet been taken. Do not mark the domain fully passed until the official objective cross-check, any identified gap lessons, and the domain assessment are complete.


---

# Domain 2 progress checkpoint — 17 December 2026

This is a progress checkpoint, not a Domain 2 pass declaration.

## 17. Supplementary gap lesson — Resource Monitors, Replication and Failover/Failback

### 17.1 Resource monitors

A resource monitor tracks credit consumption for assigned virtual warehouses and can notify or suspend them at configured thresholds. It is not a universal cap on all Snowflake services.

    USE ROLE ACCOUNTADMIN;

    CREATE OR REPLACE RESOURCE MONITOR D2_MONTHLY_MONITOR
      WITH CREDIT_QUOTA = 100
      FREQUENCY = MONTHLY
      START_TIMESTAMP = IMMEDIATELY
      TRIGGERS
        ON 75 PERCENT DO NOTIFY
        ON 90 PERCENT DO NOTIFY
        ON 100 PERCENT DO SUSPEND;

    ALTER WAREHOUSE CERTIFICATION_WH
      SET RESOURCE_MONITOR = D2_MONTHLY_MONITOR;

    SHOW RESOURCE MONITORS;
    DESCRIBE RESOURCE MONITOR D2_MONTHLY_MONITOR;

- NOTIFY sends a notification and does not suspend the warehouse.
- SUSPEND lets running statements finish before suspension.
- SUSPEND_IMMEDIATE cancels running statements.
- Resource monitors can be assigned at account or warehouse level. Only ACCOUNTADMIN can create them.
- Resource monitors focus on warehouse credit consumption. Snowflake Budgets provide broader monitoring for supported services, including serverless and AI services.
- A monitor must be assigned to the account or warehouse to apply.

### 17.2 Replication

Replication copies supported Snowflake objects from a source account to a target account. A secondary replica is normally read-only until promoted. Replication is performed through refreshes, not assumed to be synchronous.

- A replication group provides replication of supported objects.
- A failover group additionally supports promotion of the secondary group to primary.
- Database and share replication are available across editions.
- Failover groups and replication of broader account objects require Business Critical Edition or higher.
- Replication availability depends on supported source/target regions, cloud platforms, organization configuration, object types and privileges.

Illustrative source-account example; requires a properly enabled second account and valid identifiers:

    CREATE FAILOVER GROUP D2_PRODUCTION_FG
      OBJECT_TYPES = USERS, ROLES, WAREHOUSES, RESOURCE MONITORS, DATABASES
      ALLOWED_DATABASES = DOMAIN2_DB
      ALLOWED_ACCOUNTS = MYORG.DR_ACCOUNT
      REPLICATION_SCHEDULE = '10 MINUTE';

Target-account replica and refresh:

    CREATE FAILOVER GROUP D2_PRODUCTION_FG
      AS REPLICA OF MYORG.PRIMARY_ACCOUNT.D2_PRODUCTION_FG;

    ALTER FAILOVER GROUP D2_PRODUCTION_FG REFRESH;
    SHOW FAILOVER GROUPS;

These are architecture examples only; do not run placeholders in a single-account lab.

### 17.3 Failover and failback

- Failover: promote the secondary failover group to primary, typically during a disaster or planned transition.
- Failback: after recovery, synchronize the intended primary environment and deliberately return production to it.
- The secondary's recovery point depends on its most recent successful refresh; it may not contain the latest source transactions.
- Promotion requires appropriate privileges and must be planned around refresh state and application connection changes.

Promotion example, run in the target account with the required FAILOVER privilege:

    ALTER FAILOVER GROUP D2_PRODUCTION_FG PRIMARY;

### 17.4 Cost and recovery feature distinctions

| Feature | Main purpose |
|---|---|
| Resource monitor | Warehouse credit monitoring and threshold actions |
| Snowflake Budget | Broader cost monitoring for supported services |
| Time Travel | Customer-accessible historical data recovery within retention |
| Fail-safe | Snowflake-assisted recovery after Time Travel for eligible permanent data |
| Replication | Maintain supported copies in another account |
| Failover | Promote a secondary to primary |
| Failback | Return operations to the preferred primary after recovery |

### 17.5 Snowsight and SnowSQL lab record

Single-account resource monitor lab was provided:

    CREATE WAREHOUSE IF NOT EXISTS D2_COST_LAB_WH
      WAREHOUSE_SIZE = 'XSMALL'
      AUTO_SUSPEND = 60
      AUTO_RESUME = TRUE
      INITIALLY_SUSPENDED = TRUE;

    CREATE OR REPLACE RESOURCE MONITOR D2_COST_LAB_MONITOR
      WITH CREDIT_QUOTA = 20
      FREQUENCY = MONTHLY
      START_TIMESTAMP = IMMEDIATELY
      TRIGGERS ON 50 PERCENT DO NOTIFY;

    ALTER WAREHOUSE D2_COST_LAB_WH
      SET RESOURCE_MONITOR = D2_COST_LAB_MONITOR;

    SHOW RESOURCE MONITORS;
    DESCRIBE RESOURCE MONITOR D2_COST_LAB_MONITOR;

The lab instructions covered Snowsight and SnowSQL. Learner submitted the assessment but did not explicitly confirm that the lab SQL was executed. Replication/failover lab is an inspection/architecture exercise unless a second account is available.

### 17.6 Assessment result and correction

Submitted answers:
- Q1 B, Q2 B, Q3 C, Q4 A, Q5 A/B/C, Q6 B, Q7 B, Q8 B, Q9 B, Q10 A/B/C.

Correct answers:
- Q1 B, Q2 B, Q3 C, Q4 B, Q5 A/B, Q6 B, Q7 B, Q8 A, Q9 B, Q10 A/B.

**Verified score: 7/10 (70%).** The earlier conversational score of 6/10 was a counting error; the correct score is 7/10. Missed concepts: the action of SUSPEND (Q4), replication capabilities available across editions (Q5), failover promotion command (Q8), and failback statements (Q10). The 90% pass gate has not been met. Focused remediation and a fresh assessment are still required.

## 18. Supplementary lesson — Object Dependencies, Lineage and DDL Auditing

This is useful operational knowledge and is labelled supplementary until verified against the detailed current COF-C03 study guide. Do not treat it as a separately confirmed exam objective.

### 18.1 Dependency direction

If a view reads a table:
- The table is the referenced object.
- The view is the referencing object.

Example:

    CREATE OR REPLACE VIEW D2_CUSTOMER_EMAILS AS
    SELECT CUSTOMER_ID, EMAIL
    FROM CUSTOMERS;

Conceptual lineage:

    CUSTOMERS (referenced/source)
           |
           v
    D2_CUSTOMER_EMAILS (referencing/dependent view)

### 18.2 OBJECT_DEPENDENCIES

SNOWFLAKE.ACCOUNT_USAGE.OBJECT_DEPENDENCIES reports supported object dependency relationships. Important fields include referenced and referencing database/schema/object names and domains, plus DEPENDENCY_TYPE.

Dependency type concepts:
- BY_NAME: relationship based on object name.
- BY_ID: relationship based on internal object ID.
- BY_NAME_AND_ID: relationship uses both name and ID.

Example impact-analysis query:

    SELECT
      REFERENCED_OBJECT_NAME,
      REFERENCED_OBJECT_DOMAIN,
      REFERENCING_OBJECT_NAME,
      REFERENCING_OBJECT_DOMAIN,
      DEPENDENCY_TYPE
    FROM SNOWFLAKE.ACCOUNT_USAGE.OBJECT_DEPENDENCIES
    WHERE REFERENCED_DATABASE = 'DOMAIN2_DB'
      AND REFERENCED_SCHEMA = 'ADMIN_LAB'
      AND REFERENCED_OBJECT_NAME = 'D2_LINEAGE_CUSTOMERS';

Limitations:
- Account Usage has ingestion latency; the dependency view can take up to three hours to reflect changes.
- Not every possible object relationship is tracked.
- CTAS and DML data movement do not automatically create a dependency record merely because data was copied.

### 18.3 DDL auditing

DDL includes object-definition operations such as CREATE, ALTER, DROP, and supported object replacement operations.

Use QUERY_HISTORY to investigate who ran a DDL statement and when:

    SELECT
      QUERY_ID, QUERY_TYPE, USER_NAME, ROLE_NAME,
      START_TIME, QUERY_TEXT
    FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
    WHERE QUERY_TEXT ILIKE '%D2_DDL_AUDIT_TEST%'
    ORDER BY START_TIME DESC;

Use ACCESS_HISTORY for recorded data access and modifications, including supported DDL modification details:

    SELECT
      QUERY_ID, QUERY_START_TIME, USER_NAME,
      DIRECT_OBJECTS_ACCESSED, BASE_OBJECTS_ACCESSED,
      OBJECTS_MODIFIED, OBJECT_MODIFIED_BY_DDL
    FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY
    ORDER BY QUERY_START_TIME DESC
    LIMIT 100;

Distinguish:
- QUERY_HISTORY: SQL execution record.
- ACCESS_HISTORY: recorded data access and modification lineage.
- OBJECT_DEPENDENCIES: supported object-to-object dependency relationships.
- LOGIN_HISTORY: authentication events.

ACCESS_HISTORY requires Enterprise Edition or higher and is not a universal record of every query or failed statement.

### 18.4 Snowsight and SnowSQL lab

The lesson provided a lab to create a source table, dependent views, inspect OBJECT_DEPENDENCIES, execute CREATE/ALTER/DROP statements, and query QUERY_HISTORY and ACCESS_HISTORY. The lab was provided for both Snowsight and SnowSQL. Execution was not confirmed.

### 18.5 Knowledge-check status

Three questions were presented:
1. Identify the referencing object when a view references a table.
2. Identify the view for supported object dependency analysis.
3. Identify the history view to find the user and SQL statement that dropped a table.

Learner requested to move to the next topic without submitting answers. **Assessment pending; no score recorded.**

## 19. Domain 2 checkpoint — current status

| Area | Latest status |
|---|---|
| Original eight planned topics | All eight topic-level gates passed |
| Resource monitors / replication / failover | 7/10 (70%); remediation and fresh retest pending |
| Object dependencies / DDL auditing | Lesson delivered; 3-question check pending |
| Domain 2 final assessment | Not taken |
| Snowsight/SnowSQL lab execution for new gap lessons | Provided; execution not confirmed |
| Official detailed objective cross-check | Still required before claiming exact objective coverage |

**Domain 2 is not yet certified as passed or closed.** This checkpoint preserves everything completed so far without falsely marking the two gap lessons or final domain assessment as passed. The next completion steps are remediation and a fresh assessment for replication/resource monitors, the object-dependency knowledge check, official study-guide objective validation, and then a fresh mixed Domain 2 assessment with a 90% minimum.
