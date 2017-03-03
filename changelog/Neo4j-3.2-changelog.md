NOTE: All 3.2.x versions and milestones require java 8
## 3.2.0-alpha06
_not yet released_

## 3.2.0-alpha05


### Kernel

- Makes CSV backslash-escaped quotes parsing optional [\#8789](https://github.com/neo4j/neo4j/pull/8789)
- 3.2 active queries improvements [\#8826](https://github.com/neo4j/neo4j/pull/8826)

### Cypher

- Move the compiled runtime to enterprise [\#8706](https://github.com/neo4j/neo4j/pull/8706)
- Solves parsing bug for pattern comprehensions [\#8806](https://github.com/neo4j/neo4j/pull/8806)
- Re-enable relationship counts from count store [\#8829](https://github.com/neo4j/neo4j/pull/8829)

### Packaging

- Package installation now creates a neo4j group [\#8805](https://github.com/neo4j/neo4j/pull/8805)

### Security

- Restrict access to unsecured components and add a configuration option to allow trusted procedures full access. [\#8753](https://github.com/neo4j/neo4j/pull/8753)
- Extend GraphDatabaseService to allow procedures to start transactions in new threads [\#8770](https://github.com/neo4j/neo4j/pull/8770)

### Tools

- Fixed `neo4j-admin set-initial-password` to exit with error when password already set [\#8824](https://github.com/neo4j/neo4j/pull/8824)
- Fixed `neo4j-admin set-default-admin` to exit with error if user doesn't exist [\#8827](https://github.com/neo4j/neo4j/pull/8827)

### Misc

- Improved hostname resolution for Graphite connections [\#8787](https://github.com/neo4j/neo4j/pull/8787)

## 3.2.0-alpha04


### Kernel

- Update metrics plugin to resolve all it's external dependency during instantiation. [\#8707](https://github.com/neo4j/neo4j/pull/8707)
- Storage of labels are generally faster and uses less memory due to a new and native label index. This index is set as the default, but can be changed using `dbms.label_index` setting. No migration is required, but the new label index will be automatically built on the next start-up of a db. [\#8711](https://github.com/neo4j/neo4j/pull/8711)
- Fix an issue in batch importer where id duplication detection would miss some 1 in 10.000 ids [\#8731](https://github.com/neo4j/neo4j/pull/8731)
- Remove ability to configure page size. [\#8741](https://github.com/neo4j/neo4j/pull/8741)

### Cypher

- Fixed #8587 maintaining empty array type when storing and retrieving from properties [\#8611](https://github.com/neo4j/neo4j/pull/8611)
- Fixed cost planner ensuring concurrency guarantees on MERGE relationship [\#8629](https://github.com/neo4j/neo4j/pull/8629)
- Fixed #6836 regarding incorrect error message for properties of arrays of arrays [\#8682](https://github.com/neo4j/neo4j/pull/8682)
- Upgrade Neo4j 3.2 to support Cypher compiler for Neo4j 2.3.9 and Neo4j 3.1.1 [\#8692](https://github.com/neo4j/neo4j/pull/8692)
- Fixed shortestPath planning when preceded by unwind [\#8699](https://github.com/neo4j/neo4j/pull/8699)

### Security

- When using more than one auth provider, calling native user management procedures will produce a warning. [\#8697](https://github.com/neo4j/neo4j/pull/8697)

### Causal Clustering

- Block Device support in Causal Clustering [\#8657](https://github.com/neo4j/neo4j/pull/8657)
- Check-points can no longer run while store-copy is running, and vice versa. This to prevent a class of failures e.g. check-point pruning logs beyond starting point of store-copy and to better support native label indexing. [\#8698](https://github.com/neo4j/neo4j/pull/8698)
- Fixes problem where running out of disk space when appending to the Raft log would cause recovery to fail. [\#8726](https://github.com/neo4j/neo4j/pull/8726)

### Tools

- Ensure queries executed through shell get logged [\#8735](https://github.com/neo4j/neo4j/pull/8735)

### Procedures

- Change listConfig procedure to use `contains` and not `startsWith` [\#8668](https://github.com/neo4j/neo4j/pull/8668)
- neo4j-admin: added missing version command [\#8723](https://github.com/neo4j/neo4j/pull/8723)

## 3.2.0-alpha03

### Cypher

- Fix bad error message for `toBoolean()` [\#8519](https://github.com/neo4j/neo4j/pull/8519)
- Remove cypher dependency on kernel IndexDescriptor [\#8618](https://github.com/neo4j/neo4j/pull/8618)

### Packaging

- Added native systemd service [\#8608](https://github.com/neo4j/neo4j/pull/8608)
- Added RPM package [\#8647](https://github.com/neo4j/neo4j/pull/8647)

### Security

- Fix erroneous LDAP authorization cache expiry in multi-provider setup [\#8595](https://github.com/neo4j/neo4j/pull/8595)
- Added permission level for token creation [\#8621](https://github.com/neo4j/neo4j/pull/8621)
- Allow all ASCII characters between '!' and '~' except ':' and ',' for usernames [\#8669](https://github.com/neo4j/neo4j/pull/8669)
- `dbms.security.showCurrentUser` deprecated by `dbms.showCurrentUser` [\#8671](https://github.com/neo4j/neo4j/pull/8671)

### Causal Clustering

- Seeding a new member of an idle cluster using a backup from that idle cluster could fail. [\#8570](https://github.com/neo4j/neo4j/pull/8570)

### Tools

- neo4j-admin check-consistency: Added ability to run against a backup [\#8635](https://github.com/neo4j/neo4j/pull/8635)
- Make sure that --help always prints help text for neo4j-admin commands [\#8636](https://github.com/neo4j/neo4j/pull/8636)
- Added information about environment variables to neo4j-admin help [\#8642](https://github.com/neo4j/neo4j/pull/8642)

### Procedures

- Added procedure to list currently active config [\#8593](https://github.com/neo4j/neo4j/pull/8593)

### Cypher Shell

- empty password will give relevant error. [\#74](https://github.com/neo4j/cypher-shell/pull/74)

## 3.2.0-alpha02


### Kernel

- Include CPU active time, lock wait time, and query status in ListQueries [\#8527](https://github.com/neo4j/neo4j/pull/8527)

### Cypher

- User-defined aggregation functions [\#8496](https://github.com/neo4j/neo4j/pull/8496)
- Increased use of NodeIndexSeek to wider range of cases. [\#8500](https://github.com/neo4j/neo4j/pull/8500)

    
    * Equality predicates on expressions of map literals and variables of map type
    * Index Nested Loop joins even when incoming horizon contained a query plan
- Better error messages for property assignment to invalid collections [\#8513](https://github.com/neo4j/neo4j/pull/8513)
- Make collections reversible. [\#8524](https://github.com/neo4j/neo4j/pull/8524)

### Security

- Moved auth plugin api to separate module [\#8508](https://github.com/neo4j/neo4j/pull/8508)
- Generated SSL certificate files should only be readable by owner. [\#8510](https://github.com/neo4j/neo4j/pull/8510)
- Fix: logback conflict in enterprise security on embedded use [\#8526](https://github.com/neo4j/neo4j/pull/8526)
- Corrected description for procedure security settings [\#8531](https://github.com/neo4j/neo4j/pull/8531)
- Improved error messages for unsupported auth tokens [\#8533](https://github.com/neo4j/neo4j/pull/8533)
- Fix of the LDAP auth provider when configured for authorization but not authentication, in which case it would never assign any roles to users regardless of their actual roles. [\#8561](https://github.com/neo4j/neo4j/pull/8561)
- Improved LDAP Authorization support: [\#8574](https://github.com/neo4j/neo4j/pull/8574)

     * Augment `dbms.security.showCurrentUser` to show the active role set for the current user, regardless of the configured auth providers.
     * Fix a bug in the LDAP auth provider that causes authorization failures when LDAP authentication is disabled.

### Tools

- Fixed handling of paths with spaces in them on Windows [\#8514](https://github.com/neo4j/neo4j/pull/8514)
- Implement new `neo4j-admin backup` surface [\#8539](https://github.com/neo4j/neo4j/pull/8539)

    
    * consistency-check, if specified, is run for *both* full and
      incremental backup
    * Exit with clear error messages on failures with exit code 1
    * If incremental backup fails, the old backup is *moved*, and then it
      falls back to full backup
    * fallback behavior can be disabled if desired, in which case failures
      are reported directly and old backup is *not* moved

### Config

- Improved parsing of configuration [\#8457](https://github.com/neo4j/neo4j/pull/8457)

    
    - added a significant amount of config validation to the startup process of neo4j. Any errors will prevent neo4j from starting but they will also have very helpful error messages attached to them.
    - added a new config option `dbms.config.strict_validation` which enables even stricter validation (false by default, will be true by default in 4.0).
    - added new methods to embedded graph database builder APIs which take a Config object instead of a StringMap.
    - deprecated several database builder API methods in favor of the new Config methods.

### Bolt Server

- Make bookmark await timeout configurable [\#8556](https://github.com/neo4j/neo4j/pull/8556)
- Close network channel on Bolt handshake failure [\#8564](https://github.com/neo4j/neo4j/pull/8564)

### Cypher Shell

- Fixed incorrect handling of bangs [!] in usernames/passwords [\#71](https://github.com/neo4j/cypher-shell/pull/71)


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

### Cypher Shell

- Insist that username is not empty [\#67](https://github.com/neo4j/cypher-shell/pull/67)
- Fallback to plain `bolt://` when url scheme is `bolt+routing://` [\#69](https://github.com/neo4j/cypher-shell/pull/69)
