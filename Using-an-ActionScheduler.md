### What is an [ActionScheduler](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionScheduler.java)?
An [ActionScheduler](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionScheduler.java) is a way to schedule [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s using an [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java) for a specific actor. Within the JALSE system [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) is an [ActionScheduler](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionScheduler.java).

JALSE offers a default implementation, [DefaultActionScheduler](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/DefaultActionScheduler.java), that takes in an actor and is backed by the default [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java) (see [[Picking an ActionEngine implementation]]).

```java
ActionScheduler<String> scheduler = new DefaultActionScheduler<>("Ellzord");
```

### Scheduling [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s for an actor
Scheduling [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s using an [MutableActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/MutableActionContext.java) provides the same execution control that is reflected in [ActionScheduler](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionScheduler.java)'s ```schedule(...)``` methods. Every one of these methods will schedule the action with the actor bound.

```java
 // Immediately schedule action
scheduler.scheduleForActor(/* Some action */);

// Schedule action 100 ms in the future
scheduler.scheduleForActor(/* Some action */, 100, TimeUnit.MILLISECONDS);

// Schedule action for periodic execution every 500 ms
scheduler.scheduleForActor(/* Some action */, 0, 500, TimeUnit.MILLISECONDS);
```

### Cancelling all [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s
All currently scheduled or execution [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s by the scheduler can be cancelled:
```java
scheduler.cancelAllScheduledForActor();
```
