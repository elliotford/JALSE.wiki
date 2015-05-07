### What is an [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java)?
An [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/EntityContainer.html)) is a store for entities. An [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) is also an [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java) (tree structure). JALSE offers a default implementation of [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java), [DefaultEntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/DefaultEntityContainer.java), which can also be used to create your own [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) implementation.

```java
EntityContainer container = new DefaultEntityContainer();
```
When entities are created, transferred or killed they trigger listener events (see [[Creating an EntityListener]]).

### Creating enitites
Creating an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) will create the entity via the [EntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityFactory.java) then assign it to this container. When an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) is created it can be assigned a type and handed attributes and listeners before its creation event is triggered in the container. 
The ```newEntity``` method is overloaded:
  1. Specific [UUID](http://docs.oracle.com/javase/8/docs/api/java/util/UUID.html) or random [UUID](http://docs.oracle.com/javase/8/docs/api/java/util/UUID.html).
  2. Type to be marked as or no type.
  3. Starting attributes or no attributes.

Below are some common examples:
```java
Entity e = container.newEntity(); // Random ID
```

```java
UUID id = /* Some unique ID */
Entity e = container.newEntity(id);
```

```java
Animal a = container.newEntity(Animal.class);
```

```java 
AttributeContainer attributes = new DefaultAttributeContainer();
attributes.addAttribute("scared", Attributes.BOOLEAN_TYPE, true);

Animal a = container.newEntity(Animal.class, attributes);
```

### Getting an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java)
Getting an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) requires the ID. There are methods that 'cast' the entity as a supplied type and also Optional equivalents:
```java
Entity e = container.getEntity(/* ID */);
```
```java
Optional<Entity> optE = container.getOptEntity(/* ID */);
```
```java
Animal e = container.getEntityAsType(/* ID */, Animal.class);
```
```java
Optional<Animal> optE = container.getOptEntityAsType(/* ID */, Animal.class);
```

### Killing an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java)
Killing an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) can either be done at the container level with an ID or upon the entity itself (both remove from container):
```java
Entity e = /* Some alive entity */
e.kill();
```
or
```java
container.killEntity(/* ID */);
```

### Using multiple entities
An [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java) can be used much like a [Collection](http://docs.oracle.com/javase/8/docs/api/java/util/Collection.html).

Total entity count: ```container.getEntityCount()```

Stream entities: ```container.streamEntities()```

Stream entities (marked as type): ```container.streamEntitiesOfType(Animal.class);```

Stream entities ('cast' to type): ```container.streamEntitiesAsType(Animal.class);```

All entities ([Set](http://docs.oracle.com/javase/8/docs/api/java/util/Set.html)): ```container.getEntities()```

All entities (marked as type): ```container.getEntitiesOfType(Animal.class);```

All entities ('cast' to type): ```container.getEntitiesAsType(Animal.class);```

All entity IDs: ```container.getEntityIDs()```

Kill all entities: ```container.killEntities()```
