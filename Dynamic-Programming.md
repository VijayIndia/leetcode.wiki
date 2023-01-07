Single Dimensional Array:<br>
i)If values are calculated based on previously calculated values(previous columns) then we need to use only 1 ptr(Current Ptr), an additional ptr 2nd Ptr will be based on the (Current Ptr - X).<br>  
**Memoization Vs Tabulation:**<br>
|Memoization|Tabulation|
|-----------|----------|
|1)Top-Down Approach<br>Elements are filled from n to 1<br> |1)Bottom-up approach<br>Elements are filled from 1 to n <br>|
|2)Easy to implement from Recursive solution|2)Difficult to implement|
|3)Comparitively slower|3)Its faster|
|4)Its recursive Solution|4)Its Iterative Solution|
|Ex:<br>int memo[]={-1,-1,-1};<br> int fib(int n){<br>&nbsp;&nbsp;&nbsp;&nbsp;if(memo[n]==-1){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(n==0 or n==1){<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;res=n;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}else{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;res=fib(n-1)+fib(n-2);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;memo[n]=res;<br>&nbsp;&nbsp;}<br>}|Ex:<br>int fib(int n){<br> &nbsp;&nbsp;memo[0]=0;memo[1]=1;<br>&nbsp;&nbsp;for(int i=0;i<n;i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;memo[i]=memo[i-1]+memo[i-2];<br>&nbsp;&nbsp;}<br>&nbsp;&nbsp; memo[n];<br>}<br>|
|Steps:<br>a)Initialize Array <br>b)Store the result of recursion||

|Dynamic Programming Algorithms||
|--|--|
|Longest Common Subsequence||
|Longest Increasing Subsequence|private int LongestCommonSubsequence(int arr[]){<br>&nbsp;&nbsp;&nbsp;&nbsp;int dp[]=new int[arr.length];<br>&nbsp;&nbsp;&nbsp;&nbsp;dp[0]=1;<br>&nbsp;&nbsp;&nbsp;&nbsp;int lastValuedIndex=0;<br>&nbsp;&nbsp;&nbsp;&nbsp;for(int i=1;i<arr.length;i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dp[i]=1;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for(int j=i-1;j>=0;j--){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(arr[j]<arr[i]){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dp[i]=Math.max(dp[j]+1,dp[i]);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;int maxVal=0;<br>&nbsp;&nbsp;&nbsp;&nbsp;for(int i=0;i<dp.length;i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(dp[i]>maxVal){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;maxVal=dp[i];<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;return maxVal;<br>&nbsp;&nbsp;&nbsp;&nbsp;}|