
## 3.3.0


### Kernel

- Fix online backup of read-only instances with schema and legacy indexes. [\#10202](https://github.com/neo4j/neo4j/pull/10202)
- Fix a bug that would cause exceptions with the message `The statement has been closed.` when using the traversal API from inside procedures. [\#10206](https://github.com/neo4j/neo4j/pull/10206)
- Fix a bug where an entity could be temporarily excluded from some index query results if another key indexed on the same entity were removed. [\#10271](https://github.com/neo4j/neo4j/pull/10271)

### Cypher

- Fix where multiple label predicates are combined with OR [\#10195](https://github.com/neo4j/neo4j/pull/10195)
- Fixes #8201 so shortestPath and allShortestPaths have the right type in WITH clauses [\#10249](https://github.com/neo4j/neo4j/pull/10249)
- Fixes #2556 so that a sensible error message is generated when "not" is parsed as a function. [\#10262](https://github.com/neo4j/neo4j/pull/10262)

### Browser

- Autologin to Browser Sync and obey server config `browser.allow_outgoing_connections` [\#641](https://github.com/neo4j/neo4j-browser/pull/641)
- Fix setting initial password over officially trusted TLS certificates and when encryption is required [\#650](https://github.com/neo4j/neo4j-browser/pull/650)
- Rename references to Neo4j Technology -> Neo4j, Inc [\#653](https://github.com/neo4j/neo4j-browser/pull/653)
- In query plan: show signature of the procedure that got called [\#654](https://github.com/neo4j/neo4j-browser/pull/654)
- In query plan: show the label that has been scanned [\#655](https://github.com/neo4j/neo4j-browser/pull/655)
- Fix viz bug where boolean captions didn't show up on graph elements [\#657](https://github.com/neo4j/neo4j-browser/pull/657)
- Add 3rd party LICENSES.txt and NOTICE.txt [\#659](https://github.com/neo4j/neo4j-browser/pull/659)

## 3.3.0-rc1


### Kernel

- Fix issue https://github.com/neo4j/neo4j/issues/10132 [\#10200](https://github.com/neo4j/neo4j/pull/10200)

### Cypher

- Only perform check on conflicting mode when `@PerformsWrites` is present [\#10093](https://github.com/neo4j/neo4j/pull/10093)
- Shade ASM library to avoid version conflicts in embedded deployments [\#10128](https://github.com/neo4j/neo4j/pull/10128)
- Change the behaviour of min and max to not throw exceptions when aggregating values other than numbers and strings. [\#10167](https://github.com/neo4j/neo4j/pull/10167)

### Causal Clustering

- Fix store copy of growing files [\#10105](https://github.com/neo4j/neo4j/pull/10105)
- Make topology address exception checked [\#10135](https://github.com/neo4j/neo4j/pull/10135)
- Enable hazelcast logging through custom factory [\#10169](https://github.com/neo4j/neo4j/pull/10169)
- Hazelcast bind any [\#10171](https://github.com/neo4j/neo4j/pull/10171)
- Removing the multi-DC flag for refuse-to-be-leader. [\#10207](https://github.com/neo4j/neo4j/pull/10207)
- Increase catchup client timeout to 20s [\#10208](https://github.com/neo4j/neo4j/pull/10208)

### Tools

- `neo4j-admin restore` now exits with error if directory is not a backup [\#10069](https://github.com/neo4j/neo4j/pull/10069)

### Bolt Server

- upgrade jetty server to 9.2 [\#10114](https://github.com/neo4j/neo4j/pull/10114)

## 3.3.0-beta02


### Cypher

- Fixed planner issue involving distinct together with skip/limit [\#10066](https://github.com/neo4j/neo4j/pull/10066)
- Make sure built-in procedures close resources when done [\#10071](https://github.com/neo4j/neo4j/pull/10071)

### Security

- Latest netty and support OpenSSL [\#10062](https://github.com/neo4j/neo4j/pull/10062)

### Causal Clustering

- Mark legacy SSL policy settings as deprecated [\#10084](https://github.com/neo4j/neo4j/pull/10084)

### Browser

- Fix various bugs in editor Cypher parsing [\#642](https://github.com/neo4j/neo4j-browser/pull/642)
- Fix Browser not being able to run cypher queries when using TLS and self signed certs [\#644](https://github.com/neo4j/neo4j-browser/pull/644)

### Cypher Shell

- Updated Bolt driver to 1.4.3 [\#104](https://github.com/neo4j/cypher-shell/pull/104)

## 3.3.0-beta01


### Kernel

- Validate type of fields added to legacy index. [\#9926](https://github.com/neo4j/neo4j/pull/9926)
- Heavily reduces contention on generating ids [\#9961](https://github.com/neo4j/neo4j/pull/9961)
- Fusion index enabled by default [\#9980](https://github.com/neo4j/neo4j/pull/9980)
- Store highId backwards scan happens only when necessary [\#10022](https://github.com/neo4j/neo4j/pull/10022)
- Defaults record id batch size to 20 [\#10040](https://github.com/neo4j/neo4j/pull/10040)

### Cypher

- dbms.killQueries now shows if it failed to kill a query [\#9865](https://github.com/neo4j/neo4j/pull/9865)
- Add procedures for manual indexes [\#9909](https://github.com/neo4j/neo4j/pull/9909)
- Renamed manual/auto index procedures to 'explicit'. [\#10002](https://github.com/neo4j/neo4j/pull/10002)

### Security

- Upgraded shiro-core version to 1.4.0 and  commons-digester to  commons-digester3 3.2. [\#10019](https://github.com/neo4j/neo4j/pull/10019)

    This upgrade is due to a security problem with commons-beanutils-1.8.3. See https://nvd.nist.gov/vuln/detail/CVE-2014-0114 for more details.

### Causal Clustering

- Replication throttling [\#9879](https://github.com/neo4j/neo4j/pull/9879)
- Free id keeper enhancement [\#9954](https://github.com/neo4j/neo4j/pull/9954)

### Browser

- Fix null not rendering in table view results [\#633](https://github.com/neo4j/neo4j-browser/pull/633)
- Fix generated query for sidebar meta items named ‘*’ [\#634](https://github.com/neo4j/neo4j-browser/pull/634)
- Update neo4j-driver to 1.4.0 [\#639](https://github.com/neo4j/neo4j-browser/pull/639)

## 3.3.0-alpha07


### Kernel

- Procedures now close acquired KernelStatements [\#9764](https://github.com/neo4j/neo4j/pull/9764)
- Importer collects relationships with missing data [\#9796](https://github.com/neo4j/neo4j/pull/9796)
- Native + Lucene Fusion index as default [\#9804](https://github.com/neo4j/neo4j/pull/9804)
- Introduce `dbms.setConfigValue` to change dynamic configuration values [\#9812](https://github.com/neo4j/neo4j/pull/9812)
- Renamed dbms.allow_format_migration to dbms.allow_upgrade for clarification [\#9853](https://github.com/neo4j/neo4j/pull/9853)

### Cypher

- Update scala to 2.11.11 (minor version change) [\#9918](https://github.com/neo4j/neo4j/pull/9918)

### Packaging

- neo4j.service now waits until network is available before starting [\#9899](https://github.com/neo4j/neo4j/pull/9899)

### Causal Clustering

- Introduce connect-randomly-to-server-group upstream selection strategy for read replicas. [\#9869](https://github.com/neo4j/neo4j/pull/9869)

    If used this is configured using the causal_clustering.connect-randomly-to-server-group setting.

### Browser

- Use separate thread for running cypher queries [\#591](https://github.com/neo4j/neo4j-browser/pull/591)
- Fix display of zero length paths [\#604](https://github.com/neo4j/neo4j-browser/pull/604)
- Fix expand/collapse of plan results in all levels [\#610](https://github.com/neo4j/neo4j-browser/pull/610)
- Fix cypher result exports [\#611](https://github.com/neo4j/neo4j-browser/pull/611)
- Fix display of Neo4j integers in Cypher result frames [\#619](https://github.com/neo4j/neo4j-browser/pull/619)
- Add ability to download a query plan as png [\#624](https://github.com/neo4j/neo4j-browser/pull/624)
- Fix x overflow in frames with %-width in IE 11 [\#626](https://github.com/neo4j/neo4j-browser/pull/626)
- Sort keys when inspecting nodes [\#630](https://github.com/neo4j/neo4j-browser/pull/630)

## 3.3.0-alpha06


### Kernel

- Close statement in node relationships iterable's [\#9752](https://github.com/neo4j/neo4j/pull/9752)
- Importer option to disallow cache allocation on heap [\#9760](https://github.com/neo4j/neo4j/pull/9760)
- Reduces peak memory required by importer by 40% [\#9762](https://github.com/neo4j/neo4j/pull/9762)
- Importer doesn't allocate caches on heap by default [\#9769](https://github.com/neo4j/neo4j/pull/9769)
- More efficient log rotation checking [\#9774](https://github.com/neo4j/neo4j/pull/9774)
- Transaction timeout monitor [\#9779](https://github.com/neo4j/neo4j/pull/9779)

### Cypher

- TransactionBoundQueryContext no longer creates new statements [\#9790](https://github.com/neo4j/neo4j/pull/9790)

## 3.3.0-alpha05


### Kernel

- Add additional standard procedure dbms.getTXMetaData to access transactional metadata. [\#9652](https://github.com/neo4j/neo4j/pull/9652)
- Remove Lucene label scan index [\#9657](https://github.com/neo4j/neo4j/pull/9657)
- Fix bugs that prevented imports of more than 20 billion nodes from working, in environments where the amount of RAM available to the importer, was close to the amount of RAM required for the import. [\#9659](https://github.com/neo4j/neo4j/pull/9659)
- The importer can now process datasets that are so big that even the external-to-internal ID map cannot fit in memory [\#9670](https://github.com/neo4j/neo4j/pull/9670)
- Allow checkpoint finder to find transaction after checkpoint in large files [\#9682](https://github.com/neo4j/neo4j/pull/9682)
- Open legacy index in writable mode for non single instance read only environments [\#9688](https://github.com/neo4j/neo4j/pull/9688)

### Cypher

- Updates behaviour of comparisons between NaN and other numbers to follow the standard as described in CIP2016-06-14 (Comparability & Equality). [\#9661](https://github.com/neo4j/neo4j/pull/9661)

    
    Instead of following the IEEE-754 standard, which specifies that any comparison against a NaN should return false, the Cypher behaviour is to return NULL.
- Fix issue where a combination of SET, OPTIONAL MATCH and DISTINCT, caused the query to fail. [\#9671](https://github.com/neo4j/neo4j/pull/9671)
- Added Procedure for checking if all indexes are online. [\#9676](https://github.com/neo4j/neo4j/pull/9676)
- Make sure to LIMIT before EAGER [\#9687](https://github.com/neo4j/neo4j/pull/9687)
- Removed unnecessary assertion in UNION [\#9730](https://github.com/neo4j/neo4j/pull/9730)

### Security

- Legacy SSL policy must have client_auth set to NONE [\#9681](https://github.com/neo4j/neo4j/pull/9681)

### Causal Clustering

- NoOp lock manager for read replicas [\#9651](https://github.com/neo4j/neo4j/pull/9651)
- Resolve on connect in NonBlockingChannel [\#9679](https://github.com/neo4j/neo4j/pull/9679)

### Browser

- Make whitelist config for Browser not edition dependent [\#9615](https://github.com/neo4j/neo4j/pull/9615)

## 3.3.0-alpha04


### Kernel

- Speed up data linking in importer by increasing parallelism, and allowing out-of-order batch transfer [\#9564](https://github.com/neo4j/neo4j/pull/9564)
- Wait for open calls to finish on index drop and close [\#9569](https://github.com/neo4j/neo4j/pull/9569)
- Improved JMX disk usage information [\#9572](https://github.com/neo4j/neo4j/pull/9572)
- Cleanup confusing import tool config related options. [\#9574](https://github.com/neo4j/neo4j/pull/9574)
- Fixes issue where large import would try to allocate array larger than Integer.MAX_VALUE and fail. IdMapper memory usage slightly reduced for large imports too. [\#9577](https://github.com/neo4j/neo4j/pull/9577)
- Don't throw on removing non existent property in batch inserter. [\#9587](https://github.com/neo4j/neo4j/pull/9587)
- Invokes afterRollback on tx event handlers with failing beforeCommit [\#9605](https://github.com/neo4j/neo4j/pull/9605)
- The importer now accepts long values for the bad tolerance parameter. [\#9612](https://github.com/neo4j/neo4j/pull/9612)
- Fix broken label scan store for read only slaves in HA [\#9650](https://github.com/neo4j/neo4j/pull/9650)

### Cypher

- Fix for queries combining limit and aggregation in the compiled runtime. [\#9581](https://github.com/neo4j/neo4j/pull/9581)
- Fix an error that occurred for queries trying to query for an indexed list property in the compiled runtime. [\#9593](https://github.com/neo4j/neo4j/pull/9593)
- Fixes bug which materializes as a None.get stacktrace, typically by Cypher queries involving nested distinct/list/map/pattern comprehensions. [\#9604](https://github.com/neo4j/neo4j/pull/9604)

### High Availability

- HA IPv6 support [\#9598](https://github.com/neo4j/neo4j/pull/9598)
- Restore default HA pull interval to 10 seconds [\#9639](https://github.com/neo4j/neo4j/pull/9639)

### Causal Clustering

- IPv6 support in causal clustering [\#9620](https://github.com/neo4j/neo4j/pull/9620)
- Remove disabling of logs in core topology service [\#9633](https://github.com/neo4j/neo4j/pull/9633)

### Browser

- Introduce fetching client configuration from a remote JSON file [\#552](https://github.com/neo4j/neo4j-browser/pull/552)
- Add cluster role, db filename and total store size to sidebar [\#566](https://github.com/neo4j/neo4j-browser/pull/566)
- Add dark theme [\#581](https://github.com/neo4j/neo4j-browser/pull/581)
- Only display truthy connection data in the browser title [\#585](https://github.com/neo4j/neo4j-browser/pull/585)
- Save/Edit favorite in editor [\#593](https://github.com/neo4j/neo4j-browser/pull/593)
- Add support for setting browser `:config` with objects [\#594](https://github.com/neo4j/neo4j-browser/pull/594)
- Fix sluggish experience when having hundreds of thousands meta items [\#595](https://github.com/neo4j/neo4j-browser/pull/595)
- Fix app break when no events in UDC state [\#598](https://github.com/neo4j/neo4j-browser/pull/598)
- Fixes mapping issue when using :sysinfo with HA [\#599](https://github.com/neo4j/neo4j-browser/pull/599)
- Honor url whitelist when fetching remote grass files [\#600](https://github.com/neo4j/neo4j-browser/pull/600)
- Bring back `:style` command [\#602](https://github.com/neo4j/neo4j-browser/pull/602)
- Don't add repeated executed commands to history [\#609](https://github.com/neo4j/neo4j-browser/pull/609)

### Bolt Server

- Mark UnavailableException with the correct status code [\#9628](https://github.com/neo4j/neo4j/pull/9628)

## 3.3.0-alpha03


### Kernel

- Reduce the probability of getting false positive deadlocks from the Forseti lock manager used by default in Enterprise Edition [\#9465](https://github.com/neo4j/neo4j/pull/9465)
- Consistency checker now check label scan store for missing entries [\#9513](https://github.com/neo4j/neo4j/pull/9513)
- Added global page cache hit ratio to metrics [\#9515](https://github.com/neo4j/neo4j/pull/9515)
- NativeLSS will redo population if did not complete first time [\#9516](https://github.com/neo4j/neo4j/pull/9516)
- Speed up data linking in importer by increasing parallelism, and allowing out-of-order batch transfer. The linking of data used to account for about half the time of an import, importing the raw unlinked data the other half). Now it typically accounts for far less than that. [\#9542](https://github.com/neo4j/neo4j/pull/9542)

### Cypher

- Add procedures for reading data from manual indexes. Replaces `START n=node:index(...)` and `START r =relationship:index(...)`. [\#9501](https://github.com/neo4j/neo4j/pull/9501)
- Extended isolateAggregations to handle all expressions with inner scopes [\#9504](https://github.com/neo4j/neo4j/pull/9504)
- Fix bug around pattern comprehensions [\#9520](https://github.com/neo4j/neo4j/pull/9520)
- Make sure to not use locking index seeks with read-only queries [\#9521](https://github.com/neo4j/neo4j/pull/9521)
- Fix issue with the compiled runtimes handling of optional expand when the incoming bound node is null. This change removes support for optional expand entirely from the compiled runtime. [\#9524](https://github.com/neo4j/neo4j/pull/9524)
- Fix issue with PruningVarExpander not checking for projected dependencies. [\#9532](https://github.com/neo4j/neo4j/pull/9532)
- Fix issue where a combination of `DELETE`, `OPTIONAL MATCH` and `DISTINCT`, caused the query to fail. [\#9533](https://github.com/neo4j/neo4j/pull/9533)
- Fix a null pointer error with InputPosition [\#9538](https://github.com/neo4j/neo4j/pull/9538)

### Security

- Enable support for logging in with sAMAccountName (`dbms.security.ldap.authentication.use_samaccountname=true`) instead of distinguished name to ldap server , requires setting `dbms.security.ldap.authorization.system_username` and `dbms.security.ldap.authorization.system_password` [\#9410](https://github.com/neo4j/neo4j/pull/9410)
- Unified SSL support and secure cluster communications [\#9464](https://github.com/neo4j/neo4j/pull/9464)

### Causal Clustering

- Fix discovery listen address ignored [\#9530](https://github.com/neo4j/neo4j/pull/9530)

### Misc

- License Lucene Index Upgrade as GPL [\#9529](https://github.com/neo4j/neo4j/pull/9529)

## 3.3.0-alpha02


### Kernel

- Additional log message and more verbose error message for count store. [\#9431](https://github.com/neo4j/neo4j/pull/9431)

### Cypher

- Fix problem with the compiled runtime when solving OR predicates using two index seeks. [\#9466](https://github.com/neo4j/neo4j/pull/9466)

### High Availability

- Internal restarts no longer break bolt connections [\#9451](https://github.com/neo4j/neo4j/pull/9451)

### Causal Clustering

- Fixes issue where a cluster seeded with an empty store would occasionally fail to start [\#9424](https://github.com/neo4j/neo4j/pull/9424)

### Config

- Added config settings to specify locations of individual log files [\#9439](https://github.com/neo4j/neo4j/pull/9439)

### Browser

- Parse server config duration strings correctly [\#563](https://github.com/neo4j/neo4j-browser/pull/563)

### Docker

- Fixed setting config values via environment values [\#91](https://github.com/neo4j/docker-neo4j/pull/91)

### Misc

- Fixed output of 'time settings' in `dbms.listConfig` and JMX [\#9442](https://github.com/neo4j/neo4j/pull/9442)

## 3.3.0-alpha01


### Kernel

- Parallel I/O in importer [\#9273](https://github.com/neo4j/neo4j/pull/9273)
- Removes import stage calculating dense nodes [\#9274](https://github.com/neo4j/neo4j/pull/9274)
- Allow concurrent index drops during indexes forcing operation [\#9276](https://github.com/neo4j/neo4j/pull/9276)
- Cluster has ability to recover from half-applied constraint [\#9290](https://github.com/neo4j/neo4j/pull/9290)
- Lowers batch size of input-reading stages in import [\#9341](https://github.com/neo4j/neo4j/pull/9341)
- Force count store rebuild during store migration [\#9359](https://github.com/neo4j/neo4j/pull/9359)
- Don't cache unchanged records in DirectRecordAccess [\#9386](https://github.com/neo4j/neo4j/pull/9386)
- Close statement acquired during getRelationshipTypeById call in StandardRelationshipActions [\#9399](https://github.com/neo4j/neo4j/pull/9399)
- Fix out-of-bounds issue when applying fixed-reference high-limit format records during recovery or cluster store-copy. Bumps transaction log version. [\#9427](https://github.com/neo4j/neo4j/pull/9427)

### Cypher

- Fixed error with accessing maps and lists with null, so it now evaluates to null instead [\#9272](https://github.com/neo4j/neo4j/pull/9272)
- Fixed error using pruning var-expand when relationship variable is referenced in predicate [\#9336](https://github.com/neo4j/neo4j/pull/9336)
- Fixed error with `START` clauses in 3.2 caused by the removal of the rule planner. [\#9354](https://github.com/neo4j/neo4j/pull/9354)
- Fixed error using pruning var expander with aggregation over path variable, and disallowed for maxlength=1 patterns. [\#9356](https://github.com/neo4j/neo4j/pull/9356)
- Fixes bug which materializes as a `None.get` stacktrace, typically by Cypher queries involving nested list/map/pattern comprehensions. [\#9389](https://github.com/neo4j/neo4j/pull/9389)
- Support USING INDEX for OR expressions [\#9416](https://github.com/neo4j/neo4j/pull/9416)
- Fixed problems with planning non-equality predicates that are OR'd together and could be solved with index range seeks or scans. [\#9438](https://github.com/neo4j/neo4j/pull/9438)

### Security

- List correct roles for dbms procedures [\#9294](https://github.com/neo4j/neo4j/pull/9294)
- User with expired credentials can only call procedure to change password and show current user [\#9302](https://github.com/neo4j/neo4j/pull/9302)

### Causal Clustering

- Makes Hazelcast timeouts depend on leader_election_timeout [\#9396](https://github.com/neo4j/neo4j/pull/9396)
- It is now possible to cleanly shutdown CC instances before they join the cluster [\#9423](https://github.com/neo4j/neo4j/pull/9423)

### Tools

- Added additional arguments to `neo4j-admin import` to match capabilities in `neo4j-import` [\#9360](https://github.com/neo4j/neo4j/pull/9360)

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
- Pre-release of rewritten version of Neo4j Browser. [\#380](https://github.com/neo4j/neo4j-browser/pull/380)
- Try to fetch guide remotely if not found locally [\#483](https://github.com/neo4j/neo4j-browser/pull/483)
- Fix slow loading of user and system info in database drawer [\#497](https://github.com/neo4j/neo4j-browser/pull/497)
- Read and act on server config retain_connection_credentials [\#498](https://github.com/neo4j/neo4j-browser/pull/498)
- Define URL to connect to with URL param 'connectURL' [\#500](https://github.com/neo4j/neo4j-browser/pull/500)
- Style table view and just show relevant information [\#516](https://github.com/neo4j/neo4j-browser/pull/516)
- Fix editor error when writing Cypher LOAD CSV or referencing non existing indexes [\#517](https://github.com/neo4j/neo4j-browser/pull/517)
- Fix failure to parse server config browser.remote_content_hostname_whitelist [\#521](https://github.com/neo4j/neo4j-browser/pull/521)
- Fix missing scrollbars in left drawer in some web browsers [\#523](https://github.com/neo4j/neo4j-browser/pull/523)
- Make the Browser commands case insensitive [\#524](https://github.com/neo4j/neo4j-browser/pull/524)
- Fix for collected graph items now showing up in viz [\#531](https://github.com/neo4j/neo4j-browser/pull/531)
- Bring back `:server status` command. [\#532](https://github.com/neo4j/neo4j-browser/pull/532)
- Present total db hits and time stats in PROFILE View [\#534](https://github.com/neo4j/neo4j-browser/pull/534)
- Backtick meta items in auto generated queries from drawer [\#536](https://github.com/neo4j/neo4j-browser/pull/536)
- Fix login for restricted users [\#537](https://github.com/neo4j/neo4j-browser/pull/537)
- Fix broken elapsed time in :queries frame [\#538](https://github.com/neo4j/neo4j-browser/pull/538)
- Add slider to text view statusbar [\#540](https://github.com/neo4j/neo4j-browser/pull/540)
- Listen for config maxFrames and enforce that limit in stream [\#541](https://github.com/neo4j/neo4j-browser/pull/541)
- Fix indicator being at start of line in error messages [\#544](https://github.com/neo4j/neo4j-browser/pull/544)
- Fix for sensitive dropdown menu closing too easy [\#545](https://github.com/neo4j/neo4j-browser/pull/545)
- Update document title with connected username and host [\#546](https://github.com/neo4j/neo4j-browser/pull/546)
- Add support for handling multiple commands from browser.post_connect_cmd [\#548](https://github.com/neo4j/neo4j-browser/pull/548)
- Escape backticks in meta item queries [\#549](https://github.com/neo4j/neo4j-browser/pull/549)
- Limit number of meta items shown in db drawer [\#550](https://github.com/neo4j/neo4j-browser/pull/550)
- Fix :help input with space [\#554](https://github.com/neo4j/neo4j-browser/pull/554)
- Fix unstable guide pagination [\#555](https://github.com/neo4j/neo4j-browser/pull/555)
- Fix missing auth headers on local `:GET`, `:POST` etc command requests [\#559](https://github.com/neo4j/neo4j-browser/pull/559)
- Fix cursor sometimes resetting to start position [\#561](https://github.com/neo4j/neo4j-browser/pull/561)

### Bolt Server

- Support for multiple bookmarks in Bolt server [\#9404](https://github.com/neo4j/neo4j/pull/9404)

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
- Fixed incorrect handling of bangs [!] in usernames/passwords [\#71](https://github.com/neo4j/cypher-shell/pull/71)
- empty password gives a more descriptive error message [\#74](https://github.com/neo4j/cypher-shell/pull/74)
- Fixed handling of pipes on Windows [\#78](https://github.com/neo4j/cypher-shell/pull/78)
- updated to neo4j java driver 1.2 [\#79](https://github.com/neo4j/cypher-shell/pull/79)
- cypher-shell now available in standalone Debian and RPM packages [\#82](https://github.com/neo4j/cypher-shell/pull/82)
- Added tabular output format [\#83](https://github.com/neo4j/cypher-shell/pull/83)
- automatically select output format when terminal is interactive or not [\#86](https://github.com/neo4j/cypher-shell/pull/86)
- Fix periodic commit statements [\#91](https://github.com/neo4j/cypher-shell/pull/91)
- Fixed startup crash on Alpine Linux [\#92](https://github.com/neo4j/cypher-shell/pull/92)

### Docker

- Configuration can be set from environment variables [\#83](https://github.com/neo4j/docker-neo4j/pull/83)
- Fixed issue which prevented `dbms.mode=ARBITER` from working [\#89](https://github.com/neo4j/docker-neo4j/pull/89)

### Misc

- 3.3 import feature parity [\#9372](https://github.com/neo4j/neo4j/pull/9372)
- print environment variables usage as part of help [\#9420](https://github.com/neo4j/neo4j/pull/9420)
