This is a rough concept for the program flow.

![Program flow diagram]( https://raw.githubusercontent.com/strangedev/NEAT_PyGenetics/master/diagrams/Program_Flow.png)

General flow:

# Repeat:
## Choose one:
 - Manipulate
 - Cluster
 - Discard Genome(s)

Usually there is clustering, then a few hundred/thousand manipulations, then inter-cluster breeding, repeat.

# Manipulation:
## Choose
 - mutate Genome
  - select single (almost random) Genome and randomly mutate it
 - breed two genomes
  - select two Genomes and breed them
## both options create a new genome
 - run analysis on genome (coherency, cycles, disabled genomes)
 - simulate fitness of genome
 - register genome in repository

# Clustering:
 - cluster Genomes by similarity and update genomes accordingly