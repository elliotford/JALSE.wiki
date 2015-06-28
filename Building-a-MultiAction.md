### What is a [MultiAction](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/MultiAction.java)?
A [MultiAction](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/MultiAction.java) an [Action](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/Action.java) that is built from multiple [Action](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/Action.java)s. This can be used to batch or order [Action](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/Action.java)s that cannot be performed out of sequence. See the [API docs](http://ellzord.github.io/JALSE/docs/index.html?jalse/actions/MultiAction.html) for more information about building multi-actions.

### What is an [ActionOperation](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/MultiAction.java)?
An [ActionOperation](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/MultiAction.java) is one or a number of [Action](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/Action.java)s combined with an [OperationType](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/MultiAction.java). The type tells the [MultiAction](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/MultiAction.java) how to deal with the [Action](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/Action.java)(s):

* PERFORM: the actions will be performed in sequence before proceeding.
* SCHEDULE: the actions will be scheduled before proceeding.
* SCHEDULE_AWAIT: the actions will be scheduled and all awaited before proceeding.

Creating the operation is easy: ```new ActionOperation<>(OperationType.PERFORM, /* Action */)```

### Building a [MultiAction](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/MultiAction.java)
A [MultiAction](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/MultiAction.java) can be built just as a [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html) can:
```java
MultiAction<?> multi = new MultiAction<>();
multi.add(new ActionOperation<>(OperationType.PERFORM, /* Action */));
multi.add(new ActionOperation<>(OperationType.SCHEDULE, /* Action */));
```
[MultiAction](https://github.com/Ellzord/JALSE/blob/master/src/main/java/jalse/actions/MultiAction.java) also provides a builder class:
```java
MultiAction<?> multi = new MultiAction.Builder<?>().addPerform(/* Action */).addSchedule(/* Action */).build();
```
For simple chains there is also: ```MultiAction.buildChain(/* Actions */)```