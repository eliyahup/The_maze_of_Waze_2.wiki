## Preview
This Wiki is about the graph_Algo class in the project, we use the class in order to implement the Dijkstra algorithm to find the shortest path as well as solving a type of the salesman problem.
Also we have a few function that our added to the class and will be explained in the Functionality paragraph.
 
## Functionality
1) init - this enables to set the algorithms on the graph.
2) copy - this function does a deep copy of the graph.
3) init - receives a string that represent a file name and this enables to set a graph from the string that we got.
4) save - receives a string that represent a file name and  this enables to save the graph to a file.
5) isConnectd - Go over all vertices in the graph and check if all of them are connected if not return false. 
If(a-->b) doesn't mean that b is leading to anywhere meaning the graph is not connected.
6) shortestPathDist - this function receives the source and destination keys and retrieves in a double parameter the length.
7) shortestPath - this function receives the source and destination keys and retrieves a list of all the vertices that represent the shortest path. 
8) TSP - this function receives the source keys of all the vertices we want to "visit", and returns the shortest path between those vertices and retrieves a list of all the vertices that represent the shortest path.