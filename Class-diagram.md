### Overview
JALSE is spilt up into 4 major components [attributes](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes), [entities](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities), [actions](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions) and [tags](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/tags) and all of these components can be use individually.

### What are Attributes, Entities, Actions and Tags?
* [[What are attributes?]]
* [[What is an Entity?]]
* [[What is an Action?]]
* [[What is a Tag?]]

### The tree
When JALSE is used in its entirety it creates a tree-like data structure where the [JALSE](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/JALSE.java) instance (see [[What is a JALSE instance?]]) is the root and entities make up the branches and leaves. This is why both [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java) and [JALSE](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/JALSE.java) are [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityContainer.java)s - they both hold entities!

 

### Model Key
![Model key](https://github.com/Ellzord/JALSE/blob/master/jalse-model-key.png)

### Model
![Model](https://github.com/Ellzord/JALSE/blob/master/jalse-model.png)

See [API doc](http://ellzord.github.io/JALSE/docs/)
