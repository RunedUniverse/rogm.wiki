The Language Packages are used to translate any IFilter
to the respective Database Language.

available Language Packages:
+ [Cypher](#cypher)

## Cypher
The Cypher Language Package translates any IFilters to the
[Cypher Database Language by Neo4j](https://neo4j.com/docs/cypher-manual/current/)

**Maven Dependency:**
```xml
<!-- Language: Cypher -->
<dependency>
  <groupId>net.runeduniverse.lib.rogm.lang</groupId>
  <artifactId>rogm-lang-cypher</artifactId>
  <version>2.1.1</version>
</dependency>
```

**adds Chains & Stages:**
+ DATABASE_CLEANUP_CHAIN.DROP_REMOVED_RELATIONS
  - [10] REDUCE_LAYERS
  - [20] BUILD_QUERY
  - [30] EXECUTE_ON_DATABASE
