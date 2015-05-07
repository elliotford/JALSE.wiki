### What is a multi-action?
A multi-action is an [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) that is built from multiple [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s. This can be used to batch or order [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s that cannot be performed out of sequence. See the [API docs](http://ellzord.github.io/JALSE/docs/index.html?jalse/actions/MultiActionBuilder.html) for more information about building multi-actions.

### Chaining [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s
[Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s can be added at any point of the multi-action chain: ```MultiActionBuilder.then(Action)``` or ```MultiActionBuilder.then(List)```.

A simple [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) chain can be created easily: ```MultiActionBuilder.buildChain(List)``` or ```MultiActionBuilder.buildChain(Action[])```.

### Scheduling [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s
[Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s can be scheduled during execution of the multi-action: ```MultiActionBuilder.thenSchedule(Action)``` or ```MultiActionBuilder.thenSchedule(List)```.

### Awaiting [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s
[Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s can be scheduled and then awaited during execution of the multi-action: ```MultiActionBuilder.thenScheduleAndAwait(Action)``` or ```MultiActionBuilder.thenScheduleAndAwait(List)```.

### An example multi-action
Below is an example multi-action that combines simple [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s that print out numbers:
```java
Action<?> a1 = c -> System.out.println(1);
Action<?> a2 = c -> System.out.println(2);
Action<?> a3 = c -> System.out.println(3);
Action<?> a4 = c -> System.out.println(4);

Action<?> multi = MultiActionBuilder.newBuilder(a1).then(a2).thenSchedule(a3).thenScheduleAndAwait(a4).build();
```

### Scheduling the multi-action
A multi-action can be schedule like a normal [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) (see [[Scheduling, awaiting and cancelling actions]]). [MultiActionBuilder](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/MultiActionBuilder.java) provides a means to build and schedule the multi-action within the [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java): ```MultiActionBuilder.buildAndSchedule(ActionEngine)``` and ```MultiActionBuilder.buildAndScheduler(ActionEngine, Object)```.
