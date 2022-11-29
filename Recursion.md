**Tail End Recursion:**

|Tail End Recursion | Non-Tail End Recursion|
|-------------------|------------------------|
|void func(int n){<br> print(n);<br> func(n-1);<br> }<br>   |void func(int n){<br> func(n-1);<br> print(n);<br>  }<br> |
|Its faster than non-tail end recursion| Its slower than tail end recursion | 
| Its Space Complexity is O(1) because only 1 copy is stored | Its Space Complexity is O(n) because it needs to do recursive and then print local copy|

**Base Case:**<br>
  Condition to stop the recursion is called as Base case<br>
  void func(int n){<br> **if(n==0)**<br>**return;**<br> print(n);<br> func(n-1);<br> }<br>
   
   In this <br>if(n==0)<br>
              &nbsp;&nbsp;&nbsp;return;<br>  is the base case  