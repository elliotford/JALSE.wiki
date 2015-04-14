### What is an [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/actions/ActionEngine.java)?
An [ActionEngine](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/actions/ActionEngine.java) is used to schedule and execute [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/actions/Action.java)s. It does this by providing an [ActionContext](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/actions/ActionContext.java) bound to that [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/actions/Action.java) and the engine itself (see [[Scheduling, awaiting and cancelling actions]] for more information).

### The default [ActionEngine]()
Java 8 offers a common [ForkJoinPool]() (see [API docs]()) that be can used as the default pool for [ForkJoinTask]()s. With this available JALSE provides a wrapper for this pool using [ForkJoinActionEngine](): ```ForkJoinActionengine.commonPoolEngine()```. The default [EntityFactory]() and [JALSEBuilder]() use this common engine instance.

### [ForkJoinActionEngine]()
[ForkJoinActionEngine]() (see [API docs]) is built upon [ForkJoinPool]() and it does this using ```ForkJoinPool.managedBlock(ForkJoinPool.ManagedBlocker)```. [ForkJoinActionEngine]() uses a blocking task that will wake up when the schedule execution time arrives (only active when there is waiting work).

### [ThreadPoolActionEngine]()

### [ManualActionEngine]()

### Creating a custom [ActionEngine]() implementation

