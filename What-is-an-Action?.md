### Overview
An [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) is similar to [Runnable](http://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html) in the sense it is used to perform work and is ran some time in the future. [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s are handed a an [ActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionContext.java) that can be used schedule, cancel and retrieve additional information for processing. 

For how to create actions see [[Creating an Action]] and for how to a build multi-action see [[building multi-actions]].

### What is an [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java)?
An [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java) is used to schedule and execute [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s. It does this by providing an [ActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionContext.java) bound to that [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) and the engine itself (see [[Scheduling, awaiting and cancelling actions]] for more information).

JALSE provides several default [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java) implementations (see [[Picking an ActionEngine implementation]]).

### What is an [ActionScheduler](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionScheduler.java)?
An [ActionScheduler](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionScheduler.java) is used to provide a bridge between an [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java) and a specific actor. [ActionScheduler](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionScheduler.java) provides methods for scheduling [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java)s and providing the actor to the [ActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionContext.java) (see [[Using an ActionScheduler]] for more information).

### Useful utility methods
For some handy [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Action.java) related methods see [Actions](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/Actions.java) ([API docs for Actions](http://ellzord.github.io/JALSE/docs/jalse/actions/Actions.html)):
* Unmodifiable [MutableActionBindings](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/MutableActionBindings.java)
* Unmodifiable [MutableActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/MutableActionContext.java)
* Unmodifiable [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java)
* Empty [MutableActionBindings](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/MutableActionBindings.java)
* Empty [MutableActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/MutableActionContext.java)
* Empty [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/main/java/jalse/actions/ActionEngine.java)
