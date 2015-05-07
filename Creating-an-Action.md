### What is an [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)?
An [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) is like [Runnable](http://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html) but for an [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java). When the [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) is executed it is handed an [ActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionContext.java) which can be used to control the [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s life-cycle or gain additional information.

### What is available from an [ActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionContext.java)?
An [ActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionContext.java) can be used to gain scheduling details as well as cancel an [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java). [ActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionContext.java) ```extends``` from [ActionBindings](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionBindings.java) so it can be used to gain addition information (key-value pairs) bound to that action (or the [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java) if the implementation supports this).

### Creating the [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)
[Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s have a type argument ```T``` that represents the actors type (can be ```?``` for unknown or no actor). This allows the [ActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionContext.java) to provided a typed actor reference. The below example will output whatever text actor is bound:
```java
public class PrintTextAction implements Action<String> {

    public void perform(ActionContext<String> context) {
        System.out.println(context.getActor());
    }
}
```
[Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) is a functional ```interface``` so the above could be defined as:
```java
Action<?> action = c -> System.out.println(c.getActor());
```

### Executing the [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)
For information about scheduling, cancelling or [ActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionContext.java) see [[Scheduling, awaiting and cancelling actions]].

[Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) is an [ActionScheduler](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionScheduler.java) most [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s scheduled are bound to an [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) (and thus have [Entity](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/entities/Entity.java) as the context type argument). For scheduling [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s bound to specific actors see [[Using an ActionScheduler]].
