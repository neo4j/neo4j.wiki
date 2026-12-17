
## 2026.12.0


### Clustering

- `neo4j-admin database backup` options `--parallel-download` and `--remote-address-resolution` now default to true
- in-flight cache settings: `db.cluster.raft.log_shipping.buffer.max_bytes` and `db.cluster.raft.log_shipping.buffer.max_entries` are deprecated. The `<prefix>.cluster.raft.in_flight_cache.*` metrics are also deprecated.
- when taking a backup using `DIFF` mode, only build on the latest artifact if it is part of a backup chain.
- add the option `--skip-backup-chain-validation` to `neo4j-admin database backup`. It turns off the check that the latest backup is part of a backup chain.

### Cypher

- The parallel runtime now supports `CALL { ... } IN TRANSACTIONS` and

    `CALL { ... } IN CONCURRENT TRANSACTIONS`, including `ON ERROR` handling
    and `DISJOINT BY`. Updating queries whose writes are all inside such a
    subquery can run with `CYPHER runtime=parallel`, with inner transactions
    executed by the parallel runtime's worker threads. Updates outside a
    transactional subquery are still not supported by the parallel runtime.
- Introduce the Cypher Debugger, a server-side debugger for Cypher

    queries. A query that runs with the `CYPHER debugSession=attach` option
    attaches to a debug session. There it can be paused with breakpoints on
    the operators of its plan, stepped row by row, and inspected through
    streams of its intermediate rows. Sessions are controlled with the new
    `debug.*` procedures, `debug.trace` traces a read query in one call, and
    `CALL debug.help()` returns the user guide. The debugger is off by
    default and is enabled with the new dynamic setting
    `server.cypher.debugger.enabled`. In Enterprise Edition the `debug.*`
    procedures require the new `DEBUG` privilege (`GRANT DEBUG ON DBMS`,
    Cypher 25). It is part of `ALL DBMS PRIVILEGES`, so roles with that
    grant, such as `admin`, gain it. The slotted and pipelined runtimes are
    supported.
- Secrets can be created, shown, dropped, and used with `LOAD CSV ... WITH SECRET` and in other places, such as the GenAI plugin Cypher 25.
- Allows the use of the `abac.plugin.user_tags()` function in PBAC rules, in the same circumstances where `abac.native.user_tags()` is allowed:

    - With the `IN` operator to check for list membership
    - With the `coll.hasAnyOf` function to check for list intersection
- Allow concatenation of two paths, similarly to String and List concatenation.
- Add concurrent transactions statistics snapshots to the `SHOW TRANSACTIONS` `currentQueryProgress` column. These statistics are only shown for queries running with `CALL {...} IN CONCURRENT TRANSACTIONS`.
- Added support for Path Value Construction.

    Introduces manual construction of a path of elements, for example: PATH [node, relationship, node2]
- add support for `coll.hasAnyOf(abac.native.user_tags(), n.listProperty)` in property-based access control rules.
- Fix rows returned in the wrong order with sharded property databases in the pipelined runtime, for some queries planned with an OrderedUnion on the right-hand side of an Apply.
- Fixed incorrect results from `COUNT { }` when a relationship type is repeated in a disjunction (e.g. `[:R|R]`); duplicate types are now counted once. See [GH issue #14041](https://github.com/neo4j/neo4j/issues/14041).
- [COPS-1114] Bump Shiro to 3.0.2
- Fixes a bug when a CASE-expression was used as a predicate in a triangular query (when the query gets planned using a triadic selection). See [GH issue #14039](https://github.com/neo4j/neo4j/issues/14039).
- Adds support for using complex patterns together with SEARCH, both VECTOR and FULLTEXT. With this change you are able to write queries on the form `MATCH (a)-[r1:R1]->(b)-[r2:R]->(c) WHERE c.prop > 5 SEARCH a IN (...)`
- Fix queries failing in the pipelined runtime with the internal error "Should not reach await until tracking is complete, cancelled or out-of demand", for some queries with unions nested in several levels of subqueries, such as `EXISTS` subqueries over a `UNION`.
- Address CVE-2026-8484 (remove the jansi dependency)
- Cypher Shell now displays the license warning from the server when an Enterprise license is not valid or expiring.
- Introduces the Cypher Annotations framework, allowing queries to be annotated `@annotation(arg1: 'example')`.
- Fixes a bug where an `IS NOT NULL` predicate in a disjunction can cause a `VerifyBestPlan internal error`. See [GH issue #14030](https://github.com/neo4j/neo4j/issues/14030).

### Kernel

- Added support for registering license keys in Neo4j Enterprise Edition. A license key can be added by an administrator with `CYPHER 25 CALL dbms.license.add($key)`, or by putting a file with the `.license` file extension in the directory configured by `server.directories.licenses` (default:  `$NEO4J_HOME/licenses`).  Registered licenses can be inspected with `dbms.license.status()` and removed with `dbms.license.remove($licenseId)`.
- Make store segment size a public setting

### Misc

- Update neo4j-java-driver from 6.4.0 to 6.5.0 and neo4j-bolt-connection-bom from 12.2.2 to 12.3.0.
- Update neo4j-java-driver from 6.3.0 to 6.4.0.
- Bump jetty from 12.1.15 to 12.1.16.
- Bump msal4j from 1.26.0 to 1.26.1.
- Bump sourcecode_3 from 0.4.4 to 0.4.6.
- Bump magnolia_3 from 1.3.0 to 1.3.24.
- Bump agrona from 2.7.1 to 2.7.2.

## 2026.11.0


### Clustering

- when taking a backup using `AUTO` mode only build on top of the existing backup chain if it is valid.

### Cypher

- reject non-ASCII hex digits in unicode escapes
- [COPS-1114] Bump Shiro to 3.0.2 (#42103)
- `ALTER CURRENT GRAPH TYPE` now supports `VECTOR` types which are `NOT NULL` an creates the necessary existence constraint.
- Added the temporal comparison operators `IS BEFORE`, `IS AFTER` and `IS SAME INSTANT` (compare by instant) and `IS SAME REPRESENTATION` (compare by representation), including their `IS NOT` forms.
- enable tags assigned to users by authorization plugins, which can be used in ABAC rules via the `abac.plugin.user_tags()` function.
- Introduces coll.hasAnyOf(), coll.hasAllOf() and coll.hasNoneOf() functions.
- The GenAI plugin introduces 4 new functions; ai.text.decide(), ai.text.classify, ai.text.predicate() and ai.text.score() supported for OpenAI and Typesafe AI providers. A new helper ai.text.decide.providers() procedure is also added.
- no longer erroneously simplifies `v IN [0, 0.0]` to `v IN []`.
- Fix CVE-2026-111589
- Introduces a `coll.zip()` function which returns a list of lists, where the i-th list contains the i-th element from each of the given lists.
- Use MergeUniqueNode for queries using ON MATCH/CREATE SET n:LABEL

### Kernel

- Enable page cache prefetcher by default
- Make a limited version of block format available for community edition, which also becomes the default store format.
- Native truncation of transaction log files on rotation
- Fixed an issue where a deleted entity would be returned when querying an index if the index had a change for that entity in the same transaction before the deletion.

### Misc

- Bump netty from 4.2.20.Final to 4.2.21.Final to restore the previous glibc requirement of the native transports.
- Bump commons-codec from 1.22.1 to 1.23.0 for CVE-2026-119078.
- Fix CVE-2026-89407, CVE-2026-89425, CVE-2026-91776, CVE-2026-91777
- Fix race condition that allowed semantically equal values, e.g. 1 and 1.0, to be missed by uniqueness constraint checking.

## 2026.10.1


### Kernel

- Fix regression when updating dense relationships during checkpoint

## 2026.10.0


### Clustering

- when migrating configuration `groups` routing DSL is now migrated to `tags`.
- when migrating the `causal_clustering.load_balancing.config.server_policies` configuration setting do not duplicate `server_policies` in the resulting migrated configuration.
- when taking backups using `AUTO` mode and `--prefer-diff-as-parent`, if transaction logs have been pruned such that taking a differential backup is not possible check if there exists a more recent full backup that can be used to base the differential backup on, before then falling back to try a new full backup. 

 
### Cypher

- `PROFILE` now reports the concurrency achieved by `CALL { ... } IN CONCURRENT TRANSACTIONS`. A new `Concurrency` column on the `TransactionApply` and `TransactionForeach` operators shows the peak and average number of batches that ran at the same time. The profiled plan returned to drivers also includes further statistics, such as the concurrency limit, queued batches and retries, which help identify whether input, batch scheduling with `DISJOINT BY`, or transient errors are limiting the query.

    
    These statistics are recorded for every query that runs concurrent transactions, not only under `PROFILE`. With `internal.dbms.logs.query.log_query_statistics=true`, the `queryStatistics` field of the JSON query log includes them for the whole query: `concurrentTransactionsConcurrencyLimit`, `concurrentTransactionsPeakConcurrency`, `concurrentTransactionsAvgConcurrency`, `concurrentTransactionsPeakQueuedBatches`, `concurrentTransactionsAvgQueuedBatches` and `concurrentTransactionsRetries`.
- Bump Jline from 3.29.0 to 3.30.15 to fix CVE-2026-77420
- Improve the concurrency of `CALL { ... } IN CONCURRENT TRANSACTIONS DISJOINT BY` transaction batch scheduling with resource access conflicts between batches.
- Allow the use of the `abac.native.user_tags()` function in PBAC rules using the `IN` operator to check for list membership.
- Added a parameter to db.schema.visualization() to eliminate ghost relationships, at the cost of some performance
- Introduces map addition, allowing maps to be merged using the plus operator; `RETURN map1 + map2`
- Fixed an issue where dividing the minimum 64-bit integer (-9223372036854775808) by -1 silently returned an incorrect result due to integer overflow. Cypher now correctly detects this condition and raises an arithmetic overflow error (22N28), ensuring consistent overflow handling across integer arithmetic operations.

### Security

- Bump Jetty to 12.1.13

### Misc

- Fix CVE-2026-89425, CVE-2026-91776 and CVE-2026-91777
- Fix CVE-2026-77420, CVE-2026-89044, CVE-2026-93488, CVE-2026-104721, CVE-2026-89407, CVE-2026-89425

## 2026.09.0


### Clustering

- Introducing the command option `--split-archive-part-size` and the new config setting `server.split_archive.part_size` to enable splitting backup and dump files generated by neo4j admin commands into multiple parts.

    
    Fixes KRNL-2250

### Cypher

- Added native Cypher full-text search support via the `SEARCH` clause for simple node and relationship patterns (a single node pattern or a single relationship pattern).
- Introduced map comprehension, which allows the creation of a `MAP` value by iterating over an existing `MAP` or `LIST` e.g {k: v IN map | keyExpression: valueExpression}
- The functions toString(), toStringList() and toStringOrNull() have been updated to accept `LIST`, `MAP`, `NODE`, `RELATIONSHIP` and `PATH` types.
- Add new `AUTH RULES authRule` filter to `SHOW PRIVILEGES [AS COMMANDS]` to filter on privileges assigned to roles granted to the given auth rules, similar to the existing `USERS` or `ROLES` filters. Also add some useful columns to the `SHOW PRIVILEGES AS COMMANDS` to be able to filter the commands on.
- Add AS COMMANDS for SHOW USERS and SHOW ROLES, to get a create role/user or grant role to user/auth rule command string that can be executed to recreate the current setup of roles, users and their assignments.
- `$any` dynamic type evaluation on a list containing invalid elements in the list tail will now correctly throw instead of short-circuit accept on the list head, and the error message now no longer erroneously suggests that `LIST<LIST<STRING NOT NULL>>` is an accepted outer list type.
- When the rhs of % operation is 0, the error thrown is now correctly "division by zero" instead of an overflow.

### Kernel

- Enable the possibility of procedures reload by default
- The page cache now reserves its full configured memory at startup and is guaranteed never to exceed `server.memory.pagecache.size`.

### Misc

- Introduce `dbms.bolt.local_connector.object_transport_enabled` setting

## 2026.08.1

### Kernel

- Fixed an issue where internal resource monitoring could fail queries

## 2026.08.0


### Clustering

- Add a backup argument to skip producing empty diff backup artifacts

    
    Part of CLUSTER-1675
- Introduce SPD-specific options for changing the topology when recreating a SPD: `graphShardPrimaries`, `graphShardSecondaries`, and `propertyShardReplicas`.

### Cypher

- [COPS-832] Bump Google Secret Manager jar
- Fixes https://github.com/neo4j/neo4j/issues/13898; an issue where an lone USE was inside a COUNT/EXISTS subquery expression
- Introduces the new UUID type alongside new constructor functions uuid(), uuid(name :: STRING) and uuid(mostSigBits :: INTEGER, leastSigBits :: INTEGER) as well as helper functions; uuid.leastSignificantBits(uuid :: UUID) and uuid.mostSignificantBits(uuid :: UUID).
- Fix bug where dynamic property targets could observe earlier assignments in the same SET clause.

    ```
      CREATE (:A {x: 0, y: 1});                                                                                                                                                                                                                                                                                                                                                     
      MATCH (n:A) SET n['x'] = n.y, n['y'] = n.x;                                                                                                                                                                                                                                                                                                                                   
      MATCH (n:A) RETURN n.x AS x, n.y AS y;
    ```
    now correctly returns x=1, y=0 as in 2026.05.0 and before, instead of x=1, y=1.
- Introduction of string interpolation, a `STRING` literal syntax (`s"..."` or `S"..."`) that embeds expressions enclosed in `{}` directly within a string.
- Fix `null / 0` raising a division-by-zero error instead of returning `null` as per the GQL specification and the documented behaviour.
- Fixes a bug in Composite where subquery dependencies were mistakenly propagated to all `WITH` clauses. For aggregating `WITH` clauses, this incorrectly altered the set of grouping keys.
- LIMIT/SKIP INTEGER as well as LOAD CSV's FIELDTERMINATOR STRING no longer considered sensitive for logging purposes (I.e they will now show up unobfuscated in query log)
- Allows PBAC rules to have predicates which check for the presence of a value in a list property e.g. `GRANT ... FOR (n) WHERE 'gold' IN n.clearanceLevels TO role`.  Also allows other predicates to have the property on the RHS. e.g. `GRANT ... FOR (n) WHERE 1 > n.level TO role`.
- Update Apache Shiro to 3.0.0 as the 2.x series is now EOL

### Drivers

- Update neo4j-java-driver from 6.2.0 to 6.2.1.

### Kernel

- Update log4j version to 2.26.1 to fix CVE-2026-49844

### Misc

- In neo4j admin import: Improved resource management in Parquet imports.

## 2026.07.1


### Kernel

- Revert changes to UTF8 encoding in block format that affected cypher trim() function behavior

## 2026.07.0


### Clustering

- Correctly picks the most recent valid chain when restoring from folder. This would previously fail if last backup was an orphaned diff
- when the raft prefetch buffer is reset the size of the buffer is now reset
- deprecation of `<prefix>.cluster.raft.in_flight_cache.max_elements` and `<prefix>.cluster.raft.in_flight_cache.max_bytes`

### Cypher

- Fixed a bug where EXISTS expression nested in a quantified path pattern would trigger a class cast exception.
- enables RemoteNodeIndexSeek in read-only queries: batched index seek operator for use in sharded property graph deployments
- Fix rendering issue with vector index statements in the `neo4j-admin database copy` schema cypher file.
- Introduces the `GROUP BY` subclause to `WITH` and `RETURN`. The `GROUP BY` clause allows the user to explicitly state the grouping keys for an aggregating operation. This is an alternative to the implicit grouping already available in Cypher, and is introduced to better align Cypher with the GQL standard.
- Deprecate subclause expressions that reference projection item expressions that are more complex than a variable or a property access on a variable. Cases where there is an ambiguity between an incoming variable and a new declared variable in the subclause expression are also deprecated. `ORDER BY` and `WHERE` now supports the use of aggregation functions that are not projection items as long as the containing projection clause is already aggregating. Bug fix: behavior of syntactic checks verifying that complex aggregating expressions correctly reference grouping keys has been restored.
- COPS-699: Bump Shiro to 2.2.1
- Procedure calls run against the system database now allow using the `WHERE` clause.
- Adds the GQL cardinality() function for Cypher 25 (GF12); it returns the number of keys in a MAP, elements in a LIST, or nodes and relationships in a PATH.

### Drivers

- Update neo4j-java-driver from 6.1.0 to 6.2.0.

### Kernel

- Disallow newlines as delimiters in CSV imports

### Misc

- High-Fidelity Quantization and Binary Quantization are now generally available. The default value for for `vector.default_search_expansion_factor` for newly created indexes has changed from 2.0 to 3.0 when `vector.quantization.type` is set to `binary`.
- In neo4j admin import: Import `INTERVAL` typed values as durations while importing from parquet files.
- In neo4j admin import: Improve handling of temporal types and fix array construction from lists of temporal types while importing from parquet files.
- Fixes an issue where notification filters set on the driver session were dropped when a query was forwarded via server-side routing, causing suppressed notifications to still be returned to the client.
- Fix creating vector index when setting `` `vector.quantization.enabled`: false `` without `` `vector.quantization.type`: 'NONE' `` in the index configuration. Fix offline migration across storage engines of vector indexes to latest.
- In neo4j admin import: Allow importing from parquet files containing row groups of size 0.

## 2026.06.0


### Clustering

- Fix bug which allowed cached pages to exceed the configured limit
- Fix bug where outbound network chunks for secondaries where not flushed properly. This could lead to buffer overflow in the outbound

### Cypher

- COPS-699: Bump Shiro to 2.2.1
- enable tags against native db users which can be used in ABAC rules via the `abac.native.user_tags()` function.
- New Cypher 25 syntax: `DISJOINT BY` for `CALL {...} IN CONCURRENT TRANSACTIONS`

    
      `CALL {...} IN CONCURRENT TRANSACTIONS` now accepts an optional `DISJOINT BY` clause that enables batch scheduling aimed at deadlock prevention. The runtime divides the incoming rows of the
      transaction subquery into batches based on expressions that identify lock-prone resources, schedules batches that share resources sequentially, and runs batches that do not share resources
      concurrently. Deadlocks between concurrent batches are thereby prevented rather than detected and retried. This is particularly useful when importing relationships.
    
      `DISJOINT BY` has three forms:
    
      * `DISJOINT BY (<expr>, ...)`: declares the lock-identifying expressions explicitly. The expressions may only use variables imported from the outer query (for example `line.movieId`), since they
      are evaluated on the incoming rows before the subquery runs. The runtime guarantees that no two concurrent batches share a value for any of the declared expressions.
      * `DISJOINT BY AUTO`: the runtime infers the lock expressions automatically through static analysis of the subquery. Inference covers common patterns such as `MERGE` on properties with unique
      constraints and backing indexes. If no lock expressions can be inferred, the subquery executes without scheduling restrictions.
      * `DISJOINT BY NONE`: disables batch scheduling explicitly, overriding any database-level default.
    
      The database-wide default strategy can be configured with the `dbms.cypher.transactions.default_subquery_batch_strategy` setting (accepted values: `NONE`, `AUTO`, and `DEFAULT`, where `DEFAULT`
      is currently equivalent to `NONE`). A `DISJOINT BY` clause on a query overrides this setting.
    
      Running `EXPLAIN` or `PROFILE` on a query shows the effective scheduling: the declared or inferred lock expressions appear as `DISJOINT BY (...)` in the `Details` column of the
      `TransactionForeach` operator.
    
      Note that batch scheduling only prevents deadlocks between batches executed from the same outer query, not between separate concurrent queries.
    
      `DISJOINT BY` requires Cypher 25 and is only valid together with `IN CONCURRENT TRANSACTIONS`.
    
      For details and examples, see the Cypher Manual: [Batch scheduling and deadlock prevention with `DISJOINT
      BY`](https://neo4j.com/docs/cypher-manual/25/subqueries/subqueries-in-transactions/#disjoint-by).
- reject user-defined functions in PBAC property-rule predicates
- Adds a `txCommitTime` column to the  `db.cdc.current` procedure so clients can easily find the commit time of this transaction.
- Fixes a bug in the pipelined runtime where an `OR EXISTS` subquery containing ordering could silently drop a result row:

    ```
    MATCH (c:Customer)
    WHERE c.vipStatus = true
       OR EXISTS {
            MATCH (c)-[:PLACED]->(o:Order)
            RETURN o
            ORDER BY o.total DESC
       }
    RETURN c.name
    ```
- Extend `SHOW CURRENT GRAPH TYPE` to be able to return lists of virtual nodes and relationships representing the graph type instead of the current string representation. To get the graph version of the command use `SHOW CURRENT GRAPH TYPE AS GRAPH`.
- Fixed a record format bug where undirected scans of multiple relationship types omitted sibling relationships, resulting in a ~50% undercount in the output.

### Kernel

- Added support for `ALTER CURRENT GRAPH TYPE ADD/DROP/ALTER {... }` in the `--schema` option for `neo4j-admin database import incremental` command.
- In `neo4j admin import`, require that the `--vector-delimiter` character is different from both the `--delimiter` and `--quote` characters.
- Add support for Binary Quantization and Rescoring for Vector Index. Introduces two new index config values:

    
    1. `vector.quantization.type`, which can be `NONE`, `SCALAR`, or `BINARY`, currently defaulting to `SCALAR`, deprecating the existing `vector.quantization.enabled`.
    2. `vector.default_search_expansion_factor`, which is a `FLOAT` value, defaults being `1.0` for `NONE`, `1.5` for `SCALAR`, and `2.0` for `BINARY`. Any value above `1.0`  for quantized vectors enables automatic rescoring using full precision (unquantized) vectors. The value cannot currently be set at query time.

### Misc

- In neo4j admin import: Added support for importing vector values directly from native parquet list types.
- In neo4j admin import: Properly scope parquet header files to the file group.
- Update to netty `4.2.15.Final` to address various CVEs
- Add support for using IN in SEARCH queries.

## 2026.05.0


### Clustering

- Fix concurrency issue when acquiring network channels. This avoids messages being deliver out of order which would slow down the write path because the log matching would force a message to be recent.

### Cypher

- Experimental support for transaction batch scheduling aimed at deadlock prevention for `CALL {...} IN CONCURRENT TRANSACTIONS`. Introduces a new configuration setting `dbms.cypher.transactions.default_subquery_batch_strategy` and a matching Cypher query option `CYPHER transactionBatchStrategy=default|none|auto` that overrides the strategy per query. The available modes are `default`, `none` and `auto`. The `default` is currently the same as `none` and results in no change of behaviour. Use `auto` to opt-in to the new experimental feature of `CALL {...} IN CONCURRENT TRANSACTIONS`-queries to  support transaction batch dependency tracking and scheduling aimed at preventing deadlocks between concurrent batches. This is achieved by performing static analysis of the transaction subquery during query planning to try to identify expressions that influence locking. If such expressions are found it enables the execution engine to evaluate them up-front on the incoming rows of a transaction subquery in order to divide them into batches with minimal dependencies, while also tracking the dependencies between batches, so that it can avoid dispatching dependent batches concurrently that it predicts could cause deadlocks. Note that this feature is currently considered experimental and will be officially supported along with new Cypher 25 syntax in an upcoming future release. The static analysis currently only covers certain common query patterns (e.g. merging or creating a relationship between nodes matched by unique index seeks), so there is no guarantee that the setting will have effect on a particular query. When running `EXPLAIN` or `PROFILE` on the query, usage of the feature will be indicated by "BATCH BY" occurring in the query plan.
- Adds support for using explicit paths modes, in particular `ACYCLIC`, with GPM shortest (`ANY SHORTEST`, `SHORTEST k`, `ALL SHORTEST`, `SHORTEST k GROUPS`).
- Fix missing planned leveraged order causing `COUNT(DISTINCT)` to overcount in pipelined runtime under certain conditions
- Adds new string based functions: string.indexOf, string.join, string.regexReplace.
- When using the parallel runtime, the planner previously preferred planning Repeat over VarExpand for variable-length patterns when the input cardinality was exactly one (e.g. a single starting node lookup). This behaviour is now disabled by default.                                                                                                                                                                           

                                                                                                                                                                                                                                                                                                                                                                                                                                 
    It can be re-enabled on a per-query basis using the new parallelRepeatHeuristic preparser option:                                                                                                                                                                                                                                                                                                                          
                                                                                                                                                                                                                                                                                                                                                                                                                                 
    CYPHER parallelRepeatHeuristic=enabled                                                                                                                                                                                                                                                                                                                                                                                     
    MATCH (a:A {prop: 123}) ((n)-[r:R]->(m))+ (b) RETURN a, b                                                                                                                                                                                                                                                                                                                                                                                
       
    Valid values: enabled, disabled (default: disabled).
- Bug fix, throw error when creating an auth rule with invalid time function. Instead of failing evaluation at authorization time.
- `SHOW DATABASES`, `SHOW INDEXES`, `SHOW CONSTRAINTS`, `SHOW CURRENT GRAPH TYPE`, `SHOW FUNCTIONS`, `SHOW PROCEDURES`, `SHOW SETTINGS`, `SHOW TRANSACTIONS`, and `TERMINATE TRANSACTIONS` can now be combined with general Cypher clauses in a single query.

    
    However, for `SHOW DATABASES` it is still required that all parts of the query are allowed on the system database as `SHOW DATABASES` are required to run against it. The automatic routing of the `SHOW DATABASES` command to the system database is disabled when combined with other clauses, however the `USE system` clause can now be used for this command to explicitly route the query.
- Fixed issue where `stDev` aggregation would return `0` rather than `null` for empty input

### Drivers

- Update neo4j-java-driver from 6.0.4 to 6.0.5.

### Kernel

- Updated Netty to 4.2.14.Final to fix [CVE-2026-42577](https://nvd.nist.gov/vuln/detail/CVE-2026-42577)
- Added support for `ALTER CURRENT GRAPH TYPE SET {... }`  in the `--schema` option for `neo4j-admin database import full` command.

### Misc

- Updated org.apache.commons:commons-configuration2 dependency to fix CVE-2026-45205

## 2026.04.0


### Clustering

- Fix bug in seed syncing where a server may fail even if the seeding servers can eventually find a quorum.
- when creating a sharded database multiple `server` URIs can now be provided in a list to the `seedUri` option.
- when searching through backup artefacts to find the most recent backup chain using the inspect command ensure backup artefacts with the same highest append index are then ordered by time.
- backup artefacts with the same highest append index are now ordered by time in inspect command output

### Cypher

- Improve the accuracy of memory tracking in the Top operator in pipelined runtime
- reduces memory use of SHORTEST to align with estimated memory
- Always report underlying Neo4j version in EXPLAIN and PROFILE output, up to and including the point release.
- Introduces the config item `GENAI_AZURE_OPENAI_BASE_URL` allowing for users to adjust the base url used in ai.text calls.
- Fix bug where running the same GRANT/REVOKE PBAC privilege command containing a temporal function will throw an error on the second command. Now it succeeds and gives a warning that no changes were made on the second command.
- Fix an incorrect error message when passing a parameter with the incorrect type to `SHOW DATABASES`
- Adds the GQL FOR .. IN clause as alternative syntax to Cypher's UNWIND statement.
- Adds `ai.text.chunkByTokenLimit` function to split a string into a list of strings based on the given token limit.
- Fixes bug where SHORTEST would sometimes omit a valid path when multiple targets are found
- Adds the GQL labeled predicate feature; IS LABELED (and IS NOT LABELED) tests if a node has or hasn't the specified labels. This is a GQL-compliant alternative to the existing Cypher predicate IS (and IS NOT).
- Introduces a new `ai.text.countToken` function, for estimating token counts of the given input string.
- Fixes a bug in record format where iterating the relationships of a node that concurrently turns dense could return wrong query results.

### Drivers

- Update `neo4j-java-driver` from 6.0.3 to 6.0.4 and `netty-bom` from 4.2.10.Final to 4.2.12.Final.

### Kernel

- Update admin import to allow composite keys to be made from either STRING or INTEGER ID types, rather than only STRING IDs
- Fixes some cases of ID allocation not reusing available free IDs and instead growing store file unnecessarily. Also fixes some cases of prolonged/slow scanning of the .ids files to look for available free IDs to reuse.
- Fixes a bug where the last group in an IPv6 address was misinterpreted as a port in the `server.default_advertised_address` setting.

### Misc

- add new option --compress to neo4j-admin database copy & import with--target-format=backup
- Fixes a bug for vector-3.0 indexes, where quantized data was correctly written, but then silently discarded when reading, leading to increased memory usage. Quantized vectors are now correctly used during reading for new and existing vector-3.0 indexes.
- Increase the QueryAPI transaction ID length from 4 to 6 char

## 2026.03.1


### Clustering

- Improved replication of transactions in a cluster to ensure a transaction is only written once to the replication log even when multiple replication attempts are made.

### Cypher

- feat(ACYCLIC): Remove PathModes feature flag
- Adds query progress to SHOW TRANSACTIONS.
- General availability release of attribute based access control
- Fix a bug in pipelined runtime where some queries with `EXISTS`-subqueries planned with `SelectOrSemiApply` could in special circumstances cause incorrect intermediate result rows to be produced. The circumstances depends on a combination of the structure of the query, the input parameters and the queried data set. The bug did not affect parallel runtime. It could occur in cases where the order of intermediate rows needs to be preserved by `SelectOrSemiApply`, i.e. when it is planned on the right-hand side of an `Apply` or the plan relies on indexed-backed order. The symptoms and error messages triggered by the bug could vary. There is a theoretical risk that In the worst case it could potentially have resulted in incorrect data being written to the graph or an incorrect result returned to the client, even though we have seen no such example.
- Add new aggregating text completion functions to the GenAI Plugin, `ai.text.aggregateCompletion` and `ai.text.aggregateStructuredCompletion`.
- Dynamic lookups now use locking index seeks when required, whereas previously they were vulnerable to constraint violations if used concurrently in a merge context.
- Fleet Manager is now built-in and ready by default. Go to https://console.neo4j.io/ to set it up.

### Kernel

- There is now data collector issue reporting of the admin import process (in JSON format) in the import context directory. Use of the `--report-file` option overrides the location of the information collected
- There is now detailed progress reporting of the admin import process (in JSON format) in the import context directory
- There is now an import context directory created for each admin import process with the `server/data/imports` folder. Any logging from the import will be within this directory
- Fixes an issue where large CSV from cloud storage stores could close the underlying SDK client prematurely
- neo4j-admin import tool now requires the --delimiter option to be a single-byte UTF-8 character.
- Ensure that Page Cache Warmup does not block Store Copy on clustered Neo4j.

### Security

- Bump jetty 12.0.25 -> 12.0.33 to resolve CVE-2026-1605

### Misc

- bug fix for sharded databases: db.prepareForReplanning respects custom timeout

## 2026.02.3


### Cypher

- Fix a bug in pipelined runtime where some queries with `EXISTS`-subqueries planned with `SelectOrSemiApply` could in special circumstances cause incorrect intermediate result rows to be produced. The circumstances depends on a combination of the structure of the query, the input parameters and the queried data set. The bug did not affect parallel runtime. It could occur in cases where the order of intermediate rows needs to be preserved by `SelectOrSemiApply`, i.e. when it is planned on the right-hand side of an `Apply` or the plan relies on indexed-backed order. The symptoms and error messages triggered by the bug could vary. There is a theoretical risk that In the worst case it could potentially have resulted in incorrect data being written to the graph or an incorrect result returned to the client, even though we have seen no such example.

### Misc

- Bump jackson 2.20.1 -> 2.21.1 to resolve GHSA-72hv-8253-57qq
- Bump jetty 12.0.25 -> 12.0.33 to resolve CVE-2026-1605 (#36101)

## 2026.02.2


### Cypher

- Fix type error with MERGE when using ON MATCH/CREATE to update relationship property.

## 2026.02.1


### Cypher

- Fix potential data loss with MERGE when ON MATCH expression depends on the variable being merged.

## 2026.02.0


### Clustering

- Resolved a rare concurrency issue that could cause a database to get stuck during a recreate operation when multiple databases were recreated simultaneously.

    
    
    Part of CLUSTER-914

### Cypher

- Fix a bug in pipelined runtime where sometimes queries with multiple SelectOrSemiApply operators in the query plan could fail with error messages like: "Cannot invoke "org.neo4j.cypher.internal.runtime.pipelined.state.AbstractArgumentStateMap$StateController.peek()" because "controller" is null".
- Security hardening of auth controls
- Added GQL-compliant aliases for existing Cypher functions (e.g., `ceiling`, `local_time`, `local_datetime`, `zoned_time`, `zoned_datetime`, `duration_between`, `path_length`, `ln`, `collect_list`, `percentile_disc`, `percentile_cont`, `stdev_pop`, `stdev_samp`). These aliases redirect to the existing implementations, improving GQL compliance without changing behaviour.
- Change the type of exception thrown for a NodeByIdSeek when ids argument is not a valid list. Exception is now CypherTypeException, rather than ClassCastException or InternalException
- Set db.query.default_language=CYPHER_25 in the default neo4j.conf, meaning that new self-managed installations will have Cypher 25 as default language.
- add support db.index.fulltext.awaitEventuallyConsistentIndexRefresh for property sharded databases
- support properties function in composite database context when possible
- Fix a bug where use of a composite property index in combination with a dynamic node label or dynamic relationship type could result in an incorrect MATCH result being returned. Note: this could also affect the MATCHing portion of a MERGE statement, potentially resulting in the runtime issuing a CREATE that cannot succeed, or an update to the incorrect node.
- Add ai.text.structuredOutput() function to the GenAI Plugin, taking a textual prompt and map schema and outputting the result as a map adhering to the given schema.
- Restored behavior allowing simple node patterns in `FOREACH` to shadow incoming variables.
- Bug fixes and security updates on components of Neo4j
- Security hardening of auth controls
- Including composite namespace in privileges targeting remote alias constituents.
- Fixed issue with conditional query WHEN not aggregating null values correctly without a grouping key

### Kernel

- Introduced a new option to offline import that will profile the import run with java flight recorder (--profile)
- Added a `--dry-run` option to admin import to sanity check your parameters without running an actual import

    
    Dry run performs the validate/estimate phase of the import and outputs these to the log, i.e.
    
    ```
    ...
    
    Available resources:
      Total machine memory: 64.00GiB
      Free machine memory: 9.997GiB
      Max heap memory : 14.22GiB
      Max worker threads: 10
      Configured max memory: 40.00GiB
      High parallel IO: true
    
    Estimated entity counts / sizes:
      Nodes: 2702496410
        Labels: 2702496410
        Property count: 16348903762
        Property size: 253.6GiB
      Relationships: 18094004256
        Property count: 6076138797
        Property size: 96.14GiB
    ```
    
    Schema information highlights are outputted if any commands are provided.
    
    With this in place, more interesting things can now be added like memory suggestions, disk warnings, better error feedback, etc.
    
    NOTE dry run does work for RECORD format but the property size information isn't included (but is in block/SPD) as agreed with PMs
- KRNL-88 - User-friendly collector errors

## 2026.01.4


### Clustering

- in the event the `neo4j-admin backup aggregate` command is ran on a backup chain stored in cloud storage that requires no aggregation correctly resolve the backup artifact path which is included in the command result output

### Cypher

- Bug fix for privileges targeting remote alias constituents.
- Bug fixes and security updates on components of Neo4j

### Misc

- Fix a bug where use of a composite property index in combination with a dynamic node label or dynamic relationship type could result in an incorrect MATCH result being returned. Note: this could also affect the MATCHing portion of a MERGE statement, potentially resulting in the runtime issuing a CREATE that cannot succeed, or an update to the incorrect node.

## 2026.01.3


### Misc

- adds new configuration flag "db.logs.query.obfuscate_errors" which obfuscates errors from the query log

## 2026.01.2


### Cypher

- Fixed issue with conditional query WHEN not aggregating null values correctly without a grouping key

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
