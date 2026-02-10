# Types of Trees :<br>
&nbsp;&nbsp;&nbsp;i)Binary Tree<br>
&nbsp;&nbsp;&nbsp;ii)Complete Binary tree<br>
&nbsp;&nbsp;&nbsp;iii)Perfect Binary tree<br>
&nbsp;&nbsp;&nbsp;ii)Binary Search Tree<br>


# Traversal Problems : <br>

&nbsp;&nbsp;&nbsp;i)Post Order Traversal - Iterative way <br>
&nbsp;&nbsp;&nbsp;ii)Children Sum Property - Refer only Strivers Top-Down and Bottom-up<br>
&nbsp;&nbsp;&nbsp;iii)LCA(Lowest Common Ancestor)<br>
&nbsp;&nbsp;&nbsp;iv)Vertical Order Traversal of Binary Tree<br>
&nbsp;&nbsp;&nbsp;v)Morris Inorder traversal<br>
&nbsp;&nbsp;&nbsp;vi)Boundary Traveral of Binary Tree<br>
&nbsp;&nbsp;&nbsp;vii)98. Validate Binary Search Tree<br>

# Level Order Traversal Implementation Problems : <br>
&nbsp;&nbsp;&nbsp;i)Maximum Width of Binary Tree<br>
&nbsp;&nbsp;&nbsp;ii)222. Count Complete Tree Nodes (Solve optimally less than O(n) - Refer Striver)<br>
 

# Tree Construction Problems:<br>
&nbsp;&nbsp;&nbsp;i)Constructing Binary Trees from (Inorder and PreOrder) or (Inorder and PostOrder)<br>
&nbsp;&nbsp;&nbsp;ii)Serialization and Deserialization<br>
&nbsp;&nbsp;&nbsp;iii)450. Delete Node in a BST<br>

# Tree Pruning Problems:<br>
    
&nbsp;&nbsp;&nbsp;Undirected Tree Edge problems.This can be solved using DFS recursively<br><br> 
&nbsp;&nbsp;&nbsp;i)2872. Maximum Number of K-Divisible Components<br>

# Tree-Graph Problems:<br>
 &nbsp;&nbsp;&nbsp;**Note :** Usually **Undirected Tree** will be provided for these problems,Instead of Root,Only Edges will be provided. so we needed to construct adjList and iterate it<br>
 &nbsp;&nbsp;&nbsp;Reroot TreeNode Technique<br><br>

 &nbsp;&nbsp;&nbsp;i)863. All Nodes Distance K in Binary Tree<br> 
 &nbsp;&nbsp;&nbsp;ii)Minimum time taken to BURN the Binary Tree from a Node(Strivers A-Z sheet)<br>


# Binary Tree:
  i)Most of the problems will be Brute Force either DFS or BFS<br>
  ii)**Width of binary tree at every Level:** <br>
               &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-> Left child : 2 * parentIndex , Right child : (2*parentIndex)+1<br>
 iii)**Reach nodes at k distance from a node:**<br>
               &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->

# Complete Binary Tree:

i)Number of nodes at last level :<br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Find Left and Right Subtree height , if they both match then that specific portion is a perfect binary tree <br>
       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)if Left and Right Subtree heights dont match , then 1+LefttreeNodesCount+RighttreeNodesCount 

ii)Child node can refer the parent node by <br> 
         &emsp;&emsp;&emsp; ` Parent=Math.floor(i-1)/2` , <br>
         &emsp;&emsp;&emsp; ` Left child: 2i+1`, <br>
         &emsp;&emsp;&emsp; ` Right child: 2i+2`

# Self Balancing Tree :

        1)AVL Tree <br>
        2)Red black tree - TreeSet and TreeMap in Java <br>

# Binary Search Tree:

Problem|Hack|Algorithm
--|--|--
Deleting a node in binary search tree|i)when a parent node which has 2 childrens is deleted,<br>ii)we can replace the parent with right child instead of left child,so that we can use Inorder search algorithm for this problem|Inorder search algorithm

# Problems to try before interview :

[1740. Find Distance in a Binary Tree](https://leetcode.com/problems/find-distance-in-a-binary-tree/)<br>
[337. House Robber III](https://leetcode.com/problems/house-robber-iii/)


# Notes:

i)We can't construct a binary tree if only postorder and preorder is given<br>
ii)Morris Travel rule itself, we needed to point right most child node to the parent<br> 