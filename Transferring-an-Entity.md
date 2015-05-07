### What does an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) transfer mean?
An [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) is held within an [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java) and this entity can be transferred to another container. Entities are also containers so this forms a tree structure and when an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) so this requires the ability to move an entity around without killing and re-creating it. The underlying [EntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityFactory.java) controls all tree manipulation (including transfers) so the methods that can be used to achieve this will be explained.

### Transferring the [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java)
A transfer can be done by both [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) and [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java).
```java
Entity e = /* To transfer */
EntityContainer dest = /* Destination */

e.transfer(dest);
```
or 
```java
UUID id = /* ID of entity to transfer*/
EntityContainer src = /* Source*/
EntityContainer dest = /* Destination */

src.transferEntity(id, dest);
```

This transfer should really call ```container.receiveEntity(Entity)``` but it depends on the implementation ([DefaultEntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/DefaultEntityContainer.java) does). 

### When it comes to listeners
An [EntityListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/EntityListener.java) methods are triggered when the entity tree is manipulated. ```entityTransferred(EventEvent)``` is fired when an entity is transferred within the tree. ```entityReceived(EntityEvent)``` is fired when an entity is received externally. Ultimately it is down to the [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java) implementation but the above is the desired behaviour.

### Additional information
For more information see [[What is an EntityFactory]].
