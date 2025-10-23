**Learnings:**<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1)Graph Traversal<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;2)Detect Cycle<br>
  
**Problem Types:**<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;1)Shortest Path Problem (Source Vertex to VertexA,VertexB...VertexN)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;2)Travelling Sales Person Problem (Source Vertex to VertexA,VertexA to VertexB,VertexB to End Vertex)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;3)Minimum Spanning Tree (All nodes should be connected with minimal edges)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;4)Strongly Connected Components<br>
  5)<br> 

# Sparse Graph : 

&emsp;&emsp;&emsp;Number of edges will be lesser than Vertices. For Ex: Social Network , There are 10 million vertices(overall people) but only 500 connections for a person(so only 500 edges)<br>

## Types of DataStructure to graph :<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;i)Adjacency List<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;ii)Adjacency Matrix<br>

Adjacency List | Adjacency Matrix
--|--
i)Best suited for Sparse Graphs(Less Edges)|Best suited for Dense Graphs(Many Edges)
ii)It consumes Lesser space | ii)It consumes more space
iii)Always use for Traversals|
iv)For MST problems, Use when graph has less edges|iv)For MST problems, Use when graph has more edges
 ArrayList<ArrayList<Integer>> adjList = new ArrayList<>();<br>adjList.get(0).add(1);<br>adjList.get(1).add(0);<br>| int arr[][]=new int[V][V];<br> arr[0][1]=1;<br> arr[1][0]=1;<br>
Space Complexity : O(V+E)|Space Complexity : O(V^2)

# Graph Traversal :

```mermaid
graph TD;
    A[Graph] -->C{Directed ?}
    C -->|No| E[BFS or DFS or disjoint traversal]
    C -->|Yes| D[Topological Sorting &#40;internally BFS or DFS based #41; ]
```


**Different ways to iterate Undirected Graph**: 

Components|DataStrucutre/Method to Solve|Extra Requirements|Reason
--|--|--|--
Disjoint Sets|Union and find method|Union - by Rank(Refer LeetCode),<br>find - by Recursion(Refer Leetcode)|Detecting Cycle - In Union , when rootX == rootY<br>Connected - Same root val, similarly Disconnected - different root val<br>
BFS Traversal in UnDirected graph|Queue implementation|visited[]|
DFS Traversal in UnDirected graph|Recursive way|visited[]|

**Different ways to iterate Directed Graph**: 

The only difference is to maintain the order in which we needed to iterate.<br>  

Components|DataStrucutre/Method to Solve|Extra Requirements|Reason|Disadvantages|Example Problem
--|--|--|--|--|--
Topological Sorting for Directed graph|BFS - Queue way|indegree[]|i)indegree - will maintain the number of incoming edges<br>|Topological sorting is available only for DAG(without cycles)|2115.Find All Possible Recipes from Given Supplies<br>
Topological Sorting for Directed graph|DFS - Recursive with Stack combined way|visited[],Stack|Push the adjElements first before inserting sourceElement<br>


# Detect Cycle in Graph :

Components|DataStrucutre/Method to Solve|Extra Requirements|Reason
--|--|--|--
Detect cycle in UnDirected graph|DFS - Recursive way|visited[],parent |If same visited node is visited again other than parent, then there is a cycle<br> 
Detect cycle in Directed graph - Topological Sort using BFS way|Regular Topological Sorting using BFS way||When Topogical sort is done,when there is a cycle the number of elements popped from queue will be lesser than total number of vertices 
Detect cycle in Directed graph (Second method,but always prefer the first method as above)|DFS - Recursive way|visited[],parentRecursiveSt[](both are boolean array)| i)ParentRecursiveSt arr will maintain the recursive of all parents.<br>ii)ParentRecursiveSt arr will contain only parents of the curr Recursion(It uses backtracking)<br>

# Shortest Path Algorithms:

Shortest Path Algorithms are from given source vertex what is the shortest path to cover 1 vertice or every vertex.Note : Source Vertex to Vertex A,Source Vertex to Vertex B .... SourceVertex to Vertex n. i.e its not shortest path to cover (source Vertex to VertexA) then (VertexA to VertexB)<br>

```mermaid
graph TD;
    A[Graph] -->B{Directed ?}
    B -->|No|C{Weighted ?}
    C -->|No|D[BFS traversal]
    C -->|Yes|E[Djikstars Algo]
    B -->|Yes|F{Weighted ?}
    F -->|No|G{Djikstars Algo}
    F -->|Yes|H{Cyclic ?}
    H -->|No|K[Topological Sorting Algo or Djikstars Algo]
    H -->|Yes|L[Bellman Ford]
```

Algo Name|Implementation diff|Extra Requirements|Reason|Time Complexity|Disadvantage|Notes
--|--|--|--|--|--|--
Shortest path in Unweighted Graph|BFS - Queue|visited[],distance[]|||
Shortest path in DAG |Step 1: Do Topological sorting to find the order of 'U' vertices(Ex: it can be either A B C or A C B it doesn't matter)<br> Step 2: Update the distance of all Adjacent vertices of 'U' with min distance|distance[]|i)Making sure to update the Shortest Path for parents(using Topological sorting) first<br>ii)Using distance[] to keep the updated distance scores<br>|O(V+E)||
Shortest path in an Weighted Directed or Undirected graph or cyclic graph (Djikstar's Algo)|Step 1: Find 'U' based on shortest distance <br> Step 2: Update the distance of all Adjacent vertices of 'U' with min distance <br>|visited[],<br>dist[]<br>|Prims and Djikstar's are almost similar<br>Step 1: Find u vertex based on min val<br>Step 2 : Update v(adjacent) vertex with min weight value in dist[]<br>|O((V+E)logV)|It doesn't work for negative numbers|a)Its implemented using Adjacency list and Heap<br>b)Variations of this problem is in Heap we use and clubbing with DP<br><br> **Problems:**<br> 2473. Minimum Cost to Buy Apples(Multiple source Djikstar's Algo - using One Pass shortest path)<br>
Bellman ford Algorithm|1.Iterate `No of Edge-1 Ex:(N-1)` times<br>2.Iterate `No of Vertices` times<br>3.Update dist[] with the lowest weight d[v]=min(d[v],d[u]+weight(u,v))|dist[]|i)Its simple to implement and used when we have Negative Weight<br>ii)It also helps to identify Negative weight cycle<br>|O(VE)| If input has Negative weight cycle, then we will ignore shortest path for that graph<br>

**Shortest Path Different Problems :** 

Problem|Solution
--|--
1976.Number of Ways to Arrive at Destination|Djikstar's using Priority Queue + maintain dist[] and ways[] <br>
2093.Minimum Cost to Reach City With Discounts|Djikstar's using Priority Queue 

# Minimum Spanning Tree :

&emsp;&emsp;&emsp;i)It should be DAG and all Vertices should be connected<br>
&emsp;&emsp;&emsp;ii)For a MST , for a graph with N nodes,we only need n-1 edges to make all nodes connected.<br>
&emsp;&emsp;&emsp;iii)For joining 'c' number of components(seperated components) we require `c-1` redundant(not essential) edges,

Algo Name|Implementation diff|Extra Requirements|Reason|Time Complexity|Disadvantage
--|--|--|--|--|--
Prim's Algorithm|Step 1: Find u vertex based on min val <br> Step 2 : Update v(adjacent) vertex with min value in key[] <br>|mSet[](Its like visited arr),<br>key[](Its used for storing distance from u to this node(v))|i)It can work only in `Connected` Components<br>ii)Its suitable in `smaller` graphs<br>iii)It uses `List` datastructure||
Kruskals Algorithm|Step 1:Sort Edges by weight in increasing order<br>Step 2: Construct a new graph by adding edges from sorted list<br> Step 3: While adding a new edge to graph, if it forms a cycle then ignore that edge<br>|Edge inner class Object which is used for sorting edges<br>|i)It can work in `disconnected` components<br> ii)Its suitable in `larger graphs`<br>ii)It uses `Heap` datastructure|

&emsp;&emsp;&emsp;Kruskals MST algo(As edges needs to be sorted in increasing order) - Array of Edges [As placing all the edges in 1 place and sorting them will be difficult in other places]<br>
# Strongly Connected Components(Only in Directed Graph):

```mermaid
graph TD;
A[Strongly Connected Component] -->B[Koarajus Algo using Topological sort]
```


Algo Name|Implementation diff|Time Complexity|Disadvantage|Notes
--|--|--|--|--
Kosaraju's Algorithm(Finding Strongly Connected in an directed Unweighted graph)|Step 1: Find the Topological Order(Not exactly Topological order, it uses DFS and stack to get the order of execution)<br> Step 2: Reverse the Topological Sorted array <br>Step 3: Reverse the edges mapping<br>Step 4:Do DFS of the sorted array |||Step3 : Reversing the edges mapping is required as topological order can't gurantee the order, as topological sorting can be started from any node<br><br>Ex:Lets say we got 0 1 2 3 from step1 and we reverse it 3 2 1 0 and start from 3 , we will consider all the components as connected which is wrong below<br><img width="349" alt="Screenshot 2024-08-07 at 10 44 48 PM" src="https://github.com/user-attachments/assets/361d7c3a-c608-4eef-b6fa-904616ad6aba"><br>i)we needed to do DFS in a specific order to find strongly connected components<br>ii)The order is found using Step 1 & Step 2<br>iii)Then we are doing normal DFS to mark the nodes|
Articulation Point(Finding Disconnection vertices) in an Undirected UnWeighted graph|There are 2 places to identify articulation point this<br><br> i)root node - if there are 2 childrens(non-visited) then consider 'root' as articulation point<br><br> ii)non-root node if any one 'children doesn't has backedge to ancestor' then its a articulation point <br><br>Step 1: Using DFS to identify whether 'root' is an articulation point - Pass parentVertex and check if dfs to children is called twice<br>Step 2:  |||
Bridges in a Graph((Finding Disconnection Edges) in an Undirected UnWeighted graph||||
Tarjan's Algorithm in an Undirected Weighted graph||||

Helpers:

Kruskal'a Algorithm to sort Edges by weight|
--|
class Edge implements Comparable<Edge>{ <br> &emsp;&emsp;&emsp;int src;<br>&emsp;&emsp;&emsp;int dest; <br> &emsp;&emsp;&emsp;int weight;<br>&emsp;public Edge(int src,int dest,int weight){<br>&emsp;&emsp;&emsp;&emsp;this.src=src;<br>&emsp;&emsp;&emsp;&emsp;this.dest=dest;<br>&emsp;&emsp;&emsp;&emsp;this.weight=weight;<br>&emsp;&emsp;&emsp;}<br>&emsp;public int compareTo(Edge e1,Edge e2){<br>&emsp;&emsp;&emsp;return e1.weight-e2.weight;<br>&emsp;&emsp;&emsp;}<br>&emsp;}<br> |
