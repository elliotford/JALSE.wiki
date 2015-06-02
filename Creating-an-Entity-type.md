### What is an [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) type?
This is a subclass of [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) (outlined below). An [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java)  type can be used to 'cast' an entity to a different type - allowing entities to be used in an OO fashion.

By default when proxied (via [DefaultEntityProxyFactory](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/DefaultEntityProxyFactory.java)) [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) type methods are resolved into [EntityMethod]()s. This is done by [EntityFunctionResolver](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/functions/EntityFunctionResolver.java) which reads the annotations from the [Entity annotations](https://github.com/Ellzord/JALSE/tree/master/src/main/java/jalse/entities/annotations) package.

### What makes an [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) type?
An Entity type is a subclass of the ```interface``` [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) (see [EntityFunctionResolver API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/functions/EntityFunctionResolver.html)).

An [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) type must be a subclass of [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) or another [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) type (```interface```). As well as ```default``` methods the following methods with annotations will resolve:
  * [SetAttribute](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/annotations/SetAttribute.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/functions/SetAttributeFunction.html))
  * [GetAttribute](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/annotations/GetAttribute.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/functions/GetAttributeFunction.html))
  * [GetEntity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/annotations/GetEntity.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/functions/GetEntityFunction.html))
  * [NewEntity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/annotations/NewEntity.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/annotations/NewEntity.html))
  * [GetEntities](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/annotations/GetEntities.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/functions/GetEntitiesFunction.html))
  * [StreamEntities](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/annotations/StreamEntities.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/functions/StreamEntitiesFunction.html))
  * [KillEntity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/annotations/KillEntity.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/functions/KillEntityFunction.html))
  * [KillEntities](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/annotations/KillEntities.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/functions/KillEntitiesFunction.html))
  * [UnmarkAsType](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/annotations/UnmarkAsType.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/functions/UnmarkAsTypeFunction.html))
  * [MarkAsType](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/annotations/MarkAsType.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/functions/MarkAsTypeFunction.html))
  * [ScheduleForActor](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/annotations/ScheduleForActor.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/functions/ScheduleForActorFunction.html))

In most cases a ```UUID``` parameter can be substituted for an [EntityID](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/annotations/EntityID.java) annotation (see [API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/annotations/EntityID.html)). This annotation is [repeatable](https://docs.oracle.com/javase/tutorial/java/annotations/repeating.html) and provides several means to create a new ```UUID``` instance (constructor, random or ```fromString()```).

```java
@EntityID(mostSigBits = 0, leastSigBits = 1)
public Hero getHero();
```

### Example [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) types
The most basic types can be used to mark or group entities for processing - so require no methods at all.
```java
public interface Animal extends Entity{}
public interface FlyingAnimal extends Animal{}
```

Entity types can be bean-like with getters and setters.
```java
public interface Friend extends Entity {

  @GetAttribute
  String getName();

  @SetAttribute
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

  @KillEntities
  void killFriends();

  @KillEntity
  boolean killFriend(UUID id);

  @GetEntity
  Friend getFriend(UUID id);
}
```

Default methods allow [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java)  types to be used similarly to concrete classes.
```java
public interface WingedBeast extends Entity {

  default void takeFlight() {
    /* Set flying */
  }
}
```

### Marking an [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) as type
An [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) can be marked as multiple types (for easy filtering).
```java
Entity e; // Previously created entity
e.markAsType(FlyingAnimal.class);
```
[Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) type inheritance still applies:
```java
assert e.isMarkedAsType(Animal.class);
``` 
Marked entities can be used to filter entities of that type:
```java
jalse.streamEntitiesOfType(Animal.class).forEach(/* feed */);
```

Marking and unmarking entities with different types trigger [EntityTypeEvent](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityTypeEvent.java)s (see [[Creating an EntityTypeListener]]).

## 'casting' an [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) as type.
Entities can be 'cast' to a particular type and used as such without error. This is because [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) type methods are translated into [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/AttributeContainer.java) and [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityContainer.java) methods.
```java
Entity e; // Previously created entity
FlyingAnimal fa = Entities.asType(e, FlyingAnimal.class);
```
or
```java
FlyingAnimal fa = e.asType(FlyingAnimal.class(;
```

## Multiple [Entity]() types
Entities can have many types and these can be easily obtained:
```java
Set<Class<? extends Entity>> types = e.getMarkedAsTypes();

Stream<Class<? extends Entity>> typeStream = e.streamMarkedAsTypes();
```

All types can also easily be dropped:
```java
e.unmarkAsAllTypes();
```