### DiGraph class
This pages explains the basic method of creating and modifying a graph.

for creating a new directed weighted graph into "g":

    g = DiGraph()
    
getting the number of nodes in the graph:

    g.v_size -> int
    
getting the number of edges in the graph:

    g.e_size -> int

 getting all the vertices in the graph as a dictionary in the following performance: "number of edges out: X , number of edges in : Y"
 

    g.get_all_v -> dict
adding a node to the graph. this method requires a given unique integer key and an optional pos for the node:

    g.add_node(key,pos)

    
adding an edge to the graph. this method requires a given source and destination nodes represented by key integer and a weight for the edge between them. The method return true if the adding succeeded

    g.add_edge(source,destination,weight) -> bool

   removing a node from the graph. this method considers all the edges from and in the given node and deletes them too. returns true if the deletion succeeded
   

    g.remove_node(key) ->bool

removing an edge from the graph. this method considers the nodes connected to and from the edge and deletes the edge from their data structre. returns true if the deleting succeeded

    g.remove_edge(source,destination) -> bool
getting the Mode Count of the graph. The Mode Count is a counter for every change the graph has had.

    g.get_mc() -> int
getting all the edges from a given node as a dictonary:
    
    g.all_out_edges_of_node(source) -> dict
getting all the edges in a given node as a dictonary:

    g.all_out_edges_of_node(destination) ->dict
