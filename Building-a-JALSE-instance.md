### What is a [JALSE](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSE.java) instance?
A [JALSE](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSE.java) instance is the root of the tree - this can be used to create the top level entities, process the entire tree and control the [ActionEngine](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/actions/ActionEngine.java) (see [[What is a JALSE?]] for more information).

```java
JALSEBuilder builder = JALSEBuilder.newBuilder();
```

### Setting the ID
[JALSE](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSE.java) is an [Identifiable](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/misc/Identifiable.java) so it must have an ID:
```java
// Random ID
builder.setRandomID();
// Dummy ID (00000000-0000-0000-0000-000000000000)
builder.setDummyID();
// Specific ID
builder.setID(/* Some ID */);
```

### Setting the [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) limit
[JALSE](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSE.java) is an [EntityContainer](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityContainer.java) so an [EntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityFactory.java) is required to populate the tree. [JALSEBuilder](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSEBuilder.java) supplies a [DefaultEntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/DefaultEntityFactory.java) instance and [DefaultEntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/DefaultEntityFactory.java) takes in an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) limit:
```java
// Integer.MAX_VALUE
builder.setNoEntityLimit();
// Limit of 15
builder.setEntityLimit(15);
```

### Setting the [ActionEngine](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/actions/ActionEngine.java)
[JALSE](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSE.java) is an [ActionEngine](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/actions/ActionEngine.java) and wraps an engine instance. This [ActionEngine](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/actions/ActionEngine.java) instance is supplied to the [EntityFactory](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/EntityFactory.java).

Constructing a [ThreadPoolActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ThreadPoolActionEngine.java):
```java
// new ThreadPoolActionEngine(4)
builder.setThreadPoolEngine().setParallelism(4);
// new ThreadPoolActionEngine(1)
builder.setThreadPoolEngine().setSingleThread();
```

Constructing a [ForkJoinActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ForkJoinActionEngine.java):
```java
// new ForkJoinActionEngine(4)
builder.setForkJoinActionEngine().setParallelism(4);
// new ForkJoinActionEngine()
builder.setForkJoinActionEngine().setParallelismToProcessors();
```

Constructing a [ManualActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ManualActionEngine.java):
```java
// new ManualActionEngine()
builder.setManualActionEngine();
```

Using the common pool engine (see [[Picking an ActionEngine implementation]]):
```java
// ForkJoinActionEngine.commonPoolEngine()
builder.setCommonPoolEngine();
```

### Building the instance
Below is an example of building a [JALSE](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSE.java) instance using a random ID, [ThreadPoolActionEngine](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/actions/ThreadPoolActionEngine.java) with 8 threads and an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) limit of 50:
```java
JALSE jalse = JALSEBuilder.newBuilder().setRandomID().setThreadPoolEngine().setParallelism(8).setEntityLimit(50).build();
```

### Building default instances
All of the [JALSEBuilder](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSEBuilder.java) (see [API docs](http://ellzord.github.io/JALSE/docs/jalse/JALSEBuilder.html)) default build configurations use a random ID with no [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) limit but different [ActionEngine](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/actions/ActionEngine.java)s.

Common pool engine: ```JALSEBuilder.buildCommonPoolJALSE()```

Manual engine: ```JALSEBuilder.buildManualJALSE()```

Thread pool engine (single thread): ```JALSEBuilder.buildSingleThreadedJALSE()```
