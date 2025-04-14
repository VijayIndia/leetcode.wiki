**Dynamic Programming :** <br>
         &emsp;&emsp;&emsp;&emsp;i)Its an Optimization of Recursion and backtracking problems<br>

**Identifying DP problem :** <br>
      &emsp;&emsp;&emsp;&emsp;When a problem is complex it needs to be either solved using greedy algorithm or DP.Steps to identify whether this is a DP ?<br>
           &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;i)first Characteristics - Minimum or Maximum of something or Number of ways to do something<br>
           &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;ii)second Characteristics - If we take a better option now, it might affect the future(better) decision and overall output might be impacted<br>
 
|"When you're solving a problem on your own and trying to decide if the second characteristic is applicable, assume it isn't, then try to think of a counterexample that proves a greedy algorithm won't work. If you can think of an example where earlier decisions affect future decisions, then DP is applicable."|
 |--|

&emsp;&emsp;&emsp;Examples: <br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Example 1 : Longest Increasing subsequence - I/p : [1, 2, 6, 3, 5] , Ans is 4, from the subsequence [1, 2, 3, 5].<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;The point where Dp and Greedy differs is When we arrive at 6 whether we take it or not.<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; if we take it , it increases the length by 1 , if we don't take it and explore other option we got a better result<br>

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Example 2 : House robber - I/p: [2, 7, 9, 3, 1], Ans is 2,9,1 will provide higher money.<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;The point where DP and Greedy differs is when we arrive at 7 whether we take it or not. if we take it , it increases the money by 7 than 2 ,<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;if we don't take it and explore other option we got a better result as 12(i.e 2,9,1)<br>


**Memoization Vs Tabulation:**<br>
|Memoization|Tabulation|
|-----------|----------|
|1)Top-Down Approach<br>Elements are filled from n to 1<br> |1)Bottom-up approach<br>Elements are filled from 1 to n <br>|
|2)Easy to implement from Recursive solution|2)Difficult to implement|
|3)Comparitively slower|3)Its faster|
|4)Its recursive Solution|4)Its Iterative Solution|
|Ex:<br>int memo[]={-1,-1,-1};<br> int fib(int n){<br>&nbsp;&nbsp;&nbsp;&nbsp;if(memo[n]==-1){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(n==0 or n==1){<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;res=n;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}else{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;res=fib(n-1)+fib(n-2);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;memo[n]=res;<br>&nbsp;&nbsp;}<br>}|Ex:<br>int fib(int n){<br> &nbsp;&nbsp;memo[0]=0;memo[1]=1;<br>&nbsp;&nbsp;for(int i=0;i<n;i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;memo[i]=memo[i-1]+memo[i-2];<br>&nbsp;&nbsp;}<br>&nbsp;&nbsp; memo[n];<br>}<br>|
|Steps:<br>a)Initialize Array <br>b)Store the result of recursion||
|Ex: 91.Decode ways, we can't write multiple for loops in such scenarios we will go with recursion+Memoization<br> ||
|**Special case problem:**<br>Reference Ex: 72. Edit Distance<br>|**Special case problem:**<br> Reference Ex: 494. Target Sum<br> When we require dp array size from -ve to +ve , we can use<br><br>  &nbsp;&nbsp;for(int j=0;j<nums.length;j++){<br>&nbsp;&nbsp;&nbsp;totalSum+=nums[j];<br>}<br>&nbsp;&nbsp;int dp[][]=new int[nums.length][(2*totalSum)+1];<br>for(int i=1;i<nums.length;i++){<br>for(int currSum=-totalSum;currSum<=totalSum;currSum++){<br>dp[i][currSum+totalSum+nums[i]]+= dp[i-1][currSum+totalSum];<br>}<br>}|

**Thinking the solution :** <br>
          &emsp;&emsp;&emsp;&emsp;i)Think normal recursive way (Brute force way) to solve the problem<br> 
          &emsp;&emsp;&emsp;&emsp;ii)Optimize the recursion approach above using memoization (Top-down approach) (as its easy to think)<br>
          &emsp;&emsp;&emsp;&emsp;iii)Convert the Memoization approach to iterative solution (Bottom-up approach)<br><br>

**For Memoization and Bottom approach - Think the following way:** <br> 
         &emsp;&emsp;&emsp;&emsp;There are 3 things for an DP problem <br>
             &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;i)States <br>
             &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;ii)Recurrence relation <br> 
             &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;iii)Base case <br><br>

Different steps in DP|Example|Concepts
---|--|--
States | i)It defines whether we needed to go with 1d or 2d array <br> ii)When we have 2 variables provided or "do within k operations only" then it will be multi-dimensional<br>|No of States==No of Dimensions<br><br><br>Inorder to reduce dimensions , if values are calculated based on 2 ptrs(Ptr1,Ptr2), try to reduce it to 1 Ptr(Ptr1,total-Ptr1) Ex: 877.Stone Game.
Recurrence relation | i)Static condition<br> ii)Dynamic condition (when we have multiple items)<br>|
Base case | dp[0]=0,<br>dp[1]=1<br>|

**Converting from Top-down approach to Bottom-up approach Tabulation :**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)In the top-down approach instead of using a temporary variable count , we can use 1+recursion(), where '1' will be the count after the method call, so it will be easier to convert it to 1+dp[i] in tabulation.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)In recursion , we will use recursion(currSum+nums[i],i+1) ,instead of it have it like recursion(totalSum-nums[i],i+1) ,so while converting this to Tabulation we can use dp[totalSum-nums[i]],so it will be easy to write code.<br>

**Different kinds of DP problems :**

&emsp;&emsp;&emsp;&emsp;i)1d DP problems<br>
&emsp;&emsp;&emsp;&emsp;ii)Multi-dimensional DP problems<br>
&emsp;&emsp;&emsp;&emsp;iii)String related DP problem<br>
&emsp;&emsp;&emsp;&emsp;iv)States without taking any action problems Ex: Best time to buy and sell stocks with cool off period<br>
&emsp;&emsp;&emsp;&emsp;iv)Counting DP problems Ex: Number of ways to achieve something - For these kind of problem We needed to figure out for 1 then 2 and so on<br>
&emsp;&emsp;&emsp;&emsp;v)Pathing problems - When provided a matrix to move without backtracking only then DP is applicable<br> 

Type of Problem|States|Recurrence relation|Base case|
-----|----|----|----
Counting DP problem|||it shouldn't be set to '0' , as it uses only addition so base case should be some positive value<br>


**Different kinds of Knapsack problem :** <br>

Types of Problem|Solution|Tip|Code|Sample Problems
--|--|--|--|--
0/1 Knapsack Problem|0)You can add an element only once <br> i)You either choose to add the currentElement as part of solution or ignore the currentElement as part of solution<br>ii)we needed to use boolean dp[]=new boolean[]<br> iii)dp[0]=true <br> iv)if dp[i-val]==true then dp[i]=true;<br> v)if the last element is true, then the answer is achieved<br> |i)For Tabulation ,inner loop should always be iterating dp index<br><br>Ex: int dp[]=new int[capacity];<br> &emsp;for(int i=0;i<n;i++){<br>&emsp;&emsp;for(int j=0;j<capacity;j++){<br>|**DP approach:**<br> for(int i=0;i<present.length;i++){<br>&nbsp;&nbsp;&nbsp;for(int j=budget;j>=present[i];j--){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dp[j]=Math.max(dp[j],(future[i]-present[i])+dp[j-present[i]]);<br>&nbsp;&nbsp;&nbsp;}<br>}<br><br><br>**Memoization approach:**<br>public recursion(int zeros,int i){<br>&nbsp;&nbsp;&nbsp;int takenVal=recursion(zeros-curr[i],i+1);<br>&nbsp;&nbsp;&nbsp;int notTakenVal=recursion(zeros,i+1);<br>&nbsp;&nbsp;&nbsp;return Math.max(takenVal,notTakenVal);<br>}<br>|474.Ones and Zeros<br>2431. Maximize Total Tastiness of Purchased Fruits<br>|
Unbounded Knapsack Problem|0)You can add an element any number of times<br> i)When availability of item is present infinite<br>ii)It uses int dp[]=new int[]<br>iii)Other than that , Logic is same as 0/1 Knapsack problem<br>|i)Only diff between 0/1 and Unbounded Knapsack in Tabulation perspective is "Inner for loop" needed to be done in reverse <br><br>For Ex: <br>&emsp;0/1 -> n to 0,<br>&emsp;unbounded -> 0 to n<br>|**DP Problem :**<br>for(int i=0;i<var1.length;i++){<br>&nbsp;&nbsp;&nbsp;for(int j=var1[i];j<=var2;j++){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dp[j]=min(1+dp[j-var1[i]],dp[j]);<br>&nbsp;&nbsp;&nbsp;}<br>}<br><br><br>**Memoization approach:**<br>public int rec(int coins[],int amt,int i){<br>&emsp;if(dp[amt][index]!=-1){<br>&emsp;&emsp;return dp[amt][index];<br>&emsp;}<br>&emsp;for(int i=index;i>=0;i--){<br>&emsp;&emsp;val=Math.min(val,1+recursion());<br>&emsp;}<br>&emsp;dp[amt][index]=val;<br>&emsp;return dp[amt][index];<br>}<br>|39. Combination Sum<br>322. Coin Change<br>|
Kadanes Algorithm |i)its both greedy and DP<br><br> ii)when array has Negative numbers, we will find the exact opposite of the question <br>For Ex: Max circular sum subarray<br>They ask for Max sum , but to solve we find the minSum and do it in a opposite way<br>|Subarray problems are solved using Kadanes|for(int i=0;i<arr.length;i++){<br>&nbsp;&nbsp;&nbsp;dp[i]=max(dp[i-1]+arr[i],arr[i]);<br>&nbsp;&nbsp;&nbsp;max=Max(dp[i],max);<br>}<br>|**Revision problem:**<br>1749. Maximum Absolute Sum of Any Subarray<br><br>**Learning Problem:**<br> 53. Maximum Subarray<br>152. Maximum Product Subarray<br>|
Count Distinct Ways|i)While converting from Top-down to tabulation, you needed to fill every value from 0 to n always, eventhough recursion might not be in increments of 1<br> |i)You can implement using 0/1 and Unbounded Knapsack problem<br><br><br>Ex:For Leetcode 62.Unique Paths<br>Solution using Top-down approach<br>{<br>&nbsp;&nbsp;&nbsp;recursion(row+1,col);<br>&nbsp;&nbsp;&nbsp;recursion(row,col+1);<br>}<br> This pattern will have recursion in 2 or more different ways<br>|for(int row=m-1;row>=0;row--){<br>&nbsp;&nbsp;&nbsp;for(int col=n-1;col>=0;col--){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dp[col]+=dp[col+1];<br>&nbsp;&nbsp;&nbsp;}<br>}<br>
Longest Increasing Subsequence DP |||for(int i=1;i<nums.length;i++){<br>&nbsp;for(int j=i-1;j>=0;j--){<br>&nbsp;&nbsp;if(nums[i]>nums[j]){<br>&nbsp;&nbsp;&nbsp;dp[i]=Math.max(dp[i],dp[j]+1);<br>&nbsp;&nbsp;}<br>&nbsp;}<br>}|
i)Longest Common Subsequence DP,<br>ii)Palindromic Subsequence<br>iii)Edit Distance<br>||| **Matching :** <br> &nbsp;dp[i][j]=1+dp[i-1][j-1];<br> **Not Matching :** <br> &nbsp;dp[i][j]=Math.max(dp[i-1][j],dp[i][j-1]);<br>|72. Edit Distance<br>583. Delete Operation for Two Strings<br>516. Longest Palindromic Subsequence<br>
Digit DP|||| 233. Number of Digit One<br>600. Non-negative Integers without Consecutive Ones<br>902.Numbers At Most N Given Digit Set<br>1012.Numbers With Repeated Digits<br>Number of integers having sum divisible by k (not sure where its present)<br>
Fibonacci Sequence|||for(int i=0;i<n;i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;dp[i]=dp[i-1]+dp[i-2];<br>}<br>|70.Climbing Stairs<br>746. Min Cost Climbing Stairs<br>198. House Robber<br>213. House Robber II<br>279. Perfect Squares<br>
String partition|||for(int i=0;i<s.length();i++){<br>&nbsp;&nbsp;for(String word:wordDict){<br>&nbsp;&nbsp;&nbsp;&nbsp;if(i>= wordlen && (i==wordlen or dp[i-wordlen])){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(s.substring(i-wordlen,i+1).equals(word)){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dp[i]=true;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br> &nbsp;&nbsp;}<br>}<br>|139: Word Break<br>132. Palindrome Partitioning II<br>472: Concatenated Words<br>343: Integer Break<br>
Subset Sum|||for(int i=0;i<num.length;i++){<br>&nbsp;for(int j=amount;j>=0;j--){<br>&nbsp;&nbsp;&nbsp;if(dp[j]>0){<br> &nbsp;&nbsp;&nbsp;&nbsp;dp[j+nums[i]]+=dp[j];<br>&nbsp;&nbsp;}<br>&nbsp;}<br>}|416: Partition Equal Subset Sum<br>494: Target Sum<br>698: Partition to K Equal Sum Subsets<br>
Catalan Numbers||||96: Unique Binary Search Trees<br>22: Generate Parentheses<br>
2D (Grid) DP|||for(int r=0;r<grid.length;r++){<br>&nbsp;&nbsp;for(int c=0;c<grid[0].length;c++){<br>&nbsp;&nbsp;grid[r][c]+=min(grid[r-1][c],grid[r][c-1]);<br>&nbsp;&nbsp;}<br>}<br>|**Revision Problem :**<br> 329. Longest Increasing Path in a Matrix<br><br>**Learning Problems:**<br> 62: Unique Paths<br>63. Unique Paths II<br>64: Minimum Path Sum<br>221. Maximal Square<br>256. Paint House<br>931. Minimum Falling Path Sum<br>562. Longest Line of Consecutive One in Matrix<br>
Matrix Chain Multiplication||||
Trees DP||||
Graph DP||||
State Machine DP , Probability DP,Bit DP |Ignore these topics as they are complex and not frequently asked<br>|



**Popular Patterns :** <br>
|Dynamic Programming Algorithms|Program|Alternative Efficient Solution|Current Code Logic|Application|
|--|--|--|---|---|
|Longest Increasing Subsequence(Uses 1d array)|private int LongestIncreasingSubsequence(int arr[]){<br>&nbsp;&nbsp;&nbsp;&nbsp;int dp[]=new int[arr.length];<br>&nbsp;&nbsp;&nbsp;&nbsp;dp[0]=1;<br>&nbsp;&nbsp;&nbsp;&nbsp;for(int i=1;i<arr.length;i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dp[i]=1;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for(int j=i-1;j>=0;j--){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(arr[j]<arr[i]){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dp[i]=Math.max(dp[j]+1,dp[i]);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;int maxVal=0;<br>&nbsp;&nbsp;&nbsp;&nbsp;for(int i=0;i<dp.length;i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(dp[i]>maxVal){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;maxVal=dp[i];<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;return maxVal;<br>&nbsp;&nbsp;&nbsp;&nbsp;}|Using Binary Search problem|Trying to append the currentValue(+1)<br> to all the previous values which are smaller||
|Longest Common Subsequence(Uses 2d array)|private int LongestCommonSubsequence(){<br>&nbsp;&nbsp;&nbsp;&nbsp;int m = s1.length();n=s2.length();<br>&nbsp;&nbsp;&nbsp;&nbsp;int dp[][]=new int[m+1][n+1];<br>&nbsp;&nbsp;&nbsp;&nbsp;for(int i=0;i<=m;i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dp[i][0]=0;<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;for(int j=0;j<=n;j++){&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dp[0][j]=0;<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;for(int i=1;i<=m;i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for(int j=1;j<=n;j++){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(s1.charAt(i-1)==s2.charAt(j-1)){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dp[i][j]=1+dp[i-1][j-1];<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}else{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dp[i][j]=Math.max(dp[i-1][j],dp[i][j-1]);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>return dp[m][n];<br>}|||i)Git Diff Util<br>|
|Standard Format for finding Min/Max |public static int getMinVal(int arr[],int val){<br>&emsp;int dp[]=new int[val+1];<br>&emsp;dp[0]=0;<br>&emsp;for(int i=1;i<=val;i++){<br>&emsp;&emsp;dp[i]=Integer.MAX_VALUE;<br>&emsp;&emsp;for(int j=0;j<arr.length;j++){<br>&emsp;&emsp;&emsp;&emsp;if(i>=arr[j]){<br>&emsp;&emsp;&emsp;&emsp;&emsp;dp[i]=Math.min(dp[i],dp[i-arr[j]]);<br>&emsp;&emsp;&emsp;&emsp;}<br>&emsp;&emsp;}<br>&emsp;&emsp;if(dp[i]!=Integer.MAX_VALUE){<br>&emsp;&emsp;&emsp;&emsp;dp[i]+=1;<br>&emsp;&emsp;}<br>&emsp;}<br>return dp[val];<br>}<br> |||
|DP 1d array|1)Maximum Cuts<br>2)Longest increasing Subsequence (its also max value)<br>|||
|DP 2d array|Coin Change(Different Ways of getting)|Max:<br> if matches logic <br> &emsp; 1+dp[i-1][j-1];<br>else<br> &emsp; max(dp[i-1][j],dp[i][j-1]);<br> ||

**Optimization things to Know:**<br>
&emsp;&emsp;&emsp;&emsp;i)Whenever half of the 2d array is not used, we can try to reduce it to 1d array (Still with same number of for loop used for 2d array)
&emsp;&emsp;&emsp;&emsp;<img width="462" alt="Screenshot 2024-08-17 at 3 16 12 PM" src="https://github.com/user-attachments/assets/2cd01307-4d39-43e4-87c6-ed699a99f3d7"><br>
&emsp;&emsp;&emsp;&emsp;ii)When a problem states , don't add i-1 and i+1 values to the result, i.e both side of index .For a DP problem,Consider only one side of it (i-1) and as we move forward (i++) automatically, the other side will be ignored. Ex:740. Delete and Earn problem<br>
  &emsp;&emsp;&emsp;&emsp;iii)Counting DP problem , Recurrence relation is sum of 2 different states.Base case is 'not' set to 0 and it requires logical thinking Ex: Climbing stairs where we set Base case as 1 and recurrence relation as dp[i-1]+dp[i-2]<br>

Reference Problems :<br>

https://blog.algomaster.io/p/20-patterns-to-master-dynamic-programming <br>
Dp list by Topic for all problems - https://leetcode.com/discuss/post/1000929/solved-all-dynamic-programming-dp-proble-8m82/<br>
https://leetcode.com/discuss/post/458695/dynamic-programming-patterns-by-aatalyk-pmgr/ <br>
https://leetcode.com/discuss/post/1437879/dynamic-programming-patterns-by-badgujja-lh0i/ <br>

Things to revisit currently <br>

712. Minimum ASCII Delete Sum for Two Strings<br>
1653. Minimum Deletions to Make String Balanced<br>
740. Delete and Earn<br>
1493. Longest Subarray of 1's After Deleting One Element - Sliding Window Problem Revisit<br>
673. Number of Longest Increasing Subsequence<br>
1062. Longest Repeating Substring<br>
646. Maximum Length of Pair Chain<br>
647. Palindromic Substrings<br>
650. 2 Keys Keyboard<br>
651. 4 Keys Keyboard<br>
678. Valid Parenthesis String<br>
714. Best Time to Buy and Sell Stock with Transaction Fee<br>
718. Maximum Length of Repeated Subarray<br>
787. Cheapest Flights Within K Stops<br>
845. Longest Mountain in Array<br>
873. Length of Longest Fibonacci Subsequence<br>
877. Stone Game<br>
918. Maximum Sum Circular Subarray<br>
978. Longest Turbulent Subarray<br>
1024. Video Stitching<br>
1155. Number of Dice Rolls With Target Sum<br>
1227. Airplane Seat Assignment Probability<br>
1277. Count Square Submatrices with All Ones<br>
1334. Find the City With the Smallest Number of Neighbors at a Threshold Distance<br>
1372. Longest ZigZag Path in a Binary Tree<br>
1395. Count Number of Teams<br>
1525. Number of Good Ways to Split a String<br>
1578. Minimum Time to Make Rope Colorful<br>
1626. Best Team With No Conflicts<br>
1774. Closest Dessert Cost<br>
1947. Maximum Compatibility Score Sum<br>
1976. Number of Ways to Arrive at Destination<br>
2110. Number of Smooth Descent Periods of a Stock<br>
2140. Solving Questions With Brainpower<br>
2291. Maximum Profit From Trading Stocks<br>
2310. Sum of Numbers With Units Digit K<br>
2393. Count Strictly Increasing Subarrays<br>
2431. Maximize Total Tastiness of Purchased Fruits<br>
2501. Longest Square Streak in an Array<br>
2645. Minimum Additions to Make Valid String<br>
2673. Make Costs of Paths Equal in a Binary Tree<br>
2957. Remove Adjacent Almost-Equal Characters<br>
2979. Most Expensive Item That Can Not Be Bought<br>
3192. Minimum Operations to Make Binary Array Elements Equal to One II<br>
3205. Maximum Array Hopping Score I<br>
i)22.Generate Paranthesis<br>
iv)91.Decode Ways<br>
v)96.Unique Binary Search Tree<br>
vi)97.Interleaving string<br>
viii)276.Paint Fence<br>
x)309. Best Time to Buy and Sell Stock with Cooldown<br>
xi)333. Largest BST Subtree<br>
xii)376. Wiggle Subsequence<br>
xiii)397. Integer Replacement<br>
xiv)413. Arithmetic Slices<br>
xv)474.Ones and Zeros<br>
xvi)494. Target Sum<br>