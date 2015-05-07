### What is an [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java)?
An [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/attributes/AttributeContainer.html)) is a store for attributes. An [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) is an [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java) although the container is useful on its own. JALSE offers a default implementation of [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java), [DefaultAttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/DefaultAttributeContainer.java), which can also be used to create your own [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) implementation.

```java
AttributeContainer container = new DefaultAttributeContainer();
```

[AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java) uses a attribute name with an [AttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeType.java) or [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/NamedAttributeType.java) for a unique key (see [[Creating an AttributeType]]). When attributes are added, changed or move they trigger listener events (see [[Creating an AttributeListener]]).

### Adding attributes
Adding an attribute assigns a value to the name and type key. This will replace the previously associated value.
```java
String previous = container.setAttribute("username", Attributes.STRING_TYPE, "Ellzord");
```
or
```java
Optional<String> optPrevious = container.setOptAttribute("username", Attributes.STRING_TYPE, "Ellzord");
```
There are [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/NamedAttributeType.java) equivalents: ```container.setAttribute(NamedAttributeType, Object)``` and ```container.setOptAttribute(NamedAttributeType, Object)```.

### Getting attributes
Gets an attribute (if any) associated to the name and type key.
```java
String value = container.getAttribute("username", Attributes.STRING_TYPE);
```
or
```java
Optional<String> optValue = container.getOptAttribute("username", Attributes.STRING_TYPE);
```
There are [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/NamedAttributeType.java) equivalents: ```container.getAttribute(NamedAttributeType)``` and ```container.getOptAttribute(NamedAttributeType)```

There are also ```container.hasAttribute(String, AttributeType)``` and ```container.hasAttribute(NamedAttributeType)``` for convenience.

### Removing attributes
Removes an attribute (if any) associated to the name and type key.
```java
String oldValue = container.removeAttribute("username", Attributes.STRING_TYPE);
```
or
```java
Optional<String> optOldValue = container.removeOptAttribute("username", Attributes.STRING_TYPE);
```
There are [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/NamedAttributeType.java) equivalents: ```container.removeAttribute(NamedAttributeType)``` and ```container.removeOptAttribute(NamedAttributeType)```.

### Using multiple attributes
An [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java) can be used much like a [Collection](http://docs.oracle.com/javase/8/docs/api/java/util/Collection.html).

Total attribute count: ```container.getAttributeCount()```

Stream attributes: ```container.streamAttributes()```

All attributes ([Set](http://docs.oracle.com/javase/8/docs/api/java/util/Set.html)): ```container.getAttributes()```

All attribute names: ```container.getAttributeNames()```

All attribute types for a name: ```container.getAttributeTypes("username")```

Add all attributes from another container: ```container.addAllAttributes(otherContainer)```

Remove all attributes: ```container.removeAttributes()```
