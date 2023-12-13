
## 4.3.24


### Browser

- Fix plan view for DbHits over 32 bit integer max
- Handle more database states
- Expand completion detail by default
- Ensure sso access token is always refreshed on expiry
- SSO papercuts (more logs & make downloading them easier)
- Fix bug where :auto hint would not show
- fix bug where metadata was incorrectly formated
- Gracefully handle when some databases are unavailable
- Faster bootup & better connection handling
- improve sysinfo frame consistency
- Debug connectivity touch ups 
- prevent briefly storing credentials before reading setting
- Add codes to frame notifications
- Add :debug-connectivity frame to help debugging bolt connections
- fix bug where plan view downloads got very low resolution
- Align text table display of nodes with cypher shell
- Update driver to 5.3.0
- Bugfix - :auto didn't handle newlines 
- Ensure lost connection doesn't break browser
- Bugfix: role cluster role incorrectly reported as leader
- Allow setting parameters on composite databases
- Add neo4j trial banners
- Clear metadata on switching database
- show alias name in database selector
- Fix relationship stylings not getting applied 
- Fix indent formatting in nested objects
- Handle connections to composite databases
- Fix performance issue with browser background metadata for rbac users
- Fix bug where email was not supported as a username in :server user list
- Update driver

### Docker

- replaced gosu with su-exec for better security traceability
- Bugfix where neo4j.conf without a trailing new line would get `NEO4J_PLUGINS` settings wrongly appended causing startup failure.
- The `streams` plugin was erroneously listed as being a supported plugin in 5.x versions. This has been removed from 5.x docker source (the plugin integration remains in 4.4 and earlier images).
- updated debian base image to bookworm-slim
- Added new docker image based on redhat/ubi8-minimal
- Added neo4j-admin report functionality to 5.x and 4.4 images.
- Fixed 5.x bug where requesting `apoc` plugin actually installs `apoc-core`. Also added `apoc-core` as optional plugin.
- Add docker healthcheck
- JVM additional configuration set by environment variable will now stop overriding default jvm configurations.
- Invalid NEO4J_PLUGINS values now produces a helpful error message.

    For example:
    `NEO4J_PLUGINS='["gds"]'` will now return:
    
    ```
    "gds" is not a known Neo4j plugin. Options are:
    apoc
    apoc-core
    bloom
    graph-algorithms
    graph-data-science
    graphql
    n10s
    streams
    ```
- Docker now allows users to accept an evaluation license if they do not have a commercial license.

## 4.3.23


### Kernel

- Bump jettison to 1.5.3

### Cypher

- Introduced eagerness for overlap between writing a property and property function reads.
- Fixing security issues

### Security

- Bump netty to 4.1.86.Final

### Browser

- Fix sysinfo depending on setting missing in 5.0
- Improve messaging around startup of newly created database
- fix northwind data not loading properly due to https redirect
- support connecting to cluster members missing default database

### Docker

- Docker image will warn if password length is less than 8 characters before attempting to start Neo4j database.

## 4.3.22


### Cypher

- Fixed a bug where an updating query might get stuck in an infinite loop during planning.

### Clustering

- Upgrade jackson to 2.13.4 and jackson-databind to 2.13.4.2 to address vulnerabilities GHSA-jjjh-jjxp-wpff and GHSA-rgv9-q543-rqg4

### Misc

- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939
## 4.3.21

### Apoc
Updates Apoc dependencies so that transitive dependency to commons-text does not get flagged as problematic for CVE-2022-42889. Fix bug in csv loader allowing quoted delimiters


## 4.3.20


### Kernel

- Bump commons-text 1.9 -> 1.10.0 so as to address CVE-2022-42889

### Cypher

- Fix a bug in pipelined runtime that can cause incorrect row ordering in queries that leverage order and contain an aggregation.
- Upgraded Apache Shiro from 1.9.1 to 1.10.0

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.

### Misc

- Various security fixes

    
    cherry-pick: https://github.com/neo-technology/neo4j/pull/16569

## 4.3.19


### Kernel

- Fix node degree calculation when relationships are removed in the same transaction

### Cypher

- Fixes a problem with `NullPointerException`s in MultiNodeIndexSeek. For example in certain queries with MultiNodeIndex seek under a limit.
- Update the list of valid timezones to include `Europe/Kyiv`, as per IANA 2020b.
- Fix bug in pipelined runtime where some queries using AssertingMultiNodeIndexSeekOperator would fail incorrectly with `Merge did not find a matching node...`. For example in queries like `UNWIND [0,1] AS id MERGE (n:A:B {id: id})`, if there is a uniqueness constraint on the id property for both A and B labels.
- Fix bug in pipelined runtime where AssertingMultiNodeIndexSeekOperator failed to perform locking index seeks. This could lead to failures when running concurrent transactions in queries like `MERGE (n:A:B {id: x})` when we have a uniqueness constraint on id for both labels A and B.

### Browser

- Touch up guides ✨styling✨
- Fix cluster detection on neo4j 4.3+
- Fix bug with incorrect version number & add git hash to overview in stand-alone deployment
- Zoom to cursor on scroll in visualization
- Make sure editor displays full database name
- Zoom graph to fit after initial visualization animation
- Clear credentials in connection form on disconnect
- Update :help articles on INDEX & CONSTRAINT
- Fix credential timeout without initial user interaction
- Fix links not being blue and not being highlighted in the sidebar

## 4.3.18


### Cypher

- code review and more accurate documentation of the Traversal API

## 4.3.17


### Kernel

- Upgrade bouncycastle dependency to 1.69

### Cypher

- Added rewriter for shortestPath and allShortestPaths with fixed length relationships to instead have a variable length of one [r*1..1].
- Adds blocklist of ip addresses for cypher's outbound http requests

### Security

- Upgraded jetty to v9.4.48 in order to mitigate CVE-2022-2047 and CVE-2022-2048

### Causal Clustering

- Modified the routing table algorithm to deliver the routing for the home database when no databaseName is provided.

## 4.3.16


### Cypher

- Logical plans where the same variable is introduced in multiple leaves can cause trouble with inserting eager, which might make the query end up with incorrect results. Before this fix we assumed that a variable was stable as long as it was stable on one leaf. Fix: A variable should be considered unstable if it is both unstable and stable. Fixes github issue https://github.com/neo4j/neo4j/issues/12878

### Browser

- Modernize background queries & remove use of deprectated syntax
- Always send transaction metadata on cypher queries
- Read cluster role from SHOW DATABASES rather than deprecated dbms.cluster.role
- Make sure proper metadata is passed along with queries
- Handle upcoming setting renames in neo4j 5.0
- Fix PNG exports font
- Use SHOW TRANSACTIONS instead of dbms.listQueries in :queries
- Re-add metrics for successful queries
- (*) in property panel now shows node count, rather than total label count 
- Add url param to preselect in connect frame

### Docker

- Change base image to eclipse temurin JRE not JDK. The JDK is overkill and could introduce unnecessary security issues.



## 4.3.15


### Kernel

- Fixes a bug where nodes not having the required property for a node key constraint could be created during the creation of the constraint. They would silently violate the constraint and leave the database with a non-fulfilled node key constraint

### Cypher

- Fix bug in Reduce Expressions and List comprehensions hiding variables that should be in scope https://github.com/neo4j/neo4j/issues/12868
- Upgrade Apache Shiro from `1.8.0` to `1.9.1`. This version includes fixes for `CVE-2022-32532`.
- Fix bug where, when there are two indexes on the same property, the planner would sometimes try to get a value from an index that doesn't support it

### Browser

- Modernize background queries & remove use of deprectated syntax
- Always send transaction metadata on cypher queries
- Read cluster role from SHOW DATABASES rather than deprecated dbms.cluster.role
- Make sure proper metadata is passed along with queries
- Handle upcoming setting renames in neo4j 5.0
- Fix PNG exports font
- Use SHOW TRANSACTIONS instead of dbms.listQueries in :queries
- Re-add metrics for successful queries
- (*) in property panel now shows node count, rather than total label count 
- Add url param to preselect in connect frame

### Docker

- Redhat are no longer supporting or updating the `openjdk` docker images that we use as base images. This means there will no longer be security updates to `openjdk` images after July 2022. 

    - https://github.com/docker-library/openjdk/issues/505
    - https://github.com/docker-library/docs/pull/2162
    
    Switching Docker base image to [eclipse-temurin AdoptOpenJDK java](https://hub.docker.com/_/eclipse-temurin) built on top of `debian:bullseye-slim`.

### Misc

- Changed neo4j.service behaviour to stop neo4j getting stuck in an endless restart loop when neo4j consistently errors on startup (for example if the neo4j.conf is misconfigured).
- Fixed an edge case where a None.get exception was thrown when referencing a fabric graph inside a subquery, Github issue: https://github.com/neo4j/neo4j/issues/12886
- OuterHashJoin gives wrong result if the joining nodes are from the outer apply. Fix: OuterHashJoin can only join on nodes which are introduced in the leaves of OuterHashJoin. Fixes github issue https://github.com/neo4j/neo4j/issues/12831

## 4.3.14


### Kernel

- Fixes a bug in import to `high_limit` format where an interrupted import could fail on being resumed with `Illegal secondary record reference`
- Closing relevant CSV metrics writers when database is shut down
- Fixes an importer issue where looking up an ID where there were multiple equal in different groups may result in ArrayIndexOutOfBoundsException.

### Cypher

- Fix potential `Expected as string value 'substring', but got NO_VALUE'`

    error when the output of `reduce` is used as input to another function.
- Github issue: neo4j/neo4j#12887, fix an issue with `ltrim`, `rtrim`, and `trim`.
- Fixed `Comparison method violates its general contract` error during planning.
- Fixed rare bug where self reference in equality (´WHERE n:L AND n.p = (n.p = n.p)´) caused stackoverflow error.
- Cypher now supports relationship type expressions like MATCH ()-[r:!A&!B]->().

### Causal Clustering

- Fixing that a database can get stuck in store copying if it is stopped during store copy.

### Browser

- Export plan txt and make download dropdown context dependent
- Set SSO as default if sso providers were present - NOTE only supported from Neo4j 4.4.
- Fix bug causing autocomplete to no longer work

### Misc

- Fixed security issue with the HTTP Transactional API.

## 4.3.13


### Browser

- Export plan txt and make download dropdown context dependent
- Set SSO as default if sso providers were present - NOTE only supported from Neo4j 4.4.
- Fix bug causing autocomplete to no longer work

## 4.3.12


### Kernel

- Much faster rebuild of relationship group degrees store
- Token index files are excluded from file watching
- `neo4j-admin import` respects `dbms.logs.debug.format` setting

### Cypher

- Map Factory timezone to UTC
- Fix a rare bug where the output rows of some queries would be unordered, even though an ORDER BY had been correctly placed, see: https://github.com/neo4j/neo4j/issues/12840
- Fix bug where you could get an error message like `Cannot put key x before first key y`, for example in queries using `SelectOrSemiApply` or `ConditionalApply` and `Limit`.
- Fixed a bug where matching on the same variable multiple times would trigger an exception during planning or produce incorrect results.
- Use lists that are stored in properties as input to toIntegerList
- Usages of GetDegree wasn't obvious in the plan description. Now instead

    of `size([pattern])` usages of GetDegree will be rendered with `getDegree([pattern])`.
- Before this change, pattern expressions in boolean contexts were marked as deprecated. This deprecation was removed.

### Security

- Update `jackson-databind` from `2.12.6` to `2.13.2.2` (and thus also `com.fasterxml.jackson.*` from `2.12.6` to `2.13.2`), to address [CVE-2020-36518](https://nvd.nist.gov/vuln/detail/CVE-2020-36518)

### Browser

- Upgrade to D3 v7
- Show hint about :auto on CALL {...} IN TRANSACTIONS
- Add missing 4.4 keywords
- Upgrade query plan view to D3 v7
- Reduce icon size to avoid scroll on single line values in table
- Display clustering data in :sysinfo frame again
- Enable setting :params on multiple lines 
- Use shift, cmd or ctrl as mod key for wheel zoom
- Add zoom to fit button
- Bump driver to 4.4.2
- Zoom mod key info message
- Debounce writing to localstorage to improve performance 
- Remove hard limit of 1000 nodes for visualisation
- Params template on missing paramters errors
- Make max record setting user configurable
- Handle null values in graph viz
- Remove listConfig call in sys info frame causing error for non admins
- Improve causal cluster detection


## 4.3.11


### Kernel

- Fixes a bug in `neo4j-admin report` command where using the `heap` classifier would make the command fail with `Error: Failed to write heapdump.hprof`

### Cypher

- Fix a memory leak of the runtime transactional context into the query plan cache
- Update java driver to 4.3.7
- Fix bug in aggregations with LIMIT where query would fail with an array copy out of bounds error.
- Fix cache properties invalidation when row does not match the predicate in optional expand
- Fix error of the kind `arraycopy: last source index 1 out of bounds for long[0]`

    which could occur when a CartesianProduct was planned under a NestedPlanExpression in
    pipelined runtime.
- Remove support for `US/Pacific-New` timezone. Existing values that use unsupported timezone will be interpreted as `US/Pacific`

### Packaging

- Added `licenses` folder at `/var/lib/neo4j/licenses` in deb and rpm installers for consistency with documentation and tar.gz installation.

### Security

- Fix an issue where ExpandInto can call get degrees on a dense node when DENY privileges are present. This causes a large amount of unnecessary permissions checks to occur.

### Causal Clustering

- Improve how long a booting node can be leader to a database before being available to process transactions by transferring leadership sooner.

### Browser

- Upgrade to D3 v7
- Show hint about :auto on CALL {...} IN TRANSACTIONS
- Add missing 4.4 keywords
- Upgrade query plan view to D3 v7
- Reduce icon size to avoid scroll on single line values in table
- Display clustering data in :sysinfo frame again
- Enable setting :params on multiple lines 
- Use shift, cmd or ctrl as mod key for wheel zoom
- Add zoom to fit button
- Bump driver to 4.4.2
- Zoom mod key info message
- Debounce writing to localstorage to improve performance 
- Remove hard limit of 1000 nodes for visualisation
- Params template on missing paramters errors
- Make max record setting user configurable
- Handle null values in graph viz
- Improve causal cluster detection

### Misc

- Update netty to 4.1.73.Final to address CVE-2021-43797. Whilst the affected code is not used, this will prevent it from incorrectly flagging it in security scanning tools.

## 4.3.10


### Kernel

- Update Log4j to 2.17 to address CVE-2021-45105
- Fixes an issue where trailing spaces on `dbms.jvm.additional` configurations could cause neo4j not to start
- Update Log4j to 2.17.1 to address CVE-2021-44832

### Cypher

- Fix a bug where, in rare cases, reusing a variable that had previously been used as a path variable would fail during planning.
- Fix a bug that could trigger a null pointer exception in the slotted and pipelined runtimes for certain query plans where an `OPTIONAL MATCH` with a predicate containing `OR` was planned with a `Union` operator.
- Fix a bug where, in rare cases, matching with an optional match on the same thing as a preceding match would fail during planning.
- Fix a bug where errors could be masked when using IS NULL or IS NOT NULL

### Security

- During a rolling upgrade from 4.1 or earlier, roles don't have the privilege required to execute UDFs.

    These privileges are added to the PUBLIC role after the upgrade is done, but not during compatibility mode.
    
    This is the error when trying to execute a UDF:
    
    ```
    Executing a user defined function is not allowed for user 'XXX' with roles [PUBLIC, architect].
    ```
    
    This privilege is now in the list of temporary privileges which take effect during upgrades.

## 4.3.9


### Kernel

- Update Log4j to 2.16.0 CVE-2021-45046

### Cypher

- Fixed a bug where using values returned from a procedure would cause a type error like `Type mismatch: expected Float, Integer or Duration but was Number`.

## 4.3.8


### Kernel

- `neo4j stop` now accepts `--expand-commands`
- Fix bolt connections to respect dynamic setting of `dbms.transaction.timeout`
- Fix false-positive "Potential direct memory leak"
- `neo4j-admin import` does not accept any existing database (even empty ones). Supply `--force` to remove any files prior to import
- CSV Import: add support for array data types `point[]`, `date[]`, `time[]`, `datetime[]`, `localtime[]`, `localdatetime[]`, `duration[]`
- Fixes an issue where under very specific circumstances an upgraded database could get into a state where it had a chance to assign non-unique transaction IDs to committing transactions
- Update Log4j to 2.15.0 to address CVE-2021-44228

### Cypher

- Update driver version to 4.3.5
- Update driver version to 4.3.6
- Bug fix: Neo4j now also accepts datetime expressions including an offset of times immediately after switching from summer time to winter time.
- Fix unnecessary `Eager` planned between `MATCH` and `MERGE` on different labels.
- Fix bug where planner would fail to find a sorted plan to fulfil order on two variables including aggregation, which would result in issuing an "Expected a sorted plan" error.

### Browser

- Fix :auto for multistatement queries
- Ensure maxframes setting is respected
- Fix bug where relationship type styling was not applied in sidebar and properties view
- Limit initial maximum number of items shown in properties view (when large numbers of properties)
- Support for Neo4j 4.4 SSO, including discovery and refresh tokens
- Fix issue where fullscreen change didn't cause re-render
- Add count to labels/relationship types in the node properties overview 
- Update neo4j driver to 4.4.0
- Animate opening/closing of properties view
- Truncate really long values in properties view
- Store remote guides in Local Storage
- Show current manuals instead of old if not connected to server
- Fix change log badge/notification doesn't appear until sidebar is opened
- Support new alias feature from neo4j 4.4
- Add brackets around array type in properties view

## 4.3.7


### Kernel

- Fixes an overflow issue for Duration properties where specific values could lead to failed transactions or transaction log corruption.
- Fixes a bug in consistency checking of fulltext indexes, where inconsistencies looking like 

    `This node was not found in the expected index.
    Node[...]
    Inconsistent with: Index( id=*, name=*, type='GENERAL FULLTEXT', schema=*, indexProvider='fulltext-1.0' ) []`
    can be reported even though the index is usable. The bug is present from version 4.3.4.
- Fixes another issue where a created node/relationship with several properties, which was also indexed (on at least one of the properties) and later deleted within the same transaction, would still be found by an index lookup after it was deleted.

### Cypher

- Fix an issue where relationship traversal cursors could be improperly reused with the ExpandInto operator in pipelined runtime
- Fix issue hanging queries in queries with MERGE followed by cardinality increasing operations.

### Causal Clustering

- 4.3 Remove Leader selection log spam

### Browser

- Updated the guides' sidebar
- Properly normalize duration values
- New Node Properties Panel
- Make sure we always run :server connect when there's no connection
- Rework product analytics consent

## 4.3.6


### Kernel

- Fixes an issue where a created node/relationship, which was also indexed and later deleted within the same transaction, would still be found by an index lookup after it was deleted.
- Fixes an issue where `neo4j-admin` passed arguments in @<file> that contained a large amount of arguments (e.g for import)

### Cypher

- Fix incorrect page hit count in query log
- Fixes a bug in node index seek on a unique property in write queries. For example `MATCH (n:Node) WHERE n.unique IN ['does not exist', 'exists'] DELETE DETACH n` would fail to delete nodes if there is a unique constraint on `unique` and at least one predicate does not match any nodes.
- Don't plan NodeHashJoin for argument variable

### Causal Clustering

- Fixes an issue where IDs of deleted records would be reused quickly enough so that transactions on other cluster members might observe a record reused while reading its surrounding records
- Fix status endpoint and metric `millisSinceLastLeaderMessage` bug where an isolated node would think that it was receiving messages from a leader.

### Browser

- Include pathname in redirect to fix SSO

### Misc

- 4.3 Structured Logging for HTTP request log
- Fix bug where certain adjacent SET clauses containing property reads (e.g. `SET n.prop = n.prop + 1`) could yield the wrong result.

## 4.3.5


### Kernel

- fixes an issue where declaring multiple jvm arguments on one dbms.jvm.additional (e.g in docker) would be parsed incorrectly

    cherry-pick: #12232
- prevent instances from taking database leaderships during instance startup, which may cause temporary write unavailability.

### Cypher

- Fix an issue where SHOW DATABASES would fail on a system database follower for external users by planning DBMS procedures as read-only.

### Browser

- Include pathname in redirect to fix SSO

## 4.3.4


### Kernel

- Enable `ids_in_use.relationship_type` metric by default. The metric was turned off as default by mistake with the introduction of the `metrics.filter` setting.
- Bump zstd-jni to 1.4.9-5
- Fixes an issue where some quoted values in the neo4j.conf file could be incorrectly handled which could lead to neo4j not starting
- Fixes issues with ID reuse where reusable IDs sometimes weren't prioritized during concurrent ID allocation and where allocating new IDs would happen instead, increasing the store file sizes unnecessarily.
- Removes log4j from classpath to avoid version conflicts.
- Fixes an issue where `neo4j-admin copy` would not complete if there were "enough" deleted node records from the source database. The copy would hang in sorting the sourceDbNodeId --> targetDbNodeId data structure.
- Fixes a bug in consistency checker for composite node indexes with lucene+native-3.0 index provider. Consistency checker reported index inconsistencies for all entries in the index even though the values were correctly indexed.
- Fixes a bug in consistency checker for indexes backing constraints. Consistency checker could in some rare cases report inconsistencies for an index backing a constraint even though the index was consistent.

    The inconsistency would be for node 0 and look something like this:
    ERROR There is another node in the unique index with the same property value(s).
    Node[0, ...]
    Inconsistent with: Index( ... ) null 0
- Fixes a `NullPointerException` which sometimes occurred when trying to resume an import
- Update windows service setting with update-service command
- Fixes an issue where databases with a read-only workload were unable to take backups after upgrade
- Fixes a bug in consistency checker where it could miss reporting inconsistencies in an index backing a constraint when running on limited memory.

### Cypher

- Fix memory problem for queries using OPTIONAL EXPAND and SKIP LIMIT
- Fix error from query using OPTIONAL MATCH and predicate with a pattern expression, Github issue: neo4j/neo4j#12757
- Fix bug causing incorrect order of rows through a union subquery with pipelined runtime. Github issue: neo4j/neo4j#12760
- Avoid `long overflow` for queries like `RETURN duration({years: 293})`
- Fix wrong result in PIPELINED runtime for some cases of OPTIONAL MATCH
- Fixed a bug where using `exists()` in a `UNION` query might fail with `Variable not defined` error.
- Upgrade to Apache Shiro 1.8.0
- Fix an instance where too many nodes were created
- Fix a bug where a LOAD CSV periodic commit query run with pipelined runtime could throw a `ConcurrentModificationException`.
- Fixed a bug where using `length()` in `CYPHER 3.5` mode through Fabric would result in an error.
- Fix bug where certain SET clauses containing property reads (e.g. SET n.prop = m.prop) could yield the wrong result.
- fix issue with triadic selection in pipelined runtime
- Fixes a bug where queries like `MATCH (a:A) RETURN count(a.prop)` would return the wrong results if there is a uniqueness constraint on label `A` and property `prop`.

### Causal Clustering

- Constraint tx size in replica only cluster
- Transform all hostname characters to lower case
- No external extensions (like apoc) will be loaded during temporary database creation in clusters.
- Fix leak in the network code that could occur for some message sizes.

### Browser

- Include pathname in redirect to fix SSO

### Misc

- Update jetty to address CVE-2021-34429
- Update netty to address CVE-2021-37136 and CVE-2021-37137

## 4.3.3


### Kernel

- Fulltext indexes don't block cluster catchup process in readonly mode
- Fixes a bug where `neo4j console` would incorrectly report non-zero exit code on clean shutdown
- Preserve node ids in neo4j copy by default
- Add `--compact-node-store` to copy command
- Fixes an issue with ID mappings in import/store-copy which could result in incomplete sorting in larger data sets.
- Adds ability to further limit amount of memory allocated by the consistency checker. By default 90% of available memory is used.
- Bump commons compress to 1.21

### Cypher

- Fix bug where matching on self-loop patterns would yield incorrect results 
- extract operators from double definition in parser
- Nullpointer exception was thrown when using MERGE with null property when a node

    key constraint was present
- * When performing an `OPTIONAL MATCH`, when returning distinct results (whether in the context of an aggregation or not), the results would be wrong. This could happen regardless of whether the query starts with the `OPTIONAL MATCH` or not. An example query that returned wrong results is: `OPTIONAL MATCH (a:A)-[:KNOWS]->(b:B) RETURN count(DISTINCT a) AS count`. This has been fixed.

    * When performing an `OPTIONAL MATCH` with 2 or more relationships of different relationship types, when returning DISTINCT results (whether in the context of an aggregation or not), the results could be wrong. An example query that returned wrong results is: `OPTIONAL MATCH (a)-[r:R]->(b)-[r2:R2]->(c) RETURN count(DISTINCT a) as count`. This has been fixed.
- Fix bug where you could get an error message like `Cannot put key 14 before first key 21`

    for queries using nested FOREACH and MERGE.
- Update to driver 4.3.4
- Allow to call length() with strings and lists in CYPHER 3.5 mode
- Fix SHOW DATABASES for external users when run against a node which is not the system database leader. `dbms.database.state()` procedure also changed from type DBMS to READ

    cherry picks: #11503

### Browser

- Re-add populating main editor with cmd+click
- Improve styling of new sidebar guides
- Fix issue where sandbox showed "Connecting.." banner even when connected
- Frame UI updates including new frame button positions
- Fix graph visualization performance issues for nodes with long captions
- Bump driver to 4.3.1
- Focus reusable editor on edit

### Misc

- allow string endings for unsigned decimal integers
- Correct security log entries which were not appearing correctly in the log output in the community edition.
## 4.3.2


### Kernel

- Fixing an issue where dropping a database and creating a new database with the same name could lead to the new database being unable to start
- Fix issue with relationship belonging to dense nodes in the high-limit format that could cause corruptions. This affects relationship types with ids larger than 65535.

### Cypher

- Fix bug where the error "Can't change a seen value" could occur when planning a nested plan expression on an Apply-plan. Github issue: neo4j/graphql#225
- Fix bug when counting multiple nodes with the same label.
- Handle query obfuscation of of double negatives, i.e., `-(-42)`
- Fix bug where queries that has a cartesian product of two node index seeks and IN/OR predicates can return incorrect property values and fail to honor query ordering.

### Browser

- Re-add populating main editor with cmd+click
- Improve styling of new sidebar guides
- Fix issue where sandbox showed "Connecting.." banner even when connected
- Frame UI updates including new frame button positions
- Fix graph visualization performance issues for nodes with long captions
- Bump driver to 4.3.1
- Focus reusable editor on edit

## 4.3.1


### Kernel

- Better handling of inconsistent property chains so that in the very unlikely event that a property record chain cannot be read properly a better failure will propagate to the user. It is also possible to delete entities with inconsistent property chains, at which point the entity's data will be logged to debug.log (only if user explicitly sets setting `dbms.log_inconsistent_data_deletion=true`.
- Bump commons-io
- Fixes a bug in consistency checker that prevented all node indexes from using the index checking variant designed for larger indexes.
- Fixes an issue where enterprise `fabric.graph.<name>.*` settings would log warnings and be ignored
- Fixes an issue with neo4j-admin that sometimes printed unnecessary stacktrace in console
- Fixes an issue that could prevent/slowdown lucene index drop

### Cypher

- Don't overflow on `--9223372036854775808`. Github issue: neo4j/neo4j#12726

### Causal Clustering

- Add neo4j-admin get-server-id
- Added cluster docker test RODirectoryDropDBTest to test recovery fromâ€¦
- Bump cluster state version

## 4.3.0


### Kernel

- Relaxed locking for relationship modifications on dense nodes
- New configuration option to have neo4j shutdown if it encounters an irrecoverable error in the database management system (dbms.panic.shutdown_on_panic). Default behaviour is NOT to shut down (as it was before).
- Server bootstrapping (including admin commands) functionality is reworked. Minor behavior changes are expected across platforms where they previously differed. Output text, error handling and undocumented features/behavior may have changed, including usage of some environment variables.
- Fixes an issue where an unexpected concurrent closing of a page cursor which was in the middle of doing page faulting might leave a latch unreleased, trapping all future cursors that wanted to look at that page.
- Core API: Create BTREE index on relationships and get indexes by relationship type
- Fixes issue specifying more complex regex patterns as CSV Input files to the importer.
- Through embedded API it is now possible to find relationships by relationship type.
- Allow cross-version copy in neo4j-admin copy
- Fixes an issue scanning records in high_limit format, where trying to read a record which happened to be a secondary unit would throw exception or read invalid data instead of observing it as unused
- Moved many feature toggles to be (internal and unsupported) settings instead:

    
     - -Dorg.neo4j.kernel.impl.newapi.DefaultCursors.trackCursors => unsupported.dbms.debug.track_cursor_close
     - -Dorg.neo4j.kernel.impl.newapi.DefaultCursors.recordCursorsTraces => unsupported.dbms.debug.trace_cursors
     - -Dorg.neo4j.kernel.impl.api.KernelStatement.trackStatements => unsupported.dbms.debug.track_tx_statement_close
     - -Dorg.neo4j.kernel.impl.api.KernelStatement.recordStatementsTraces => unsupported.dbms.debug.trace_tx_statement
     - -Dcom.neo4j.kernel.monitoring.tracing.VerbosePageCacheTracer.speedReportingThresholdSeconds => unsupported.dbms.debug.page_cache_tracer_speed_reporting_threshold
     - -Dorg.neo4j.kernel.impl.api.index.sampling.IndexSamplingController.log_recover_index_samples => unsupported.dbms.index.sampling.log_recovered_samples
     - -Dorg.neo4j.kernel.impl.api.index.sampling.IndexSamplingController.async_recover_index_samples => unsupported.dbms.index.sampling.async_recovery
     - -Dorg.neo4j.kernel.impl.api.index.sampling.IndexSamplingController.async_recover_index_samples_wait => unsupported.dbms.index.sampling.async_recovery_wait
     - -Dcom.neo4j.kernel.impl.enterprise.lock.forseti.DeadlockStrategies.strategy => unsupported.dbms.locks.forseti_deadlock_resolution_strategy
     - -Dorg.neo4j.kernel.recovery.Recovery.ignoreStoreId => unsupported.dbms.recovery.ignore_store_id_validation
     - -Dorg.neo4j.kernel.impl.api.KernelTransactionImplementation.heapGrabSize => unsupported.dbms.initial_transaction_heap_grab_size
     - -Dorg.neo4j.kernel.impl.api.KernelTransactionImplementation.Statistics.enableHeapAllocationTracking => unsupported.dbms.enable_transaction_heap_allocation_tracking
     - -Dorg.neo4j.internal.id.indexed.IndexedIdGenerator.strictlyPrioritizeFreelist => unsupported.dbms.strictly_prioritize_id_freelist
     - -Dorg.neo4j.kernel.impl.index.schema.BlockBasedIndexPopulator.mergeFactor => unsupported.dbms.index.populator_merge_factor
     - -Dorg.neo4j.kernel.impl.index.schema.BlockBasedIndexPopulator.blockSize => unsupported.dbms.index.populator_block_size
     - -Dorg.neo4j.kernel.api.impl.index.IndexWriterConfigs.max_buffered_docs => unsupported.dbms.index.lucene.writer_max_buffered_docs
     - -Dorg.neo4j.kernel.api.impl.index.IndexWriterConfigs.population_max_buffered_docs => unsupported.dbms.index.lucene.population_max_buffered_docs
     - -Dorg.neo4j.kernel.api.impl.index.IndexWriterConfigs.merge.factor => unsupported.dbms.index.lucene.merge_factor
     - -Dorg.neo4j.kernel.api.impl.index.IndexWriterConfigs.nocfs.ratio => unsupported.dbms.index.lucene.nocfs.ratio
     - -Dorg.neo4j.kernel.api.impl.index.IndexWriterConfigs.min.merge => unsupported.dbms.index.lucene.min_merge
     - -Dorg.neo4j.kernel.api.impl.index.IndexWriterConfigs.standard.ram.buffer.size => unsupported.dbms.index.lucene.standard_ram_buffer_size
     - -Dorg.neo4j.kernel.api.impl.index.IndexWriterConfigs.population.ram.buffer.size => unsupported.dbms.index.lucene.population_ram_buffer_size
     - -Dorg.neo4j.internal.id.indexed.LoggingIndexedIdGeneratorMonitor.enabled => unsupported.dbms.idgenerator.log.enabled
     - -Dorg.neo4j.internal.id.indexed.LoggingIndexedIdGeneratorMonitor.rotationThreshold => unsupported.dbms.idgenerator.log.rotation_threshold
     - -Dorg.neo4j.internal.id.indexed.LoggingIndexedIdGeneratorMonitor.pruneThreshold => unsupported.dbms.idgenerator.log.prune_threshold
     - -Dorg.neo4j.internal.index.label.TokenScanWriteMonitor.enabled => unsupported.dbms.tokenscan.log.enabled
     - -Dorg.neo4j.internal.index.label.TokenScanWriteMonitor.rotationThreshold => unsupported.dbms.tokenscan.log.rotation_threshold
     - -Dorg.neo4j.internal.index.label.TokenScanWriteMonitor.pruneThreshold => unsupported.dbms.tokenscan.log.prune_threshold
     - -Dorg.neo4j.bolt.transport.NettyServer.useEpoll => unsupported.dbms.bolt.netty_server_use_epoll
     - -Dorg.neo4j.bolt.transport.NettyServer.shutdownQuietPeriod => unsupported.dbms.bolt.netty_server_shutdown_quiet_period
     - -Dorg.neo4j.bolt.transport.NettyServer.shutdownTimeout => unsupported.dbms.bolt.netty_server_shutdown_timeout
     - -Dorg.neo4j.bolt.transport.pipeline.MessageAccumulator.mergeCumulator => unsupported.dbms.bolt.netty_message_merge_cumulator
     - -Dorg.neo4j.configuration.pagecache.ConfigurableIOBuffer.printAllocationException => unsupported.dbms.debug.print_page_buffer_allocation_trace
     - -Dorg.neo4j.kernel.impl.api.index.MultipleIndexPopulator.queue_threshold => unsupported.dbms.index.population_queue_threshold
     - -Dorg.neo4j.kernel.impl.api.index.MultipleIndexPopulator.batch_size => unsupported.dbms.index.population_scan_batch_size
     - -Dorg.neo4j.kernel.impl.api.index.MultipleIndexPopulator.batch_max_byte_size => unsupported.dbms.index.population_batch_max_byte_size
     - -Dorg.neo4j.kernel.impl.api.index.MultipleIndexPopulator.await_timeout_minutes => unsupported.dbms.index.population_await_timeout
     - -Dorg.neo4j.kernel.impl.api.index.MultipleIndexPopulator.print_debug => unsupported.dbms.index.population_print_debug
     - -Dorg.neo4j.fabric.FabricDatabaseManager.fabric_by_default => fabric.enabled_by_default
     - -Dorg.neo4j.configuration.Config.CommandEvaluationTimeout => unsupported.dbms.config.command_evaluation_timeout
     - -Dorg.neo4j.kernel.impl.transaction.state.storeview.DynamicIndexStoreView.use.label.index REMOVED
     - -Dorg.neo4j.graphdb.factory.module.id.IdContextFactory.safeIdBuffering REMOVED
     - -Dorg.neo4j.internal.recordstorage.NeoStoresDiagnostics.THROW_NEOSTORE_DIAGNOSTICS_ERRORS REMOVED
- Fixes a problematic use of posix_fallocate(3) that can lead to corruptions on some filesystems.
- Fixes an upgrade issue to high_limit format where some secondary unit record IDs may have ended up on the freelist
- Fixes a record format store upgrade issue from standard to aligned format, where the property store wouldn't be migrated properly
- Fixes further array-index-out-of-bounds issues iterating over all index entries in a lucene index during consistency check.
- Fixes an issue with over-assigning threads during import which could lead to scheduling problems and sub-optimal performance
- Fixes an issue in consistency checker where the checker would throw exception and fail if discovering a uniqueness index w/o any reference to the constraint
- improve performance of building indexes by reading and generating index data in parallel. By default 1/4th of number of processors available to the JVM will at maximum be assigned to one index building job.
- Fixes an issue where the page-cache warmup would load more data than would fit in the cache, resulting in unnecessary eviction. This could happen when the profiles were created on a bigger cache than what is currently available.
- dbms.listQueries procedure includes all queries part of nested queries in response
- Added set of findRelationships functions in Core API for relationship search by property values
- Fix issue with "standard-folding" fulltext index analyzer would not work with wildcard queries. Github issue: https://github.com/neo4j/neo4j/issues/12662
- Add support for --expand-commands to all neo4j-admin commands
- Fixes an issue where indexes that weren't online could be selected for use in findNodes and findRelationsips in embedded API
- If a database panics it ends up in `QUARANTINED` state not in `STOPPED`. This state can be resolved with the 

    `dbms.quarantineDatabase` procedure. `QUARANTINED` state is permanent for all non-system databases, restarting the DBMS won't clear it.
- Fix bug where `neo4j-admin copy` would fail when upgrading from 3.5 store if fulltext indexes where present.
- Make `dbms.lock.acquisition.timeout` dynamic setting.
- Making bookmark wait timeout dynamic setting
- Fix some corner cases where unhelpful exceptions were thrown when a transaction would read a deleted entity lazily. The entity could have been deleted by this or some other concurrent transaction. We now throw ReadAndDeleteTransactionConflictException from the embedded API, and TransientException (which tells clients to retry their transactions) from the driver (Bolt) API.
- Transient failures inside `TransactionEventListener.beforeCommit` are now rethrown instead of wrapped in a `TransactionFailureException`
- Added Core API methods for creation of LOOKUP indexes.
- Properly preserve and and propagate transaction failure statuses that in some cases got captured in more generic errors.
- Automatically close unclosed Core API resources at the transaction end
- Add dbms.logs.*.format configuration option
- neo4j-admin prints information about jvm on usage
- Changes to the filesystem permissions enforced on neo4j.conf when command expansion is used on Linux and Mac. First the neo4j process no longer needs to be the owner of neo4j.conf (e.g. neo4j.conf could be owned by root). Second it is now permitted for neo4j.conf to be group readable i.e. `640` permissions bit mask.
- Introduce `CREATE FULLTEXT INDEX...` Cypher command. Deprecate `db.index.fulltext.createNodeIndex`, `db.index.fulltext.createRelationshipIndex` and `db.index.fulltext.drop`.
- Fixes an issue where the consistency checker would incorrectly report "The first relationship group record has another node set as owner." inconsistencies.
- Enables the lookup index feature and the relationship property index feature
- Removes accidental relationship type ID limitation in importer
- Fixes an issue shutting down import after receiving panic
- Fixes an issue where an internal node cursor could sometimes claim to see a label that it didn't have, especially if the node had many labels. This could happen when asked whether or not the node had a label, not when getting all the node's labels.
- Fix bug where dropping and creating an equivalent uniqueness or node key constraint in same transaction would create an inconsistent state. Now, the transaction will fail instead.
- Update jersey to 2.34 to address CVE-2021-28168

### Cypher

- Update the available Cypher versions from `CYPHER 3.5`, `CYPHER 4.1` and `CYPHER 4.2` to `CYPHER 3.5`,` CYPHER 4.2` and `CYPHER 4.3`
- Fixed an issue where dbms.listTransactions, dbms.listQueries and dbms.killQueries could fail if the server starts up with a database in the stopped state.
- Trying to set unsupported values (e.g. a map value) for properties will result in an error message that will now point out the erroneous value.
- Update the syntax for creating node and relationship property existence constraints from `CREATE CONSTRAINT ... ASSERT exists(variable.property)` to `CREATE CONSTRAINT ... ASSERT (variable.property) IS NOT NULL`. Also deprecate the old syntax.
- Deprecate `exists()` for property existence checks. The preferred way is to use `prop IS NOT NULL` instead of `exists(prop)` and `prop IS NULL` instead of `NOT exists(prop)`.
- Fixed a bug where `MERGE` clause inside `CALL` subquery would always create a new node.
- Pattern expressions are deprecated, except for use in 'WHERE' clauses or in the 'exists()' function.
- When an outer variable is used in a subclause, make sure it is forwarded as an argument, fixes https://github.com/neo4j/neo4j/issues/12618
- Breaking change: the semantics of `CREATE` and `LIMIT` has been changed, you can no longer use a `LIMIT` to the projection to control how many nodes are created. Instead of `UNWIND range(1, 10) AS foo CREATE(m) RETURN m LIMIT 5` you now will have to do `UNWIND range(1, 10) AS r WITH r LIMIT 5 CREATE(m) RETURN m`
- Modify semantic checker to make properties more carefully typed
- Fix hanging OptionalExpand in pipelined runtime
- Effective cardinality is now shown in plan description.
- Fix possible multiple default database creation
- Fixes $12641, the wrong result was returned in the

    interpreted runtime for predicates such as `size((a)-->(b)) <= X`
- Fixed a bug where an index scan would be used to solve an `OPTIONAL MATCH` incorrectly.
- Fix null-pointer exception that could occur with aggregation on top of left outer hash join
- Fix bug where using aggregation in a reduce expression could lead to the wrong result.
- Change standalone procedure call with omitted `YIELD` clause to also return deprecated columns.  Allow `YIELD *` in standalone procedure call, with the same behaviour as an omitted `YIELD`  clause.
- Fixes an issue with the `length` and `size` functions returning `1` instead of throwing an error for unsupported input values
- Added `YIELD`, `WHERE` and `RETURN` clauses to `SHOW INDEXES` command. Also deprecated the `BRIEF` and `VERBOSE` keywords.
- Fix issue with user-defined aggregation function with default values.
- Adds ability to obfuscate literals in query log by setting `dbms.logs.query.obfuscate_literals` to `true`
- Fix bug with exists on nullable node or relationship property
- Fixed a bug where count store lookup would be incorrectly planned for a pattern with a multi-labeled node.
- Introduce a new log setting `dbms.logs.query.plan_description_enabled` which, if enabled, logs the query plan description. Good for debugging purposes, but enabling this setting will increase the performance overhead.
- Fixes:

    * Allow an administrator to specify a home database at user level using `CREATE USER` or `ALTER USER`
    * Updates `SHOW DATABASE` and `SHOW USERS` to reflect this
    * Add `SHOW HOME DATABASE` command
- Fixes various bugs where the `Eager` operator was not being correctly planned.

    * `Eager` after an `OR` of label predicates was missing, e.g. in `... MATCH (b:B) WHERE b:B2 OR b:B3 SET a:B2 ...`
    * `Eager` after an `OPTIONAL MATCH` was missing, e.g. in `...OPTIONAL MATCH (b:B) MATCH (c) SET c:B ...`
    * `Eager` after any `MATCH` clause with a single starting point that does not solve the conflicting predicate was missing, e.g. in `... MATCH (n:N:M), (x) SET x:M ...` when starting with a `NodeByLabelScan` on `n:N`.
    * `Eager` after `shortestPath` was missing, e.g. in `... MATCH p = shortestPath((a:A)-[:T*]-(b:B)), (c) CREATE (a)-[:T]->(c) ...`
- Introduce three new query logging settings to log different transaction information. `dbms.logs.query.transaction_id.enabled` to include the transaction id for which a query was run in. `dbms.logs.query.transaction.enabled` to log transaction events. `dbms.logs.query.transaction.threshold` to log transaction events which has been run for longer than the given threshold (only applicable if transaction log level is `INFO`).
- Deprecate ON DEFAULT GRAPH/DATABASE
- Fixes various bugs where the Eager operator was not being correctly planned.

    * `Eager` after dynamic property reads was not considered, e.g. in `... MATCH (b:B) WHERE a[b.foo] = 5 SET b.prop = ... `
    * `Eager` after labels function was not considered, e.g. in `... MATCH (n)--(m) WHERE isEmpty(labels(n)) SET m:Foo `
    * `Eager` after pattern expressions and pattern comprehensions was not considered.
    * `Eager` before or after `CALL` subqueries was not considered. See details below.
    
    Subqueries were accidentally omitted from eagerness analysis completely. While this led to the bugs fixed now, it also enabled circumventing having an `Eager` in the execution plan knowingly by inserting a subquery. Be aware that this won't be possible any longer.
    
    ### Eager before subqueries
    
    In a query like
    
    ```
    CREATE (p1:Person {name:row.name1})
    WITH p1, row
    CALL {
     WITH row
     MATCH (p2:Person {name:row.name2})
     RETURN p2
    }
    ```
    
    an `Eager` was not considered between `WITH p1, row` and `CALL { ... }` and will now be inserted. In general, Eager was not considered if a read or write inside the subquery was conflicting with a read or write before the subquery.
    
    ### Eager after subqueries
    
    In a query like
    
    ```
    CALL {
      CREATE (y:Label)
      RETURN *
    }
    MATCH (z:Label)
    ```
    
    an `Eager` was not considered  between `CALL { ... }` and `MATCH (z:Label)` and will now be inserted. In general, Eager was not considered if a read or write inside the subquery was conflicting with a read or write after the subquery.
- Fix bug with seeks with values and tx changes
- Added `YIELD`, `WHERE` and `RETURN` clauses to `SHOW CONSTRAINTS` command. Updated the built-in filters for existence constraints, from `EXIST[S]` to `[PROPERTY] EXIST[ENCE]`. Also deprecated the `BRIEF` and `VERBOSE` keywords.
- Fix a code generation bug in pipelined runtime that could cause a query to fail with `NoSuchMethodError` when a relationship property `EXISTS`-expression was evaluated in another pipeline separate from the pipeline matching the relationship.
- Fix bug where error `Expected NO_VALUE to be a list` could appear for

    some list comprehensions. Fixes $12677
- Fix stack overflow error for reduce expressions that constructs big lists. Fixes $12683
- Fix bug where a NullPointerException could occur for certain queries that reads from a 'lucene+native-3.0' index.
- Coercing lists to boolean is now deprecated everywhere but in WHERE-clauses.
- Create, drop and list relationship property indexes
- Fixed bug for cached properties in situations where renaming across unions
- Boolean operators in some cases returned one of the operands instead of a boolean.
- fix bug in parsing case when patterns
- Plans from MERGE will now be planned with a `Merge` operator instad of using neither `AntiConditionalApply`, `CondtionalApply`,  `Either`, nor `OnMatchApply`
- Make query obfuscation setting dynamic
- Introduce a new setting `dbms.logs.query.max_parameter_length` that configures a maximum number of characters for each parameter in the query log.
- Add syntax to create, drop and list lookup indexes
- Handle nulls in composite seeks in pipelined runtime, Github issue: neo4j/neo4j#12700
- Add `SHOW PROCEDURES` command to replace the `dbms.procedures()` procedure and deprecate the old procedure.
- Add `SHOW FUNCTIONS` command to replace the `dbms.functions()` procedure and deprecate the old procedure.
- Don't print queries in debug.log when they are discarded from the query cache.
- Fixed a bug where running an aggregating query through Fabric would fail with namespacing error.
- Fix leak of execution plan into data collector buffer

### Packaging

- changed package dependencies to ensure cypher-shell version matches

### Security

- Upgrade to Apache Shiro 1.7.0
- Add a new setting `dbms.security.ldap.authentication.attribute`, used to configure a custom attribute for looking up LDAP users. This functionality earlier required an external plugin. Also add a setting `dbms.security.ldap.authentication.search_for_attribute` to enable this. This new setting replaces `dbms.security.ldap.authentication.use_samaccountname`, which has been deprecated.
- `RENAME ROLE oldName [IF EXISTS] TO newName` can now be used to change role names. Due to security concerns, this feature is disabled if any non-native authorization or authentication provider is used.
- Upgrade to Apache Shiro 1.7.1
- System database updates only clear auth cache for the native auth provider
- Fix an issue where creating or altering a user and setting their username and  password to the same parameter would fail
- security log improvements
- Add setting to restrict LDAP authorisation to a particular group
- add database name to security error messages & security log
- Properly reset SecurityContext on transaction after Admin command

### Causal Clustering

- Improved discovery system restart/timeout behaviour when instances are experiencing large Garbage Collection or Virtual Machine pauses.
- FIxes a bug where neo4j-admin report on standalone would fail due to missing cluster data
- make it possible to shutdown read-replicas cleanly, even if they're currently pulling and applying transactions.
- Read Replicas that are capable of routing writes using Server Side Routing will now report that they can act as a writer if asked directly for a routing table.
- Read Replica apply transactions asynchronously
- Adds the possibility to archive the cluster state folder when executing unbind (new command option introduced).
- Allow incremental backups to have different pulling strategies
- Fixed bug which caused instances to fail to restart after a database had been dropped with the DUMP DATA option.
- Use Netty native transport implementation (KQueue) by default for Neo4j Cluster components
- Add support for `OPTIONS {}` on `CREATE DATABASE` and support options `existingData:'use'` and `existingDataSeedInstance:'<id>'` which permits seeding a database from a specified cluster node.
- Introduction of prepare-restore command and prepare-restore parameter in backup command
- When no specific fabric routing is configured the fabric database's routing table will now behave the same as that of other databases on the same instance. In that situation the routing table for the fabric database will return the address provided by the client connection. Before this change the bolt advertised address of the instance would be returned for the fabric database even if a client connection provided a different address. This change allows fabric instances to be used with TCP Load Balancers.
- Allows server-configuration of the default router for neo4j:// protocol connections using `dbms.routing.default_router`. Options for the default router are CLIENT (the default) or SERVER. In SERVER mode specific client domains can be configured to still receive client side routing using` dbms.routing.client_side.enforce_for_domains`.

### Browser

- Add URL param support for populating editor with Cypher and parameters
- Use GraphQL version of Relate-API when available (in Neo4j Desktop)
- Enable database switching with `:use xx` in multi-statement command
- Fix errors in community edition
- Make neo4j-browser compatible with future versions of Neo4j
- Only show each database once in :dbs output
- Check if db exists before switching to it, throw if not
- Format node/relationship counts in sidebar, inspector and legend
- Update neo4j-driver to 4.0.0
- Suggest strong passwords in change-password frame
- Prefer `bolt_routing` URL from discovery if it exists
- Update SchemaFrame styling
- User feedback running system commands
- Fix versioned links to external docs
- Query plans view expanded by default
- Update neo4j-driver to 4.0.1
- Fix bug where `NaN` was displayed as `null` in result view
- Add new Cypher syntax to `:help cypher`
- Fixes viz bug when expand -> dismiss -> expand nodes.
- Fix `:param` when returning an implicit object with newlines
- Fix indexes not showing on 4.0 with the `:schema` command
- Allow database names to be escaped with back ticks with the `:use` command
- Use best practices driver transaction functions by default
- Fix HTML rendering issues on query results
- Correct tab order in change password form
- Add `:help auto` + link to it from relevant errors and docs
- Make node 12 the default (using .nvmrc file) build env
- Fix re-run for Cypher queries to target original DB
- Fix reacting to deep links when in Neo4j Desktop environment
- Fix scroll to top bug when a frame was deleted
- Auto-run `:play` commands when sent with URL params (deep-link)
- Reuse `:help` and `:play` frames by building frame stacks from internal link clicks
- Style start frame to look better in different resolutions
- Fix initial load behavior when opened in Neo4j Desktop without an active db.
- Enable multi statement mode in editor by default
- Add a more performant result table
- Use new plan field â€˜Detailsâ€™ to plan visualization (for Neo4j versions where it exists)
- Fix so browser doesn't execute meta query on system db
- More reliable connection status check
- Support new bolt schemes
- Add sidebar links to browser release, changelog, and developer pages
- Fix reading `username` from connectURL param
- Fix auth scheme error from driver when auth is disabled + reflect auth status on `:server connect` frame
- Add re-run button to all frame types
- Mdx guide support
- Fix sending tx metadata with each query
- Fix only executing relevant background queries (auth, cluster)
- Add memory allocation to plan output if provided by Neo4j
- Fix displaying large integers in new table correctly
- Fix reading server configuration with the `PUBLIC` user role
- Update the UI color schemes (dark, light, contrast)

    
    Example:
    
    <img width="1578" alt="Screenshot 2020-06-23 14 37 52" src="https://user-images.githubusercontent.com/570998/85404406-2c6bbc00-b55f-11ea-8903-04ac37fff07c.png">
- Vertical align result table cell values at row top
- Upgrade neo4j-driver to 4.1.0
- Fix integer rendering in table recursively + JSON export
- Update change password form to avoid overlap with password manager icons
- Fix comment issue in multi statement commands
- Update UX on :style usage
- Fix text position in GraphComponent for rtl languages
- Improve editor view sizes (single-line, card view and fullscreen)
- Add multi statement query warning when multi statement is disabled
- Make editor a frame that has control buttons
- Add new keyboard shortcut to toggle editor full-screen
- Fix fullscreen issue in safari
- Recognize new Neo4j Aura editions
- Re-add esc as shortcut
- Clear resets favorite
- Update :server connect form to pick database
- Add useragent when to neo4j-driver config
- Add support for browser.remote_content_hostname_allowlist
- Info about lack of some data in sysinfo for non-legacy community version
- Add support for storing scripts as project files when in a desktop environment (for desktop versions that support it)
- Add favorites and saved scripts from result frame
- Initial Monaco Editor implementation
- Do not store connection passwords in local storage before receiving neo4j config
- Fix for fullscreen not growing to full size
- Add color to relationships in sidebar
- Update connection form to better reflect aura usage
- Disable test for feature not in aura
- Fix issue where users couldn't be added when on a cluster
- Update "create index" examples to use new syntax
- Update cypher editor with new keywords
- Removed information about creating a new db in :play movies
- Allow zoom buttons on small frames (with settings config)
- Introducing new editor powered by Monaco
- Update documentation drawer look & feel
- Add `:server disconnect` link to the sidebar
- Bump Neo4j driver to 4.2.2
- Update how browser detects and behaves in different environments (Aura)
- Make commands editable and re-usable
- Fix bug on Bolt URL scheme changing on refresh
- Improve performance when receiving large query results
- Favorites ux refresh
- Frame button interaction changes
- Fix bug when closing a frame with a running query
- Canny Support
- Updated :play intro with new screenshots and text.
- Fix dragging favorites outside of folders
- Fix text view font issues
- Auto-close single quotes in cypher editor
- Fix favorites sidebar bug
- Fix issue where Monaco command palette would be partially hidden
- Improve cypher editor warnings positions
- Fix regressions in editor font weight
- Fix an issue with query history not being reset in some cases
- Restore previous behavior for clicking to edit favorite content
- Add guides to sidebar
- Remove "Are you sure you want to close this" modal
- Give monaco search widget proper focus
- Use last db instead of default db where possible
- Add aura promotion in community
- Neo4j Logo updates
- Add support for home database
- Add 4.3 cypher keywords
- Upgrade to driver 4.3.0
- Add support for browser.retain_editor_history setting

### Misc

- toIntegerOrNull and ToIntegerList variants of toInteger
- Adding the new functions: toFloatOrNull and toFloatList
- New toBooleanOrNull variant:

    `toBooleanOrNull( value :: ANY?) :: (BOOLEAN?)`
    
    New toBooleanList function:
    `toBooleanList( value :: LIST? OF ANY?) :: (LIST? OF BOOLEAN?)`
    
    Also support integers on the regular `toBoolean()`
- New toStringOrNull variant:

    `toStringOrNull( value :: ANY?) :: (STRING?)`
    
    New toStringList function:
    `toStringList( value :: LIST? OF ANY?) :: (LIST? OF STRING?)`
- Corrected the encoding of application/vnd.neo4j.jolt+json-seq
- Fix a bug where a transaction might be rolled back when performing multiple writes where the database catalog is changed concurrently.