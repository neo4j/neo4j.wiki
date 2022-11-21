
## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Removing internal feature of custom lock manager selection, controlled by `internal.dbms.lock_manager`

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.
- Fix bug in `Expand(Into)` where we could fail to find existing relationships if the same node is expanded multiple times.
- Fix a bug where pressing ctrl+c in Cypher Shell would leave you in an infinite loop of `IOException: Input/Output error` errors.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids.
- Create a 'synonym' for each of the metric cluster.core. cluster.read_replica. with the correct naming cluster.raft. and cluster.store_copy.

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939
