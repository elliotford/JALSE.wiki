### What is an [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/AttributeListener.java)?
An [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/AttributeListener.java) is a listener that is fired upon adding, changing or remove an attribute in an [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/AttributeContainer.java) (see [[Adding, getting and removing attributes]]). Like attributes an [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/AttributeListener.java) is assigned to an attribute name and type (see [[Creating an AttributeType]]). When a listener method is fired an [AttributeEvent](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/AttributeEvent.java) is created and supplied for the trigger.

### What is an [AttributeEvent](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/AttributeEvent.java)?
An [AttributeEvent](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/AttributeEvent.java) contains all the information about the specific trigger event. This includes attribute name, type, value and replaced attribute. As well as this the event contains the container that this event was fired from (which could be an [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java)).

### Creating a listener
[AttributeListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/AttributeListener.java)  is an ```interface``` with each method signifying a different trigger situation.
```java
void attributeAdded(final AttributeEvent<T> event);

void attributeChanged(final AttributeEvent<T> event);

void attributeRemoved(final AttributeEvent<T> event);
```
To avoid having to supply empty dummy implementations of each method [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/AttributeListener.java) methods are all ```default```. The below listener outputs the attribute value to the console whenever an attribute is added.
```java
AttributeListener<String> listener = new AttributeListener<String>() {

    @Override
    public void attributeAdded(final AttributeEvent<String> event) {
      System.out.println(event.getValue());
    }
}
``` 

### Adding a listener
This will associate the listener to the supplied attribute name and type.
```java
AttributeListener<String> listener = /* See above */

AttributeContainer container = new DefaultAttributeContainer();
container.addAttributeListener("username", Attributes.STRING_TYPE, listener);
```
There is a [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/NamedAttributeType.java) equivalent: ```container.addAttributeListener(NamedAttributeType, AttributeListener)```. 

### Triggering for an internal change
Some attributes are not immutable but it is still useful to know that they have changed. This has to be a manual process:
```java
AttributeContainer container = /* See above */
container.fireAttributeChanged("username", Attributes.STRING_TYPE);
```
This will manually fire the ```attributeChanged(AttributeEvent)``` method in the listener.

There is a [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/NamedAttributeType.java) equivalent: ```container.fireAttributeChanged(NamedAttributeType, AttributeListener)```. 

### Removing a listener
This is disassociate the listener from the supplied name and type.
```java
AttributeListener<String> listener = /* See above */

AttributeContainer container = /* See above */
container.removeAttributeListener("username", Attributes.STRING_TYPE, listener);
```
There is a [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/NamedAttributeType.java) equivalent: ```container.removeAttributeListener(NamedAttributeType, AttributeListener)```. 

### Using multiple listeners
[AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/AttributeContainer.java) offers similar management of [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes/AttributeListener.java)s as is does to attributes.

All listener names: ```container.getAttributeListenerNames()```

All listener types: ```container.getAttributeListenerTypes("username")```

All listeners for name and type: ```container.getAttributeListeners("username", Attributes.STRING_TYPE)```

Remove all listeners for name and type: ```container.removeAttributeListeners("username", Attributes.STRING_TYPE)```

Add all listeners from another container: ```container.addAllAttributeListeners(otherContainer)```

Removes all listeners: ```container.removeAllAttributeListeners()```