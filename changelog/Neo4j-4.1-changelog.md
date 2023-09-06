
## 4.1.13


### Cypher

- Fix a memory leak of the runtime transactional context into the query plan cache
- More accurate documentation of the Traversal API

### Browser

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
- support connecting to cluster members missing default database
- fix northwind data not loading properly due to https redirect
- Improve messaging around startup of newly created database
- Fix sysinfo depending on setting missing in 5.0
- Update driver
- Fix links not being blue and not being highlighted in the sidebar
- Fix credential timeout without initial user interaction
- Update :help articles on INDEX & CONSTRAINT
- Clear credentials in connection form on disconnect
- Zoom graph to fit after initial visualization animation
- Make sure editor displays full database name
- Zoom to cursor on scroll in visualization
- Fix bug with incorrect version number & add git hash to overview in stand-alone deployment
- Fix cluster detection on neo4j 4.3+
- Touch up guides ✨styling✨

### Docker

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
- Docker image will warn if password length is less than 8 characters before attempting to start Neo4j database.

## 4.1.12


### Kernel

- Fix bolt connections to respect dynamic setting of `dbms.transaction.timeout`

### Cypher

- Bug fix: Neo4j now also accepts datetime expressions including an offset of times immediately after switching from summer time to winter time.
- Fix bug where planner would fail to find a sorted plan to fulfil order on two variables including aggregation, which would result in issuing an "Expected a sorted plan" error.
- Adds blocklist of ip addresses for cypher's outbound http requests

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
- Export plan txt and make download dropdown context dependent
- Set SSO as default if sso providers were present - NOTE only supported from Neo4j 4.4.
- Fix bug causing autocomplete to no longer work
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
- Change base image to eclipse temurin JRE not JDK. The JDK is overkill and could introduce unnecessary security issues.

## 4.1.11


### Kernel

- Preserve node ids in neo4j copy by default
- Add `--compact-node-store` to copy command
- EncodingIdMapper skips unassigned node IDs in sorting
- Bump commons compress to 1.21
- Fixes a bug in the experimental consistency checker for composite node indexes with lucene+native-3.0 index provider. The experimental consistency checker reported index inconsistencies for all entries in the index even though the values were correctly indexed.
- Fixes a bug in the experimental consistency checker for indexes backing constraints. The experimental consistency checker could in some rare cases report inconsistencies for an index backing a constraint even though the index was consistent.

    The inconsistency would be for node 0 and look something like this:
    ERROR There is another node in the unique index with the same property value(s).
    Node[0, ...]
    Inconsistent with: Index( ... ) null 0
- Fixes an overflow issue for Duration properties where specific values could lead to failed transactions or transaction log corruption.

### Cypher

- Fix a bug where querying for self-relationships (a relationship that connects a node to itself) in combination with asserting on relationship id (e.g. `MATCH (n)-[r]->(n) WHERE id(r) = 7`) could incorrectly return matches from non-self-relationships. The Cypher planner will now do necessary filtering to ensure that start and end nodes are bound to the same node variable when matching self-relationships in combination with asserting on relationship id.
- When performing an `OPTIONAL MATCH` with 2 or more relationships of different relationship types, when returning DISTINCT results (whether in the context of an aggregation or not), the results could be wrong. An example query that returned wrong results is: `OPTIONAL MATCH (a)-[r:R]->(b)-[r2:R2]->(c) RETURN count(DISTINCT a) as count`. This has been fixed.
- Allow to call length() with strings and lists in CYPHER 3.5 mode
- Fix error from query using OPTIONAL MATCH and predicate with a pattern expression, Github issue: neo4j/neo4j#12757
- Avoid `long overflow` for queries like `RETURN duration({years: 293})`
- Fix wrong result in PIPELINED runtime for some cases of OPTIONAL MATCH
- Upgrade to Apache Shiro 1.8.0
- Fixed a bug where using `length()` in `CYPHER 3.5` mode through Fabric would result in an error.
- Fixes a bug where queries like `MATCH (a:A) RETURN count(a.prop)` would return the wrong results if there is a uniqueness constraint on label `A` and property `prop`.

### Causal Clustering

- Apoc export tries to write to the temp-bootstrap file of the last created database
- Fix status endpoint and metric millisSinceLastLeaderMessage bug where an isolated node would think that it was receiving messages from a leader.
- Remove Leader selection log spam

### Browser

- Replace gifs with compressed mp4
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

### Misc

- Update netty to 4.1.66 to address vulnerabilities CVE-2021-21409 and CVE-2021-21295
- Update netty to address CVE-2021-37136 and CVE-2021-37137

## 4.1.10


### Kernel

- Fixes an issue where an internal node cursor could sometimes claim to see a label that it didn't have, especially if the node had many labels. This could happen when asked whether or not the node had a label, not when getting all the node's labels.
- Update jersey to 2.34 to address CVE-2021-28168
- Better handling of inconsistent property chains so that in the very unlikely event that a property record chain cannot be read properly a better failure will propagate to the user. It is also possible to delete entities with inconsistent property chains, at which point the entity's data will be logged to debug.log (only if user explicitly sets setting `dbms.log_inconsistent_data_deletion=true`.
- Bump commons io to 2.9 to address VULNDB-239195
- Fixes a bug in the experimental consistency checker that prevented all node indexes from using the index checking variant designed for larger indexes.
- Fixes an issue where enterprise `fabric.graph.<name>.*` settings would log warnings and be ignored
- Fix issue with relationship belonging to dense nodes in the high-limit format that could cause corruptions. This affects relationship types with ids larger than 65535.

### Cypher

- Update cypher-shell to use java driver 4.1.2
- Fixed a bug where running an aggregating query through Fabric would fail with namespacing error.
- Don't overflow on `--9223372036854775808`. Github issue: neo4j/neo4j#12726
- Fix bug where queries that has a cartesian product of two node index seeks and IN/OR predicates can return incorrect property values and fail to honor query ordering.

### Security

- Fix a bug where the security context on a transaction was being overridden to allow administration commands to be run, but was not properly being reset to the previous state.

### Browser

- Re-add populating main editor with cmd+click
- Improve styling of new sidebar guides
- Add support for home database
- Add 4.3 cypher keywords
- Upgrade to driver 4.3.0
- Fix issue where sandbox showed "Connecting.." banner even when connected
- Add support for browser.retain_editor_history setting
- Frame UI updates including new frame button positions
- Fix graph visualization performance issues for nodes with long captions
- Bump driver to 4.3.1
- Focus reusable editor on edit

### Docker

- add --expand-commands flag to neo4j-admin commands

### Misc

- Fix bug when counting multiple nodes with the same label.

## 4.1.9


### Kernel

- Admin commands stop using the 'Xms' heap setting
- Fixes an issue where the experimental consistency checker would incorrectly report "The first relationship group record has another node set as owner." inconsistencies.

### Cypher

- Fixed bug for cached properties in situations where renaming across unions

### Security

- Fix an issue where creating or altering a user and setting their username and password to the same parameter would fail

### Causal Clustering

- Bump Netty to 4.1.63

### Browser

- Add guides to sidebar
- Remove "Are you sure you want to close this" modal
- Give monaco search widget proper focus
- Use last db instead of default db where possible
- Add aura promotion in community
- Neo4j Logo updates

### Misc

- Handle nulls in composite seeks in pipelined runtime, Github issue: neo4j/neo4j#12700
- Fix a bug where a transaction might be rolled back when performing multiple writes where the database catalog is changed concurrently.
- Fixes an issue with the `length` and `size` functions returning `1` instead of throwing an error for unsupported input values

## 4.1.8


### Kernel

- Fix bug with seeks with values and tx changes
- IDs of entities in routed queries should not be tagged
- Fix some corner cases where unhelpful exceptions were thrown when a transaction would read a deleted entity lazily. The entity could have been deleted by this or some other concurrent transaction. We now throw ReadAndDeleteTransactionConflictException from the embedded API, and TransientException (which tells clients to retry their transactions) from the driver (Bolt) API.
- Fix bug where `neo4j-admin copy` would fail when upgrading from 3.5 store if fulltext indexes where present.

### Cypher

- Fix bug where a `NullPointerException` could occur for certain queries that reads from a 'lucene+native-3.0' index. Fixes $12038.
- Fix a code generation bug in pipelined runtime that could cause a query to fail with `NoSuchMethodError` when a relationship property `EXISTS`-expression was evaluated in another pipeline separate from the pipeline matching the relationship.
- Fixes various bugs where the `Eager` operator was not being correctly planned.

    * `Eager` after an `OR` of label predicates was missing, e.g. in `... MATCH (b:B) WHERE b:B2 OR b:B3 SET a:B2 ...`
    * `Eager` after an `OPTIONAL MATCH` was missing, e.g. in `...OPTIONAL MATCH (b:B) MATCH (c) SET c:B ...`
    * `Eager` after any `MATCH` clause with a single starting point that does not solve the conflicting predicate was missing, e.g. in `... MATCH (n:N:M), (x) SET x:M ...` when starting with a `NodeByLabelScan` on `n:N`.
    * `Eager` after `shortestPath` was missing, e.g. in `... MATCH p = shortestPath((a:A)-[:T*]-(b:B)), (c) CREATE (a)-[:T]->(c) ...`

### Causal Clustering

- Update Netty to 4.1.60

### Browser

- Introducing new editor powered by Monaco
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

### Misc

- Fix bug where error `Expected NO_VALUE to be a list` could appear for

    some list comprehensions
    
    fixes $12677

## 4.1.7


### Kernel

- Fix issue with "standard-folding" fulltext index analyzer would not work with wildcard queries. Github issue: neo4j/neo4j#12662

### Cypher

- Fixed a bug where an index scan would be used to solve an `OPTIONAL MATCH` incorrectly.
- Fix bug where using aggregation in a reduce expression could lead to the wrong result.
- Fixes a bug where the order of results in a query with an ORDER BY could be wrong, if the query plan included a `NodeLeftOuterHashJoin`.
- Remove DEBUG log messages: "Index not found for uniqueValueSelectivity No index was found"
- Fix bug with exists on nullable node or relationship property
- Fixed a bug where count store lookup would be incorrectly planned for a pattern with a multi-labeled node.

### Security

- Upgrade to Apache Shiro 1.7.1

### Causal Clustering

- Fixed bug which caused instances to fail to restart after a database had been dropped with the DUMP DATA option.

### Browser

- Bump Neo4j driver to 4.2.2
- Update how browser detects and behaves in different environments (Aura)

## 4.1.6


### Kernel

- Fixes a problematic use of posix_fallocate(3) that can lead to corruptions on some filesystems.
- Fixes an upgrade issue to high_limit format where some secondary unit record IDs may have ended up on the freelist
- Fixes a record format store upgrade issue from standard to aligned format, where the property store wouldn't be migrated properly
- Fixes further array-index-out-of-bounds issues iterating over all index entries in a lucene index during consistency check.
- Fixes an issue with over-assigning threads during import which could lead to scheduling problems and sub-optimal performance
- Fixes an issue in consistency checker where the checker would throw exception and fail if discovering a uniqueness index w/o any reference to the constraint

### Cypher

- Fixes a bug where the return clause was ignored for procedures executed on the system database.
- Fix issue with compiled expressions where an error saying `got NO_VALUE` instead of expected input.
- When an outer variable is used in a subclause, make sure it is forwarded as an argument, fixes neo4j/neo4j#12618
- Fix possible multiple default database creation
- Fix hanging OptionalExpand in pipelined runtime

### Causal Clustering

- FIxes a bug where neo4j-admin report on standalone would fail due to missing cluster data

### Browser

- Fix for fullscreen not growing to full size
- Add color to relationships in sidebar
- Update connection form to better reflect aura usage
- Disable test for feature not in aura
- Fix issue where users couldn't be added when on a cluster
- Update "create index" examples to use new syntax
- Update cypher editor with new keywords
- Removed information about creating a new db in :play movies
- Allow zoom buttons on small frames (with settings config)
- Update documentation drawer look & feel
- Add `:server disconnect` link to the sidebar

### Misc

- Update jetty to address security vulnerability CVE-2020-27218

## 4.1.5


### Kernel

- Update dependencies due to security issues

    Jetty 9.4.26 -> 9.4.34 - https://nvd.nist.gov/vuln/detail/CVE-2020-27216
    Jersey 2.30.1 -> 2.32 - SRCCLR-SID-3606
    Jackson 2.11.0 -> 2.11.3 - For version compatibility
- Fixes an issue scanning records in high_limit format, where trying to read a record which happened to be a secondary unit would throw exception or read invalid data instead of observing it as unused
- Allow cross-version copy in neo4j-admin copy
- Fixes issue specifying more complex regex patterns as CSV Input files to the importer.
- neo4j-admin copy will now ignore configured record format

### Cypher

- Fixed a bug where `MERGE` clause inside `CALL` subquery would always create a new node.

### Security

- This fixes a bug where upgrading from 3.5 directly to 4.1 would result in no PUBLIC role being created.
- Upgrade to Apache Shiro 1.7.0

## 4.1.4


### Kernel

- Special handling of unrelated SSL policies in the backup command
- Fixes an issue where an unexpected concurrent closing of a page cursor which was in the middle of doing page faulting might leave a latch unreleased, trapping all future cursors that wanted to look at that page.

### Cypher

- Fixes a scoping issue where nested pattern comprehensions were evaluated in the wrong scope leading to wrong results. An example of such a query:

    ```
    MATCH (f:F)<-[:A]-(p)
    WHERE
      ALL(condition IN [
        (p)-[:B]->(d:D)
        d.name CONTAINS 'foo'
      ] WHERE condition)
    RETURN p { .name }
    ```
- Fix bug where predicate in WHERE clause was ignored for queries combining

    variable length pattern and DISTINCT.
- Add procedure to set default database in cluster
- Fix bug where nested pattern expressions were sometimes planned with the wrong dependencies, leading to wrong results.
- Fix error where we could get an error `Missing kernel to cypher mapping for index behavior: EVENTUALLY_CONSISTENT` in Cypher.

### Causal Clustering

- Fixed bug where clusters could get stuck bootstrapping in the event of network issues or instance restarts.

### Browser

- Update :server connect form to pick database
- Add useragent when to neo4j-driver config
- Add support for browser.remote_content_hostname_allowlist
- Info about lack of some data in sysinfo for non-legacy community version
- Add support for storing scripts as project files when in a desktop environment (for desktop versions that support it)
- Add favorites and saved scripts from result frame
- Initial Monaco Editor implementation
- Do not store connection passwords in local storage before receiving neo4j config

### Misc

- Allow transactions with both read queries and schema commands
- Cypher-shell version 4.1.2
- The neo4j-admin push-to-cloud command has been re-enabled for Neo4j 4.x and now also does an early check for whether the database will fit the Aura instance before making the dump
- changelog: Cypher-shell version 4.1.3

## 4.1.3


### Kernel

- Importer provides correct estimates for compressed csv files
- Fixes a volumetric checkpoint triggering issue where database could be stuck in a state where checkpoint was made, but no logs were pruned and so checkpoints would be continued to be made even tho no transactions were committed
- Prevent crash in dbms.killTransaction when log level is set to debug
- Fixes an issue decrementing node degrees where deleting a relationship from a node could sometimes, if the node had self-relationships, decrement the degree twice

### Cypher

- Add `CREATE IF NOT EXISTS` and `DROP IF EXISTS` to the index and constraint management commands to make them optionally idempotent.
- Handle relationship property reads on missing relationships after `OPTIONAL EXPAND`.

## 4.1.2


### Kernel

- Improved log messages when creating constraints. They now include a real description of the constraint being created.
- Fail to start a database with present transaction logs and absent database files.
- Fixes issue populating ID files during migration
- Make failed indexes restartable again
- Fix bug where indexes and constraint might be incorrectly migrated when upgrading from standard to high_limit format.
- Fix bug with potential wrong order for queries with "ORDER BY"

    that use an index in the presence of concurrent inserts into that index.
- Fixes an ID allocation issue when importing a large amount of relationships so that double-record-unit allocation got enabled. This could result in some relationships getting one of their record units overwritten
- Improve error message when index key size limit is violated, include entity id index description.

### Cypher

- Fix a bug in the code generation for pipelined runtime, that under certain rare plans could cause that not all the necessary variables in a row were copied between pipelines, leading to null pointer exceptions or unexpected results.
- Fix bug with multiple ANYs in WHERE clause fail to match
- Fix bug when combining `*` and a map projection in the same projection, e.g. `WITH *, s {.*}...`
- Fix an `Implementation is missing error`.
- Fixes a bug with composite index seeks in the pipelined runtime

    where a query like
    `MATCH (a) WITH DISTINCT a MATCH (:N { a: 'a', b: 'b' })`
    would fail with a `ClassCastException`.
- 4.1 planner cardinality fix for OPTIONAL MATCH under APPLY
- Fix [issue](https://github.com/neo4j/neo4j/issues/12543) where an error was thrown during planning for some complex `COLLECT/UNWIND` queries.
- Fix bug which could end up in `Can't coerce `NO_VALUE` to Path` errors being thrown

     when using user-defined functions.
- Fixed a bug where using `node:Label` check on a node returned from a procedure would result in a planner error.
- When running Cypher queries with `PROFILE`, the amount of rows for operator would be wrong in certain cases if the `pipelined` runtime is used to execute a query. This has been fixed.
- This fixes an ArrayIndexOutOfBoundsException for queries

    like "RETURN exists(...)" where an in index is used in the pipelined runtime.
- Retain solved hints from the right-hand side of a union.
- Prevent excess memory usage in OrLeafPlanner with many ORs
- Fix bugs in planning (NOT) EXISTS subqueries within different horizons
- Accept dots in database names
- Fixed a bug where aggregation followed by a map projection would cause a query to hang or fail with `There was a cycle in names` error.
- Fix a performance regression when using `IN` on large lists.
- Upgrade the dependencies of SLF4j and Shiro to latest stable versions in order to mitigate security vulnerabilities.
- Fix issue where queries like WITH *, count(a) AS c ORDER BY c RETURN a were failing with no variable a in scope.
- Fix bug with `NullPointerException` when reading properties

    from a non-existent relationship.

### Causal Clustering

- expose and document the `causal_clustering.cluster_binding_timeout` setting

### Browser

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

## 4.1.1


### Kernel

- Fixes issue where created indexes would stop being resampled after restart
- Fix a bug where deleting a relationship would not remove its entry from any relevant full-text index on relationships such relationships.

### Cypher

- Fixes a bug where, in embedded, getting the PROFILE of a query before it was executed completely was mistakenly allowed.
- Fix a bug where queries with Aggregations and `RETURN *` could hang forever during planning.
- Fix extremely slow query compilation for large queries using runtime=pipelined. This would manifest as some large queries taking extremely long to run even using `EXPLAIN`, while running the same query using `runtime=slotted` would execute normally.
- Fix a bug where pattern comprehension and predicates evaluating to null could lead to the wrong result.
- ALL ON DBMS grants execution of @admin procedures
- Fixed a bug where map projection inside a list or pattern comprehension would fail with `Unknown variable` error.

### Browser

- Add URL param support for populating editor with Cypher and parameters
- Use GraphQL version of Relate-API when available (in Neo4j Desktop)
- Format node/relationship counts in sidebar, inspector and legend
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
- Upgrade neo4j-driver to 4.1.0
- Fix integer rendering in table recursively + JSON export

### Misc

- Cypher-shell version 4.1.1

## 4.1.0


### Kernel

- Remove commons configuration
- Full-text indexes can now optionally be queried with skip and limit, by passing these predicates as an option map to the `db.index.fulltext.queryNodes()` and `db.index.fulltext.queryRelationships()`, e.g. `db.index.fulltext.queryNodes('descriptions', 'some query', {skip:10, limit: 100})`.
- Full-text indexes now search Lucene using scorers that are calibrated with the combined statistics of all the relevant index partitions, and the transaction state.

    This ensures that the computed score for each matching document, is comparable with the score for any other document, including those that are found in different partitions. This fixes a bug where matching entities in the transaction state would have their scores unfairly boosted, compared to matching entities in the index.
- The `neo4j-admin load` command now has an `--info` option that will make the command print information about the archive, instead of loading it.
- Pass through exception message in transaction event handlers
- Fix IndexOutOfBoundsException in NodeRelationshipCache
- Control number of threads used by BatchImporter during upgrade by setting
- Increase MaxInlineLevel to 15 from 9 (JDK 11 default value)
- Change scope of slf4j nop dependency to runtime in harnesses
- Fix bugs in DETACH DELETE that could lead to inconsistencies.
- Fixes a bug that in rare cases can lead to a JVM crash with a `sysmalloc: Assertion` or `SIGSEGV` error message.
- Query log parameters only log entity id by default. For some workloads it is common to pass entities as parameters between queries. This can make query log parameter logging quite expensive, as the logging code has to lookup the full entities just for printing. To improve on that, the default logging behavior is now changed to only print the entity id, which is much faster. Logging of full entities can be re-enabled using the new config setting `dbms.logs.query.parameter_full_entities = true`.
- Support fine grained writes security for SET/REMOVE LABEL
- The `neo4j-admin copy` command is now capable of copying data out of databases with token stores that have duplicate entries. Furthermore, data that refers to non-existing tokens will now have new tokens invented for them. This means that data that involves broken or missing tokens will now be salvaged rather than ignored.
- Support fine grained writes security for CREATE/DELETE nodes and relationships
- Adds support for multiple time units in a single time duration string (used in configuration) e.g. '1h30m', '5s120ms'. Also adds support for two new time units: 'μs' (microsecond) and 'd' (day).
- Includes store file name in version/ids debug.log printout
- Includes NodeRecord in dynamic label record load error
- Fixes issue shrinking high_limit double-unit record back to single-unit
- Embedded mode factory for clustering
- Always log allocations in the query log when configured to do so, even with none or unknown 

     number of allocations.
- Add "details" field to `db.constraints` procedure.
- Fixes a rare issue where index statistics data could temporarily be observed as being zeros

### Cypher

- It is now allowed to drop the built-in admin role.
- When running a Cypher query with "PROFILE", a new column "Memory (Bytes)" informs about the maximum amount of memory that this operator allocated during the execution of the query. Given values are estimates.
- Added support for the transaction management privileges: - `SHOW TRANSACTION`, `TERMINATE TRANSACTION` and `TRANSACTION MANAGEMENT`
- Adds a procedure `db.ping() :: (success :: BOOLEAN?)`.

    This procedure can be used by client side tooling to test whether they are correctly connected to a database.
    The procedure is available in all databases and always returns true.
    A faulty connection can be detected by not being able to call this procedure.
- Fixed a bug where outer hash join would be incorrectly planned to solve `OPTIONAL MATCH` with non-join dependencies.
- Fixed a bug where shadowed variable from outer scope would be accessible inside list comprehension when combined with aggregating function.
- Parameter value types are now better recognized for the use of index-backed order by. This enables more queries to make use of this.

    Whenever parameters are involved we can now give better error messages if types don't work together. This also already happens now at compile time.
- Refined the security graph schema to be more consistent with the actual Cypher administrative commands that can be used to generate the schema. This includes support for a wider range of compound privileges, and the removal of some privileges that only existed to support Neo4j 3.x level built-in roles, like the `schema` privilege. In the new schema, the structure reflects the actual command executed, and not the sub-privileges implied. This also means that it is no longer possible to revoke sub-privileges using compound commands, but revoke commands need to match the original grant or deny commands more closely. Specifically:

    - Compound database and MATCH privileges are now stored as compounds and not split into sub-privileges
    - REVOKE only revokes what is asked for and not any sub-privileges
    - REVOKE MATCH is re-enabled
    - START and STOP DATABASE privileges are no longer part of the ALL DATABASE PRIVILEGE compound
    - `schema` privilege is broken up into `index` and `constraint` privileges (could no longer be revoked since revoking all did not revoke it and there is no syntax for it)
    - Removed check for not allowing revoking a sub-privilege if compound existed making all REVOKE idempotent
- Enhanced the support for reading credentials from Neo4j 3.x style auth files to also support the format that is used in the system graph.
- Fix bug where the wrong results could be returned in pipelined

    runtime whenever a filter came after a distinct.
- Fixed bug in compiled expressions where a null path from an OPTIONAL MATCH inserted into nested functions lead to an unexpected error.
- Support parameterized passwords, usernames, roles and databases in several security commands:

        
        * CREATE/DROP USER/ROLE
        * ALTER USER
        * ALTER CURRENT USER
        * GRANT/REVOKE role to user
        * CREATE/DROP/START/STOP/SHOW database
        * GRANT/DENY/REVOKE privileges (database and role names)
        * SHOW USER/ROLE PRIVILEGES
        
    This work also enables query caching for system queries, and parameter support is moved to the runtime.
- Added support for granting database management privileges: - `CREATE DATABASE`, `DROP DATABASE` and `DATABASE MANAGEMENT`
- Fix so that SHOW DATABASES only show databases that the current user has access privilege on.
- Parsing or compilation related errors are now also logged in the query log.
- Added support for granting all dbms privileges privilege: - ALL [[DBMS] PRIVILEGES] ON DBMS. This is a compound privilege for role, user, database and privilege management.
- Change plan descriptions for index plans.

    
    | From                                                    | To |
    | --                                                      | -- |
    | :Place(location) WHERE distance(_,point(x,y,crs)) <= 10 | p:User(age) WHERE distance(age, point(1, 2, cartesian)) <= 10 |
    | :Person(age) > 10 AND :Person(age) < 12                 | p:User(age) WHERE 10 < age < 100 |
    | :User(name STARTS WITH "Foo")                           | p:User(name) WHERE name STARTS WITH "foo" |
    | :User(name ENDS WITH "Foo")                             | p:User(name) WHERE name ENDS WITH "foo" |
    | :User(name CONTAINS "Foo")                              | p:User(name) WHERE name CONTAINS "foo" |
    | :User(name)                                             | p:User(name) WHERE name = 10 |
    | :User(name)                                             | UNIQUE p:User(name) WHERE name = 10 |
    | :User(name)                                             | p:User(name) WHERE exists(name) |
    | :User(name,surname)                                     | UNIQUE p:User(name, surname) WHERE name = "Anton" AND surname = "Persson" |
    
    For composite index seeks, change plan description name.
    Having information about the type of index seek for composite index seeks in the name is now redundant.
    Thus, it is removed.
    
    For example `NodeIndexSeek(equality,range,exists)` becomes simply `NodeIndexSeek`.
- All users can review their own privileges via `SHOW USER PRIVILEGES`. It is a syntactically shorter version of `SHOW USER username PRIVILEGES` but works the same way for the logged-in user.
- Fixes $12433, when combining OPTIONAL MATCH, aggregation and map-projection, in some scenarios we

    failed with: Can't coerce NO_VALUE to Map.
- Fix bug with `exists` and dynamic map lookup
- 4.1 Support WHERE, YIELD and ORDER BY in Administration Commands
- Fixed a bug that would result in `org.neo4j.driver.exceptions.DatabaseException: org.neo4j.cypher.internal.physicalplanning.ast.NullCheckReference`.
- Add more fine grained privileges for ALTER USER
- The `builtIn` column of the output of `SHOW ROLES ` administration command has been removed. Since all roles can be modified, dropped and recreated this column was misleading.
- Added support for multiple graphs and databases as a comma separated list in administration commands e.g. `GRANT TRAVERSE ON GRAPH[S] foo, bar TO role` and `DENY CREATE INDEX ON DATABASE db1, db2, db3 TO role`
- In the output of `EXPLAIN`: 

    - Added Details column for operator specific information. Moved Arguments from other column to Details column. 
    - Removed Variables column.
- This adds the ability to force replanning at convenient times by writing `CYPHER replan=force ...`

    or to skip replanning if a plan exists, even if it has become stale, by wriiting `CYPHER replan=skip ...`.
- Enable the setting for tracking the amount of allocated memory by query executions by default (`dbms.track_query_allocation=true`), and in the query log, enable logging of allocated bytes (`dbms.logs.query.allocation_logging_enabled=true`) and which runtime was used to execute a query (`dbms.logs.query.runtime_logging_enabled=true`). 

    
    Some benchmark builds:
    https://live.neo4j-build.io/buildConfiguration/Tools_Benchmarks_PersonalMicroBenchmarks/7533866?
    https://live.neo4j-build.io/buildConfiguration/Tools_Benchmarks_PersonalLdbcBenchmarks/7523858?
    https://live.neo4j-build.io/buildConfiguration/Tools_Benchmarks_PersonalLdbcBenchmarks/7523857?
    https://live.neo4j-build.io/buildConfiguration/Tools_Benchmarks_PersonalBatchMacroBenchmarks/7523853?
    
    Some benchmark results:
    http://benchmarking.neohq.net/?tab=compareVersions&benchmarkGroup=ldbc%2520%253A%2520LdbcSnbInteractive-Read&neo4jVersion=4.1.0&neo4jVersion=henriknyman%25204.1-enable-cypher-memory-tracking%2520henriknyman
- Add limited ALTER USER to community
- Make joinSolverStep generate joins when goal is compacted
- Support fine grained writes security for SET PROPERTY
- Index-backed order by on queries that use parameters with floating-point values has been disabled and reverted to its 4.0 state. Any other parameter value type can still use index-backed order by
- Repeating a relationship in a pattern expression or pattern expression will now generate a warning. Example query: `MATCH ()-[r]-() RETURN size( ()-[r]-()-[r]-() )`.
- Added support for granting all graph privileges: - `ALL [[GRAPH] PRIVILEGES] ON GRAPH ...` . This is a compound privilege for the traverse, read and write privileges.
- 4.1 merge privilege
- Remove the optional ELEMENTS * part from WRITE command.
- Fix error with negative ids when using `CALL dbms.killQuery`
- Fix bug in cardinality calculation where the presence of unrelated arguments could cause the planner to pick a LabelScan instead of an Argument operator.
- Cypher-shell version 4.1.0
- Fix a setup issue for user with denies

### Packaging

- Added APOC to neo4j packages under the folder /var/lib/neo4j/labs.

### Security

- Adds reserved role `PUBLIC`. Privileges granted to this role will be added to all users.

### Causal Clustering

- During store copy leader will be determined not only form Raft but as backup also from Discovery
- explicit attempts to start, stop, and drop individual databases will now be retried in spite of earlier failures to alter the state of that database.

    
    In 4.0 an operator's ability to handle the failure of a single database is minimal, often requiring invasive fixes such as a full backup/drop/recreate cycle, or even restarting an instance.
    
    This is due, in part, to the system not providing users with the ability to retry failed operations, even if they believe the error to have been fixed, or otherwise transient.
    
    This PR adds the ability to retry commands by introducing a `last_updated` field in `Database` and `DeletedDatabase` nodes in the system database. These fields are updated **whenever** a `CREATE`,`START`,`STOP` or `DROP` command is executed against a database, regardless of whether that command will have no effect on the node's `state` field.
    
    The addition of this extra field means that our `SystemGraphDbmsOperator` can detect when a command is retried, by observing the transaction state. I.e. if transaction state only contains the setting of the `last_update` property for a given database, then the operator has retried putting the database in it's current state.
    
    Each instance is then able to check if that database is failed on itself. If it *is*, then the reconciler will retry the transitions in question and, if they succeed, dropped the failed status. 
    
    -------------------------------------
    
    An outline of current supported multi-db error-handling and the changes we plan to make in 4.1 can be found [here](https://docs.google.com/spreadsheets/d/1B49l0jqLTHmPgxmSXECFHm-ElS3OKU_wxGdE0hb5uN4/edit#gid=0).
- Exposing time elapsed since last leader message received as a metric.
- Allow setting global parallelism for raft components. Batching outbound raft messages, applying raft messages and raft timeout can now be globally controlled through config.
- Log ClusterId and MemberId in neo4j.log on cluster bootstrap
- When a core member in a neo4j causal cluster is shut down it will attempt to transfer any database leaderships that it has to other core members as part of the shutdown process. Although it is not guaranteed to succeed every time in general it should result in the leadership transferring more quickly than it would without this attempt.
- Prevent restore of a database if it already is bound to a cluster
- If no leader is found at startup, an election will be held immediately, which accelerates the startup of the cluster.

    
    The `causal_clustering.leader_election_timeout` is replaced with 4 new settings:
    * `causal_clustering.leader_failure_detection_window` (default is `20s-23s`): The time window within which the loss of the leader is detected and the first re-election attempt is held.
    * `causal_clustering.election_failure_detection_window` (default is `3s-6s`): The rate at which leader elections happen. Note that due to election conflicts it might take several attempts to find a leader.  
    * `causal_clustering.log_shipping_retry_timeout` (default is `5s`): Retry time for log shipping to followers after a stall
    * `causal_clustering.join_catch_up_max_lag` (default is `10s`): Maximum amount of lag accepted for a new follower during its attempt to update its data to match the rest of the cluster
    
    If the deprecated setting `causal_clustering.leader_election_timeout` is still present the value of `causal_clustering.leader_failure_detection_window` will be derived from it, but only if it not set too.
    
    The `*_failure_detection_window` settings are duration ranges, defined as two non-negative durations with a `-` between them. For example the range "between 5 seconds and 10 seconds" would be expressed as "`5s-10s`". The first duration cannot be longer than the second one. The window should be significantly larger than typical communication delays to make conflicts unlikely.

### Metrics

- Introducing a new global metric (same level as Bolt Server, JVM and Netty Server metrics) about the number of database operations in the instance. Six counters are exposed:

    * Number of database creations: `neo4j.db.operation.count.create`.
    * Number of database starts: `neo4j.db.operation.count.start`.
    * Number of database stops: `neo4j.db.operation.count.stop`.
    * Number of database drops: `neo4j.db.operation.count.drop`.
    * Number of failed operations: `neo4j.db.operation.count.failed`. For each database it counts only once. So if more operation (same or different) fail on the same database this counter will increase only once.
    * Number of recovered operations: `neo4j.db.operation.count.recovered`. This counter increases once the database leaves the failed state.
    
    From the numbers above it is possible to calculate, how many databases are started, stopped or in a failed state on a DBMS instance.

### Browser

- Enable database switching with `:use xx` in multi-statement command
- Fix errors in community edition
- Make neo4j-browser compatible with future versions of Neo4j
- Only show each database once in :dbs output
- Check if db exists before switching to it, throw if not
- Update neo4j-driver to 4.0.0

### Docker

- Replaced curl with wget in the entrypoint
- Add NEO4JLABS_PLUGINS  support for neosemantics (n10s) 
- removed docker specific configuration overrides incompatible with windows networking
- explicitly set neo4j uid and gid to 7474 in Docker

### Misc

- By default maven will now use scalac rather than zinc to compile scala code.
- Fix transaction handling of Neo4jJsonCodec in HTTP endpoint.

## 4.1.0-alpha01


### Kernel

- Fix race between index drop and checkpoint
- Indexes, constraints and schema patterns have more thorough descriptions in logs, exceptions and schema related procedures, example: `(:Label {property})` for a node schema or `-[:rel_type {property}]-` for relationship schema. Indexes and constraints: `Index( id=1, name='My index', type='UNIQUE BTREE', schema=(:Person {name,surname}), indexProvider='native-btree-1.0' )` and `Constraint( id=2, name='My constraint', type='UNIQUENESS', schema=(:Person {name, surname}), ownedIndex=1 )`.
