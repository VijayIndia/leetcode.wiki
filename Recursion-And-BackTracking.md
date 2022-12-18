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

|Problem Type|Recursion Tree|Logic|Code|Related Problems|
|---|--|----|---|----|
|Subset - Small sets within bigSet(bigArray)|<img width="586" alt="Screen Shot 2022-12-03 at 12 36 45 PM" src="https://user-images.githubusercontent.com/15185122/205456520-a11997c0-2b3c-45a0-9a9c-f27adee4d2c0.png">|i)Do Recursion without adding new Element<br>ii)Do Recursion With adding new Element<br>|recursion("ABC","",0,new ArrayList<String>());//Initial Caller Function<br><br>void recursion(String str,String currStr,int index,ArrayList<String> arrList){<br>&nbsp;&nbsp;&nbsp;&nbsp;if(index==str.length()){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;arrList.add(currStr);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return;<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;recursion(arr,**currStr**,index+1,arrList);<br>&nbsp;&nbsp;&nbsp;&nbsp;recursion(arr,**currStr+str.charAt(index)**,index+1,arrList);<br>}|Subset Sum|
|Permutation - Serveral Possible variations of array(Reordering)|![Screen Shot 2022-12-04 at 2 26 14 AM](https://user-images.githubusercontent.com/15185122/205481233-ec1aac30-b410-4dd7-afa4-d02f2810f5cf.png)|a)Use a for loop for all variation at that index<br> &nbsp;&nbsp;&nbsp;i)Do Swap at the currentIndex of String<br>&nbsp;&nbsp;&nbsp;ii)Make Recursion call<br>&nbsp;&nbsp;&nbsp;iii)Revert the swap done in 1 to get original string<br>|private static void recursion(String str,int currIndex){<br>&nbsp;&nbsp;&nbsp;&nbsp;if(currIndex==str.length()){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;arrList.add(str);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return;<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;int j=currIndex;<br>&nbsp;&nbsp;&nbsp;&nbsp;for(int i=currIndex;i<str.length();i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;str=swap(str,i,j);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;recursion(str,currIndex+1);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;str=swap(str,j,i);<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>}<br>|Possible words from Phone Digits|
|General Recursion||Doing blind Recursion with all possible combos|void recursion(int remainingLength,int a,int b,int c){<br>&nbsp;&nbsp;&nbsp;&nbsp;if(remainingLength==0){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return 0;<br>&nbsp;&nbsp;&nbsp;&nbsp;}else if(remainingLength<0){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return -1;<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;result=max(<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;recursion(n-a,a,b,c),<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;recursion(n-b,a,b,c),<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;recursion(n-c,a,b,c)<br>&nbsp;&nbsp;&nbsp;&nbsp;);<br>&nbsp;&nbsp;&nbsp;&nbsp;if(result==-1){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return -1;<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;return 1+result;<br>}<br>|Rope Cutting Problem|
|Josephus Problem|Watch GFG Video|i)In every recursion call a element is deleted<br>ii)Also Starting index of the element is changed at every recursion call<br>|||
|Tower of Hanoi Problem|Watch GFG Video||||

**Diff Recursion Vs Backtracking :**

|Recursion|Backtracking|
|---------|------------|
|Call all scenarios until it hits basecase| Recursion is stopped at failure scenario, only success scenarios is executed till basecase|

**BackTracking:**<br>

|Example|Explanation|
|---|----|
  |void func(int n){<br> &nbsp;&nbsp;&nbsp;&nbsp;if(n==0)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**return;**<br>&nbsp;&nbsp;&nbsp;print(n);<br>&nbsp;&nbsp;&nbsp;**if(isSafe(n)){**<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;func(n-1);<br>&nbsp;&nbsp;&nbsp;&nbsp;**}**<br>}<br>|In this <br> &nbsp;&nbsp;&nbsp;&nbsp;if(isSafe(n))<br> is the backtracking case <br> |

|Problem Type|Logic|Recursion Tree|
|---|---|--|
|BackTracking|i)Marking the current path as true<br>ii)Do Recursion with the following path<br>iii)If Above recursion returns true,<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return true<br>&nbsp;&nbsp;&nbsp;&nbsp;else<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Mark the current path as false(reverting the above change) and<br>&nbsp;&nbsp;&nbsp;&nbsp;return false  |public boolean backTracking(int rowIndex,int colIndex){<br>&nbsp;&nbsp;&nbsp;&nbsp;if(isSafe(rowIndex,colIndex)){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sol[rowIndex][colIndex]=1;// Marking it as part of Solution<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(rowIndex==2 && colIndex==2 && isSafe(rowIndex,colIndex)){ //Reached final Point && Success flow<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return true;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;boolean rowIncrementResult=backTracking(rowIndex+1,colIndex);//Row Increment<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;boolean colIncrementResult;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(!rowIncrementResult){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;colIncrementResult=backTracking(rowIndex,colIndex+1);//Column Increment<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(rowIncrementResult or colIncrementResult){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return true;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sol[rowIndex][colIndex]=0; //As this option failed, Reverting this index as part of this solution<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;return false; // Reached the failure flow<br> }<br>|
|NQueens Problem|i)**Fill Column by Column**<br> Advantages:<br>&nbsp;&nbsp;&nbsp;&nbsp;a)If logic fails,then only particular column needs to be backtracked or else if implemented differently we would be backtracking for entire matrix <br>&nbsp;&nbsp;&nbsp;&nbsp;b)Advantages are only left columns upper and lower diagonal needs to be checked<br> |Refer GFG video|