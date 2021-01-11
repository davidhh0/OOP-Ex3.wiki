## Comparison
This page compares times elapsed between:
 - Python DiGraph 
 - Python NetworkX library
 - Java Directed Weighted Graph

(For the repo of the Java Graph [click here](https://github.com/davidhh0/OOP---ex2) )

#### How the comparison performed?
For each of the following algorithm:

 - Shortest Path
 - Connected Component
 - Connected Components

of the graph, each implementation computes the three algorithms for 6 different graphs.
The 6 different graph are loaded from a Json file:

 1.  Number of nodes: 10 , Number of edges: 80
 2. Number of nodes: 100 , Number of edges: 800
 3. Number of nodes: 1,000 , Number of edges: 8,000
 4. Number of nodes: 10,000 , Number of edges: 80,000
 5. Number of nodes: 20,000 , Number of edges: 160,000
 6. Number of nodes: 30,000 , Number of edges: 240,000

the comparison class takes the average time for each implementation, algorithm and graph.
in order to try it by yourself go the the comparison.py and run the _ _ main __ 

### Results
![enter image description here](https://i.ibb.co/3MhQw1L/Comparison.jpg)