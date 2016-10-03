NOTE: All 3.1.x versions and milestones require java 8
###3.1.0-M10

###### Not yet released

#### Kernel

- Enhance high limit record format to allow relationship types to take up to 24 bits instead of 16 as it was previously, allowing for many more relationship types than before. [#7800](https://github.com/neo4j/neo4j/pull/7800)
- Fixes [#7204](https://github.com/neo4j/neo4j/issues/7204) an issue where log rotation sometimes would cut a transaction in half making it problematic for recovery to read such transactions. Transactions are now never split into multiple log files. Any db experiencing this issue can now also start that db with this fix included due to improved log reading abilities. [#7895](https://github.com/neo4j/neo4j/pull/7895)
- (Enterprise-only) Bumps store version for change in high-limit format. This requires setting `dbms.allow_format_migration=true` config for stores using that format, although no actual store upgrade will be performed since it's a backwards compatible change. The store will be marked as being of the newer version so that older version can't start on an upgraded store. [#7916](https://github.com/neo4j/neo4j/pull/7916)
- Lock node without relationships during detach delete. Fixes: [#7771](https://github.com/neo4j/neo4j/issues/7771) [#7991](https://github.com/neo4j/neo4j/pull/7991)

#### Cypher

- Fixes [#7903](https://github.com/neo4j/neo4j/issues/7903) - resolves a type-checking bug for `toInt()` [#7982](https://github.com/neo4j/neo4j/pull/7982)
- Refactor type checking for functions and expressions [#7989](https://github.com/neo4j/neo4j/pull/7989)
- Fix type checking bugs related to mixed-type literal lists [#7992](https://github.com/neo4j/neo4j/pull/7992)
- Make `IN` work with list slices and subscripts [#8015](https://github.com/neo4j/neo4j/pull/8015)

#### Packaging

- Debian packages now provide upgrade instructions when upgrading from 2.x to 3.x [#7695](https://github.com/neo4j/neo4j/pull/7695)
- Fixed a bug in the Debian packages which caused an "upgrading from 2.x" warning to be printed even when upgrading from 3.x [#7918](https://github.com/neo4j/neo4j/pull/7918)

#### Security

- Add log for security-related events [#7820](https://github.com/neo4j/neo4j/pull/7820)
- Add enterprise security plugin realm support [#7839](https://github.com/neo4j/neo4j/pull/7839)
- Reload changed auth files when modified on disk [#7890](https://github.com/neo4j/neo4j/pull/7890)
- Added procedure to clear authentication and authorization cache [#7932](https://github.com/neo4j/neo4j/pull/7932)
- Fixed problem on windows with security log not being closed before backup is run, by tying it to the lifecycle shutdown [#7949](https://github.com/neo4j/neo4j/pull/7949)
- Fix: removed log stack trace on authentication failure [#7974](https://github.com/neo4j/neo4j/pull/7974)
- Terminate Bolt connection on authorization expiration [#7976](https://github.com/neo4j/neo4j/pull/7976)
- Fixed transient empty file/user repo during reload from disk [#7995](https://github.com/neo4j/neo4j/pull/7995)
- Disallow deleting final user in neo4j-admin to match server behaviour [#8017](https://github.com/neo4j/neo4j/pull/8017)
- Simplify security realm configuration [#8034](https://github.com/neo4j/neo4j/pull/8034)

#### HA

- update ha component lifecycle to make sure we have only one active update puller on slaves [#7909](https://github.com/neo4j/neo4j/pull/7909)

#### Tools

- neo4j-admin: add check-consistency command. The previous method of invoking the consistency checker manually via `org.neo4j.consistency.ConsistencyCheckTool` is deprecated and will be removed in a future release [#7676](https://github.com/neo4j/neo4j/pull/7676)
- neo4j-admin: add `roles` command [#7908](https://github.com/neo4j/neo4j/pull/7908)
- `neo4j-backup` is now deprecated in favour of the new `neo4j-admin backup` command which provides the same functionality [#7950](https://github.com/neo4j/neo4j/pull/7950)
- moved csv import to `neo4j-admin` [#7954](https://github.com/neo4j/neo4j/pull/7954)

#### Procedures

- Added procedures for killing queries [#7883](https://github.com/neo4j/neo4j/pull/7883)
- Added dbms.setTXMetaData procedure for setting application and query specific data that can clarify the results of `listQueries` results or query log entries [#7943](https://github.com/neo4j/neo4j/pull/7943)

#### Browser

- Bolt discovery [#199](https://github.com/neo4j/neo4j-browser/pull/199)
- Add query parameter support [#218](https://github.com/neo4j/neo4j-browser/pull/218)
- Persist visualization auto-complete of relationships and add it to Settings Drawer. [#220](https://github.com/neo4j/neo4j-browser/pull/220)
- Lazy load ascii-table for frame responses [#225](https://github.com/neo4j/neo4j-browser/pull/225)
- Use Bolt by default [#229](https://github.com/neo4j/neo4j-browser/pull/229)

#### Bolt Server

- Terminate PERIODIC COMMIT queries [#8038](https://github.com/neo4j/neo4j/pull/8038)

#### Cypher Shell

- Added option `--debug` to get additional information in case of errors [#41](https://github.com/neo4j/cypher-shell/pull/41)

### 3.1.0-M09


#### Kernel

- Update store version, allow db migrator to skip migration of compatible formats during upgrade. [#7785](https://github.com/neo4j/neo4j/pull/7785)
- Enhance execution guard to be applicable for all transactions. [#7808](https://github.com/neo4j/neo4j/pull/7808)

#### Security

- Introduce custom caching for authorization and authentication info [#7830](https://github.com/neo4j/neo4j/pull/7830)
- Support the ability for client applications to specify which authorizing realm to use when logging in [#7877](https://github.com/neo4j/neo4j/pull/7877)

#### Tools

- Add dump and load commands to neo4j-admin [#7791](https://github.com/neo4j/neo4j/pull/7791)

#### Server

- Fixed misleading error message on https port conflict [#7854](https://github.com/neo4j/neo4j/pull/7854)

#### Procedures

- Added procedure listing active queries [#7816](https://github.com/neo4j/neo4j/pull/7816)
- Added descriptions to all security procedures [#7848](https://github.com/neo4j/neo4j/pull/7848)

### 3.1.0-M08


#### Kernel

- Automatically rebuild indexes that fail to open on startup. [#7745](https://github.com/neo4j/neo4j/pull/7745)
- Faster import tool due to ability to better utilize all available resources and higher I/O saturation. [#7790](https://github.com/neo4j/neo4j/pull/7790)
- Fixes an issue where multi-partition indexes would, during startup, sometimes not be recognized as ONLINE when in fact they were. This would result in an unnecessary full population of the index [#7826](https://github.com/neo4j/neo4j/pull/7826)

#### Cypher

- Fixed inability to use returned point types as parameters to later queries [#7757](https://github.com/neo4j/neo4j/pull/7757)

#### Packaging

- Debian package now depends on headless java runtime [#7748](https://github.com/neo4j/neo4j/pull/7748)

#### Security

- Add user management commands to neo4j-admin: list, create, delete and set-password [#7730](https://github.com/neo4j/neo4j/pull/7730)
- Fixed grammar of security feature error messages [#7744](https://github.com/neo4j/neo4j/pull/7744)
- Moved user management to community edition [#7768](https://github.com/neo4j/neo4j/pull/7768)
- User names will now be included in the query log [#7786](https://github.com/neo4j/neo4j/pull/7786)
- Refined security procedure names and namespace [#7793](https://github.com/neo4j/neo4j/pull/7793)
- Changed default to `--requires-password-change=true` for `neo4j-admin users create` [#7813](https://github.com/neo4j/neo4j/pull/7813)
- Add requirePasswordChange with a default of true to all procedures that enable access for a user [#7815](https://github.com/neo4j/neo4j/pull/7815)
- Fix parsing of group-to-role mapping to support full AD/LDAP distinguished names [#7824](https://github.com/neo4j/neo4j/pull/7824)
- Add support for secure LDAP (StartTLS, LDAPS) [#7828](https://github.com/neo4j/neo4j/pull/7828)

#### Procedures

- Add procedures to create and delete roles (`dbms.createRole()` and `dbms.deleteRole()`) [#7788](https://github.com/neo4j/neo4j/pull/7788)
- Support warnings on usage of deprecated procedures [#7807](https://github.com/neo4j/neo4j/pull/7807)

#### Cypher Shell

- Added option (`--encryption`) to choose between encrypted and unencrypted communication with the server [#36](https://github.com/neo4j/cypher-shell/pull/36)

### 3.1.0-M07


#### Kernel

- Don't take locks for entities created in the same transaction. [#7628](https://github.com/neo4j/neo4j/pull/7628)
- allow to access transaction id and transaction commit time on afterCommit in TransactionEventHandlers [#7632](https://github.com/neo4j/neo4j/pull/7632)
- Open lucene indexes in read only mode when database started in read only mode (not applicable to ha setup) to prevent cases when usage of interrupts will result in deleted index. [#7657](https://github.com/neo4j/neo4j/pull/7657)
- Speeding up enterprise 'high limit' record format by adding possibility to store small records in a fixed references form to avoid variable length encoding/decoding costs [#7670](https://github.com/neo4j/neo4j/pull/7670)

#### Tools

- Add `import` to new AdminTool. [#7667](https://github.com/neo4j/neo4j/pull/7667)

#### Cypher Shell

- Added modes: verbose/plain. Verbose displays more information and is intended for interactive use. Plain displays only the data from queries, intended for scripting [#23](https://github.com/neo4j/cypher-shell/pull/23)
- Added multiline statement support [#25](https://github.com/neo4j/cypher-shell/pull/25)

### 3.1.0-M06


#### Kernel

- Import tool: [#7435](https://github.com/neo4j/neo4j/pull/7435)
- Fixed exception thrown when iterating over `reverseNodes()` if `Path` was a single node long [#7609](https://github.com/neo4j/neo4j/issues/7609) [#7619](https://github.com/neo4j/neo4j/pull/7619)
- Fixes an issue where failure during forcing of transaction log after multiple concurrent threads appending to it wouldn't have all threads notice the kernel panic before marking their transactions as committed. In rare cases the effect may be that there could be a skipped transaction id in the otherwise sequential gap-free transaction log. [#7621](https://github.com/neo4j/neo4j/pull/7621)
- Open lucene indexes in read only mode when database started in read only mode (not applicable to ha setup) to prevent cases when usage of interrupts will result in deleted index. [#7651](https://github.com/neo4j/neo4j/pull/7651)

#### Security

- Support user flags in listUsers and showCurrentUser [#7548](https://github.com/neo4j/neo4j/pull/7548)
- Added set-password command to neo4j-admin [#7586](https://github.com/neo4j/neo4j/pull/7586)

#### Browser

- Update neo4j js driver to 1.0.3 [#189](https://github.com/neo4j/neo4j-browser/pull/189)

#### Misc

- Included a new `cypher-shell` [#7501](https://github.com/neo4j/neo4j/pull/7501)
- Fix missing config-migrator in neo4j-desktop [#7517](https://github.com/neo4j/neo4j/pull/7517)
- Made possible to allow node id reuse using 'dbms.ids.reuse.types.override' setting. [#7600](https://github.com/neo4j/neo4j/pull/7600)

### 3.1.0-M05


#### Kernel

- Safe freeing of ids for HA slaves [#7477](https://github.com/neo4j/neo4j/pull/7477)
- Safe freeing of ids for HA slaves [#7511](https://github.com/neo4j/neo4j/pull/7511)
- Allow relationship ids to be reused [#7555](https://github.com/neo4j/neo4j/pull/7555)

#### Security

- Multi-realm enterprise auth manager with LDAP [#7431](https://github.com/neo4j/neo4j/pull/7431)
- Added mode to Procedure annotation, deprecates PerformsWrites [#7451](https://github.com/neo4j/neo4j/pull/7451)
- Do not logout user on password change [#7455](https://github.com/neo4j/neo4j/pull/7455)
- Protects admins from deleting themselves, suspending themselves, or removing themselves from the admin role. [#7462](https://github.com/neo4j/neo4j/pull/7462)
- Authorization through LDAP group to role mapping [#7480](https://github.com/neo4j/neo4j/pull/7480)
- Mixing old and new procedure annotation is not supported [#7488](https://github.com/neo4j/neo4j/pull/7488)
- Added listTransactions and terminateTransactionsForUser procedures for managing transactions [#7490](https://github.com/neo4j/neo4j/pull/7490)
- Improve procedure context - provide only AuthSubject, use only exceptions with status codes [#7512](https://github.com/neo4j/neo4j/pull/7512)
- Improve security error messages, using correct status codes [#7515](https://github.com/neo4j/neo4j/pull/7515)
- Limit restrict on transaction access mode [#7519](https://github.com/neo4j/neo4j/pull/7519)
- Added graceful handling of termination of all own transactions for any user [#7520](https://github.com/neo4j/neo4j/pull/7520)
- Procedures for managing bolt sessions [#7532](https://github.com/neo4j/neo4j/pull/7532)
- Kick out user on deleteUser, suspendUser or changeUserPassword [#7539](https://github.com/neo4j/neo4j/pull/7539)

#### HA

- Fixes a problem where deleted property record ids may be reused twice after a role switch in HA, causing properties to be overwritten [#7342](https://github.com/neo4j/neo4j/pull/7342)

#### Tools

- Fixed an argument parsing bug in neo4j-import when multiple csv-files were specified on Windows [#7292](https://github.com/neo4j/neo4j/pull/7292)

#### Misc

- Merged `neo4j-wrapper.conf` and `neo4j.conf` into a single configuration file. `neo4j-wrapper.conf` is still parsed if it exists for backward compatibility's sake. [#7351](https://github.com/neo4j/neo4j/pull/7351)

### 3.1.0-M04


#### Kernel

- Transaction termination aware locks [#7343](https://github.com/neo4j/neo4j/pull/7343)
- Fixes issue with relationship group type overflow [#7363](https://github.com/neo4j/neo4j/pull/7363)
- Fixed NPE after reopen of IndexReader in legacy index [#7380](https://github.com/neo4j/neo4j/pull/7380)

#### Security

- Fixed predefined roles for enterprise-auth-manager [#7421](https://github.com/neo4j/neo4j/pull/7421)

#### Browser

- Update Neo4j JS Driver to 1.0.2 [#179](https://github.com/neo4j/neo4j-browser/pull/179)

### 3.1.0-M03


#### Kernel

- Automatic detection of record format [#7141](https://github.com/neo4j/neo4j/pull/7141)
- Update default settings for non unique index sampling, sampler set initial size evaluation. [#7160](https://github.com/neo4j/neo4j/pull/7160)
- Reading properties scales better by no longer needing to acquire read locks. [#7179](https://github.com/neo4j/neo4j/pull/7179)
- Fixes issue with map size in IndexDefineCommand [#7213](https://github.com/neo4j/neo4j/pull/7213)
- Fixes an issue with wrong degrees in import-tool [#7224](https://github.com/neo4j/neo4j/pull/7224)
- Import Tool: [#7263](https://github.com/neo4j/neo4j/pull/7263)
- summary: [#7310](https://github.com/neo4j/neo4j/pull/7310)
- * Reintroduced read locks on property reads until discovered issues have been resolved [#7348](https://github.com/neo4j/neo4j/pull/7348)

#### Cypher

- Resolved ambiguity with Geographic and Cartesian CRS [#7165](https://github.com/neo4j/neo4j/pull/7165)
- Fix bug in the IN operator [#7190](https://github.com/neo4j/neo4j/pull/7190)
- Remove ExtendedExecutionResult and ExtendedPlanDescription [#7191](https://github.com/neo4j/neo4j/pull/7191)
- Error message for aggregation as procedure input [#7197](https://github.com/neo4j/neo4j/pull/7197)
- Set a user-agent in http when using load csv [#7210](https://github.com/neo4j/neo4j/pull/7210)
- Handle deleted entities in property operations [#7217](https://github.com/neo4j/neo4j/pull/7217)
- performance fix for toInt in Cypher [#7247](https://github.com/neo4j/neo4j/pull/7247)
- Allow auto-parametrization to handle lists [#7248](https://github.com/neo4j/neo4j/pull/7248)
- Add special faster handling of IN when checking constant collections [#7253](https://github.com/neo4j/neo4j/pull/7253)
- Apply predicates in VarExpand, not in filter [#7294](https://github.com/neo4j/neo4j/pull/7294)
- Make IN checking faster [#7326](https://github.com/neo4j/neo4j/pull/7326)

#### Packaging

- Work around for OpenJDK9 being in Ubuntu 16.04 repos [#7188](https://github.com/neo4j/neo4j/issues/7188) [#7222](https://github.com/neo4j/neo4j/pull/7222)
- Fix path resolution in service scripts [#7231](https://github.com/neo4j/neo4j/pull/7231)
- Fix: `NEO4J_ULIMIT_NOFILE` is now respected on Debian package service restart [#7269](https://github.com/neo4j/neo4j/pull/7269)

#### Security

- Minimal enterprise auth manager [#7108](https://github.com/neo4j/neo4j/pull/7108)
- Give default user access rights in enterprise [#7230](https://github.com/neo4j/neo4j/pull/7230)
- Fix credentials check on password change required [#7246](https://github.com/neo4j/neo4j/pull/7246)
- Create user procedure [#7266](https://github.com/neo4j/neo4j/pull/7266)
- 3.1 user role management [#7297](https://github.com/neo4j/neo4j/pull/7297)
- Added user deletion procedure [#7301](https://github.com/neo4j/neo4j/pull/7301)

#### Misc

- Improved logging in online backup [#7287](https://github.com/neo4j/neo4j/pull/7287)

### 3.1.0-M02


#### Kernel

- Handling of unused records in property chain [#7060](https://github.com/neo4j/neo4j/pull/7060)
- Safe freeing of aggressively reused ids [#7072](https://github.com/neo4j/neo4j/pull/7072)
- SUMMARY: [#7089](https://github.com/neo4j/neo4j/pull/7089)
- Prevents null from being added to legacy indexes [#7097](https://github.com/neo4j/neo4j/pull/7097)
- Fix problem running MERGE inside FOREACH in compatibility mode [#7146](https://github.com/neo4j/neo4j/pull/7146)
- Fix bug with partitioned index document update when document will be added to each partition. [#7153](https://github.com/neo4j/neo4j/pull/7153)

#### Cypher

- Do not return internal point type [#7104](https://github.com/neo4j/neo4j/pull/7104)
- Fix #7046: Cannot return paths from procedures [#7105](https://github.com/neo4j/neo4j/pull/7105)
- Remove compiled runtime from 2.3 [#7107](https://github.com/neo4j/neo4j/pull/7107)
- Fix problem with PERIODIC COMMIT in the shell [#7109](https://github.com/neo4j/neo4j/pull/7109)
- Fix #7087: Procedures yielding collection of nodes are treated as sin… [#7112](https://github.com/neo4j/neo4j/pull/7112)
- Improved error handling for spatial points [#7120](https://github.com/neo4j/neo4j/pull/7120)
- Pattern Comprehension and Map Projection [#7125](https://github.com/neo4j/neo4j/pull/7125)
- Better error messages for percentile functions [#7142](https://github.com/neo4j/neo4j/pull/7142)
- Misc improvements for LOAD CSV [#7149](https://github.com/neo4j/neo4j/pull/7149)
- Fix issue when removing properties from variables that have unknown type [#7152](https://github.com/neo4j/neo4j/pull/7152)
- NodeIndexScan should not claim to solve regexp [#7157](https://github.com/neo4j/neo4j/pull/7157)
- Allow ToString to defer some type checks to runtime [#7169](https://github.com/neo4j/neo4j/pull/7169)

#### Packaging

- Added ability to set max number of open files in `/etc/default/neo4j` (default behavior remains unchanged) [#7095](https://github.com/neo4j/neo4j/pull/7095)
- Add a debian default file with sensible ulimit [#7111](https://github.com/neo4j/neo4j/pull/7111)
- Neo4j can now be started on OS X if only Java 8 is installed [#6895](https://github.com/neo4j/neo4j/issues/6895) [#7113](https://github.com/neo4j/neo4j/pull/7113)

#### Security

- Load auth manager as a service [#6721](https://github.com/neo4j/neo4j/pull/6721)
- Disable user service when auth is disabled [#7130](https://github.com/neo4j/neo4j/pull/7130)

#### Tools

- Consistency checker defaults logs directory to db directory [#6935](https://github.com/neo4j/neo4j/pull/6935)
- Do not resolve filepath '-' in neo4j-shell [#7090](https://github.com/neo4j/neo4j/pull/7090)

#### Config

- Rename the old dbms.querylog.filename setting to mark it as internal [#7093](https://github.com/neo4j/neo4j/pull/7093)

#### Misc

- use GeoJSON for point serialisation in rest [#7119](https://github.com/neo4j/neo4j/pull/7119)

### 3.1.0-M01


#### Kernel

- Bigger page size during import [#6611](https://github.com/neo4j/neo4j/pull/6611)
- Process all property updates from particular node as single update during index population [#6624](https://github.com/neo4j/neo4j/pull/6624)
- Fixes issue with incremental backup failing with invalid high id [#6627](https://github.com/neo4j/neo4j/pull/6627)
- Fix record counting in legacy CC [#6697](https://github.com/neo4j/neo4j/pull/6697)
- Adversarial and Devious PageCacheRule [#6712](https://github.com/neo4j/neo4j/pull/6712)
- Fix for rare permanent self-deadlocks in the Enterprise lock manager [#6654](https://github.com/neo4j/neo4j/issues/6654) [#6754](https://github.com/neo4j/neo4j/pull/6754)
- Safe release of outdated entries in TimedRepository [#6782](https://github.com/neo4j/neo4j/pull/6782)
- More efficient reference decoding [#6819](https://github.com/neo4j/neo4j/pull/6819)
- Remove possibility to recover database directly from consistency checker, remove -recovery option. [#6830](https://github.com/neo4j/neo4j/pull/6830)
- Change counts store to write -1 as trailer when empty. [#6849](https://github.com/neo4j/neo4j/pull/6849)
- Dynamic configuration of record format specific settings [#6864](https://github.com/neo4j/neo4j/pull/6864)
- Restrict custom IO configurations from performing store copy. [#6901](https://github.com/neo4j/neo4j/pull/6901)
- Fix deadlock caused by different lock ordering on nodes for relationships [#6930](https://github.com/neo4j/neo4j/pull/6930)
- Add a default configuration for dbms.checkpoint.iops.limit in EE [#6949](https://github.com/neo4j/neo4j/pull/6949)
- Switch to standard record format in all editions and tools [#6953](https://github.com/neo4j/neo4j/pull/6953)
- Safe percentage reporting of migration step, fix progress monitor for batch import [#6971](https://github.com/neo4j/neo4j/pull/6971)
- Separate checkpoint triggers for backup and store copy [#6981](https://github.com/neo4j/neo4j/pull/6981)
- Increase default backup timeout [#6988](https://github.com/neo4j/neo4j/pull/6988)
- Improve error message for incorrect store format [#7007](https://github.com/neo4j/neo4j/pull/7007)
- Imports relationships per type [#7026](https://github.com/neo4j/neo4j/pull/7026)
- Fix NPE after Recovery [#7049](https://github.com/neo4j/neo4j/pull/7049)
- A little faster decoding of short string/array [#7054](https://github.com/neo4j/neo4j/pull/7054)

#### Cypher

- Fix plan caching [#6602](https://github.com/neo4j/neo4j/pull/6602)
- Call procedures from within Cypher queries (systay remix) [#6670](https://github.com/neo4j/neo4j/pull/6670)
- Use count store for all capitalizations of `count(*)` [#6717](https://github.com/neo4j/neo4j/pull/6717)
- Make ExpandIntoPipe deterministic [#6724](https://github.com/neo4j/neo4j/pull/6724)
- Procedures fail gracefully with a useful message when used incorrectly [#6727](https://github.com/neo4j/neo4j/pull/6727)
- Fixes inconsistencies when compacting query plans [#6732](https://github.com/neo4j/neo4j/pull/6732)
- When merging/creating a relationship do not create nodes if aliased in scope [#6733](https://github.com/neo4j/neo4j/pull/6733)
- Using Kahan's algorithm to compute AvgFunction and SumFunction [#6745](https://github.com/neo4j/neo4j/pull/6745)
- Fix label cardinality estimation on the rhs of apply when projecting [#6751](https://github.com/neo4j/neo4j/pull/6751)
- Modulo function cannot only use doubles [#6756](https://github.com/neo4j/neo4j/pull/6756)
- Improve performamnce for planning complex create/merge queries [#6758](https://github.com/neo4j/neo4j/pull/6758)
- Optimize cost planner unnesting of eagerness [#6801](https://github.com/neo4j/neo4j/pull/6801)
- Support set propety with generic expression representing nodes/rels [#6802](https://github.com/neo4j/neo4j/pull/6802)
- Fix NPEs in NiceHasher and NiceHasherValue [#6814](https://github.com/neo4j/neo4j/pull/6814)
- 3.0 sys.queryJmx [#6835](https://github.com/neo4j/neo4j/pull/6835)
- Allow using CALL together with PeriodicCommit [#6837](https://github.com/neo4j/neo4j/pull/6837)
- Enforce consistency when accessing array with non-integer index values [#6858](https://github.com/neo4j/neo4j/pull/6858)
- Fix variable exposure through multiple projections [#6867](https://github.com/neo4j/neo4j/pull/6867)
- Optimize query planning of "many merges" query [#6870](https://github.com/neo4j/neo4j/pull/6870)
- Fix incorrect counts for relationships with direction BOTH [#6881](https://github.com/neo4j/neo4j/pull/6881)
- Fix computing effects in DeleteEntityAction [#6896](https://github.com/neo4j/neo4j/pull/6896)
- Support for CALL in shell [#6916](https://github.com/neo4j/neo4j/pull/6916)
- Fix the logic around isolating aggregations [#6917](https://github.com/neo4j/neo4j/pull/6917)
- Fix bug in rule planner pattern matcher [#6922](https://github.com/neo4j/neo4j/pull/6922)
- Deleting a node/relationship should never fail [#6928](https://github.com/neo4j/neo4j/pull/6928)
- Optimize Cypher aggregation memory usage [#6948](https://github.com/neo4j/neo4j/pull/6948)
- Fix Namespacer handling for ProcedureResultItems in double `CALL` [#6950](https://github.com/neo4j/neo4j/pull/6950)
- Fix sampling of lucene index size [#6963](https://github.com/neo4j/neo4j/pull/6963)
- Fix a transaction leak in the procedure result [#6973](https://github.com/neo4j/neo4j/pull/6973)
- Fixes around PERIODIC COMMIT and transactions [#6974](https://github.com/neo4j/neo4j/pull/6974)
- Fix periodic commit in server [#6995](https://github.com/neo4j/neo4j/pull/6995)
- Revert change in NiceHasher causing regression [#6996](https://github.com/neo4j/neo4j/pull/6996)
- Fix transaction handling for PERIODIC COMMIT in Bolt server [#6997](https://github.com/neo4j/neo4j/pull/6997)
- Fix IDP solver configs [#7047](https://github.com/neo4j/neo4j/pull/7047)
- Add missing initialization of variables on each iteration [#7061](https://github.com/neo4j/neo4j/pull/7061)

#### Security

- Reusing password should fail [#6857](https://github.com/neo4j/neo4j/pull/6857)
- Renamed "sys." top-level procedure namespace to "dbms." [#6880](https://github.com/neo4j/neo4j/pull/6880)

#### HA

- Fixed a bug in Windows with HA mode when connecting to self [#6667](https://github.com/neo4j/neo4j/pull/6667)
- Introduce new parameter max_survivable_failed_members. [#7011](https://github.com/neo4j/neo4j/pull/7011)

#### Browser

- Update JS driver to 1.0.0 [#105](https://github.com/neo4j/neo4j-browser/pull/105)
- sys.components should also return edition [#6878](https://github.com/neo4j/neo4j/pull/6878)

#### Misc

- Send severity in notifications [#6600](https://github.com/neo4j/neo4j/pull/6600)
- Fixes issue where some properties could get dropped during large imports [#6692](https://github.com/neo4j/neo4j/pull/6692)
- Include index state for db.indexes [#6710](https://github.com/neo4j/neo4j/pull/6710)
- Include index state for db.indexes [#6725](https://github.com/neo4j/neo4j/pull/6725)
- Include unique indexes in procedure [#6736](https://github.com/neo4j/neo4j/pull/6736)
- Packer should not fail on deleted entities [#6960](https://github.com/neo4j/neo4j/pull/6960)
- Added print of Neo4j version [#7057](https://github.com/neo4j/neo4j/pull/7057)