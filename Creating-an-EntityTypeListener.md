### What is an [EntityTypeListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityTypeListener.java)?
An [EntityTypeListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityTypeListener.java) is a listener that is fired upon marking and unmarking of [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) types (see [[Creating an Entity type]]). When a listener method is fired an [EntityTypeEvent](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityTypeEvent.java) is created and supplied for the trigger.

### What is an [EntityTypeEvent](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityTypeEvent.java)?
An [EntityTypeEvent](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityTypeEvent.java) contains all the information about the specific trigger event. An event contains the [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java), the changed type and any dependant type changes (inheritance applies so parent types may be added if missing).

### Creating a listener
[EntityTypeListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityTypeListener.java) is an ```interface``` with each method signifying a different trigger situation.
```java
void entityMarkedAsType(final EntityTypeEvent event)

void entityUnmarkedAsType(final EntityTypeEvent event)
```
To avoid having to supply empty dummy implementations of each method [EntityTypeListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityTypeListener.java) methods are all ```default```. The below listener outputs the type of every newly marked type:
```java
EntityTypeListener listener = new EntityTypeListener() {

    @Override
    public void entityMarkedAsType(final EntityTypeEvent event) {
        System.out.println(event.getTypeChange());
    }
}
```

### Adding a listener
This will associate the listener to the [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java)
```java
EntityTypeListener listener = /* See above */

Entity entity = /* Previously created entity */
entity.addEntityTypeListener(listener);
```

### Removing a listener
This is disassociate the listener from the entity.
```java
EntityTypeListener listener = /* See above */

Entity entity = /* Previously created entity */
entity.removeEntityTypeListener(listener);
```
### Using multiple listeners
[Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) offers multiple management of [EntityTypeListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityTypeListener.java)s.

All listeners: ```entity.getEntityTypeListeners()```

Remove listeners: ```entity.removeEntityTypeListeners()```