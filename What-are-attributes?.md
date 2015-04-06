### Overview
Attributes are typed key-value pairs such as ```username:String = Ellzord``` that are stored within containers.

### What is an [AttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/attributes/AttributeType.java)?
An AttributeType defines the value [Type](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Type.html) for an attribute value. Because it is backed by Type it can differentiate between ```Collection<String>``` and ```Collection<Integer>``` (see [[Creating an AttributeType]] for more information). Rather than pairing the AttributeType with the key name over and over [NamedAttributeType](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/attributes/NamedAttributeType.java) can be used. The attribute utilities cover a bunch of useful type methods (see [Useful utility methods](#Useful-utility-methods)).

### What is an [AttributeContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/attributes/AttributeContainer.java)?

### What is an [AttributeListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/listeners/AttributeListener.java)?

### Useful utility methods