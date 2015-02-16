A [ClusterListener](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/listeners/ClusterListener.java) is a listener that is triggered when [Cluster](https://github.com/Ellzord/JALSE/tree/master/JALSE/src/jalse/Cluster.java)s are created or killed (see [[Creating, getting and killing a Cluster]]). To create a ClusterListener two methods must be implemented:
```java
void clusterCreated(Cluster c);

void clusterKilled(Cluster c);
```

### Adding a ClusterListener
ClusterListeners should be added to a [JALSE](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/JALSE.java) instance but when only a single method is required [ClusterAdapter](https://github.com/Ellzord/JALSE/blob/master/JALSE/src/jalse/listeners/ClusterAdapter.java) can also be used. ClusterAdapter is a convenience class that implements ClusterListener with dummy (empty) methods. Below is an example that outputs each new Clusters ID:
```java
jalse.addClusterListener(new ClusterAdapter() {

    @Override
    public void clusterCreated(Cluster c) {

        System.out.println(c.getID());
    }
});
```

### Removing a ClusterListener
A ClusterListener can be removed from a JALSE instance similarly to how it was added:
```java
ClusterListener listener; // Previously added Cluster listener.
jalse.removeClusterListener(listener);
```