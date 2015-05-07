### Overview
An [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) represents an agent within the system. Entities are [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java)s and [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java)s - this means they can have both attributes and child entities (tree structure).

### What is an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) type?
An entity type is a subclass of [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) that conforms to the what is defined in [[Creating an Entity type]]. The type system allows for the dynamic entities to be used as specific types with defined methods. Entities can also be marked as multiple types that can be added/removed at run-time - which can be used for filtering.

### What is an [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java)?
An [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java) is an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) store that can also create and transfer entities. There is a default implementation available: [DefaultEntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/DefaultEntityContainer.java).

### What is an [EntityListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/EntityListener.java)?
When entities are created, transfered or killed an [EntityEvent](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/EntityEvent.java) is created and handed out to all [EntityListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/EntityListener.java)s for that container. There is an [EntityAdapter](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/EntityAdapter.java) listener provided with only empty methods for creating listeners with only certain methods (see [[Creating an EntityListener]] for more information).

### What is an [EntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityFactory.java)?
Each [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java) is backed by an [EntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityFactory.java) which provides controls the addition or removal of entities from the entity tree. There may only be one factory instance per tree - by default JALSE uses [DefaultEntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/DefaultEntityFactory.java) and it creates [DefaultEntity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/DefaultEntity.java) instances (see [[What is an EntityFactory]] for more information).

### Useful utility methods
For some handy [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) related methods see [Entities](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entities.java) ([API docs for Entities](http://ellzord.github.io/JALSE/docs/jalse/entities/Entities.html)):
* 'cast' [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) as type
* Get [Type](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Type.html) ancestry
* Empty [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java)
* Unmodifiable [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java)
* Walk the [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) tree
* Recursive operations on tree

For recursive [EntityListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/EntityListener.java)s see [Listeners](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/Listeners.java) ([API docs for Listeners](http://ellzord.github.io/JALSE/docs/jalse/listeners/Listeners.html)).
