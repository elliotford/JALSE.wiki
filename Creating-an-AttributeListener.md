### What is an [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeListener.java)?
An [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeListener.java) is a listener that is fired upon adding, changing or remove an attribute in an [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java) (see [[Adding, getting and removing attributes]]). Like attributes an [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeListener.java) is assigned to an attribute name and type (see [[Creating an AttributeType]]). When a listener method is fired an [AttributeEvent](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeEvent.java) is created and supplied for the trigger.

### What is an [AttributeEvent](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeEvent.java)?
An [AttributeEvent](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeEvent.java) contains all the information about the specific trigger event. This includes attribute name, type, value and replaced attribute. As well as this the event contains the container that this event was fired from (which could be an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java)).

### Creating a listener
[AttributeListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeListener.java)  is an ```interface``` with each method signifying a different trigger situation.
```java
AttributeListener<String> listener = new AttributeListener<String>() {
  
    @Override
    public void attributeAdded(final AttributeEvent<String> event) {
      System.out.println(event.getValue());
    }

    @Override
    public void attributeChanged(final AttributeEvent<String> event) {}

    @Override
    public void attributeRemoved(final AttributeEvent<String> event) {}
};
```
This listener outputs the attribute value to the console whenever an attribute is added. To avoid having to supply empty methods [AttributeAdapter](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeAdapter.java) is an ```abstract``` class that implements all of the methods from [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeListener.java) (empty like above).
```java
AttributeListener<String> listener = new AttributeAdapter<String>() {

    @Override
    public void attributeAdded(final AttributeEvent<String> event) {
      System.out.println(event.getValue());
    }
}
```
This above is equivalent to the first listener defined. 

### Adding a listener
This will associate the listener to the supplied attribute name and type.
```java
AttributeListener<String> listener = /* See above */

AttributeContainer container = new DefaultAttributeContainer();
container.addAttributeListener("username", Attributes.STRING_TYPE, listener);
```
There is a [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/NamedAttributeType.java) equivalent: ```container.addAttributeListener(NamedAttributeType, AttributeListener)```. 

### Triggering for an internal change
Some attributes are not immutable but it is still useful to know that they have changed. This has to be a manual process:
```java
AttributeContainer container = /* See above */
container.fireAttributeChanged("username", Attributes.STRING_TYPE);
```
This will manually fire the ```attributeChanged(AttributeEvent)``` method in the listener.

There is a [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/NamedAttributeType.java) equivalent: ```container.fireAttributeChanged(NamedAttributeType, AttributeListener)```. 

### Removing a listener
This is disassociate the listener from the supplied name and type.
```java
AttributeListener<String> listener = /* See above */

AttributeContainer container = /* See above */
container.removeAttributeListener("username", Attributes.STRING_TYPE, listener);
```
There is a [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/NamedAttributeType.java) equivalent: ```container.removeAttributeListener(NamedAttributeType, AttributeListener)```. 

### Using multiple listeners
[AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java) offers similar management of [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeListener.java)s as is does to attributes.

All listener names: ```container.getAttributeListenerNames()```

All listener types: ```container.getAttributeListenerTypes("username")```

All listeners for name and type: ```container.getAttributeListeners("username", Attributes.STRING_TYPE)```

Remove all listeners for name and type: ```container.removeAttributeListeners("username", Attributes.STRING_TYPE)```

Add all listeners from another container: ```container.addAllAttributeListeners(otherContainer)```

Removes all listeners: ```container.removeAllAttributeListeners()```
