# DWGraph_DS 
the class DWGraph_DS represents a whole directed wieghted graph including its vertexes and edges.

there is a list of the function we wrote:

 - the function getNode returns the node_data by the node_id, return the node_data by the node_id, null if none.
 - the function getEdge returns the data of the edge (src,dest), null if none. 
this method run in O(1) time.
 - the function addNode adds a new node to the graph with the given node_data. 
this method run in O(1) time.
 - the function connect Connects an edge with weight w between node src to node dest. 
this method run in O(1) time.
 - the function getV This method returns a pointer for the collection representing all the nodes in the graph. 
this method run in O(1) time. 
returns Collection of node_data
 - the function getE This method returns a pointer for the collection representing all the edges getting out of the given node. this method run in O(k) time, k being the collection size. 
returns Collection of edge_data.
 - the functionremoveNode Deletes the node from the graph and removes all edges which starts or ends at this node. This method run in O(k), V.degree=k, as all the edges removed. return the data of the removed node. 	 
 - the function removeEdge Deletes the edge from the graph,this method run in O(1) time. return the data of the removed edge (null if none).
 - the function nodeSize Returns the number of vertices in the graph. this method run in O(1) time. 
 - the function edgeSize Returns the number of edges. this method run in O(1) time. 
 - the function getMC Returns the Mode Count for testing changes in the graph.
