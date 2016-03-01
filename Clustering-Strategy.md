## Summary

We want to cluster our population into species to encourage inbreeding.
Inbreeding is used to prevent "good ideas" from being killed befor they can develop. If a change in a genome, that will eventually lead to greatness, initially decreases the fitness, it would be discarded.
Because of that, we take similar genomes and cluster them, leaving the genomes in clusters alive, even if their fitness is low. Cluster with a low overall fitness produce less offspring, so we can focus our resources on better clusters, but they continue to exists, so they may improve their "ideas".

## Implementation

Every genome is part of a cluster, represented by the cluster ID within [[StorageGenome]].
Clusters are managed by [[ClusterRepository]], which keeps track of all current and all past clusters and
provides an interface which allows access and manipulation of clusters.
[[ClusterRepository]] generates [[Cluster]] objects, which are python representations of data in the database.
When a new genome is created, [[GenomeClusterer]] determines in which cluster the genome is put.
[[GenomeClusterer]] also computes the [[Shared Fitness]] for clusters, on which the amount of offspring a cluster receives is based.