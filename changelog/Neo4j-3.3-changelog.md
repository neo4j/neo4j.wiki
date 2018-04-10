
## 3.3.5


### Kernel

- Fixes a CSV trim issue with fields containing only whitespace [\#11383](https://github.com/neo4j/neo4j/pull/11383)
- Fixed visibility of LDAP system password in debug.log through new `@Secret` annotation. [\#11401](https://github.com/neo4j/neo4j/pull/11401)

    
    Marking config settings as `@Secret` will cause them to be printed as `##########` in debug.log as well as the output of `CALL dbms.listConfig`.

### Cypher

- Fix bug with identical join hints on different optional matches [\#11240](https://github.com/neo4j/neo4j/pull/11240)
- Under some circumstances Cypher queries using `extract()` would hang indefinitely when accessed over bolt, if the result of extract was returned. This issue has been fixed. [\#11347](https://github.com/neo4j/neo4j/pull/11347)
- Fix problem with UNWIND of nodes in compiled runtime [\#11352](https://github.com/neo4j/neo4j/pull/11352)

### Causal Clustering

- Synchronous download [\#11470](https://github.com/neo4j/neo4j/pull/11470)

### Browser

- Sync styling with Browser sync [\#678](https://github.com/neo4j/neo4j-browser/pull/678)
- Disable editor highlighting with config option [\#703](https://github.com/neo4j/neo4j-browser/pull/703)
- Add more detailed error messages for known Browser/OS issues [\#706](https://github.com/neo4j/neo4j-browser/pull/706)
- Fix issue of some queries getting stuck because of the shape of the result [\#708](https://github.com/neo4j/neo4j-browser/pull/708)
- Use latest released neo4j-driver [\#711](https://github.com/neo4j/neo4j-browser/pull/711)
- Update :sysinfo to display 'Store sizes' jmx values [\#715](https://github.com/neo4j/neo4j-browser/pull/715)
- Fix for clearing local data when not signed in to browser sync [\#719](https://github.com/neo4j/neo4j-browser/pull/719)
- Fix memory leak in background job [\#723](https://github.com/neo4j/neo4j-browser/pull/723)

## 3.3.4


### Kernel

- Fixes as issue with applying index updates to unique indexes [\#11009](https://github.com/neo4j/neo4j/pull/11009)
- Traversal endpoint script execution is now disabled by default, by introducing the `unsupported.dbms.security.script_enabled` setting, and making it `false` by default. [\#11078](https://github.com/neo4j/neo4j/pull/11078)
- 3.1 Resolved inc backup debug.logs wrong location [\#11104](https://github.com/neo4j/neo4j/pull/11104)
- 3.2 Resolved inc backup debug.logs wrong location [\#11106](https://github.com/neo4j/neo4j/pull/11106)
- 3.3 Resolved inc backup debug.logs wrong location [\#11107](https://github.com/neo4j/neo4j/pull/11107)

### Cypher

- Fix bug where shortestPath unnecessarily required named nodes [\#10995](https://github.com/neo4j/neo4j/pull/10995)
- Fixes incorrect planning of pattern comprehension inside unwind [\#11008](https://github.com/neo4j/neo4j/pull/11008)
- Fix offset bug in periodic commit [\#11027](https://github.com/neo4j/neo4j/pull/11027)
- Close procedure streams on failures [\#11036](https://github.com/neo4j/neo4j/pull/11036)
- Fixes bug with unsupported default value for explicit.remove procedures [\#11113](https://github.com/neo4j/neo4j/pull/11113)
- Fix `Node X not found` exceptions arising when searching an explicit index which contains nodes that have been deleted. [\#11133](https://github.com/neo4j/neo4j/pull/11133)
- Fixed performance regression with user-defined functions that expand paths [\#11162](https://github.com/neo4j/neo4j/pull/11162)

### Packaging

- Fixed error during upgrade from 3.1 on Debian [\#11077](https://github.com/neo4j/neo4j/pull/11077)

### Security

- Fix ssl protocol config for ssl context [\#11090](https://github.com/neo4j/neo4j/pull/11090)

### High Availability

- Elector identification now happens more reliably [\#11017](https://github.com/neo4j/neo4j/pull/11017)

### Causal Clustering

- Fix cluster seeding failing in certain scenarios [\#10956](https://github.com/neo4j/neo4j/pull/10956)
- Disable hazelcast shutdown hook [\#11148](https://github.com/neo4j/neo4j/pull/11148)

### Cypher Shell

- upgrading to latest version of driver [\#111](https://github.com/neo4j/cypher-shell/pull/111)

## 3.3.3


### Kernel

- Data snapshot query execution [\#10650](https://github.com/neo4j/neo4j/pull/10650)

### Cypher

- Fixes bug with missing results when a relationship created in the same transaction was not found by optional match or pattern comprehension [\#10842](https://github.com/neo4j/neo4j/pull/10842)
- Bugfix so that the cost planner can now plan the following: [\#10863](https://github.com/neo4j/neo4j/pull/10863)

    REMOVE CASE WHEN ... THEN a ELSE b END.prop
- Fixes bug with incorrect ordering when aliasing. [\#10867](https://github.com/neo4j/neo4j/pull/10867)

    Queries such as `match (n),(m) return m as m2, n as m order by m` were rewritten incorrectly to sort by the wrong column `m as m2`. Now, the result is correctly ordered by `n as m`.
- Fixes planner bug with join hints on optional matches. [\#10895](https://github.com/neo4j/neo4j/pull/10895)
- Fix bug in bytecode generation for multiple ands and ors [\#10943](https://github.com/neo4j/neo4j/pull/10943)

### Security

- Remove deprecation annotation for legacy ssl settings [\#10762](https://github.com/neo4j/neo4j/pull/10762)

### Tools

- Added a `neo4j-admin memrec` command, which can print recommendations for the Neo4j heap and pagecache memory settings. [\#10821](https://github.com/neo4j/neo4j/pull/10821)

### Misc

- remove initial heapsize settings for neo4j scripts [\#10851](https://github.com/neo4j/neo4j/pull/10851)

## 3.3.2


### Kernel

- Introduce volumetric check-pointing, where the check-point frequency is adjusted to avoid the transaction log retention policy falling too far behind. [\#10550](https://github.com/neo4j/neo4j/pull/10550)
- Lower memory requirement of recovery [\#10629](https://github.com/neo4j/neo4j/pull/10629)
- Fixes a concurrency issue creating constraints [\#10632](https://github.com/neo4j/neo4j/pull/10632)
- Reworked transaction batching during recovery [\#10647](https://github.com/neo4j/neo4j/pull/10647)
- CSV parser do not trim quoted strings [\#10654](https://github.com/neo4j/neo4j/pull/10654)
- More detailed message on MultipleFoundException during findNode operation. [\#10707](https://github.com/neo4j/neo4j/pull/10707)
- Ability to drop a broken uniqueness constraint [\#10777](https://github.com/neo4j/neo4j/pull/10777)
- Cleanup accidental Path exposure as a Resource. [\#10815](https://github.com/neo4j/neo4j/pull/10815)

### Cypher

- Solves problem around queries with many optional matches [\#10526](https://github.com/neo4j/neo4j/pull/10526)
- Configuration parameter for db.index.explicit.forNodes [\#10561](https://github.com/neo4j/neo4j/pull/10561)
- Fixed error when returning properties from deleted node [\#10577](https://github.com/neo4j/neo4j/pull/10577)
- Upgrade scala to 2.11.12 [\#10616](https://github.com/neo4j/neo4j/pull/10616)
- Don't throw error for `n.prop = null` [\#10669](https://github.com/neo4j/neo4j/pull/10669)
- Fixes #10607 by explicitly checking that all parameters present in the query are also provided in the parameter list [\#10675](https://github.com/neo4j/neo4j/pull/10675)
- Do not return Object[] when querying for array property in Cypher. [\#10676](https://github.com/neo4j/neo4j/pull/10676)
- Proper handling of plan descriptions for queries running with older versions of Cypher. [\#10725](https://github.com/neo4j/neo4j/pull/10725)
- Fixes problem where Cypher would sometimes run out of stack space for really large queries. [\#10768](https://github.com/neo4j/neo4j/pull/10768)
- Fix that MERGE did not enforce relationship uniqueness. [\#10771](https://github.com/neo4j/neo4j/pull/10771)
- Handle creating plan descriptions for big plans without `StackOverflow`. [\#10790](https://github.com/neo4j/neo4j/pull/10790)

### Security

- [tls] disable client-initiated renegotiation [\#10525](https://github.com/neo4j/neo4j/pull/10525)

### Causal Clustering

- Monitoring of Raft message processing performance [\#10574](https://github.com/neo4j/neo4j/pull/10574)
- Improved timer service [\#10580](https://github.com/neo4j/neo4j/pull/10580)
- Release the storecopy mutex after the store copy [\#10589](https://github.com/neo4j/neo4j/pull/10589)

## 3.3.1


### Kernel

- Allow usage of system timezone for database logs [\#10217](https://github.com/neo4j/neo4j/pull/10217)
- Make the `dbms.checkpoint.iops.limit` setting dynamic so it can be changed at runtime with the `dbms.setConfigValue(setting, value)` procedure [\#10313](https://github.com/neo4j/neo4j/pull/10313)
- Fix a NullPointerException bug that could disrupt transactions if a transaction event handler was registered in between beforeCommit and afterCommit [\#10330](https://github.com/neo4j/neo4j/pull/10330)
- Fix a bug that prevented page cache metrics from the Causal Cluster replication from being reported [\#10347](https://github.com/neo4j/neo4j/pull/10347)
- Fix bugs in neo4j-shell CALL and trav commands [\#10432](https://github.com/neo4j/neo4j/pull/10432)
- Avoid creating the query.log file if query logging is not actually enabled, make the `dbms.logs.query.rotation.size` and the `dbms.logs.query.rotation.keep_number` settings dynamic, so they can be updated at runtime. [\#10452](https://github.com/neo4j/neo4j/pull/10452)
- Add `--pagecache` parameter to the `neo4j-admin backup` command, with a default value of 8 MiB that now overrides the page cache setting in `neo4j.conf`. [\#10463](https://github.com/neo4j/neo4j/pull/10463)
- Keeps fewer transactions in memory during recovery [\#10471](https://github.com/neo4j/neo4j/pull/10471)
- Fix an integer overflow bug that prevented allocation of 512 GiB or more for the page cache. [\#10473](https://github.com/neo4j/neo4j/pull/10473)

### Cypher

- Properly handle filtering with empty properties map [\#10214](https://github.com/neo4j/neo4j/pull/10214)
- Fixes #9685 so nested function calls in ELSE inside shorthand CASE works correctly [\#10235](https://github.com/neo4j/neo4j/pull/10235)
- Fixes #3870 so that null values in a parameter map is ignored on CREATE. [\#10268](https://github.com/neo4j/neo4j/pull/10268)
- Fixes #10021 so that we can concatenate and reverse lists of mixed types [\#10270](https://github.com/neo4j/neo4j/pull/10270)
- Fixed bug in shortestPath with predicate depending on multiple patterns [\#10274](https://github.com/neo4j/neo4j/pull/10274)
- Fixes #6568 so that the error message for missing a colon in the relationship type becomes more helpful. [\#10304](https://github.com/neo4j/neo4j/pull/10304)
- Fixes bug in pattern matching around pruning var expand [\#10359](https://github.com/neo4j/neo4j/pull/10359)
- Fixes #9492, so that PruningVarExpand after optional match will handle incoming null nodes [\#10366](https://github.com/neo4j/neo4j/pull/10366)
- Fixes #9492, so that PruningVarExpand after optional match will handle incoming null nodes [\#10367](https://github.com/neo4j/neo4j/pull/10367)
- Fixes #10353 so that calling `exists` or `IS NOT null` on a property of a null node evaluates to null rather than throwing an exception [\#10371](https://github.com/neo4j/neo4j/pull/10371)
- Fixes problem around equality and lists with single values [\#10386](https://github.com/neo4j/neo4j/pull/10386)
- Improved error message for invalid regex syntax. [\#10391](https://github.com/neo4j/neo4j/pull/10391)
- Fixes equality for lists in accordance with OpenCypher. [\#10411](https://github.com/neo4j/neo4j/pull/10411)

    
    Before this change, `[1,2,3] = [1,2,null]` returned `false`. Now, this comparison will return `null` which makes equality more consistent in it's behaviour.
- Fixed an error in slotted runtime where a runtime failure happened when a reference node was being compared to a primitive node [\#10429](https://github.com/neo4j/neo4j/pull/10429)
- Fixes #10387, `ArrayIndexOutOfBoundsException` for index scans in the slotted runtime for some queries. [\#10437](https://github.com/neo4j/neo4j/pull/10437)
- Report statistics for changing node key constraints [\#10451](https://github.com/neo4j/neo4j/pull/10451)
- Add renaming of ambiguous variable name in property to semantic table [\#10481](https://github.com/neo4j/neo4j/pull/10481)

    Fixes #10444
- Fixes issue with medium and large databases that might change relatively slowly from never having their Cypher queries replanned. This has been achieved by having the database statistics divergence threshold set by `cypher.statistics_divergence_threshold` shrink over time, by default from 75% to 10% over 7 hours. The decay is modelled using an inverse function that tends toward zero over many days, and so ultimately all queries will get replanned if even small changes occur. [\#10489](https://github.com/neo4j/neo4j/pull/10489)
- Only open an InputStream in LoadCSV when needed [\#10499](https://github.com/neo4j/neo4j/pull/10499)

### Packaging

- Have systemd treat exit code 143 as success [\#10322](https://github.com/neo4j/neo4j/pull/10322)

    
    Since java exits with code 143 when stopped the service should treat
    this as a graceful exit.
- Fixed broken service installation for paths with spaces on Windows [\#10407](https://github.com/neo4j/neo4j/pull/10407)

### Causal Clustering

- Implement a pre-election stage in Raft protocol [\#10369](https://github.com/neo4j/neo4j/pull/10369)

    This should reduce the incidence of unnecessary elections caused by a disruptive follower, for example rejoining the cluster after a network partition.
    This is a breaking change and must be explicitly enabled with `causal_clustering.enable_pre_voting=true`.
- New cache for in-flight Raft entries [\#10378](https://github.com/neo4j/neo4j/pull/10378)
- Add unified causal clustering REST endpoint [\#10416](https://github.com/neo4j/neo4j/pull/10416)
- Upgrade to netty 4.1.17.Final [\#10422](https://github.com/neo4j/neo4j/pull/10422)
- Raft heartbeat messages refresh election timeouts on receive rather than on process. [\#10457](https://github.com/neo4j/neo4j/pull/10457)

    This addresses unnecessary elections caused by the raft message processing being delayed and failing to reset election timeouts in a timely manner.

### Browser

- Remove escaping of characters in tables views [\#661](https://github.com/neo4j/neo4j-browser/pull/661)
- Add visual feedback when adding new favourite, and enter 'edit favourite' mode. [\#663](https://github.com/neo4j/neo4j-browser/pull/663)
- Integrate with desktop API [\#664](https://github.com/neo4j/neo4j-browser/pull/664)
- Show Browser Sync banner when not accepted terms yet [\#669](https://github.com/neo4j/neo4j-browser/pull/669)
- Enable thread to execute cypher on (web worker) [\#670](https://github.com/neo4j/neo4j-browser/pull/670)
- Fix issue where mapping cypher result to vis would break the app [\#677](https://github.com/neo4j/neo4j-browser/pull/677)

### Bolt Server

- Abandoned and timed out transactions are not released by bolt server [\#10406](https://github.com/neo4j/neo4j/pull/10406)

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
- Fix setting initial password over TLS when encryption is required [\#650](https://github.com/neo4j/neo4j-browser/pull/650)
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

- Split global schema lock [\#9484](https://github.com/neo4j/neo4j/pull/9484)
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

- Introduce lock acquisition timeout [\#8062](https://github.com/neo4j/neo4j/pull/8062)
- Add validation of schema and legacy index values: do not allow nulls, values that over exceed lucene max term size, etc. [\#8404](https://github.com/neo4j/neo4j/pull/8404)
- Use label scan store by default if possible for schema index population [\#8405](https://github.com/neo4j/neo4j/pull/8405)
- Update legacy indexes to preserve documents sort fields on update [\#8462](https://github.com/neo4j/neo4j/pull/8462)
- Lower default checkpoint system strain by changing checkpoint interval from 5m to 15m and iops limit from 1000 to 300. [\#8479](https://github.com/neo4j/neo4j/pull/8479)
- Fix a bug that on rare occasions could lead to leaking paged memory. [\#8499](https://github.com/neo4j/neo4j/pull/8499)
- Include CPU active time, lock wait time, and query status in ListQueries [\#8527](https://github.com/neo4j/neo4j/pull/8527)
- Update metrics plugin to resolve all it's external dependency during instantiation. [\#8707](https://github.com/neo4j/neo4j/pull/8707)
- Storage of labels are generally faster and uses less memory due to a new and native label index. This index is set as the default, but can be changed using `dbms.label_index` setting. No migration is required, but the new label index will be automatically built on the next start-up of a db. [\#8711](https://github.com/neo4j/neo4j/pull/8711)
- Fix an issue in batch importer where id duplication detection would miss some 1 in 10.000 ids [\#8731](https://github.com/neo4j/neo4j/pull/8731)
- Remove ability to configure page size. [\#8741](https://github.com/neo4j/neo4j/pull/8741)
- Makes CSV backslash-escaped quotes parsing optional [\#8789](https://github.com/neo4j/neo4j/pull/8789)
- 3.2 active queries improvements [\#8826](https://github.com/neo4j/neo4j/pull/8826)
- Improve legacy index restoreSortFields speed. Fix for GH issue #8840 [\#8887](https://github.com/neo4j/neo4j/pull/8887)
- dbms.listQueries would now report requestScheme as protocol. [\#8934](https://github.com/neo4j/neo4j/pull/8934)
- Publish page cache hits metric via metrics plugin [\#8975](https://github.com/neo4j/neo4j/pull/8975)
- Creating composite indexes or constraints where the same property occurs in more than one position is no longer allowed [\#9032](https://github.com/neo4j/neo4j/pull/9032)
- Composite uniqueness and NODE KEY [\#9046](https://github.com/neo4j/neo4j/pull/9046)

    
    * The existing uniqueness constraint has been generalized to multiple properties
    * A new NODE KEY constraint has been developed combining the features of a composite uniqueness constraint and property existence constraint over one or more properties
- Overwriting property with same value no longer generates write command [\#9056](https://github.com/neo4j/neo4j/pull/9056)
- More scalable index logging [\#9063](https://github.com/neo4j/neo4j/pull/9063)
- Always use latest available commit for lucene index snapshoting [\#9064](https://github.com/neo4j/neo4j/pull/9064)
- Allow skip bad entries logging during import [\#9103](https://github.com/neo4j/neo4j/pull/9103)
- Resolves a deadlock scenario applying constraint [\#9110](https://github.com/neo4j/neo4j/pull/9110)
- Avoid multiple attempt to open same index on log summary in IndexingService [\#9188](https://github.com/neo4j/neo4j/pull/9188)
- Utilizes available off-heap memory and imports relationships for multiple types at a time. Maximum amount of memory is by default to use 90% of free memory on the machine, but can be explicitly overridden using `--max-memory` option in `neo4j-import`. [\#9216](https://github.com/neo4j/neo4j/pull/9216)
- Disable IOLimiter on checkpoint scheduler stop [\#9218](https://github.com/neo4j/neo4j/pull/9218)
- listQueries displays startime in UTC [\#9238](https://github.com/neo4j/neo4j/pull/9238)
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

- Allow Cypher to solve OR predicates with multiple leaf plans [\#8214](https://github.com/neo4j/neo4j/pull/8214)
- Rewrite comparisons between literals into booleans when possible [\#8276](https://github.com/neo4j/neo4j/pull/8276)
- Added the rewriter which removes unnecessary optional matches [\#8319](https://github.com/neo4j/neo4j/pull/8319)

    
    This is the 3.2 version of #8106
- Introduce PruningVarExpand operator [\#8355](https://github.com/neo4j/neo4j/pull/8355)
- Support count in compiled runtime [\#8439](https://github.com/neo4j/neo4j/pull/8439)
- Remove RULE planner [\#8452](https://github.com/neo4j/neo4j/pull/8452)
- Upgrade Cypher compiler dependency to 2.3.8 [\#8487](https://github.com/neo4j/neo4j/pull/8487)
- User-defined aggregation functions [\#8496](https://github.com/neo4j/neo4j/pull/8496)
- Increased use of NodeIndexSeek to wider range of cases. [\#8500](https://github.com/neo4j/neo4j/pull/8500)

    
    * Equality predicates on expressions of map literals and variables of map type
    * Index Nested Loop joins even when incoming horizon contained a query plan
- Teach the cost planner how to use legacy relationship indexes [\#8501](https://github.com/neo4j/neo4j/pull/8501)
- Better error messages for property assignment to invalid collections [\#8513](https://github.com/neo4j/neo4j/pull/8513)
- Attempting to apply `STARTS WITH`, `ENDS WITH`, or `CONTAINS` on a non-string now returns `null` [\#8517](https://github.com/neo4j/neo4j/pull/8517)
- Fix the error message for `toBoolean`, which was erroneously indicating that `Number` would be a correct input type. [\#8519](https://github.com/neo4j/neo4j/pull/8519)
- Make collections reversible. [\#8524](https://github.com/neo4j/neo4j/pull/8524)
- Fix eagerness for labels() function [\#8575](https://github.com/neo4j/neo4j/pull/8575)
- Fixes [#8587](https://github.com/neo4j/neo4j/issues/8587) maintaining empty array type when storing and retrieving from properties [\#8611](https://github.com/neo4j/neo4j/pull/8611)
- Fixed cost planner ensuring concurrency guarantees on MERGE relationship [\#8629](https://github.com/neo4j/neo4j/pull/8629)
- Fixes [#8606](https://github.com/neo4j/neo4j/issues/8606) - resolves a bug when using pattern comprehension and `OPTIONAL MATCH` [\#8646](https://github.com/neo4j/neo4j/pull/8646)
- Fixed bug with relationship direction in create unique with path variable [\#8678](https://github.com/neo4j/neo4j/pull/8678)
- Fixed #6836 regarding incorrect error message for properties of arrays of arrays [\#8682](https://github.com/neo4j/neo4j/pull/8682)
- Fixed shortestPath planning when preceded by unwind [\#8699](https://github.com/neo4j/neo4j/pull/8699)
- Move the compiled runtime to enterprise [\#8706](https://github.com/neo4j/neo4j/pull/8706)
- Cypher will no longer throw an exception when comparing values using the comparability operators `<`, `<=`, `>=`, and `>` [\#8745](https://github.com/neo4j/neo4j/pull/8745)
- Throw exception when calling shortestPath with same start and end node [\#8751](https://github.com/neo4j/neo4j/pull/8751)
- Solves parsing bug for pattern comprehensions [\#8806](https://github.com/neo4j/neo4j/pull/8806)
- Re-enable relationship counts from count store [\#8829](https://github.com/neo4j/neo4j/pull/8829)
- Fix bug with combined aggregation and sorting [\#8844](https://github.com/neo4j/neo4j/pull/8844)
- Using `LIMIT` with zero or a negative argument will never pull any rows. [\#8850](https://github.com/neo4j/neo4j/pull/8850)
- Interpreted runtime will no longer throw an exception when ordering, for any combination of values, and ordering for lists now works as intended. [\#8886](https://github.com/neo4j/neo4j/pull/8886)
- Fix bug where profile was reporting DB hits on the wrong pipe [\#8892](https://github.com/neo4j/neo4j/pull/8892)
- Added a new config setting `dbms.import.csv.legacy_quote_escaping` to select whether to conform to the standard https://tools.ietf.org/html/rfc4180 for interpreting escaped quotation characters in CSV files loaded using `LOAD CSV`. Setting this to `false` will use the standard, interpreting repeated quotes '\"\"' as a single in-lined quote, while `true` will use the legacy convention originally supported in Neo4j 3.0 and 3.1, allowing a backslash to include quotes in-lined in fields. [\#8903](https://github.com/neo4j/neo4j/pull/8903)
- Cypher now reports the correct count for self-relationships (loops) [\#8930](https://github.com/neo4j/neo4j/pull/8930)
- Cypher now supports an updated parameter syntax `$param` and it is no longer possible to start symbolic names (variables, property keys, parameter names) with a currency symbol [\#8931](https://github.com/neo4j/neo4j/pull/8931)
- Update cost for filtering that uses property and label access. [\#8937](https://github.com/neo4j/neo4j/pull/8937)
- The Cypher planner now supports composite index seeks if there are equality predicates for all properties in the index [\#8977](https://github.com/neo4j/neo4j/pull/8977)
- Improved cypher execution speed on variable length queries where only the distinct pairs of start and end node are of interest. One query to benefit would be `MATCH (a)-[*4..5]->(b) RETURN DISTINCT a, b`. [\#9062](https://github.com/neo4j/neo4j/pull/9062)
- Allow more granular configuration of literals extraction [\#9093](https://github.com/neo4j/neo4j/pull/9093)
- It is no longer possible to CREATE or DROP composite uniqueness constraints. To enforce composite uniqueness, we refer to the new NODE KEY constraint. [\#9135](https://github.com/neo4j/neo4j/pull/9135)
- Use getDegree instead of expansion [\#9139](https://github.com/neo4j/neo4j/pull/9139)
- Correct query type for procedures [\#9143](https://github.com/neo4j/neo4j/pull/9143)
- Handle Ands with single value [\#9149](https://github.com/neo4j/neo4j/pull/9149)
- Predicates on shortest path and optional match [\#9156](https://github.com/neo4j/neo4j/pull/9156)
- Deprecated syntax for legacy patterns: [\#9160](https://github.com/neo4j/neo4j/pull/9160)

    
    * Binding a variable in a variable length pattern
    * Binding a variable when using colon for each relationship type in a pattern with multiple types
    * Inlining a property predicate when using colon for each relationship type in a pattern with multiple types
    * Using colon for each relationship type in a variable length pattern with multiple types
- Only use online indexes in planning [\#9173](https://github.com/neo4j/neo4j/pull/9173)
- Fixed an unnecessary error when loading an empty file using LOAD CSV WITH HEADERS [\#9183](https://github.com/neo4j/neo4j/pull/9183)
- Properly materialize maps in compiled runtime [\#9189](https://github.com/neo4j/neo4j/pull/9189)
- Make sure floating point comparisons are consistent across runtime and indexes [\#9192](https://github.com/neo4j/neo4j/pull/9192)
- Fixed error with accessing maps and lists with null, so it now evaluates to null instead [\#9272](https://github.com/neo4j/neo4j/pull/9272)
- Fixed error using pruning var-expand when relationship variable is referenced in predicate [\#9336](https://github.com/neo4j/neo4j/pull/9336)
- Fixed error with `START` clauses in 3.2 caused by the removal of the rule planner. [\#9354](https://github.com/neo4j/neo4j/pull/9354)
- Fixed error using pruning var expander with aggregation over path variable, and disallowed for maxlength=1 patterns. [\#9356](https://github.com/neo4j/neo4j/pull/9356)
- Fixes bug which materializes as a `None.get` stacktrace, typically by Cypher queries involving nested list/map/pattern comprehensions. [\#9389](https://github.com/neo4j/neo4j/pull/9389)
- Support USING INDEX for OR expressions [\#9416](https://github.com/neo4j/neo4j/pull/9416)
- Fixed problems with planning non-equality predicates that are OR'd together and could be solved with index range seeks or scans. [\#9438](https://github.com/neo4j/neo4j/pull/9438)

### Packaging

- Print a helpful message if JAVA_HOME is incorrectly defined [\#8445](https://github.com/neo4j/neo4j/pull/8445)
- Added native systemd service [\#8608](https://github.com/neo4j/neo4j/pull/8608)
- Added RPM package [\#8647](https://github.com/neo4j/neo4j/pull/8647)
- Package installation now creates a neo4j group [\#8805](https://github.com/neo4j/neo4j/pull/8805)
- Fixed log rotation on Windows [\#8871](https://github.com/neo4j/neo4j/pull/8871)
- Fixed location of logs on Windows [\#8884](https://github.com/neo4j/neo4j/pull/8884)
- Fixed directories specified in Debian/RPM config [\#8895](https://github.com/neo4j/neo4j/pull/8895)
- Removed `neo4j-shared.sh`. Functionality is now included in all wrapper scripts directly [\#9083](https://github.com/neo4j/neo4j/pull/9083)
- neo4j package now depends on cypher-shell package instead of bundling it [\#9208](https://github.com/neo4j/neo4j/pull/9208)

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
- Added new permission level for handling creation of tokens [\#8621](https://github.com/neo4j/neo4j/pull/8621)

    
    * Default role given this permission is `Architect` and `Admin`
    * setting `dbms.security.allow_publisher_create_token` to true will give this permission to `Publisher` as well
- Usernames may now contain all ASCII characters between `!` and `~` except `:` and `,` [\#8669](https://github.com/neo4j/neo4j/pull/8669)
- `dbms.security.showCurrentUser` deprecated by `dbms.showCurrentUser` [\#8671](https://github.com/neo4j/neo4j/pull/8671)
- When using more than one auth provider, calling native user management procedures will produce a warning. [\#8697](https://github.com/neo4j/neo4j/pull/8697)
- Restrict access to unsecured components and add a configuration option to allow trusted procedures full access. [\#8753](https://github.com/neo4j/neo4j/pull/8753)
- Extend GraphDatabaseService to allow procedures to start transactions in new threads [\#8770](https://github.com/neo4j/neo4j/pull/8770)
- Add security headers when returning static assets [\#8816](https://github.com/neo4j/neo4j/pull/8816)
- Added support for whitelisting procedures. This allows a user to load only a specific procedures from a package of procedures. The setting is to use is  `dbms.security.procedures.white_list` [\#8822](https://github.com/neo4j/neo4j/pull/8822)
- Added `ProcedureTransaction `, to allow procedures to terminate the transaction with out having access to the `KernelTransaction` API. [\#8831](https://github.com/neo4j/neo4j/pull/8831)
- As a extension of [#8753](https://github.com/neo4j/neo4j/pull/8753) we have now added sandboxing to user defined functions and user defined aggregation functions. [\#8915](https://github.com/neo4j/neo4j/pull/8915)
- Added support for whitelisting user-defined function. This allows a user to load only a specific user-defined function from a package of functions. [\#8920](https://github.com/neo4j/neo4j/pull/8920)
- Revert change in [#8621](https://github.com/neo4j/neo4j/pull/8621). `Publisher` will now be allowed to create new tokens. [\#9058](https://github.com/neo4j/neo4j/pull/9058)
- Added new role `Editor` that is allowed to read and write data but not allowed to create new tokens. [\#9081](https://github.com/neo4j/neo4j/pull/9081)
- List correct roles for dbms procedures [\#9294](https://github.com/neo4j/neo4j/pull/9294)
- Enforced admin execute rights for some procedures: [\#9295](https://github.com/neo4j/neo4j/pull/9295)

    - `dbms.listConfig` requires admin privilege.
    - `dbms.listActiveLocks` can only be used on a query the user owns unless the user is admin.
- User with expired credentials can only call procedure to change password and show current user [\#9302](https://github.com/neo4j/neo4j/pull/9302)

### High Availability

- The master of a two instance cluster will now serve writes on slave failure [\#8986](https://github.com/neo4j/neo4j/pull/8986)
- Cluster formation decision depends on initial_hosts contents [\#9007](https://github.com/neo4j/neo4j/pull/9007)

### Causal Clustering

- Fix bug where network thread worker would stop if inbound channel queue was full [\#8450](https://github.com/neo4j/neo4j/pull/8450)
- Fix for bug where we'd say that an index didn't exist in the range if it was in the last range being stored [\#8466](https://github.com/neo4j/neo4j/pull/8466)
- Seeding a new member of an idle cluster using a backup from that idle cluster could fail. [\#8570](https://github.com/neo4j/neo4j/pull/8570)
- Block Device support in Causal Clustering [\#8657](https://github.com/neo4j/neo4j/pull/8657)
- Move cluster state to data directory, was previously under graph.db. [\#8695](https://github.com/neo4j/neo4j/pull/8695)
- Check-points can no longer run while store-copy is running, and vice versa. This to prevent a class of failures e.g. check-point pruning logs beyond starting point of store-copy and to better support native label indexing. [\#8698](https://github.com/neo4j/neo4j/pull/8698)
- Fixes problem where running out of disk space when appending to the Raft log would cause recovery to fail. [\#8726](https://github.com/neo4j/neo4j/pull/8726)
- introduce filters and tags for server policy load balancing [\#8817](https://github.com/neo4j/neo4j/pull/8817)
- Fix issue recovering skips in raft log. [\#8866](https://github.com/neo4j/neo4j/pull/8866)
- Core members can refuse to become leaders [\#8889](https://github.com/neo4j/neo4j/pull/8889)
- Adds /db/server/core/read-only so load balancers can send reads to follower/candidate instances [\#8900](https://github.com/neo4j/neo4j/pull/8900)
- Support tagging of servers and display it using the cluster overview procedure. [\#8908](https://github.com/neo4j/neo4j/pull/8908)
- Decrease default topology refresh timeout from 1 minute to 5 seconds. [\#8909](https://github.com/neo4j/neo4j/pull/8909)
- Update to hazelcast 3.7.5 [\#8910](https://github.com/neo4j/neo4j/pull/8910)
- update to latest netty on 4.1 [\#8925](https://github.com/neo4j/neo4j/pull/8925)
- Switch on/off Multi Data Center with a single config line [\#9011](https://github.com/neo4j/neo4j/pull/9011)
- Added Data Center-Local Catchup Strategy for Multi-DC Deployments. [\#9012](https://github.com/neo4j/neo4j/pull/9012)
- Improve robustness of hazelcast usage. [\#9014](https://github.com/neo4j/neo4j/pull/9014)
- User-defined Upstream Selection Strategy for Multi-DC Configuration without code. [\#9018](https://github.com/neo4j/neo4j/pull/9018)
- Only log changes in read replica topology rather than the whole thing [\#9024](https://github.com/neo4j/neo4j/pull/9024)
- Reduce spurious re-elections by improved timer handling. [\#9049](https://github.com/neo4j/neo4j/pull/9049)
- Improve transaction streaming [\#9070](https://github.com/neo4j/neo4j/pull/9070)
- Fix deadlock in catchup pool. [\#9074](https://github.com/neo4j/neo4j/pull/9074)
- Fix OOM during startup. [\#9259](https://github.com/neo4j/neo4j/pull/9259)
- Makes Hazelcast timeouts depend on leader_election_timeout [\#9396](https://github.com/neo4j/neo4j/pull/9396)
- It is now possible to cleanly shutdown CC instances before they join the cluster [\#9423](https://github.com/neo4j/neo4j/pull/9423)

### Tools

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
- Fixed handling of paths with spaces in them on Windows [\#8514](https://github.com/neo4j/neo4j/pull/8514)
- Implement new `neo4j-admin backup` surface [\#8539](https://github.com/neo4j/neo4j/pull/8539)

    
    * consistency-check, if specified, is run for *both* full and
      incremental backup
    * Exit with clear error messages on failures with exit code 1
    * If incremental backup fails, the old backup is *moved*, and then it
      falls back to full backup
    * fallback behavior can be disabled if desired, in which case failures
      are reported directly and old backup is *not* moved
- neo4j-admin check-consistency: Added ability to run against a backup [\#8635](https://github.com/neo4j/neo4j/pull/8635)
- Make sure that --help always prints help text for neo4j-admin commands [\#8636](https://github.com/neo4j/neo4j/pull/8636)
- Added information about environment variables to neo4j-admin help [\#8642](https://github.com/neo4j/neo4j/pull/8642)
- Ensured queries executed through `neo4j shell` are logged [\#8735](https://github.com/neo4j/neo4j/pull/8735)
- Fixed `neo4j-admin set-initial-password` to exit with error when password already set [\#8824](https://github.com/neo4j/neo4j/pull/8824)
- Fixed `neo4j-admin set-default-admin` to exit with error if user doesn't exist [\#8827](https://github.com/neo4j/neo4j/pull/8827)
- `neo4j start` once again prints correct address on startup [\#8916](https://github.com/neo4j/neo4j/pull/8916)
- Fixed shutdown of `neo4j-shell` to unbind its port [\#8949](https://github.com/neo4j/neo4j/pull/8949)
- Added additional memory and consistency parameters to neo4j-admin [\#8956](https://github.com/neo4j/neo4j/pull/8956)

    
    * `neo4j-admin` commands can now be given additional heap by specifying the `HEAP_SIZE` variable. This is mentioned in the output of `neo4j-admin help` as well.
    * `tools.consistency_checker.*` settings have been deprecated, replaced by commandline arguments in `neo4j-admin check-consistency`
    * added commandline arguments to `neo4j-admin check-consistency` and `neo4j-admin backup` to control which consistency checks are performed
- Added ability to ignore bad data in `neo4j-admin import` [\#8968](https://github.com/neo4j/neo4j/pull/8968)
- `neo4j-admin backup` now reports different error codes: [\#9023](https://github.com/neo4j/neo4j/pull/9023)

    - code `1`: backup failed to run
    - code `2`: backup succeeded but consistency check failed to run
    - code `3`: backup succeeded but consistency check found inconsistencies
- exit with error when unrecognized arguments are given to `neo4j-admin` [\#9038](https://github.com/neo4j/neo4j/pull/9038)
- Added `--version` argument to `neo4j-admin` and `neo4j` commands [\#9102](https://github.com/neo4j/neo4j/pull/9102)
- `neo4j-import`: Ability to configure import input data buffer size using `--read-buffer-size` [\#9107](https://github.com/neo4j/neo4j/pull/9107)
- Renamed `neo4j-admin version` to `neo4j-admin store-info` [\#9126](https://github.com/neo4j/neo4j/pull/9126)
- Added additional arguments to `neo4j-admin import` to match capabilities in `neo4j-import` [\#9360](https://github.com/neo4j/neo4j/pull/9360)

### Procedures

- Added procedure to list currently active config [\#8593](https://github.com/neo4j/neo4j/pull/8593)
- Change listConfig procedure to use `contains` and not `startsWith` [\#8668](https://github.com/neo4j/neo4j/pull/8668)
- neo4j-admin: added missing version command [\#8723](https://github.com/neo4j/neo4j/pull/8723)

### Config

- Improved parsing of configuration [\#8457](https://github.com/neo4j/neo4j/pull/8457)

    
    - added a significant amount of config validation to the startup process of neo4j. Any errors will prevent neo4j from starting but they will also have very helpful error messages attached to them.
    - added a new config option `dbms.config.strict_validation` which enables even stricter validation (false by default, will be true by default in 4.0).
    - added new methods to embedded graph database builder APIs which take a Config object instead of a StringMap.
    - deprecated several database builder API methods in favor of the new Config methods.
- Log warnings about deprecated config settings [\#8924](https://github.com/neo4j/neo4j/pull/8924)
- changed default transaction log retention to 1 day in community edition [\#9252](https://github.com/neo4j/neo4j/pull/9252)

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

- Make bookmark await timeout configurable [\#8556](https://github.com/neo4j/neo4j/pull/8556)
- Close network channel on Bolt handshake failure [\#8564](https://github.com/neo4j/neo4j/pull/8564)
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

- Improved hostname resolution for Graphite connections [\#8787](https://github.com/neo4j/neo4j/pull/8787)
- Fixes an issue where adding multiple key/value pairs for a node or relationship for a legacy index in separate transactions would duplicate some internal keys by mistake so that the lucene documents wouldn't be seen as empty when it really was empty later on. This would make such documents, which should have been removed, lingering in the index. [\#8862](https://github.com/neo4j/neo4j/pull/8862)
- Fixes an issue where removing one key from a node or relationship which had multiple keys auto-indexed would remove all other keys for that entity from the auto-index too by mistake. [\#8863](https://github.com/neo4j/neo4j/pull/8863)
- `neo4j-admin` help now has better formatting [\#8904](https://github.com/neo4j/neo4j/pull/8904)
- removed extra space from log messages [\#8958](https://github.com/neo4j/neo4j/pull/8958)
- Show allocated memory and page hits/faults in `dbms.listQueries` [\#9037](https://github.com/neo4j/neo4j/pull/9037)
- Neo4j now exits with code 0 for SIGINT and SIGTERM [\#9108](https://github.com/neo4j/neo4j/pull/9108)

    
    - systemd will no longer report neo4j as `failed` after you do `systemctl stop neo4j`.
    - Hitting Ctrl-C when running `neo4j console` will no longer exit with error if shutdown was performed gracefully.
- 3.3 import feature parity [\#9372](https://github.com/neo4j/neo4j/pull/9372)
- print environment variables usage as part of help [\#9420](https://github.com/neo4j/neo4j/pull/9420)
