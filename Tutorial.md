This tutorial provides a quick start guide into using ROGM 2.1.x

> The tutorial will demonstrate the usuage with the **Neo4j Database Module**

## Maven Dependencies
> All of ROGMs packages are distributed through Maven

After creating a Java-Maven Project you have to add RunedUniverse's Maven Repository to the `<repositories/>` section of your `pom.xml` File. Additionally the respective Database Module has to be added within the `<dependencies/>` and the BOM within the `<dependencyManagement/>` section.

```xml
...
<repositories>
  <repository>
    <id>runeduniverse-releases</id>
    <url>https://nexus.runeduniverse.net/repository/maven-releases/</url>
  </repository>
</repositories>

...

<dependencies>
  <!-- Module: Neo4j -->
  <dependency>
    <groupId>net.runeduniverse.lib.rogm.modules</groupId>
    <artifactId>rogm-modules-neo4j</artifactId>
  </dependency>
</dependencies>

<!--Import latest versions via BOM -->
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

## Models
As with other OGMs ROGM also requires all models* to be contained
within one or more packages. We are using the package `net.example.model` for all the nodes and the package `net.example.model.relations` for the relations.
> (models = Classes that are used to store data)

We recommend creating an abstract class to handle the `@Id` from one central location.

```java
package net.example.model;

import net.runeduniverse.lib.rogm.annotations.*;

@NodeEntity
public abstract class AEntity {

  @Id
  @GeneratedValue
  private Long id;

  public Long getId(){
    return this.id;
  }
}
```

```java
package net.example.model.relations;

import net.runeduniverse.lib.rogm.annotations.*;

@RelationshipEntity
public abstract class ARelationEntity {

  @Id
  @GeneratedValue
  private Long id;
}
```

All child nodes and relations of the above abstract classes will inherit the entity annotation of the abstract class.

```java
package net.example.model;

import net.runeduniverse.lib.rogm.annotations.*;

public class Person extends AEntity {

  private String firstName;
  private String lastName;
  private boolean fictional;

  public Person(){
  }

  public Person(String firstName, String lastName) {
    this.firstName = firstName;
    this.lastName = lastName;
  }

  public Person(String firstName, String lastName, boolean fictional) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.fictional = fictional;
  }

  @PreSave
  private void preSave() {
    System.out.println("[PRE-SAVE] " + toString());
  }

  @PostSave
  private void postSave() {
    System.out.println("[POST-SAVE] " + toString());
  }

  @PostLoad
  private void postLoad() {
    System.out.println("[POST-LOAD] " + toString());
  }

  @PreDelete
  public void preDelete() {
    System.out.println("[PRE-DELETE] " + toString());
  }

  @PostDelete
  public void postDelete() {
    System.out.println("[POST-DELETE] " + toString());
  }
}
```

```java
package net.example.model;

import java.util.HashSet;
import java.util.Set;
import net.runeduniverse.lib.rogm.annotations.Relationship;

import net.example.model.relations.ActorPlaysPersonRelation;

public class Actor extends Person {

  public Actor() {
    super();
  }

  public Actor(String firstName, String lastName, boolean fictional) {
    super(firstName, lastName, fictional);
  }

  @Relationship
  private Set<ActorPlaysPersonRelation> plays = new HashSet<>();

  public Set<ActorPlaysPersonRelation> getPlays(){
    return this.plays;
  }
}

```

```java
package net.example.model.relations;

import net.runeduniverse.lib.rogm.annotations.*;

import net.example.model.Actor;
import net.example.model.Person;

@RelationshipEntity(direction = Direction.OUTGOING, label = "PLAYS")
@Getter
public class ActorPlaysPersonRelation extends ARelationEntity {

  public ActorPlaysPersonRelation() {
  }

  public ActorPlaysPersonRelation(Actor actor, Person person) {
    this.actor = actor;
    this.person = person;
  }

  @StartNode
  private Actor actor;
  @TargetNode
  private Person person;
}
```

## Usuage
To get a Session with which you can save entities (objects of the before defined [models](#models)) you have to create and configure the Configuration of the required Database Module and initialize a Pipeline/Session with it. It is important to add the module packages with the `.addPackage(String)` method and their ClassLoader by using the `.addClassLoader(ClassLoader)` before creating the Pipeline/Session!
```java
package net.example;

import java.util.HashSet;
import java.util.Set;

import net.runeduniverse.lib.rogm.Configuration;
import net.runeduniverse.lib.rogm.Session;
import net.example.model.Actor;
import net.example.model.Person;
import net.example.model.relations.ActorPlaysPersonRelation;

public class Tutorial {

  private static Configuration config;

  private static Actor ashley;
  private static Person ellie;

  public static void main(String[] args) {
    config = new Neo4jConfiguration("localhost").addPackage("net.example.model")
        .addPackage("net.example.model.relations")
        .addClassLoader(Tutorial.class.getClassLoader());

    config.setUser("user");
    config.setPassword("<password>");

    try (Session session = Session.create(config)) {

      createAshley(session);
      letAshleyPlayEllie(session);
      forgetAshleyAndEllie(session);
      loadEllie(session);
      deleteEllie(session);

    } catch (Exception e) {
      e.printStackTrace();
    }
  }

  // save -> save Entity
  public static void createAshley(Session session) {
    ashley = new Actor("Ashley", "Johnson", false);
    session.save(ashley);
  }

  // save(entity, depth) -> save Entity up to 2 layers deep
  public static void letAshleyPlayEllie(Session session) {
    ellie = new Person("Ellie", "", true);

    ashley.getPlays()
        .add(new ActorPlaysPersonRelation(ashley, ellie));
    session.save(ashley, 2);
	}

  // unload() -> drops the entities from buffer
  public static void forgetAshleyAndEllie(Session session) {
    Set<Object> entities = new HashSet<>();
    entities.add(ashley);
    entities.add(ellie);
    for (Object obj : ashley.getPlays())
      entities.add(obj);
      session.unloadAll(entities);
  }

  // loads Entity from Database using the still saved ID
  public static void loadEllie(Session session) {
    ellie = session.load(Person.class, ellie.getId(), 2);
  }

  // deletes loaded entity
  public static void deleteEllie(Session session) {
    session.delete(ellie);
  }
}
```
