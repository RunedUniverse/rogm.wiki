The Database Module Packages are the Connectors to their respective Databases.
Every Database Module has it's own Configuration which is usually prefixed with
the Database-Name. Additionally the Database Module references the required **Language** and **Parser Package**.

available Database Modules:
+ [Neo4j](#neo4j)

## Neo4j
The Neo4j Database Module provides a Connection to the [Neo4j Database](https://neo4j.com/)
by utilizing the [Neo4j Java Driver](https://github.com/neo4j/neo4j-java-driver#neo4j-java-driver).

**Maven Dependency:**
```xml
<!-- Module: Neo4j -->
<dependency>
  <groupId>net.runeduniverse.lib.rogm.lang</groupId>
  <artifactId>rogm-lang-cypher</artifactId>
  <version>2.1.2</version>
</dependency>
```
