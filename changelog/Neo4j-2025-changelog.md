
## 2025.01.0


### Kernel

- Change debug.log to JSON format by default
- Changes `server.logs.config` and `server.logs.user.config` settings to depend on the provided path for the `conf` directory instead of having the `conf` directory encoded in the default values. This fixes a bug where these settings would not respect any none-default configuration directory location.
- Update the concurrency of S3 downloads to factor in the number of cores available on the machine
- The admin commands will now write exception information to a neo4j-admin-exception-trace-DATETIME.log file in the logs folder even if verbose is not enabled. The path to the file is included in the console output.
- Fixes an issue where dense relationships could be indexed twice. However, this wouldn't produce any functionally error, but could be observable when running consistency check for a database having any Lucene indexes for relationships.
- All enterprise database are now recreated when restarted after being stopped by the dbms.
- Fix warning message around usage of Java Compressed Ordinary Object Pointers and heaps in the range of 32-48G
- Update metrics exporter library
- Change config charset from ISO_8859_1 to UTF-8
- Remove deprecated setting "db.logs.query.annotation_data_as_json_enabled". All annotation data is now formatted as JSON by default.
- New default values. "db.tx_log.rotation.retention_policy=2 days 2G" and "server.metrics.csv.rotation.compression=zip"
- Moved log file created by the import admin command to be in a separate file (neo4j-admin-import-DATETIME.log in log folder) rather than using the server debug.log, which can clash with server logging.
- Fixes an issue removing the last property from a dense relationship, if that property was indexed. Recovery, or clustered apply of that operation would fail.
- Fixed an issue with DDL, which is not transaction safe
- Added two new metrics `neo4j.dbms.vm.cpu_load.system` and `neo4j.dbms.vm.cpu_load.process` exposing equivalent JVM metrics for CPU usage.
- Update `neo4j-admin server report` command to filter metrics by database when `--database` option is used.
- Updating the importer's schema command parsing so that variables only apply to each schema command
- Renaming Neo4j entry points from CommunityEntryPoint/EnterpriseEntryPoint to Neo4jCommunity/Neo4jEnterprise
- Always create index with default index provider. Index providers don't control the behaviour of an index anymore (since 5.0), and the latest one is always the correct one to use.
- Remove off heap transaction state

### Cypher

- Cypher planner: improve cardinality estimation by infering labels based on relationship types.

    To configure it, see the [dbms.cypher.infer_schema_parts](https://neo4j.com/docs/operations-manual/5/configuration/configuration-settings/#config_dbms.cypher.infer_schema_parts) setting or the [inferSchemaParts](https://neo4j.com/docs/cypher-manual/5/planning-and-tuning/query-tuning/#cypher-infer-schema-parts) query option.
- Cypher planner: remove the eagerness analysis logic based on intermediate representation as it was replace by the newer one based on logical plans.

    The undocumented setting `cypher_eager_analysis_implementation` is deleted.
    The cypher query option `CYPHER eagerAnalyzer=[ir | lp]` now raises a deprecation warning. It is a no-op. The planner will only ever use the logical plan based implementation regardless of the option provided.
- Fixes a bug where in certain cases  where the collect function wasn't preserving the order defined in the previous query clause in the parallel runtime.
- In Cypher 25, administration commands using `WAIT` will return the cluster state as notifications instead of as a result.
- GQLSTATUS 42NA7 is now used as a cause of GQLSTATUS 42002, instead of being used as a top-level error.
- Allow parameters in `SHORTEST k`, `SHORTEST k GROUPS` and `ANY k` path selectors.
- When creating a database via seed from URI it can now be restored up to a transaction id or transaction date.
- Include query language version in query log.
- We have relaxed the naming rules for databases slightly so they may now start with a digit.

### Clustering

- Deprecate `neo4j-admin database aggregate-backup` in favor of `neo4j-admin backup aggregate`.
- Enable hostname verification by default.
- Decrease the time it takes to deallocate servers that are hosting many databases by allowing leaders to make themself non-voters in the membership set.
- Introduction of `dbms.quarantineDatabase` procedure for lifting database quarantine throughout the DBMS.
- Remove option to set GZIP as compression algorithm for cluster ports

### Security

- Introduces immutable roles, which are roles which cannot be dropped, created or renamed. Immutable roles can only be made up of immutable privileges.

### Browser

- Adding support for the calendar versioning
- Adding GQL compliant errors and notifications to Browser

### Misc

- Upgrade to Jetty 12
- Introduce Bolt 5.8
