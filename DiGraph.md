This class represent a directed weighted graph<br>
That possible different actions on the graph, node, and edge<br>
Vertices - contains all the nodes in the graph using a dictionary.<br>
neighborsOut - Dictionary that contains a dictionary of key (the key of the destination node) and a value that represents the weight of the edge by the key of the source node.<br>
neighborsIn -Dictionary that contains a dictionary of key (the key of the source node) and a value that represents the weight of the edge by the key of the destination node.<br>
MC- represents the number of changes made to the graph (adding a vertex and more ..).<br>
edgeSize- Contains the number of edges in the graph<br>

### Methods:<br>
**v_size** - returns the number of vertices in this graph<br>
**e_size** - returns the number of edges in this graph<br>
**get_all_v** - return a dictionary of all the nodes in the Graph, each node is represented using a pair (node_id, node_data)<br>
**all_in_edges_of_node** - returns a dictionary that represents all vertices and the weight of the side that has a side to a given vertex<br>
**all_out_edges_of_node** - returns a dictionary that represents all vertices and the weight of the side that has a side from a given vertex<br>
**get_mc** - returns the current version of this graph, on every change in the graph state - the MC should be increased<br>
**get_edge** - returns the edge weight that exists in the graph by the source and destination value of the edge<br>
**add_edge** - Adds an edge to the graph<br>
**add_node** - Adds a node to the graph<br>
**get_node** - returns the node by a given key<br>
**remove_node** - removes a node from the graph<br>
**remove_edge** - Removes an edge from the graph<br>
