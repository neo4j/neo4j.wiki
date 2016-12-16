NOTE: All 3.2.x versions and milestones require java 8

## 3.2.0-alpha02

*not yet released*

## 3.2.0-alpha01

### Kernel

- Introduce lock acquisition timeout [\#8062](https://github.com/neo4j/neo4j/pull/8062)
- Fixes importer issue which could hang shutdown during panic [\#8198](https://github.com/neo4j/neo4j/pull/8198)
- The default heuristic value for the `dbms.pagecache.memory.size` setting has been changed to work better in deployments where the configured available heap memory is very small, relative to the available system memory. A warning is now written to the log, when the page cache memory has not been explicitly configured. In embedded deployments, the result of `config.get( GraphDatabaseSettings.pagecache_memory )` will now be `null` instead a the computed heuristic, in order to indicate when the setting has not been explicitly configured. [\#8308](https://github.com/neo4j/neo4j/pull/8308)
- Setting dbms.tracer=null will no longer prevent the database from starting when metrics are enabled [\#8402](https://github.com/neo4j/neo4j/pull/8402)
- Add validation of schema and legacy index values: do not allow nulls, values that over exceed lucene max term size, etc. [\#8404](https://github.com/neo4j/neo4j/pull/8404)
- Use label scan store by default if possible for schema index population [\#8405](https://github.com/neo4j/neo4j/pull/8405)
- Update legacy indexes to preserve documents sort fields on update [\#8462](https://github.com/neo4j/neo4j/pull/8462)
- Add deferred locks to a list of enterprise edition dependencies [\#8465](https://github.com/neo4j/neo4j/pull/8465)
- Better exception handling during shutdown in Neo4jJobScheduler [\#8475](https://github.com/neo4j/neo4j/pull/8475)
- Lower default checkpoint system strain by changing checkpoint interval from 5m to 15m and iops limit from 1000 to 300. [\#8479](https://github.com/neo4j/neo4j/pull/8479)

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
- User-defined functions and procedures will now print a more helpful error message, including its signature, when used erroneously. [\#8177](https://github.com/neo4j/neo4j/pull/8177)
- Support `CALL .. YIELD .. WHERE ..` [\#8200](https://github.com/neo4j/neo4j/pull/8200)
- Allow Cypher to solve OR predicates with multiple leaf plans [\#8214](https://github.com/neo4j/neo4j/pull/8214)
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
- Rewrite comparisons between literals into booleans when possible [\#8276](https://github.com/neo4j/neo4j/pull/8276)
- Fix a bug where aliasing of aggregations caused queries to fail in semantic checking. [\#8278](https://github.com/neo4j/neo4j/pull/8278)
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
- Added the rewriter which removes unnecessary optional matches [\#8319](https://github.com/neo4j/neo4j/pull/8319)

    
    This is the 3.2 version of #8106
- Introduce PruningVarExpand operator [\#8355](https://github.com/neo4j/neo4j/pull/8355)
- Fixes a bug whereby previously-bound nodes were created when using `FOREACH` on a mixed-type collection [\#8367](https://github.com/neo4j/neo4j/pull/8367)

    
    Foreach on a mixed/Any type collection containing nodes should not
    create nodes already bound by the loop variable.
    
    Switches to use SemanticTable.isNode(_:String) which correctly infers node type.
- Fixed error in relationship direction in VarLengthExpand description [\#8368](https://github.com/neo4j/neo4j/pull/8368)
- `RETURN *` with `ORDER BY` should not leak internal variable names in the final [\#8389](https://github.com/neo4j/neo4j/pull/8389)

    result due to AST rewriting.
- Ensures that shortest path enforces relationship uniqueness when using the exhaustive fallback plan. This only applies to cases where a predicate require the exhaustive fallback plan. [\#8395](https://github.com/neo4j/neo4j/pull/8395)
- Solve bug when combining pattern comprehension and map projections [\#8406](https://github.com/neo4j/neo4j/pull/8406)
- Make sure all expressions are shown in plan descriptions [\#8421](https://github.com/neo4j/neo4j/pull/8421)
- Support count in compiled runtime [\#8439](https://github.com/neo4j/neo4j/pull/8439)
- Remove RULE planner [\#8452](https://github.com/neo4j/neo4j/pull/8452)
- Upgrade Cypher compiler dependency to 2.3.8 [\#8487](https://github.com/neo4j/neo4j/pull/8487)
- Teach the cost planner how to use legacy relationship indexes [\#8501](https://github.com/neo4j/neo4j/pull/8501)

### Packaging

- Fixed `neo4j install-service` on Windows 7 [\#8242](https://github.com/neo4j/neo4j/pull/8242)
- Print a helpful message if JAVA_HOME is incorrectly defined [\#8445](https://github.com/neo4j/neo4j/pull/8445)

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
- Store copies from a Read Replica could result in index files appearing in the top level database directory. This no longer is the case and index files are always placed in the correct subdirectory. [\#8425](https://github.com/neo4j/neo4j/pull/8425)
- do not allow message handling before being started [\#8427](https://github.com/neo4j/neo4j/pull/8427)
- Do not start read replica until store is up-to-date [\#8436](https://github.com/neo4j/neo4j/pull/8436)
- Fix bug where network thread worker would stop if inbound channel queue was full [\#8450](https://github.com/neo4j/neo4j/pull/8450)
- Fix for bug where we'd say that an index didn't exist in the range if it was in the last range being stored [\#8466](https://github.com/neo4j/neo4j/pull/8466)

### Tools

- Improved `neo4j-admin help` output. [\#8160](https://github.com/neo4j/neo4j/pull/8160)
- Location of consistency check report can be specified for `neo4j-admin check-consistency` and `neo4j-admin backup` [\#8279](https://github.com/neo4j/neo4j/pull/8279)
- Fixed path calculations in `neo4j-admin dump` and `neo4j-admin load` [\#8288](https://github.com/neo4j/neo4j/pull/8288)

    - specifying `--to=foo` which previously didn't work is now equivalent to `--to=./foo`
    - now follows symlinks, in case the database directory is a symlink for example
    - improved formatting of all help texts
- `neo4j-admin`: added `version` command [\#8305](https://github.com/neo4j/neo4j/pull/8305)

    
    This command can be pointed against a store and reports information
    about its version. 
    
    ```
    usage: neo4j-admin version --store=<path-to-dir>
    ```
    
    Two example outputs are
    
    - If store matches latest known version to the tool:
    
    ```
    Store format version:    v0.A.7
    Introduced in version:   3.0.0
    Current version:         3.0.5
    ```
    
    - If store is older than latest known version to the tool:
    
    ```
    Store format version:    v0.A.5
    Introduced in version:   2.2.0
    Superseded in version:   2.3.0
    Current version:         3.0.5
    ```

### Browser

- Update JS driver to 1.0.0 [\#105](https://github.com/neo4j/neo4j-browser/pull/105)
- Update Neo4j JS Driver to 1.0.2 [\#179](https://github.com/neo4j/neo4j-browser/pull/179)
- Update neo4j js driver to 1.0.3 [\#189](https://github.com/neo4j/neo4j-browser/pull/189)
- Get Bolt address from server discovery service [\#199](https://github.com/neo4j/neo4j-browser/pull/199)
- Query parameter support added [\#218](https://github.com/neo4j/neo4j-browser/pull/218)
- Persist visualization auto-complete of relationships and add it to Settings Drawer. [\#220](https://github.com/neo4j/neo4j-browser/pull/220)
- Cypher frame now only loads ascii table results when required [\#225](https://github.com/neo4j/neo4j-browser/pull/225)
- Enable Bolt setting by default [\#229](https://github.com/neo4j/neo4j-browser/pull/229)
- List and kill running queries with the new command `:qs` [\#240](https://github.com/neo4j/neo4j-browser/pull/240)
- See Core-Edge cluster in `:sysinfo` and connect to individual members [\#249](https://github.com/neo4j/neo4j-browser/pull/249)
- Update neo4j-driver to 1.1.0 [\#250](https://github.com/neo4j/neo4j-browser/pull/250)
- Bolt query execution time is now timed on the server side. [\#254](https://github.com/neo4j/neo4j-browser/pull/254)
- Update links to docs on pre-releases to 'beta' [\#260](https://github.com/neo4j/neo4j-browser/pull/260)
- Rename command :qs -> :queries [\#270](https://github.com/neo4j/neo4j-browser/pull/270)
- Include the server version in the beta docs url [\#282](https://github.com/neo4j/neo4j-browser/pull/282)
- Show 'beta' welcome frame for pre-releases to promote new features and how users can send us feedback. [\#288](https://github.com/neo4j/neo4j-browser/pull/288)
- Enable :queries command only when procedure is available [\#301](https://github.com/neo4j/neo4j-browser/pull/301)
- Sort user roles alphabetically in user admin frame [\#302](https://github.com/neo4j/neo4j-browser/pull/302)
- Add support for the `bolt+routing` protocol when in a Causal Cluster [\#322](https://github.com/neo4j/neo4j-browser/pull/322)
- Give users feedback when setting :param [\#334](https://github.com/neo4j/neo4j-browser/pull/334)
- Reuse connections for heartbeat to not flood the security log with login items [\#335](https://github.com/neo4j/neo4j-browser/pull/335)

### Bolt Server

- Errors raised in unpacking should also be sent back to client [\#8192](https://github.com/neo4j/neo4j/pull/8192)
- Give client error message on all failures [\#8196](https://github.com/neo4j/neo4j/pull/8196)

### Cypher Shell

- Added modes: verbose/plain. Verbose displays more information and is intended for interactive use. Plain displays only the data from queries, intended for scripting [\#23](https://github.com/neo4j/cypher-shell/pull/23)
- Added multiline statement support [\#25](https://github.com/neo4j/cypher-shell/pull/25)
- Added option (`--encryption`) to choose between encrypted and unencrypted communication with the server [\#36](https://github.com/neo4j/cypher-shell/pull/36)
- Added option `--debug` to get additional information in case of errors [\#41](https://github.com/neo4j/cypher-shell/pull/41)
- Made semicolons optional for shell commands [\#55](https://github.com/neo4j/cypher-shell/pull/55)
- Added version of connected Neo4j to welcome message [\#56](https://github.com/neo4j/cypher-shell/pull/56)
- Fixed lack of interactive detection on Windows [\#57](https://github.com/neo4j/cypher-shell/pull/57)

    - Now always uses interactive mode on Windows by default
    - If non-interactive mode is desired (for scripting) then a new flag `--non-interactive` has been added
- Insist that username is not empty [\#67](https://github.com/neo4j/cypher-shell/pull/67)
- Fallback to plain `bolt://` when url scheme is `bolt+routing://` [\#69](https://github.com/neo4j/cypher-shell/pull/69)
