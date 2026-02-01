# Types of Trees :<br>
&nbsp;&nbsp;&nbsp;i)Binary Tree<br>
&nbsp;&nbsp;&nbsp;ii)Binary Search Tree<br>

# Tree topics :<br>
&nbsp;&nbsp;&nbsp;i)Constructing Binary Trees from (Inorder and PreOrder) or (Inorder and PostOrder)<br>
&nbsp;&nbsp;&nbsp;i)LCA(Lowest Common Ancestor)<br>
&nbsp;&nbsp;&nbsp;ii)Serialization<br>


# Binary Tree:
  Most of the problems will be Brute Force either DFS or BFS<br>
  Max width of binary tree - Left child : 2 * parentIndex , Right child : (2*parentIndex)+1<br>

# Binary Search Tree:

Problem|Hack|Algorithm
--|--|--
Deleting a node in binary search tree|i)when a parent node which has 2 childrens is deleted,<br>ii)we can replace the parent with right child instead of left child,so that we can use Inorder search algorithm for this problem|Inorder search algorithm

# Complete Binary Tree:

Child node can refer the parent node by <br> 
         &emsp;&emsp;&emsp; ` Parent=Math.floor(i-1)/2` , <br>
         &emsp;&emsp;&emsp; ` Left child: 2i+1`, <br>
         &emsp;&emsp;&emsp; ` Right child: 2i+2`

# Self Balancing Tree :

        1)AVL Tree <br>
        2)Red black tree - TreeSet and TreeMap in Java <br>

# Problems to try before interview :

[1740. Find Distance in a Binary Tree](https://leetcode.com/problems/find-distance-in-a-binary-tree/)<br>
[337. House Robber III](https://leetcode.com/problems/house-robber-iii/)