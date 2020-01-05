# Graph_Algo
class that take Dgraph object, and save/init to/from a file and do some algorithms on it like:

## isConnected
* Returns _true_ if and only if (iff) there is a valid path from EVREY node to each
	  other node. NOTE: assume directional graph - a valid path (a-->b) does NOT imply a valid path (b-->a).
	 * **return** _true_ if the graph is connected and not if not.

## shortestPathDist
* returns the length of the shortest path between _src_ to _dest_.
	 * param _src_ - start node.
	 * param _dest_ - end (target) node.
	 * **return** Distance of the _src_ to _dest_ in _double_.

## shortestPath
* returns the the shortest path between _src_ to _dest_ - as an ordered List of nodes:
	 * _src_--> n1-->n2-->..._dest_.
	 * see: https://en.wikipedia.org/wiki/Shortest_path_problem.
	 * param _src_ - start node.
	 * param _dest_ - end (target) node.
	 * **return** the path of the way in list of node_data.

## TSP
* computes a relatively **path** which visit each **node** in the _targets List_.
	 * **Note:** this is **NOT** the classical traveling salesman problem,
	 * just a simple path going over all nodes in the list.
	 *  **Note:** all nodes in targets must be strongly connected.
	 * param targets
	 * **return** the path of the way in list of node_data.

## init
* init from file
	 * param file_name - include path to the file.

## save
 * save to file
	 * param file_name - the file name that will be save in.