* NodeData - representing a vertex in the graph.
* EdgeData -  representing a edge in the graph.
* DiGraph- implementing GraphInterface- representing a directed weighted graph.
* GraphAlgo- implementing GraphAlgoInterface interface.

![image](https://www.researchgate.net/profile/Yilun_Shang/publication/271944978/figure/fig2/AS:669349501231106@1536596765134/A-weighted-directed-graph-G-with-six-vertices.png)

### NodeData:
This class represents a node data in a directed weighted graph
contains a uniq key, tag, weight, info, 3D location , and to lists : one of them to save the out edges(neighbours), the second to save the in edges.

### EdgeData: 
a simple representation of an edge. is a nested private class of DiGraph class. contains a weight, source node id and destination node id. the edge also contains a tag and info variables. all the internal variables of the edge are accessible and can be changed to the user's need.

### DiGraph:
class represents a directional weighted graph, represented by a dictionary. The reason we chose to represent the graph in a dictionary is because it allows easy access to each node in the graph, therefor questions like whether two nodes are connected and how many edges are in the graph can be answered in O(1). Adding a new node to the graph, or connecting two nodes in the graph with an edge, can also be done easily in O(1). Connecting simply requires adding each of the nodes to the other node's neighbors list, and removing an edge requires removing each of the nodes from the other node's neighbors list. Removing a node from the graph takes approximately O(n) (|V|=n). First we iterate the lists of neighbors(in and out) of the node to remove the edges between them, and then remove the node from the list of the graph's nodes which takes O(1).

### GraphAlgo:
This class represents a Directed (positive) Weighted Graph Theory Algorithms.

contains a DiGraph,

![image](https://lh3.googleusercontent.com/vruV9m9OPZgS8UZP6URnPaAwL9jrifCFvdlJKkS6UsTXEjso1K2vDNCx5p_n7zDaKC-gBTk=s170)

this method creats a new graph and load the properties of a new graph from a json format,
![image](https://user-images.githubusercontent.com/74323809/104128415-12b18b00-5370-11eb-89d9-33e29c7236be.png)

an example of json file:
![image](https://user-images.githubusercontent.com/74323809/104128446-383e9480-5370-11eb-87ab-55bae63d196c.png)

the method returns true if the graph loaded succesfuly and false otherwise.
this method save the current graph ino the given file name in a jason format,
![image](https://user-images.githubusercontent.com/74323809/104128485-7b006c80-5370-11eb-886c-8b5fb603425f.png)

this method calculate the shortest path between the two given node in a directional weighted graph,
its returns a tuple that contains a distance and a list of the nodes in the path : 1) the list that contains the id of the vertices in the path from one vertex to another vertex, by the two id vertices the function gets, if there is no path between the two vertices or that one of the vertices is not in the graph return null. doing so by using the parent variable in the NodeGraph with this information the function creates a list ordered by the id of the vertices in the path. 2) the shortest path distance .the function calculates it by summing .the weight of the edges.
![image](https://user-images.githubusercontent.com/74323809/104128538-c87cd980-5370-11eb-938c-68200446b6b2.png)

connected_component - this function returns an id list of all the nodes in the same connected component as the given node id. by calling the function find_connected_component that uses the bfs algorithm,

![image](https://user-images.githubusercontent.com/74323809/104129085-bd777880-5373-11eb-9544-9eaa05885bd9.png)

connected_components- this function returns a lists inside list each list contains the id of all nodes in the same connected component in the graph,
![image](https://user-images.githubusercontent.com/74323809/104128879-ab490a80-5372-11eb-93be-888cf515150a.png)

explain about connected_components,connected_component:

![image](https://secureservercdn.net/160.153.137.40/662.aa9.myftpupload.com/wp-content/uploads/2020/05/strongly-connected-components-e1590309905602.png)
