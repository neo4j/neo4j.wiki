NOTE: All 3.1.x versions and milestones require java 8
###3.1.0-M02

######Not yet released

Cypher:
* Miscellaneous improvements to LOAD CSV

Packaging:
* Set a default max number of open files in `/etc/default/neo4j` [#7095](https://github.com/neo4j/neo4j/pull/7095) [#7111](https://github.com/neo4j/neo4j/pull/7111)

Bug fixes:
* Fixed the `-` argument in `neo4j-shell` for reading files via STDIN [#7090](https://github.com/neo4j/neo4j/pull/7090) [#7056](https://github.com/neo4j/neo4j/issues/7056)
* Make sure `/var/run/neo4j` exists when starting the service [#7086](https://github.com/neo4j/neo4j/issues/7086)

###3.1.0-M01

Cypher: 
* Fixes IDP solver configs to prevent unnecessary expansion [#7047](https://github.com/neo4j/neo4j/pull/7047)

