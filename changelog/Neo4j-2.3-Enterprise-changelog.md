## 2.3.12

###### Not yet released

## 2.3.11

### Kernel

- Don't cache unchanged records in DirectRecordAccess [\#9386](https://github.com/neo4j/neo4j/pull/9386)

### Cypher

- Fixed an unnecessary error when loading an empty file using LOAD CSV WITH HEADERS [\#9183](https://github.com/neo4j/neo4j/pull/9183)
- Fixed error with accessing maps and lists with null, so it now evaluates to null instead [\#9272](https://github.com/neo4j/neo4j/pull/9272)

### Docker

- Configuration can be set from environment variables [\#83](https://github.com/neo4j/docker-neo4j/pull/83)
- Fixed issue which prevented `dbms.mode=ARBITER` from working [\#89](https://github.com/neo4j/docker-neo4j/pull/89)

## 2.3.10

### Kernel

- Fix an issue in batch importer where id duplication detection would miss some 1 in 10.000 ids [\#8731](https://github.com/neo4j/neo4j/pull/8731)

### Cypher

- Fixed bug with relationship direction in create unique with path variable [\#8678](https://github.com/neo4j/neo4j/pull/8678)

### Misc

- Improved hostname resolution for Graphite connections [\#8787](https://github.com/neo4j/neo4j/pull/8787)

## 2.3.9

### Kernel

- Fix a bug that could prevent recovery from finding the latest check point record in the logs, preventing adequate recovery of the store. [\#8418](https://github.com/neo4j/neo4j/pull/8418)
- Fix a bug that on rare occasions could lead to leaking paged memory. [\#8499](https://github.com/neo4j/neo4j/pull/8499)

### Cypher

- Better error messages for property assignment to invalid collections [\#8513](https://github.com/neo4j/neo4j/pull/8513)
- Remove cypher dependency on kernel IndexDescriptor [\#8615](https://github.com/neo4j/neo4j/pull/8615)

### Security

- Generated SSL certificate files should only be readable by owner. [\#8510](https://github.com/neo4j/neo4j/pull/8510)

## 2.3.8

### Kernel

- Fixes [#7204](https://github.com/neo4j/neo4j/issues/7204) an issue where log rotation sometimes would cut a transaction in half making it problematic for recovery to read such transactions. Transactions are now never split into multiple log files. Any db experiencing this issue can now also start that db with this fix included due to improved log reading abilities. [\#7895](https://github.com/neo4j/neo4j/pull/7895)
- Lock node without relationships during detach delete [\#8001](https://github.com/neo4j/neo4j/pull/8001)
- Retry count store lookup in case of concurrent state change. [\#8003](https://github.com/neo4j/neo4j/pull/8003)
- Setting dbms.tracer=null will no longer prevent the database from starting when metrics are enabled [\#8402](https://github.com/neo4j/neo4j/pull/8402)

### Cypher

- Tweaks to query re-planning [\#7881](https://github.com/neo4j/neo4j/pull/7881)
- Fix a bug where aliasing of aggregations caused queries to fail in semantic checking. [\#8278](https://github.com/neo4j/neo4j/pull/8278)
- `RETURN *` with `ORDER BY` should not leak internal variable names in the final [\#8389](https://github.com/neo4j/neo4j/pull/8389)

    result due to AST rewriting.

### Browser

- Performance improvement - Limit default number of meta items shown in database sidebar drawer [\#8299](https://github.com/neo4j/neo4j/pull/8299)

### Docker

- Listen on localhost only when setting credentials [\#53](https://github.com/neo4j/docker-neo4j/pull/53)

### 2.3.7

Kernel

- Open lucene indexes in read only mode when database started in read only mode (not applicable to ha setup) to prevent cases when usage of interrupts will result in deleted index. [#7530](https://github.com/neo4j/neo4j/pull/7530)
- Fixed exception thrown when iterating over `reverseNodes()` if `Path` was a single node long [#7609](https://github.com/neo4j/neo4j/issues/7609) [#7619](https://github.com/neo4j/neo4j/pull/7619)
- Fixes an issue where failure during forcing of transaction log after multiple concurrent threads appending to it wouldn't have all threads notice the kernel panic before marking their transactions as committed. In rare cases the effect may be that there could be a skipped transaction id in the otherwise sequential gap-free transaction log. [#7621](https://github.com/neo4j/neo4j/pull/7621)
- Automatically rebuild indexes that fail to open on startup. [#7745](https://github.com/neo4j/neo4j/pull/7745)

Enterprise

- Made possible to allow node id reuse using 'dbms.ids.reuse.types.override' setting. [#7600](https://github.com/neo4j/neo4j/pull/7600)

Cypher: 
* Fixes #7544 - resolves a bug with returning mutable map result values [#7729](https://github.com/neo4j/neo4j/pull/7729)

Packaging:
* Workaround for OpenJDK 9 being in the Ubuntu 16.04 repos [#7728](https://github.com/neo4j/neo4j/pull/7728) [#7188](https://github.com/neo4j/neo4j/issues/7188)

### 2.3.6

Cypher:
* Better handling for large number of filters [#7415](https://github.com/neo4j/neo4j/issues/7415)
* Preparsing option `runtime=compiled` is again valid but will use the interpreted runtime [#7418](https://github.com/neo4j/neo4j/issues/7418)

Kernel:
* Disable short lived read locks. [#7477](https://github.com/neo4j/neo4j/pull/7477)
* Allow relationship ids to be reused.
Introduce property 'dbms.ids.reuse.types.override' to specify names of id types (comma separated) that should be reused. Currently only 'RELATIONSHIP' type is supported. [#7242](https://github.com/neo4j/neo4j/pull/7242)
* Panic in case of any unexpected problems during queued transaction apply on slave. [#7457](https://github.com/neo4j/neo4j/pull/7457) 

HA:
* Fixes a problem where deleted property record ids may be reused twice after a role switch in HA, causing properties to be overwritten [#7342](https://github.com/neo4j/neo4j/pull/7342)
* Partitioned instances revert to PENDING state while allowing read only operations [#7423](https://github.com/neo4j/neo4j/pull/7423)
* Safe freeing of ids for HA slaves [#7477](https://github.com/neo4j/neo4j/pull/7477)

### 2.3.5

Cypher:
* Miscellaneous improvements to LOAD CSV
* Remove the compiled runtime - [#7107](https://github.com/neo4j/neo4j/pull/7107)
* Fixes the handling of null lists for the `IN` operator - [#7190](https://github.com/neo4j/neo4j/pull/7190)
* Handles gracefully the accessing of properties of a newly-deleted node or relationship - [#7217](https://github.com/neo4j/neo4j/pull/7217)

Kernel:
* Less overhead of releasing forseti client locks. - [#7187](https://github.com/neo4j/neo4j/pull/7187)
* Improve startup failure logging. - [#7302](https://github.com/neo4j/neo4j/pull/7302)
* Setting `experimental.use_read_locks_on_property_reads` turned into a boolean system property `org.neo4j.kernel. NeoStoreDataSource.propertyReadLocks`. - [#7348](https://github.com/neo4j/neo4j/pull/7348)

Import Tool:
* Errors related to input data will not print stack trace unless supplying `--stacktrace`. - [#7263](https://github.com/neo4j/neo4j/pull/7263)

Online backup tool:
* Logging is improved - [7287](https://github.com/neo4j/neo4j/pull/7287)

Packaging:
* Debian package allows behaviour on shutdown to be configured - [#7285](https://github.com/neo4j/neo4j/pull/7285)
* Fix: `NEO4J_ULIMIT_NOFILE` is now respected on Debian package service restart [#7269](https://github.com/neo4j/neo4j/pull/7269)

### 2.3.4

Cypher:
* Fixes #6488 - ensure that a modulo operation performed on a property does not lose precision - [#6756](https://github.com/neo4j/neo4j/pull/6756)
* Fixes #6809 - ensure that COLLECT(DISTINCT) handles null elements - [#6814](https://github.com/neo4j/neo4j/pull/6814)
* Fixes #6956 and #6876 - resolves a bug when deleting entities in a FOREACH query - [#6896](https://github.com/neo4j/neo4j/pull/6896)
* Optimizes memory usage for aggregation queries - [#6948](https://github.com/neo4j/neo4j/pull/6948)
* Fixes rule planning issue regarding a bound relationship occurring multiple times in a pattern with unnamed start and end nodes - [#6922](https://github.com/neo4j/neo4j/pull/6922)
* Fixes the logic around aggregations so that only variables in scope are used as grouping key expressions - [#6917](https://github.com/neo4j/neo4j/pull/6917)
* Fixes the sampling of the Lucene index size - [#6963](https://github.com/neo4j/neo4j/pull/6963)
* Fixes concurrency errors on deleting nodes and relationships [#6928](https://github.com/neo4j/neo4j/pull/6928)
* Make detach delete atomic
* Fixes two phase locking [#7061](https://github.com/neo4j/neo4j/pull/7061)
* Fixes IDP solver configs to prevent unnecessary expansion [#7047](https://github.com/neo4j/neo4j/pull/7047)

Kernel:
* Optimized page size during import [#6611] (https://github.com/neo4j/neo4j/pull/6611)
* Bug fixes
   * Fix record counting in legacy Consistency Checker [#6697] (https://github.com/neo4j/neo4j/pull/6697)
   * Fix bug where corrupted counts store may be interpreted as being valid [#6849] (https://github.com/neo4j/neo4j/pull/6849)
   * Fixes issue with incremental backup failing with invalid high id [#6627] (https://github.com/neo4j/neo4j/pull/6627)
   * Fix a bug in Windows with HA mode when connecting to self [#6667] (https://github.com/neo4j/neo4j/pull/6667)
   * Fixed a bug where some properties could get dropped during large imports [#6692] (https://github.com/neo4j/neo4j/pull/6692)
   * Safe release of outdated entries in TimedRepository [#6782](https://github.com/neo4j/neo4j/pull/6782)
   * Separate checkpoint triggers for backup and store copy [#6981](https://github.com/neo4j/neo4j/pull/6981)
   * Unlock relationship short-lived lock on failure [#7041](https://github.com/neo4j/neo4j/pull/7041)
   * Fix NPE after Recovery [#7049](https://github.com/neo4j/neo4j/pull/7049)
   * A little faster decoding of short string/array [#7054](https://github.com/neo4j/neo4j/pull/7054)
   * Handling of unused records in property chain [#7060](https://github.com/neo4j/neo4j/pull/7060)
   
Packaging:
* Added ability to set max number of open files in `/etc/default/neo4j` (default behavior remains unchanged) [#7095](https://github.com/neo4j/neo4j/pull/7095)
* Neo4j can now be started on OS X if *only* Java 8 is installed [#7113](https://github.com/neo4j/neo4j/pull/7113) [#6895](https://github.com/neo4j/neo4j/issues/6895)

HA: 
* Introduced `ha.max_acceptors` property for increased stability with large clusters [#7011](https://github.com/neo4j/neo4j/pull/7011)

### 2.3.3

Cypher:
* Fixes an issue with the greedy planner where predicates were sometimes lost past horizons - [#6210](https://github.com/neo4j/neo4j/pull/6210)
* Now provides a better error message when encountering illegal unicode literals - [#6236](https://github.com/neo4j/neo4j/pull/6236)
* Fixes #5598 - Deletion of paths broken - [#6237](https://github.com/neo4j/neo4j/pull/6237)
* Fixes an issue related to planning disconnected patterns separated by horizons - [#6216](https://github.com/neo4j/neo4j/pull/6216)
* Reduce exponentially long planning times on very long patterns by constraining the solution space - [#6269](https://github.com/neo4j/neo4j/pull/6269)
* Fixes an issue where the relationship-by-id operator did not work with arguments - [#6333](https://github.com/neo4j/neo4j/pull/6333)
* Fixes an issue where the planner did not correctly calculate connected components from previously matched relationships - [#6368](https://github.com/neo4j/neo4j/pull/6368)
* Will no longer create new label tokens when executing `REMOVE` - [#6369](https://github.com/neo4j/neo4j/pull/6369)
* `DISTINCT` and aggregation will now work properly with array properties nested inside lists and maps - [#6340](https://github.com/neo4j/neo4j/pull/6340)
* Will no longer overflow integral values after using up the first 32 bits - [#6430](https://github.com/neo4j/neo4j/pull/6430)
* `range()` function will now be able to work with integral values that require more than 32 bits - [#6430](https://github.com/neo4j/neo4j/pull/6430)
* Fixed OOM errors on `count(*)` with `unwind` [#6463](https://github.com/neo4j/neo4j/pull/6463)
* Fixed eagerness with deletes followed by reads [#6564](https://github.com/neo4j/neo4j/pull/6564)
* Fixed inability to execute queries with query_cache_size=0 [#6569](https://github.com/neo4j/neo4j/pull/6569)
* Fixed intermittent errors with stale plan cache query context [#6602](https://github.com/neo4j/neo4j/pull/6602)
* Made Expand(Into) more deterministic [#6724](https://github.com/neo4j/neo4j/pull/6724)
* Fixed planning issues with label cardinality when aliasing identifiers [#6751](https://github.com/neo4j/neo4j/pull/6751)
* Fixed integer overflow error in sum() and avg() functions [#6745](https://github.com/neo4j/neo4j/pull/6745)

Import Tool:
* `import-tool` now accepts escaped ASCII-codes like `\123` for quoting and field delimiting (`--quote` and `--delimiter` respectively). [#6034](https://github.com/neo4j/neo4j/pull/6034), [#6221](https://github.com/neo4j/neo4j/pull/6221)
* Fixes an int overflow issue when importing a big number of dense nodes - [#6253](https://github.com/neo4j/neo4j/pull/6253)
* Ability to supply some store configuration in import tool. Considered configuration options are those affecting store at time of creation, such as `array_block_size` and `string_block_size` and are supplied via a configuration file specified using `--db-config` option. See [#6284](https://github.com/neo4j/neo4j/pull/6284)

Kernel:
* Fixes #6133 - Fix reading of properties with different block sizes - [#6141] (https://github.com/neo4j/neo4j/pull/6141)
* Fixes #2987 - Fix AStar result in case End equals Start - [#6223](https://github.com/neo4j/neo4j/pull/6223)
* Report error and starting line in import if quote is unbalanced - [#6217](https://github.com/neo4j/neo4j/pull/6217)
* Slight performance improvement for imports in very property-heavy scenarios. - [#6225] (https://github.com/neo4j/neo4j/pull/6225)
* Improved the import tool to better handle whitespace around numeric values. [#6321](https://github.com/neo4j/neo4j/pull/6321)
* Fixes #6209 - Fix raw ASCII support in import tool - [#6221](https://github.com/neo4j/neo4j/pull/6221)
* Ability to import > 2.4 billion nodes in import tool - [#6180] (https://github.com/neo4j/neo4j/pull/6180)
* Log MasterClient errors in debug instead of info logs, and better logging of other ComExceptions- [#6146] (https://github.com/neo4j/neo4j/pull/6146)
* Fixed a rare exception when reading records [#6712](https://github.com/neo4j/neo4j/pull/6712)
* Fixed an issue with incremental backups and invalid high ids [#6627](https://github.com/neo4j/neo4j/pull/6627)


Consistency checker:
* Fixes an issue where relationship inconsistencies would sometimes be overlooked, see [#6517] (https://github.com/neo4j/neo4j/pull/6517)

HA:
* Fixed an issue where a cluster member would send traffic from the wrong address, in case multiple IPs were available - [#6562](https://github.com/neo4j/neo4j/pull/6562)

### 2.3.2

Import Tool:
* `import-tool` can now configure custom characters for quoting and field delimiting, using `--quote` and `--delimiter` respectively. [#6034](https://github.com/neo4j/neo4j/pull/6034)

Kernel:
* Fix a bug where graph-global node and relationship scans would miss changes in the current transaction. [#5888](https://github.com/neo4j/neo4j/pull/5888)
* Fix a bug where a particular sequence of mutually cancelling drops and creates of constraints would lead to effectively read-only transactions being erroneously considered as write transactions. [#5953](https://github.com/neo4j/neo4j/pull/5953)
* Fix bug [#6133](https://github.com/neo4j/neo4j/issues/6133) where configuring `string_array_size` and `array_block_size` to different values would sometimes prevent the database from reading large string properties. [#6141](https://github.com/neo4j/neo4j/pull/6141)
* Fix a bug with legacy index transaction state, that could lead to missing index entries, when a transaction involve both a node legacy index and a relationship legacy index, that both have the same name, and one of the indexes is dropped or relationships are removed from the relationship legacy index. [#6022](https://github.com/neo4j/neo4j/pull/6022)

Metrics:
* Collection of the metrics data is disabled by default, since there are no reporters (e.g., Graphite, Ganglia, CSV) enabled by default
* No default for csv output directory. The old default (database store directory) was sub-optimal and confusing due to mixing of csv files with database files
* Single-CSV-file metrics reporting has been deprecated, and will be removed in the next major release. [#5892](https://github.com/neo4j/neo4j/pull/5892)
* Ganglia metrics reporting has been marked as deprecated. [#5993](https://github.com/neo4j/neo4j/pull/5993)

Cypher:
* Fixed planning issues around 'USING JOIN' - [#5927](https://github.com/neo4j/neo4j/pull/5927)
* Fixed a bug with `CREATE UNIQUE` where it would sometimes fail in a concurrent scenario - [#5999](https://github.com/neo4j/neo4j/pull/5999)
* Fixes #5986 - The planner incorrectly plans an index seek by range for `n.prop > m.prop` where `n` and `m` are nodes [#6063](https://github.com/neo4j/neo4j/pull/6063)
* Improved performance of shortestPath with predicates involving all nodes in the path [#5974](https://github.com/neo4j/neo4j/pull/5974)
* Equality should treat chars as strings - [#5909](https://github.com/neo4j/neo4j/pull/5909)
* Fixes #5902 - Regression: NoSuchIndex is now a DatabaseError - [#5925](https://github.com/neo4j/neo4j/pull/5925)
* Fixes #5921 - type expectation for `IN` being too specific
* Fixes an issue with inner variables in `FOREACH`
* Stop taking locks when reading from unique indexes, [#5988](https://github.com/neo4j/neo4j/pull/5988).

Server:
* The batch end-point now ignores unparsable placeholder marks, fixing [#5664](https://github.com/neo4j/neo4j/issues/5664). [#6032](https://github.com/neo4j/neo4j/pull/6032)

Shell:
* The `neo4j-shell` in the Enterprise distribution now supports Property Existence Constraints when opening Enterprise Edition databases with `-path`. [#5995](https://github.com/neo4j/neo4j/pull/5995)

Packaging:
* Fix a bug where `neo4j console` would mistakenly warn about file descriptor limits on OS X, fixing [#159](https://github.com/neo4j/neo4j/issues/159). [#6080](https://github.com/neo4j/neo4j/pull/6080)
* `neo4j stop` now prints "done" when it completes successfully. [#5949](https://github.com/neo4j/neo4j/pull/5949)

HA:
* Fix a bug where HA instances could not join a cluster because they in certain cases could not resolve the addresses of other members of the cluster. [#5869](https://github.com/neo4j/neo4j/pull/5869) [#5930](https://github.com/neo4j/neo4j/pull/5930) [#5932](https://github.com/neo4j/neo4j/pull/5932)
* Add a `fixed_asc` option for the `ha.tx_push_strategy` that makes HA failover a little more deterministic in which instance becomes the new master. [#5712](https://github.com/neo4j/neo4j/pull/5712)
* Fix a bug that could cause slaves to never re-plan queries, regardless of how many commits and data changes they accept, which in turn could lead to bad query plans and slow Cypher execution. [#5935](https://github.com/neo4j/neo4j/pull/5935)
* Improve cluster stability by making all logging in time-critical threads asynchronous and wait-free, and also by removing some unnecessary logging. [#5629](https://github.com/neo4j/neo4j/pull/5629)
* Fix a problem where a master switch could put slave instances in a state, where they never re-planned queries. This could lead to slow query execution on the slave instances, due to bad execution plans. [#5935](https://github.com/neo4j/neo4j/pull/5935)
* Fix a problem where internal transaction pools would incorrectly hold on to the defunct lock manager from the previous epoch after a master switch, which would then cause arbitrary future transactions to fail with a "MasterClient214 could not connect" ComException. [#6075](https://github.com/neo4j/neo4j/pull/6075)
* Fix numerous cases where the internal ComException could bubble out to user-land. We now throw more user-friendly exceptions instead, typically TransientTransactionFailureException. [#6102](https://github.com/neo4j/neo4j/pull/6102) [#6146](https://github.com/neo4j/neo4j/pull/6146)

### 2.3.1

###### Includes all changes from [[2.2.7|Neo4j-2.2-Enterprise-changelog#227]]

Browser:
* :help for new cypher commands (STARTS WITH, ENDS WITH, CONTAINS, DETACH DELETE)
* Adds tooltips to icons
* Adds references to query plans

Cypher:
* Allow exists() to accept maps, enabling IS NOT NULL to work with LOAD CSV
* Specifying `planner=cost` now gives the correct cost-based planner (IDP)
* Fixes a bug where `MERGE` would create duplicate relationships if it had an array property
* Functions `toInt()` and `toFloat()` will now accept arguments of type `CTNumber`
* Fixes #5779 - false positive warnings about Cartesian products
* Fixes #5745 - inability to `ORDER BY` boolean properties

Kernel:
* Fixes issue where exception would be thrown when trying to list relationships for dense node w/o any relationships left.
* Fixes issue starting BatchInserter when run in enterprise edition.

Packaging:
* Adds more PowerShell scripts to common Neo4j Server tasks.

Cluster:
* Fixes issue where temporarily failed instance would, when it came back, pass around invalid suspicions potentially resulting in more instabilities

HA:
* Fixes issue where master could wait an unnecessarily long time to switch to master once it get elected as master. This fix should reduce
  observed windows of cluster being temporarily without master.
* Fixes a race condition where voting would fail if there was a concurrent role switch happening.

### 2.3.0

###### Includes all changes from [[2.2.6|Neo4j-2.2-Enterprise-changelog#226]]

Cypher:
* Fixes #5653 - Reverted eagerness changes

### 2.3.0-RC1

###### Includes all changes from [[2.2.6|Neo4j-2.2-Enterprise-changelog#226]]

Browser:
* New drawer for :config settings
* :play remote guides
* Handle 403 responses from server
* Add config to control outgoing connections
  (feature only active in Enterprise Edition)

Consistency-checker:
* Redesign of record access pattern and added parallelization for faster and more scalable
  consistency checker. The previous behaviour can still be had by adding --experimental=false

Cypher:
* Fixed a MergeInto bug so that the direction of the relationship is considered when creating relationships
* Generates a warning when a plan using LOAD CSV uses MATCH or MERGE on a large label without an index
* Generates a warning when a plan using LOAD CSV also contains an EagerPipe
* Introduce STARTS WITH, ENDS WITH and CONTAINS
* ShortestPath no longer has a max limit of 15 steps
* Generates a warning when using shortestPath without supplying an upper limit
* Removes eagerness from query execution plans in cases where it is not necessary
* CREATE from lists is now deprecated
* Will now allow literals to be placed on the left-hand side of an inequality predicate also when using an index
* MergeInto will now properly take direction into account when creating relationships

Import-tool:
* Prints help information if no arguments were given to the import tool.
* Root cause like stack traces are printed for unexpected errors, regardless of the value of
  --stacktrace that user supplied. That option still controls whether or not stack traces should
  be printed for common errors, which are usually accompanied a more descriptive explanation.
* Includes meta data about the store and stored transactions in diagnostics logging during startup.

Kernel:
* Change the default `dbms.pagecache.memory` setting from 75% to 50% of free system memory after the JVM heap.
* Fix a bug that caused an incorrect page cache size to be reported when the `dump_configuration` setting was enabled.
* Store files no longer have trailers in the end. They were an old artifact of how neo4j used to determine
  version of store and whether or not there was a clean shutdown. Now there are other mechanisms doing both those checks.

Server:
* Client and transient errors cause transactions to be rolled back immediately,
  instead of merely be marked as failed with the purpose to fail the upcoming commit.
  This has a more expected behaviour to the user.

Packaging:
* Neo4j console does not fork a subprocess on Linux, enabling easier process management
* Resolved Github Issue #5531: Added aliases for Host and Port.  This stops the
  java command accidentally have multiple arguments on the command line e.g. -port 1337 -port 1337
* Resolved Github Issue #5533: Added text in the example to explicitly state that the
  Windows Service had already been installed
* Resolved Github Issue #5536: Added link documentation about the NEO4J_HOME variable
  in the online manual

Cluster:
* Force elect a demoted node if it is the only option. This happens predominantly in clusters where
  some members are slave-only.
* Protocol change: payload length is an int (change from byte) to cope with longer messages.
* No longer logs heartbeat messages since logging may incur I/O waits, which in extension may
  have an instance appear unavailable with the consequence that master switch happens.

HA:
* Fixes an issue where an error during store copy from master might result in instance being
  forever unable to join cluster until manually restarted.

Metrics:
* Initial version. Cap capture bsic JVM/memory metric, network and transaction metrics and feed
  to consumers like Graphite, Ganglia or CSV.

Query-logging:
* Adds configuration option for rotating the query log:
  - dbms.querylog.rotation.threshold: Specifies at which file size the query log will auto-rotate
  - dbms.querylog.max_archives: Specifies maximum number of history files to keep

Enterprise:
* Add a metrics component to Neo4j Enterprise Edition, which can be configured to export metrics to Graphite, Ganglia and CSV files.

### 2.3.0-M03

###### Includes all changes from [[2.2.5|Neo4j-2.2-Enterprise-changelog#225]]

Cluster:
* Fixes bad assumption about all messages containing instance ID
* No longer resolves hostnames into IPs. This should help in data center installations where a hostname might resolve into different IPs depending on which center the server is running in

Cypher:
* Allow arbitrary expressions for URL in LOAD CSV
* Support for using compressed data with LOAD CSV
* Added reverse function for reversing strings
* Unfulfillable index hints (e.g. on non-existing indices) will now produce a warning or throw an error as configured
* Now supports dynamic property lookup (f.e. using n['property'])
* Usage of bare node patterns is now deprecated
* Range queries can now be solved using index seeks
* Prefer size() over length() for collections and pattern predicates
* Accept lower case 'e' in cypher exponent double literals
* Added support for join hints: USING JOIN ON n
* Added "DETACH DELETE" to Cypher
* Fixes a bug where input positions could become wrong on Windows platforms
* The compiler is now preloaded on db startup, minimizing delay of initial query
* Triadic selection is now supported
* Function exists() can now make use of index scans
* LIMIT now properly influence planning costs
* Generates a warning when dynamic property lookup makes index plans impossible
* New constraint type: property existence for nodes and relationships
* Inequality predicates can now be chained on the form 0 < n.prop < 10
* LIKE and ILIKE has been removed
* ShortestPath should now return paths that fulfil any predicates enforced upon it
* The str() function is now deprecated
* Cypher queries will no longer be logged in messages.log

Graph-algo:
* Correctness fixes to Dijkstra regarding floating point precision, which can now be supplied by user
* Optimizations to Dijkstra where it didn't terminate as soon as it could have
* Introducing bidirectional Dijkstra algorithm which often out-performs monodirectional Dijkstra
* Shortest path algorithm supports result Path filtering

HA:
* Given ongoing transactions a bit of time (10 seconds default) to complete before making a required role switch

IO:
* Adds commons-lang3 dependency
* Uses vectored I/O for better throughput for flushing pages to underlying storage

Kernel:
* Introducing cursors in Kernel API. Cursors will allow for less garbage (objects) created and more efficient usage of PageCursors
* Status codes of the 'transient' classification now cause transactions to be rolled back. This resolves several
  outstanding issues where deadlocks, network errors and other similar problems required clients to manually roll back
  transactions. Only ClientError and ClientNotification classified status codes leave open transactions running.
* Adds checkpoints to the log, decoupled from log rotation. This allows for asynchronous flushing of the page cache
  down to storage, resulting in short-to-no pauses for write transactions that would previously occur around log rotation.
* Adds PropertyContainer#getAllProperties(), returning a Map<String,Object> of all properties as a more convenient
  and more performant way of getting all properties of a Node or Relationship.

Packaging:
* Adds a Windows PowerShell for managing a Neo4j server

Browser:
* Display cypher warnings in editor gutter
* In database drawer: display only labels and rel types in use
* Fetch labels / rel types / propertykeys at interval
* On EXPLAIN and PROFILE frames, show cypher warnings view if warnings exists
* Deprecate webadmin
* When disconnected from database, check for connection every two seconds
* Show server edition on :play start frame

### 2.3.0-M02

###### Includes all changes from [[2.2.2|Neo4j-2.2-Enterprise-changelog#222]]

Cypher:
* Removed support for Cypher version 2.0 and 2.1, as announced
* Produces error or warning if a query cannot be solved using the specified planner
* Switched to using a new planner based on Iterative Dynamic Programming (IDP)
* Switched to using Scala 2.11
* Cypher now supports two new operators for string pattern matching: LIKE and ILIKE
* It is now possible to escape '_' and '%' in string literals using backslash (for use with LIKE)
* Specifying a default Cypher planner in the settings now only applies to the default language version / parser

Consistency Checker:
* Consistency Checker now has an additional check for node label id arrays that are not sorted

Shell:
* Print warnings and/or errors (as configured) from Cypher

Browser:
* Code view of Cypher request frames. It displays info about the frame requests
  made to the REST API.

### 2.3.0-M01

###### Includes all changes from [[2.2.1|Neo4j-2.2-Enterprise-changelog#221]]

Cypher:
* Added new warning mechanism. The first supported warning is generated for queries that contain a potentially
  unintended catesian product
* Cypher may now use full index scans to solve queries containing has(n.prop) if apropriate

Server:
* User has ability to configure jettys max header sizes with added configuration options:
    - org.neo4j.server.webserver.max.request.header
    - org.neo4j.server.webserver.max.response.header

Kernel:
* Object cache (i.e. node/relationship/property data cached as java objects in heap) has been removed.
  This reduces heap usage as well as code complexity, while for most use cases maintaining or
  surpassing performance levels of 2.2.x. The following settings have been removed:
    - cache_type
    - node_cache_size
    - relationship_cache_size
    - node_cache_array_fraction
    - relationship_cache_array_fraction
    - cache.memory_ratio
    - high_performance_cache_min_log_interval
* When setting properties on node/relationship existing property record chain is scanned for room
  to fit the new property before creating a new property record. This will have writes pay
  a small cost, but benefit readers as the property store will be more dense.

Import tool:
* Added ability to skip duplicate nodes, i.e. multiple nodes with the same ID in the same id space.
  Maximum total number of bad entries (nodes and relationships) during an import is still controlled
  using --bad-tolerance=<max bad entries>. Skipping of bad relationships/nodes can be enabled/disabled
  individually with --skip-duplicate-nodes and --skip-bad-relationships.

Harness:
* Expose GraphDatabaseService to be used in assertions
* Support fixtures based on `Function<GraphDatabaseService,Void>`
* Support running `Neo4jRule`/`TestServerBuilder` with an existing database