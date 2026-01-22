# Graph Algorithms Reference Guide

## Core Learnings
1. Graph Representations
2. Graph Datastructures
3. Graph Traversal
4. Cycle Detection

## Problem Types
1. **Shortest Path Problem** - From source vertex to multiple destinations (VertexA, VertexB, ..., VertexN)
2. **Travelling Salesman Problem** - Sequential path through vertices (Source → VertexA → VertexB → End)
3. **Minimum Spanning Tree** - Connect all nodes with minimal edges
4. **Graph Bipartite**
5. **Strongly Connected Components** - Find maximal strongly connected subgraphs

## Graph Representations

### Sparse Graph
A graph where the number of edges is much less than the number of vertices.

**Example:** Social networks with 10 million users but only 500 connections per person (500 edges per vertex)

### Data Structures for Graphs

| Feature | Adjacency List (Mostly used) | Adjacency Matrix | Grid-based 2d graph
|---------|----------------|------------------|------------------|
| **Best For** | Sparse graphs (fewer edges) | Dense graphs (many edges) | N/A
| **Space Complexity** | O(V + E) | O(V²) |N/A
| **Space Efficiency** | Uses less space | Uses more space |N/A
| **Use Cases** | Always use for traversals<br>MST with fewer edges | MST with many edges |Rarely used
| **Implementation** | `ArrayList<ArrayList<Integer>> adjList = new ArrayList<>();`<br>`adjList.get(0).add(1);`<br>`adjList.get(1).add(0);` | `int arr[][] = new int[V][V];`<br>`arr[0][1] = 1;`<br>`arr[1][0] = 1;` |Identifying Directed graph vs Undirected graph:<br><br> 329. Longest Increasing Path in a Matrix - Directed graph (because it can go only in increasing order , so going decreasing is not possible) <br>1631. Path With Minimum Effort - Undirected graph<br>

Note: There is also a different other forms<br> 
 &nbsp;&nbsp;&nbsp;a)List of Edges(u,v,w) which is used only in Kruskals Algo, as we needed to sort the Edges<br>

## Graph Traversal

### Decision Flow
```
Graph → Is Directed?
├─ No → BFS or DFS or Disjoint Set Traversal
└─ Yes → Topological Sorting (internally uses BFS or DFS)
```

### Undirected Graph Traversal Methods

| Method | Data Structure | Extra Requirements | Use Cases |Applications|
|--------|----------------|-------------------|-----------|-------------|
| **BFS Traversal** | Queue | `visited[]` array | Level-order traversal ||
| **DFS Traversal** | Recursion | `visited[]` array | Depth-first exploration ||

### Directed Graph Traversal Methods

| Method | Data Structure | Extra Requirements | Notes | Disadvantages | Example Problem |
|--------|----------------|-------------------|-------|---------------|-----------------|
| **Topological Sort (BFS)** | Queue | `indegree[]` array | Tracks incoming edges per vertex | Only works for DAG (no cycles) | LeetCode 2115: Find All Possible Recipes |
| **Topological Sort (DFS)** | Recursion + Stack | `visited[]`, Stack | Push adjacent elements first, then source element | Only works for DAG (no cycles) | - |

## Cycle Detection

| Graph Type | Method | Extra Requirements | Detection Logic |
|------------|--------|-------------------|-----------------|
| **Disjoint Sets** | • Union by Rank<br> • Path Compression method | • rank[] -> only for Union <br>• root[] -> find | • Cycle detection: When rootX == rootY during union<br>• Connectivity: Same root = connected, different root = disconnected |• To identify Connected Components<br>• |
| **Undirected** | DFS (Recursive) | `visited[]`, `parent` | If a visited node is revisited (other than parent), cycle exists |
| **Directed (Method 1)** | Topological Sort (BFS) | Standard topological sort | If elements popped from queue < total vertices, cycle exists |
| **Directed (Method 2)** | DFS (Recursive) | `visited[]`, `parentRecursiveSt[]` (both boolean) | `parentRecursiveSt[]` tracks current recursion path using backtracking. Cycle exists if we revisit a node in current path |

**Note:** i)For directed graphs, prefer Method 1 (Topological Sort) as it's simpler.<br> 
          &nbsp;&nbsp;&nbsp;ii)For Method 2(Recursive), Its an extra boolean array to maintain backEdges(almost like visited array)<br>
          &nbsp;&nbsp;&nbsp;iii)For Bipartite,We maintain extra array to maintain color<br> 

### Disjoint Set Patterns:

i)When we don't know how many nodes are present or can't use array in such scenarios we needed to maintain rank and root in a hashMap.Ex: [947. Most Stones Removed with Same Row or Column](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/)<br>
ii)For 2d grid,Disjoint set problems we needed to represent it as 1d , (row*m)+col will denote the index in root and rank array.Ex:[305. Number of Islands II](https://leetcode.com/problems/number-of-islands-ii/) <br>
iii) 


| Problem Type | Graph Type | 
|------------|--------|
|Shortest Path Algo |Both Directed and Undirected|
|MST|Undirected|
|Strongly Connected Components (Uses only DFS)|Directed|
|Articulation Point,Bridges(Uses only DFS)|Undirected|

## Single Source Shortest Path Algorithms

### Overview
Shortest path algorithms find the minimum distance from a **source vertex to all other vertices** (Source → A, Source → B, ..., Source → N), not sequential paths through vertices.

### Algorithm Selection Flow

```mermaid
flowchart TD
    A[Graph] --> B{Directed?}
    
    B -->|No| C{Weighted?}
    B -->|Yes| D{Weighted?}
    
    C -->|No| E[BFS or Disjoint Traversal]
    C -->|Yes| F[Dijkstra's Algorithm positive or Bellman-Ford]
    
    D -->|No| G{Cyclic?}
    D -->|Yes| H{Cyclic?}
    
    G -->|No| I[Topological Sorting Algorithm]
    G -->|Yes| K[BFS Traversal]
    
    H -->|No| J[Topological Sorting Algorithm]
    H -->|Yes| L[Dijkstra's Algorithm positive or Bellman-Ford]
    
    style A fill:#e1f5ff,stroke:#333,stroke-width:2px
    style B fill:#fff4e6,stroke:#333,stroke-width:2px
    style C fill:#fff4e6,stroke:#333,stroke-width:2px
    style D fill:#fff4e6,stroke:#333,stroke-width:2px
    style G fill:#fff4e6,stroke:#333,stroke-width:2px
    style H fill:#fff4e6,stroke:#333,stroke-width:2px
    style E fill:#ffcc80,stroke:#333,stroke-width:2px
    style K fill:#ffffff,stroke:#333,stroke-width:2px
    style F fill:#ffcc80,stroke:#333,stroke-width:2px
    style I fill:#ffffff,stroke:#333,stroke-width:2px
    style J fill:#a5d6a7,stroke:#333,stroke-width:2px
    style L fill:#a5d6a7,stroke:#333,stroke-width:2px
```

### Algorithm Comparison

| Algorithm | Implementation Steps | Extra Requirements | Time Complexity | Disadvantages | Notes |
|-----------|---------------------|-------------------|-----------------|---------------|-------|
| **BFS (Unweighted)** | Standard BFS traversal | `visited[]`, `distance[]` | O(V + E) | Only for unweighted graphs | - |
| **Dijkstra's Algorithm** | 1. Find vertex 'U' with shortest distance<br>2. Update distances of adjacent vertices with min values | `visited[]`, `dist[]` | O((V + E) log V) | Doesn't work with negative weights | • Uses adjacency list + heap<br>• Similar to Prim's algorithm<br>• Often combined with DP<br>**Problems:** LeetCode 2473 |
| **Topological Sort (DAG)** | 1. Perform topological sort to find vertex order<br>2. Update distances of adjacent vertices using min values | `distance[]` | O(V + E) | Only for DAG | Ensures parent distances are calculated first |
| **Bellman-Ford - Only for negative** | 1. Iterate (N-1) times<br>2. For each iteration, update all edges<br>3. Update: `dist[v] = min(dist[v], dist[u] + weight(u,v))` | `dist[]` | O(V × E) | Slower than Dijkstra's |• We don't need visited arr and don't finalize shortest path at every iteration<br> • If iteration continues for 'Vth' time ,then it means Negative cycle <br>• Handles negative weights<br>• we iterate every edge in each iteration instead of node<br>• Ignores shortest path if negative cycle exists |

### Shortest Path Problem Variations

| Problem | Solution Approach |
|---------|------------------|
| **LeetCode 1976:** Number of Ways to Arrive at Destination | Dijkstra's with Priority Queue + maintain `dist[]` and `ways[]` arrays |
| **LeetCode 2093:** Minimum Cost to Reach City With Discounts | Dijkstra's with Priority Queue |
| **LeetCode 787:** Cheapest Flights Within K Stops|Instead of using dist[] array , we will use stop[] array,<br> We will only use steps < stops[node] which is additionaly used for optimizing problems (to avoid duplicate elements getting added to PriorityQueue)<br>|

Shortest Path Variations : https://leetcode.com/discuss/post/7322154/10-dijkstra-variations-for-interview-pre-s8by/<br> 

## Multi Source Shortest Path Algorithms

[Floyd Warshall Algorithm](https://www.youtube.com/watch?v=YbY8cVwWAvw)

## Minimum Spanning Tree

### Requirements
1. Must be a Undirected Connected Weighted graph with all vertices connected
2. For N nodes, exactly (N-1) edges are needed to connect all nodes
3. To join 'c' separate components, we need (c-1) redundant edges

### Algorithm Comparison

| Algorithm | Implementation Steps | Extra Requirements | Characteristics | Time Complexity |
|-----------|---------------------|-------------------|-----------------|-----------------|
| **Kruskal's Algorithm** | 0.Convert AdjList or AdjMatrix to represent in List(Edges) (u,v,w) <br> 1. Sort all edges by weight (ascending) using CompareTo function<br>2. Build new graph by adding edges from sorted list<br>3. Skip edges that create cycles using Disjoint Union by Rank and Compressed Path algo| `Edge` class for sorting | • Works with **disconnected** components<br>• Better for **larger and Sparse** graphs<br>• Uses **Heap** data structure | - |
| **Prim's Algorithm** | 1. Find vertex 'u' with minimum value<br>2. Update adjacent vertices 'v' with minimum value in `key[]` | `mSet[]` (visited array)<br>`key[]` (stores distance from u to v) | • Works only with **connected** components<br>• Better for **smaller and Dense** graphs<br>• Uses **List** data structure | - |


**Note:** Kruskal's requires sorting edges, so use an array of Edge objects rather than adjacency list.

## Graph Bipartite (𝗣𝗮𝘁𝘁𝗲𝗿𝗻 𝟵 – Graph Coloring)

 • It can be solved by both DFS and BFS<br> 
 • Color1 will be applied to node1 and then to all adjNodes we will apply the other color and while iterating if it contradicts we return it as false.<br>
 • Graph Bipartite algo is usually used when we divide the nodes into specific groups

## Strongly Connected Components

### Overview
 • Strongly connected components only exist in **directed graphs**.<br>
 • Strongly Connected Components means each nodes which can be reached from each other in a directed graph. Ex: 1,2,3<br>
```mermaid
graph TD
    0 --> 1
    1 --> 2
    2 --> 0
```
 • To identify Strongly connected components , we needed to start iterating from Node without outgoing edges(Sink node) mark it as visited and continue iterating with more outgoing edges<br> 

### Strongly Connected in Undirected Graph (Related Algorithms)

| Algorithm | Graph Type | Purpose | Detection Method |
|-----------|------------|---------|------------------|
| **Articulation Points** | Undirected, Unweighted,<br> DFS recursion<br> | Find disconnection vertices | • **Root node:** If it has 2+ non-visited children, it's an articulation point<br>• **Non-root node:** If any child has no back-edge to ancestor, it's an articulation point<br> • low[v]>=disc[u]<br> • Uses **DFS** for iteration<br> |
| **Bridges** | Undirected, Unweighted,<br> DFS recursion<br>  | Find disconnection edges| • low[v]>disc[u] <br> • Uses **DFS** for iteration<br> • low[v]==disc[u] is not needed as u<->v can't contain any back edge between adjacent nodes in an undirected graph<br> |

### Strongly Connected in directed Graph
 
| Algorithm | Graph Type | Purpose | Detection Method |
|-----------|------------|---------|------------------|
|Tarjans Algorithm|Directed|It uses Discovery time and Low (Similar to Undirected graph) and extra Stack array |Its only disadvantage is we needed to ignore Cross Edges , but retain backedges <br> Ex :<br><img width="344" height="162" alt="Screenshot 2026-01-19 at 10 47 59 PM" src="https://github.com/user-attachments/assets/6b876d46-ece2-444d-be88-d6426c5c6d56" /><br> C->B is a Cross Edge because its pointing same roots other children <br>whereas E->B is a backedge as its pointing to ancestor of root|
|Kosarajus Algorithm|Directed|In simple terms, It involves 2 DFS in total and 1 Edge reversal , <br>&nbsp;&nbsp;&nbsp;a)1st DFS is to identify the order of execution(but the finishing order when all adj nodes are processed then we consider as finishing node) in reverse ,using stack<br>&nbsp;&nbsp;&nbsp;b)Edge reversal and <br>&nbsp;&nbsp;&nbsp;c)Regular DFS in new graph<br>||

### Kosaraju's Algorithm


| Step | Process | Purpose |
|------|---------|---------|
| **Step 1** | DFS topological sorting | Get Finishing order (Note : Topological sort order done for Cycle, As usually order is not guranteed when there is a cycle, but finishing order is guranteed that's the only difference here ) <br> We store the node which has already processed its adjacent nodes in a stack|
| **Step 2** | Process the elements in stack order | Prepare traversal order |
| **Step 3** | Reverse all edge mappings | Ensure correct component detection <br><br> **Why Step 3 (Edge Reversal) is Necessary:** <br> Step3 : Reversing the edges mapping is required as topological order can't gurantee the order, as topological sorting can be started from any node<br><br>Ex:Lets say we got 0 1 2 3 from step1 and we reverse it 3 2 1 0 and start from 3 , we will consider all the components as connected which is wrong below<br><img width="349" alt="Screenshot 2024-08-07 at 10 44 48 PM" src="https://github.com/user-attachments/assets/361d7c3a-c608-4eef-b6fa-904616ad6aba"><br>i)we needed to do DFS in a specific order to find strongly connected components<br>ii)The order is found using Step 1 & Step 2<br>iii)Then we are doing normal DFS to mark the nodes|
| **Step 4** | Perform DFS on reversed graph using reversed order | Identify strongly connected components |

The algorithm ensures DFS is performed in the correct order to identify true strongly connected components.

### Tarjan's Algorithm

     This is the second format of identifying Strongly Connected Components.<br>

### 𝗣𝗮𝘁𝘁𝗲𝗿𝗻 𝟭𝟭 – Eulerian & Hamiltonian Paths
(When the problem talks about visiting all nodes/edges)<br>
      753. Cracking the Safe<br>

### Patter 12 - Graph Pruning (Removing Graph Edges 1 by 1)
      2204. Distance to a Cycle in Undirected Graph<br>

## Helper Code

### Kruskal's Algorithm - Edge Class for Sorting

```java
class Edge implements Comparable<Edge> {
    int src;
    int dest;
    int weight;
    
    public Edge(int src, int dest, int weight) {
        this.src = src;
        this.dest = dest;
        this.weight = weight;
    }
    
    public int compareTo(Edge e) {
        return this.weight - e.weight;
    }
}
```

## Quick Reference

### When to Use Each Algorithm

**Graph Traversal:**
- Unordered traversal → BFS or DFS
- Ordered traversal (directed) → Topological Sort

**Cycle Detection:**
- Undirected → DFS with parent tracking
- Directed → Topological Sort (BFS method preferred)

**Shortest Path:**
- Unweighted → BFS
- Weighted, no negative weights → Dijkstra's
- Weighted with negative weights → Bellman-Ford
- DAG → Topological Sort or Dijkstra's

**Spanning Tree:**
- Small, connected graph → Prim's
- Large or disconnected graph → Kruskal's

**Connectivity:**
- Connected components → Kosaraju's (directed)
- Critical vertices → Articulation Points (undirected)
- Critical edges → Bridges (undirected)

There are other graph Topics 

i)Eulerian Path<br>
ii)Hamiltonian Path<br>
iii)Hamiltonian Cycle<br>
iv)Tree Pruning problem<br>
     &nbsp;&nbsp;&nbsp;&nbsp;a)https://leetcode.com/problems/collect-coins-in-a-tree/

**References:**

https://www.linkedin.com/posts/shivam-shrivastava-ab6404179_if-i-want-to-master-one-topic-for-sure-for-activity-7382271163428827137-xLoH/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAD4fThIBgBgUo-tnBZJkY6nuGxfBvKDu4kc<br>