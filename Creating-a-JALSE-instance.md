A [JALSE](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/JALSE.java) instance can be created two different ways, firstly directly via its constructor:
```java
int tps = 30; // Ticks per second
int totalThreads = 1; // Total threads used by engine
int clusterLimit = 5; // Maximum number of Clusters
int agentLimit = 50; // Maximum number of Agents

JALSE jalse = new JALSE(tps, totalThreads, clusterLimit, agentLimit);
```

Secondly using the [JALSEBuilder](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/JALSEBuilder.java):
```java
JALSE jalse = new JALSEBuilder().setTPS(30).setTotalThreads(1)
	    .setClusterLimit(5).setAgentLimit(50).create();
```

The builder uses its `DEFAULT_` constants as starting values so only the defining characteristics need to be set.

| Constant | Value |
| ------------- | ------|
| `DEFAULT_TPS` | 30 | 
| `DEFAULT_TOTAL_THREADS` | `Integer.MAX_VALUE - 1` |
| `DEFAULT_CLUSTER_LIMIT` | `Integer.MAX_VALUE` |
| `DEFAULT_AGENT_LIMIT` | `Integer.MAX_VALUE` |

It is possible to initialise JALSE with just these default values: 
```java
JALSE jalse = new JALSEBuilder().create();
```