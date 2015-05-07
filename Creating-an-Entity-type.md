### What is an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) type?
This is a subclass of [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) (outlined below). An [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java)  type can be used to 'cast' an entity to a different type - allowing entities to be used in an OO fashion.

### What makes an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) type?
An Entity type is a subclass of the ```interface``` [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) (see [EntityProxies API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/EntityProxies.html)).

An [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) subclass can have the following method definitions: 
  1. Setting an Attribute of type (will remove if argument passed is ```null```).
  2. Getting an Attribute of type. 
  3. Getting an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) as type. 
  4. Creating a new [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) of type. 
  5. Getting a [Set](http://docs.oracle.com/javase/8/docs/api/java/util/Set.html) of all of the child entities of or as type.
  6. Getting a [Stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html) of all of the child entities of or as type.

For an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) proxy to be created the type be validated: 
  1. All attributes types must not be primitives (can be null).
  2. Can only have super types that are (or are subclasses of) [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java). 
  3. Must only contain default or annotated methods:
    * [SetAttribute](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/annotations/SetAttribute.java) 
    * [GetAttribute](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/annotations/GetAttribute.java)
    * [GetEntity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/annotations/GetEntity.java)
    * [NewEntity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/annotations/NewEntity.java)
    * [GetEntities](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/annotations/GetEntities.java)
    * [StreamEntities](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/annotations/StreamEntities.java)

### Example [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) types
The most basic types can be used to mark or group entities for processing - so require no methods at all.
```java
public interface Animal extends Entity{}
public interface FlyingAnimal extends Animal{}
```

Entity types can be bean-like with getters and setters.
```java
public interface Friend extends Entity {

  @GetAttribute("name")
  String getName();

  @SetAttribute("name")
  void setName(String name);
}
```

Entities can manage other entities (which may be typed).
```java
public interface FriendshipCircle extends Entity {

  @StreamEnitites
  Stream<Friend> streamFriends();

  @GetEntities
  Set<Friend> getFriends();

  @NewEntity
  Friend newFriend();
}
```

Default methods allow [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java)  types to be used similarly to concrete classes.
```java
public interface WingedBeast extends Entity {

  default void takeFlight() {
    /* Set flying */
  }
}
```

### Marking an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) as type
An [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) can be marked as multiple types (for easy filtering).
```java
Entity e; // Previously created entity
e.markAsType(FlyingAnimal.class);
```
[Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) type inheritance still applies:
```java
assert e.isMarkedAsType(Animal.class);
``` 
Marked entities can be used to filter entities of that type:
```java
jalse.streamEntitiesOfType(Animal.class).forEach(/* feed */);
```

## 'casting' an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) as type.
Entities can be 'cast' to a particular type and used as such without error. This is because [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) type methods are translated into [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java) and [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java) methods.
```java
Entity e; // Previously created entity
FlyingAnimal fa = Entities.asType(e, FlyingAnimal.class);
```
or
```java
FlyingAnimal fa = e.asType(FlyingAnimal.class(;
```
