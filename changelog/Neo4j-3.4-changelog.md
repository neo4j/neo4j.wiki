
## 3.4.1


### Kernel

- Increase swapper id limit, allowing more files (like indexes) to be opened by the page cache, and fix a MemoryManager bug around alignment handling. [\#11674](https://github.com/neo4j/neo4j/pull/11674)
- When writing WHERE n.str CONTAINS 'x' [\#11769](https://github.com/neo4j/neo4j/pull/11769)

              or WHERE n.str ENDS WITH 'x'
    Cypher will issue a warning, if n.str is backed by a native String index
    which is suboptimal for these index scans.
- Add db-setting: `dbms.import.csv.buffer_size` allowing for increasing the internal buffer in order to handle csv-files with huge fields. [\#11801](https://github.com/neo4j/neo4j/pull/11801)
- Update CSV file rotation threshold in metrics to be 10m instead of 100m by default [\#11839](https://github.com/neo4j/neo4j/pull/11839)
- Disable tracking of CPU time and memory allocation by default [\#11841](https://github.com/neo4j/neo4j/pull/11841)
- Built in procedures: db.createIndex and db.createUniquePropertyConstraint allow user to specify schema index provider upon creating index or constraint backed by index.

Enterprise-only: Built in procedure db.createNodeKey allow user to specify schema index provider for index backing nodeKey constraint.
- Restore ability to handle directories on database restore

### Cypher

- Fix bug in un-directed ProjectEndPoints when both end points are in scope [\#11689](https://github.com/neo4j/neo4j/pull/11689)
- Fixes bug that caused the Unknown value type: STRUCT error with queries that use PERIODIC COMMIT over bolt and return whole nodes or relationships [\#11732](https://github.com/neo4j/neo4j/pull/11732)
- Add missing accessors to duration [\#11748](https://github.com/neo4j/neo4j/pull/11748)
- Return null when trying to access a non-existing property from [\#11795](https://github.com/neo4j/neo4j/pull/11795)

    a string instead of throwing error.
- fixes #11663, Using percentileDisc with empty data should return null [\#11796](https://github.com/neo4j/neo4j/pull/11796)
- Fixes problems where variables were displayed as `ReferenceFromSlot` in plan descriptions. [\#11809](https://github.com/neo4j/neo4j/pull/11809)
- VarExpand: Detect dependencies on path in inner predicates [\#11817](https://github.com/neo4j/neo4j/pull/11817)
- Fix locking seeks with NO_VALUE [\#11851](https://github.com/neo4j/neo4j/pull/11851)
- Fix problems with semantic analysis [\#11887](https://github.com/neo4j/neo4j/pull/11887)
- Fix error where the wrong result were returned for some allShortestPath-queries. [\#11905](https://github.com/neo4j/neo4j/pull/11905)


In some situations, arithmetic expressions were type wrongly,
leading to queries failing early in the execution phase
- Fix bug where an inequality `a <> b` would give different results depending on whether it was entered as `a <> b` or `b <> a`.[\#11873](https://github.com/neo4j/neo4j/pull/11873)

### High Availability

- Failure to switch to master is no longer terminal [\#11705](https://github.com/neo4j/neo4j/pull/11705)

### Causal Clustering

- Abort replication on missing leader or leader switch [\#11743](https://github.com/neo4j/neo4j/pull/11743)
- Cache local topology information and various minor cleanup [\#11781](https://github.com/neo4j/neo4j/pull/11781)

### Browser

- Add auto refresh to sysinfo frame [\#757](https://github.com/neo4j/neo4j-browser/pull/757)
- Fix [object Object] output when returning paths with new types [\#762](https://github.com/neo4j/neo4j-browser/pull/762)
- Fix missing inspector items when spread over more than one line [\#764](https://github.com/neo4j/neo4j-browser/pull/764)
- Word break long values in db info drawer [\#766](https://github.com/neo4j/neo4j-browser/pull/766)
- Don’t add type hinting quotes on strings in CSV export [\#767](https://github.com/neo4j/neo4j-browser/pull/767)
- In guides allow one dynamic field to update multiple elements [\#771](https://github.com/neo4j/neo4j-browser/pull/771)
- Fix :style / GraSS regressions [\#772](https://github.com/neo4j/neo4j-browser/pull/772)

### Misc

- Configurable CORS header [\#11580](https://github.com/neo4j/neo4j/pull/11580)
- Couple security-related improvements for server [\#11616](https://github.com/neo4j/neo4j/pull/11616)

## 3.4.0-rc02


### Kernel

- Adds the configuration option `db.temporal.timezone` to configure a default time zone affecting the creation of all temporal  values. [\#11721](https://github.com/neo4j/neo4j/pull/11721)

### Cypher

- Make CompatibilityCache concurrency-safe [\#11660](https://github.com/neo4j/neo4j/pull/11660)

### Browser

- Upgrade neo4j-driver to 1.6.0 [\#747](https://github.com/neo4j/neo4j-browser/pull/747)
- Render new types correctly in visualization [\#748](https://github.com/neo4j/neo4j-browser/pull/748)
- Show more information on operators in plan output [\#749](https://github.com/neo4j/neo4j-browser/pull/749)
- Fix docs links in sidebar to point to the connected version [\#752](https://github.com/neo4j/neo4j-browser/pull/752)
- Upgrade neo4j-driver to 1.6.1 [\#754](https://github.com/neo4j/neo4j-browser/pull/754)

### Cypher Shell

- update to 1.6 driver [\#120](https://github.com/neo4j/cypher-shell/pull/120)
- upgrading to driver 1.6.1 [\#121](https://github.com/neo4j/cypher-shell/pull/121)

## 3.4.0-rc01


### Cypher

- Fix issue with cost planning index seeks [\#11555](https://github.com/neo4j/neo4j/pull/11555)
- Fix bug in query cache key. [\#11584](https://github.com/neo4j/neo4j/pull/11584)

### Browser

- Add page cache hit ratio to :sysinfo frame [\#713](https://github.com/neo4j/neo4j-browser/pull/713)
- Make every type of Bolt transactions use web workers [\#724](https://github.com/neo4j/neo4j-browser/pull/724)
- Display driver result summary in code view [\#729](https://github.com/neo4j/neo4j-browser/pull/729)
- Support new Neo4j types (Neo4j 3.4) [\#735](https://github.com/neo4j/neo4j-browser/pull/735)
- Fix Cypher warning position in Warnings View [\#736](https://github.com/neo4j/neo4j-browser/pull/736)
- Display more store sizes if they exist (Neo4j > 3.2) [\#737](https://github.com/neo4j/neo4j-browser/pull/737)
- Add new param syntax to evaluate against the server [\#740](https://github.com/neo4j/neo4j-browser/pull/740)

### Cypher Shell

- adding support for spatial and temporal datatype [\#119](https://github.com/neo4j/cypher-shell/pull/119)

### Misc

- Add update service command to PowerShell scripts [\#11613](https://github.com/neo4j/neo4j/pull/11613)

## 3.4.0-beta02


### Kernel

- Fixes a CSV trim issue with fields containing only whitespace [\#11383](https://github.com/neo4j/neo4j/pull/11383)
- Fixed visibility of LDAP system password in debug.log through new `@Secret` annotation. [\#11401](https://github.com/neo4j/neo4j/pull/11401)

    
    Marking config settings as `@Secret` will cause them to be printed as `##########` in debug.log as well as the output of `CALL dbms.listConfig`.

### Cypher

- Support byte[] as valid input and output types for procedures, user defined functions and aggregation functions [\#11182](https://github.com/neo4j/neo4j/pull/11182)

### Causal Clustering

- Separate backup SSL policy [\#11232](https://github.com/neo4j/neo4j/pull/11232)
- Upgrade netty to 4.1.23.Final [\#11464](https://github.com/neo4j/neo4j/pull/11464)

### Cypher Shell

- Assigning cypher expressions to parameters [\#116](https://github.com/neo4j/cypher-shell/pull/116)
- update params display to show new params setting [\#117](https://github.com/neo4j/cypher-shell/pull/117)
- Upgrade to 1.6.0-beta01 [\#118](https://github.com/neo4j/cypher-shell/pull/118)

## 3.4.0-beta01


### Kernel

- Extended Core API with more variants of findNodes: String prefix, suffix and contains queries on single property indexes, and exact seeks in composite indexes. [\#11239](https://github.com/neo4j/neo4j/pull/11239)
- Strings are indexed with native implementation instead of in Lucene. [\#11311](https://github.com/neo4j/neo4j/pull/11311)

### Cypher

- Under some circumstances Cypher queries using `extract()` would hang indefinitely when accessed over bolt, if the result of extract was returned. This issue has been fixed. [\#11347](https://github.com/neo4j/neo4j/pull/11347)
- Fix problem with UNWIND of nodes in compiled runtime [\#11352](https://github.com/neo4j/neo4j/pull/11352)

### Security

- Replication benchmark security [\#11276](https://github.com/neo4j/neo4j/pull/11276)

### Causal Clustering

- Configurable store copy upstream strategy [\#11264](https://github.com/neo4j/neo4j/pull/11264)

### Browser

- Sync styling with Browser sync [\#678](https://github.com/neo4j/neo4j-browser/pull/678)
- Disable editor highlighting with config option [\#703](https://github.com/neo4j/neo4j-browser/pull/703)
- Add more detailed error messages for known Browser/OS issues [\#706](https://github.com/neo4j/neo4j-browser/pull/706)
- Fix issue of some queries getting stuck because of the shape of the result [\#708](https://github.com/neo4j/neo4j-browser/pull/708)
- Use latest released neo4j-driver [\#711](https://github.com/neo4j/neo4j-browser/pull/711)
- Update :sysinfo to display 'Store sizes' jmx values [\#715](https://github.com/neo4j/neo4j-browser/pull/715)
- Fix for clearing local data when not signed in to browser sync [\#719](https://github.com/neo4j/neo4j-browser/pull/719)
- Fix memory leak in background job [\#723](https://github.com/neo4j/neo4j-browser/pull/723)

### Cypher Shell

- upgrading to latest version of driver [\#111](https://github.com/neo4j/cypher-shell/pull/111)
- making version numbers consistent with neo4j packages [\#112](https://github.com/neo4j/cypher-shell/pull/112)

## 3.4.0-alpha10


### Kernel

- Resumable store copy [\#10830](https://github.com/neo4j/neo4j/pull/10830)
- Support uniqueness constraints for spatial points [\#11279](https://github.com/neo4j/neo4j/pull/11279)

### Cypher

- Fixed performance regression with user-defined functions that expand paths [\#11162](https://github.com/neo4j/neo4j/pull/11162)
- Temporal functions from Cypher. One example query for each function category follows below: [\#11174](https://github.com/neo4j/neo4j/pull/11174)

    
    **1. Create**
    
    ```
    WITH localdatetime({year:1984, week:41, dayOfWeek:4, hour:12, minute:31, second:14}) as d
    RETURN d
    ```
    
    will return `localdatetime("1984-10-11T12:31:14")`
    
    ```
    WITH duration({days: 2.5, hours:5, minutes: -12, seconds: 70.5, nanoseconds: 3}) as d
    RETURN d
    ```
    
    will return `P2DT17H-11M10.500000003S`
    
    **2. Select**
    
    ```
    WITH date("1984-06-24") as d
    RETURN localdatetime({date:d, day:21, hour:12, minute:34})
    ```
    
    will return `localdatetime("1984-06-21T12:34")`
    
    **3. toString**
    
    ```
    WITH localtime({hour:12, minute:31, second:14, nanosecond:645000000})
    RETURN toString(d), date(toString(d)) == d
    ```
    
    will return `"12:34:14.645", true`
    
    **4. Comparison**
    
    ```
    WITH localtime({hour:12, minute: 31}) as x, localtime({hour:13}) as y
    RETURN x > y, x < y, x >= y, x <= y, x = y  
    ```
    
    will return `false, true, false, true, false`
    
    **5. Arithmetics**
    
    ```
    WITH date("2017-04-13") as date, duration({weeks:2, days:3}) as dur
    RETURN date - dur, date + dur
    ```
    
    will return `date("2017-03-27"), date("2017-04-30")`
    
    **6. Truncation**
    
    ```
    WITH date({year: 1984, month: 10, day:3}) as d
    RETURN datetime.truncate('decade', d, {day:2, timezone:'Europe/Stockholm'})
    ```
    
    will return `datetime("1980-01-02T00:00+01:00[Europe/Stockholm]")`
    
    **7. Accessors**
    
    ```
    WITH date({year: 1984, month: 10, day:11) as d
    RETURN d.year, d.month, d.day, d.weekYear, d.week, d.weekDay, d.ordinalDay, 
    d.quarter, d.dayOfQuarter
    ```
    
    will return `1984, 10, 11, 1984, 41, 4, 285, 4, 42`
    
    **8. Duration between**
    
    ```
    RETURN duration.between(datetime("2014-07-21T21:40:36.143+0200"), date("2015-06-24"))
    ```
    
    will return `P11M3DT-21H-40M-36.143S`
- Accessors for Points are now available: p.crs, p.x, p.y, p.z (for 3D points). For WGS84 points the aliases p.longitude, p.lattitude and p.height for p.x, p.y and p.z are also valid. [\#11175](https://github.com/neo4j/neo4j/pull/11175)
- Fix bug with identical join hints on different optional matches [\#11240](https://github.com/neo4j/neo4j/pull/11240)

### High Availability

- Elector identification now happens more reliably [\#11017](https://github.com/neo4j/neo4j/pull/11017)

### Causal Clustering

- 3.4 modifier protocols [\#10986](https://github.com/neo4j/neo4j/pull/10986)
- 3.4 Multiclustering server-side [\#11156](https://github.com/neo4j/neo4j/pull/11156)
- Legacy policy create under synchronized [\#11268](https://github.com/neo4j/neo4j/pull/11268)

## 3.4.0-alpha09


### Kernel

- Active page cache warmup [\#10957](https://github.com/neo4j/neo4j/pull/10957)
- Fixes as issue with applying index updates to unique indexes [\#11009](https://github.com/neo4j/neo4j/pull/11009)
- Implement new VM pause monitor [\#11010](https://github.com/neo4j/neo4j/pull/11010)
- Traversal endpoint script execution is now disabled by default, by introducing the `unsupported.dbms.security.script_enabled` setting, and making it `false` by default. [\#11078](https://github.com/neo4j/neo4j/pull/11078)
- 3.1 Resolved inc backup debug.logs wrong location [\#11104](https://github.com/neo4j/neo4j/pull/11104)
- 3.2 Resolved inc backup debug.logs wrong location [\#11106](https://github.com/neo4j/neo4j/pull/11106)
- 3.3 Resolved inc backup debug.logs wrong location [\#11107](https://github.com/neo4j/neo4j/pull/11107)
- 3.4 Resolved inc backup debug.logs wrong location [\#11108](https://github.com/neo4j/neo4j/pull/11108)

### Cypher

- Index-backed support for spatial point distance searches from Cypher. [\#11021](https://github.com/neo4j/neo4j/pull/11021)

    
    For example, the following query will return all points within 10km of the point `here`:
    
        WITH point({latitude: 56.5, longitude: 12.5}) as here
        MATCH (c:CoffeeShop) WHERE distance(c.location, here) < 10000
        RETURN c.name as CoffeeShop, c.address as Address, distance(c.location, here) as distance
        ORDER BY distance
- Close procedure streams on failures [\#11036](https://github.com/neo4j/neo4j/pull/11036)
- Added support for 3D cartesian and 3D WGS84 (GPS) points [\#11037](https://github.com/neo4j/neo4j/pull/11037)
- Solves nested pattern comprehension bug in slotted runtime [\#11061](https://github.com/neo4j/neo4j/pull/11061)
- Fixes bug with unsupported default value for explicit.remove procedures [\#11113](https://github.com/neo4j/neo4j/pull/11113)
- Fix `Node X not found` exceptions arising when searching an explicit index which contains nodes that have been deleted. [\#11133](https://github.com/neo4j/neo4j/pull/11133)

### Packaging

- Fixed error during upgrade from 3.1 on Debian [\#11077](https://github.com/neo4j/neo4j/pull/11077)

### Security

- Fix ssl protocol config for ssl context [\#11090](https://github.com/neo4j/neo4j/pull/11090)

### Causal Clustering

- Netty 4.1.21.Final [\#11014](https://github.com/neo4j/neo4j/pull/11014)
- Disable hazelcast shutdown hook [\#11148](https://github.com/neo4j/neo4j/pull/11148)

## 3.4.0-alpha08


### Kernel

- Index-backed support for spatial point equality and range searches from Cypher. [\#10702](https://github.com/neo4j/neo4j/pull/10702)

    
    For example, the following query will return all points in the specified range:
    
        WITH point({latitude: 56.5, longitude: 12.5}) as bottomLeft, point({latitude: 57.5, longitude: 13.5}) as topRight
        MATCH (c:City) WHERE c.location > bottomLeft AND c.location < topRight
    
    This also includes support for storing points and arrays of points as node properties.
- Any temporal value can be stored in a property. This includes Date, Time, DateTime, LocalTime, LocalDateTime, and Duration. [\#10992](https://github.com/neo4j/neo4j/pull/10992)

### Cypher

- Fix bug in bytecode generation for multiple ands and ors [\#10943](https://github.com/neo4j/neo4j/pull/10943)
- dbms.procedures() which lists all built-in procedures now also list their mode [\#10973](https://github.com/neo4j/neo4j/pull/10973)
- Fix bug where shortestPath unnecessarily required named nodes [\#10995](https://github.com/neo4j/neo4j/pull/10995)
- Fixes incorrect planning of pattern comprehension inside unwind [\#11008](https://github.com/neo4j/neo4j/pull/11008)
- Fix offset bug in periodic commit [\#11027](https://github.com/neo4j/neo4j/pull/11027)

### Causal Clustering

- Handshaking protocol [\#10874](https://github.com/neo4j/neo4j/pull/10874)
- Raft pre elections should be compatible with refuse_to_be_leader [\#10931](https://github.com/neo4j/neo4j/pull/10931)
- Fix cluster seeding failing in certain scenarios [\#10956](https://github.com/neo4j/neo4j/pull/10956)

### Bolt Server

- Upgrade to jetty 9.4 [\#10927](https://github.com/neo4j/neo4j/pull/10927)
- Enforce TLSv1.2 for HTTPS and Bolt server [\#10984](https://github.com/neo4j/neo4j/pull/10984)

## 3.4.0-alpha07


### Kernel

- Data snapshot query execution [\#10650](https://github.com/neo4j/neo4j/pull/10650)
- Much reduced memory usage of collision values in importer [\#10723](https://github.com/neo4j/neo4j/pull/10723)
- Rename setting dbms.logs.timezone to dbms.db.timezone [\#10782](https://github.com/neo4j/neo4j/pull/10782)
- Make `dbms.tx_log.rotation.*` settings dynamic [\#10819](https://github.com/neo4j/neo4j/pull/10819)
- Add "Page cache usage" metric [\#10861](https://github.com/neo4j/neo4j/pull/10861)

### Cypher

- Fixes bug with missing results when a relationship created in the same transaction was not found by optional match or pattern comprehension [\#10842](https://github.com/neo4j/neo4j/pull/10842)
- Bugfix so that the cost planner can now plan the following: [\#10863](https://github.com/neo4j/neo4j/pull/10863)

    REMOVE CASE WHEN ... THEN a ELSE b END.prop
- Fixes bug with incorrect ordering when aliasing. [\#10867](https://github.com/neo4j/neo4j/pull/10867)

    Queries such as `match (n),(m) return m as m2, n as m order by m` were rewritten incorrectly to sort by the wrong column `m as m2`. Now, the result is correctly ordered by `n as m`.
- Fixes planner bug with join hints on optional matches. [\#10895](https://github.com/neo4j/neo4j/pull/10895)

### Security

- Remove deprecation annotation for legacy ssl settings [\#10762](https://github.com/neo4j/neo4j/pull/10762)

### Causal Clustering

- Separate initial cluster size from runtime raft member set [\#10716](https://github.com/neo4j/neo4j/pull/10716)

### Tools

- Added a `neo4j-admin memrec` command, which can print recommendations for the Neo4j heap and pagecache memory settings. [\#10821](https://github.com/neo4j/neo4j/pull/10821)

### Misc

- remove initial heapsize settings for neo4j scripts [\#10851](https://github.com/neo4j/neo4j/pull/10851)

## 3.4.0-alpha06


### Kernel

- Add `--pagecache` parameter to the `neo4j-admin backup` command, with a default value of 8 MiB that now overrides the page cache setting in `neo4j.conf`. [\#10498](https://github.com/neo4j/neo4j/pull/10498)
- CSV parser do not trim quoted strings [\#10654](https://github.com/neo4j/neo4j/pull/10654)
- Bump lucene to latest 5.5.5 version [\#10730](https://github.com/neo4j/neo4j/pull/10730)
- `dbms.track_query_allocation` and `dbms.track_query_cpu_time` are now dynamic settings [\#10743](https://github.com/neo4j/neo4j/pull/10743)
- Upgrade metrics version from 3.1.2 to 4.0.2 [\#10744](https://github.com/neo4j/neo4j/pull/10744)
- Ability to drop a broken uniqueness constraint [\#10777](https://github.com/neo4j/neo4j/pull/10777)
- Remove not used TransactionTerminated state in favor of `Status.Transaction.Terminated` [\#10793](https://github.com/neo4j/neo4j/pull/10793)
- Cleanup accidental Path exposure as a Resource. [\#10815](https://github.com/neo4j/neo4j/pull/10815)

### Cypher

- Don't throw error for `n.prop = null` [\#10669](https://github.com/neo4j/neo4j/pull/10669)
- Fixes #10607 by explicitly checking that all parameters present in the query are also provided in the parameter list [\#10675](https://github.com/neo4j/neo4j/pull/10675)
- Proper handling of plan descriptions for queries running with older versions of Cypher. [\#10725](https://github.com/neo4j/neo4j/pull/10725)
- Fixes problem where Cypher would sometimes run out of stack space for really large queries. [\#10768](https://github.com/neo4j/neo4j/pull/10768)
- Fix that MERGE did not enforce relationship uniqueness. [\#10771](https://github.com/neo4j/neo4j/pull/10771)
- Handle creating plan descriptions for big plans without `StackOverflow`. [\#10790](https://github.com/neo4j/neo4j/pull/10790)

### Security

- 3.4 dependency check [\#10187](https://github.com/neo4j/neo4j/pull/10187)

### Bolt Server

- Upgrade bouncycastle from 1.53 to 1.59 [\#10742](https://github.com/neo4j/neo4j/pull/10742)

## 3.4.0-alpha05


### Kernel

- Fixes a concurrency issue creating constraints [\#10632](https://github.com/neo4j/neo4j/pull/10632)
- More detailed message on MultipleFoundException during findNode operation. [\#10707](https://github.com/neo4j/neo4j/pull/10707)

### Cypher

- Do not return Object[] when querying for array property in Cypher. [\#10676](https://github.com/neo4j/neo4j/pull/10676)

## 3.4.0-alpha04


### Kernel

- Better progress monitor in importer [\#10549](https://github.com/neo4j/neo4j/pull/10549)
- Introduce volumetric check-pointing, where the check-point frequency is adjusted to avoid the transaction log retention policy falling too far behind. [\#10550](https://github.com/neo4j/neo4j/pull/10550)
- Prometheus endpoint for metrics [\#10613](https://github.com/neo4j/neo4j/pull/10613)
- Lower memory requirement of recovery [\#10629](https://github.com/neo4j/neo4j/pull/10629)
- Reworked transaction batching during recovery [\#10647](https://github.com/neo4j/neo4j/pull/10647)
- Removes accidental limitation of number of reltypes to 64K for high_limit format [\#10674](https://github.com/neo4j/neo4j/pull/10674)

### Cypher

- Solves problem around queries with many optional matches [\#10526](https://github.com/neo4j/neo4j/pull/10526)
- Upgrade scala to 2.11.12 [\#10616](https://github.com/neo4j/neo4j/pull/10616)

### Causal Clustering

- Monitoring of Raft message processing performance [\#10574](https://github.com/neo4j/neo4j/pull/10574)
- Improved timer service [\#10580](https://github.com/neo4j/neo4j/pull/10580)
- Release the storecopy mutex after the store copy [\#10589](https://github.com/neo4j/neo4j/pull/10589)

## 3.4.0-alpha03


### Kernel

- Ability to provide import arguments as -f argument [\#10269](https://github.com/neo4j/neo4j/pull/10269)

### Cypher

- Sensible error message/notification when running slotted/compiled with START/CREATE UNIQUE [\#10546](https://github.com/neo4j/neo4j/pull/10546)
- Configuration parameter for db.index.explicit.forNodes [\#10561](https://github.com/neo4j/neo4j/pull/10561)
- Fixed error when returning properties from deleted node [\#10577](https://github.com/neo4j/neo4j/pull/10577)

### Security

- [tls] disable client-initiated renegotiation [\#10525](https://github.com/neo4j/neo4j/pull/10525)
- [tls] make version 1.2 the only default [\#10536](https://github.com/neo4j/neo4j/pull/10536)

### Causal Clustering

- Implement a pre-election stage in Raft protocol [\#10369](https://github.com/neo4j/neo4j/pull/10369)

    This should reduce the incidence of unnecessary elections caused by a disruptive follower, for example rejoining the cluster after a network partition.
    This is a breaking change and must be explicitly enabled with `causal_clustering.enable_pre_voting=true`.
- Fix seeding from backups [\#10445](https://github.com/neo4j/neo4j/pull/10445)
- Raft heartbeat messages refresh election timeouts on receive rather than on process. [\#10457](https://github.com/neo4j/neo4j/pull/10457)

    This addresses unnecessary elections caused by the raft message processing being delayed and failing to reset election timeouts in a timely manner.

### Browser

- Fix issue where mapping cypher result to vis would break the app [\#677](https://github.com/neo4j/neo4j-browser/pull/677)

### Bolt Server

- Introduce network level write throttling for better use of memory in bolt server. [\#10433](https://github.com/neo4j/neo4j/pull/10433)

## 3.4.0-alpha02


### Kernel

- Fix a bug that prevented page cache metrics from the Causal Cluster replication from being reported [\#10347](https://github.com/neo4j/neo4j/pull/10347)
- Asynchronously terminated transactions now immediately release their locks, so others can make progress [\#10389](https://github.com/neo4j/neo4j/pull/10389)
- Fix bugs in neo4j-shell CALL and trav commands [\#10432](https://github.com/neo4j/neo4j/pull/10432)
- Avoid creating the query.log file if query logging is not actually enabled, make the `dbms.logs.query.rotation.size` and the `dbms.logs.query.rotation.keep_number` settings dynamic, so they can be updated at runtime. [\#10452](https://github.com/neo4j/neo4j/pull/10452)
- Keeps fewer transactions in memory during recovery [\#10471](https://github.com/neo4j/neo4j/pull/10471)
- Fix an integer overflow bug that prevented allocation of 512 GiB or more for the page cache. [\#10473](https://github.com/neo4j/neo4j/pull/10473)

### Cypher

- Fixes equality for lists in accordance with OpenCypher. [\#10411](https://github.com/neo4j/neo4j/pull/10411)

    
    Before this change, `[1,2,3] = [1,2,null]` returned `false`. Now, this comparison will return `null` which makes equality more consistent in it's behaviour.
- Fixed an error in slotted runtime where a runtime failure happened when a reference node was being compared to a primitive node [\#10429](https://github.com/neo4j/neo4j/pull/10429)
- Fixes #10387, `ArrayIndexOutOfBoundsException` for index scans in the slotted runtime for some queries. [\#10437](https://github.com/neo4j/neo4j/pull/10437)
- Adds the ability to log which runtime that was used in query.log [\#10439](https://github.com/neo4j/neo4j/pull/10439)
- Report statistics for changing node key constraints [\#10451](https://github.com/neo4j/neo4j/pull/10451)
- Add renaming of ambiguous variable name in property to semantic table [\#10481](https://github.com/neo4j/neo4j/pull/10481)

    Fixes #10444
- Fixes issue with medium and large databases that might change relatively slowly from never having their Cypher queries replanned. This has been achieved by having the database statistics divergence threshold set by `cypher.statistics_divergence_threshold` shrink over time, by default from 75% to 10% over 7 hours. The decay is modelled using an inverse function that tends toward zero over many days, and so ultimately all queries will get replanned if even small changes occur. [\#10489](https://github.com/neo4j/neo4j/pull/10489)
- Only open an InputStream in LoadCSV when needed [\#10499](https://github.com/neo4j/neo4j/pull/10499)

### Packaging

- Fixed broken service installation for paths with spaces on Windows [\#10407](https://github.com/neo4j/neo4j/pull/10407)

### Causal Clustering

- New cache for in-flight Raft entries [\#10378](https://github.com/neo4j/neo4j/pull/10378)
- Add unified causal clustering REST endpoint [\#10416](https://github.com/neo4j/neo4j/pull/10416)
- Upgrade to netty 4.1.17.Final [\#10422](https://github.com/neo4j/neo4j/pull/10422)

### Browser

- Enable thread to execute cypher on (web worker) [\#670](https://github.com/neo4j/neo4j-browser/pull/670)

### Bolt Server

- Abandoned and timed out transactions are not released by bolt server [\#10406](https://github.com/neo4j/neo4j/pull/10406)

## 3.4.0-alpha01


### Kernel

- Fix issue https://github.com/neo4j/neo4j/issues/10132 [\#10200](https://github.com/neo4j/neo4j/pull/10200)
- Fix online backup of read-only instances with schema and legacy indexes. [\#10202](https://github.com/neo4j/neo4j/pull/10202)
- Fix a bug that would cause exceptions with the message `The statement has been closed.` when using the traversal API from inside procedures. [\#10206](https://github.com/neo4j/neo4j/pull/10206)
- Allow usage of system timezone for database logs [\#10217](https://github.com/neo4j/neo4j/pull/10217)
- Enable metrics by default. Make reports csv files rotatable. [\#10267](https://github.com/neo4j/neo4j/pull/10267)
- Fix a bug where an entity could be temporarily excluded from some index query results if another key indexed on the same entity were removed. [\#10271](https://github.com/neo4j/neo4j/pull/10271)
- Make the `dbms.checkpoint.iops.limit` setting dynamic so it can be changed at runtime with the `dbms.setConfigValue(setting, value)` procedure [\#10313](https://github.com/neo4j/neo4j/pull/10313)
- Fix a NullPointerException bug that could disrupt transactions if a transaction event handler was registered in between beforeCommit and afterCommit [\#10330](https://github.com/neo4j/neo4j/pull/10330)

### Cypher

- Only perform check on conflicting mode when `@PerformsWrites` is present [\#10093](https://github.com/neo4j/neo4j/pull/10093)
- Shade ASM library to avoid version conflicts in embedded deployments [\#10128](https://github.com/neo4j/neo4j/pull/10128)
- Change the behaviour of min and max to not throw exceptions when aggregating values other than numbers and strings. [\#10167](https://github.com/neo4j/neo4j/pull/10167)
- Fix where multiple label predicates are combined with OR [\#10195](https://github.com/neo4j/neo4j/pull/10195)
- Properly handle filtering with empty properties map [\#10214](https://github.com/neo4j/neo4j/pull/10214)
- Fixes #9685 so nested function calls in ELSE inside shorthand CASE works correctly [\#10235](https://github.com/neo4j/neo4j/pull/10235)
- Fixes #8201 so shortestPath and allShortestPaths have the right type in WITH clauses [\#10249](https://github.com/neo4j/neo4j/pull/10249)
- Transitive closure in where clauses [\#10256](https://github.com/neo4j/neo4j/pull/10256)
- Fixes #2556 so that a sensible error message is generated when "not" is parsed as a function. [\#10262](https://github.com/neo4j/neo4j/pull/10262)
- Fixes #3870 so that null values in a parameter map is ignored on CREATE. [\#10268](https://github.com/neo4j/neo4j/pull/10268)
- Fixes #10021 so that we can concatenate and reverse lists of mixed types [\#10270](https://github.com/neo4j/neo4j/pull/10270)
- Fixed bug in shortestPath with predicate depending on multiple patterns [\#10274](https://github.com/neo4j/neo4j/pull/10274)
- Fixes #6568 so that the error message for missing a colon in the relationship type becomes more helpful. [\#10304](https://github.com/neo4j/neo4j/pull/10304)
- Fixes bug in pattern matching around pruning var expand [\#10359](https://github.com/neo4j/neo4j/pull/10359)
- Fixes #9492, so that PruningVarExpand after optional match will handle incoming null nodes [\#10366](https://github.com/neo4j/neo4j/pull/10366)
- Fixes #9492, so that PruningVarExpand after optional match will handle incoming null nodes [\#10367](https://github.com/neo4j/neo4j/pull/10367)
- Fixes #10353 so that calling `exists` or `IS NOT null` on a property of a null node evaluates to null rather than throwing an exception [\#10371](https://github.com/neo4j/neo4j/pull/10371)
- Added procedure to clear query caches. [\#10374](https://github.com/neo4j/neo4j/pull/10374)
- Fixes problem around equality and lists with single values [\#10386](https://github.com/neo4j/neo4j/pull/10386)
- Improved error message for invalid regex syntax. [\#10391](https://github.com/neo4j/neo4j/pull/10391)

### Packaging

- Have systemd treat exit code 143 as success [\#10322](https://github.com/neo4j/neo4j/pull/10322)

    
    Since java exits with code 143 when stopped the service should treat
    this as a graceful exit.

### Causal Clustering

- Mark legacy SSL policy settings as deprecated [\#10084](https://github.com/neo4j/neo4j/pull/10084)
- Fix store copy of growing files [\#10105](https://github.com/neo4j/neo4j/pull/10105)
- Make topology address exception checked [\#10135](https://github.com/neo4j/neo4j/pull/10135)
- Enable hazelcast logging through custom factory [\#10169](https://github.com/neo4j/neo4j/pull/10169)
- Hazelcast bind any [\#10171](https://github.com/neo4j/neo4j/pull/10171)
- Removing the multi-DC flag for refuse-to-be-leader. [\#10207](https://github.com/neo4j/neo4j/pull/10207)
- Increase catchup client timeout to 20s [\#10208](https://github.com/neo4j/neo4j/pull/10208)

### Tools

- `neo4j-admin restore` now exits with error if directory is not a backup [\#10069](https://github.com/neo4j/neo4j/pull/10069)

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
- Introduce fetching client configuration from a remote JSON file [\#552](https://github.com/neo4j/neo4j-browser/pull/552)
- Fix :help input with space [\#554](https://github.com/neo4j/neo4j-browser/pull/554)
- Fix unstable guide pagination [\#555](https://github.com/neo4j/neo4j-browser/pull/555)
- Fix missing auth headers on local `:GET`, `:POST` etc command requests [\#559](https://github.com/neo4j/neo4j-browser/pull/559)
- Fix cursor sometimes resetting to start position [\#561](https://github.com/neo4j/neo4j-browser/pull/561)
- Parse server config duration strings correctly [\#563](https://github.com/neo4j/neo4j-browser/pull/563)
- Add cluster role, db filename and total store size to sidebar [\#566](https://github.com/neo4j/neo4j-browser/pull/566)
- Add dark theme [\#581](https://github.com/neo4j/neo4j-browser/pull/581)
- Only display truthy connection data in the browser title [\#585](https://github.com/neo4j/neo4j-browser/pull/585)
- Use separate thread for running cypher queries [\#591](https://github.com/neo4j/neo4j-browser/pull/591)
- Save/Edit favorite in editor [\#593](https://github.com/neo4j/neo4j-browser/pull/593)
- Add support for setting browser `:config` with objects [\#594](https://github.com/neo4j/neo4j-browser/pull/594)
- Fix sluggish experience when having hundreds of thousands meta items [\#595](https://github.com/neo4j/neo4j-browser/pull/595)
- Fix app break when no events in UDC state [\#598](https://github.com/neo4j/neo4j-browser/pull/598)
- Fixes mapping issue when using :sysinfo with HA [\#599](https://github.com/neo4j/neo4j-browser/pull/599)
- Honor url whitelist when fetching remote grass files [\#600](https://github.com/neo4j/neo4j-browser/pull/600)
- Bring back `:style` command [\#602](https://github.com/neo4j/neo4j-browser/pull/602)
- Fix display of zero length paths [\#604](https://github.com/neo4j/neo4j-browser/pull/604)
- Don't add repeated executed commands to history [\#609](https://github.com/neo4j/neo4j-browser/pull/609)
- Fix expand/collapse of plan results in all levels [\#610](https://github.com/neo4j/neo4j-browser/pull/610)
- Fix cypher result exports [\#611](https://github.com/neo4j/neo4j-browser/pull/611)
- Fix display of Neo4j integers in Cypher result frames [\#619](https://github.com/neo4j/neo4j-browser/pull/619)
- Add ability to download a query plan as png [\#624](https://github.com/neo4j/neo4j-browser/pull/624)
- Fix x overflow in frames with %-width in IE 11 [\#626](https://github.com/neo4j/neo4j-browser/pull/626)
- Sort keys when inspecting nodes [\#630](https://github.com/neo4j/neo4j-browser/pull/630)
- Fix null not rendering in table view results [\#633](https://github.com/neo4j/neo4j-browser/pull/633)
- Fix generated query for sidebar meta items named ‘*’ [\#634](https://github.com/neo4j/neo4j-browser/pull/634)
- Update neo4j-driver to 1.4.0 [\#639](https://github.com/neo4j/neo4j-browser/pull/639)
- Autologin to Browser Sync and obey server config `browser.allow_outgoing_connections` [\#641](https://github.com/neo4j/neo4j-browser/pull/641)
- Fix various bugs in editor Cypher parsing [\#642](https://github.com/neo4j/neo4j-browser/pull/642)
- Fix Browser not being able to run cypher queries when using TLS and self signed certs [\#644](https://github.com/neo4j/neo4j-browser/pull/644)
- Fix setting initial password over TLS when encryption is required [\#650](https://github.com/neo4j/neo4j-browser/pull/650)
- In query plan: show signature of the procedure that got called [\#654](https://github.com/neo4j/neo4j-browser/pull/654)
- In query plan: show the label that has been scanned [\#655](https://github.com/neo4j/neo4j-browser/pull/655)
- Fix viz bug where boolean captions didn't show up on graph elements [\#657](https://github.com/neo4j/neo4j-browser/pull/657)
- Add 3rd party LICENSES.txt and NOTICE.txt [\#659](https://github.com/neo4j/neo4j-browser/pull/659)
- Remove escaping of characters in tables views [\#661](https://github.com/neo4j/neo4j-browser/pull/661)
- Add visual feedback when adding new favourite, and enter 'edit favourite' mode. [\#663](https://github.com/neo4j/neo4j-browser/pull/663)
- Integrate with desktop API [\#664](https://github.com/neo4j/neo4j-browser/pull/664)
- Show Browser Sync banner when not accepted terms yet [\#669](https://github.com/neo4j/neo4j-browser/pull/669)

### Bolt Server

- upgrade jetty server to 9.2 [\#10114](https://github.com/neo4j/neo4j/pull/10114)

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
- Updated Bolt driver to 1.4.3 [\#104](https://github.com/neo4j/cypher-shell/pull/104)

### Docker

- Configuration can be set from environment variables [\#83](https://github.com/neo4j/docker-neo4j/pull/83)
- Fixed issue which prevented `dbms.mode=ARBITER` from working [\#89](https://github.com/neo4j/docker-neo4j/pull/89)
- Fixed setting config values via environment values [\#91](https://github.com/neo4j/docker-neo4j/pull/91)
