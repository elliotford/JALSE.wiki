### What is an [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)?
An [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) is like [Runnable](http://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html) but for an [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java) (see [[Creating an Action]] for more information).

### What is an [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java)?
An [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java) is used to schedule and execute [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s. 

There are several default [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java) implementations availaible but this page will use the default common pool engine for the examples (see [[Picking an ActionEngine implementation]] for more information).

```java
ActionEngine engine = ForkJoinActionEngine.commonPoolEngine();
```

### Creating a [MutableActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/MutableActionContext.java)
A [MutableActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/MutableActionContext.java) is constructed for an [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) and it is used for binding information, scheduling, awaiting and cancelling execution. Here the context is created:
```java
Action<?> action = /* Some action */
MutableActionContext<?> context = engine.newContext(action);
```

A context can also be created referencing a specific actor (typed):
```java
Action<String> strAction = /* Some action */
MutableActionContext<String> context = engine.newContext(action, "Ellzord");
```

### Binding in additional information
[MutableActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/MutableActionContext.java) is a subclass of [MutableActionBindings](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/MutableActionBindings.java) so information can be bound directly to the context (key-value pairs):
```java
context.put("framework", "JALSE");
```
[ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java) provides a set of bindings for the entire engine - these are copied to the context on creation. So adding the information to the engine bindings before creating the context could also achieve the same result:
```java
engine.putInBindings("framework", "JALSE");
```
This is most useful for information not unique to a specific [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) instance but many.

### Scheduling an [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)
The [MutableActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/MutableActionContext.java) set all of the execution parameters before scheduling the [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java). This includes initial delay ```context.setInitialDelay(long, TimeUnit)``` and repeat period ```context.setPeriod(long, TimeUnit)```. The [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) can be scheduled as shown below:
```java
context.schedule();
````
[ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java) provides a way to create and schedule an [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) easily: ```engine.schedule(/* some action */)```.

### Awaiting an [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s completion
A scheduled [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) can be awaited:
```java
context.await();
```
This will await either completion or cancellation. The [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) can be both scheduled and awaited using ```context.scheduleAndAwait()```.

### Cancelling an [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)
A scheduled [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) can be cancelled:
```java
context.cancel();
```

### Additional information
[ActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionContext.java) also provides methods for checking the execution state of an [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) (see [API docs](http://ellzord.github.io/JALSE/docs/jalse/actions/ActionContext.html)).
