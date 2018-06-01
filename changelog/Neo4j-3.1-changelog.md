
## 3.1.9


### Cypher

- Fix bug in query cache key. [\#11584](https://github.com/neo4j/neo4j/pull/11584)
- Fix bug in un-directed ProjectEndPoints when both end points are in scope [\#11689](https://github.com/neo4j/neo4j/pull/11689)
- Fixes bug that caused the Unknown value type: STRUCT error with queries that use PERIODIC COMMIT over bolt and return whole nodes or relationships [\#11732](https://github.com/neo4j/neo4j/pull/11732)

### High Availability

- Failure to switch to master is no longer terminal [\#11705](https://github.com/neo4j/neo4j/pull/11705)

### Cypher Shell

- Fixed handling of pipes on Windows [\#78](https://github.com/neo4j/cypher-shell/pull/78)
- updated to neo4j java driver 1.2 [\#79](https://github.com/neo4j/cypher-shell/pull/79)
- cypher-shell now available in standalone Debian and RPM packages [\#82](https://github.com/neo4j/cypher-shell/pull/82)
- Added tabular output format [\#83](https://github.com/neo4j/cypher-shell/pull/83)
- automatically select output format when terminal is interactive or not [\#86](https://github.com/neo4j/cypher-shell/pull/86)
- Fix periodic commit statements [\#91](https://github.com/neo4j/cypher-shell/pull/91)
- Fixed startup crash on Alpine Linux [\#92](https://github.com/neo4j/cypher-shell/pull/92)
- Updated Bolt driver to 1.4.3 [\#104](https://github.com/neo4j/cypher-shell/pull/104)
- upgrading to latest version of driver [\#111](https://github.com/neo4j/cypher-shell/pull/111)
- making version numbers consistent with neo4j packages [\#112](https://github.com/neo4j/cypher-shell/pull/112)
- Assigning cypher expressions to parameters [\#116](https://github.com/neo4j/cypher-shell/pull/116)
- update params display to show new params setting [\#117](https://github.com/neo4j/cypher-shell/pull/117)
- Upgrade to 1.6.0-beta01 [\#118](https://github.com/neo4j/cypher-shell/pull/118)
- adding support for spatial and temporal datatype [\#119](https://github.com/neo4j/cypher-shell/pull/119)
- update to 1.6 driver [\#120](https://github.com/neo4j/cypher-shell/pull/120)
- upgrading to driver 1.6.1 [\#121](https://github.com/neo4j/cypher-shell/pull/121)

## 3.1.8


### Kernel

- Fix a bug that would cause exceptions with the message `The statement has been closed.` when using the traversal API from inside procedures. [\#10206](https://github.com/neo4j/neo4j/pull/10206)
- 3.1 Resolved inc backup debug.logs wrong location [\#11104](https://github.com/neo4j/neo4j/pull/11104)

### Cypher

- Fixes #8201 so shortestPath and allShortestPaths have the right type in WITH clauses [\#10249](https://github.com/neo4j/neo4j/pull/10249)
- Fixes #9571 where a NullPointerException was thrown [\#10250](https://github.com/neo4j/neo4j/pull/10250)

    when using ORDER BY with null values. Now we give a more comprehensive
    error message.
- Fixes #2556 so that a sensible error message is generated when "not" is parsed as a function. [\#10262](https://github.com/neo4j/neo4j/pull/10262)
- Fixes #3870 so that null values in a parameter map is ignored on CREATE. [\#10268](https://github.com/neo4j/neo4j/pull/10268)
- Fixed bug in shortestPath with predicate depending on multiple patterns [\#10274](https://github.com/neo4j/neo4j/pull/10274)
- Fixes #6568 so that the error message for missing a colon in the relationship type becomes more helpful. [\#10304](https://github.com/neo4j/neo4j/pull/10304)
- Only open an InputStream in LoadCSV when needed [\#10499](https://github.com/neo4j/neo4j/pull/10499)
- Upgrade scala to 2.11.12 [\#10616](https://github.com/neo4j/neo4j/pull/10616)
- Fix that MERGE did not enforce relationship uniqueness. [\#10771](https://github.com/neo4j/neo4j/pull/10771)
- Fix offset bug in periodic commit [\#11027](https://github.com/neo4j/neo4j/pull/11027)
- Close procedure streams on failures [\#11036](https://github.com/neo4j/neo4j/pull/11036)

### Causal Clustering

- Upgrade to netty 4.1.17.Final [\#10422](https://github.com/neo4j/neo4j/pull/10422)
- Fix seeding from backups [\#10445](https://github.com/neo4j/neo4j/pull/10445)
- Improved timer service [\#10580](https://github.com/neo4j/neo4j/pull/10580)
- Netty 4.1.21.Final [\#11014](https://github.com/neo4j/neo4j/pull/11014)

## 3.1.7


### Kernel

- Close statement in node relationships iterable's [\#9752](https://github.com/neo4j/neo4j/pull/9752)
- Procedures now close acquired KernelStatements [\#9764](https://github.com/neo4j/neo4j/pull/9764)
- Transaction timeout monitor [\#9779](https://github.com/neo4j/neo4j/pull/9779)

### Cypher

- TransactionBoundQueryContext no longer creates new statements [\#9790](https://github.com/neo4j/neo4j/pull/9790)

### Bolt Server

- upgrade jetty server to 9.2 [\#10114](https://github.com/neo4j/neo4j/pull/10114)

## 3.1.6


### Kernel

- Reduce the probability of getting false positive deadlocks from the Forseti lock manager used by default in Enterprise Edition [\#9465](https://github.com/neo4j/neo4j/pull/9465)
- Wait for open calls to finish on index drop and close [\#9569](https://github.com/neo4j/neo4j/pull/9569)
- Fixes issue where large import would try to allocate array larger than Integer.MAX_VALUE and fail. IdMapper memory usage slightly reduced for large imports too. [\#9577](https://github.com/neo4j/neo4j/pull/9577)
- Don't throw on removing non existent property in batch inserter. [\#9587](https://github.com/neo4j/neo4j/pull/9587)
- Allow checkpoint finder to find transaction after checkpoint in large files [\#9682](https://github.com/neo4j/neo4j/pull/9682)
- Open legacy index in writable mode for non single instance read only environments [\#9688](https://github.com/neo4j/neo4j/pull/9688)

### Cypher

- Extended isolateAggregations to handle all expressions with inner scopes [\#9504](https://github.com/neo4j/neo4j/pull/9504)
- Fix bug around pattern comprehensions [\#9520](https://github.com/neo4j/neo4j/pull/9520)
- Added Procedure for checking if all indexes are online. [\#9676](https://github.com/neo4j/neo4j/pull/9676)

### High Availability

- HA IPv6 support [\#9598](https://github.com/neo4j/neo4j/pull/9598)
- Restore default HA pull interval to 10 seconds [\#9639](https://github.com/neo4j/neo4j/pull/9639)

### Causal Clustering

- IPv6 support in causal clustering [\#9620](https://github.com/neo4j/neo4j/pull/9620)
- Remove disabling of logs in core topology service [\#9633](https://github.com/neo4j/neo4j/pull/9633)
- Resolve on connect in NonBlockingChannel [\#9679](https://github.com/neo4j/neo4j/pull/9679)

### Bolt Server

- Mark UnavailableException with the correct status code [\#9628](https://github.com/neo4j/neo4j/pull/9628)

### Docker

- Fixed setting config values via environment values [\#91](https://github.com/neo4j/docker-neo4j/pull/91)

### Misc

- License Lucene Index Upgrade as GPL [\#9529](https://github.com/neo4j/neo4j/pull/9529)

## 3.1.5


### Kernel

- Lowers batch size of input-reading stages in import [\#9341](https://github.com/neo4j/neo4j/pull/9341)
- Don't cache unchanged records in DirectRecordAccess [\#9386](https://github.com/neo4j/neo4j/pull/9386)
- Close statement acquired during getRelationshipTypeById call in StandardRelationshipActions [\#9399](https://github.com/neo4j/neo4j/pull/9399)
- Fix out-of-bounds issue when applying fixed-reference high-limit format records during recovery or cluster store-copy. Bumps transaction log version. [\#9427](https://github.com/neo4j/neo4j/pull/9427)

### Cypher

- Fixed error with accessing maps and lists with null, so it now evaluates to null instead [\#9272](https://github.com/neo4j/neo4j/pull/9272)
- Reverted a planner cost model calculation fix that was taking into account multiple predicates in a way that caused bad plans and worse performance for some queries [\#9383](https://github.com/neo4j/neo4j/pull/9383)
- Fixes bug which materializes as a `None.get` stacktrace, typically by Cypher queries involving nested list/map/pattern comprehensions. [\#9389](https://github.com/neo4j/neo4j/pull/9389)

### Security

- List correct roles for dbms procedures [\#9294](https://github.com/neo4j/neo4j/pull/9294)
- Fixed so a user whose credentials have expired aren't allowed to call procedures apart from `changePassword` and `showCurrentUser` [\#9296](https://github.com/neo4j/neo4j/pull/9296)

### High Availability

- Internal restarts no longer break bolt connections [\#9451](https://github.com/neo4j/neo4j/pull/9451)

### Causal Clustering

- Fixes issue where a cluster seeded with an empty store would occasionally fail to start [\#9424](https://github.com/neo4j/neo4j/pull/9424)

### Docker

- Fixed issue which prevented `dbms.mode=ARBITER` from working [\#89](https://github.com/neo4j/docker-neo4j/pull/89)

## 3.1.4


### Kernel

- Cluster has ability to recover from half-applied constraint [\#9068](https://github.com/neo4j/neo4j/pull/9068)
- Allow skip bad entries logging during import [\#9103](https://github.com/neo4j/neo4j/pull/9103)
- Resolves a deadlock scenario applying constraint [\#9110](https://github.com/neo4j/neo4j/pull/9110)
- Avoid multiple attempt to open same index on log summary in IndexingService [\#9188](https://github.com/neo4j/neo4j/pull/9188)
- Utilizes available off-heap memory and imports relationships for multiple types at a time. Maximum amount of memory is by default to use 90% of free memory on the machine, but can be explicitly overridden using `--max-memory` option in `neo4j-import`. [\#9216](https://github.com/neo4j/neo4j/pull/9216)
- Disable IOLimiter on checkpoint scheduler stop [\#9218](https://github.com/neo4j/neo4j/pull/9218)
- listQueries displays startime in UTC [\#9238](https://github.com/neo4j/neo4j/pull/9238)
- Allow concurrent index drops during indexes forcing operation [\#9263](https://github.com/neo4j/neo4j/pull/9263)

### Cypher

- Predicates on shortest path and optional match [\#9156](https://github.com/neo4j/neo4j/pull/9156)
- Fixed an unnecessary error when loading an empty file using LOAD CSV WITH HEADERS [\#9183](https://github.com/neo4j/neo4j/pull/9183)
- Floating point comparisons by scaling up precision [\#9222](https://github.com/neo4j/neo4j/pull/9222)

### Packaging

- neo4j package now depends on cypher-shell package instead of bundling it [\#9208](https://github.com/neo4j/neo4j/pull/9208)

### Causal Clustering

- Improve transaction streaming [\#9070](https://github.com/neo4j/neo4j/pull/9070)

### Tools

- `neo4j-import`: Ability to configure import input data buffer size using `--read-buffer-size` [\#9107](https://github.com/neo4j/neo4j/pull/9107)
- `neo4j-admin` commands can now be given additional heap by specifying the `HEAP_SIZE` variable. [\#9228](https://github.com/neo4j/neo4j/pull/9228)

### Docker

- Configuration can be set from environment variables [\#83](https://github.com/neo4j/docker-neo4j/pull/83)

## 3.1.3


### Kernel

- Overwriting property with same value no longer generates write command [\#9056](https://github.com/neo4j/neo4j/pull/9056)
- More scalable index logging [\#9063](https://github.com/neo4j/neo4j/pull/9063)
- Always use latest available commit for lucene index snapshoting [\#9064](https://github.com/neo4j/neo4j/pull/9064)

### Cypher

- Cypher now reports the correct count for self-relationships (loops) [\#8930](https://github.com/neo4j/neo4j/pull/8930)
- Update cost for filtering that uses property and label access. [\#8937](https://github.com/neo4j/neo4j/pull/8937)

### Security

- Add security headers when returning static assets [\#8816](https://github.com/neo4j/neo4j/pull/8816)
- Revert change in [#8621](https://github.com/neo4j/neo4j/pull/8621). `Publisher` will now be allowed to create new tokens. [\#9058](https://github.com/neo4j/neo4j/pull/9058)

### High Availability

- The master of a two instance cluster will now serve writes on slave failure [\#8986](https://github.com/neo4j/neo4j/pull/8986)
- Cluster formation decision depends on initial_hosts contents [\#9007](https://github.com/neo4j/neo4j/pull/9007)

### Causal Clustering

- Decrease default topology refresh timeout from 1 minute to 5 seconds. [\#8909](https://github.com/neo4j/neo4j/pull/8909)
- Improve robustness of hazelcast usage. [\#9014](https://github.com/neo4j/neo4j/pull/9014)
- Reduce spurious re-elections by improved timer handling. [\#9049](https://github.com/neo4j/neo4j/pull/9049)
- Fix deadlock in catchup pool. [\#9074](https://github.com/neo4j/neo4j/pull/9074)

### Tools

- Fixed shutdown of `neo4j-shell` to unbind its port [\#8949](https://github.com/neo4j/neo4j/pull/8949)
- exit with error when unrecognized arguments are given to `neo4j-admin` [\#9038](https://github.com/neo4j/neo4j/pull/9038)

## 3.1.2


### Kernel

- Update metrics plugin to resolve all it's external dependency during instantiation. [\#8707](https://github.com/neo4j/neo4j/pull/8707)
- Fix an issue in batch importer where id duplication detection would miss some 1 in 10.000 ids [\#8731](https://github.com/neo4j/neo4j/pull/8731)
- Remove ability to configure page size. [\#8741](https://github.com/neo4j/neo4j/pull/8741)
- Makes CSV backslash-escaped quotes parsing optional [\#8789](https://github.com/neo4j/neo4j/pull/8789)
- Improve legacy index restoreSortFields speed. Fix for GH issue #8840 [\#8887](https://github.com/neo4j/neo4j/pull/8887)

### Cypher

- Fixes [#8587](https://github.com/neo4j/neo4j/issues/8587) maintaining empty array type when storing and retrieving from properties [\#8611](https://github.com/neo4j/neo4j/pull/8611)
- Fixed cost planner ensuring concurrency guarantees on MERGE relationship [\#8629](https://github.com/neo4j/neo4j/pull/8629)
- Fixes [#8606](https://github.com/neo4j/neo4j/issues/8606) - resolves a bug when using pattern comprehension and `OPTIONAL MATCH` [\#8646](https://github.com/neo4j/neo4j/pull/8646)
- Fixed bug with relationship direction in create unique with path variable [\#8678](https://github.com/neo4j/neo4j/pull/8678)
- Upgrade Neo4j 3.1 to support Cypher compiler for Neo4j 2.3.9 [\#8691](https://github.com/neo4j/neo4j/pull/8691)
- Fixed shortestPath planning when preceded by unwind [\#8699](https://github.com/neo4j/neo4j/pull/8699)
- Throw exception when calling shortestPath with same start and end node [\#8751](https://github.com/neo4j/neo4j/pull/8751)
- Solves parsing bug for pattern comprehensions [\#8806](https://github.com/neo4j/neo4j/pull/8806)
- Fix bug where profile was reporting DB hits on the wrong pipe [\#8892](https://github.com/neo4j/neo4j/pull/8892)
- Added a new config setting `dbms.import.csv.legacy_quote_escaping` to select whether to conform to the standard https://tools.ietf.org/html/rfc4180 for interpreting escaped quotation characters in CSV files loaded using `LOAD CSV`. Setting this to `false` will use the standard, interpreting repeated quotes '\"\"' as a single in-lined quote, while `true` will use the legacy convention originally supported in Neo4j 3.0 and 3.1, allowing a backslash to include quotes in-lined in fields. [\#8903](https://github.com/neo4j/neo4j/pull/8903)
- Cypher now supports an updated parameter syntax `$param` and it is no longer possible to start symbolic names (variables, property keys, parameter names) with a currency symbol [\#8931](https://github.com/neo4j/neo4j/pull/8931)

### Packaging

- Backport RPM packaging to 3.1 [\#8801](https://github.com/neo4j/neo4j/pull/8801)
- Package installation now creates a neo4j group [\#8805](https://github.com/neo4j/neo4j/pull/8805)
- Fixed log rotation on Windows [\#8871](https://github.com/neo4j/neo4j/pull/8871)
- Fixed location of logs on Windows [\#8884](https://github.com/neo4j/neo4j/pull/8884)
- Fixed directories specified in Debian/RPM config [\#8895](https://github.com/neo4j/neo4j/pull/8895)

### Security

- Added new permission level for handling creation of tokens [\#8621](https://github.com/neo4j/neo4j/pull/8621)

    
    * Default role given this permission is `Architect` and `Admin`
    * setting `dbms.security.allow_publisher_create_token` to true will give this permission to `Publisher` as well
- Usernames may now contain all ASCII characters between `!` and `~` except `:` and `,` [\#8669](https://github.com/neo4j/neo4j/pull/8669)

### Causal Clustering

- Seeding a new member of an idle cluster using a backup from that idle cluster could fail. [\#8570](https://github.com/neo4j/neo4j/pull/8570)
- Move cluster state to data directory, was previously under graph.db. [\#8695](https://github.com/neo4j/neo4j/pull/8695)
- Fixes problem where running out of disk space when appending to the Raft log would cause recovery to fail. [\#8726](https://github.com/neo4j/neo4j/pull/8726)
- Fix issue recovering skips in raft log. [\#8866](https://github.com/neo4j/neo4j/pull/8866)
- Core members can refuse to become leaders [\#8889](https://github.com/neo4j/neo4j/pull/8889)
- Adds /db/server/core/read-only so load balancers can send reads to follower/candidate instances [\#8900](https://github.com/neo4j/neo4j/pull/8900)
- Update to hazelcast 3.7.5 [\#8910](https://github.com/neo4j/neo4j/pull/8910)
- update to latest netty on 4.1 [\#8925](https://github.com/neo4j/neo4j/pull/8925)

### Tools

- Ensured queries executed through `neo4j shell` are logged [\#8735](https://github.com/neo4j/neo4j/pull/8735)
- Fixed `neo4j-admin set-initial-password` to exit with error when password already set [\#8824](https://github.com/neo4j/neo4j/pull/8824)
- Fixed `neo4j-admin set-default-admin` to exit with error if user doesn't exist [\#8827](https://github.com/neo4j/neo4j/pull/8827)
- `neo4j start` once again prints correct address on startup [\#8916](https://github.com/neo4j/neo4j/pull/8916)

### Cypher Shell

- empty password gives a more descriptive error message [\#74](https://github.com/neo4j/cypher-shell/pull/74)

### Misc

- Improved hostname resolution for Graphite connections [\#8787](https://github.com/neo4j/neo4j/pull/8787)
- Fixes an issue where adding multiple key/value pairs for a node or relationship for a legacy index in separate transactions would duplicate some internal keys by mistake so that the lucene documents wouldn't be seen as empty when it really was empty later on. This would make such documents, which should have been removed, lingering in the index. [\#8862](https://github.com/neo4j/neo4j/pull/8862)
- Fixes an issue where removing one key from a node or relationship which had multiple keys auto-indexed would remove all other keys for that entity from the auto-index too by mistake. [\#8863](https://github.com/neo4j/neo4j/pull/8863)

## 3.1.1


### Kernel

- Update legacy indexes to preserve documents sort fields on update [\#8462](https://github.com/neo4j/neo4j/pull/8462)
- Fix a bug that on rare occasions could lead to leaking paged memory. [\#8499](https://github.com/neo4j/neo4j/pull/8499)

### Cypher

- Upgrade Cypher compiler dependency to 2.3.8 [\#8487](https://github.com/neo4j/neo4j/pull/8487)
- Increased use of NodeIndexSeek to wider range of cases. [\#8500](https://github.com/neo4j/neo4j/pull/8500)

    
    * Equality predicates on expressions of map literals and variables of map type
    * Index Nested Loop joins even when incoming horizon contained a query plan
- Better error messages for property assignment to invalid collections [\#8513](https://github.com/neo4j/neo4j/pull/8513)
- Attempting to apply `STARTS WITH`, `ENDS WITH`, or `CONTAINS` on a non-string now returns `null` [\#8517](https://github.com/neo4j/neo4j/pull/8517)
- Fix the error message for `toBoolean`, which was erroneously indicating that `Number` would be a correct input type. [\#8519](https://github.com/neo4j/neo4j/pull/8519)
- Fix eagerness for labels() function [\#8575](https://github.com/neo4j/neo4j/pull/8575)
- Remove cypher dependency on kernel IndexDescriptor [\#8618](https://github.com/neo4j/neo4j/pull/8618)

### Packaging

- Print a helpful message if JAVA_HOME is incorrectly defined [\#8445](https://github.com/neo4j/neo4j/pull/8445)

### Security

- Moved auth plugin api to separate module [\#8508](https://github.com/neo4j/neo4j/pull/8508)
- Generated SSL certificate files should only be readable by owner. [\#8510](https://github.com/neo4j/neo4j/pull/8510)
- Fix: logback conflict in enterprise security on embedded use [\#8526](https://github.com/neo4j/neo4j/pull/8526)
- Corrected description for procedure security settings [\#8531](https://github.com/neo4j/neo4j/pull/8531)
- Improved error messages for unsupported auth tokens [\#8533](https://github.com/neo4j/neo4j/pull/8533)
- Fix of the LDAP auth provider when configured for authorization but not authentication, in which case it would never assign any roles to users regardless of their actual roles. [\#8561](https://github.com/neo4j/neo4j/pull/8561)
- Improved LDAP Authorization support: [\#8574](https://github.com/neo4j/neo4j/pull/8574)

     * Augment `dbms.security.showCurrentUser` to show the active role set for the current user, regardless of the configured auth providers.
     * Fix a bug in the LDAP auth provider that causes authorization failures when LDAP authentication is disabled.
- Fix erroneous LDAP authorization cache expiry in multi-provider setup [\#8595](https://github.com/neo4j/neo4j/pull/8595)

### Causal Clustering

- Fix bug where network thread worker would stop if inbound channel queue was full [\#8450](https://github.com/neo4j/neo4j/pull/8450)
- Fix for bug where we'd say that an index didn't exist in the range if it was in the last range being stored [\#8466](https://github.com/neo4j/neo4j/pull/8466)

### Tools

- Fixed handling of paths with spaces in them on Windows [\#8514](https://github.com/neo4j/neo4j/pull/8514)
- Implement new `neo4j-admin backup` surface [\#8539](https://github.com/neo4j/neo4j/pull/8539)

    
    * consistency-check, if specified, is run for *both* full and
      incremental backup
    * Exit with clear error messages on failures with exit code 1
    * If incremental backup fails, the old backup is *moved*, and then it
      falls back to full backup
    * fallback behavior can be disabled if desired, in which case failures
      are reported directly and old backup is *not* moved

### Bolt Server

- Close network channel on Bolt handshake failure [\#8564](https://github.com/neo4j/neo4j/pull/8564)

### Cypher Shell

- Insist that username is not empty [\#67](https://github.com/neo4j/cypher-shell/pull/67)
- Fallback to plain `bolt://` when url scheme is `bolt+routing://` [\#69](https://github.com/neo4j/cypher-shell/pull/69)
- Fixed incorrect handling of bangs [!] in usernames/passwords [\#71](https://github.com/neo4j/cypher-shell/pull/71)

## 3.1.0


### Kernel

- Add deferred locks to a list of enterprise edition dependencies [\#8465](https://github.com/neo4j/neo4j/pull/8465)

## 3.1.0-RC1


### Kernel

- The default heuristic value for the `dbms.pagecache.memory.size` setting has been changed to work better in deployments where the configured available heap memory is very small, relative to the available system memory. A warning is now written to the log, when the page cache memory has not been explicitly configured. In embedded deployments, the result of `config.get( GraphDatabaseSettings.pagecache_memory )` will now be `null` instead a the computed heuristic, in order to indicate when the setting has not been explicitly configured. [\#8308](https://github.com/neo4j/neo4j/pull/8308)
- Setting dbms.tracer=null will no longer prevent the database from starting when metrics are enabled [\#8402](https://github.com/neo4j/neo4j/pull/8402)
- Fix a bug that could prevent recovery from finding the latest check point record in the logs, preventing adequate recovery of the store. [\#8418](https://github.com/neo4j/neo4j/pull/8418)

### Cypher

- Adds a module providing compile-time feedback on user-defined [\#8068](https://github.com/neo4j/neo4j/pull/8068)

    functions and procedures.
    
    This is a repackaging of https://github.com/fbiville/neo4j-sproc-compiler
    (branch 3.1) and has been relicensed to GPLv3 in the process.
    
    This module aims at providing compile-time feedback on user-defined
    functions and procedures, thus reducing the development feedback
    loop.
    
    As noted in the README, this does not and cannot entirely replace
    the existing runtime validation procedure. The compile-time
    annotation processor processes only, by definition, a single
    compilation unit at a time.
    
    For instance, duplicate detection can only be partially checked at
    compile-time.
- Fixes a bug with eagerness on property reads. [\#8295](https://github.com/neo4j/neo4j/pull/8295)

    
    Previous to this commit, the eagerness analysis system has been working with
    the assumption that the `QueryGraph` encodes all reads being done in a
    `PlannerQuery`. This is not correct, the `QueryHorizon` may also encode reads.
    This commit fixes eagerness issues related to property reads in the horizon,
    when those conflict with writes being done in the `QueryGraph`.
    
    Still left to do are reads made by functions in the horizon (`labels()`, `properties()`).
    Additionally, potential conflicts between reads in horizon and subsequent
    writes in the tail(s) of the PQs.
    
    Also fixed for the rule planner.
- Fixes a bug whereby previously-bound nodes were created when using `FOREACH` on a mixed-type collection [\#8367](https://github.com/neo4j/neo4j/pull/8367)

    
    Foreach on a mixed/Any type collection containing nodes should not
    create nodes already bound by the loop variable.
    
    Switches to use SemanticTable.isNode(_:String) which correctly infers node type.
- Fixed error in relationship direction in VarLengthExpand description [\#8368](https://github.com/neo4j/neo4j/pull/8368)
- `RETURN *` with `ORDER BY` should not leak internal variable names in the final result due to AST rewriting. [\#8389](https://github.com/neo4j/neo4j/pull/8389)
- Ensures that shortest path enforces relationship uniqueness when using the exhaustive fallback plan. This only applies to cases where a predicate require the exhaustive fallback plan. [\#8395](https://github.com/neo4j/neo4j/pull/8395)
- Solve bug when combining pattern comprehension and map projections [\#8406](https://github.com/neo4j/neo4j/pull/8406)
- Make sure all expressions are shown in plan descriptions [\#8421](https://github.com/neo4j/neo4j/pull/8421)

### Causal Clustering

- Store copies from a Read Replica could result in index files appearing in the top level database directory. This no longer is the case and index files are always placed in the correct subdirectory. [\#8425](https://github.com/neo4j/neo4j/pull/8425)
- do not allow message handling before being started [\#8427](https://github.com/neo4j/neo4j/pull/8427)
- Do not start read replica until store is up-to-date [\#8436](https://github.com/neo4j/neo4j/pull/8436)

### Browser

- Add support for the `bolt+routing` protocol when in a Causal Cluster [\#322](https://github.com/neo4j/neo4j-browser/pull/322)
- Give users feedback when setting :param [\#334](https://github.com/neo4j/neo4j-browser/pull/334)
- Reuse connections for heartbeat to not flood the security log with login items [\#335](https://github.com/neo4j/neo4j-browser/pull/335)

### Bolt Server

- Errors raised in unpacking should also be sent back to client [\#8192](https://github.com/neo4j/neo4j/pull/8192)
- Give client error message on all failures [\#8196](https://github.com/neo4j/neo4j/pull/8196)

## 3.1.0-M13-beta3


### Kernel

- Fixes importer issue which could hang shutdown during panic [\#8198](https://github.com/neo4j/neo4j/pull/8198)

### Cypher

- Support `CALL .. YIELD .. WHERE ..` [\#8200](https://github.com/neo4j/neo4j/pull/8200)
- asPrivateType not handling lists and maps [\#8225](https://github.com/neo4j/neo4j/pull/8225)
- Fixes a bug whereby the plan description for NestedExpression would fail [\#8241](https://github.com/neo4j/neo4j/pull/8241)

    
    Missing implementation of `toString` in `NestedPipeExpression` leads to regex-failure when trying to remove generated variables from the plan description and ending up with a `java.lang.IllegalArgumentException: Illegal group reference` instead of showing the plan.
- Fixes [#8249](https://github.com/neo4j/neo4j/issues/8249) - resolves a pattern comprehension bug [\#8252](https://github.com/neo4j/neo4j/pull/8252)

    
    After desugaring the map projection, it was not possible to find the original
    PatternComprehension object in the recorded scopes, and the rewriter would
    fail. By just changing the order, we can record the scope before desugaring
    the map projections.
- Fixes [#8239](https://github.com/neo4j/neo4j/issues/8239) - resolves an issue when attempting to access the labels of a node that has just been deleted [\#8256](https://github.com/neo4j/neo4j/pull/8256)

    
    If the node is deleted at the same time as we are trying to access the labels
    of that node there is a significant risk that we will have a `NullPointerException`.
    Instead of an error we should just return an empty iterator for that case.
- Fix a bug where aliasing of aggregations caused queries to fail in semantic checking. [\#8278](https://github.com/neo4j/neo4j/pull/8278)

### Packaging

- Fixed `neo4j install-service` on Windows 7 [\#8242](https://github.com/neo4j/neo4j/pull/8242)

### Security

- Support username and metadata in TransactionData events [\#8184](https://github.com/neo4j/neo4j/pull/8184)
- Add `AuthorizationExpired` exception to plugin API so that clients can differentiate between cache expiry requiring a simple reauthentication and more serious failures [\#8193](https://github.com/neo4j/neo4j/pull/8193)
- Fixed trailing quote in default value in neo4j.conf which leads to syntax error if uncommented [\#8206](https://github.com/neo4j/neo4j/pull/8206)
- Changed security setting names to have more consistent differentiation between authentication and authorization settings [\#8208](https://github.com/neo4j/neo4j/pull/8208)
- Changed auth plugins to log to security.log instead of debug.log and exposed security log level in config as `dbms.logs.security.level` [\#8224](https://github.com/neo4j/neo4j/pull/8224)
- Add config options for default and wildcard procedure `allowed` roles [\#8245](https://github.com/neo4j/neo4j/pull/8245)
- Added config settings for LDAP connection and read timeouts [\#8255](https://github.com/neo4j/neo4j/pull/8255)
- Renamed realm to provider in auth plugin api, to be consistent with docs and settings [\#8260](https://github.com/neo4j/neo4j/pull/8260)
- Added column to `dbms.procedures` in enterprise, listing roles allowed to execute the procedure [\#8262](https://github.com/neo4j/neo4j/pull/8262)
- Removed support for annotation control over procedure execution [\#8272](https://github.com/neo4j/neo4j/pull/8272)
- Added `neo4j-admin set-default-admin` command for selecting default admin when upgrading from multi-user community to enterprise [\#8286](https://github.com/neo4j/neo4j/pull/8286)
- Supported SecurityContext.isAdmin method in community so procedure code that requests admin rights can be identical between community and enterprise [\#8291](https://github.com/neo4j/neo4j/pull/8291)

### High Availability

- Adds configuration settings for ordering branch handling and store copying on slaves [\#8234](https://github.com/neo4j/neo4j/pull/8234)

### Causal Clustering

- Improved descriptions for id allocation settings [\#8170](https://github.com/neo4j/neo4j/pull/8170)
- Handle network partitions: send heartbeat acknowledgements from the follower back to the leader [\#8236](https://github.com/neo4j/neo4j/pull/8236)
- Handle network partitions: make leader step down at election timeout in absence of heartbeat responses. [\#8266](https://github.com/neo4j/neo4j/pull/8266)
- Fix: bug with streaming of store files that grow during the streaming process [\#8270](https://github.com/neo4j/neo4j/pull/8270)
- Fix: remove unnecessary delay on startup [\#8283](https://github.com/neo4j/neo4j/pull/8283)

### Tools

- Improved `neo4j-admin help` output. [\#8160](https://github.com/neo4j/neo4j/pull/8160)
- Location of consistency check report can be specified for `neo4j-admin check-consistency` and `neo4j-admin backup` [\#8279](https://github.com/neo4j/neo4j/pull/8279)
- Fixed path calculations in `neo4j-admin dump` and `neo4j-admin load` [\#8288](https://github.com/neo4j/neo4j/pull/8288)

    - specifying `--to=foo` which previously didn't work is now equivalent to `--to=./foo`
    - now follows symlinks, in case the database directory is a symlink for example
    - improved formatting of all help texts

### Browser

- Enable :queries command only when procedure is available [\#301](https://github.com/neo4j/neo4j-browser/pull/301)
- Sort user roles alphabetically in user admin frame [\#302](https://github.com/neo4j/neo4j-browser/pull/302)

### Docker

- Renamed variables related to causal clustering (previously core-edge) [\#62](https://github.com/neo4j/docker-neo4j/pull/62)

## 3.1.0-M12-beta2


### Kernel

- Add possibility to use label store as a source of affected nodes for schema index creation. [\#7915](https://github.com/neo4j/neo4j/pull/7915)
- Added status code for AcquireLockTimeoutException [\#8098](https://github.com/neo4j/neo4j/pull/8098)
- Fix number of fields growth in legacy indexes [\#8101](https://github.com/neo4j/neo4j/pull/8101)
- Enforce write privileges for token writes [\#8113](https://github.com/neo4j/neo4j/pull/8113)

### Cypher

- Ensures property tokens are not attempted to be created on read operations [\#8100](https://github.com/neo4j/neo4j/pull/8100)
- User-defined functions and procedures will now print a more helpful error message, including its signature, when used erroneously. [\#8177](https://github.com/neo4j/neo4j/pull/8177)

### Packaging

- Merge `neo4j-wrapper.conf` into `neo4j.conf` when upgrading on Debian. [\#8187](https://github.com/neo4j/neo4j/pull/8187)

### Security

- Keep a snapshot of the authorization state for the life time of a transaction [\#8114](https://github.com/neo4j/neo4j/pull/8114)
- Use secure hasher in ldap realm [\#8158](https://github.com/neo4j/neo4j/pull/8158)

### Causal Clustering

- Fix bug in core catchup [\#8119](https://github.com/neo4j/neo4j/pull/8119)
- Reload commit process on edges after a database copy [\#8125](https://github.com/neo4j/neo4j/pull/8125)
- Document CE settings [\#8130](https://github.com/neo4j/neo4j/pull/8130)
- Do not panic when copy snapshot fails [\#8139](https://github.com/neo4j/neo4j/pull/8139)
- Timed out handlers should stop their work [\#8145](https://github.com/neo4j/neo4j/pull/8145)
- Make catchup inactivity timeout configurable [\#8148](https://github.com/neo4j/neo4j/pull/8148)
- Fix deadlock on stopping the BatchingTxApplier [\#8168](https://github.com/neo4j/neo4j/pull/8168)

### Tools

- CSV import is implied if no mode is specified in `neo4j-admin`. [\#8057](https://github.com/neo4j/neo4j/pull/8057)
- Fixed a bug that caused `neo4j-admin import` to delete an existing database. [\#8104](https://github.com/neo4j/neo4j/pull/8104)
- Fixed `neo4j-admin restore` so that `--force` does not overwrite a running database [\#8122](https://github.com/neo4j/neo4j/pull/8122)
- Fixed a race condition in `neoj4-import` with ID groups which would have some correct relationships considered invalid and logged into bad.log instead [\#8135](https://github.com/neo4j/neo4j/pull/8135)
- Fixed `neo4j-admin backup` printing to stdout [\#8176](https://github.com/neo4j/neo4j/pull/8176)

### Config

- Heap size config setting is no longer hardcoded to Mb [\#8138](https://github.com/neo4j/neo4j/pull/8138)

    
    It is now possible to use the standard java suffixes as a unit `k|K|m|M|g|G`. For backwards-compatibility reasons, if no unit is specified we will still assume you mean Megabytes.
- Fixed parsing of config values with trailing spaces [#8149](https://github.com/neo4j/neo4j/issues/8149) [\#8165](https://github.com/neo4j/neo4j/pull/8165)

### Browser

- Rename command :qs -> :queries [\#270](https://github.com/neo4j/neo4j-browser/pull/270)
- Include the server version in the beta docs url [\#282](https://github.com/neo4j/neo4j-browser/pull/282)
- Show 'beta' welcome frame for pre-releases to promote new features and how users can send us feedback. [\#288](https://github.com/neo4j/neo4j-browser/pull/288)

### Bolt Server

- Nicer error message when using null keys in maps [\#8169](https://github.com/neo4j/neo4j/pull/8169)

### Cypher Shell

- Made semicolons optional for shell commands [\#55](https://github.com/neo4j/cypher-shell/pull/55)
- Added version of connected Neo4j to welcome message [\#56](https://github.com/neo4j/cypher-shell/pull/56)
- Fixed lack of interactive detection on Windows [\#57](https://github.com/neo4j/cypher-shell/pull/57)

    - Now always uses interactive mode on Windows by default
    - If non-interactive mode is desired (for scripting) then a new flag `--non-interactive` has been added

### Misc

- Improved `http.log` output in case of nulls [\#8124](https://github.com/neo4j/neo4j/pull/8124)

## 3.1.0-BETA1


### Kernel

- Retry count store lookup in case of concurrent state change. [\#8003](https://github.com/neo4j/neo4j/pull/8003)
- Improved message when store upgrade can't be done [\#8023](https://github.com/neo4j/neo4j/pull/8023)
- Bump high limit store version for 3.1 release. [\#8078](https://github.com/neo4j/neo4j/pull/8078)

    Stores created with milestone store versions are no longer acceptable.
- Fix problem where terminating transaction from a different thread could end up terminating wrong transaction when using nested transactions. This could occur when one user attempts to terminate another user's transaction, but incorrectly ends up having their own transaction terminated. [\#8084](https://github.com/neo4j/neo4j/pull/8084)

### Cypher

- Faster planning for cartesian products [\#8046](https://github.com/neo4j/neo4j/pull/8046)
- Fix bug around IN predicate in Cypher [\#8053](https://github.com/neo4j/neo4j/pull/8053)
- Improved list handling [\#8055](https://github.com/neo4j/neo4j/pull/8055)
- Fixed bug with `allowed` procedure annotation impacting later parts of same cypher query [\#8073](https://github.com/neo4j/neo4j/pull/8073)

### Security

- Fixed missing logging of password change via init over Bolt [\#8040](https://github.com/neo4j/neo4j/pull/8040)
- Made dbms.security.showCurrentUser procedure show authenticated user even if native security realm is not used [\#8074](https://github.com/neo4j/neo4j/pull/8074)
- Refine behavior of community and enterprise support for dynamic auth managers [\#8083](https://github.com/neo4j/neo4j/pull/8083)

    - Remove support for dynamic auth manager loading from community, this will be enterprise only
    - Disables enterprise from falling back to community auth manager on security initialization errors, so config mistakes will correctly result in server startup failure
    - Removes availability of native user and role management procedures when native realm/provider is not enabled [#06a26bc1](https://github.com/neo4j/neo4j/pull/8083/commits/06a26bc15ccb75fdfaea8c44b7a6cfca857f9b67)
    - Fixed issue with `changeUserPassword` command terminating the user session [#27eefe2b](https://github.com/neo4j/neo4j/pull/8083/commits/27eefe2b60ab3edd4d1228cda51ba3943d495dec)
- Simplify setting initial database password using `neo4j-admin` command-line tool [\#8088](https://github.com/neo4j/neo4j/pull/8088)

    - Remove `users` and `roles` command from `neo4j-admin` [#8079](https://github.com/neo4j/neo4j/pull/8079)
    - Create a new `set-initial-password` command for first-time setting of password on offline database
    - User and role management is now only available in online database through procedures
- Replace 'realm' with 'auth_provider' in neo4j.conf security settings [\#8091](https://github.com/neo4j/neo4j/pull/8091)

### High Availability

- Increases the default ha.heartbeat_timeout value to 40s [\#8081](https://github.com/neo4j/neo4j/pull/8081)

### Causal Clustering

- Sets the default core_edge.join_catch_up_timeout to 7s [\#8082](https://github.com/neo4j/neo4j/pull/8082)
- core-edge: fix concurrency issues for exposed raft state [\#8093](https://github.com/neo4j/neo4j/pull/8093)

### Browser

- List and kill running queries with the new command `:qs` [\#240](https://github.com/neo4j/neo4j-browser/pull/240)
- See Core-Edge cluster in `:sysinfo` and connect to individual members [\#249](https://github.com/neo4j/neo4j-browser/pull/249)
- Update neo4j-driver to 1.1.0 [\#250](https://github.com/neo4j/neo4j-browser/pull/250)
- Bolt query execution time is now timed on the server side. [\#254](https://github.com/neo4j/neo4j-browser/pull/254)
- Update links to docs on pre-releases to 'beta' [\#260](https://github.com/neo4j/neo4j-browser/pull/260)

### Bolt Server

- Ignore ACK_FAILURE messages when in INTERRUPTED state. [\#8080](https://github.com/neo4j/neo4j/pull/8080)

### Docker

- Fix custom password still requiring a change [\#55](https://github.com/neo4j/docker-neo4j/pull/55)
- Add Causaul Clustering support to Docker image [\#56](https://github.com/neo4j/docker-neo4j/pull/56)

## 3.1.0-M10


### Kernel

- Enhance high limit record format to allow relationship types to take up to 24 bits instead of 16 as it was previously, allowing for many more relationship types than before. [\#7800](https://github.com/neo4j/neo4j/pull/7800)
- Fixes [#7204](https://github.com/neo4j/neo4j/issues/7204) an issue where log rotation sometimes would cut a transaction in half making it problematic for recovery to read such transactions. Transactions are now never split into multiple log files. Any db experiencing this issue can now also start that db with this fix included due to improved log reading abilities. [\#7895](https://github.com/neo4j/neo4j/pull/7895)
- (Enterprise-only) Bumps store version for change in high-limit format. This requires setting `dbms.allow_format_migration=true` config for stores using that format, although no actual store upgrade will be performed since it's a backwards compatible change. The store will be marked as being of the newer version so that older version can't start on an upgraded store. [\#7916](https://github.com/neo4j/neo4j/pull/7916)
- Lock node without relationships during detach delete. Fixes: [#7771](https://github.com/neo4j/neo4j/issues/7771) [\#7991](https://github.com/neo4j/neo4j/pull/7991)

### Cypher

- Suggestion: user-defined functions [\#7851](https://github.com/neo4j/neo4j/pull/7851)
- Tweaks to query re-planning [\#7881](https://github.com/neo4j/neo4j/pull/7881)
- Handle equivalence of collections containing null [\#7936](https://github.com/neo4j/neo4j/pull/7936)
- Fixes [#7903](https://github.com/neo4j/neo4j/issues/7903) - resolves a type-checking bug for `toInt()` [\#7982](https://github.com/neo4j/neo4j/pull/7982)
- Refactor type checking for functions and expressions [\#7989](https://github.com/neo4j/neo4j/pull/7989)
- Fix type checking bugs related to mixed-type literal lists [\#7992](https://github.com/neo4j/neo4j/pull/7992)
- Make `IN` work with list slices and subscripts [\#8015](https://github.com/neo4j/neo4j/pull/8015)
- Deprecate rule planner [\#8027](https://github.com/neo4j/neo4j/pull/8027)

### Packaging

- Debian packages now provide upgrade instructions when upgrading from 2.x to 3.x [\#7695](https://github.com/neo4j/neo4j/pull/7695)
- Fixed a bug in the Debian packages which caused an "upgrading from 2.x" warning to be printed even when upgrading from 3.x [\#7918](https://github.com/neo4j/neo4j/pull/7918)

### Security

- Log all security related events to the new security.log file [\#7820](https://github.com/neo4j/neo4j/pull/7820)
- Support custom security plugins for authentication and authorization [\#7839](https://github.com/neo4j/neo4j/pull/7839)
- Automatically reload auth files from disk every 5 seconds to enable external changes and externally driven cluster synchronisation [\#7890](https://github.com/neo4j/neo4j/pull/7890)
- Added procedure to clear authentication and authorization cache so admin can accelerate changes from cached providers like LDAP [\#7932](https://github.com/neo4j/neo4j/pull/7932)
- Fixed problem on windows with security log not being closed before backup is run, by tying it to the lifecycle shutdown [\#7949](https://github.com/neo4j/neo4j/pull/7949)
- Fixed unnecessary stack trace logging of authentication failure [\#7974](https://github.com/neo4j/neo4j/pull/7974)
- Terminate Bolt connection on authorization expiration with specific status code so client apps can differentiate between cache expiry and invalid credentials [\#7976](https://github.com/neo4j/neo4j/pull/7976)
- Disallow deleting final user in neo4j-admin to match server behaviour [\#8017](https://github.com/neo4j/neo4j/pull/8017)
- Simplify security realm configuration to require only the single line dbms.security.realm=name for most configs [\#8034](https://github.com/neo4j/neo4j/pull/8034)

### High Availability

- Update ha component lifecycle to make sure we have only one active update puller on slaves [\#7909](https://github.com/neo4j/neo4j/pull/7909)
- Includes reason for master replying NOT_LOCKED [\#7975](https://github.com/neo4j/neo4j/pull/7975)

### Tools

- Added `check-consistency` command to `neo4j-admin` [\#7676](https://github.com/neo4j/neo4j/pull/7676)

    The previous method of invoking the consistency checker manually via `org.neo4j.consistency.ConsistencyCheckTool` is deprecated and will be removed in a future release.
- Added `roles` command to `neo4j-admin` [\#7908](https://github.com/neo4j/neo4j/pull/7908)
- Deprecated `neo4j-backup` [\#7950](https://github.com/neo4j/neo4j/pull/7950)

    
    The new `neo4j-admin backup` command provides the same functionality.
- Deprecated `neo4j-import` [\#7954](https://github.com/neo4j/neo4j/pull/7954)

    
    Import should now be done using the new `neo4j-admin import` command.

### Procedures

- Added procedures for listing and killing currently running queries [\#7883](https://github.com/neo4j/neo4j/pull/7883)
- Added dbms.setTXMetaData procedure for setting application and query specific data that can clarify the results of `listQueries` results or query log entries [\#7943](https://github.com/neo4j/neo4j/pull/7943)

### Browser

- Get Bolt address from server discovery service [\#199](https://github.com/neo4j/neo4j-browser/pull/199)
- Query parameter support added [\#218](https://github.com/neo4j/neo4j-browser/pull/218)
- Persist visualization auto-complete of relationships and add it to Settings Drawer. [\#220](https://github.com/neo4j/neo4j-browser/pull/220)
- Cypher frame now only loads ascii table results when required [\#225](https://github.com/neo4j/neo4j-browser/pull/225)
- Enable Bolt setting by default [\#229](https://github.com/neo4j/neo4j-browser/pull/229)

### Bolt Server

- Race conditions in ChunkedOutput [\#7963](https://github.com/neo4j/neo4j/pull/7963)
- Terminate PERIODIC COMMIT queries [\#8038](https://github.com/neo4j/neo4j/pull/8038)
- Always close transactions [\#8042](https://github.com/neo4j/neo4j/pull/8042)

### Cypher Shell

- Added option `--debug` to get additional information in case of errors [\#41](https://github.com/neo4j/cypher-shell/pull/41)

## 3.1.0-M09


### Kernel

- Update store version, allow db migrator to skip migration of compatible formats during upgrade. [\#7785](https://github.com/neo4j/neo4j/pull/7785)
- Enhance execution guard to be applicable for all transactions [\#7808](https://github.com/neo4j/neo4j/pull/7808)

    - Added `dbms.transaction.timeout` configuration option
    - Allow starting transaction with custom timeout
    - Deprecated `unsupported.dbms.executiontime_limit.time` configuration option
    - Deprecated `unsupported.dbms.executiontime_limit.enabled` configuration option
    - Renamed `dbms.transaction_timeout` configuration option to `dbms.rest.transaction.idle_timeout`

### Security

- Introduce custom caching for authorization and authentication info [\#7830](https://github.com/neo4j/neo4j/pull/7830)
- Support the ability for client applications to specify which authorizing realm to use when logging in [\#7877](https://github.com/neo4j/neo4j/pull/7877)

### Tools

- Add dump and load commands to neo4j-admin [\#7791](https://github.com/neo4j/neo4j/pull/7791)

### Server

- Fixed misleading error message on https port conflict [\#7854](https://github.com/neo4j/neo4j/pull/7854)

### Procedures

- Added procedure listing active queries [\#7816](https://github.com/neo4j/neo4j/pull/7816)
- Added descriptions to all security procedures [\#7848](https://github.com/neo4j/neo4j/pull/7848)

## 3.1.0-M08


### Kernel

- Automatically rebuild indexes that fail to open on startup. [\#7745](https://github.com/neo4j/neo4j/pull/7745)
- Faster import tool due to ability to better utilize all available resources and higher I/O saturation. [\#7790](https://github.com/neo4j/neo4j/pull/7790)
- Fixes an issue where multi-partition indexes would, during startup, sometimes not be recognized as ONLINE when in fact they were. This would result in an unnecessary full population of the index [\#7826](https://github.com/neo4j/neo4j/pull/7826)

### Cypher

- Fixed inability to use returned point types as parameters to later queries [\#7757](https://github.com/neo4j/neo4j/pull/7757)

### Packaging

- Debian package now depends on headless java runtime [\#7748](https://github.com/neo4j/neo4j/pull/7748)

### Security

- Add user management commands to neo4j-admin: list, create, delete and set-password [\#7730](https://github.com/neo4j/neo4j/pull/7730)
- Fixed grammar of security feature error messages [\#7744](https://github.com/neo4j/neo4j/pull/7744)
- Moved user management to community edition [\#7768](https://github.com/neo4j/neo4j/pull/7768)
- User names will now be included in the query log [\#7786](https://github.com/neo4j/neo4j/pull/7786)
- Refined security procedure names and namespace [\#7793](https://github.com/neo4j/neo4j/pull/7793)
- Changed default to `--requires-password-change=true` for `neo4j-admin users create` [\#7813](https://github.com/neo4j/neo4j/pull/7813)
- Add requirePasswordChange with a default of true to all procedures that enable access for a user [\#7815](https://github.com/neo4j/neo4j/pull/7815)
- Fix parsing of group-to-role mapping to support full AD/LDAP distinguished names [\#7824](https://github.com/neo4j/neo4j/pull/7824)
- Add support for secure LDAP (StartTLS, LDAPS) [\#7828](https://github.com/neo4j/neo4j/pull/7828)

### Procedures

- Add procedures to create and delete roles (`dbms.createRole()` and `dbms.deleteRole()`) [\#7788](https://github.com/neo4j/neo4j/pull/7788)
- Support warnings on usage of deprecated procedures [\#7807](https://github.com/neo4j/neo4j/pull/7807)

### Cypher Shell

- Added option (`--encryption`) to choose between encrypted and unencrypted communication with the server [\#36](https://github.com/neo4j/cypher-shell/pull/36)

## 3.1.0-M07


### Kernel

- Don't take locks for entities created in the same transaction. [\#7628](https://github.com/neo4j/neo4j/pull/7628)
- allow to access transaction id and transaction commit time on afterCommit in TransactionEventHandlers [\#7632](https://github.com/neo4j/neo4j/pull/7632)
- Open lucene indexes in read only mode when database started in read only mode (not applicable to ha setup) to prevent cases when usage of interrupts will result in deleted index. [\#7657](https://github.com/neo4j/neo4j/pull/7657)
- Speeding up enterprise 'high limit' record format by adding possibility to store small records in a fixed references form to avoid variable length encoding/decoding costs [\#7670](https://github.com/neo4j/neo4j/pull/7670)

### Tools

- Add `import` to new AdminTool. [\#7667](https://github.com/neo4j/neo4j/pull/7667)

### Cypher Shell

- Added modes: verbose/plain. Verbose displays more information and is intended for interactive use. Plain displays only the data from queries, intended for scripting [\#23](https://github.com/neo4j/cypher-shell/pull/23)
- Added multiline statement support [\#25](https://github.com/neo4j/cypher-shell/pull/25)

## 3.1.0-M06


### Kernel

- Fixed exception thrown when iterating over `reverseNodes()` if `Path` was a single node long [#7609](https://github.com/neo4j/neo4j/issues/7609) [\#7619](https://github.com/neo4j/neo4j/pull/7619)
- Fixes an issue where failure during forcing of transaction log after multiple concurrent threads appending to it wouldn't have all threads notice the kernel panic before marking their transactions as committed. In rare cases the effect may be that there could be a skipped transaction id in the otherwise sequential gap-free transaction log. [\#7621](https://github.com/neo4j/neo4j/pull/7621)
- Open lucene indexes in read only mode when database started in read only mode (not applicable to ha setup) to prevent cases when usage of interrupts will result in deleted index. [\#7651](https://github.com/neo4j/neo4j/pull/7651)

### Security

- Support user flags in listUsers and showCurrentUser [\#7548](https://github.com/neo4j/neo4j/pull/7548)
- Added set-password command to neo4j-admin [\#7586](https://github.com/neo4j/neo4j/pull/7586)

### Tools

- Relationship groups chains are defragmented so that dense nodes are read more efficiently. This was recently changed as part of importing relationships per type due to high memory usage. With this change the memory requirements are unchanged, but adds the benefit of relationship groups being co-located on disk per node. [\#7435](https://github.com/neo4j/neo4j/pull/7435)

### Browser

- Update neo4j js driver to 1.0.3 [\#189](https://github.com/neo4j/neo4j-browser/pull/189)

### Misc

- Included a new `cypher-shell` [\#7501](https://github.com/neo4j/neo4j/pull/7501)
- Fix missing config-migrator in neo4j-desktop [\#7517](https://github.com/neo4j/neo4j/pull/7517)
- Made possible to allow node id reuse using 'dbms.ids.reuse.types.override' setting. [\#7600](https://github.com/neo4j/neo4j/pull/7600)

## 3.1.0-M05


### Kernel

- Safe freeing of ids for HA slaves [\#7477](https://github.com/neo4j/neo4j/pull/7477)
- Safe freeing of ids for HA slaves [\#7511](https://github.com/neo4j/neo4j/pull/7511)
- Allow relationship ids to be reused [\#7555](https://github.com/neo4j/neo4j/pull/7555)

### Security

- Multi-realm enterprise auth manager with LDAP [\#7431](https://github.com/neo4j/neo4j/pull/7431)
- Added mode to Procedure annotation, deprecates PerformsWrites [\#7451](https://github.com/neo4j/neo4j/pull/7451)
- Do not logout user on password change [\#7455](https://github.com/neo4j/neo4j/pull/7455)
- Protects admins from deleting themselves, suspending themselves, or removing themselves from the admin role. [\#7462](https://github.com/neo4j/neo4j/pull/7462)
- Authorization through LDAP group to role mapping [\#7480](https://github.com/neo4j/neo4j/pull/7480)
- Mixing old and new procedure annotation is not supported [\#7488](https://github.com/neo4j/neo4j/pull/7488)
- Added listTransactions and terminateTransactionsForUser procedures for managing transactions [\#7490](https://github.com/neo4j/neo4j/pull/7490)
- Improve procedure context - provide only AuthSubject, use only exceptions with status codes [\#7512](https://github.com/neo4j/neo4j/pull/7512)
- Improve security error messages, using correct status codes [\#7515](https://github.com/neo4j/neo4j/pull/7515)
- Limit restrict on transaction access mode [\#7519](https://github.com/neo4j/neo4j/pull/7519)
- Added graceful handling of termination of all own transactions for any user [\#7520](https://github.com/neo4j/neo4j/pull/7520)
- Procedures for managing bolt sessions [\#7532](https://github.com/neo4j/neo4j/pull/7532)
- Kick out user on deleteUser, suspendUser or changeUserPassword [\#7539](https://github.com/neo4j/neo4j/pull/7539)

### Tools

- Fixed an argument parsing bug in neo4j-import when multiple csv-files were specified on Windows [\#7292](https://github.com/neo4j/neo4j/pull/7292)

### Procedures

- Support for default parameters in procedures, [\#7424](https://github.com/neo4j/neo4j/pull/7424)

### Misc

- Fixes a problem where deleted property record ids may be reused twice after a role switch in HA, causing properties to be overwritten [\#7342](https://github.com/neo4j/neo4j/pull/7342)
- Merged `neo4j-wrapper.conf` and `neo4j.conf` into a single configuration file. `neo4j-wrapper.conf` is still parsed if it exists for backward compatibility's sake. [\#7351](https://github.com/neo4j/neo4j/pull/7351)

## 3.1.0-M04


### Kernel

- Transaction termination aware locks [\#7343](https://github.com/neo4j/neo4j/pull/7343)
- Fixes issue with relationship group type overflow [\#7363](https://github.com/neo4j/neo4j/pull/7363)
- Fixed NPE after reopen of IndexReader in legacy index [\#7380](https://github.com/neo4j/neo4j/pull/7380)

### Security

- Fixed predefined roles for enterprise-auth-manager [\#7421](https://github.com/neo4j/neo4j/pull/7421)

### Browser

- Update Neo4j JS Driver to 1.0.2 [\#179](https://github.com/neo4j/neo4j-browser/pull/179)

## 3.1.0-M03


### Kernel

- Automatic detection of record format [\#7141](https://github.com/neo4j/neo4j/pull/7141)
- Update default settings for non unique index sampling, sampler set initial size evaluation. [\#7160](https://github.com/neo4j/neo4j/pull/7160)
- Reading properties scales better by no longer needing to acquire read locks. [\#7179](https://github.com/neo4j/neo4j/pull/7179)

    This also removes `experimental.use_read_locks_on_property_reads` setting.
- Fixes issue with map size in IndexDefineCommand [\#7213](https://github.com/neo4j/neo4j/pull/7213)
- Fixes an issue with wrong degrees in import-tool [\#7224](https://github.com/neo4j/neo4j/pull/7224)
- Fix very rare decoding bug with dynamic records, where unused records would temporarily appear to be in use and contain garbage data [\#7310](https://github.com/neo4j/neo4j/pull/7310)
- Reintroduced read locks on property reads until discovered issues have been resolved [\#7348](https://github.com/neo4j/neo4j/pull/7348)

### Cypher

- Resolved ambiguity with Geographic and Cartesian CRS [\#7165](https://github.com/neo4j/neo4j/pull/7165)
- Fix bug in the IN operator [\#7190](https://github.com/neo4j/neo4j/pull/7190)
- Remove ExtendedExecutionResult and ExtendedPlanDescription [\#7191](https://github.com/neo4j/neo4j/pull/7191)
- Error message for aggregation as procedure input [\#7197](https://github.com/neo4j/neo4j/pull/7197)
- Set a user-agent in http when using load csv [\#7210](https://github.com/neo4j/neo4j/pull/7210)
- Handle deleted entities in property operations [\#7217](https://github.com/neo4j/neo4j/pull/7217)
- performance fix for toInt in Cypher [\#7247](https://github.com/neo4j/neo4j/pull/7247)
- Allow auto-parametrization to handle lists [\#7248](https://github.com/neo4j/neo4j/pull/7248)
- Add special faster handling of IN when checking constant collections [\#7253](https://github.com/neo4j/neo4j/pull/7253)
- Apply predicates in VarExpand, not in filter [\#7294](https://github.com/neo4j/neo4j/pull/7294)
- Make IN checking faster [\#7326](https://github.com/neo4j/neo4j/pull/7326)

### Packaging

- Work around for OpenJDK9 being in Ubuntu 16.04 repos [#7188](https://github.com/neo4j/neo4j/issues/7188) [\#7222](https://github.com/neo4j/neo4j/pull/7222)
- Fix path resolution in service scripts [\#7231](https://github.com/neo4j/neo4j/pull/7231)
- Fix: `NEO4J_ULIMIT_NOFILE` is now respected on Debian package service restart [\#7269](https://github.com/neo4j/neo4j/pull/7269)

### Security

- Minimal enterprise auth manager [\#7108](https://github.com/neo4j/neo4j/pull/7108)
- Give default user access rights in enterprise [\#7230](https://github.com/neo4j/neo4j/pull/7230)
- Fix credentials check on password change required [\#7246](https://github.com/neo4j/neo4j/pull/7246)
- Create user procedure [\#7266](https://github.com/neo4j/neo4j/pull/7266)
- 3.1 user role management [\#7297](https://github.com/neo4j/neo4j/pull/7297)
- Added user deletion procedure [\#7301](https://github.com/neo4j/neo4j/pull/7301)

### Tools

- Errors related to input data will not print stack trace unless supplying --stacktrace [\#7263](https://github.com/neo4j/neo4j/pull/7263)

### Misc

- Improved logging in online backup [\#7287](https://github.com/neo4j/neo4j/pull/7287)

## 3.1.0-M02


### Kernel

- Handling of unused records in property chain [\#7060](https://github.com/neo4j/neo4j/pull/7060)
- Safe freeing of aggressively reused ids [\#7072](https://github.com/neo4j/neo4j/pull/7072)
- Fix rare record decoding exceptions caused by page reads racing with page writes to the same record, or page eviction. [\#7089](https://github.com/neo4j/neo4j/pull/7089)
- Prevents null from being added to legacy indexes [\#7097](https://github.com/neo4j/neo4j/pull/7097)
- Fix problem running MERGE inside FOREACH in compatibility mode [\#7146](https://github.com/neo4j/neo4j/pull/7146)
- Fix bug with partitioned index document update when document will be added to each partition. [\#7153](https://github.com/neo4j/neo4j/pull/7153)

### Cypher

- Do not return internal point type [\#7104](https://github.com/neo4j/neo4j/pull/7104)
- Fix #7046: Cannot return paths from procedures [\#7105](https://github.com/neo4j/neo4j/pull/7105)
- Remove compiled runtime from 2.3 [\#7107](https://github.com/neo4j/neo4j/pull/7107)
- Fix problem with PERIODIC COMMIT in the shell [\#7109](https://github.com/neo4j/neo4j/pull/7109)
- Fix #7087: Procedures yielding collection of nodes are treated as sin… [\#7112](https://github.com/neo4j/neo4j/pull/7112)
- Improved error handling for spatial points [\#7120](https://github.com/neo4j/neo4j/pull/7120)
- Pattern Comprehension and Map Projection [\#7125](https://github.com/neo4j/neo4j/pull/7125)
- Better error messages for percentile functions [\#7142](https://github.com/neo4j/neo4j/pull/7142)
- Misc improvements for LOAD CSV [\#7149](https://github.com/neo4j/neo4j/pull/7149)
- Fix issue when removing properties from variables that have unknown type [\#7152](https://github.com/neo4j/neo4j/pull/7152)
- NodeIndexScan should not claim to solve regexp [\#7157](https://github.com/neo4j/neo4j/pull/7157)
- Allow ToString to defer some type checks to runtime [\#7169](https://github.com/neo4j/neo4j/pull/7169)

### Packaging

- Added ability to set max number of open files in `/etc/default/neo4j` (default behavior remains unchanged) [\#7095](https://github.com/neo4j/neo4j/pull/7095)
- Add a debian default file with sensible ulimit [\#7111](https://github.com/neo4j/neo4j/pull/7111)
- Neo4j can now be started on OS X if only Java 8 is installed [#6895](https://github.com/neo4j/neo4j/issues/6895) [\#7113](https://github.com/neo4j/neo4j/pull/7113)

### Security

- Load auth manager as a service [\#6721](https://github.com/neo4j/neo4j/pull/6721)
- Disable user service when auth is disabled [\#7130](https://github.com/neo4j/neo4j/pull/7130)

### Tools

- Consistency checker defaults logs directory to db directory [\#6935](https://github.com/neo4j/neo4j/pull/6935)
- Do not resolve filepath '-' in neo4j-shell [\#7090](https://github.com/neo4j/neo4j/pull/7090)

### Config

- Rename the old dbms.querylog.filename setting to mark it as internal [\#7093](https://github.com/neo4j/neo4j/pull/7093)

### Misc

- use GeoJSON for point serialisation in rest [\#7119](https://github.com/neo4j/neo4j/pull/7119)

## 3.1.0-M01


### Kernel

- Bigger page size during import [\#6611](https://github.com/neo4j/neo4j/pull/6611)
- Process all property updates from particular node as single update during index population [\#6624](https://github.com/neo4j/neo4j/pull/6624)
- Fixes issue with incremental backup failing with invalid high id [\#6627](https://github.com/neo4j/neo4j/pull/6627)
- Fix record counting in legacy CC [\#6697](https://github.com/neo4j/neo4j/pull/6697)
- Adversarial and Devious PageCacheRule [\#6712](https://github.com/neo4j/neo4j/pull/6712)
- Fix for rare permanent self-deadlocks in the Enterprise lock manager [#6654](https://github.com/neo4j/neo4j/issues/6654) [\#6754](https://github.com/neo4j/neo4j/pull/6754)
- Safe release of outdated entries in TimedRepository [\#6782](https://github.com/neo4j/neo4j/pull/6782)
- More efficient reference decoding [\#6819](https://github.com/neo4j/neo4j/pull/6819)
- Remove possibility to recover database directly from consistency checker, remove -recovery option. [\#6830](https://github.com/neo4j/neo4j/pull/6830)
- Change counts store to write -1 as trailer when empty. [\#6849](https://github.com/neo4j/neo4j/pull/6849)
- Dynamic configuration of record format specific settings [\#6864](https://github.com/neo4j/neo4j/pull/6864)
- Restrict custom IO configurations from performing store copy. [\#6901](https://github.com/neo4j/neo4j/pull/6901)
- Fix deadlock caused by different lock ordering on nodes for relationships [\#6930](https://github.com/neo4j/neo4j/pull/6930)
- Add a default configuration for dbms.checkpoint.iops.limit in EE [\#6949](https://github.com/neo4j/neo4j/pull/6949)
- Switch to standard record format in all editions and tools [\#6953](https://github.com/neo4j/neo4j/pull/6953)
- Safe percentage reporting of migration step, fix progress monitor for batch import [\#6971](https://github.com/neo4j/neo4j/pull/6971)
- Separate checkpoint triggers for backup and store copy [\#6981](https://github.com/neo4j/neo4j/pull/6981)
- Increase default backup timeout [\#6988](https://github.com/neo4j/neo4j/pull/6988)
- Improve error message for incorrect store format [\#7007](https://github.com/neo4j/neo4j/pull/7007)
- Imports relationships per type [\#7026](https://github.com/neo4j/neo4j/pull/7026)
- Fix NPE after Recovery [\#7049](https://github.com/neo4j/neo4j/pull/7049)
- A little faster decoding of short string/array [\#7054](https://github.com/neo4j/neo4j/pull/7054)

### Cypher

- Fix plan caching [\#6602](https://github.com/neo4j/neo4j/pull/6602)
- Call procedures from within Cypher queries (systay remix) [\#6670](https://github.com/neo4j/neo4j/pull/6670)
- Use count store for all capitalizations of `count(*)` [\#6717](https://github.com/neo4j/neo4j/pull/6717)
- Make ExpandIntoPipe deterministic [\#6724](https://github.com/neo4j/neo4j/pull/6724)
- Procedures fail gracefully with a useful message when used incorrectly [\#6727](https://github.com/neo4j/neo4j/pull/6727)
- Fixes inconsistencies when compacting query plans [\#6732](https://github.com/neo4j/neo4j/pull/6732)
- When merging/creating a relationship do not create nodes if aliased in scope [\#6733](https://github.com/neo4j/neo4j/pull/6733)
- Using Kahan's algorithm to compute AvgFunction and SumFunction [\#6745](https://github.com/neo4j/neo4j/pull/6745)
- Fix label cardinality estimation on the rhs of apply when projecting [\#6751](https://github.com/neo4j/neo4j/pull/6751)
- Modulo function cannot only use doubles [\#6756](https://github.com/neo4j/neo4j/pull/6756)
- Improve performamnce for planning complex create/merge queries [\#6758](https://github.com/neo4j/neo4j/pull/6758)
- Optimize cost planner unnesting of eagerness [\#6801](https://github.com/neo4j/neo4j/pull/6801)
- Support set propety with generic expression representing nodes/rels [\#6802](https://github.com/neo4j/neo4j/pull/6802)
- Fix NPEs in NiceHasher and NiceHasherValue [\#6814](https://github.com/neo4j/neo4j/pull/6814)
- 3.0 sys.queryJmx [\#6835](https://github.com/neo4j/neo4j/pull/6835)
- Allow using CALL together with PeriodicCommit [\#6837](https://github.com/neo4j/neo4j/pull/6837)
- Enforce consistency when accessing array with non-integer index values [\#6858](https://github.com/neo4j/neo4j/pull/6858)
- Fix variable exposure through multiple projections [\#6867](https://github.com/neo4j/neo4j/pull/6867)
- Optimize query planning of "many merges" query [\#6870](https://github.com/neo4j/neo4j/pull/6870)
- Fix incorrect counts for relationships with direction BOTH [\#6881](https://github.com/neo4j/neo4j/pull/6881)
- Fix computing effects in DeleteEntityAction [\#6896](https://github.com/neo4j/neo4j/pull/6896)
- Support for CALL in shell [\#6916](https://github.com/neo4j/neo4j/pull/6916)
- Fix the logic around isolating aggregations [\#6917](https://github.com/neo4j/neo4j/pull/6917)
- Fix bug in rule planner pattern matcher [\#6922](https://github.com/neo4j/neo4j/pull/6922)
- Deleting a node/relationship should never fail [\#6928](https://github.com/neo4j/neo4j/pull/6928)
- Optimize Cypher aggregation memory usage [\#6948](https://github.com/neo4j/neo4j/pull/6948)
- Fix Namespacer handling for ProcedureResultItems in double `CALL` [\#6950](https://github.com/neo4j/neo4j/pull/6950)
- Fix sampling of lucene index size [\#6963](https://github.com/neo4j/neo4j/pull/6963)
- Fix a transaction leak in the procedure result [\#6973](https://github.com/neo4j/neo4j/pull/6973)
- Fixes around PERIODIC COMMIT and transactions [\#6974](https://github.com/neo4j/neo4j/pull/6974)
- Fix periodic commit in server [\#6995](https://github.com/neo4j/neo4j/pull/6995)
- Revert change in NiceHasher causing regression [\#6996](https://github.com/neo4j/neo4j/pull/6996)
- Fix transaction handling for PERIODIC COMMIT in Bolt server [\#6997](https://github.com/neo4j/neo4j/pull/6997)
- Fix IDP solver configs [\#7047](https://github.com/neo4j/neo4j/pull/7047)
- Add missing initialization of variables on each iteration [\#7061](https://github.com/neo4j/neo4j/pull/7061)

### Security

- Reusing password should fail [\#6857](https://github.com/neo4j/neo4j/pull/6857)
- Renamed "sys." top-level procedure namespace to "dbms." [\#6880](https://github.com/neo4j/neo4j/pull/6880)

### High Availability

- Introduce new parameter max_survivable_failed_members. [\#7011](https://github.com/neo4j/neo4j/pull/7011)

### Browser

- Update JS driver to 1.0.0 [\#105](https://github.com/neo4j/neo4j-browser/pull/105)

### Bolt Server

- Send severity in notifications [\#6600](https://github.com/neo4j/neo4j/pull/6600)
- Include index state for db.indexes [\#6710](https://github.com/neo4j/neo4j/pull/6710)
- Include index state for db.indexes [\#6725](https://github.com/neo4j/neo4j/pull/6725)
- Include unique indexes in procedure [\#6736](https://github.com/neo4j/neo4j/pull/6736)
- sys.components should also return edition [\#6878](https://github.com/neo4j/neo4j/pull/6878)
- Packer should not fail on deleted entities [\#6960](https://github.com/neo4j/neo4j/pull/6960)

### Misc

- Fixed a bug in Windows with HA mode when connecting to self [\#6667](https://github.com/neo4j/neo4j/pull/6667)
- Fixes issue where some properties could get dropped during large imports [\#6692](https://github.com/neo4j/neo4j/pull/6692)
- Added print of Neo4j version [\#7057](https://github.com/neo4j/neo4j/pull/7057)
