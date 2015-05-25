### What is an [EntityListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityListener.java)?
An [EntityListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityListener.java) is a listener that is fired upon creation, transfer or death of an [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) within in an [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityContainer.java) (see [[Creating, getting and killing entities]] and [[Transferring an Entity]]). When a listener method is fired an [EntityEvent](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityEvent.java) is created and supplied for the trigger.

### What is an [EntityEvent](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityEvent.java)?
An [EntityEvent](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityEvent.java) contains all the information about the specific trigger event. An event contains the [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) and the container that this event was fired from (which could be an [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java)).

### Creating a listener
[EntityListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityListener.java) is an ```interface``` with each method signifying a different trigger situation.
```java
void entityCreated(final EntityEvent event)

void entityKilled(final EntityEvent event)

void entityReceived(final EntityEvent event)

void entityTransferred(final EntityEvent event)
```
To avoid having to supply empty dummy implementations of each method [EntityListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityListener.java) methods are all ```default```. The below listener outputs the entity ID of every newly created entity:
```java
EntityListener listener = new EntityListener() {

    @Override
    public void entityCreated(final EntityEvent event) {
        System.out.println(event.getEntity().getID());
    }
}
```

### Adding a listener
This will associate the listener to the [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityContainer.java)
```java
EntityListener listener = /* See above */

EntityContainer container = new DefaultEntityContainer();
container.addEntityListener(listener);
```

### Removing a listener
This is disassociate the listener from the container.
```java
EntityListener listener = /* See above */

EntityContainer container = /* Previously created container */
container.removeEntityListener(listener);
```

### Using multiple listeners
[EntityContainer](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityContainer.java) offers similar management of [EntityListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityListener.java)s as is does to entities.

All listeners: ```container.getEntityListeners()```

Remove listeners: ```container.removeEntityListeners()```
