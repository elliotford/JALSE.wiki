### What is an EntityContainer?
An [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/EntityContainer.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/entities/EntityContainer.html)) is a store for entities. An [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/Entity.java) is also an Entity container (tree structure). JALSE offers a default implementation of EntityContainer, [DefaultEntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/DefaultEntityContainer.java), which can also be used to create your own Entity implementation.

```java
EntityContainer container = new DefaultEntityContainer();
```
When entities are created, transfered or killed they trigger listener events (see [[Creating an EntityListener]]).
