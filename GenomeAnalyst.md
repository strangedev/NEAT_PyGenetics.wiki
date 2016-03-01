## Description

> Class used for graph analysis, operates on graphs represented by [[AnalysisGenome]].
> This class generates an [[AnalysisResult]] object, which is then passed to [[StorageGenome]] and 
> [[GenomeRepository]] for Storage and [[SimulationGenome]] in order to use the analysis results while
> computing/simulating the genome.
> The analyst is capable of detecting cycles, cycle edges and cycle nodes and sorting the nodes topologically.
> A genome or graph needs to be analysed, i.e. an [[AnalysisResult]] object has to exist for the given genome
> to be able to simulate it.
> To learn more about the subject, read [[Graph structure and computation]]

## Members

### _private_ \_working\_nodes
Type: `Set[int]`

The set of nodes on which to perform `_dfs()` when it is called.
This is automatically set by `analyze()`

### _private_ \_working\_edges
Type: `Dict[int, List[int]]`

The adjacency list-style dictionary of edges on which to perform `_dfs()` when it is called.
This is automatically set by `analyze()`

### _private_ \_result
Type: `AnalysisResult`

Contains a working copy of the analysis result, used by `analyze` to keep the results of multiple stages of 
analysis in one location.

## Functions

### analyze(genome)
Parameters: `genome: AnalysisGenome`

Returns: `AnalysisResult`

Runs the graph analysis on `genome` and returns the result.
The analysis uses two calls to `_dfs()` to find cycles and sort the graph topologically and
then sort all of the cycle nodes which were previously removed from the graph.

### _private_ \_reset\_analysis()

Parameters: _no parameters_

Returns: `None`

Resets internal fields of class where intermediate results
of the analysis are stored (`_result`) in order to be able to perform
another (sub-)analysis.

### _private_ \_set\_working\_graph(nodes, edges)

Parameters: `nodes: Set[int], edges: Dict[int, List[int]]`

Returns: `None`

Creates a working copy of the graph to be analyzed in order
to preserve the original graph. 
Copies `nodes` to `_working_nodes` and `edges` to `_working_edges`.

### _private_ \_dfs(entry\_points)

Parameters: `entry_points: Iterable[int]`

Returns: `Tuple[List[int], Dict[int, List[int]]]`

Performs depth first search on `_working_edges`.
Classifies back-edges while encountering them and returns
a topological ordering along with an adjacency list-style dictionary of found cycle edges.

The parameter `entry_points` is used to tell the dfs from which nodes to start
the search.

### _private_ \_dfs\_visit(node, nodes\_top\_sorted, cycle\_edges, visited\_nodes, node\_visitation\_status)

Parameters: `node: int, nodes_top_sorted: List[int], cycle_edges: Dict[int, List[int]], visited_nodes: Set[int], node_visitation_status: Dict[int, int]`

Returns: `None`

Main DFS method. Separated from _dfs because of the possibility of
multiple entry points in the graph.

First marks the node as currently being visited.

If the node is not contained in the working edges dict (i.e. if the node
does not have any successors), it is marked as finished and returned.

The node's neighbors are iterated over.
If a neighbor is not contained in the working nodes set 
(this only happens when calling dfs on the cycleedge only subgraph and means, that the
node is not one of the cycle nodes), it is skipped.
If the neighbor was not visited yet, dfs is called on it.
If the neighbor is currently being visited, the edge to it closes a cycle and is added to the dict of cycle_edges.

The node is marked as finished and added at the front of the topologically sorted list of nodes.