## AnalysisResult

> Object used to store results of graph analysis.

> Note, that the field edges does not contain cycle closing edges anymore.
> The original set of edges is split into edges and cycle_edges, with
> edges and cycle_edges being disjoint sets.

## Members

### disabled_nodes
Type: `Set[int]`

A subset of all nodes in the graph. Contains all disabled nodes.

### edges
Type: `Dict[int, List[int]]`

An adjacency list-style dictionary containing all nodes that have neighboring nodes as keys
and the list of all neighbors of a given node as keys.
Does not contain edges which close a cycle.

### topologically_sorted_nodes
Type: `List[int]`

A list containing all nodes of the graph in topological ordering. 
Does not contain nodes which close a cycle.
This is used to determine which nodes to fire first while computing.

### cycle_edges
Type: `Dict[int, List[int]]`

Similar to `edges`, but contains only edges which close a cycle.

### topologically_sorted_cycle_nodes
Type: `List[int]`

Similar to `topologically_sorted_nodes`, but contains only nodes which close a cycle.

### cycle_nodes (property)
Type: `Set[int]`

A subset of all nodes in the graph. Contains all nodes which close a cycle.

## Functions

### clear()

Parameters: _no parameters_

Returns: `None`

Resets the data structure to it's initial state.

### \__eq\__(obj)

Parameters: `obj: AnalysisResult`

Returns: `bool`

Comparison function.
Allows for direct comparison of two AnalysisResult objects via the `==` operator.