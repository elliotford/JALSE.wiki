### Why extend or customise JALSE
JALSE was designed with modular abstraction in mind. Each of the core components can be used to some extent on their own but together create the dynamic [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) tree.

The most common use-case for customisation is the backing [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) and [EntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityFactory.java) implementation.

### Creating a custom [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java)
The default [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java) implementation is [DefaultAttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/DefaultAttributeContainer.java). [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java) provides a lot of ```default``` methods to make creating your own implementation easier.

### Creating a custom [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java)
The default [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java) implementations and creating a custom one is covered in [[Picking an ActionEngine implementation]].

### Creating a custom [EntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityFactory.java)
The default [EntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityFactory.java) implementation is [DefaultEntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/DefaultEntityFactory.java) - this factory uses the common pool engine (see [[Picking an ActionEngine implementation]]) and creates [DefaultEntity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/DefaultEntity.java) instances. The factory handles creating, transferring and killing entities so tree control starts here.

### Creating a custom [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java)
The default [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) implementation is [DefaultEntity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/DefaultEntity.java) (supplied by [DefaultEntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/DefaultEntityFactory.java)). It is built using [DefaultAttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/DefaultAttributeContainer.java), [DefaultEntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/DefaultEntityContainer.java), [DefaultActionScheduler](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/DefaultActionScheduler.java) and [TagTypeSet](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/TagTypeSet.java) - all ```protected``` fields.

### Creating a custom [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java)
The default [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java) implementation is [DefaultEntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/DefaultEntityContainer.java). This is used by [JALSE](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSE.java) and is the top level container.

### Creating a custom [Taggable](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Taggable.java)
There is no default [Taggable](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Taggable.java) implementation but [TagTypeSet](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/TagTypeSet.java) is provided for handling [Tag](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Tag.java)s by type.

### Useful utilities
* [Attributes](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/Attributes.java) (see [API docs](http://ellzord.github.io/JALSE/docs/index.html?jalse/attributes/Attributes.html)) for both [AttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeType.java) and [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/NamedAttributeType.java) related functionality.
* [Actions](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Actions.java) (see [API docs](http://ellzord.github.io/JALSE/docs/index.html?jalse/actions/Actions.html)) for a variety of [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) related functionality.
* [Entities](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entities.java) (see [API docs](http://ellzord.github.io/JALSE/docs/index.html?jalse/entities/Entities.html)) for [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) related functionality.

### Using the custom implementations
[JALSE](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSE.java) takes in both [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java) and [EntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityFactory.java) as arguments so different implementations can be used with minimal effort (see [JALSEBuilder](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSEBuilder.java)). It means that you may change just the bits you care about - such as what executes the [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s or what [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) instance is created without affecting how JALSE is used externally.

### Ideas for custom implementations
* RMI [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java)
* RMI [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java)
* Cached [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java)
* DB [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java)
