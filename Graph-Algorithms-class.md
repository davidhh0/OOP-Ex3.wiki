## Graph Algorithms class
This page explains how to use the algorithms in the class.
First of all initializing the graph algorithm is required, so use the following command for initialize "algo" as a GraphAlgo:

    algo = GraphAlgo()
Another way for initializing the graph algo is giving it a graph as the graph that the algorithms will be performed on, use the following commaind for initialize "algo" as a GraphAlgo for a given DiGraph "g":

    algo = GraphAlgo(g)

 For getting the graph as a DiGraph represented by "algo" use the following command:
 

    algo.get_graph() ->DiGraph
Loading a Json file into the graph in algo from a given directory file use:
this method returns true if the loading succeeded.
   `algo.load_from_json(cd) -> bool` 
Saving the graph as a Json file in given file name:
this method return true if saving succeeded.

    algo.save_to_json(file_name) -> bool
For computing the shortest path from a given source to a destination by the Dijstra's algorithm use:
this method returns a tuple. the first element is the total weight for the path and the second one is the list of the nodes in the shortest path.

    algo.shortest_path(source,destination)->(float, list)

For getting the connected component for a given node id use:
this method uses DFS for getting the connected component of the specified node by getting all the reachable nodes FROM the specified node and then returns only the nodes that reachable TO the specified node (by using BFS).

    algo.connected_component(key) -> list
For getting the whole connected components of the graph use:
this method uses DFS for getting all the connected components in the graph as a separated lists and returns main list of lists that each list is a connected component.

    algo.connected_components()->list[list]
For plotting the graph as a diagram use :
this method plots the graph using matplotlib library.

    algo.plot_graph()
