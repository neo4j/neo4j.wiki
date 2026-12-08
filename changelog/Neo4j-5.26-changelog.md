
## 5.26.35


### Cypher

- https://github.com/neo4j/neo4j/issues/14041
- [COPS-1114] Bump Shiro to 3.0.2

### Misc

- Bump akka from 2.6.19 to 2.6.21.
- Bump grpc from 1.68.0 to 1.85.1 to align all gRPC modules on a single version.
- Bump netty from 4.1.138.Final to 4.1.141.Final for security fixes in HTTP/1.1, HTTP/2, TLS, buffer and DNS handling.

    Bump jetty from 12.1.13 to 12.1.15 for bug fixes.
- Bump slf4j from 2.0.9 to 2.0.20 for bug fixes.

    Bump dropwizard metrics from 4.2.28 to 4.2.40 for bug fixes.
    Bump protobuf from 3.25.5 to 3.25.9 for bug fixes.
    Bump AWS SDK from 2.31.20 to 2.31.78 for bug fixes.
    Bump Azure SDK libraries (azure-core 1.57.1, azure-core-http-netty 1.16.8, azure-identity 1.18.7, azure-core-management 1.19.8) for bug fixes.
    Bump picocli from 4.7.6 to 4.7.7 for bug fixes.
    Bump jctools from 4.0.5 to 4.0.7 for bug fixes.
    Bump jettison from 1.5.4 to 1.5.7 for bug fixes.
    Bump jose4j from 0.9.6 to 0.9.7 for bug fixes.
    Bump zstd-jni from 1.5.7-25 to 1.5.7-29 for bug fixes.
    Bump reactor from 2025.0.8 to 2025.0.9 for bug fixes.
    Bump typesafe config from 1.4.2 to 1.4.10 for bug fixes.
- Bump commons-codec from 1.17.1 to 1.23.0 for CVE-2026-119078

    Bump wiremock from 2.35.0 to 3.13.2 for CVE-2023-41329
- Fix possible "Queue full" in Rx2SyncStream

## 5.26.34


### Clustering

- Fix bug to ensure to we discard inbound netty frames when pipeline fails.

### Cypher

- Address CVE-2026-8484 (remove the jansi dependency)

### Misc

- Bump google-cloud-storage from 2.70.0 to 2.79.0 to fix CVE-2026-118259.
- Fix CVE-2026-89407,  CVE-2026-89425, CVE-2026-91776, CVE-2026-91777
- Fix block format read tearing on concurrently created and deleted nodes (5.26 backport)
- Bump reactor-bom 2024.0.11 -> 2025.0.8, pin reactor-netty to 1.2.18 for r Netty 4.1 compatibility

## 5.26.33


### Cypher

- no longer erroneously simplifies `v IN [0, 0.0]` to `v IN []`.

### Kernel

- Fixed an issue where a deleted entity would be returned when querying an index if the index had a change for that entity in the same transaction before the deletion.

### Misc

- Bump lz4-java from 1.11.1 to 1.12.1 for CVE-2026-106451

    Bump guava from 33.3.1-jre to 33.7.2-jre for CVE-2026-102554
    Bump snappy-java from 1.1.10.8 to 1.1.10.12 for CVE-2026-93451, CVE-2026-108106, CVE-2026-116590
    Bump zstd-jni from 1.5.6-6 to 1.5.7-25 for CVE-2026-87795, CVE-2026-90560
    Bump logback from 1.5.9 to 1.6.6 for CVE-2026-13006
- Native truncation of transaction log files on rotation
- Fix CVE-2026-89407, CVE-2026-89425, CVE-2026-91776, CVE-2026-91777

## 5.26.32


### Clustering

- when migrating the `causal_clustering.load_balancing.config.server_policies` configuration setting do not duplicate `server_policies` in the resulting migrated configuration.

### Cypher

- Fix planner crash on ORDER BY after WITH DISTINCT * when a path variable is involved.
- Add missing eager operator when a variable is reused across multiple renames.

### Security

- Bump Netty to 4.1.138.Final

### Misc

- Bump parquet 1.18.0 -> 1.18.1 to fix `CVE-2026-73334`
- Bump azure-core-http-netty 1.16.2 -> 1.16.7
- Bump jackson-core and jackson-databind 2.22.2 -> 2.22.3 to fix `CVE-2026-89407`, `CVE-2026-89425`, `CVE-2026-91776`, `CVE-2026-91777`

## 5.26.31


### Cypher

- plain text query log now escapes potentially dangerous unicode characters to avoid log injection. Fixes `CVE-2026-1337` and `GHSA-xr72-g735-4vwp`.

### Misc

- Bump jackson dependency to 2.22.2 to fix `CVE-2026-19032`, `CVE-2026-68497`, `CVE-2026-83557`.

## 5.26.30

### Drivers

- Update neo4j-java-driver from 5.28.14 to 5.28.15.

### Misc

- Bump bouncycastle 1.79 -> 1.85 to fix CVE-2025-14813, CVE-2026-0636 and CVE-2026-5588
- Bump netty to 4.1.137 and parquet to 1.18.0 to fix GHSA-r7wm-3cxj-wff9, CVE-2026-54513, CVE-2026-54512 (Note: parquet brings in its own shaded jackson, so the bump in parquest also bumped the version of the shaded jackson, which resolved the CVEs)

## 5.26.29


### Clustering

- Introduce a setting `dbms.cluster.raft.async_channel_acquisition_enabled` which is defaulted to false. When set to true, raft message sending is asynchronous and can help cases where unavailable members can cause write delays (see documentation for further details). Note that this is not new functionality, rather this setting exposes and internal setting publicly.

### Cypher

- Fixes a bug in Composite where subquery dependencies were mistakenly propagated to all `WITH` clauses. For aggregating `WITH` clauses, this incorrectly altered the set of grouping keys.
- Update Apache Shiro to 3.0.0 as the 2.x series is now EOL
- Fix error classification of "create relationship %s, node %s is missing" from database error to client error.
- Fixed a bug where EXISTS expression nested in a quantified path pattern would trigger a class cast exception.

### Drivers

- Update neo4j-java-driver from 5.28.13 to 5.28.14.

### Kernel

- Update log4j version to 2.26.1 to fix CVE-2026-49844

### Misc
- Bump google-cloud-storage 2.60.0 -> 2.70.0 to fix CVE-2026-45292

## 5.26.28


### Cypher

- COPS-699: Bump Shiro to 2.2.1 (#38315)
- Fixes a bug that caused parallel runtime to return incorrect results for queries containing desugared map projections, e.g. `MATCH (n) RETURN n {.*} AS map`.

### Misc

- In neo4j admin import: Allow importing from parquet files containing row groups of size 0.
- In neo4j admin import: Properly scope parquet header files to the file group.
- Fix bug where outbound network chunks for secondaries where not flushed properly. This could lead to buffer overflow in the outbound

## 5.26.27


### Misc

- Update to netty `4.1.135.Final` to address various CVEs

## 5.26.26


### Cypher

- Fix missing planned leveraged order causing `COUNT(DISTINCT)` to overcount in pipelined runtime under certain conditions

### Drivers

- Update neo4j-java-driver from 5.28.12 to 5.28.13.

### Misc

- Bump netty to 4.1.133.Final for CVE-2026-42579 etc.
- Bump log4j 2.25.3 -> 2.25.4 to mitigate CVE-2026-34480, CVE-2026-34478, CVE-2026-34477, CVE-2026-34481

## 5.26.25


### Clustering

- Fix bug in seed syncing where a server may fail even if the seeding servers can eventually find a quorum.

### Cypher

- Always report underlying Neo4j version in EXPLAIN and PROFILE output, up to and including the point release.
- Fix bug where running the same GRANT/REVOKE PBAC privilege command containing a temporal function will throw an error on the second command. Now it succeeds and gives a warning that no changes were made on the second command.

### Drivers

- Update neo4j-java-driver from 5.28.11 to 5.28.12.
- Update `neo4j-java-driver` from 5.28.10 to 5.28.11 and `netty-bom` from 4.1.129.Final to 4.1.131.Final.

### Kernel

- Fixes a bug in record format where iterating the relationships of a node that concurrently turns dense could return wrong query results.
- Fixes some cases of ID allocation not reusing available free IDs and instead growing store file unnecessarily. Also fixes some cases of prolonged/slow scanning of the .ids files to look for available free IDs to reuse.

## 5.26.24


### Cypher

- Upgrade Apache Shiro to 2.1.0 to mitigate CVE-2026-23901 and CVE-2026-23903

### Kernel

- Fixes a bug where the last group in an IPv6 address was misinterpreted as a port in the `server.default_advertised_address` setting.
- Fixes an issue where large CSV from cloud storage stores could close the underlying SDK client prematurely

### Security

- In order to block unauthenticated bind behaviour, LDAP authentication will never accept a 0-length password.
- Bump jetty 12.0.25 -> 12.0.33 to resolve CVE-2026-1605
- Bump jackson 2.18.0 -> 2.21.1 to resolve GHSA-72hv-8253-57qq

## 5.26.23

### Security

- Bump parquet-floor 1.51 -> 1.62 to resolve GHSA-72hv-8253-57qq

- Bump jetty 12.0.25 -> 12.0.33 to resolve CVE-2026-1605

## 5.26.22


### Clustering

- Resolved a rare concurrency issue that could cause a database to get stuck during a recreate operation when multiple databases were recreated simultaneously.

    
    Cherry-picks: #35043
    
    Part of CLUSTER-914

### Cypher

- Security hardening of auth controls

    
    cherry-picks: https://github.com/neo-technology/neo4j/pull/35360
- Fix a bug in pipelined runtime where sometimes queries with multiple SelectOrSemiApply operators in the query plan could fail with error messages like: "Cannot invoke "org.neo4j.cypher.internal.runtime.pipelined.state.AbstractArgumentStateMap$StateController.peek()" because "controller" is null".
- Bug fixes and security updates on components of Neo4j
- Including composite namespace in privileges targeting remote alias constituents.

### Security

- Bump jackson 2.18.0 -> 2.21.1 to resolve GHSA-72hv-8253-57qq

## 5.26.21


### Misc

- adds new configuration flag "db.logs.query.obfuscate_errors" which obfuscates errors from the query log

## 5.26.20


### Kernel

- Improves reuse of deleted space for big property values in block format, i.e. some large value records have the potential to be split into multiple smaller if there are lots of unused records in that store.

### Misc

- Allow transaction termination to happen Async so that it does not block external connections
- Bump lz4 to 1.10.1 mitigate CVE-2025-66566

## 5.26.19


### Clustering

- Migrate lz4 to forked at.yawk.lz4
- Fixes a problem where the same transactions might have been pulled multiple times during a store copy. 

    
    Part of DATA-224

### Cypher

- Add eager operator before returning full entities located in a Map, List

    or other type.
- More timely query queue maintenance in parallel runtime, to prevent failed queries from holding on to heap memory for longer than necessary.
- Fix termination of remote transactions as an asynchronous operation so that it does not block external connections.

### Kernel

- Fixes an issue where any single relationship having more than ~10MiB worth of property data may fail the import. Now that limit is ~2GiB.
- Fixes an issue when running e.g. copy or migrate where the source and target database is block format, where relationships with a large amount of properties might lose their properties.

## 5.26.18


### Cypher

- Optimize path value comparisons

### Kernel

- Less agressive pruning of CDC cache


## 5.26.17


### Clustering

- Backup now deletes downloaded store file after packaging into backup artefact.

### Cypher

- CVE-2025-12738 Fix to block users from setting a property to the existing value if they don't have permission
- Enable the use of property index-backed dynamic labels and types when exact-seeking with the `$` (all) operator

### Kernel

- Bump google-cloud-storage 2.43.2 -> 2.60.0  to mitigate CVE-2025-55163
- Avoid potential issues in backup/dump commands when the target location is a cloud object store and the artefact to store is greater than 8g
- Fixes bug in neo4j-admin database dump, where if the flag --overwrite-destination was used, the command could under some circumstances produce a corrupt dump file. This dump file would fail to be loaded by the neo4j-admin database load command with a Zstd error "Unknown frame descriptor".
- Fixes an issue when selecting relationship degrees where the type ID's are not in the correct order.

### Misc

- Patch jersey to 2.46 to resolve CVE-2025-12383
## 5.26.16

### Packaging

- Updated bundled Bloom plugin to latest available version.

## 5.26.15


### Clustering

- Fix but where a secondary may not fully wait for all transactions to have been applied before stopping which could put it in quarantine

### Cypher

- Fix a bug in privilege loading which can prevent cleanup of dropped databases references from the system graph.
- Performance improvements for `SHOW DATABASES` with a large number of databases

### Security

- CVE-2025-11602 Fix init of self-allocated Bolt BitMask

### Misc

- Bump reactor 2023.0.19 -> 2024.0.11

## 5.26.14


### Clustering

- Progress made during catchup will now delay the scheduled timeout.

### Kernel

- Fix possible "Index 2 out of bounds for length 2" errors when using excessively long label, relationship type, or property names
- Updated Azure dependency libraries to resolve `CVE-2025-53864`
    * azure-core 1.53.0 -> 1.57.0
    * azure-core-http-netty 1.16.0 -> 1.16.2
    * azure-storage-blob 12.28.1 -> 12.31.3
    * azure-identity 1.15.2 -> 1.18.0
    * azure-core-management 1.16.0 -> 1.19.2

## 5.26.13


### Cypher

- Fix missing null-pointer check which could lead to a NullPointerException being thrown for variable path patterns when concurrent deletions of nodes occurred.
- Improve cardinality estimation of queries with :A|B label predicates.

### Kernel

- Avoid stack overflow when sorting free IDs for big value store
- Fix a bug where, in very rare cases, a uniqueness constraint would mistakenly allow duplicate properties during population of the constraint backing index.

### Misc

- Update netty to `4.1.126.Final` to resolve `CVE-2025-58057`

## 5.26.12


### Cypher

- Fix a bug in pipelined runtime dynamic scheduling that could cause certain queries with multiple SelectOrSemiApply operators in the query plan to sometimes fail with error messages like: "Cannot put key 1234 before first key 1235".
- fix a bug where relationship indexes were not returned in the `indexes` column of `SHOW TRANSACTIONS`
- Improve cardinality estimation of queries with `:A|B` label predicates.

### Misc

- Update netty to 4.1.124.Final to resolve CVE‑2025‑55163

## 5.26.11


### Cypher

- Fixed bug of large long values overflowing.

### Misc

- Update netty to 4.1.124.Final to resolve CVE‑2025‑55163
- Bump commons-lang3 from 3.17.0 to 3.18.0

## 5.26.10


### Kernel

- Safe conversion to nanoseconds in TransactionMonitor

### Cypher

- Fix a bug where creating linked users with a parameter for username will fail to create the second and subsequent users with a constraint violation.

## 5.26.9


### Cypher

- remove invalid deprecation for graph references in USE clause
- Fixed a bug when comparing a node degree expression to a property access.

## 5.26.8


### Kernel

- Fixes an issue where parallel recovery would be less parallel than optimally possible.
- Although Neo4j does not include the parquet-avro module some scanners are reporting CVE-2025-30065, so upgraded the parquet dependency to 1.51
- Fixes a bug in the GBP-Tree that could cause a GSPP write error on applying an update to the index, which in turn could cause a database panic by not being able to apply a transaction that had been written to the transaction log. It was a rare case affecting only indexes with values larger than about 4000 bytes, where some values also have to have to have the first ~4000 bytes equivalent to other values. Not only that, but it also depends on the structure of the GBP-Tree at the moment of the update to the index.

    Existing indexes might have values of this composition already and could possibly still run into the GSPP write error even on a version with the fix. It is unlikely, but if it should happen an index rebuild will solve it. Newly created indexes from this version should not have any problems.

### Cypher

- This fixes an issue where a hint could not be fulfilled when it was on an OPTIONAL MATCH that was used together with a DISTINCT.
- Fix a bug in planning, Optional operator could sometimes reference an unavailable Variable.

### Drivers

- Fixed an issue in which connections may get stuck when no more threads are available caused by the previous scheduler implementation not accounting for a direct inline change from SCHEDULED to CLOSED.

## 5.26.7


### Kernel

- Fixes a bug in the GBP-Tree that could cause a `GSPP write error` on applying an update to the index, which in turn could cause a database panic by not being able to apply a transaction that had been written to the transaction log. It was a rare case affecting only indexes with values larger than about 4000 bytes, where some values also have to have to have the first ~4000 bytes equivalent to other values. Not only that, but it also depends on the structure of the GBP-Tree at the moment of the update to the index.

    Existing indexes might have values of this composition already and could possibly still run into the `GSPP write error` even on a version with the fix. It is unlikely, but if it should happen an index rebuild will solve it. Newly created indexes from this version should not have any problems.

### Cypher

- Fix a bug in slotted/pipelined/parallel runtimes, where OPTIONAL within a CALL subquery could sometimes erroneously overwrite variables returned from a preceding subquery with NULL, if those variables were not explicitly imported into the CALL subquery.
- Fix a bug in pipelined runtime, where in certain scenarios cached properties in an OPTIONAL MATCH were not properly cleared between rows, which could lead to incorrect results.

## 5.26.6


### Kernel

- Update AWS S3 dependencies

### Cypher

- Fix a bug in pipelined runtime, where in certain scenarios cached properties in an OPTIONAL MATCH were not properly cleared between rows, which could lead to incorrect results.
- Fix a bug that could cause incorrect `Mixing label expression symbols ('|', '&', '!', and '%') with colon (':') between labels is not allowed...` errors.
- Don't throw a transient when returning `startNode` and `endNode` on a deleted relationship.
- Fixed a bug where EXPLAIN would sometimes report slightly modified return columns if these variables were reused in the query.

### Clustering

- The metrics `*.database.*.cluster.raft.last_leader_message` / `*.database.*.cluster.core.last_leader_message` will report the value `-1` until the first message from a leader arrives or the member becomes leader.

## 5.26.5


### Kernel

- Fix a bug with relationship traversal cursor pooling that could cause an ExpandInto operator to generate an incorrect relationship match in certain rare queries when executing on a block format database (if the start node of the ExpandInto was created in the same transaction, and it was preceded by another expand operator fused with a limit operator in pipelined runtime).
- Fixed a memory leak when starting and stopping databases with unified caches enabled.

### Cypher

- Remove AggregationSkippedNull warning

### Clustering

- Fix the bug in backup chains that prevented the latest one from being picked up. This caused issues in admin tools like database check

## 5.26.4


### Kernel

- Fixed a memory leak when starting and stopping databases with unified caches enabled.
- Fixes a very rare issue with reusing an internal relationship cursor, resulting in a `NullPointerException`.
- Fixes a problem where the experimental feature `--parallel-recovery` for backup and aggregate could fail on trying to apply schema changes out of order with index updates.
- Add config options for custom Azure blob storage and host authority endpoints. These add support to non-public and/or private cloud Azure deployments.
- Fix issue when index population could skip updates from concurrently transactions when multiple indexes of the different types are populated on the same schema

### Cypher

- Fix issue where ...DELETE n RETURN n could fail in some scenarios.
- Fix issue where we returned `true` instead of the actual property value for some specific WHERE clauses. See [GH issue #13582](https://github.com/neo4j/neo4j/issues/13582).
- Add an internal setting that can be enabled to alleviate problems with overestimation of heap usage in certain queries, by preventing duplicate references to large objects from being counted multiple times.
- Fix a bug with Dynamic Relationship Types where the first type would be inadvertently cached and reused for all rows
- Fix Cypher Shell code completion error handling

### Browser

- Adding support for the calendar versioning
- Adding GQL compliant errors and notifications to Browser

### Misc

- Netty bump to 4.1.118.Final. Fixes CVE-2025-24970.

## 5.26.3


### Cypher

- Fix Cypher Shell code completion error handling

## 5.26.2


### Kernel

- Fixes an issue where dense relationships could be indexed twice. However, this wouldn't produce any functionally error, but could be observable when running consistency check for a database having any Lucene indexes for relationships.
- Report errors to CDC subscribers when scanners encounter unexpected IO problems
- Fix warning message around usage of Java Compressed Ordinary Object Pointers and heaps in the range of 32-48G
- [CVE-2024-47535] Bump netty from 4.1.114.Final to 4.1.115.Final

### Cypher

- Fixes a bug where in certain cases where the collect function wasn't preserving the order defined in the previous query clause in the parallel runtime.

### Clustering

- Prevent an issue where dropped servers on an old version of 5.x would cause errors when the rest of the cluster was on a later version.

### Misc

- Fix java.lang.NoSuchFieldError: v0_tokenManager for some queries when returning full nodes or relationships.

## 5.26.0


### Kernel

- Fixes an issue removing the last property from a dense relationship, if that property was indexed. Recovery, or clustered apply of that operation would fail.
- Fix an issue in metrics rotation when compressed versions of the metrics exist from a previous version
- Fix an issue where CSV metrics could include a trailing comma indicating an extra empty-cell
- Always create index with default index provider. Index providers don't control the behaviour of an index anymore (since 5.0), and the latest one is always the correct one to use.
- Deprecate leftover settings for off heap transaction state allocator
- Added the option `--multiline-fields-format` to neo4j-admin import command. The (default) value for this option is `v1` and uses the existing multiline fields processing. The new `v2` option allows individual files to be selected for multiline processing (wildcards are allowed) and processed in a much more performant manner, with the restriction that text fields must now be quoted.
- Adds additional types to org.neo4j.graphdb.schema.ConstraintType in the Core API
- `neo4j-admin server report` will put database specific information inside a `database` directory. This was done to avoid mixing database specific information with DBMS level information if there is a database name conflicting with a category name used by the report command.
- `neo4j-admin import` added support for [Parquet for files residing locally or in cloud buckets](https://neo4j.com/docs/operations-manual/current/tools/neo4j-admin/neo4j-admin-import/#_options)

### Cypher

- Adds support for creating, updating, and matching on dynamic labels in Cypher.
- Bug fix for https://github.com/neo4j/neo4j/issues/13550
- Include GQLSTATUS when showing notifications in Cypher Shell. If the Bolt version is older than 5.6, GQLSTATUS will be omitted.
- Add support for `USE graph.byElementId(<elementId>)` on a standard database. It must be:

    - The first clause in the query (or the first clause of the sub-queries in a top-level `UNION`)
    - Can not be mixed with other USE clauses (if they are not **exactly** the same)

    E.g. The following queries are allowed:

    ```
    // First clause in the query
    USE graph.byElementId($elementId) MATCH (n) RETURN n

    // First clause in top-level union. Note: the USE clauses are exactly the same.
    USE graph.byElementId($elementId) MATCH (n) RETURN n  
    UNION
    USE graph.byElementId($elementId) MATCH (n) RETURN n
    ```

    And the following queries are not allowed:

    ```
    // First clause in top-level union. Note: the USE clauses are not the same, as the graph.byElementId() take different elementIds.
    USE graph.byElementId($elementId1) MATCH (n) RETURN n  
    UNION
    USE graph.byElementId($elementId2) MATCH (n) RETURN n

    // Mixing of direct graph reference and function graph reference is not allowed.
    USE db1 MATCH (n) RETURN n  
    UNION
    USE graph.byElementId($elementId) MATCH (n) RETURN n

    // This one will be allowed if the $elementId belongs to the session database
    UNWIND [0] AS x CALL { USE graph.byElementId($elementId) RETURN 1 AS one } RETURN one
    ```
- Fixed a bug where returning a node from a query would result in `key not found: VariableSlotKey` error.
- Fix an instance of `Type mismatch: expected a map but was null` that could happen for queries using multiple index seeks.
- Property-based access control does now support temporal and point values.
- Add a warning when an insecure protocol is used with LOAD CSV

### Clustering

- `SeedProvider` is now deprecated, future implementations should use `DatabaseSeedProvider`.
- `S3SeedProvider` is now deprecated and `CloudSeedProvider` is added to the default values for `dbms.databases.seed_from_uri_providers`.

### Security

- Introduces immutable roles, which are roles which cannot be dropped, created or renamed. Immutable roles can only be made up of immutable privileges.

### Browser

- Add analytics events for browser preview
- Adding advertisement tile for the new browser ui

### Misc

- The Notification API has been deprecated. It is replaced by the GqlStatusObject API. In conjunction with this, the method getNotifications() of the Result API and the NotificationCategory class have also been deprecated. These have been replaced by the getGqlStatusObjects() method of the Result API and the NotificationClassification class, respectively. These changes will only affect users of the Neo4j core Java API.
- Introduce Bolt 5.7 with GQL Compliant Errors
- [CVE-2024-47535] Bump netty from 4.1.114.Final to 4.1.115.Final
