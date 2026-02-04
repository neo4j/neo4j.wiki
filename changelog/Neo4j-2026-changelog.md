
## 2026.01.4


### Clustering

- in the event the `neo4j-admin backup aggregate` command is ran on a backup chain stored in cloud storage that requires no aggregation correctly resolve the backup artifact path which is included in the command result output

### Cypher

- Bug fix for privileges targeting remote alias constituents.
- Bug fixes and security updates on components of Neo4j

### Misc

- Fix a bug where use of a composite property index in combination with a dynamic node label or dynamic relationship type could result in an incorrect MATCH result being returned. Note: this could also affect the MATCHing portion of a MERGE statement, potentially resulting in the runtime issuing a CREATE that cannot succeed, or an update to the incorrect node.

## 2026.01.3


### Misc

- adds new configuration flag "db.logs.query.obfuscate_errors" which obfuscates errors from the query log

## 2026.01.2


### Cypher

- Fixed issue with conditional query WHEN not aggregating null values correctly without a grouping key

## 2026.01.0


### Cypher

- `--debug` as an alias for `--log` in Cypher Shell.
- Fixed stack overflows when traversing long lists constructed by append/prepend
- Add OIDC credential forwarding as an authentication method to remote database aliases. The column `credentials` is added to `SHOW ALIAS`, which shows what type of credentials are used for remote aliases.
- plain text query log now escapes potentially dangerous unicode characters to avoid log injection
- Fixed a bug where `SHORTEST 1` would return a path shorter than the lower bound of the variable-length pattern.
- Introduce a maximum query size limit for a query to be considered for query caching. This limited is used to avoid huge generated query text strings from occupying too much memory in the query cache. Such query strings often contain inlined data, and are unlikely to be reusable before auto-parameterization of literals is applied. The default size limit is 128 KiB of query text. An exception can be made for a specific query regardless of its size, by prefixing it with either `CYPHER cache=force` to always cache it, or `CYPHER cache=skip` to never cache it (and skip the query cache lookup). Remember that best practice is still to avoid passing data in the query text string and use parameters instead.

### Kernel

- Improves reuse of deleted space for big property values in block format, i.e. some large value records have the potential to be split into multiple smaller if there are lots of unused records in that store.
- Fixes a bug when deleting a relationship property that was added or changed in the same transaction, which in some cases could cause a NullPointerException and failing the transaction.
- Indicate exact path matching can be used in imports by using `--path-pattern-style=none`

    
    Whilst looking at a problem importer team were seeing, I noticed that the files-to-import calculation was VERY slow. They had fully listed out the 6200+ files to include (i.e. no regex) but the importer has a guess that what you mean is to use a regex for a nodes/relationship group. It does this by finding the parent of the file provided and then checking against the provided path suffix as a regex via a listFiles call. For COSI paths, it was doing this a lot (over a 1000x for a single group where the listing is exactly the same each time) and this is very expensive - for both API call costs and perf.
- Introduce transaction deadlock metric
- Adds glob-pattern support for selecting `--nodes` and `--relationships` for import command. Which pattern matching style to use is decided using e.g. `--path-pattern-style=glob`. The default is still `regex`.
