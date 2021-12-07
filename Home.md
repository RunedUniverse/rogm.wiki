# ROGM by RunedUniverse
ROGM is an OGM (**O**bject oriented **G**raph **M**odel) library for use in Java projects.
We recommend using it in non-Spring projects!

[Jump to Tutorial](Tutorial)

## Packages
ROGM is split into several packages, which are split in 5 Main Categories:
+ [Core](#core)
+ [Parser](#parser)
+ [Language](#language)
+ [Database Module](#database-module)
+ [Passive Module](#passive-module)

### Maven Repository:
All packages are distributed through Maven

**RunedUniverse: Releases**
```xml
<repository>
  <id>runeduniverse-releases</id>
  <url>https://nexus.runeduniverse.net/repository/maven-releases/</url>
</repository>
```

**RunedUniverse: Development**<br>
<ins>Feeling experimental?</ins><br>
*Try the dev-repo!*
> *be ware it might bite*
```xml
<repository>
  <id>runeduniverse-development</id>
  <url>https://nexus.runeduniverse.net/repository/maven-development/</url>
</repository>
```

### Bill of Materials (BOM)
<ins>Tired of searching for compatible versions?</ins><br>
*Import the latest versions in **1** go!*
```xml
<!-- ROGM BOM -->
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>net.runeduniverse.lib.rogm</groupId>
      <artifactId>rogm-bom</artifactId>
      <version>2.1.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```
**It is recommended to always use the most up to date version of BOM**

### Core
The Core Package provides the general functionality of ROGM and
can be freely combined with any **Database Module**.

**Maven Dependency:**
```xml
<!-- ROGM CORE -->
<dependency>
  <groupId>net.runeduniverse.lib.rogm</groupId>
  <artifactId>rogm-core</artifactId>
  <version>2.1.1</version>
</dependency>
```

### Parser
The Parser Packages provide the ability to serialize/deserialize Objects to/from Strings.

available Parser Packages:
+ [JSON](Parser-Packages#json)

### Language
The Language Packages are used to translate any IFilter
to the respective Database Language.

available Language Packages:
+ [Cypher](Language-Packages#cypher)

### Database Module
The Database Module Packages are the Connectors to their respective Databases.
Every Database Module has it's own Configuration which is usually prefixed with
the Database-Name. Additionally the Database Module references the required **Language** and **Parser Package**.

available Database Modules:
+ [Neo4j](Database-Module-Packages#neo4j)

### Passive Module
The Passive Module Packages provide additional features.
Passive Modules must be added to the Configuration of the required **Database Module** to be activated.

available Passive Modules:
+ (no known passive modules)
