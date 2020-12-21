# SpongeBob game:

## Part 1
### Directed weighted graph Interface
* **node_data getNode(int key)** returns the node_data by the node_id
* **edge_data getEdge(int src, int dest)** returns the data of the edge (src,dest)
* **void addNode(node_data n);** adds a new node to the graph with the given node_data.
* **void connect (int src, int dest, double w)** connects an edge with weight w, between          node src to node dest
* **Collection<node_data> getV();** returns a pointer for the collection representing all the nodes in the graph.
* **Collection<edge_data> getE(int node_id);** returns a pointer for the collection representing all the edges getting out of the given node
* **node_data removeNode(int key);** deletes the node from the graph and removes all edges which starts or ends at this node. 
* **edge_data removeEdge(int src, int dest);** deletes the edge from the graph.
* **int nodeSize();** returns the numbers of vertices in the graph.
* **int edgeSize();** returns the number of edges in the graph.
* **int getMC();** returns the Mode count – for testing changes in the graph.

## dw_graph algorithms Interface
      **void Init(directed_weighted_graph);** initial the graph on which this set of algorithms operates on.

* **directed_weighted_graph getGraph();** returns the graph.
* **directed_weighted_graph copy();** compute a deep copy of this weighted graph.
* **boolean isConnected();** returns true if and only if there is a valid path from each 
node to each other node.
* **double shortestPathDist(int src, int dest);** returns the length of the shortest path between src to dest.
* **List<node_data> shortestPath(int src, int dest);** returns the shortest path between src to dest 
* **boolean save(String file);** saves this weighted directed graph to the given file name – in JSON format.
* **boolean load(String file);** loads a graph to this graph algorithm. If the file was 
successfully loaded
* **Dijkstra(int src, int dest);**

### * **Dijkstra's algorithm** (or Dijkstra's Shortest Path First algorithm, SPF algorithm) is an algorithm for finding the shortest paths between nodes in a graph.
Analysis for dijkstra's: a.Mark all nodes unvisited. Create a set of all the unvisited nodes called the unvisited set.
b.Assign to every node a tentative distance value: set it to zero for our initial node and to infinity for all other nodes. Set the initial node as current.
c.For the current node, consider all of its unvisited neighbours and calculate their tentative distances through the current node. Compare the newly calculated tentative distance to the current assigned value and assign the smaller one
d.When we are done considering all of the unvisited neighbours of the current node, mark the current node as visited and remove it from the unvisited set. A visited node will never be checked again.
e.If the destination node has been marked visited (when planning a route between two specific nodes) or if the smallest tentative distance among the nodes in the unvisited set is infinity (when planning a complete traversal; occurs when there is no connection between the initial node and remaining unvisited nodes), then stop. The algorithm has finished.

## node_data Interface 
* **int getKey();** the ID associated with this node.
* **geo_location getLocation();** returns the location of this node, if none return null.
* **void setLocation();** allows changing this node’s location.
* **String getInfo();** returns the metadata associated with this node.
* **String setInfo();** allows changing the remark of this node.
* **int getTag();** allows changing the tag of this node.
* **void setTag();** return the tag of this node.

## Add some parameters:
* **HashMap<node_data,edge_data> edgesIn;** represent all edges that connected to node and the node is the dest.
* **HashMap<node_data,edge_data> edgesout** represent all edges that connected to node and the node is the src.
