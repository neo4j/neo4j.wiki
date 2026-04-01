
## 2026.03.0


### Clustering

- Improved replication of transactions in a cluster to ensure a transaction is only written once to the replication log even when multiple replication attempts are made.

### Cypher

- feat(ACYCLIC): Remove PathModes feature flag
- Adds query progress to SHOW TRANSACTIONS.
- General availability release of attribute based access control
- Fix a bug in pipelined runtime where some queries with `EXISTS`-subqueries planned with `SelectOrSemiApply` could in special circumstances cause incorrect intermediate result rows to be produced. The circumstances depends on a combination of the structure of the query, the input parameters and the queried data set. The bug did not affect parallel runtime. It could occur in cases where the order of intermediate rows needs to be preserved by `SelectOrSemiApply`, i.e. when it is planned on the right-hand side of an `Apply` or the plan relies on indexed-backed order. The symptoms and error messages triggered by the bug could vary. There is a theoretical risk that In the worst case it could potentially have resulted in incorrect data being written to the graph or an incorrect result returned to the client, even though we have seen no such example.
- Add new aggregating text completion functions to the GenAI Plugin, `ai.text.aggregateCompletion` and `ai.text.aggregateStructuredCompletion`.
- Dynamic lookups now use locking index seeks when required, whereas previously they were vulnerable to constraint violations if used concurrently in a merge context.
- Fleet Manager is now built-in and ready by default. Go to https://console.neo4j.io/ to set it up.

### Kernel

- There is now data collector issue reporting of the admin import process (in JSON format) in the import context directory. Use of the `--report-file` option overrides the location of the information collected
- There is now detailed progress reporting of the admin import process (in JSON format) in the import context directory
- There is now an import context directory created for each admin import process with the `server/data/imports` folder. Any logging from the import will be within this directory
- Fixes an issue where large CSV from cloud storage stores could close the underlying SDK client prematurely
- neo4j-admin import tool now requires the --delimiter option to be a single-byte UTF-8 character.

### Security

- Bump jetty 12.0.25 -> 12.0.33 to resolve CVE-2026-1605

### Misc

- bug fix for sharded databases: db.prepareForReplanning respects custom timeout

## 2026.02.3


### Cypher

- Fix a bug in pipelined runtime where some queries with `EXISTS`-subqueries planned with `SelectOrSemiApply` could in special circumstances cause incorrect intermediate result rows to be produced. The circumstances depends on a combination of the structure of the query, the input parameters and the queried data set. The bug did not affect parallel runtime. It could occur in cases where the order of intermediate rows needs to be preserved by `SelectOrSemiApply`, i.e. when it is planned on the right-hand side of an `Apply` or the plan relies on indexed-backed order. The symptoms and error messages triggered by the bug could vary. There is a theoretical risk that In the worst case it could potentially have resulted in incorrect data being written to the graph or an incorrect result returned to the client, even though we have seen no such example.

### Misc

- Bump jackson 2.20.1 -> 2.21.1 to resolve GHSA-72hv-8253-57qq
- Bump jetty 12.0.25 -> 12.0.33 to resolve CVE-2026-1605 (#36101)

## 2026.02.2


### Cypher

- Fix type error with MERGE when using ON MATCH/CREATE to update relationship property.

## 2026.02.1


### Cypher

- Fix potential data loss with MERGE when ON MATCH expression depends on the variable being merged.

## 2026.02.0


### Clustering

- Resolved a rare concurrency issue that could cause a database to get stuck during a recreate operation when multiple databases were recreated simultaneously.

    
    
    Part of CLUSTER-914

### Cypher

- Fix a bug in pipelined runtime where sometimes queries with multiple SelectOrSemiApply operators in the query plan could fail with error messages like: "Cannot invoke "org.neo4j.cypher.internal.runtime.pipelined.state.AbstractArgumentStateMap$StateController.peek()" because "controller" is null".
- Security hardening of auth controls
- Added GQL-compliant aliases for existing Cypher functions (e.g., `ceiling`, `local_time`, `local_datetime`, `zoned_time`, `zoned_datetime`, `duration_between`, `path_length`, `ln`, `collect_list`, `percentile_disc`, `percentile_cont`, `stdev_pop`, `stdev_samp`). These aliases redirect to the existing implementations, improving GQL compliance without changing behaviour.
- Change the type of exception thrown for a NodeByIdSeek when ids argument is not a valid list. Exception is now CypherTypeException, rather than ClassCastException or InternalException
- Set db.query.default_language=CYPHER_25 in the default neo4j.conf, meaning that new self-managed installations will have Cypher 25 as default language.
- add support db.index.fulltext.awaitEventuallyConsistentIndexRefresh for property sharded databases
- support properties function in composite database context when possible
- Fix a bug where use of a composite property index in combination with a dynamic node label or dynamic relationship type could result in an incorrect MATCH result being returned. Note: this could also affect the MATCHing portion of a MERGE statement, potentially resulting in the runtime issuing a CREATE that cannot succeed, or an update to the incorrect node.
- Add ai.text.structuredOutput() function to the GenAI Plugin, taking a textual prompt and map schema and outputting the result as a map adhering to the given schema.
- Restored behavior allowing simple node patterns in `FOREACH` to shadow incoming variables.
- Bug fixes and security updates on components of Neo4j
- Security hardening of auth controls
- Including composite namespace in privileges targeting remote alias constituents.
- Fixed issue with conditional query WHEN not aggregating null values correctly without a grouping key

### Kernel

- Introduced a new option to offline import that will profile the import run with java flight recorder (--profile)
- Added a `--dry-run` option to admin import to sanity check your parameters without running an actual import

    
    Dry run performs the validate/estimate phase of the import and outputs these to the log, i.e.
    
    ```
    ...
    
    Available resources:
      Total machine memory: 64.00GiB
      Free machine memory: 9.997GiB
      Max heap memory : 14.22GiB
      Max worker threads: 10
      Configured max memory: 40.00GiB
      High parallel IO: true
    
    Estimated entity counts / sizes:
      Nodes: 2702496410
        Labels: 2702496410
        Property count: 16348903762
        Property size: 253.6GiB
      Relationships: 18094004256
        Property count: 6076138797
        Property size: 96.14GiB
    ```
    
    Schema information highlights are outputted if any commands are provided.
    
    With this in place, more interesting things can now be added like memory suggestions, disk warnings, better error feedback, etc.
    
    NOTE dry run does work for RECORD format but the property size information isn't included (but is in block/SPD) as agreed with PMs
- KRNL-88 - User-friendly collector errors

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
