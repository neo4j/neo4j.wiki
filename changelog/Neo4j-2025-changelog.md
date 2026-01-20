
## 2026.01.0


### Cypher

- `--debug` as an alias for `--log` in Cypher Shell.
- Fixed stack overflows when traversing long lists constructed by append/prepend
- Add OIDC credential forwarding as an authentication method to remote database aliases. The column `credentials` is added to `SHOW ALIAS`, which shows what type of credentials are used for remote aliases.
- plain text query log now escapes potentially dangerous unicode characters to avoid log injection
- Fixed a bug where `SHORTEST 1` would return a path shorter than the lower bound of the variable-length pattern.
- Introduce a maximum query size limit for a query to be considered for query caching. This limited is used to avoid huge generated query text strings from occupying too much memory in the query cache. Such query strings often contain inlined data, and are unlikely to be reusable before auto-parameterization of literals is applied. The default size limit is 128 KiB of query text. An exception can be made for a specific query regardless of its size, by prefixing it with either `CYPHER cache=force` to always cache it, or `CYPHER cache=skip` to never cache it (and skip the query cache lookup). Remember that best practice is still to avoid passing data in the query text string and use parameters instead.

### Kernel

- Improves reuse of deleted space for big property values in block format, i.e. some large value records have the potential to be split into multiple smaller if there are lots of unused records in that store.
- Fixes a bug when deleting a relationship property that was added or changed in the same transaction, which in some cases could cause a NullPointerException and failing the transaction.
- Indicate exact path matching can be used in imports by using `--path-pattern-style=none`

    
    Whilst looking at a problem importer team were seeing, I noticed that the files-to-import calculation was VERY slow. They had fully listed out the 6200+ files to include (i.e. no regex) but the importer has a guess that what you mean is to use a regex for a nodes/relationship group. It does this by finding the parent of the file provided and then checking against the provided path suffix as a regex via a listFiles call. For COSI paths, it was doing this a lot (over a 1000x for a single group where the listing is exactly the same each time) and this is very expensive - for both API call costs and perf.
- Introduce transaction deadlock metric
- Adds glob-pattern support for selecting `--nodes` and `--relationships` for import command. Which pattern matching style to use is decided using e.g. `--path-pattern-style=glob`. The default is still `regex`.

## 2025.12.0


### Clustering

- Fixes a problem where the same transactions might have been pulled multiple times during a store copy. 

    
    
    Part of DATA-224

### Cypher

- Fix an issue where we could underestimate the heap usage of DISTINCT in Cypher queries. For queries with very large DISTINCT sets this could lead to a JVM OutOfMemoryError instead of the normal recoverable "The memory pool limit was exceeded" error.
- Add `--transaction-timeout <duration>` argument to Cypher Shell.
- Optimize path value comparisons
- Add eager operator before returning full entities located in a Map, List or other type.
- More timely query queue maintenance in parallel runtime, to prevent failed queries from holding on to heap memory for longer than necessary.
- Fixed a bug where using a subquery expression in `allReduce()` initializer would fail with error like `Did not find  UNNAMED9 in the slot configuration`.

### Kernel

- Changes default value of `--bad-tolerance` for neo4j-admin import command to `-1`, i.e. meaning unlimited.
- Fixes an issue where any single relationship having more than ~10MiB worth of property data may fail the import. Now that limit is ~2GiB.
- Fixes an issue when running e.g. copy or migrate where the source and target database is block format, where relationships with a large amount of properties might lose their properties.

### Misc

- Bump lz4 to 1.10.1 mitigate CVE-2025-66566
- Patch jersey to 2.46 to resolve CVE-2025-12383

## 2025.11.0


### Clustering

- Releasing `--skip-recovery` and `--parallel-download` as additional options in backup.
- Backup now deletes downloaded store file after packaging into backup artefact.
- allow filtering of users along with the `--include-metadata` option of the backup command

### Cypher

- Enable the use of property index-backed dynamic labels and types when exact-seeking. Note: index-backed support for `$any` is not yet implemented due to constraints on deduplication of results.
- Adds new collection based functions: coll.distinct, coll.flatten, coll.indexOf, coll.insert, coll.max, coll.min, coll.remove, coll.sort.
- Add new operator MergeUniqueNode speeding up some merge queries when there are uniqueness constraints.
- Every property change will now result in a change for the database and in the transaction log, even setting the value to the existing one, resolves CVE-2025-12738
- Replaces error 42N68 with correct 42I58 error code.
- Fixes bug where `IF NOT EXISTS` for fulltext indexes would mistakenly also match on other indexes on the same schema and not just fulltext indexes:

    ```
    CREATE TEXT INDEX foo FOR (n:Label) ON (n.prop);
    CREATE FULLTEXT INDEX bar IF NOT EXISTS FOR (n:Label) ON EACH [n.prop]; <- No index got created :(
    ```
    Fixes github issue: https://github.com/neo4j/neo4j/issues/13712
- Add new operator MergeInto speeding up queries like `MATCH (a), (b) MERGE (a)-[r:R]->(b)`
- Performance improvements for `SHOW DATABASES` with a large number of databases

### Kernel

- Fix backup/dump commands when the target location is a cloud object store and the artefact to store is greater than 8g
- Fixes bug in `neo4j-admin database dump`, where if the flag `--overwrite-destination` was used, the command could under some circumstances produce a corrupt dump file. This dump file would fail to be loaded by the `neo4j-admin database load` command with a Zstd error "Unknown frame descriptor".
- Fix possible "Index 2 out of bounds for length 2" errors when using excessively long label, relationship type, or property names
- Fix to not allow migration of a database from block-format to record-standard-format

### Security

- CVE-2025-11602 Fix init of self-allocated Bolt BitMask

### Misc

- Patch jersey to 2.46 to resolve CVE-2025-12383

## 2025.10.1


### Security

- CVE-2025-11602 Fix init of self-allocated Bolt BitMask


## 2025.10.0


### Cypher

- Introduced VECTOR as a new type supported by Cypher, Block store format, and v6 drivers.
- Allow using `null` as default procedure parameter value for all non-primitive types.
- Append the position and relevant query line with caret to the status description of the last GqlStatusObject cause of errors in the query log and Cypher Shell. This information is part of the legacy error message and has been requested to be part of the new error system as well.
- Fixes a bug where the values in the options maps of CREATE INDEX and CONSTRAINTS, CREATE DATABASE, ALTER DATABASE commands could become transposed
- Extended temporal values constructors with additional pattern field. The user-defined pattern defines the structure of the incoming temporal string representation and parses accordingly.
- Allow using the `allReduce` step variable in predicate expression.

### Kernel

- Fixes a rare issue where malformed tokens (empty string or containing null bytes) could bypass validation and cause database panic.
- Avoid stack overflow when sorting free IDs for big value store
- * Introduce a deny list setting `server.metrics.deny_filter` which overrides metrics requested in `server.metrics.filter`

### Misc

- Fix issue when querying a `fulltext-1.0` index with transaction state relevant to the index, would try and use the incorrect version of Lucene and failing the transaction.
- Insecure CBC ciphers are removed from defaults in all TLS configurations

## 2025.09.0


### Clustering

- Added `--remote-address-resolution` to the `neo4j-admin database backup` command. When used allows the DBMS to determine which servers are valid targets take a backup from for a given database.

### Cypher

- Fix for a memory issue that could lead to OutOfMemoryError in physical planning.
- Increased the cost of `SubtractionNodeByLabelsScan`. Planner should prefer `NodeIndexScan` over it more often.
- Added `format()` function. The `format()` function returns a string representation of a temporal value according to a user-defined pattern.
- Fix bug that sometimes lead to the wrong result for queries with `p=shortestPath()` combined with `all(n IN nodes(p) WHERE...)'
- Fix a bug in pipelined runtime dynamic scheduling that could cause certain queries with multiple `SelectOrSemiApply` operators in the query plan to sometimes fail with error messages like: "Cannot put key 1234 before first key 1235".
- The GQL error code on an invalid allReduce invocation is now 42I51
- fix a bug where relationship indexes were not returned in the `indexes` column of `SHOW TRANSACTIONS`
- Production-ready Unix Domain Socket connector
- Improve cardinality estimation of queries with `:A|B` label predicates.
- Fixed issue with path variables being unexpectedly referenced in QPPs.

### Kernel

- Fixes an issue with block format importer where a very long `:ID` string could fail the import due internal buffer overflow

### Misc

- Update netty to 4.2.4.Final to resolve CVE‑2025‑55163

## 2025.08.0


### Cypher

- Enable dynamic labels by default
- Added `allReduce()` function. The `allReduce()` function is a boolean expression designed to optimize path expansion in graph database queries. It enables the stepwise evaluation of a value accumulated over a path, allowing for early pruning of paths that do not satisfy a given predicate. This function is equivalent to combining the functionality of `all()` and `reduce()`.
- Fixed bug of large long values overflowing.
- Implemented correct behavior for aggregations, updating queries and `DISTINCT` in the context of `UNION`, `USE` and when wrapped in braces when preceded by `NEXT`. The previously unsupported cases no longer throws an error.
- Fix an issue where for point index created with a restricted region, sometimes points that fall just outside this region are not returned in distance-based queries. Note that in some scenarios you might need to rebuild the point index in order for the fix to have effect.
- Allow the alter composite database privilege to be specified per database and not just at dbms level. e.g.

    
    `GRANT ALTER COMPOSITE DATABASE ON DATABASE foo TO role`
- Fix a bug where creating linked users with a parameter for username will fail to create the second and subsequent users with a constraint violation.

### Kernel

- Ensure range index is consistent with no index when doing equality comparisons over points, durations and arrays variants of the two.

### Misc

- Update netty to 4.2.4.Final to resolve CVE‑2025‑55163

## 2025.07.0


### Clustering

- Add raft processing delay metric which is of type Timer

### Cypher

- Allow alter database privileges (including sub-privileges) to be specified per database and not just at dbms level. e.g.

    
    `GRANT ALTER DATABASE ON DATABASE foo TO role`
    `DENY SET DATABASE DEFAULT LANGUAGE ON DATABASE foo, bar TO role`
    `REVOKE SET DATABASE ACCESS ON DATABASE * FROM role`
- Dynamic labels (for nodes) and dynamic types (for relationships) can now be used in label/type expressions e.g. `WHERE n:$($label)`
- Fixes a bug that caused parallel runtime to return incorrect results for queries containing desugared map projections, e.g., 

    MATCH (n) RETURN n {.*} AS map

### Kernel

- Removed restrictions on models in VertexAI and Bedrock with the GenAI plugin. This allows current models to be used. The default model used by the plugin for VertexAI has been retired; therefore, the user must explicitly note a model in the configuration map. Some of these models have additional optional parameters, which have been accommodated.
- Allow multiple `:START_ID`/`:END_ID` columns in `neo4j-admin database import` with CSV.

    If there are multiple `:ID` columns for a group, it is now allowed to use a matching number of `:START_ID`/`:END_ID` columns to refer to those IDs.
    Also fixes a bug with false duplicates with multiple `:ID` columns. E.g. "AB,CD" and "A,BCD" were treated as duplicates, which has been fixed.
- Throughput based checkpoint limiter
## 2025.06.1


### Clustering

- Fixed sporadic checkpoint mutex deadlock introduced in 2025.06.0.

## 2025.06.0


### Clustering

- Fixed sporadic checkpoint and backup errors introduced in 2025.05.
- Added boolean recovered column in inspect backup command

### Cypher

- Allow any IntegralType for parameters when setting topology. Previously only Int was allowed.
- Introduce query language versioning. The query language can be managed per database. You can specify a query language on database creation and when altering a database. The setting `db.query.default_language` controls the default language used for new databases that do not specify an explicit version as part of creation. Individual queries can override the default language with the `CYPHER <version>` prefix.

    
    As part of this change, version 25 of Cypher is now available including the following changes compared to Cypher 5:
    
    - Add support for walk semantics (relationships can be repeated) with the new `REPEATABLE ELEMENTS` match mode. Trail semantics (relationships are not repeated) is still the default match mode, and can now also be explicitly specified with `MATCH DIFFERENT RELATIONSHIPS`.
    - Add new syntax from GQL for enclosing certain queries in curly braces (either top-level queries or argument queries to a composite query such as `UNION` or `UNION ALL`).
    - Introduction of `WHEN`/`ELSE` branches which enable the composition of conditional queries, similar to the `IF` statement in other programming languages.
    - Introduction of the `FILTER` clause which allows mid-query filtering with a dedicated standalone clause. This is a GQL conformant clause.
    - Introduction of the `LET` clause which allows mid-query projection of additional variables with a dedicated standalone clause. This is a GQL conformant clause.
    - Introduction of a new `NEXT` keyword used for the linear composition of queries. This is a GQL conformant keyword.
    - Introduction of 4 new hyperbolic trigonometric functions: `coth()`, `cosh()`, `sinh()` and `tanh()`.
    - The `SHOW TRANSACTION` columns `startTime` and `currentQueryStartTime` change type to `ZONED DATETIME` (from `STRING`). If not available, set the default to null for the following columns: : `clientAddress`, `outerTransactionId`, `currentQuery`, `currentQueryId`, `parameters`, `planner`, `runtime`, `indexes`, `currentQueryStartTime`, `currentQueryElapsedTime`, `currentQueryCpuTime`, `currentQueryIdleTime`, and `currentQueryStatus`.
    - Allow optional keyword `PROPERTY` to the uniqueness constraint filtering for `SHOW CONSTRAINTS`, `SHOW [NODE|REL[ATIONSHIP]] [PROPERTY] UNIQUE[NESS] CONSTRAINTS`. This also updates the returned constraint types for the uniqueness constraints to include the property keyword, `NODE_PROPERTY_UNIQUENESS` and `RELATIONSHIP_PROPERTY_UNIQUENESS`.
    - The `seedCredentials` option to `CREATE DATABASE` has been removed. Credentials for seeding from cloud buckets are now loaded via the cloud providers built-in mechanisms.
    - The `existingData` option to `CREATE DATABASE` is deprecated and has been made optional.
    - An error is now thrown when trying to revoke a privilege that does not exist.
    - Added the option `seedSourceDatabase` to `CREATE DATABASE`, used to filter the backup artifacts that need to be restored.
    - Administration commands using `WAIT` will return the cluster state as notifications instead of as a result.
    - Deprecate the `CREATE DATABASE` option `existingDataSeedInstance`. It is replaced by the new option `existingDataSeedServer`.
    - The `indexProvider` option has been removed from the create index and constraint commands.
    - The column `propertyTypes` returned by the procedures `db.schema.nodeTypeProperties()` and `db.schema.relTypeProperties()` previously returned a list of strings representing the potential Java types for a given property. It now returns a list of strings representing the possible Cypher types the given property has.
    - Nodes and relationship are no longer allowed on the right hand side of a `SET` clause updating properties.
    - String graph references: graph references in graph function arguments containing additional dots apart from the dot separating the composite database and the alias making up a constituent require no quotes of the name part containing dots in Cypher 25, e.g.: `USE graph.byName("composite.with.dot.constituent")`.
    - Ambiguous graph references: Quoting rules for graph references (database names, alias names, composite constituent names) previously allowed to distinguish ambiguous names, for example having a composite constituent `compdb`.`constituent` together with a local alias with the name `compdb.constituent`. Attempting to create these conflicting graph references now results in a 'Graph reference already exists' exception.
    - Graph reference resolution: In Cypher 25 graph reference resolution has been unified across admin cypher literals, admin cypher parameters, procedures and functions. It is no longer allowed to specify composite and constituent as separate parts (`compdb`.`constituent`). Instead, the entire graph reference should be specified as a single symbolic name (`compdb.constituent`). Whether 'compdb' should be interpreted as a composite or as part of a local alias name is inferred by the existence of a composite with that name.
    - `WITH` is no longer required as a separator between write and read clauses.
    - `UNION [ALL]` with different ordering of return items is no longer deprecated.
    - The keyword `ALL` can now be added after a `RETURN` and `WITH` as the explicit form of the clause without duplicate removal.
    - The `replace()` function has been extended with an optional `limit` argument.
    - Parameters can now be used in `SHORTEST` and `ANY` path patterns
    - In accordance with GQL, parameters can now begin with extended identifier characters.
    - Subquery expressions no longer use imported variables as grouping variables in aggregations.
    - The character `\u0085` (next line) is considered whitespace and not allowed in identifiers.
    - Disallow use of previously deprecated characters in identifiers, see documentation for the full list.
- Fixed a bug when comparing a node degree expression to a property access.
- Cypher Shell change the default value of `--error-format` to `gql`.
- This fixes an issue where a hint could not be fulfilled when it was on an OPTIONAL MATCH that was used together with a DISTINCT.
- fix bug supporting local constituents as a home database

### Kernel

- Fixes a bug in the GBP-Tree that could cause a `GSPP write error` on applying an update to the index, which in turn could cause a database panic by not being able to apply a transaction that had been written to the transaction log. It was a rare case affecting only indexes with values larger than about 4000 bytes, where some values also have to have to have the first ~4000 bytes equivalent to other values. Not only that, but it also depends on the structure of the GBP-Tree at the moment of the update to the index.

    Existing indexes might have values of this composition already and could possibly still run into the `GSPP write error` even on a version with the fix. It is unlikely, but if it should happen an index rebuild will solve it. Newly created indexes from this version should not have any problems.
- Fixes an issue dropping a constraint while another constraint or index was created. The end result would be a failure for the transaction dropping the constraint; a retry of that transaction would likely succeed.
- Fixes an issue where parallel recovery would be less parallel than optimally possible.

## 2025.05.1


### Misc

- Improves the speed of terminating transactions.

## 2025.05.0


### Kernel

- Update dbms.components procedure to include also supported cypher versions
- Move intended debug logging for block format out of the user log (neo4j.log) and into intended location (debug.log)
- Expose metric about number of virtual threaded tasks from threaded metrics

### Cypher

- Fix a bug in pipelined runtime, where in certain scenarios cached properties in an OPTIONAL MATCH were not properly cleared between rows, which could lead to incorrect results.
- Property-based access control for relationships.

### Clustering

- Introduce the setting `server.backup.advertised_address`.

## 2025.04.0


### Kernel

- Addition of `db.cdc.translateId` to allow renamed databases to migrate existing CDC change identifiers to the new database

    
    Also changes the DB validation to be based off name rather than UUID - but as this is opaque to the user (they are inside the change identifier) this isn't mentioned in the change log
- dbms.components() procedure will now return accurate calendar version for the "Neo4j Kernel" component. 

    
    - The `internal.neo4j.custom.version` system property will still override procedure output.
    - There is an internal configuration `internal.dbms.custom_kernel_version` which can be used to the same effect.
    - The system property takes priority over the internal config.
    
    Replaces: https://github.com/neo-technology/neo4j/pull/30267
- * Change output of `neo4j-admin server license`, when a license expired, to also inform how many days ago

      the license expired.
    * On startup, add log messages to `neo4j.log` that inform about the license status when evaluating a license.
- Update CDC to correctly handle recreation of clustered databases
- Make DatabaseManagementService AutoCloseable
- Adds `--temp-path` to `neo4j-admin import` for specifying a directory in which temporary files during import will be stored.
- Adds `--max-off-heap-memory` option to `neo4j-admin database migrate` command, so that it's consistent with other commands like `import` and `copy` and allows for better control of the amount of memory the process is allowed to allocate. The `--pagecache` option is still supoorted, but considered deprecated.
- Adds `transaction.last_committed_tx_id` metric for tracking lowest available transaction ID present in the transaction logs.

### Cypher

- Fix a bug that could cause incorrect `Mixing label expression symbols ('|', '&', '!', and '%') with colon (':') between labels is not allowed...` errors.
- Don't throw a transient when returning `startNode` and `endNode` on a deleted relationship.
- Fixed a bug where EXPLAIN would sometimes report slightly modified return columns if these variables were reused in the query.
- Remove AggregationSkippedNull warning
- Database alias can now be used as default database.
- Fix issue in Legacy runtime where relationships created in a `FOREACH` block would all be created with a rightward direction ie `FOREACH (... | CREATE (a)<-[:R]-(b))` would create `(a)-[:R]->(b)` relationship

### Clustering

- Added option `--prefer-diff-as-parent` to the `neo4j-admin database backup` command.
- Fix the bug in backup chains that prevented the latest one from being picked up. This caused issues in admin tools like `database check`
- We deprecate the `dbms.cluster.recreateDatabase()` procedure in favour of `dbms.recreateDatabase()`.

### Misc

- Introduce `--error-format` argument to Cypher Shell to control how errors are displayed.

## 2025.03.0


### Kernel

- Fix a bug with relationship traversal cursor pooling that could cause an ExpandInto operator to generate an incorrect relationship match in certain rare queries when executing on a block format database (if the start node of the ExpandInto was created in the same transaction, and it was preceded by another expand operator fused with a limit operator in pipelined runtime).
- Update `server.metrics.filter` default value to include the 'Database data count metrics' (`*neo4j.count*`) that have replaced the deprecated `*ids_in_use*` metrics.
- Fixed a memory leak when starting and stopping databases with unified caches enabled.
- Ensure global extensions start earlier to prevent incorrect CDC initialization.
- Add database name and uuid to json log messages
- Add config options for custom Azure blob storage and host authority endpoints. These add support to non-public and/or private cloud Azure deployments.
- Added the config options `dbms.integrations.cloud_storage.s3.target_throughput_gbps` and `dbms.integrations.cloud_storage.gs.project_id`
- Fixes a problem where the experimental feature `--parallel-recovery` for backup and aggregate could fail on trying to apply schema changes out of order with index updates.

### Cypher

- Fix `X1 page does not exist for node -1` errors appearing after node deletion.
- Don't fail with `Neo.TransientError.Transaction.Outdated` for  MERGE clauses with `dbms.cypher.lenient_create_relationship` is set to `true`. See [GH issue #13593](https://github.com/neo4j/neo4j/issues/13593).
- Fix issue where `...DELETE n RETURN n` could fail in some scenarios.
- Fix issue where we returned `true` instead of the actual property value for some specific WHERE clauses. See [GH issue #13582](https://github.com/neo4j/neo4j/issues/13582).
- Fix issue where serialization of an empty list inside another list would cause an index out of bounds exception.
- Fix a bug with Dynamic Relationship Types where the first type would be inadvertently cached and reused for all rows

### Clustering

- Return non zero exit code when aggregate backup command fails.

### Security

- TLS / SSL configuration can now be updated at run-time.  This feature allows for TLS certificate rotation without the need for a database system restart.  A new setting, dbms.security.tls_reload_enabled, must be set to true to enable this capability.

## 2025.02.0


### Kernel

- Fix issue when index population could skip updates from concurrently transactions when multiple indexes of the different types are populated on the same schema
- Improve warnings when using cloud storage paths in admin commands that require directories and the provided paths do not have a terminal '/'
- Update the import admin tool to use the new --schema option that allows Cypher schema commands to be provided to create indexes/constraints during the incremental import process using the --stage=all mode.

    
    NOTE: using the schema option for incremental via --stage=prepare or --stage=build is not supported

### Cypher

- Reduces the memory consumption of eagerness analysis in Cypher in the presence of unions.
- The status description for notifications about unrecognized labels (01N50), relationship types (01N51) and properties (01N52) now contains the name of the relevant database.
- Fix `java.lang.NoSuchFieldError: v0_tokenManager` for some queries when returning full nodes or relationships.
- Split NotSystemDatabaseException into NotSystemDatabaseException and DisallowedOnSystemException, where the first is thrown when system-only queries are run towards another database and the latter is thrown when non-system queries are run towards the system database.

### Clustering

- Fixes an issue where secondaries attempted to apply a transaction twice. This could happen if transactions were large and/or the transaction pull frequency was high.
- Add dbms.cluster.raft.async_acquisition_of_raft_sender_channels_enabled. This was before internal.dbms.cluster.raft.async_acquisition_of_raft_sender_channels which has been removed
- deprecation of `<prefix>.cluster.raft.tx_retries`
- The metric `*.database.*.cluster.raft.last_leader_message` will report the value `-1` until the first message from a leader arrives or the member becomes leader.

## 2025.01.0


### Kernel

- Change debug.log to JSON format by default
- Changes `server.logs.config` and `server.logs.user.config` settings to depend on the provided path for the `conf` directory instead of having the `conf` directory encoded in the default values. This fixes a bug where these settings would not respect any none-default configuration directory location.
- Update the concurrency of S3 downloads to factor in the number of cores available on the machine
- The admin commands will now write exception information to a neo4j-admin-exception-trace-DATETIME.log file in the logs folder even if verbose is not enabled. The path to the file is included in the console output.
- Fixes an issue where dense relationships could be indexed twice. However, this wouldn't produce any functionally error, but could be observable when running consistency check for a database having any Lucene indexes for relationships.
- All enterprise database are now recreated when restarted after being stopped by the dbms.
- Fix warning message around usage of Java Compressed Ordinary Object Pointers and heaps in the range of 32-48G
- Update metrics exporter library
- Change config charset from ISO_8859_1 to UTF-8
- Remove deprecated setting "db.logs.query.annotation_data_as_json_enabled". All annotation data is now formatted as JSON by default.
- New default values. "db.tx_log.rotation.retention_policy=2 days 2G" and "server.metrics.csv.rotation.compression=zip"
- Moved log file created by the import admin command to be in a separate file (neo4j-admin-import-DATETIME.log in log folder) rather than using the server debug.log, which can clash with server logging.
- Fixes an issue removing the last property from a dense relationship, if that property was indexed. Recovery, or clustered apply of that operation would fail.
- Fixed an issue with DDL, which is not transaction safe
- Added two new metrics `neo4j.dbms.vm.cpu_load.system` and `neo4j.dbms.vm.cpu_load.process` exposing equivalent JVM metrics for CPU usage.
- Update `neo4j-admin server report` command to filter metrics by database when `--database` option is used.
- Updating the importer's schema command parsing so that variables only apply to each schema command
- Renaming Neo4j entry points from CommunityEntryPoint/EnterpriseEntryPoint to Neo4jCommunity/Neo4jEnterprise
- Always create index with default index provider. Index providers don't control the behaviour of an index anymore (since 5.0), and the latest one is always the correct one to use.
- Remove off heap transaction state

### Cypher

- Cypher planner: remove the eagerness analysis logic based on intermediate representation as it was replace by the newer one based on logical plans.

    The undocumented setting `cypher_eager_analysis_implementation` is deleted.
    The cypher query option `CYPHER eagerAnalyzer=[ir | lp]` now raises a deprecation warning. It is a no-op. The planner will only ever use the logical plan based implementation regardless of the option provided.
- Fixes a bug where in certain cases  where the collect function wasn't preserving the order defined in the previous query clause in the parallel runtime.
- GQLSTATUS 42NA7 is now used as a cause of GQLSTATUS 42002, instead of being used as a top-level error.
- Allow parameters in `SHORTEST k`, `SHORTEST k GROUPS` and `ANY k` path selectors.
- When creating a database via seed from URI it can now be restored up to a transaction id or transaction date.
- Include query language version in query log.
- We have relaxed the naming rules for databases slightly so they may now start with a digit.

### Clustering

- Deprecate `neo4j-admin database aggregate-backup` in favor of `neo4j-admin backup aggregate`.
- Enable hostname verification by default.
- Decrease the time it takes to deallocate servers that are hosting many databases by allowing leaders to make themself non-voters in the membership set.
- Introduction of `dbms.quarantineDatabase` procedure for lifting database quarantine throughout the DBMS.
- Remove option to set GZIP as compression algorithm for cluster ports

### Security

- Introduces immutable roles, which are roles which cannot be dropped, created or renamed. Immutable roles can only be made up of immutable privileges.

### Browser

- Adding support for the calendar versioning
- Adding GQL compliant errors and notifications to Browser

### Misc

- Upgrade to Jetty 12
- Introduce Bolt 5.8
