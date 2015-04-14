### What is an [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/actions/Action.java)?
An [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/actions/Action.java) is like [Runnable](http://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html) but for an [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/actions/ActionEngine.java) (see [[Creating an Action]] for more information).

### What is an [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/actions/ActionEngine.java)?
An [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/actions/ActionEngine.java) is used to schedule and execute [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/actions/Action.java)s. 

There are several default [ActionEngine]() implementations availaible but this page will use the default common pool engine for the examples (see [[Picking an ActionEngine implementation]] for more information).

```java
ActionEngine engine = ForkJoinActionEngine.commonPoolEngine();
```

### Creating a [MutableActionContext]()
An [MutableActionContext]()

### Binding in additional information

### Scheduling an [Action]()

### Awaiting an [Action]()s completion

### Cancelling an [Action]()

### Additional information