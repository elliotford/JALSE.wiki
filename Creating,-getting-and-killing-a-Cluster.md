A [Cluster](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/Cluster.java) instance must be obtained through a [JALSE](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSE.java) instance (see [[Creating a JALSE instance]]). Every Cluster has a unique ID and two Clusters with the same ID will be considered equal. To listen for Cluster changes see [[Adding and Removing a ClusterListener]] and [[Adding and Removing an AttributeListener]].

###  Creating a Cluster
A Cluster can be created from a JALSE instance (providing Cluster limits are met, see [[Creating a JALSE instance]]). There are two approaches to creating a Cluster. Firstly is when the ID of the Cluster is important or memorable (generally for specific processing or persistence):
```java
UUID id; // Cluster ID.
Cluster cluster = jalse.newCluster(id);
```
Secondly when specific IDs are not so important (see [[Filtering Clusters and Agents]]) a Cluster can be created with a random ID. This is equivalent to `jalse.newCluster(UUID.randomUUID())`:
```java
Cluster cluster = jalse.newCluster();
```

### Getting a Cluster
Clusters can be accessed individually by their ID. An [Optional](http://docs.oracle.com/javase/8/docs/api/java/util/Optional.html) is returned which may contain the Cluster or not (if no Clusters match the specified ID):
```java
UUID id; // Cluster ID
Optional<Cluster> cluster = jalse.getCluster(id);
```
All Clusters can also be accessed (see [[Filtering Clusters and Agents]]). When there are no Clusters contained within the JALSE instance an empty [Set](http://docs.oracle.com/javase/8/docs/api/java/util/Collections.html#emptySet--) or [Stream](http://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html#empty--) will be returned:
```java
Set<Cluster> clusters = jalse.getClusters();
	
Stream<Cluster> clusterStream = jalse.streamClusters();
```
A Set containing all of the IDs of the Clusters within JALSE can be accessed:
```java
Set<UUID> clusterIDs = jalse.getClusterIDs();
```

### Killing a Cluster
Clusters that are associated with a JALSE instance are considered to be alive. There are two ways to tell if a Cluster is alive (both at JALSE and at Cluster level):
```java
UUID id; // Cluster ID
jalse.isClusterAlive(id);
	
cluster.isAlive();
```
Killing (or disassociating) a Cluster can be done in a similar way:
```java
UUID id; // Cluster ID
jalse.killCluster(id);
	
cluster.kill();
```
It should be noted that when a Cluster is killed it can still be used but not to create [Agent](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/agents/Agent.java)s (see [[Creating, getting and killing an Agent]]) or schedule [Action](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/actions/Action.java)s (see [[Creating, scheduling and cancelling an Action]]). Killing a Cluster will also kill all of its Agents.