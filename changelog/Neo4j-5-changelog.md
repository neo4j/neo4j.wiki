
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
