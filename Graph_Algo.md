this class represents the "regular" Graph Theory and methods.

**Methods:**

* public Graph_Algo(): initialize constructor to defult.

* public Graph_Algo(graph graph_algo): copy constructor.

* public void init(graph g) : Init this set of algorithms on the parameter - graph.

* public graph copy(): Compute a deep copy of this graph.

* public void init(String file_name) :Init a graph from file.

* public void save(String file_name) : Saves the graph to a file.

* public boolean isConnected() : Returns true if and only if (iff) there is a valid path from EVREY node to each other node.  assume directional graph - a valid path (a-->b) does NOT imply a valid path (b-->a).

* public double shortestPathDist(int src, int dest) :  returns the length of the shortest path between src to dest
	 * src - start node
	 * dest - end (target) node

* public List<node_data> shortestPath(int src, int dest) : returns the the shortest path between src to dest - as an ordered List of nodes:
 	 * src--> n1-->n2-->...dest
         * src - start node
 	 * dest - end (target) node

* public List<node_data> TSP(List<Integer> targets) : computes a relatively short path which visit each node in the targets List **by order**. you can visit a node more than once
	
	

