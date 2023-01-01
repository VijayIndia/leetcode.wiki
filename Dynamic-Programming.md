Single Dimensional Array:<br>
i)If values are calculated based on previously calculated values(previous columns) then we need to use only 1 ptr(Current Ptr), an additional ptr 2nd Ptr will be based on the (Current Ptr - X).<br>  
**Memoization:**<br>
**Tabulation:**<br>
|Memoization|Tabulation|
|-----------|----------|
|1)Top-Down Approach|1)Bottom-up approach|
|2)Easy to implement from Recursive solution|2)Difficult to implement|
|3)Comparitively slower|3)Its faster|
|Ex:<br>int memo[]={-1,-1,-1};<br> int fib(int n){<br>&nbsp;&nbsp;&nbsp;&nbsp;if(memo[n]==-1){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(n==0 or n==1){<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;res=n;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}else{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;res=fib(n-1)+fib(n-2);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;memo[n]=res;<br>&nbsp;&nbsp;}<br>}||
