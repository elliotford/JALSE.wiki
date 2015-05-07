### How to use this wiki
JALSE is spilt up into 4 major components [attributes](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/attributes), [entities](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/entities), [actions](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions) and [tags](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/tags) and each of these components can be individually - this is reflected in this wiki. The TOC (right) will break up each of these 4 main sections into smaller chunks (mostly made up of code snippets).

### What are Attributes, Entities, Actions and Tags?
* [[What are attributes?]]
* [[What is an Entity?]]
* [[What is an Action?]]
* [[What is a Tag?]]

### Tree root
A [JALSE](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/JALSE.java) instance is the root of the tree - this can be used to create the top level entities, process the entire tree and control the [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/ActionEngine.java) (see [[What is a JALSE?]] for more information).

### Changing what's under the hood
By default JALSE works out of the box (providing many default implementations) - this coupled by the separation of the above 4 main sections means these components can often be swapped out in singularity (see [[Extending or customising JALSE]] for more information).

### The future
See [[Future changes]]!
