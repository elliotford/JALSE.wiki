### Overview
Attributes are typed key-value pairs such as ```username:String = Ellzord``` that are stored within containers.

### What is an [AttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeType.java)?
An [AttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeType.java) defines the value [Type](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Type.html) for an attribute value. Because it is backed by [Type](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Type.html) it can differentiate between ```Collection<String>``` and ```Collection<Integer>``` (see [[Creating an AttributeType]] for more information). Rather than pairing the [AttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeType.java) with the key name over and over [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/NamedAttributeType.java) can be used. The attribute utilities cover a bunch of useful type methods (see [Useful utility methods](#useful-utility-methods)).

### What is an [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java)?
An [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java) is an ```interface``` that provides all the method definitions for adding, removing and retrieving attribute values. There is a default implementation provided, [DefaultAttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/DefaultAttributeContainer.java), which is thread-safe and fully featured.

### What is an [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeListener.java)?
When attribute values are added, changed internally (manually fired) or removed an [AttributeEvent](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeEvent.java) is created and handed out to all [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeListener.java)s matching the name and type. There is an [AttributeAdapter](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeAdapter.java) listener provided with only empty methods for creating listeners with only certain methods (see [[Creating an AttributeListener]] for more information).

### Useful utility methods
For some handy attribute related methods see [Attributes](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/Attributes.java) ([API docs for Attributes](http://ellzord.github.io/JALSE/docs/jalse/attributes/Attributes.html)):
* Primitive [AttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeType.java)s
* Easy create primitive [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/NamedAttributeType.java)s
* Create unknown [AttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeType.java)
* Easy create simple [AttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeType.java)
* Empty [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java)
* Unmodifiable [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/attributes/AttributeContainer.java)

For recursive [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/AttributeListener.java)s see [Listeners](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/listeners/Listeners.java) ([API docs for Listeners](http://ellzord.github.io/JALSE/docs/jalse/listeners/Listeners.html)).
