## Description

The Mutator class is a generator class. It is capable of generating new genomes based an a single input genome.
While mutating, a genome's genes are randomly changed. The mutation proccess is described in detail in [[Mutation]].

This class is parameterized by [[mutating.conf]].

## Functions

### __init__(gene_repository, mutation_parameters)

Params: `gene_repository:` [[GeneRepository]], `mutation_parameters: Dict[str, object]`

Returns: [[GeneRepository]]

### mutate_genome(self, genome) -> StorageGenome:

Params: `genome:` [[StorageGenome]]

Returns: [[StorageGenome]]

The main function used to perform mutation on genomes.
Calls either `mutate_add_edge()` or `mutate_add_vertex()`, with
`add_edge_probability` being the probability of choosing `mutate_add_edge()` over
`mutate_add_node()`. This parameter is found in `mutating.conf`.
Also calls `mutate_perturb_weights()`.
Returns the mutated genome.

### mutate_add_edge(analysis_genome, storage_genome)

Params: `analysis_genome:` [[AnalysisGenome]], `storage_genome:` [[StorageGenome]]

Returns: [[StorageGenome]]

Takes the genome and it's representation as [[AnalysisGenome]] and randomly inserts a gene
into the gnome. A gene is an edge that can be inserted between any two nodes
in the graph, proivided the edge didn't exist before.
When an edge is inserted, it's either activated or deactivated, with
`new_gene_enabled_probability` being the probability of the new gene being enabled.
This parameter is found in [[mutating.conf]].
Returns the mutated genome.

### mutate_add_node(analysis_genome, storage_genome)

Params: `analysis_genome:` [[AnalysisGenome]], `storage_genome:` [[StorageGenome]]

Returns: [[StorageGenome]]

Takes the genome and it's representation as [[AnalysisGenome]] and randomly inserts
a new node between two nodes previously connected by an edge.
Deactivates the previously existing gene.
Returns the mutated genome.

### mutate_perturb_weights(genome)

Params: `genome:` [[StorageGenome]]

Returns: [[StorageGenome]]

Iterates over the genome's genes and changes each with probability `perturb_gene_weight_probability`.
This parameter is found in [[mutating.conf]].
When a gene is perturbed, `perturb_weight()` is called. It governs how the gene weight is altered.
Returns the altered genome.