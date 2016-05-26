NOTE: All 3.1.x versions and milestones require java 8

###3.1.0-M03

######Not yet released

Packaging
* Workaround for OpenJDK 9 being in the Ubuntu 16.04 repos [#7222](https://github.com/neo4j/neo4j/pull/7222) [#7188](https://github.com/neo4j/neo4j/issues/7188)

###3.1.0-M02

######Not yet released

Cypher:
* Miscellaneous improvements to LOAD CSV

Packaging:
* Set a default max number of open files in `/etc/default/neo4j` [#7095](https://github.com/neo4j/neo4j/pull/7095) [#7111](https://github.com/neo4j/neo4j/pull/7111)

Bug fixes:
* Fixed the `-` argument in `neo4j-shell` for reading files via STDIN [#7090](https://github.com/neo4j/neo4j/pull/7090) [#7056](https://github.com/neo4j/neo4j/issues/7056)
* Make sure `/var/run/neo4j` exists when starting the service [#7086](https://github.com/neo4j/neo4j/issues/7086)

Browser:  
* Display index used when doing NodeIndexSeek, in query plan
* Update neo4j-driver to 1.0.1
* Fix: Don't require server config `browser.remote_content_hostname_whitelist` to include protocol.
* Fix: Don't display 0 ms for periodic commit queries.
* Fix: Optimizations in text table rendering

Security:
* Load the authorization manager dynamically [#6721](https://github.com/neo4j/neo4j/pull/6721), [#7130](https://github.com/neo4j/neo4j/pull/7130)

###3.1.0-M01

Cypher: 
* Fixes IDP solver configs to prevent unnecessary expansion [#7047](https://github.com/neo4j/neo4j/pull/7047)
