### What is an AttributeContainer?
An [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/attributes/AttributeContainer.java) ([API docs](http://ellzord.github.io/JALSE/docs/jalse/attributes/AttributeContainer.html)) is a store for attributes. An [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/Entity.java) is an AttributeContainer although the container is useful on its own. JALSE offers a default implementation of AttributeContainer, [DefaultAttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/attributes/DefaultAttributeContainer.java), which can also be used to create your own Entity implementation.

```java
AttributeContainer container = new DefaultAttributeContainer();
```

AttributeContainer uses a attribute name with an [AttributeType]() or [NamedAttributeType]() for a unique key (see [[Creating an AttributeType]]). When attributes are added, changed or move they trigger listener events (see [[Creating an AttributeListener]]).

### Adding attributes
Adding an attribute assigns a value to the name and type key. This will replace the previously associated value.
```java
String previous = container.addAttribute("username", Attributes.STRING_TYPE, "Ellzord");
```
or
```java
Optional<String> optPrevious = container.addOptAttribute("username", Attributes.STRING_TYPE, "Ellzord");
```
There are NamedAttributeType equivalents: ```container.addAttribute(NamedAttributeType, Object)``` and ```container.addOptAttribute(NamedAttributeType, Object)```.

### Getting attributes

### Removing attributes

### Using multiple attributes