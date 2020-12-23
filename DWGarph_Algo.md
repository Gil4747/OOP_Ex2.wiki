this class represents a Directed (positive) Weighted Graph Theory Algorithms 

there are the functions we wrote:

 * the function copy compute a deep copy of this weighted graph.
 * the function init Init the graph on which this set of algorithms operates on. 
 * the function isConnected Returns true if and only if (iff) there is a valid path from each node to each other node. uses [Kosaraju's algorithm](https://en.wikipedia.org/wiki/Kosaraju%27s_algorithm). runs in O(|v|+|e|).
 * the function shortestPathDist returns the length of the shortest path between src to dest, if no such path returns -1. uses shortestPath function.
 * the function shortestPath   * returns the the shortest path between src to dest as an ordered List of nodes, if no such path returns null. uses the DFS algorithm. runs in O(|v|+|e|).
 * the function save Saves this graph to the given file name in JSON format. return true if the file was successfully saved.
 * the function load loads a graphs to this graph algorithm. if the file loaded the underlying graph will be changed, in case the graph was not loaded the original graph remains. return true if the graph was successfully loaded.
 * the function getGraph returns the underlying graph of which this class works. runs in O(1).
