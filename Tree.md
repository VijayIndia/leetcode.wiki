# Types of Trees :<br>
&nbsp;&nbsp;&nbsp;i)Binary Tree<br>
&nbsp;&nbsp;&nbsp;ii)Complete Binary tree<br>
&nbsp;&nbsp;&nbsp;iii)Perfect Binary tree<br>
&nbsp;&nbsp;&nbsp;ii)Binary Search Tree<br>

# Tree topics :<br>
&nbsp;&nbsp;&nbsp;i)Constructing Binary Trees from (Inorder and PreOrder) or (Inorder and PostOrder)<br>
&nbsp;&nbsp;&nbsp;i)LCA(Lowest Common Ancestor)<br>
&nbsp;&nbsp;&nbsp;ii)Serialization<br>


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