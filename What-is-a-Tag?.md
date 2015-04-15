### Overview
[Tag](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Tag.java)s are used to represent internal state information (and these stored within a [Taggable](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Taggable.java)). These are intended to be used mainly by custom JALSE implementations (specifically [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/Entity.java) where type proxies cannot be cast to concrete classes).


### [Tag](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Tag.java)s currently in use
The default JALSE implementations currently only use the following [Tag](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Tag.java)s:
* [EntityType](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/EntityType.java) for marking an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/Entity.java) as a type.
* [Parent](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Parent.java) for keeping track of the parent [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/entities/EntityContainer.java) [UUID](http://docs.oracle.com/javase/8/docs/api/java/util/UUID.html).

### What is a [Taggable](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Taggable.java)?
A [Taggable](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Taggable.java) is a [Tag](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Tag.java) store providing read only access. This is so the [Tag](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Tag.java)s can be read and not manipulated as they represent state. See below for usage:
```java
Taggable taggable = /* Some Taggable */

// Set to iterate through
Set<Tag> tags = taggable.getTags();

// Stream to process
Stream<Tag> tagStream = taggable.streamTags();
```

### Additional information
[TagTypeSet](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/TagTypeSet.java) is a [Set](http://docs.oracle.com/javase/8/docs/api/java/util/Set.html) implementation that provides a means to manage [Tag](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Tag.java)s by type. This can be used to create your own [Taggable](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/tags/Taggable.java) implementation.