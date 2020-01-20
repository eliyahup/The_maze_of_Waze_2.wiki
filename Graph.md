## Preview
This page is about the DGraph class, this class is the representation of building a graph with vertices and edges.
Basically it creates our map of roads.
Our Graph uses ON hash map to collect all the vertices in the graph, and another hash map to collect all the edegs in the graph.(The special feature we have is to get each edge by its vertex source).  

## Functionality
1) getNode -get vertex retrieve the vertex if exist in O(1).
2) getEdge - retrieve the edge in O(1) using the source and destination keys.
3) connect - connecting two vertices by the source and destination keys, running time in O(1).
4) getV - retrieve a collection of all the vertices of the graph, running time in O(1).
5) getE - retrieve a collection of all the edges that are coming out from a given source key, running time in O(1).
6) removeNode - removing a vertex from the graph including all the edges that are link to it using the source key, running time in O(n).
7) removeEdge -  removing an edge from the graph, using the source and destination keys.running time is O(1).
8) nodeSize - retrieve the number of all vertices in the graph.running time is O(1).
9) edgeSize - retrieve the number of all edges in the graph.running time is O(1).

## Important
1)The keys are from the kind int.