**This class represents the set of operations applicable on an edge (src,dest) in a (directional) weighted graph.**

This class parameters are:

src- the key of the surce node.

dest- the key of the destination node.

eWeight - the weight (cost) of each edge.

int Tag- used in algorithms to indicate if this edge as already been used in a path.

String Info - used in algorithms to indicate who the surce node is.

**Methods:**

 * public EdgeData () :  initialize constructor to defult

* public EdgeData (NodeData src, NodeData dest, double eWeight): initialize constructor by surce node destination node and weight.

*  public EdgeData (EdgeData e):  copy constructor

* public EdgeData(int s, int d, double weight): initialize constructor by int surce int destination and weight.

* public int getSrc(): Return the key (id)(int) of the surce node associated with this edge.
    
* public int getDest() : Return the key (id)(int) of the destination node associated with this edge.
 
* public double getWeight() :Return the Weight(double) associated with this edge.
     
* public String getInfo() :Return the info (string) associated with this edge.
     
* public void setInfo(String s) : Allows changing this node's info.
    
* public int getTag() :Return the tag (int) associated with this edge.
    
* public void setTag(int t) :Allows changing this node's Tag.
    
* public String toString() : print this edge's parameters .
