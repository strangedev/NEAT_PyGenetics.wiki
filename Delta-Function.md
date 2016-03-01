## Summary

The delta function is a measure of topological similarity of directed graphs.
It uses unique edge IDs and edge weight differences, weighted by three different coefficients.

It is useful to read [[Common Terminology]] before reading this article.

## Calculation

The delta function for two given graphs is defined as:

delta = c1 * (E/n) + c2 * (D/n) + c3 * Wbar

### n - genome size

n := the number of genes in the bigger genome

This serves as normalisation factor for D and E in order for delta to produce comparable values for every tuple of graphs.

### E - number of excess genes

### D - number of disjoint genes

### Wbar - average quadratic weight difference
