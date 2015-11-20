For Neo4j 3.0 and later versions, the changelog is no longer split between the editions.
Instead, if a change is edition-specific, this will be reflected by a subbullet in the changelog statement.

###3.0.0-M01
######Not yet released

Cypher:
* Improved performance for counting queries by utilizing the counts store
  * [#5506](https://github.com/neo4j/neo4j/pull/5506)
* The cost-based planner can now plan for `SET` with labels
  * [#5700](https://github.com/neo4j/neo4j/pull/5700)
* The cost-based planner can now plan for `REMOVE` with labels
  * [#5740](https://github.com/neo4j/neo4j/pull/5740)
* The cost-based planner can now plan for `CREATE` nodes and relationships
  * [#5593](https://github.com/neo4j/neo4j/pull/5593)
* The cost-based planner can now plan for `DELETE` and `DETACH DELETE`
  * [#5678](https://github.com/neo4j/neo4j/pull/5678)
  * [#5534](https://github.com/neo4j/neo4j/pull/5534)
* Replanning counts are now exposed through the `metrics` plugin
  * [#5717](https://github.com/neo4j/neo4j/pull/5717)
* Fixes #5432 -- `percentileCont` and `percentileDisc` accepts bad arguments
  * [#5701](https://github.com/neo4j/neo4j/pull/5701)
* The slow query logging now also logs parameter values
  * [#5747](https://github.com/neo4j/neo4j/pull/5747)
* Removes eagerness from query execution plans in cases where it is not necessary
* `HAS` is no longer supported
  * [#5816](https://github.com/neo4j/neo4j/pull/5816)
* Fixes #5742 - problems with `DELETE`
  * [#5810](https://github.com/neo4j/neo4j/pull/5810)
* Fixes #5714 - compiling queries scales exponentially
  * [#5821](https://github.com/neo4j/neo4j/pull/5821)
* Spatial functions `point()` and `distance()` are now supported
  * [#5520](https://github.com/neo4j/neo4j/pull/5520)

Desktop:
* Updated to use JRE 1.8.0_60

Server & Drivers:
* Introduction of Bolt binary protocol, available by default on port 7687. This protocol, along with the new drivers, provide a brand new surface for Cypher execution, with a more equal experience across languages.
  * For full details, see http://alpha.neohq.net/
* First release of Java driver (Python and JS drivers to follow shortly)