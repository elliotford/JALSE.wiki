A [Cluster](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/Cluster.java) instance must be obtained through a [JALSE](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSE.java) instance. Every Cluster has a unique ID and two Clusters with the same ID will be considered equal.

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