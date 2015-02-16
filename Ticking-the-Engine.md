An instance of [Engine](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/Engine.java) can be ticked, paused and stopped.

```java
engine.tick(); // Starts ticking the engine

engine.pause(); // Stops the engine ticking temporarily.

engine.stop(); // Stops the engine permanently (cancelling all Actions). 
```

The state of the Engine can be found by calling `engine.getState()`. The below states are defined in Engine as constants:

| State | Value |
| ------------- | ------|
| `STOPPED` | 0 |
| `READY` | 1 | 
| `IN_TICK` | 2 |
| `IN_WAIT` | 3 |
| `PAUSED` | 4 |

Once the Engine has been `STOPPED` it can no longer be ticked (`IN_TICK` and `IN_WAIT`) or `PAUSED`; [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/actions/Action.java)s can also no longer be scheduled (see [[Creating, scheduling and cancelling an Action]]). Before stopping Engine will wait for a set time before interrupting running Actions, this is defined by the `TERMINATION_TIMEOUT` constant. Sleeping for Java in Windows can be inaccurate so the `SPIN_YIELD_THRESHOLD` constant sets the threshold for when Engine will `Thread.yield()` instead of sleep. Both these constants can be configured using system properties (see the javadoc).

Manual ticking will be introduced in the future (JALSE could then be used as a model only); see [[Future changes]].