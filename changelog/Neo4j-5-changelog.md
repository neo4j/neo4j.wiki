
## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API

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

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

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

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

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

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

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

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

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

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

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

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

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

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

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

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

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

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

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

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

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

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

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

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.
- Fix bug in `Expand(Into)` where we could fail to find existing relationships if the same node is expanded multiple times.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids.

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.
- Fix bug in `Expand(Into)` where we could fail to find existing relationships if the same node is expanded multiple times.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids.

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.
- Fix bug in `Expand(Into)` where we could fail to find existing relationships if the same node is expanded multiple times.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids.

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.
- Fix bug in `Expand(Into)` where we could fail to find existing relationships.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids.

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.
- Fix bug in `Expand(Into)` where we could fail to find existing relationships.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.
- Fix bug in `Expand(Into)` where we could fail to find existing relationships.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.
- Fix bug in `Expand(Into)` where we could fail to find existing relationships.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Docker

- Added debugging output to docker-entrypoint.sh which can be enabled by setting environment variable `NEO4J_DEBUG` to any value.

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.
- Fix bug in `Expand(Into)` where we could fail to find existing relationships.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.
- Fix bug in `Expand(Into)` where we could fail to find existing relationships.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.
- Fix bug in `Expand(Into)` where we could fail to find existing relationships.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.
- Fix bug in `Expand(Into)` where we could fail to find existing relationships.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Added DRYRUN option for server commands
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where a member in a two member raft group couldn't be drained since it was wrongly considered unsafe.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API
- Fixes an issue where stopping a database would block indefinitely if any of its still closing transactions would never complete.

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939

## 5.2.0-dev


### Kernel

- Changing the default value of 'dbms.memory.transaction.total.max' to …
- Fix edge case where active transactions metrics were inconsistently decremented on closing a transaction, which lead to `<prefix>.database.transaction.active_read` to potentially appear negative.
- Fixes possible crashes when using very small page cache sizes
- Adds additional types to `org.neo4j.graphdb.schema.ConstraintType` in the Core API

### Cypher

- The use of the same relationship variable for multiple variable length relationships, e.g. `MATCH ()-[r*]->(), ()-[r*]->()` is deprecated and will be removed in a future version
- Upgraded Apache Shiro from 1.9.1 to 1.10.0
- Fixes a bug in pipelined execution graph construction, that could cause some queries with UNION inside an updating subquery to fail with the message `Could not find downstream argumentStateBuffer with id ArgumentStateMapId(x)`.

### Clustering

- Fix bug where store copy failed to retry against certain remotes due to issues with address locking logic.
- Bug fix where the wrong artefact was chosen for databases with the same name but different database ids. 

    
    https://trello.com/c/mKMsIjhd

### Packaging

- Include a packaging information file under neo4j home

### Misc

- New function `graph.propertiesByName()` for retrieving properties of constituent graphs on composite databases.
- Fix bug with map projection in Fabric, where the value of the map projection is returned outside a subquery. Fixes github issue https://github.com/neo4j/neo4j/issues/12939
## 5.1.0


### Kernel

- Range seek indexed searches will not match NaN, consistent with non indexed range searches
- Improved performance for Text indexes using new default provider text-2.0.
- Ability to specify an analyzer in full-text queries.
- Fixes a bug that caused XML logging files not to be included in neo4j-admin server report.
- CSV header for incremental import tool can now specify the value type for IDs in its group using the option `id-type`, e.g: `id:ID(MyGroup){label:MyLabel, id-type: int}`

### Cypher

- Various security fixes

    
    This PR is structured to be read either commit by commit, or by looking at the overall diff.
    
    The source code change is a one-liner. The rest of the PR is adding tests which explore the current behaviour, and make sure this one-liner correctly protects from Path traversal vulnerabilities.
    
    **Please read below if you want to explore the PR commit by commit.**
    
    - 52ca2b078ca2bff9b889e59602841ec09c2e507f
    Adds about ~1000 tests which measure the current behaviour. Some of these tests highlight existing bugs, when this is the case there is a "TODO" comment. 
    
    - 88b492b544e375c1923c7dd86c33dcba3a699bb7
    Adds a few tests which measure the current behaviour. Some of these tests highlight existing bugs, when this is the case there is a "TODO" comment.
    
    - 225d316e8ffca3d5c4ffa98127fe0463af539974
    One-liner source code change, and fixes the incorrect tests results.
- Fix [issue](https://github.com/neo4j/neo4j/issues/12926) where performance regressed for queries with "impossible predicates"
- Update the list of valid timezones to include `Europe/Kyiv`, as per IANA 2020b.
- Fix bug where a user could change the database topology with incorrect privileges.
- Fix bug in pipelined runtime where some queries using AssertingMultiNodeIndexSeekOperator would fail incorrectly with `Merge did not find a matching node...`. For example in queries like `UNWIND [0,1] AS id MERGE (n:A:B {id: id})`, if there is a uniqueness constraint on the id property for both A and B labels.
- Fix bug in pipelined runtime where AssertingMultiNodeIndexSeekOperator failed to perform locking index seeks. This could lead to failures when running concurrent transactions in queries like `MERGE (n:A:B {id: x})` when we have a uniqueness constraint on id for both labels A and B.
- Fixed bug where `DROP DATABASE ... IF EXISTS` and `ALTER DATABASE ... IF EXISTS ...` could give `DatabaseNotFoundException` when there exists a remote database alias with the name.
- Fixed bug for having * and order by id in same RETURN clause
- Allow setting/modifying TOPOLOGY without specifying PRIMARY (keeping the default / previous value)
- Fix a bug where SHOW DATABASES may not include all servers for a database if the servers have the same value for  `server.bolt.advertised_address`
- Fix a bug with memory tracking in `CALL IN TRANSACTION` that could lead to an exception with the message "Expected non-negative long value ...".
- Fix bug where columns could be swapped for UNION queries.
- Fix a bug in pipelined runtime that can cause incorrect row ordering in queries that leverage order and contain an aggregation.

### Clustering

- Default database is created and allocated to initial members during dbms creation in a best effort way
- Add server-side routing support for read queries.
- Fix deadlock in RaftDrainingService area

### Browser

- Fix sysinfo depending on setting missing in 5.0
- Improve messaging around startup of newly created database
- fix northwind data not loading properly due to https redirect
- support connecting to cluster members missing default database

### Misc

- Fixes a memory leak issue when using the Transactional HTTP API (see: https://github.com/neo4j/neo4j/issues/12945)


## 5.0.0


### Kernel

- FULLTEXT indexes can include lists of strings.
- Disable io limiters only on global shutdown
- Introduces a faster variant of consistency check for relationship indexes.
- Remove neo4j based profilers.
- Change dbms.tx_state.memory_allocation to use ON_HEAP tx state by default
- Removes the deprecated `--check-label-scan-store`, `--check-relationship-type-scan-store` and `--check-property-owners` options from consistency checker.
- Pull Node::delete and Relationship::delete up into Entity
- Remove deprecated procedure: db.indexDetails. Replaced by `SHOW INDEXES YIELD *`.
- Remove deprecated procedure: db.schemaStatements. Replaced by `SHOW INDEXES YIELD *` and `SHOW CONSTRAINTS YIELD *`
- Removal of some deprecated code
- Remove redefinition of MaxInlineLevel
- Remove deprecated procedure: db.createIndex. Replaced by CREATE INDEX command.
- Remove deprecated procedure: `db.createUniquePropertyConstraint`. Replaced by `CREATE CONSTRAINT ... IS UNIQUE` command
- Remove deprecated procedure: db.createNodeKey. Replaced by CREATE CONSTRAINT ... IS NODE KEY command
- Fix bolt connections to respect dynamic setting of `dbms.transaction.timeout`
- Fixes a bug in index transaction state where nodes/relationships created/changed in the same transaction could sometimes be returned several times for queries using composite indexes.
- Fix false-positive "Potential direct memory leak"
- Do not select legacy `graph.db` as the default if present
- `neo4j-admin import` does not accept any existing database (even empty ones). Supply `--force` to remove any files prior to import
- CSV Import: add support for array data types `point[]`, `date[]`, `time[]`, `datetime[]`, `localtime[]`, `localdatetime[]`, `duration[]`
- Fixes an issue where under very specific circumstances an upgraded database could get into a state where it had a chance to assign non-unique transaction IDs to committing transactions
- Fixes an importer issue where looking up an ID where there were multiple equal in different groups may result in ArrayIndexOutOfBoundsException.
- Remove support for `US/Pacific-New` timezone. Existing values that use unsupported timezone will be interpreted as `US/Pacific`.
- DatabaseTransactionEventListeners calls afterCommit/Rollback on all
- Update Log4j to 2.15.0 to address CVE-2021-44228
- Update Log4j to 2.16.0 CVE-2021-45046
- Breaking change: Stop shading log4j and update the public logging API
- Close kernel transaction on periodic transaction context commit
- Fixes an issue in importer where large node IDs from CSV source that were additionally stored as node property may sometimes end up with the wrong value.
- Fix an issue where ExpandInto can call get degrees on a dense node when DENY privileges are present. This causes a large amount of unnecessary permissions checks to occur.
- - Points are now incomparable, i.e. `x < point` and `x > point` evaluates to `NULL` for all `x`. For range seek queries please use `point.withingBBox` instead

    - Fix so that we get consistent results for range queries on durations regardless if there is an index or not.
    - Fix inconsistent behaviour: `duration < duration` and `point < point` evaluates to `NULL` instead of `FALSE`
- Add isAvailable() to GraphDatabaseService
- Restrict Node::getRelationships return types such that its resource can be released
- Extend ResourceIterable such that it can release its resource
- Remove obsolete NeoStoreCommand
- Adds "element ID" accessors to the neo4j embedded java API:

     - `Node#getElementId()` and `Relationship#getElementId()`
     - `Transaction#getNodeByElementId(String)` and `Transaction#getRelationshipByElementId(String)`
    Element IDs are references to entities that, in addition to the internal entity ID, contains information about which database it belongs to.
- Update relationship index schema syntax in logs and exception messages to align with cypher syntax i.e `-[:REL {prop1, prop2}]-` becomes `()-[:REL {prop1, prop2}]-()`
- Reduces memory overhead of temporarily buffered deleted internal record IDs
- Ensure resources closed when using ResourceIterables and ResourceIterators
- Remove lucene+native-3.0 index provider. It is replaced by TEXT, RANGE and POINT indexes.
- Fixes an issue cleaning up registered metrics after a failure to start a database, preventing it from being start after that point within the same dbms session.
- Remove legacy dbms.directories.tx_log setting
- Remove `dbms.index.default_schema_provider` setting and associated `SchemaIndex` enum. Index provider can be selected through the `OPTIONS` clause for `CREATE INDEX/CONSTRAINT`
- Fixes a bug in `neo4j-admin report` command where using the `heap` classifier would make the command fail with `Error: Failed to write heapdump.hprof`
- `CREATE DATABASE` accepts `storeFormat` in `OPTIONS` clause. The option controls the store format of a newly created database, if using the command to connect a loaded database the option will have no effect.
- Remove support for the `USING PERIODIC COMMIT` query hint. The recommended replacement is `CALL {...} IN TRANSACTIONS`
- Removed the following deprecated procedures (replaced by `SHOW TRANSACTIONS` and `TERMINATE TRANSACTIONS`):

    
    - `dbms.listTransactions()`
    - `dbms.killTransaction(<tx-id>)`
    - `dbms.killTransactions(<tx-ids>)`
    - `dbms.listQueries()`
    - `dbms.killQuery(<query-id>)`
    - `dbms.killQueries(<query-ids>)`
- Much faster rebuild of relationship group degrees store

    
    cherry-picks: #14613
- Update PublicApi so that PathExpander returns ResourceIterable
- `neo4j-admin import` respects `dbms.logs.debug.format` setting
- Update classification of Terminated and LockAcquisitionTimeout status codes
- Always attempt to create database constraints in system graph during upgrade.
- Escape character in config path parsing are now ignored. E.g setting `dbms.directories.data=\test dir\`, the `\t` is no longer interpreted as a tab character. Mostly relevant for paths on Windows
- Advertised address settings will no longer inherit port from its corresponding listen address setting when unspecified. Instead default value for each affected setting will be used.
- The old parameter `dbms.config.strict_validation`, which was false by default, has been replaced by `server.config.strict_validation.enabled`, which is true by default
- Removes `dbms.allow_upgrade` and `dbms.record_format` settings. Changes to the store that used to be triggered by setting `dbms.allow_upgrade=true` are now classified as either store upgrades or store migrations. Store upgrades (small, constant time changes) are done automatically on start up and store migrations must be done with the new `migrate-store` admin command.

    `dbms.record_format` had two usages. First as the format used for newly created databases, that has been replaced by the `db.format`. Secondly as the format to use when upgrading the database, changing format family is classified as a migration and can now be done using the `migrate-store` admin command.
- Remove BTREE index type. BTREE is replaced by RANGE, TEXT and/or POINT indexes. Make sure to replace or remove any BTREE indexes and constraints backed by BTREE indexes before migrating to 5.0. See the migration guide for more information.
- Strict config validation (managed by `server.config.strict_validation.enabled`) no longer allows settings to be declared multiple times in `neo4j.conf`, with the exception of `server.jvm.additional`.
- Core API blocked from creating composite point indexes. Only single-property point indexes are supported
- Closing relevant CSV metrics writers when database is shut down
- Fixes a bug in import to `high_limit` format where an interrupted import could fail on being resumed with `Illegal secondary record reference`
- The type of `<prefix>.vm.pause_time` metric is changed from gauge to counter.
- Consistency checker now checks id files for nodes, relationships and properties. Any used record with id up for reuse will result in a report: `The referenced record is in use but the id is up for reuse in the id file.`
- Fixes a bug where nodes not having the required property for a node key constraint could be created during the creation of the constraint. They would silently violate the constraint and leave the database with a non-fulfilled node key constraint
- Setting namespaces validation 
- The `DbmsInfo` class accessible through the `org.neo4j.kernel.extension.context.ExtensionContext` does not contain the `OperationalMode` (core, read replica, single) anymore. Extension users can resolve the dependency to `HostedOnMode` if they want to find the allocation mode of a database at a particular instance.
- Update `org.neo4j.kernel.impl.coreapi.schema.PropertyConstraintDefinition#toString` to output the latest Cypher syntax for constraint creation.
- Update javadoc for IndexDefinition to not assume how index was originally created. Nothing has changed in terms of implementation.
- Changes to output from `IndexDefinition#toString`. "UNIQUE" and "TOKEN" is not included in description of "type" anymore. Type will be only LOOKUP, FULLTEXT, RANGE, TEXT or POINT.
- New index types 'RANGE' and 'POINT' are now fully supported. 'RANGE' indexes support exact lookup and range type queries over all value types and is very similar to the removed 'BTREE' type. 'POINT' indexes support bounding box queries and exact lookup for point values. See documentation for more information.
- Introducing `dbms.checkConfigValue(setting, value)` (enterprise,admin) prodcedure for checking if a given value is valid for provided setting. Extending existing procedure `dbms.listConfig` result with additional information
- code review and more accurate documentation of the Traversal API

    
    documentation: https://github.com/neo4j/docs-java-reference/pull/39
- Clean usage of deprecated dbms.read_only in default neo4j.conf files.
- Move `systemdb.secrets.*` settings into `dbms.security.*`.
- More user-friendly exceptions when entities not found by elementId.
- Fixes a bug where some transaction objects could be leaked instead of being released properly.
- Remove deprecated procedures: db.indexes and db.constraints
- Greatly improves worst-case performance of scanning for deleted IDs to be reused for new records
- Changing the default transaction log retention from 7 days down to 2 days. Controlled by setting `db.tx_log.rotation.retention_policy`
- Make metrics namespaces mandatory.
- Jvm additional setting should not split inside quoted values
- Fixing an issue where 'CALL { ... } IN TRANSACTIONS' could leak inner transactions when the outer transaction was terminated during execution, e.g by timeout
- Update Coordinate class to expose coordinates as array of primitives instead of list of objects
- Renaming `Neostore records` header in diagnostics logging to `Metadata`
- Removal of dbms.allow_single_automatic_upgrade setting
- Fix node degree calculation when relationships are removed in the same transaction

### Cypher

- Allow underscore between digits in number literals.
- add support for WHERE clauses inside relationship patterns
- Bug fix: Neo4j now also accepts datetime expressions including an offset of times immediately after switching from summer time to winter time.
- update to driver version 4.4.0

    
    cherry-picks: #13017
- Fix bug in cypher shell where it would fail to start in windows.
- update to driver version 4.4.1
- Fix unnecessary `Eager` planned between `MATCH` and `MERGE` on different labels.
- Fix bug where planner would fail to find a sorted plan to fulfil order on two variables including aggregation, which would result in issuing an "Expected a sorted plan" error.
- Remove deprecated security procedures:

    * dbms.security.createUser. Replaced by CREATE USER
    * dbms.security.deleteUser. Replaced by DROP USER
    * dbms.security.suspendUser. Replaced by ALTER USER
    * dbms.security.activateUser. Replaced by ALTER USER
    * dbms.security.changeUserPassword. Replaced by ALTER USER
    * dbms.security.changePassword. Replaced by ALTER CURRENT USER SET PASSWORD
    * dbms.security.createRole. Replaced by CREATE ROLE
    * dbms.security.deleteRole. Replaced by DROP ROLE
    * dbms.security.addRoleToUser. Replaced by GRANT ROLE
    * dbms.security.removeRoleFromUser. Replaced by REVOKE ROLE
    * dbms.security.listUsers. Replaced by SHOW USERS
    * dbms.security.listRolesForUser. Replaced by SHOW USER
    * dbms.security.listRoles. Replaced by SHOW ROLES
    * dbms.security.listUsersForRole. Replaced by SHOW ROLES WITH USERS
- Upgrade to Scala 2.13
- Neo4j now utilises range indexes when planning queries.
- The function `distance` has been been replaced by `point.distance`
- Removed the commands for dropping indexes and constraints by schema.

    + `DROP INDEX ON :Label(prop)` - Replaced by `DROP INDEX name`.
    + `DROP CONSTRAINT ON (node:Label) ASSERT (node.prop1,node.prop2) IS NODE KEY` - Replaced by `DROP CONSTRAINT name`.
    + `DROP CONSTRAINT ON (node:Label) ASSERT node.prop IS UNIQUE` - Replaced by `DROP CONSTRAINT name`.
    + `DROP CONSTRAINT ON (node:Label) ASSERT EXISTS (node.prop)` - Replaced by `DROP CONSTRAINT name`.
    + `DROP CONSTRAINT ON ()-[r:R]-() ASSERT EXISTS (r.prop)` - Replaced by `DROP CONSTRAINT name`.
- Fixed a bug where using values returned from a procedure would cause a type error like `Type mismatch: expected Float, Integer or Duration but was Number`.
- Removed the `BRIEF`, `VERBOSE` and `EXISTS` keywords for `SHOW INDEXES` and `SHOW CONSTRAINTS`.

    + `SHOW INDEXES BRIEF` - Replaced by `SHOW INDEXES`.
    + `SHOW INDEXES VERBOSE` - Replaced by `SHOW INDEXES YIELD *`.
    + `SHOW CONSTRAINTS BRIEF` - Replaced by `SHOW CONSTRAINTS`.
    + `SHOW CONSTRAINTS VERBOSE` - Replaced by `SHOW CONSTRAINTS YIELD *`.
    + `SHOW EXISTS CONSTRAINTS` - Replaced by `SHOW EXIST CONSTRAINTS`.
    + `SHOW NODE EXISTS CONSTRAINTS` - Replaced by `SHOW NODE EXIST CONSTRAINTS`.
    + `SHOW RELATIONSHIP EXISTS CONSTRAINTS` - Replaced by `SHOW RELATIONSHIP EXIST CONSTRAINTS`.
- Fixes exception "org.neo4j.exceptions.CypherTypeException: Property values can only be of primitive types or arrays thereof" thrown when concatenating a list with an empty list.
- Auto completion of commands in Cypher Shell.
- Fix a bug where, in rare cases, matching with an optional match on the same thing as a preceding match would fail during planning.
- Update to driver version 4.4.2
- Fix a bug in the heap memory tracking of intermediate results in the pipelined runtime, that could lead to underestimation of the heap usage for certain queries, and potentially trigger JVM out-of-memory errors for queries consuming too much memory.
- Fix a bug where, in rare cases, reusing a variable that had previously been used as a path variable would fail during planning.
- Fix a bug where errors could be masked when using `IS NULL` or `IS NOT NULL`
- Fix a bug that could trigger a null pointer exception in the slotted and pipelined runtimes for certain query plans where an `OPTIONAL MATCH` with a predicate containing `OR` was planned with a `Union` operator.
- During a rolling upgrade from 4.1 or earlier, roles don't have the privilege required to execute UDFs.

    These privileges are added to the PUBLIC role after the upgrade is done, but not during compatibility mode.
    
    This is the error when trying to execute a UDF:
    
    ```
    Executing a user defined function is not allowed for user 'XXX' with roles [PUBLIC, architect].
    ```
    
    This privilege is now in the list of temporary privileges which take effect during upgrades.
- Improved performance of queries containing `UNWIND` and `CALL IN TRANSACTIONS`
- Fix a memory leak of the runtime transactional context into the query plan cache
- Support new syntax for expressing node labels. New operators include:

    
    * `&`: logical `AND`
    * `|`: logical `OR`
    * `!`: logical `NOT`
    * `%`: A "wildcard", meaning "any label" (in Cypher this translates to `size(labels(n)) > 0`
    
    Operators can be combined to form assertions on node labels in `MATCH` clauses, e.g. `MATCH (n:A|(B&!C))`.
- Implied grouping keys are no longer supported. Only expressions that do not contain aggregations are grouping keys.
- "Expose driver logs in Cypher Shell, with the new `--log` parameter and `:log` command.
- Patterns like `CREATE (a {prop:7})-[r:R {prop: a.prop}]->(b)` where a variable introduced in the pattern is also referenced from the same pattern are no longer supported.
- If a query was accessing values via the index (`prop[...]`), the planner would always assume that these were dynamic properties. and plan an `Eager` operator if there may have been a read-write-conflict. This is now changed if the index access is using literals like `prop[0]` or `prop['key']`.
- The deprecated `ON DEFAULT GRAPH` and `ON DEFAULT DATABASE` syntax for privileges are no longer supported, use `ON HOME GRAPH` and `ON HOME DATABASE` instead.
- Fix bug in aggregations with LIMIT where query would fail with an array copy out of bounds error.
- Represent empty column headers with empty string in `LOAD CSV`.
- Removal of the old parboiled parser for Cypher. This has been fully replaced by the new Javacc parser.
- Support for impersonation in Cypher Shell.
- Fixed issue where query analysis and planning was not terminated when transaction was terminated.
- Removed the procedures for creating and dropping fulltext indexes.

    + `db.index.fulltext.createNodeIndex()` - Replaced by `CREATE FULLTEXT INDEX ...`.
    + `db.index.fulltext.createRelationshipIndex()` - Replaced by `CREATE FULLTEXT INDEX ...`.
    + `db.index.fulltext.drop()` - Replaced by `DROP INDEX ...`.
- Removed the deprecated syntax for creating indexes and constraints.

    + `CREATE INDEX ON :Label(prop)` - Replaced by `CREATE INDEX [name] FOR (node:Label) ON (node.prop)`.
    + `CREATE CONSTRAINT ON (node:Label) ASSERT (node.prop1,node.prop2) IS NODE KEY` - Replaced by `CREATE CONSTRAINT [name] FOR (node:Label) REQUIRE (node.prop1,node.prop2) IS NODE KEY`.
    + `CREATE CONSTRAINT ON (node:Label) ASSERT node.prop IS UNIQUE` - Replaced by `CREATE CONSTRAINT [name] FOR (node:Label) REQUIRE node.prop IS UNIQUE`.
    + `CREATE CONSTRAINT ON (node:Label) ASSERT EXISTS (node.prop)` - Replaced by `CREATE CONSTRAINT [name] FOR (node:Label) REQUIRE node.prop IS NOT NULL`.
    + `CREATE CONSTRAINT ON (node:Label) ASSERT node.prop IS NOT NULL` - Replaced by `CREATE CONSTRAINT [name] FOR (node:Label) REQUIRE node.prop IS NOT NULL`.
    + `CREATE CONSTRAINT ON ()-[r:R]-() ASSERT EXISTS (r.prop)` - Replaced by `CREATE CONSTRAINT [name] FOR ()-[r:R]-() REQUIRE r.prop IS NOT NULL`.
    + `CREATE CONSTRAINT ON ()-[r:R]-() ASSERT r.prop IS NOT NULL` - Replaced by `CREATE CONSTRAINT [name] FOR ()-[r:R]-() REQUIRE r.prop IS NOT NULL`.
- Fixed a bug where matching on the same variable multiple times would trigger an exception during planning or produce incorrect results.
- SHOW PRIVILEGES will now display the home database as 'HOME' instead of 'DEFAULT'
- Fix bug where you could get an error message like `Cannot put key x before first key y`, for example in queries using `SelectOrSemiApply` or `ConditionalApply` and `Limit`.
- Faster execution of queries of the form  `MATCH (n)-[*..5]->(m) RETURN DISTINCT m`, that is queries where you are only interested in the distinct end-nodes of a pattern and do not require all relationships to be traversed.
- Fix cache properties invalidation when row does not match the predicate in optional expand
- Fix a rare bug where the output rows of some queries would be unordered, even though an `ORDER BY` had been correctly placed, see: https://github.com/neo4j/neo4j/issues/12840
- Fix bug where range index seeks of array types always returns empty result. For example in queries like `MATCH (n:Node) WHERE n.indexedProperty > [0] RETURN n;`.
- The aliases column in SHOW DATABASES should be CTList(CTString) 
- Fix error of the kind arraycopy: last source index 1 out of bounds for long[0]

    which could occur when a CartesianProduct was planned under a NestedPlanExpression in
    pipelined runtime.
- Fixed an error due to which very particular queries with the same predicate on both sides of an `OR` expression could not be planned.
- Pattern expressions for checking existence are no longer supported, except for use in `WHERE` clauses. Use a pattern comprehension instead.
- Use lists that are stored in properties as input to toIntegerList,  Github issue: opencypher/opencypher#526
- Fix an issue with user-defined aggregation functions where the result-method could sometimes be called twice on the same row (incorrectly assuming the implementation to be idempotent)
- Remove support for existence check of properties using `exists()`. The syntax `exists(property)` has been replaced by `property IS NOT NULL`.
- Add ability to yield and filter the output from `TERMINATE TRANSACTIONS`. This will not affect what is terminated, only what is returned afterwards. `TERMINATE TRANSACTIONS` does not allow just filtering without `YIELD`, so `TERMINATE TRANSACTION 'txId' WHERE message <> 'Transaction terminated.'` is not valid but `TERMINATE TRANSACTION 'txId' YIELD * WHERE message <> 'Transaction terminated.'` is.
- Usages of GetDegree wasn't obvious in the plan description. Now instead

    of `size([pattern])` usages of GetDegree will be rendered with `getDegree([pattern])`.
- Update driver to 4.4.5
- Unaliased expressions are no longer supported in subquery `RETURN` clause. Use `RETURN <expression> AS name`.
- Updated the output column set for `SHOW TRANSACTIONS`. Removed column `allocatedBytes` as it was not tracked. Added columns `currentQueryStartTime`, `currentQueryStatus`, `currentQueryActiveLockCount`, `currentQueryElapsedTime`, `currentQueryCpuTime`, `currentQueryWaitTime`, `currentQueryIdleTime`, `currentQueryAllocatedBytes`, `currentQueryPageHits`, and `currentQueryPageFaults` for the current query in the transaction (previously part of `dbms.listQueries`).
- Cypher now supports relationship type expressions like `MATCH ()-[r:!A&!B]->()`.
- Before this change, pattern expressions in boolean contexts were marked as deprecated. This deprecation was removed.
- Fixed bug where eagerness was handled incorrectly for overlaps in labels for predicates.
- A new function that returns wether a value is or is not a NaN value
- Decouple the `EXECUTE` and `EXECUTE BOOSTED` privileges to remove the implicit `EXECUTE` from the `EXECUTE BOOSTED` privilege.
- Add new operator `Trail` used for solving quantified graph patterns.
- Add columns creationTime, lastStopTime, lastStopTime to the column set for SHOW DATABASES.
- Introduced the COUNT{} expression to replace the deprecated uses of size() with a relationship pattern
- The octal syntax `0123` and hexadecimal syntax `0X123` is no longer supported. Use `0o123` and `0x123` instead.
- discontinue support for remaining patterns with repeated relationship variables such as `MATCH ()-[r]-()

    RETURN [ ()-[r]-()-[r]-() | r ] AS rs`
- Discontinue support of coercion of list to boolean such as `WHERE [1, 2, 3]`. Please use `NOT isEmpty(...)` instead.
- Fixed `Comparison method violates its general contract` error during planning.
- The commands `SHOW TRANSACTIONS` and `TERMINATE TRANSACTIONS` can now be used together in a single query. For example, terminating all of `Alice` transactions: 

    ```
    SHOW TRANSACTIONS YIELD transactionId AS txId, username AS user
      WHERE user = 'Alice'
    TERMINATE TRANSACTION txId YIELD message
    RETURN txId, message
    ```
- Github issue: neo4j/neo4j#12887, fix an issue with `ltrim`, `rtrim`, and `trim`.
- Fix potential `Expected as string value 'substring', but got NO_VALUE'`

    error when the output of `reduce` is used as input to another function.
- New surface to administer fabric databases, now named â€œCOMPOSITE DATABASESâ€. Configuration settings have been removed and Composite Databases are now administered via Cypher commands.
- Fixed rare bug where self reference in equality (Â´WHERE n:L AND n.p = (n.p = n.p)Â´) caused stackoverflow error.
- slotted runtime is now the new default community runtime.
- Remove dbms.security.oidc.\<provider\>.redirect_uri setting which has been deprecated and is no longer required.
- Removed the ability to change Cypher Versions by prepending queries with "CYPHER X.Y" or using the config setting "cypher.default_language_version".
- Enable use of environment variable `NEO4J_ADDRESS` to specify connection address in Cypher Shell.
- Updated output columns for `SHOW INDEXES` and `SHOW CONSTRAINTS`:

    - Removed `uniqueness` column from `SHOW INDEXES`.
    - Added column `owningConstraint` (string) to `SHOW INDEXES`, giving the name of the connected constraint (or null when the index does not belong to any constraint).
    - Changed column `ownedIndexId` (long) to `ownedIndex` (string) for `SHOW CONSTRAINTS`, giving the name of the backing index (or null when not index backed).
- Adds `DEALLOCATE DATABASES FOR SERVER`, `DROP SERVER`, and `SHOW SERVERS` commands for managing server instances.
- null values will now match the ELSE clause in CASE expressions
- Fix bug in Reduce Expressions and List comprehensions hiding variables that should be in scope https://github.com/neo4j/neo4j/issues/12868
- Logical plans where the same variable is introduced in multiple leaves can cause trouble with inserting eager, which might make the query end up with incorrect results. Before this fix we assumed that a variable was stable as long as it was stable on one leaf. Fix: A variable should be considered unstable if it is both unstable and stable. Fixes github issue https://github.com/neo4j/neo4j/issues/12878
- Deprecate the use of nodes/relationships on the RHS of a Set Clause e.g `MATCH (n)-[r:REL]->(m) SET n=r` should now be `MATCH (n)-[r:REL]->(m) SET n=properties(r)`
- Upgrade Apache Shiro from `1.8.0` to `1.9.1`. This version includes fixes for `CVE-2022-32532`.
- Add new operators, DirectedAllRelationshipsScan and UndirectedAllRelationshipScan to Cypher.

    
    Benchmarks:
    -  ![#c5f015](https://via.placeholder.com/15/c5f015/c5f015.png) 2.12x [generatedmusicdata_read Q35](https://benchmarking.neo4j.today/?tab=benchmarksOverview&benchmarkGroup=macro%2520%253A%2520generatedmusicdata_read&neo4jVersion=5.0.0-dev&neo4jVersion=pontusmelke%25205.0-all-rel-scan%2520pontus.melke&timestamp=1658296971870&benchmark=Q35_%28deployment%2CEMBEDDED%29_%28execution_mode%2CEXECUTE%29_%28host%2Cm5d.large%29_%28planner%2CDEFAULT%29_%28runtime%2CDEFAULT%29_%28mode%2CLATENCY%29)
    -  ![#c5f015](https://via.placeholder.com/15/c5f015/c5f015.png) 3.11x [musicbrainz Q25](https://benchmarking.neo4j.today/?tab=benchmarksOverview&benchmarkGroup=macro%2520%253A%2520musicbrainz&timestamp=1658312900692&neo4jVersion=5.0.0-dev&neo4jVersion=pontusmelke%25205.0-all-rel-scan%2520pontus.melke&benchmark=Q25_%2528deployment%252CEMBEDDED%2529_%2528execution_mode%252CEXECUTE%2529_%2528host%252Cm5d.2xlarge%2529_%2528planner%252CDEFAULT%2529_%2528runtime%252CDEFAULT%2529_%2528mode%252CLATENCY%2529) 
    - no regressions, there aren't many queries where this would be a candidate though. Typically queries use a relationship type and a RelationshipTypeScan should in those cases be more efficient.
- Fix a bug where SHOW TRANSACTIONS would fail when transaction metadata contains types that cannot be serialised to a property (e.g. List)
- Fix bug with undirected relationship scans and self-loops
- Fix overflow in resource manager. Users could get errors like java.lang.IllegalArgumentException: Expected positive long value, got -8589934576 because of an overflow when trying to grow the number of tracked resources.
- Add store column to SHOW DATABASES output
- Disconnect driver session on exit in Cypher Shell.
- It is not allowed to in one clause mix label expressions containing non-GPM symbols such as ':' together with GPM-specific symbols such as '(', ')', '&', '!'.
- Add parameter `--uri` and environmental variable `NEO4J_URI` as alternative ways to specify connection address.
- fix issue where ExpandInto could return the wrong result
- All notifications should have classification `ClientNotification`. In this PR we fix some of the current notifications which had severity `ClientError` or `DatabaseError `.
- introduce Infinity, Inf and NaN as Float literals
- When debug logging is enabled, LdapRealm can attempt to directly log

    Neo4jPrincipal objects resulting in logging like
    org.neo4j.server.security.auth.Neo4jPrincipal@f1d6260f. Fix it to log the username as expected.
- Adds `ENABLE SERVER` command for managing servers.
- Updates severity on some of the existing notifications. Also, updates status code accordingly (removing `Warning` from the name if it now has severity `Information`)
- Deprecate `runtime=interpreted`
- Don't throw when seeking the index for values that cannot be indexed.
- The deprecated username field has been removed from the security and query logs.
- Adds `RENAME SERVER` command for managing servers
- Adds TOPOLOGY option to CREATE and ALTER DATABASE to specify desired count or primary and secondary servers per database.
- Adds `REALLOCATE DATABASES` and `ALTER SERVER` command for managing servers

### Clustering

- Fixes an issue with token creation (labels, property keys and relationship types) in clustering where internal IDs of created tokens may not be unique, i.e. multiple members could end up creating tokens with the same internal IDs.
- dbms startup is now asynchronous, which mean that after system database is started the bolt port opens, and other databases start asynchronously and may not be available immediately.
- Track size of log entries to avoid prefetch buffer exceeding memory constraints.
- Remove requirement to have multi-DC licence to access multi-DC features.

    
    Ticket: https://trello.com/c/ECvnAxM4

### Packaging

- Neo4j and cypher-shell deb installers' dependencies changed to be compatible with Oracle java 17.

    * Can no longer use headless JRE due to a circular dependency bug in OpenJDK17 on Ubuntu 18.04
- cypher-shell java 17 dependency changed to non-headless jre to be compatible with zulu java
- Fully removed init.d support for 5.0 in the rpm and deb packages. Users must use `systemctl` and the neo4j.service file installed by the packages. For example `sudo systemctl start neo4j`.

### Security

- Update `jackson-databind` from `2.13.1` to `2.13.2.2` (and thus also `com.fasterxml.jackson.*` from `2.13.1` to `2.13.2`), to address [CVE-2020-36518](https://nvd.nist.gov/vuln/detail/CVE-2020-36518)
- Upgraded jetty to v9.4.48 in order to mitigate CVE-2022-2047 and CVE-2022-2048

### Browser

- Touch up guides âœ¨stylingâœ¨
- Fix cluster detection on neo4j 4.3+
- Fix bug with incorrect version number & add git hash to overview in stand-alone deployment
- Zoom to cursor on scroll in visualization
- Make sure editor displays full database name
- Zoom graph to fit after initial visualization animation
- Clear credentials in connection form on disconnect
- Update :help articles on INDEX & CONSTRAINT
- Fix credential timeout without initial user interaction
- Fix links not being blue and not being highlighted in the sidebar

### Misc

- Remove Legacy HTTP API (where endpoints begin with `/db/data/transaction/`). Please use the endpoints that include the database name (e.g. `/db/neo4j/tx/commit`).