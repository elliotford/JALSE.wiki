### Overview
A [JALSE](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/JALSE.java) instance is the root of the tree - this can be used to create the top level entities, process the entire tree and control the [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/ActionEngine.java). [JALSE](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/JALSE.java) must be provided an [EntityFactory](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityFactory.java) and [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/ActionEngine.java) that it flows down the tree.

[JALSE](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/JALSE.java) is an [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/EntityContainer.java) so can be the direct parent of an [Entity](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities/Entity.java).

### What is a [JALSEBuilder](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/JALSEBuilder.java)?
JALSE is designed to work out of the box but be abstract enough that custom implementations can be used. [JALSEBuilder](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/JALSEBuilder.java) can be used to configure (or replace) the default implementations and build a [JALSE](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/JALSE.java) instance. This allows the default implementations to be used easily and support a range of different situations (see [[Building a JALSE instance]]).

### Additional information
For more information about creating and using custom JALSE implementations see [[Extending or customising JALSE]].
