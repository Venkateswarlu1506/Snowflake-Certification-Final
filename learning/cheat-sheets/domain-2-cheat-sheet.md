# Domain 2 — Account Management and Data Governance
## Quick-reference cheat sheet

Use this as a rapid revision aid alongside the full Domain 2 learning record. It includes progress notes where an assessment is still pending.

## 1. Account and object hierarchy

Organization → Account → Database → Schema → Objects.

- Warehouses, users, roles and account policies are account-level resources, not children of a database.
- Fully qualified object name: DATABASE.SCHEMA.OBJECT.
- Organization-level administration (for example ORGADMIN) is distinct from account-level roles.

## 2. Standard system roles

| Role | Main responsibility |
|---|---|
| ACCOUNTADMIN | Highest account role; combines SYSADMIN and SECURITYADMIN authority |
| SECURITYADMIN | Security administration and MANAGE GRANTS |
| USERADMIN | Create/manage users and roles |
| SYSADMIN | Create/manage warehouses, databases and objects |
| PUBLIC | Automatically granted baseline role |

- ORGADMIN is an organization-level role, not one of the five standard account roles.
- Prefer least privilege and custom functional roles.
- Role hierarchy: grant a child role to a parent role; parent inherits child privileges.
- Common object access needs: USAGE on database, schema and warehouse, plus SELECT on the table/view.
- Future grants apply to future objects; ALL grants apply to existing objects at grant time.

## 3. Users and authentication

Authentication verifies identity; authorization determines permitted actions.

| Method | Key idea |
|---|---|
| Password | Password-based sign-in |
| MFA | Additional authentication factor |
| SSO | Federated login, commonly SAML or OIDC |
| Key-pair | Client proves possession of private key; public key is registered on Snowflake user |

Key-pair reminders:
- Private key stays with the client and must be protected.
- Public key is registered on the Snowflake user.
- RSA_PUBLIC_KEY and RSA_PUBLIC_KEY_2 support key rotation.
- Authentication policies restrict allowed authentication methods and MFA requirements.
- Avoid applying a restrictive account-wide policy without testing and a recovery plan.

## 4. Network security

- Network policies restrict inbound connection sources.
- Network rules describe network identifiers; policies apply allow/block logic.
- INGRESS = traffic entering Snowflake.
- EGRESS = Snowflake reaching external destinations; external access integrations are relevant.
- Private connectivity options include AWS PrivateLink, Azure Private Link and Google Cloud Private Service Connect.
- Private connectivity does not replace authentication or RBAC.
- Never apply sample documentation IP ranges as a real policy; they can lock you out.

Illustrative pattern:

    CREATE NETWORK RULE CORP_INGRESS
      MODE = INGRESS
      TYPE = IPV4
      VALUE_LIST = ('203.0.113.10/32');

    CREATE NETWORK POLICY CORP_POLICY
      ALLOWED_NETWORK_RULE_LIST = ('CORP_INGRESS');

    ALTER USER ANALYST_USER SET NETWORK_POLICY = CORP_POLICY;

The IP above is documentation-only, not a real user address.

## 5. Data governance and protection policies

| Feature | Purpose | Does not mean |
|---|---|---|
| Masking policy | Dynamic column-value protection | Row filtering |
| Row access policy | Determines which rows are visible | Column masking |
| Tag | Metadata classification/label | Automatic access denial |
| Classification | Identifies sensitive data categories | Automatic enforcement |
| Secure view | Protects view definition/metadata exposure | Replacement for RBAC or policies |

- Row access policies evaluate row visibility; masking policies transform protected column values.
- Mapping tables can implement user/role-to-row entitlements.
- Tag-based masking uses tags to drive policy application.
- Secure views can be useful for controlled sharing, but do not replace least privilege.

## 6. Time Travel, Fail-safe and encryption

| Feature | Purpose |
|---|---|
| Time Travel | Customer-accessible historical querying, cloning and undrop within retention |
| Fail-safe | Snowflake-assisted recovery after Time Travel for eligible permanent tables |
| Encryption | Protects stored data; enabled by default |
| Customer-managed key / Tri-Secret Secure | Adds customer-managed key control in supported editions/configurations |

Time Travel reminders:
- Permanent tables: default 1 day; up to 90 days on Enterprise Edition or higher.
- Standard Edition maximum is 1 day.
- Temporary/transient tables have up to 1 day and no Fail-safe.
- Fail-safe is 7 days for eligible permanent tables after Time Travel; it is not normal self-service SQL recovery.

Syntax:

    SELECT * FROM ORDERS AT (OFFSET => -3600);
    SELECT * FROM ORDERS BEFORE (STATEMENT => 'QUERY_ID');
    UNDROP TABLE ORDERS;
    CREATE TABLE ORDERS_RECOVERY CLONE ORDERS AT (OFFSET => -3600);

Encryption: distinguish encryption at rest/in transit from masking. Tri-Secret Secure combines Snowflake-managed and customer-managed key controls; loss/revocation of a required customer key can affect data availability.

## 7. Secure Data Sharing

- Provider shares supported objects; consumer queries shared data in place.
- Consumer does not receive a normal writable copy of provider data.
- Provider pays storage; consumer pays compute for its queries.
- Provider can revoke access.
- Consumer grants local roles access to the imported database.
- Direct shares, listings, Data Exchange and reader accounts have different distribution/use cases.
- Cross-region/cross-cloud sharing uses supported listing/auto-fulfillment capabilities.
- Reader accounts are created for consumers without their own Snowflake account; provider bears their usage costs.
- Data Clean Rooms enable governed collaboration, not unrestricted raw-data access.

Provider-side pattern:

    CREATE SHARE SALES_SHARE;
    GRANT USAGE ON DATABASE SALES_DB TO SHARE SALES_SHARE;
    GRANT USAGE ON SCHEMA SALES_DB.PUBLIC TO SHARE SALES_SHARE;
    GRANT SELECT ON TABLE SALES_DB.PUBLIC.ORDERS TO SHARE SALES_SHARE;
    ALTER SHARE SALES_SHARE ADD ACCOUNTS = CONSUMER_ACCOUNT;

Consumer-side pattern:

    CREATE DATABASE SHARED_SALES
      FROM SHARE PROVIDER_ACCOUNT.SALES_SHARE;
    GRANT IMPORTED PRIVILEGES ON DATABASE SHARED_SALES
      TO ROLE ANALYST_ROLE;

## 8. Monitoring and auditing

| View | Best question |
|---|---|
| QUERY_HISTORY | Who ran which SQL, when, and with what status/warehouse? |
| LOGIN_HISTORY | Who attempted to log in, from where, and did authentication succeed? |
| ACCESS_HISTORY | Which recorded direct/base objects were accessed or modified? |
| POLICY_REFERENCES | Where are policies attached? |
| TAG_REFERENCES | Where are tags attached? |
| OBJECT_DEPENDENCIES | Which supported objects depend on which other objects? |

- ACCOUNT_USAGE is account-wide but has view-specific ingestion latency.
- INFORMATION_SCHEMA can be useful for more immediate, database-scoped operational inspection.
- ACCESS_HISTORY requires Enterprise Edition or higher and does not record every possible activity or every failed query.
- Direct objects are explicitly referenced; base objects are underlying objects involved in access.
- Tags classify data but do not independently protect it.
- GOVERNANCE_VIEWER, SECURITY_VIEWER, USAGE_VIEWER and OBJECT_VIEWER are useful shared database roles; grant only the needed role.

Example audit queries:

    SELECT QUERY_ID, USER_NAME, ROLE_NAME, QUERY_TEXT, START_TIME
    FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
    ORDER BY START_TIME DESC
    LIMIT 50;

    SELECT EVENT_TIMESTAMP, USER_NAME, CLIENT_IP, IS_SUCCESS
    FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
    ORDER BY EVENT_TIMESTAMP DESC
    LIMIT 50;

    SELECT QUERY_ID, USER_NAME, DIRECT_OBJECTS_ACCESSED,
           BASE_OBJECTS_ACCESSED, OBJECTS_MODIFIED
    FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY
    ORDER BY QUERY_START_TIME DESC
    LIMIT 50;

## 9. Resource monitors and budgets

- Resource monitors track warehouse credit usage.
- NOTIFY sends an alert.
- SUSPEND waits for running statements to finish, then suspends.
- SUSPEND_IMMEDIATE cancels running statements.
- Only ACCOUNTADMIN creates resource monitors.
- A resource monitor can be assigned at account or warehouse level.
- Resource monitors do not control all serverless/AI services; Snowflake Budgets provide broader monitoring for supported services.

    CREATE RESOURCE MONITOR WH_MONITOR
      WITH CREDIT_QUOTA = 100
      FREQUENCY = MONTHLY
      START_TIMESTAMP = IMMEDIATELY
      TRIGGERS
        ON 80 PERCENT DO NOTIFY
        ON 100 PERCENT DO SUSPEND;

    ALTER WAREHOUSE ANALYTICS_WH
      SET RESOURCE_MONITOR = WH_MONITOR;

    SHOW RESOURCE MONITORS;
    DESCRIBE RESOURCE MONITOR WH_MONITOR;

## 10. Replication and failover

- Replication maintains supported copies in another account through refresh operations.
- Secondary replicated objects are normally read-only until promotion.
- Replication group = replicate supported objects.
- Failover group = replication plus ability to promote secondary to primary.
- Database and share replication are available across editions.
- Failover groups and replication of broader account objects require Business Critical Edition or higher.
- Recovery point depends on latest successful refresh; replication is not assumed synchronous.

Illustrative commands; require configured source/target accounts:

    CREATE FAILOVER GROUP DR_GROUP
      OBJECT_TYPES = USERS, ROLES, WAREHOUSES, DATABASES
      ALLOWED_DATABASES = PROD_DB
      ALLOWED_ACCOUNTS = MYORG.DR_ACCOUNT
      REPLICATION_SCHEDULE = '10 MINUTE';

    CREATE FAILOVER GROUP DR_GROUP
      AS REPLICA OF MYORG.PRIMARY_ACCOUNT.DR_GROUP;

    ALTER FAILOVER GROUP DR_GROUP REFRESH;
    ALTER FAILOVER GROUP DR_GROUP PRIMARY;

Failover promotes the secondary. Failback is a controlled return to the preferred primary after recovery, synchronization and validation.

## 11. Object dependencies and DDL auditing — supplementary

This is practical administration knowledge; it is not being claimed as a separately confirmed exam objective.

- Referenced object = source/dependency.
- Referencing object = dependent object.
- OBJECT_DEPENDENCIES records supported object relationships and dependency type (BY_NAME, BY_ID, BY_NAME_AND_ID).
- Account Usage dependency data can have up to three hours of latency; not all relationships are tracked.
- QUERY_HISTORY is the first place to identify the user and SQL statement that ran a DDL command.
- ACCESS_HISTORY provides recorded access/modification lineage, not a universal DDL/query log.

    SELECT REFERENCED_OBJECT_NAME, REFERENCING_OBJECT_NAME, DEPENDENCY_TYPE
    FROM SNOWFLAKE.ACCOUNT_USAGE.OBJECT_DEPENDENCIES;

## 12. High-value exam traps

1. Authentication is not authorization.
2. ORGADMIN is organization-level; ACCOUNTADMIN is account-level.
3. Parent roles inherit child role privileges.
4. USAGE on database, schema and warehouse plus SELECT on the object are common query prerequisites.
5. Network policies restrict connection origins; they do not grant object privileges.
6. Tags classify; masking and row access policies enforce protections.
7. Time Travel is customer-accessible; Fail-safe is Snowflake-assisted.
8. Transient and temporary tables have no Fail-safe.
9. Provider pays storage and consumer pays compute for secure shares.
10. A shared database is read-only for the consumer.
11. QUERY_HISTORY is SQL execution; LOGIN_HISTORY is authentication; ACCESS_HISTORY is recorded data access.
12. Resource monitor SUSPEND and SUSPEND_IMMEDIATE are different.
13. Failover promotes the secondary; failback is a controlled return after recovery.
14. Do not assume a secondary replica is current beyond its latest successful refresh.

## 13. Current learning status

- Original eight planned Domain 2 topics: all topic-level gates passed.
- Resource monitors/replication/failover assessment: **7/10 (70%)**; remediation and fresh retest pending.
- Object dependencies/DDL auditing: taught; three-question check pending.
- Domain 2 final assessment: not yet taken.
- New gap labs: instructions provided; execution not confirmed.
- Domain 2 must not be marked passed until pending checks and a fresh mixed assessment meet the 90% gate.

## Full notes
See [Domain 2 complete learning record](../domain-2-account-management-and-data-governance.md).