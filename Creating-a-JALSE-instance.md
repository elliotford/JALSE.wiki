Creating a JALSE instance


```java
int tps = 30; // Ticks per second
int totalThreads = 1; // Total threads used by engine
int clusterLimit = 5; // Maximum number of Clusters
int agentLimit = 50; // Maximum number of Agents

JALSE jalse = new JALSE(tps, totalThreads, clusterLimit, agentLimit);
```

```java
int tps = 30; // Ticks per second

JALSE jalse = new JALSEBuilder(tps).setTotalThreads(1).setClusterLimit(5).setAgentLimit(50).create();
```
