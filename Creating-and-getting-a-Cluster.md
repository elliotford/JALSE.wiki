A [Cluster](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/Cluster.java) instance must be obtained through a [JALSE](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/JALSE.java) instance.

```java
Cluster cluster = jalse.newCluster();
```

```java
UUID id = UUID.randomUUID();
Cluster cluster = jalse.newCluster(id);
```