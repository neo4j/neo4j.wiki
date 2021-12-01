
## 4.4.0

### Kernel

- Add per method lifecycle to Neo4jExtension
- Add support for uniqueness constraint on multiple properties on remaining surfaces. This includes the Cypher command `CREATE CONSTRAINT [name] ON (n:Label) ASSERT (n.prop1, n.prop2) IS UNIQUE` and Core API.
- Fixes a bug in consistency checker that prevented all node indexes from using the index checking variant designed for larger indexes.
- Better handling of inconsistent property chains so that in the very unlikely event that a property record chain cannot be read properly a better failure will propagate to the user. It is also possible to delete entities with inconsistent property chains, at which point the entity's data will be logged to debug.log (only if user explicitly sets setting `dbms.log_inconsistent_data_deletion=true`.
- Improved performance of full text search when limit is specified
- Fixes an issue where enterprise `fabric.graph.<name>.*` settings would log warnings and be ignored
- The error message shown when an index hint cannot be fulfilled has changed. The new format is consistent with the syntax to create indexes.
- Fixing an issue where dropping a database and creating a new database with the same name could lead to the new database being unable to start
- Fix issue with relationship belonging to dense nodes in the high-limit format that could cause corruptions. This affects relationship types with ids larger than 65535.
- Preserve node ids in neo4j copy by default
- Enable `ids_in_use.relationship_type` metric by default. The metric was turned off as default by mistake with the introduction of the `metrics.filter` setting.
- This release introduces an optional mode for backup/restore which creates an immutable artifact with an API, and two backup types (full and differential) which can be composed at restore time.
- Fixes an issue with ID mappings in import/store-copy which could result in incomplete sorting in larger data sets.
- Much faster consistency checking of fulltext indexes
- Adds `--auto-skip-subsequent-headers` to `neo4j-admin import` to skip any header lines in subsequent files in file groups with more than one file.
- Adds ability to further limit amount of memory allocated by the consistency checker. By default 90% of available memory is used.
- Bump commons compress to 1.21
- Removes log4j from classpath to avoid version conflicts.
- Fixes issues with ID reuse where reusable IDs sometimes weren't prioritized during concurrent ID allocation and where allocating new IDs would happen instead, increasing the store file sizes unnecessarily.
- Prevent settings of type 'socket address' from parsing URIs as it is expecting values on the form hostname:port.
- Fixes an issue where `neo4j-admin copy` would not complete if there were "enough" deleted node records from the source database. The copy would hang in sorting the sourceDbNodeId --> targetDbNodeId data structure.
- Fixes a bug in consistency checker for composite node indexes with lucene+native-3.0 index provider. Consistency checker reported index inconsistencies for all entries in the index even though the values were correctly indexed.
- Fixes a `NullPointerException` which sometimes occurred when trying to resume an import
- Fixes a bug in consistency checker for indexes backing constraints. Consistency checker could in some rare cases report inconsistencies for an index backing a constraint even though the index was consistent.

    The inconsistency would be for node 0 and look something like this:
    ERROR There is another node in the unique index with the same property value(s).
    Node[0, ...]
    Inconsistent with: Index( ... ) null 0
- Fixes a bug in consistency checker where it could miss reporting inconsistencies in an index backing a constraint when running on limited memory.
- Fixes an issue where databases with a read-only workload were unable to take backups after upgrade
- Update windows service setting with update-service command
- Always prints current process id in system diagnostics
- fixes an issue where declaring multiple jvm arguments on one dbms.jvm.additional (e.g in docker) would be parsed incorrectly
- neo4j console now creates pid file during startup on unix
- Better error message on failed instance start
- Add new service that evaluate database size based on provided database id.
- Fixes an issue where a created node/relationship, which was also indexed and later deleted within the same transaction, would still be found by an index lookup after it was deleted.
- Introducing JAVA_OPTS environmental variable for admin commands
- Support writing to standard output by `neo4j-admin dump` and reading from standard input by `neo4j-admin load`
- DBMS information in neo4j.log at startup
- Fixes an overflow issue for Duration properties where specific values could lead to failed transactions or transaction log corruption.
- Deprecates the BTREE index type. BTREE is still the default type in 4.4, but will be removed in 5.0.
- Backup will now prune transaction logs based on the value of `dbms.tx_log.rotation.retention_policy` on the backup client
- Fixes another issue where a created node/relationship with several properties, which was also indexed (on at least one of the properties) and later deleted within the same transaction, would still be found by an index lookup after it was deleted.
- Allow procedures to set or read transactional status details

### Cypher

- Fixed a bug where running an aggregating query through Fabric would fail with namespacing error.
- Handle integer overflow correctly in certain queries, for example `RETURN --9223372036854775808`.
- Don't generate warnings of type The database was unable to generate code for the query... when it is expected.
- Update the available Cypher versions from `CYPHER 3.5`, `CYPHER 4.2` and `CYPHER 4.3` to `CYPHER 3.5`, `CYPHER 4.3` and `CYPHER 4.4`
- Fix leak of execution plan into data collector buffer
- Fix bug where the error "Can't change a seen value" could occur when planning a nested plan expression on an Apply-plan.
- Fail when using `NaN` as property value in `MERGE` queries.
- Allow ending a query in a procedure call, if that procedure call has no `YIELD`.
- Fix bug when counting multiple nodes with the same label.
- Cypher now allows sub-queries ending in an update clause instead of a `RETURN` clause. These so-called unit sub-queries are called for their side-effects only and do not return values to the enclosing query.
- Handle query obfuscation of of double negatives, i.e., -(-42)
- Fixes a bug for parameter names starting with a number.
- Fixes parser bug around spacing for subtractions of doubles
- Fix bug where matching on self-loop patterns would, in special cases, yield incorrect results.
- Fix bug where side effects in queries could be incorrectly limited by a `LIMIT`. This could only happen when updates were planned in the right hand side of a binary plan (e.g. `CALL { CREATE (a) RETURN a}`).
- * When performing an `OPTIONAL MATCH`, when returning distinct results (whether in the context of an aggregation or not), the results would be wrong. This could happen regardless of whether the query starts with the `OPTIONAL MATCH` or not. An example query that returned wrong results is: `OPTIONAL MATCH (a:A)-[:KNOWS]->(b:B) RETURN count(DISTINCT a) AS count`. This has been fixed.

    * When performing an `OPTIONAL MATCH` with 2 or more relationships of different relationship types, when returning DISTINCT results (whether in the context of an aggregation or not), the results could be wrong. An example query that returned wrong results is: `OPTIONAL MATCH (a)-[r:R]->(b)-[r2:R2]->(c) RETURN count(DISTINCT a) as count`. This has been fixed.
- Nullpointer exception was thrown when using MERGE with null property when a node key constraint was present
- Fix bug where you could get an error message like `Cannot put key 14 before first key 21` for queries using nested FOREACH and MERGE.
- Allow to call length() with strings and lists in CYPHER 3.5 mode
- Prior to this change, the bolt server would always start an EXPLICIT transaction, unless running a query containing `PERIODIC COMMIT` without calling `beginTransaction()`. This is changed to only depend on whether or not `beginTransaction()` is used, independent of `PERIODIC COMMIT`. As a consequence, also non-transactional cypher queries will be run as IMPLICIT whereas before they would execute as EXPLICIT.
- Fix an issue where SHOW DATABASES would fail on a system database follower for external users
- Add `serverID`, `databaseID`, `lastCommittedTxn`, `replicationLag` columns to `SHOW DATABASE`. Also add support for brief / verbose so these columns will only appear if they are explicitly yielded or we get a `YIELD *`.
- Fix error from query using OPTIONAL MATCH and predicate with a pattern expression.
- Added support for node pattern predicates syntax in `MATCH` and inside pattern comprehensions.

    `MATCH (a)-->(b WHERE b.prop > 123)-->(c) ...`
    `[ (a)-->(b WHERE b.prop > 123)-->(c) | ... ]`
    
    Predicates inside a node pattern are only allowed to reference the node variable and symbols defined before the whole pattern.
- Fix memory problem for queries using OPTIONAL EXPAND and SKIP LIMIT
- Fix bug causing incorrect order of rows through a union subquery with pipelined runtime.
- Avoid `long overflow` for queries like `RETURN duration({years: 293})`
- Fix wrong result in PIPELINED runtime for some cases of OPTIONAL MATCH
- Fix bug in week/quarter date string parsing with signed year. For example `date('+2015W05')` or `date('+2015Q1')`.
- Fix bug in time string parsing where comma was not a valid separator of the second decimal fraction. For example in expressions like `time('12:01:01,123')`.
- Fail date parsing of strings that are ambiguous between date+month and ordinal dates, for example '2022-1'.
- Update constraint syntax from `ON ... ASSERT` to `FOR ... REQUIRE`
- Fix an instance where too many nodes were created
- Fix a bug where a LOAD CSV periodic commit query run with pipelined runtime could throw a `ConcurrentModificationException`.
- Fixed a bug where using `exists()` in a `UNION` query might fail with `Variable not defined` error.
- Fix bug where certain SET clauses containing property reads (e.g. `SET n.prop = m.prop`) could yield the wrong result.
- Fixed a bug where using `length()` in `CYPHER 3.5` mode through Fabric would result in an error.
- Fixes a bug where queries like `MATCH (a:A) RETURN count(a.prop)` would return the wrong results if there is a uniqueness constraint on label `A` and property `prop`.
- Deprecate patterns like `CREATE (a {prop:7})-[r:R {prop: a.prop}]->(b)` where a variable introduced in the pattern is also referenced from the same pattern.
- Fix bug where certain adjacent SET clauses containing property reads (e.g. `SET n.prop = n.prop + 1`) could yield the wrong result.
- Deprecate the `PERIODIC COMMIT` hint. Transactional subqueries (e.g. `CALL { ... } IN TRANSACTIONS`) should be used instead.
- Introduce new function, `point.withinBBox(point, lowerLeft, upperRight)` that allows you to find spatial points that are within a bounding box without using inequality operators.
- Statement based history (instead of line by line) and support for `:history clear`
- An **`ALIAS`**  provides an easy way to rename a database without having to drop it and recreate it. The objective of an ALIAS for a database is to create a unique, yet more flexible naming for databases. ALIASES for databases are used in the same way real database names are used
- New feature, `CALL { ... } IN TRANSACTIONS`, for running subqueries in separate transactions. Replacement for `PERIODIC COMMIT`.
- Include index type for index seek and index scan plans in plan description.
- Introduces a new administration command `ALTER DATABASE SET ACCESS {READ ONLY | READ WRITE}` and corresponding privileges `SET DATABASE ACCESS ON DBMS` and `ALTER DATABASE ON DBMS`.
- The function `distance` has been replaced with  `point.distance`.
- Fix an issue where relationship traversal cursors could be improperly reused with the ExpandInto operator in pipelined runtime
- Comparing spatial points with <, <=, >, >= is deprecated. Please use `point.withinBBox` instead.
- New commands for listing and terminating transactions, that will replace the following procedures:

    
    * dbms.listQueries()
    * dbms.listTransactions()
    * dbms.killQueries() 
    * dbms.killQuery()
    * dbms.killTransaction()
    * dbms.killTransactions()
    
    These procedures will be deprecated.
- Add :connect and :disconnect to cypher shell
- When using `PERIODIC COMMIT` or `CALL { ... } IN TRANSACTIONS`, the error message now contains information about how many transactions could commit successfully before the error happened.
- Add support for `TEXT` indexes, optimised for `CONTAINS` and `ENDS WITH` queries.
- Fix issue hanging queries in queries with MERGE followed by cardinality increasing operations.
- Cypher-shell command line argument `--change-password` now ask for user to confirm the new password.
- Fix bug in cypher shell where it would fail to start in windows.
- Update to driver version 4.4.1

### Packaging

- Moved the default run directory on linux systems from `/run/neo4j` to `<neo4j-home>/run` which is `/var/lib/neo4j/run` by default.

### Security

- Correct security log entries which were not appearing correctly in the log output in the community edition.
- Upgrade to Apache Shiro 1.8.0
- Implementing Single Sign-On capabilities in the Neo4j server, with integrations in key applications (Browser & Bloom) and through client drivers. This removes the need for custom integrations to enterprise identity providers, and routing-based workarounds (reverse proxy servers).

    
    SSO tokens can be supplied as part of the connection process across the drivers.
    
    Information required to obtain a relevant token can be obtained by clients. This will be provided as part of the payload of the Discovery API.
- Adds new User Impersonation feature:

    * Allows specially privileged users to act as another user without knowledge nor access to the impersonated user’s credentials.
    * Supports multi-database environments.
    * Added the new `IMPERSONATE` permission to support `USER IMPERSONATION`.
    * When impersonating, both the authenticated user and the executing user are tracked in the Query Log and the Security Log with the same format.

### Causal Clustering

- No external extensions (like apoc) will be loaded during temporary database creation in clusters.
- Fix topology graph upgrade
- Fix leak in the network code that could occur for some message sizes.
- performance improvements that prevent cluster followers from falling behind in some situations.
- Fixes an issue where IDs of deleted records would be reused quickly enough so that transactions on other cluster members might observe a record reused while reading its surrounding records
- Seed validation when starting clusters. Servers will now validate their databases seeds before starting the cluster.
- Enable Topology Graph

### Browser

- Add URL param support for populating editor with Cypher and parameters
- Use GraphQL version of Relate-API when available (in Neo4j Desktop)
- Make neo4j-browser compatible with future versions of Neo4j
- Only show each database once in :dbs output
- Check if db exists before switching to it, throw if not
- Format node/relationship counts in sidebar, inspector and legend
- Suggest strong passwords in change-password frame
- Prefer `bolt_routing` URL from discovery if it exists
- Update SchemaFrame styling
- User feedback running system commands
- Fix versioned links to external docs
- Query plans view expanded by default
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
- Use new plan field ‘Details’ to plan visualization (for Neo4j versions where it exists)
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
- Re-add populating main editor with cmd+click
- Improve styling of new sidebar guides
- Replace gifs with compressed mp4
- Fix issue where sandbox showed "Connecting.." banner even when connected
- Frame UI updates including new frame button positions
- Fix graph visualization performance issues for nodes with long captions
- Focus reusable editor on edit
- Fix bug where whitespace was not preserved in result
- Improve movement in wrapped lines
- Improve table view
- Refresh plan statistics after re-run the query
- Add hash to filenames of webpack split/chunk bundles, to prevent crash on switching browser versions
- Prevent crash on database connection lost
- Increase zoom limits and individual steps
- Fix css issues with fullscreen where bottom bar was hidden
- Update csv export serializer to escape newlines
- Fix sysinfo frame, by reading new neo4j settings
- Preview of SSO for browser
- Add export option to favorite folder
- do not allow sysinfo command when using system db
- Fix issues with trailing spaces in commands
- Fix incorrect warnings about missing params in cypher queries
- Fix main editor fullscreen resize bug
- Updated the guides' sidebar
- Properly normalize duration values
- New Node Properties Panel
- Include pathname in redirect to fix SSO
- Make sure we always run :server connect when there's no connection
- Rework product analytics consent
- Fix :auto for multistatement queries
- Ensure maxframes setting is respected
- Fix bug where relationship type styling was not applied in sidebar and properties view
- Limit initial maximum number of items shown in properties view (when large numbers of properties)
- Support for Neo4j 4.4 SSO, including discovery and refresh tokens
- Fix issue where fullscreen change didn't cause re-render
- Add count to labels/relationship types in the node properties overview 
- Update neo4j driver to 4.4.0

### Docker

- Replaced curl with wget in the entrypoint
- Add NEO4JLABS_PLUGINS  support for neosemantics (n10s) 
- removed docker specific configuration overrides incompatible with windows networking
- explicitly set neo4j uid and gid to 7474 in Docker
- add --expand-commands flag to neo4j-admin commands

### Misc

- Fixed [issue #12734](https://github.com/neo4j/neo4j/issues/12734) which prevents IO errors from being logged during write operations involving large values.
- Update netty to address CVE-2021-37136 and CVE-2021-37137
- Introduced protocol-level keep-alive messages to Bolt which may be configured via the `dbms.connector.bolt.connection_keep_alive`, `dbms.connector.bolt.connection_keep_alive_for_requests`, `dbms.connector.bolt.connection_keep_alive_probes` and `dbms.connector.bolt.connection_keep_alive_streaming_scheduling_interval` configuration properties.
