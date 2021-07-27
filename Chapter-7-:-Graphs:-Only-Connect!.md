The following are the code listings for Chapter 7. [[book.py]](https://github.com/heineman/LearningAlgorithms/blob/main/ch07/book.py)

* [Listing 7-1. A program that builds the graph in Figure 7-2]()
* [Listing 7-2. Linked list implementation of Stack data type]()
* [Listing 7-3. Depth First Search of graph from designated source node, src]()
* [Listing 7-4. Recovering actual path from node_from[]]()
* [Listing 7-5. Breadth First Search of graph from designated source node]()
* [Listing 7-6. A Guided Search using Manhattan distance to control search]()
* [Listing 7-7. Code fragment showing performance based on the number of edges]()
***

### Listing 7-1. A program that builds the graph in Figure 7-2
```py
import networkx as nx
G = nx.Graph()                                             ❶
G.add_node('A2')                                           ❷
G.add_nodes_from(['A3', 'A4', 'A5'])                       ❸

G.add_edge('A2', 'A3')                                     ❹
G.add_edges_from([('A3', 'A4'), ('A4', 'A5')])             ❺

for i in range(2, 6):
  G.add_edge('B{}'.format(i), 'C{}'.format(i))             ❻
  if 2 < i < 5:
    G.add_edge('B{}'.format(i), 'B{}'.format(i+1))
  if i < 5:
    G.add_edge('C{}'.format(i), 'C{}'.format(i+1))

>>> print(G.number_of_nodes(), 'nodes.')                   ❼
>>> print(G.number_of_edges(), 'edges.')
>>> print('adjacent nodes to C3:', list(G['C3']))          ❽
>>> print('edges adjacent to C3:', list(G.edges('C3')))    ❾
12 nodes.
12 edges.
adjacent nodes to C3: ['C2', 'B3', 'C4']
edges adjacent to C3: [('C3', 'C2'), ('C3', 'B3'), ('C3', 'C4')]
```
❶ `nx.Graph()` constructs a new undirected graph.  
❷ A node can be any hashable Python object except `None`. Strings are a good choice.  
❸ Add multiple nodes from a list using `add_nodes_from()`.  
❹ Add an edge between two nodes, _u_ and _v_, with `add_edge(u, v)`.  
❺ Add multiple edges from a list using `add_edges_from()`.  
❻ If an edge is added to a graph _before its nodes are_, the corresponding nodes are automatically added to the graph.  
❼ A graph can report its number of nodes and edges.  
❽ Find the nodes adjacent to `v` by using the `G[v]` lookup capability.  
❾ Find the edges adjacent to `v` by using the `G.edges(v)` function.  

### Listing 7-2. Linked list implementation of Stack data type
```py
class Stack:
  def __init__(self):
    self.top = None                        ❶

  def is_empty(self):
    return self.top is None                ❷

  def push(self, val):
    self.top = Node(val, self.top)         ❸

  def pop(self):
    if self.is_empty():                    ❹
      raise RuntimeError('Stack is empty')

    val = self.top.value                   ❺
    self.top = self.top.next               ❻
    return val
```
❶ Initially, `top` is `None`, reflecting an empty `Stack`.  
❷ A `Stack` is empty if `top` is `None`.  
❸ Ensures new `Node` is the first one in linked list, with existing linked list becoming the rest.  
❹ An empty `Stack` causes a `RuntimeError`.  
❺ Extract the newest value from `top` of stack to be returned.  
❻ Reset `Stack` so the next `Node` is now on top (if `None`, then `Stack` becomes empty).  

### Listing 7-3. Depth First Search of graph from designated source node, src
```py
def dfs_search(G, src):        ❶
  marked = {}                  ❷
  node_from = {}               ❸

  stack = Stack()
  marked[src] = True           ❹
  stack.push(src)

  while not stack.is_empty():  ❺
    v = stack.pop()
    for w in G[v]:
      if not w in marked:
        node_from[w] = v       ❻
        marked[w] = True       ❼
        stack.push(w)

  return node_from             ❽
```
❶ Conduct a Depth First Search over graph, `G`, starting from source node, `src`.  
❷ The `marked` dictionary records nodes that have already been visited.  
❸ Record how search got to each node: `node_from[w]` is the prior node working backward to `src`.  
❹ Mark and place `src` node into `Stack` to start the search. The top node in the `Stack` represents the next node to explore.  
❺ If the Depth First Search has not yet completed, `v` is the next node to explore.  
❻ For each unmarked node, `w`, adjacent to `v`, remember that to get to `w`, the search came from `v`.  
❼ Push `w` onto the top of the stack and mark it so it won't be visited again.  
❽ Return the _structure of the search_ that records for each node, `v`, the prior node from a search initiated at `src`.  

### Listing 7-4. Recovering actual path from node_from[]
```py
def path_to(node_from, src, target):    ❶
  if not target in node_from:
    raise ValueError('Unreachable')     ❼

  path = []
  v = target                            ❷
  while v != src:
    path.append(v)                      ❸
    v = node_from[v]                    ❹

  path.append(src)                      ❺
  path.reverse()                        ❻
  return path
```
❶ `node_from` structure is needed to recover path from `src` to any `target`.  
❷ To recover the path, set `v` to target node.  
❸ As long as `v` is not `src`, append `v` to `path`, a backward list of nodes found on path from `src` to `target`.  
❹ Continue backward by setting `v` to the prior node recorded by `node_from[v]`.  
❺ Once `src` is encountered, the `while` loop terminates, so `src` must be appended to complete the backward `path`.  
❻ Return the reverse of `path` to produce the proper ordering from `src` to `target`.  
❼ If `node_from[]` doesn't contain `target`, then it is not reachable from `src`.  

### Listing 7-5. Breadth First Search of graph from designated source node
```py
def bfs_search(G, src):        ❶
  marked = {}                  ❷
  node_from = {}               ❸

  q = Queue()
  marked[src] = True           ❹
  q.enqueue(src)

  while not q.is_empty():      ❺
    v = q.dequeue()
    for w in G[v]:
      if not w in marked:
        node_from[w] = v       ❻
        marked[w] = True       ❼
        q.enqueue(w)

  return node_from             ❽
```
❶ Conduct a Breadth First Search over graph, `G`, starting from source node, `src`.  
❷ The `marked` dictionary records nodes that have already been visited.  
❸ Record how search got to each node: `node_from[w]` is the prior node working backward to `src`.  
❹ Mark and place `src` node into `Queue` to start the search. The first node in the `Queue` represents the next node to explore.  
❺ If the Breadth First Search has not yet completed, `v` is the next node to explore.  
❻ For each unmarked node, `w`, adjacent to `v`, remember that to get to `w`, the search came from `v`.  
❼ Place `w` as last node to explore at the end of the queue, and mark it so it isn't visited multiple times.  
❽ Return the _structure of the search_ that records for each node, `v`, the prior node from a search initiated at `src`.  

### Listing 7-6. A Guided Search using Manhattan distance to control search
```py
def guided_search(G, src, target):                ❶
  from ch04.heap import PQ
  marked = {}                                     ❷
  node_from = {}                                  ❸

  pq = PQ(G.number_of_nodes())                    ❹
  marked[src] = True
  pq.enqueue(src, -distance_to(src, target))      ❺

  while not pq.is_empty():                        ❻
    v = pq.dequeue()

    for w in G.neighbors(v):
      if not w in marked:
        node_from[w] = v                          ❼
        marked[w] = True
        pq.enqueue(w, -distance_to(w, target))    ❽

  return node_from                                ❾

def distance_to(from_cell, to_cell):
  return abs(from_cell[0] - to_cell[0]) + abs(from_cell[1] - to_cell[1])
```
❶ Conduct a Guided Search over graph, `G`, starting from source node, `src`, knowing the `target` node to locate.  
❷ The `marked` dictionary records nodes that have already been visited.  
❸ Record how search got to each node: `node_from[w]` is the prior node working backward to `src`.  
❹ Using the heap-based priority queue, you must pre-allocate sufficient space to include, potentially, all nodes in the graph.  
❺ Mark and place `src` node into max priority queue to start the search using as its priority the negative of its distance to `target`.  
❻ If the Guided Search has not yet completed, the node _closest_ to `target` is the next node to explore.  
❼ For each unmarked node, `w`, adjacent to `v`, remember that to get to `w`, the search came from `v`.  
❽ Place `w` into its appropriate location in the priority queue, using _the negative of the Manhattan distance_ as priority, and mark it so it isn't visited multiple times.  
❾ Return the _structure of the search_ that records for each node, `v`, the prior node from a search initiated at `src`.  

### Listing 7-7. Code fragment showing performance based on the number of edges
```py



