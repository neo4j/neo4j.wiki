NOTE: All 3.2.x versions and milestones require java 8

## 3.2.0-alpha02

*not yet released*

## 3.2.0-alpha01

### Kernel

- Introduce lock acquisition timeout [\#8062](https://github.com/neo4j/neo4j/pull/8062)
- Add validation of schema and legacy index values: do not allow nulls, values that over exceed lucene max term size, etc. [\#8404](https://github.com/neo4j/neo4j/pull/8404)
- Use label scan store by default if possible for schema index population [\#8405](https://github.com/neo4j/neo4j/pull/8405)
- Update legacy indexes to preserve documents sort fields on update [\#8462](https://github.com/neo4j/neo4j/pull/8462)
- Better exception handling during shutdown in Neo4jJobScheduler [\#8475](https://github.com/neo4j/neo4j/pull/8475)
- Lower default checkpoint system strain by changing checkpoint interval from 5m to 15m and iops limit from 1000 to 300. [\#8479](https://github.com/neo4j/neo4j/pull/8479)

### Cypher

- Allow Cypher to solve OR predicates with multiple leaf plans [\#8214](https://github.com/neo4j/neo4j/pull/8214)
- Rewrite comparisons between literals into booleans when possible [\#8276](https://github.com/neo4j/neo4j/pull/8276)
- Added the rewriter which removes unnecessary optional matches [\#8319](https://github.com/neo4j/neo4j/pull/8319)

    
    This is the 3.2 version of #8106
- Introduce PruningVarExpand operator [\#8355](https://github.com/neo4j/neo4j/pull/8355)
- Support count in compiled runtime [\#8439](https://github.com/neo4j/neo4j/pull/8439)
- Remove RULE planner [\#8452](https://github.com/neo4j/neo4j/pull/8452)
- Upgrade Cypher compiler dependency to 2.3.8 [\#8487](https://github.com/neo4j/neo4j/pull/8487)
- Teach the cost planner how to use legacy relationship indexes [\#8501](https://github.com/neo4j/neo4j/pull/8501)

### Packaging

- Print a helpful message if JAVA_HOME is incorrectly defined [\#8445](https://github.com/neo4j/neo4j/pull/8445)

### Causal Clustering

- Fix bug where network thread worker would stop if inbound channel queue was full [\#8450](https://github.com/neo4j/neo4j/pull/8450)
- Fix for bug where we'd say that an index didn't exist in the range if it was in the last range being stored [\#8466](https://github.com/neo4j/neo4j/pull/8466)

### Tools

- `neo4j-admin`: added `version` command [\#8305](https://github.com/neo4j/neo4j/pull/8305)

    
    This command can be pointed against a store and reports information
    about its version. 
    
    ```
    usage: neo4j-admin version --store=<path-to-dir>
    ```
    
    Two example outputs are
    
    - If store matches latest known version to the tool:
    
    ```
    Store format version:    v0.A.7
    Introduced in version:   3.0.0
    Current version:         3.0.5
    ```
    
    - If store is older than latest known version to the tool:
    
    ```
    Store format version:    v0.A.5
    Introduced in version:   2.2.0
    Superseded in version:   2.3.0
    Current version:         3.0.5
    ```

### Browser

- Update JS driver to 1.0.0 [\#105](https://github.com/neo4j/neo4j-browser/pull/105)
- Update Neo4j JS Driver to 1.0.2 [\#179](https://github.com/neo4j/neo4j-browser/pull/179)
- Update neo4j js driver to 1.0.3 [\#189](https://github.com/neo4j/neo4j-browser/pull/189)
- Get Bolt address from server discovery service [\#199](https://github.com/neo4j/neo4j-browser/pull/199)
- Query parameter support added [\#218](https://github.com/neo4j/neo4j-browser/pull/218)
- Persist visualization auto-complete of relationships and add it to Settings Drawer. [\#220](https://github.com/neo4j/neo4j-browser/pull/220)
- Cypher frame now only loads ascii table results when required [\#225](https://github.com/neo4j/neo4j-browser/pull/225)
- Enable Bolt setting by default [\#229](https://github.com/neo4j/neo4j-browser/pull/229)
- List and kill running queries with the new command `:qs` [\#240](https://github.com/neo4j/neo4j-browser/pull/240)
- See Core-Edge cluster in `:sysinfo` and connect to individual members [\#249](https://github.com/neo4j/neo4j-browser/pull/249)
- Update neo4j-driver to 1.1.0 [\#250](https://github.com/neo4j/neo4j-browser/pull/250)
- Bolt query execution time is now timed on the server side. [\#254](https://github.com/neo4j/neo4j-browser/pull/254)
- Update links to docs on pre-releases to 'beta' [\#260](https://github.com/neo4j/neo4j-browser/pull/260)
- Rename command :qs -> :queries [\#270](https://github.com/neo4j/neo4j-browser/pull/270)
- Include the server version in the beta docs url [\#282](https://github.com/neo4j/neo4j-browser/pull/282)
- Show 'beta' welcome frame for pre-releases to promote new features and how users can send us feedback. [\#288](https://github.com/neo4j/neo4j-browser/pull/288)
- Enable :queries command only when procedure is available [\#301](https://github.com/neo4j/neo4j-browser/pull/301)
- Sort user roles alphabetically in user admin frame [\#302](https://github.com/neo4j/neo4j-browser/pull/302)
- Add support for the `bolt+routing` protocol when in a Causal Cluster [\#322](https://github.com/neo4j/neo4j-browser/pull/322)
- Give users feedback when setting :param [\#334](https://github.com/neo4j/neo4j-browser/pull/334)
- Reuse connections for heartbeat to not flood the security log with login items [\#335](https://github.com/neo4j/neo4j-browser/pull/335)

### Cypher Shell

- Added modes: verbose/plain. Verbose displays more information and is intended for interactive use. Plain displays only the data from queries, intended for scripting [\#23](https://github.com/neo4j/cypher-shell/pull/23)
- Added multiline statement support [\#25](https://github.com/neo4j/cypher-shell/pull/25)
- Added option (`--encryption`) to choose between encrypted and unencrypted communication with the server [\#36](https://github.com/neo4j/cypher-shell/pull/36)
- Added option `--debug` to get additional information in case of errors [\#41](https://github.com/neo4j/cypher-shell/pull/41)
- Made semicolons optional for shell commands [\#55](https://github.com/neo4j/cypher-shell/pull/55)
- Added version of connected Neo4j to welcome message [\#56](https://github.com/neo4j/cypher-shell/pull/56)
- Fixed lack of interactive detection on Windows [\#57](https://github.com/neo4j/cypher-shell/pull/57)

    - Now always uses interactive mode on Windows by default
    - If non-interactive mode is desired (for scripting) then a new flag `--non-interactive` has been added
- Insist that username is not empty [\#67](https://github.com/neo4j/cypher-shell/pull/67)
- Fallback to plain `bolt://` when url scheme is `bolt+routing://` [\#69](https://github.com/neo4j/cypher-shell/pull/69)
