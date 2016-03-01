## Summary

The delta function is a measure of topological similarity of directed graphs.
It uses unique edge IDs and edge weight differences, weighted by three different coefficients.

It is useful to read [[Common Terminology]] before reading this article.
This function is implemented in [[GenomeClusterer]] and parameterized through [[clustering.conf]].

## Calculation

The delta function for two given graphs is defined as:

delta = c1 * (E/n) + c2 * (D/n) + c3 * Wbar

### n - genome size

n := the number of genes in the bigger genome

This serves as normalisation factor for D and E in order for delta to produce comparable values for every tuple of graphs.

### E - number of excess genes

E is the number of excess genes.
The number of excess genes is defined as the number of genes that do not match between the compared graphs
and that are _not_ within the range of the smaller genomes' gene IDs.

The importance of this measure is weighted by c1 (also named `excess_coefficient`)

### D - number of disjoint genes

D is the number of disjoint genes.
The number of disjoint genes is defined as the number of genes that do not match between the compared graphs
and that are within the range of the smaller genomes' gene IDs.

The importance of this measure is weighted by c2 (also named `disjoint_coefficient`)

### Wbar - average quadratic weight difference

Wbar is the avergae quadratic weight difference if matching genes.

The importance of this measure is weighted by c3 (also named `weight_difference_coefficient`)