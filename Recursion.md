**Tail End Recursion:**

|Tail End Recursion | Non-Tail End Recursion|
|-------------------|------------------------|
|void func(int n){<br>  &nbsp;&nbsp;&nbsp;&nbsp;print(n);//1<br> &nbsp;&nbsp;&nbsp;&nbsp;func(n-1);//2<br> }<br>   |void func(int n){<br> &nbsp;&nbsp;&nbsp;&nbsp;func(n-1);//2<br>  &nbsp;&nbsp;&nbsp;&nbsp;print(n);//1<br>  }<br> |
|Its faster than non-tail end recursion| Its slower than tail end recursion | 
| Its Space Complexity is O(1) because only 1 copy is stored | Its Space Complexity is O(n) because it needs to do recursive and then print local copy|

**Base Case:**<br>
  Condition to stop the recursion is called as Base case<br>
|Example|Explanation|
|---|----|
  |void func(int n){<br> &nbsp;&nbsp;&nbsp;&nbsp;**if(n==0)**<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**return;**<br>&nbsp;&nbsp;&nbsp;print(n);<br>&nbsp;&nbsp;&nbsp;func(n-1);<br> }<br>|In this <br> &nbsp;&nbsp;&nbsp;&nbsp;if(n==0)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return;<br>  is the base case <br> |

   
   
**Types of Recursion:** <br>

|Problem Type|Recursion Tree|Logic|Code|
|---|--|----|---|
|Subset - Small sets within bigSet(bigArray)|<img width="586" alt="Screen Shot 2022-12-03 at 12 36 45 PM" src="https://user-images.githubusercontent.com/15185122/205456520-a11997c0-2b3c-45a0-9a9c-f27adee4d2c0.png">|i)Do Recursion without adding new Element<br>ii)Do Recursion With adding new Element<br>|recursion("ABC","",0,new ArrayList<String>());//Initial Caller Function<br><br>void recursion(String str,String currStr,int index,ArrayList<String> arrList){<br>&nbsp;&nbsp;&nbsp;&nbsp;if(index==str.length()){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;arrList.add(currStr);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return;<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;recursion(arr,**currStr**,index+1,arrList);<br>&nbsp;&nbsp;&nbsp;&nbsp;recursion(arr,**currStr+str.charAt(index)**,index+1,arrList);<br>}|
|Permutation - Serveral Possible variations of array|||

