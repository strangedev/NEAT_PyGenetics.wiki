## Things fixed during discussion:
* MainDirector used DecisionMaker to select Genomes for discarding. Replaced with GenomeSelector.

## Things we need:
* Caching in Repositories
* ClusterRepository
* Parameter list for Decision Maker
* Parameter list for Genome Selector
* Idea how to collect information about cluster history
* Clustering Algorithm
* Concept for "Bachelor Arbeit" (lol)

### Caching in Repositories
Since most of our objects (StorageGenomes, Genes, Clusters) are mostly fixed and thus mostly read-only, they are easily cachable. So all repositories should per default cache requested objects.
Clustering should clear the cache, since clustering overwrites all active genomes.

### ClusterRepository
We need to store information about clusters. Namely their `shared_fitness` and their `population_size`.  
Both are calculated during clustering and are fixed.

### Parameter list for Decision Maker
* Global population size
* Decides, when to breed and when to mutate. Thus this is a place for our function for deciding this (written down in concept.todo under Fitness Analysis/Reproduction

### Parameter list for Genome Selector
* One of the genome selectors responsibilities is to select one/two genomes from a single cluster for breeding/mutating. Thus it needs a function to help it determine those. This function should favor genomes with high fitness over genomes with low fitness. The exact parts of this function (probably exponential function) should be contained in the parameter list.
* Threshhold percentage for discarding of genomes. (e.g. lowest 30% will be discarded, exact percentage configurable)

### Idea how to collew information about cluster history
We want to visualize cluster development over time. Since we store the current cluster id in the genome, this is not possible.
Solutions:
* Store one-to-many all genomes in the cluster and keep the cluster
** Enormous lookup time for all genomes in a cluster
* Create additional collection for time-cluster data
** fast, just some additional storing by the way

### Clustering Algorithm
most simple approach:  
define function delta, that calculates distance between genomes.  
```python
for genome in genomes:
  for cluster in clusters:
    if delta(genome, cluster.representant) < threshhold:  # (the threshhold is configurable in clustering_parameters)  
      cluster.add(Genome)  
    else:  
      clusters.add(Cluster(Genome))  # open new cluster with genome as its representant
```
regarding delta: for the moment we use the function from the paper, later maybe a comparison of the genes plus quadratic distance of weights