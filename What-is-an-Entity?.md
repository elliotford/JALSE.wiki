### Overview
An [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/Entity.java) represents an agent within the system. Entities are [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/attributes/AttributeContainer.java)s and [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/EntityContainer.java)s - this means they can have both attributes and child entities (tree structure).

### What is an Entity type?
An entity type is a subclass of [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/Entity.java) that conforms to the what is defined in [[Creating an Entity type]]. The type system allows for the dynamic entities to be used as specific types with defined methods. Entities can also be marked as multiple types that can be added/removed at run-time - which can be used for filtering.

### What is an [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/EntityContainer.java)?
An EntityContainer is an Entity store that can also create and transfer entities. There is a default implementation available: [DefaultEntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/DefaultEntityContainer.java).

### What is an [EntityListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/listeners/EntityListener.java)?
When entities are created, transfered or killed an [EntityEvent](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/listeners/EntityEvent.java) is created and handed out to all [EntityListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/listeners/EntityListener.java)s for that container. There is an [EntityAdapter](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/listeners/EntityAdapter.java) listener provided with only empty methods for creating listeners with only certain methods (see [[Creating an EntityListener]] for more information).

### What is an [EntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/EntityFactory.java)?
Each EntityContainer is backed by an EntityFactory which provides controls the addition or removal of entities from the entity tree. There should only be one factory instance per tree - by default JALSE uses [DefaultEntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/DefaultEntityFactory.java) and it creates [DefaultEntity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/DefaultEntity.java) instances.

### Useful utility methods
For some handy entity related methods see [Entities](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/Entities.java) ([API docs for Entities](http://ellzord.github.io/JALSE/docs/jalse/entities/Entities.html)):
* 'cast' entity as type
* Get Type ancestry
* Empty EntityContainer
* Unmodifiable EntityContainer
* Walk the entity tree
* Recursive operations on tree

For recursive EntityListeners see [Listeners](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/listeners/Listeners.java) ([API docs for Listeners](http://ellzord.github.io/JALSE/docs/jalse/listeners/Listeners.html)).