# DGraph
## This class represents a directed graph.

## addNode
* add node to the graph
	 * param n

## connect
* Connect an _edge_ with weight _w_ between _node src_ to _node dest_.
	 * param _src_ - the **source** of the _edge_.
	 * param _dest_ - the **destination** of the _edge_.
	 * param _w_ - positive **weight** representing the cost (aka time, price, etc) between src-->dest.

## getNode
* Get _node_ from the graph by **key**
	 * param _key_ - the node_id.
	 * return _node_ in **node_data**.

## getEdge
* Get _edge_ from the graph
	 * param _src_ - the **source** of the edge.
	 * param _dest_ - the **destination** of the edge.
	 * return _edge_ from _src_ to _dest_ in **edge_dat**a. 

## getV
* return all **nodes** in **collection**

## getE
* return **all edges** that exit from **one node**
	 * param **node_id**
	 * return All the **edge** that come from this **node** (out) in c**ollection**

## removeNode
* remove **node** in the **graph** and all the **edge** that associate to this **node**
	 * param **key**
	 * return the **node** that removed

## removeEdg
* remove one edge
	 * param **src** - **src** of this **edge**
	 * param **dest** - **dest** of this **node**
	 * return **edge** that **removed**

## nodeSize
* return **amount of the node** in the graph

## edgeSize
* return **amount of the edge** in the graph

## getMC
* the mode change every time **when** the **graph changed**.
	 * return Mode Count