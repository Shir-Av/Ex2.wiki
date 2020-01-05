**This class represents the set of operations applicable on a node (vertex) in a (directional) weighted graph.**

This class parameters are:

key - a distinguished id of the node.

Location(3D) - the location (of applicable) of this node (x, y, z).

In addition the following Dynamic parameters:

int Tag; String Info, double weight.

**Methods:**

* public NodeData () : initialize constructor to defult

* public NodeData (NodeData n): copy constructor

* public NodeData (int key): initialize constructor by key.

 **note: each key is uniqe, while creating a new NodeDate's key, if the key already exist the the program will return an ERROR**

* public NodeData(int key, Point3D p):

* public int getKey() : Return the key (id)(int) associated with this node.

* public Point3D getLocation() : Return the location (Point3D)(of applicable) of this node, if none return null.

* public void setLocation(Point3D p) : p - new new location (position) of this node.

* public double getWeight() : Return the weight(double) associated with this node.

* public void setWeight(double w) : Allows changing this node's weight(double).

* public String getInfo() : return the remark (meta data)(string) associated with this node.

* public void setInfo(String s) : Allows changing the remark (meta data)(string) associated with this node

* public int getTag() : Temporal data (aka color: e,g, white, gray, black)

* public void setTag(int t) : Allow setting the "tag" value for temporal marking an node .

