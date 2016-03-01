# SimulationGenome
## Description
A graph representation that is optimized for performance as a neural network. Its nodes contain values and propagate these values along their outgoing edges.
A simulation is currently constructed from several lists of nodes/edges. Soon it will construct itself from a given [[StorageStructure]].
## Members
### `_genome_id`
**Type:** `int`  
The genome's unique id.
### `_input_layer`
**Type:** `Dict[str, Node]`  
A Dictionary mapping the labels of input nodes to their Node objects.
### `_output_layer`
**Type:** `Dict[str, Node]`  
A Dictionary mapping the labels of output nodes to their Node objects.
### `_hidden_layer`
**Type:** `List[Node]`  
Contains all Nodes in the hidden layer. Has to be topologically sorted (ignoring circle closing edges) for the calculation to work.
### `_cycle_nodes`
**Type:** `List[CycleNode]`  
Contains all Noyes that have outgoing edges that close a circle. This is a subset of _hidden_layer. Has to be topologically sorted regarding the circle closing edges for the calculation to work.
### `output`
**Type:** `Dict[str, Fraction]`  
Maps the output nodes' labels to their current values.
## Functions
### `__init__(genome_id, input_layer, output_layer, hidden_layer, cycle_nodes)`
Will be replaced soon, so no documentation
### `setInput(inputs)`
**Parameters:**  
1. `inputs: List[Tuple[str, Fraction]]`  
**Returns:** `None`  
Inputs is a List of Tuples of node labels and values.  
SetInput sets the values of the input nodes according to the given label, value pairs.
### `calculate_step(inputs)`
**Parameters:**  
1. `inputs: List[Tuple[str, Fraction]]`  
**Returns:** `Dict[str, Fraction]`  
Inputs is a List of Tuples of node labels and values.  
Sets the inputs via setInput(inputs). Resets the values of all hidden and output nodes. Fires all cycle nodes. Fires all input nodes. Fires all hidden nodes. Returns value of field output.

# Node
## Description
A single node in a SimulationGenome. Stores information about its successors and a current value and has methods for propagating its value to its successors.
## Members
### `successors`
**Type:** `List[Node]`  
Stores all successor Nodes.
### `weights`
**Type:** `Dict[Node, Fraction]`  
Maps all Nodes to the weights of the edge that goes from self to the Node.
### `initial_value`
**Type:** `Fraction`  
The initial value is the value a Node is set to when resetting.
### `value`
**Type:** `Fraction`  
The value that is currently stored. This changes in a calculation and when resetting.
## Functions
### `add_successor(successor_node, weight)`
**Parameters:**  
1. `successor_node: Node` A new node to be added as a successor  
2. `weight: Fraction` The weight of the edge to the new node  
**Raises:**  
1. `ValueError`, if the weight of the given nodes is not in the interval [0,1].  
2. `Exception`, if the given successor_node already exists in the stored list of successors.  
**Returns:** `None`  
Adds a Node to the list of successors and checks, if the given weight is in [0,1] and if the node is already contained.
### `add_successors(successor_nodes)`
**Parameters:**  
1. `successor_nodes: Iterable[Tuple[Node, Fraction]]` An iterable structure of Node, weight tuples  
**Raises:**  
1. `ValueError`, if the weight of one of the given nodes is not in the interval [0,1]. All Nodes up to the conflicting Node will still be added.  
2. `Exception`, if one of the given nodes already exists in the stored list of successors. All Nodes up to the conflicting Node will still be added.  
**Returns:** `None`  
Adds all nodes in a given iterable structure to the Node's successors.
### `reset()`
**Returns:** `None`  
Resets the value to the initial value.
### `fire()`
**Returns:** `None`  
Adds the currently stored value multiplied with the specific weights to each successor.  
___Should sometime in the future apply a transformation function to its current value first.___
### `add_value(value)`
**Parameters:**  
1. `value: Fraction` The value to be added.  
**Returns:** `None`  
Adds the given value to the currently stored value.

# CycleNode(Node)
## Description
Subtype of Node. Contains and maintains a list of cycle edges. These are outgoing edges that close cycles in the enclosing graph.
## Members
### `cycle_successors`
**Type:** `List[Node]`  
Stores all successor Nodes that are connected via a circle closing edge.
### `cycle_weights`
**Type:** `Dict[Node, Fraction]`  
Maps all CycleNodes to the weights of the edge that goes from self to the CycleNode.
### `memory_value`
**Type:** `Fraction`  
Stores the last calculated value (and is set initially). This is used for propagation via cycle edges.  
## Functions
### `add_cycle_successor(successor_node, weight)`
**Parameters:**  
1. `successor_node: Node`  
2. `weight: Fraction`  
**Raises:**  
1. `ValueError`, if the weight of the given nodes is not in the interval [0,1].  
2. `Exception`, if the given successor_node already exists in the stored list of successors.  
**Returns:** `None`  
Adds a Node to the list of cycle_successors and checks, if the given weight is in [0,1] and if the CycleNode is already contained.
### `add_cycle_successors(successor_nodes)`
**Parameters:**  
1. `successor_nodes: Iterable[Tuple[Node, Fraction]]` An iterable structure of Node, weight tuples  
**Raises:**  
1. `ValueError`, if the weight of one of the given nodes is not in the interval [0,1]. All Nodes up to the conflicting Node will still be added.  
2. `Exception`, if one of the given nodes already exists in the stored list of successors. All Nodes up to the conflicting Node will still be added.  
**Returns:** `None`  
Adds all CycleNodes in a given iterable structure to the CycleNode's successors.
### `fire_cycles()`
**Returns:** `None`  
Adds the last stored value multiplied with the specific weights to all cycle closing successors. Serves as some kind of short time memory. (Use to be determined)  
___Should sometime in the future apply a transformation function to its current memory_value first.___
### `preserve_memory()`
**Returns:** `None`  
Copies the current value into the memory_value.
