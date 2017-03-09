NOTE: All 3.1.x versions and milestones require java 8

## 3.1.3

######Not yet released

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

### Cypher Shell

- empty password gives a more descriptive error message [\#74](https://github.com/neo4j/cypher-shell/pull/74)

### Misc

- Improved hostname resolution for Graphite connections [\#8787](https://github.com/neo4j/neo4j/pull/8787)
- Fixes an issue where adding multiple key/value pairs for a node or relationship for a legacy index in separate transactions would duplicate some internal keys by mistake so that the lucene documents wouldn't be seen as empty when it really was empty later on. This would make such documents, which should have been removed, lingering in the index. [\#8862](https://github.com/neo4j/neo4j/pull/8862)
- Fixes an issue where removing one key from a node or relationship which had multiple keys auto-indexed would remove all other keys for that entity from the auto-index too by mistake. [\#8863](https://github.com/neo4j/neo4j/pull/8863)
- `neo4j start` once again prints correct address on startup [\#8916](https://github.com/neo4j/neo4j/pull/8916)

## 3.1.1


### Kernel

- Update legacy indexes to preserve documents sort fields on update [\#8462](https://github.com/neo4j/neo4j/pull/8462)

### Cypher

- Upgrade Cypher compiler dependency to 2.3.8 [\#8487](https://github.com/neo4j/neo4j/pull/8487)
- Increased use of NodeIndexSeek to wider range of cases. [\#8500](https://github.com/neo4j/neo4j/pull/8500)

    
    * Equality predicates on expressions of map literals and variables of map type
    * Index Nested Loop joins even when incoming horizon contained a query plan
- Better error messages for property assignment to invalid collections [\#8513](https://github.com/neo4j/neo4j/pull/8513)
- Fix bad error message for `toBoolean()` [\#8519](https://github.com/neo4j/neo4j/pull/8519)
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

### 3.1.0


### Kernel

- Add deferred locks to a list of enterprise edition dependencies [\#8465](https://github.com/neo4j/neo4j/pull/8465)

### 3.1.0-RC1

### Kernel

- The default heuristic value for the `dbms.pagecache.memory.size` setting has been changed to work better in deployments where the configured available heap memory is very small, relative to the available system memory. A warning is now written to the log, when the page cache memory has not been explicitly configured. In embedded deployments, the result of `config.get( GraphDatabaseSettings.pagecache_memory )` will now be `null` instead a the computed heuristic, in order to indicate when the setting has not been explicitly configured. [\#8308](https://github.com/neo4j/neo4j/pull/8308)
- Setting dbms.tracer=null will no longer prevent the database from starting when metrics are enabled [\#8402](https://github.com/neo4j/neo4j/pull/8402)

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
- `RETURN *` with `ORDER BY` should not leak internal variable names in the final [\#8389](https://github.com/neo4j/neo4j/pull/8389)

    result due to AST rewriting.
- Ensures that shortest path enforces relationship uniqueness when using the exhaustive fallback plan [\#8395](https://github.com/neo4j/neo4j/pull/8395)

     
    This only applies to cases where a predicate require the exhaustive fallback plan.
- Solve bug when combining pattern comprehension and map projections [\#8406](https://github.com/neo4j/neo4j/pull/8406)
- Make sure all expressions are shown in plan descriptions [\#8421](https://github.com/neo4j/neo4j/pull/8421)

### Causal Clustering

- Store copies from a Read Replica could result in index files appearing in the top level database directory. This no longer is the case and index files are always placed in the correct subdirectory. [\#8425](https://github.com/neo4j/neo4j/pull/8425)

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
- Plan description fails for NestedExpression [\#8241](https://github.com/neo4j/neo4j/pull/8241)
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

### 3.1.0-BETA2

### Kernel

- Add possibility to use label store as a source of affected nodes for schema index creation. [\#7915](https://github.com/neo4j/neo4j/pull/7915)
- Fix number of fields growth in legacy indexes [\#8101](https://github.com/neo4j/neo4j/pull/8101)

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

- Correct location of bad.log and debug.log in import tool [\#8054](https://github.com/neo4j/neo4j/pull/8054)
- CSV import is implied if no mode is specified in `neo4j-admin`. [\#8057](https://github.com/neo4j/neo4j/pull/8057)
- Fixed a bug that caused `neo4j-admin import` to delete an existing database. [\#8104](https://github.com/neo4j/neo4j/pull/8104)
- Fixed `neo4j-admin restore` so that `--force` does not overwrite a running database [\#8122](https://github.com/neo4j/neo4j/pull/8122)
- Fixed a race condition in `neoj4-import` with ID groups which would have some correct relationships considered invalid and logged into bad.log instead [\#8135](https://github.com/neo4j/neo4j/pull/8135)
- Fixed `neo4j-admin backup` printing to stdout [\#8176](https://github.com/neo4j/neo4j/pull/8176)

### Config

- Heap size config setting is no longer hardcoded to Mb [\#8138](https://github.com/neo4j/neo4j/pull/8138)

    
    It is now possible to use the standard java suffixes as a unit `k|K|m|M|g|G`. For backwards-compatibility reasons, if no unit is specified we will still assume you mean Megabytes.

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
- Fixed parsing of config values with trailing spaces [#8149](https://github.com/neo4j/neo4j/issues/8149) [\#8165](https://github.com/neo4j/neo4j/pull/8165)


### 3.1.0-BETA1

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

      * Remove support for dynamic auth manager loading from community, this will be enterprise only
      * Disables enterprise from falling back to community auth manager on security initialization errors, so config mistakes will correctly result in server startup failure
      * Removes availability of native user and role management procedures when native realm/provider is not enabled [#06a26bc1](https://github.com/neo4j/neo4j/pull/8083/commits/06a26bc15ccb75fdfaea8c44b7a6cfca857f9b67)
      * Fixed issue with `changeUserPassword` command terminating the user session [#27eefe2b](https://github.com/neo4j/neo4j/pull/8083/commits/27eefe2b60ab3edd4d1228cda51ba3943d495dec)
- Simplify setting initial database password using `neo4j-admin` command-line tool [\#8088](https://github.com/neo4j/neo4j/pull/8088)

     * Remove `users` and `roles` command from `neo4j-admin` [#8079](https://github.com/neo4j/neo4j/pull/8079)
     * Create a new `set-initial-password` command for first-time setting of password on offline database
     * User and role management is now only available in online database through procedures
- Replace 'realm' with 'auth_provider' in neo4j.conf security settings [\#8091](https://github.com/neo4j/neo4j/pull/8091)

### HA

- Increases the default ha.heartbeat_timeout value to 40s [\#8081](https://github.com/neo4j/neo4j/pull/8081)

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
- Add Core-Edge support to Docker image [\#56](https://github.com/neo4j/docker-neo4j/pull/56)

### 3.1.0-M10

#### Known problems

- Docker: the Neo4j browser is not able to communicate with the server via Bolt *if* you try to connect to the server from a machine *other than* the host; the browser must be configured by the user with an explicit connection address
- Docker: setting a password with `NEO4J_AUTH` does not work; the password must be changed explicitly after starting the container for the first time

#### Kernel

- Enhance high limit record format to allow relationship types to take up to 24 bits instead of 16 as it was previously, allowing for many more relationship types than before. [#7800](https://github.com/neo4j/neo4j/pull/7800)
- Fixes [#7204](https://github.com/neo4j/neo4j/issues/7204) an issue where log rotation sometimes would cut a transaction in half making it problematic for recovery to read such transactions. Transactions are now never split into multiple log files. Any db experiencing this issue can now also start that db with this fix included due to improved log reading abilities. [#7895](https://github.com/neo4j/neo4j/pull/7895)
- (Enterprise-only) Bumps store version for change in high-limit format. This requires setting `dbms.allow_format_migration=true` config for stores using that format, although no actual store upgrade will be performed since it's a backwards compatible change. The store will be marked as being of the newer version so that older version can't start on an upgraded store. [#7916](https://github.com/neo4j/neo4j/pull/7916)
- Lock node without relationships during detach delete. Fixes: [#7771](https://github.com/neo4j/neo4j/issues/7771) [#7991](https://github.com/neo4j/neo4j/pull/7991)

#### Cypher

* New feature: user-defined functions [#7851](https://github.com/neo4j/neo4j/pull/7851)
* New feature: built-in procedure `dbms.functions` which lists all functions [#7922](https://github.com/neo4j/neo4j/pull/7922)
* New feature: built-in procedures `db.resampleIndex(index)` and `db.resampleOutdatedIndexes()` to schedule resampling of indexes. A specific index is specified with a string in the form `:<label>(<property>)` (for example `db.resampleIndex(":Person(name)"`) [#7929](https://github.com/neo4j/neo4j/pull/7929)
- Fixes [#7903](https://github.com/neo4j/neo4j/issues/7903) - resolves a type-checking bug for `toInt()` [#7982](https://github.com/neo4j/neo4j/pull/7982)
- Refactor type checking for functions and expressions [#7989](https://github.com/neo4j/neo4j/pull/7989)
- Fix type checking bugs related to mixed-type literal lists [#7992](https://github.com/neo4j/neo4j/pull/7992)
- Make `IN` work with list slices and subscripts [#8015](https://github.com/neo4j/neo4j/pull/8015)

#### Packaging

- Debian packages now provide upgrade instructions when upgrading from 2.x to 3.x [#7695](https://github.com/neo4j/neo4j/pull/7695)
- Fixed a bug in the Debian packages which caused an "upgrading from 2.x" warning to be printed even when upgrading from 3.x [#7918](https://github.com/neo4j/neo4j/pull/7918)

#### Security

- Log all security related events to the new security.log file [#7820](https://github.com/neo4j/neo4j/pull/7820)
- Support custom security plugins for authentication and authorization [#7839](https://github.com/neo4j/neo4j/pull/7839)
- Automatically reload auth files from disk every 5 seconds to enable external changes and externally driven cluster synchronisation [#7890](https://github.com/neo4j/neo4j/pull/7890)
- Added procedure to clear authentication and authorization cache so admin can accelerate changes from cached providers like LDAP [#7932](https://github.com/neo4j/neo4j/pull/7932)
- Fixed problem on windows with security log not being closed before backup is run, by tying it to the lifecycle shutdown [#7949](https://github.com/neo4j/neo4j/pull/7949)
- Fixed unnecessary stack trace logging of authentication failure [#7974](https://github.com/neo4j/neo4j/pull/7974)
- Terminate Bolt connection on authorization expiration with specific status code so client apps can differentiate between cache expiry and invalid credentials [#7976](https://github.com/neo4j/neo4j/pull/7976)
- Disallow deleting final user in neo4j-admin to match server behaviour [#8017](https://github.com/neo4j/neo4j/pull/8017)
- Simplify security realm configuration to require only the single line dbms.security.realm=name for most configs [#8034](https://github.com/neo4j/neo4j/pull/8034)

#### HA

- Update ha component lifecycle to make sure we have only one active update puller on slaves [#7909](https://github.com/neo4j/neo4j/pull/7909)

#### Tools

- neo4j-admin: add check-consistency command. The previous method of invoking the consistency checker manually via `org.neo4j.consistency.ConsistencyCheckTool` is deprecated and will be removed in a future release [#7676](https://github.com/neo4j/neo4j/pull/7676)
- neo4j-admin: add `roles` command [#7908](https://github.com/neo4j/neo4j/pull/7908)
- `neo4j-backup` is now deprecated in favour of the new `neo4j-admin backup` command which provides the same functionality [#7950](https://github.com/neo4j/neo4j/pull/7950)
- moved csv import to `neo4j-admin` [#7954](https://github.com/neo4j/neo4j/pull/7954)

#### Procedures

- Added procedures for killing queries [#7883](https://github.com/neo4j/neo4j/pull/7883)
- Added dbms.setTXMetaData procedure for setting application and query specific data that can clarify the results of `listQueries` results or query log entries [#7943](https://github.com/neo4j/neo4j/pull/7943)

#### Browser

- Get Bolt address from server discovery service [#199](https://github.com/neo4j/neo4j-browser/pull/199)
- Query parameter support added [#218](https://github.com/neo4j/neo4j-browser/pull/218)
- Persist visualization auto-complete of relationships and add it to Settings Drawer. [#220](https://github.com/neo4j/neo4j-browser/pull/220)
- Cypher frame now only loads ascii table results when required [#225](https://github.com/neo4j/neo4j-browser/pull/225)
- Enable Bolt setting by default [#229](https://github.com/neo4j/neo4j-browser/pull/229)

#### Bolt Server

- Terminate PERIODIC COMMIT queries [#8038](https://github.com/neo4j/neo4j/pull/8038)
- Always close transactions [#8042](https://github.com/neo4j/neo4j/pull/8042)

#### Cypher Shell

- Added option `--debug` to get additional information in case of errors [#41](https://github.com/neo4j/cypher-shell/pull/41)

###3.1.0-M09

Security:
* Introduce custom caching for authorization and authentication info [#7830](https://github.com/neo4j/neo4j/pull/7830)
  * Expose cache expiration setting in neo4j.conf
* Added descriptions to all security procedures [#7848](https://github.com/neo4j/neo4j/pull/7848)
* Support the ability for client applications to specify which authorizing realm to use when logging in [#7877](https://github.com/neo4j/neo4j/pull/7877)

Operations:
* It is now possible to dump and load database archives using the `neo4j-admin` `dump` and `load` commands. This can be used for offline backup or moving databases from one Neo4j instance to another. [#7791](https://github.com/neo4j/neo4j/pull/7791)

Cypher:
* Fixes #7718 - resolves a bug where using `coalesce` with strings in a list fails if one of the items is `null` [#7780](https://github.com/neo4j/neo4j/pull/7780)
* Fixes a bug so that lists containing `null` are now handled properly [#7936](https://github.com/neo4j/neo4j/pull/7936)
* Changes made to the cost model constants to improve the performance of index scans and index seeks [#7888](https://github.com/neo4j/neo4j/pull/7888)
* Removed pointless comparison between an instance and a type [#7840](https://github.com/neo4j/neo4j/pull/7840)
* Built-in procedure `db.awaitIndex(index, timeout)` has changed so that the index is specified by a string in the form `:<label>(<property>)` (for example `db.awaitIndex(":Person(name)"`), instead of by passing label and property as separate parameters [#7929](https://github.com/neo4j/neo4j/pull/7929) 

Kernel:
* Enhance execution guard to be applicable for all transactions. [#7808](https://github.com/neo4j/neo4j/pull/7808)
* Fixed misleading error message on https port conflict [#7854](https://github.com/neo4j/neo4j/pull/7854)
* Update store version, allow db migrator to skip migration of compatible formats during upgrade [#7785](https://github.com/neo4j/neo4j/pull/7785)

###3.1.0-M08

Security:
* Refinements to security procedures:
  * Add procedures to create and delete roles (`dbms.createRole()` and `dbms.deleteRole()`). [#7788](https://github.com/neo4j/neo4j/pull/7788)
  * Refined security procedure names and namespace [#7793](https://github.com/neo4j/neo4j/pull/7793)
  * Support warnings on usage of deprecated procedures [#7807](https://github.com/neo4j/neo4j/pull/7807)
  * Add requirePasswordChange with a default of true to all procedures that enable access for a user [#7815](https://github.com/neo4j/neo4j/pull/7815)
* Command-line support in neo4j-admin:
  * Add user management commands to neo4j-admin: list, create, delete and set-password [#7730](https://github.com/neo4j/neo4j/pull/7730)
  * Changed default to --requires-password-change=true for neo4j-admin users create [#7813](https://github.com/neo4j/neo4j/pull/7813)
* New features
  * Extend procedure annotation to allow per-procedure permissions [#7788](https://github.com/neo4j/neo4j/pull/7788)
  * Moved user management to community edition [#7768](https://github.com/neo4j/neo4j/pull/7768)
  * User names will now be included in the query log [#7786](https://github.com/neo4j/neo4j/pull/7786)
  * Add support for secure LDAP (StartTLS, LDAPS) [#7828](https://github.com/neo4j/neo4j/pull/7828)
* Bug fixes
  * Fixed grammar of security feature error messages [#7744](https://github.com/neo4j/neo4j/pull/7744)
  * Fix parsing of group-to-role mapping to support full AD/LDAP distinguished names [#7824](https://github.com/neo4j/neo4j/pull/7824)

Kernel:
* Fixes an issue where multi-partition indexes would, during startup, sometimes not be recognized as ONLINE when in fact they were. This would result in an unnecessary full population of the index [#7826](https://github.com/neo4j/neo4j/pull/7826)
* Faster import tool due to ability to better utilize all available resources and higher I/O saturation [#7790](https://github.com/neo4j/neo4j/pull/7790)

Cypher:
* For empty statistics (such as when the database is empty), default to a single cardinality [#7734](https://github.com/neo4j/neo4j/pull/7734)
* Fixes a bug where pattern comprehensions inside complex expressions were being solved using the rule planner [#7774](https://github.com/neo4j/neo4j/pull/7774)
* Support warnings on usage of deprecated procedures [#7807](https://github.com/neo4j/neo4j/pull/7807)
* Fixes problems when value joins are used on array properties [#7335](https://github.com/neo4j/neo4j/pull/7335)
* Adds the ability to optionally annotate procedures with `@Description("...")`, which will be visible when invoking `CALL dbms.procedures()` [#7805](https://github.com/neo4j/neo4j/pull/7805)
* Fixes #7634 - escapes `:` when listing constraints [#7763](https://github.com/neo4j/neo4j/pull/7763)
* Fixes an issue so that accessing the relationship type of a deleted relationship does not throw an exception [#7796](https://github.com/neo4j/neo4j/pull/7796)
* Fixes the inability to use returned point types as parameters to later queries [#7757](https://github.com/neo4j/neo4j/pull/7757)

Browser:
* Update neo4j-driver to 1.0.4
* Added user management frames (`:server user list` and `:server user add`)

Bolt Server:
* The server state machine has been overhauled and split into two state machines, one for managing protocol messages, the other for transactions [#7714](https://github.com/neo4j/neo4j/pull/7714)
* The server has been significantly hardened to drop connections on any deviation from protocol [#7714](https://github.com/neo4j/neo4j/pull/7714)
* `INIT` no longer permits retries for failed logins; a new connection should be used instead
* Some renaming to clarify "session" vs "connection"
* Return server version in `INIT` metadata [#7775](https://github.com/neo4j/neo4j/pull/7775)
* Include query timings in result metadata, specifically "time until result available" and "time until result consumed" [#7783](https://github.com/neo4j/neo4j/pull/7783)
* Support for passing bookmarks on `BEGIN` and receiving them back on `COMMIT` [#7799](https://github.com/neo4j/neo4j/pull/7799)

HTTP Server
* Fixed logging problem with Batch endpoint [#7724](https://github.com/neo4j/neo4j/pull/7724)

Shell
* `neo4j-shell` is deprecated; use `cypher-shell` instead
* `cypher-shell` has an option (`--encryption`) to choose between encrypted and unencrypted communication with the server

Packaging
* The Neo4j Debian package now depends on the headless version of the Java runtime packages

###3.1.0-M07

Kernel:
* Fixed NPE after reopen of IndexReader in legacy index [#7380](https://github.com/neo4j/neo4j/pull/7380)
* Open lucene indexes in read only mode when database started in read only mode (not applicable to ha setup) to prevent cases when usage of interrupts will result in deleted index [#7657](https://github.com/neo4j/neo4j/pull/7657)
* Speeding up enterprise 'high limit' record format by adding possibility to store small records in a fixed references form to avoid variable length encoding/decoding costs [#7670](https://github.com/neo4j/neo4j/pull/7670)

Import tool:
* Fixed an argument parsing bug in neo4j-import when multiple csv-files were specified on Windows [#7292](https://github.com/neo4j/neo4j/pull/7292)

Server:
* Default REST traversal expander to all relationships [#7735](https://github.com/neo4j/neo4j/pull/7735)

Procedures:
* Add `db.awaitIndex(label, property, timeout)` procedure which blocks until a specified index comes online. [#7694](https://github.com/neo4j/neo4j/pull/7694)

Packaging:
* The Docker image is now based on Alpine Linux instead of Debian. This fixes several security vulnerabilities and reduces the attack surface.
* The Docker image now exposes a `/logs` volume which can be used to access the Neo4j logs.
* Fixed java dependency in Debian package (no longer conflicts with Java9) [#7728](https://github.com/neo4j/neo4j/pull/7728)

Cypher Shell:
- Added multiline statement support [#25](https://github.com/neo4j/cypher-shell/pull/25)
- Added modes: verbose/plain. Verbose displays more information and is intended for interactive use. Plain displays only the data from queries, intended for scripting [#23](https://github.com/neo4j/cypher-shell/pull/23)

Cypher:
* Fixes #7544 - resolves a bug with returning mutable map result values [#7729](https://github.com/neo4j/neo4j/pull/7729)
* Fixes a bug causing queries using unnamed shortest paths to fail [#7599](https://github.com/neo4j/neo4j/pull/7599)
* Fixes #7546 - resolves a bug with deleting the same node more than once using `DETACH DELETE` [#7726](https://github.com/neo4j/neo4j/pull/7726)
* Procedure names may contain backticks in `CALL` [#7557](https://github.com/neo4j/neo4j/pull/7557)
* Fix semantic checking of procedure calls that use default arguments [#7725](https://github.com/neo4j/neo4j/pull/7725)

###3.1.0-M06

Cypher:
* Property access is now possible on expressions of type `Any` [#7567](https://github.com/neo4j/neo4j/pull/7567)
* Add `toBoolean` and deprecate `toInt()`, `upper()`, `lower()` and `rels()` [#7615](https://github.com/neo4j/neo4j/pull/7615)
* Introduce new syntax for parameters in Cypher (`$param` instead of `{param}`) [#7558](https://github.com/neo4j/neo4j/pull/7558)

Browser:
* Update neo4j-driver to 1.0.3
* Fixed vizualisation bug where auto-complete feature would not display nodes and relationships

Security:
* Support user flags in procedures `listUsers` and `showCurrentUser` [#7548](https://github.com/neo4j/neo4j/pull/7548)

Kernel:
 * Locks are now transaction termination aware by default, and the `unsupported.dbms.tx_termination_aware_locks` setting has been removed. This means that transactions that wait on locks held by other transactions, now respect when they are manually terminated. [#7554](https://github.com/neo4j/neo4j/pull/7554)
 * Fix a problem with manual termination of an active transaction via REST or Bolt, where the termination could race with the normal completion of the transaction, and in rare cases cause an unrelated other transaction to be terminated. [#7612](https://github.com/neo4j/neo4j/pull/7612)
 * Fixed exception thrown when iterating over reverseNodes() if Path was a single node long. [#7619](https://github.com/neo4j/neo4j/pull/7619)
 * Fix failure propagation in concurrent environment during appending of transactions to log. [#7621](https://github.com/neo4j/neo4j/pull/7621)
 * Fixes issue in Neo4j 3.0 where refreshing a legacy index that had not changed since last refresh would cause a null pointer exception. [#7631](https://github.com/neo4j/neo4j/pull/7631)
 * Read-only databases now open their index files in read-only mode as well. [#7651](https://github.com/neo4j/neo4j/pull/7651)

HA:
 * Manual termination of write transactions on slaves in an HA cluster, that races with a mode switch, will now no longer cause exceptions to be thrown, and thus no longer risk upsetting the mode switch process. This speeds up mode switch in these cases. [#7597](https://github.com/neo4j/neo4j/pull/7597)
 * When terminating an unsafe transaction on slave during pulling of updates from master, termination-related information is now logged. [#7636](https://github.com/neo4j/neo4j/pull/7636)

Import Tool:
 * Relationship group chains are defragmented so that dense nodes are read more efficiently. This was recently changed as part of importing relationships per type due to high memory usage. With this change the memory requirements are unchanged, but adds the benefit of relationship groups being co-located on disk per node. [#7435](https://github.com/neo4j/neo4j/pull/7435)

###3.1.0-M05

Security:
* LDAP support:
  * Multi-realm enterprise auth manager with LDAP [#7431](https://github.com/neo4j/neo4j/pull/7431) [#7461](https://github.com/neo4j/neo4j/pull/7461)
  * Authorization through LDAP group to role mapping [#7480](https://github.com/neo4j/neo4j/pull/7480)
* Native user support:
  * Added mode to Procedure annotation, deprecates PerformsWrites [#7451](https://github.com/neo4j/neo4j/pull/7451)
  * Do not logout user on password change [#7455] (https://github.com/neo4j/neo4j/pull/7455)
  * Protects admins from deleting themselves, suspending themselves, or removing themselves from the admin role. [#7462](https://github.com/neo4j/neo4j/pull/7462)
  * Mixing old and new procedure annotation is not supported [#7488](https://github.com/neo4j/neo4j/pull/7488)
  * Remove AccessMode from procedure context, use only AuthSubject [#7512](https://github.com/neo4j/neo4j/pull/7512)
  * Procedure exceptions with status should maintain status codes [#7512](https://github.com/neo4j/neo4j/pull/7512)
  * Improve security error messages, using correct status codes [#7515](https://github.com/neo4j/neo4j/pull/7515)
  * Ensure procedure restriction on transaction access mode cannot raise access [#7519](https://github.com/neo4j/neo4j/pull/7519)
* Listing/terminating transactions
  * Added listTransactions and terminateTransactionsForUser procedures for managing transactions [#7490](https://github.com/neo4j/neo4j/pull/7490)
  * Added graceful handling of termination of all own transactions for any user [#7520](https://github.com/neo4j/neo4j/pull/7520)
  * Added procedures for managing bolt sessions [#7532](https://github.com/neo4j/neo4j/pull/7532)
  * Terminate any active bolt sessions and transactions for a user who has been deleted, suspended or who has had their password changed [#7539](https://github.com/neo4j/neo4j/pull/7539)
* Command-line support in neo4j-admin:
  * Added the `set-password` command to neo4j-admin [#7586](https://github.com/neo4j/neo4j/pull/7586)

Cypher:
* Better handling for large number of filters [#7415](https://github.com/neo4j/neo4j/issues/7415)
* Fixes a bug where variables couldn't be used in pattern comprehensions [#7390](https://github.com/neo4j/neo4j/issues/7390)
* Proper error handling for single new line cypher queries [#7313](https://github.com/neo4j/neo4j/issues/7313)
* Fixes #7085 - Bad error message when parameter to `CREATE UNIQUE` is null [#7399](https://github.com/neo4j/neo4j/issues/7399)
* Functions `toInt()`, `toFloat()`, `labels()`, `type()` now accepts arguments with type `Any` [#7392](https://github.com/neo4j/neo4j/issues/7392)
* `LOAD CSV` failing to find the specified csv file is now a client error [#7384](https://github.com/neo4j/neo4j/issues/7384)
* `min()` and `max()` now accepts strings properly - fixes [#6979](https://github.com/neo4j/neo4j/issues/6979)
* Improve performance for queries with many `OPTIONAL MATCH` - fixes [#7407](https://github.com/neo4j/neo4j/issues/7407)
* Improve performance of variable length expands [#7486](https://github.com/neo4j/neo4j/issues/7486)
* It is now possible to declare and use named paths in pattern comprehensions [#7542](https://github.com/neo4j/neo4j/pull/7542)

Bolt:
* Better handling of RESET message in session state machine [#7356] (https://github.com/neo4j/neo4j/issues/7356)
* Fixed NullPointerException in ChunkedOutput when writing response to driver [#7470] (https://github.com/neo4j/neo4j/pull/7470)
* Better readable error message when missing username and password [#7487](https://github.com/neo4j/neo4j/pull/7487)
* TransientErrors (which includes DeadlockError) are reported to user [#7116](https://github.com/neo4j/neo4j/issues/7116)
* Better error handling for unpackable values [#7500] (https://github.com/neo4j/neo4j/pull/7500)

Kernel:
* Disable short lived read locks. [#7477](https://github.com/neo4j/neo4j/pull/7477)
* Allow relationship ids to be reused.
Introduce property 'dbms.ids.reuse.types.override' to specify names of id types (comma separated) that should be reused. Currently only 'RELATIONSHIP' type is supported. [#7242](https://github.com/neo4j/neo4j/pull/7242)
* Panic in case of any unexpected problems during queued transaction apply on slave. [#7457](https://github.com/neo4j/neo4j/pull/7457) 

HA:
* Fixes a problem where deleted property record ids may be reused twice after a role switch in HA, causing properties to be overwritten [#7342](https://github.com/neo4j/neo4j/pull/7342)
* Partitioned instances revert to PENDING state while allowing read only operations [#7423](https://github.com/neo4j/neo4j/pull/7423)
* Safe freeing of ids for HA slaves [#7477](https://github.com/neo4j/neo4j/pull/7477)

Import Tool:
- Fixed an argument parsing bug in neo4j-import when multiple csv-files were specified on Windows [#7292](https://github.com/neo4j/neo4j/pull/7292)

Packaging:
- Allow Debian package users to configure shutdown parameters via defaults [#7323](https://github.com/neo4j/neo4j/pull/7323)
- Included a new `cypher-shell` [#7501](https://github.com/neo4j/neo4j/pull/7501)

Misc:
- Merged `neo4j-wrapper.conf` and `neo4j.conf` into a single configuration file. `neo4j-wrapper.conf` is still parsed if it exists for backward compatibility's sake. [#7351](https://github.com/neo4j/neo4j/pull/7351)


###3.1.0-M04

Security (Enterprise):
* Make the auth directory an internal setting - [#7337](https://github.com/neo4j/neo4j/pull/7337)
* Set enterprise auth manager to be default for enterprise edition - [#ed24761a](https://github.com/neo4j/neo4j/pull/7421/commits/ed24761a6b8b4f4630ce2e96f1dc3aa6f490644b)
* Implemented procedures for users and role management:
  * Suspend and activate users - [#7329](https://github.com/neo4j/neo4j/pull/7329)
  * List users and roles - [#7354](https://github.com/neo4j/neo4j/pull/7354)
  * Enhanced listing of users and roles - [#7421](https://github.com/neo4j/neo4j/pull/7421)
  * Show current user - [#7421](https://github.com/neo4j/neo4j/pull/7421)
  * Change a users password - [#7408](https://github.com/neo4j/neo4j/pull/7408)
* Bug fixes:
  * Fixed user creation to check for password validity - [#7428](https://github.com/neo4j/neo4j/pull/7428)
  * Fixed predefined roles for enterprise-auth-manager - [#7421](https://github.com/neo4j/neo4j/pull/7421)
  * Fixed clearing of auth cache on user management operations - [#7332](https://github.com/neo4j/neo4j/pull/7332)
  * Fixed adding empty user to roles - [#7427](https://github.com/neo4j/neo4j/pull/7427)

Kernel
  * Transaction termination aware locks [#7343](https://github.com/neo4j/neo4j/pull/7343)
  * Fixes issue with relationship group type overflow [#7363](https://github.com/neo4j/neo4j/pull/7363)
  * Fixed NPE after reopen of IndexReader in legacy index [#7380](https://github.com/neo4j/neo4j/pull/7380)

Browser
  * Use Bolt JS Driver 1.0.2
  * Fixed: Export results as CSV for Bolt connections
  * Fixed: Optimize 'auto-complete' query
  * Fixed: Escape property names in rows result

Cypher:
* Improved handling of variable length patterns [7219](https://github.com/neo4j/neo4j/pull/7419)
* Bug fix for pattern comprehension and `ExpandInto` [7390](https://github.com/neo4j/neo4j/pull/7390)

###3.1.0-M03

Cypher:
* Set a Neo-specific user-agent when using `LOAD CSV` connections - [#7210](https://github.com/neo4j/neo4j/pull/7210)
* Fixes the handling of null lists for the `IN` operator - [#7190](https://github.com/neo4j/neo4j/pull/7190)
* Resolves the ambiguity between Geographic and Cartesian CRS - [#7165](https://github.com/neo4j/neo4j/pull/7165)
* Removes `ExtendedExecutionResult` and `ExtendedPlanDescription` as these are now obsolete - [#7191](https://github.com/neo4j/neo4j/pull/7191)
* Gives a semantic exception when providing an aggregation function call as a direct argument to a procedure - [#7197](https://github.com/neo4j/neo4j/pull/7197)
* Handles gracefully the accessing of properties of a newly-deleted node or relationship - [#7217](https://github.com/neo4j/neo4j/pull/7217)
* Extends auto-parametrization to include lists - [#7248](https://github.com/neo4j/neo4j/pull/7248)
* Improves the performance of `toInt` - [#7247](https://github.com/neo4j/neo4j/pull/7247)
* Improves the performance of variable-length queries containing `all` or `none` predicates - [#7294](https://github.com/neo4j/neo4j/pull/7294)
* Improves the performance of the evaluation of `IN` - [#7326](https://github.com/neo4j/neo4j/pull/7326) [#7253](https://github.com/neo4j/neo4j/pull/7253)

Packaging:
* Workaround for OpenJDK 9 being in the Ubuntu 16.04 repos [#7222](https://github.com/neo4j/neo4j/pull/7222) [#7188](https://github.com/neo4j/neo4j/issues/7188)
* Fixes a bug where changes to the `NEO4J_ULIMIT_NOFILE` default is not used on restart. (Debian packages only.)

Security (Enterprise):
* A minimal auth manager based on Apache Shiro, with multiple users, groups and roles - [#7108](https://github.com/neo4j/neo4j/pull/7108)
* Procedures to create users and delete users - [#7266](https://github.com/neo4j/neo4j/pull/7266) [#7301](https://github.com/neo4j/neo4j/pull/7301)
* Procedures to add and remove users from roles - [#7297](https://github.com/neo4j/neo4j/pull/7297)
* Ensure that credentials are valid prior to requesting a password change - [#7246](https://github.com/neo4j/neo4j/pull/7246)
* Create a default user 'neo4j' with full access rights (unless the auth file has been configured manually) - [#7230](https://github.com/neo4j/neo4j/pull/7230)

Kernel: 
* Fix very rare decoding bug with dynamic records, where unused records would temporarily appear to be in use and contain garbage data - [#7310](https://github.com/neo4j/neo4j/pull/7310)
* Reintroduced read locks on property reads until discovered issues have been resolved - [7349](https://github.com/neo4j/neo4j/pull/7348)
* Tools like consistency checker and backup no longer need to explicitly specify store format, this is now automatically detected - [#7141](https://github.com/neo4j/neo4j/pull/7141)
* Decrease default sampling size gathering statistics for non-unique indexes, and introduced configuration setting to tweak this value - [#7160](https://github.com/neo4j/neo4j/pull/7160)

###3.1.0-M02

Known Issues:
* Property record ids may be reused twice after a role switch in HA potentially resulting in overwitten properties
* Properties may be read inconsistently on slaves in HA when simultaneously pulling updates

Cypher:
* Miscellaneous improvements to LOAD CSV
* Use GeoJSON for point serialisation in REST - [#7119](https://github.com/neo4j/neo4j/pull/7119) [#7104](https://github.com/neo4j/neo4j/pull/7104)
* Fixes #7087 - resolves a bug whereby procedures yielding a collection of nodes were returning only a single node - [#7112](https://github.com/neo4j/neo4j/pull/7112)
* Fixes #7046 - resolves a bug whereby paths could not be returned from procedures - [#7105](https://github.com/neo4j/neo4j/pull/7105)
* Fixes #7084 - resolves a bug causing an out of memory issue when using `PERIODIC COMMIT` in the shell - [#7109](https://github.com/neo4j/neo4j/pull/7109)
* Better error messages for percentile functions - [#7142](https://github.com/neo4j/neo4j/pull/7142)
* Fixes #7059 - resolves a bug whereby using a regular expression in the `WHERE` clause led to invalid results being returned [#7157](https://github.com/neo4j/neo4j/pull/7157)
* Fixes the running of `MERGE` inside `FOREACH` in compatibility mode - [#7146](https://github.com/neo4j/neo4j/pull/7146)
* Fixes issue when removing properties from variables having an unknown type - [#7152](https://github.com/neo4j/neo4j/pull/7152)
* Fixes #7053 and #7055 - allow `ToString` to defer some type checks to runtime - [#7169](https://github.com/neo4j/neo4j/pull/7169)
* Improved error handling for spatial points - [#7120](https://github.com/neo4j/neo4j/pull/7120)
* Add pattern comprehension and map projection to Cypher so that tree-shaped data may be returned from a query - [#7125](https://github.com/neo4j/neo4j/pull/7125)

Packaging:
* Set a default max number of open files in `/etc/default/neo4j` [#7095](https://github.com/neo4j/neo4j/pull/7095) [#7111](https://github.com/neo4j/neo4j/pull/7111)

Bug fixes:
* Fixed the `-` argument in `neo4j-shell` for reading files via STDIN [#7090](https://github.com/neo4j/neo4j/pull/7090) [#7056](https://github.com/neo4j/neo4j/issues/7056)
* Make sure `/var/run/neo4j` exists when starting the service [#7086](https://github.com/neo4j/neo4j/issues/7086)

Browser:  
* Display index used when doing NodeIndexSeek, in query plan
* Update neo4j-driver to 1.0.1
* Fix: Don't require server config `browser.remote_content_hostname_whitelist` to include protocol.
* Fix: Don't display 0 ms for periodic commit queries.
* Fix: Optimizations in text table rendering

Security:
* Load the authorization manager dynamically - [#6721](https://github.com/neo4j/neo4j/pull/6721) [#7130](https://github.com/neo4j/neo4j/pull/7130)

Kernel:
* Fix rare record decoding exceptions caused by page reads racing with page writes to the same record, or page eviction - [#7089](https://github.com/neo4j/neo4j/pull/7089)
* Reading properties scales better by no longer needing to acquire read locks.
This also removes `experimental.use_read_locks_on_property_reads` setting. - [#7179](https://github.com/neo4j/neo4j/pull/7179)

###3.1.0-M01

Cypher: 
* Fixes IDP solver configs to prevent unnecessary expansion [#7047](https://github.com/neo4j/neo4j/pull/7047)