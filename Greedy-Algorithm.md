**General Greedy Algorithm Structure:** <br>

getOptimal(Items arr[],int n){<br>
   &nbsp;&nbsp;&nbsp;1.Initialize: result=0<br>
   &nbsp;&nbsp;&nbsp;2.while(all items are not considered)<br>
   &nbsp;&nbsp;&nbsp;{<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i=selectAnItem()<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(feasible(i))<br>
          &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;res=res+i<br>
   &nbsp;&nbsp;&nbsp;}<br>
   &nbsp;&nbsp;&nbsp;3.return result<br>


Algorithm| Given Inputs| Steps| Examples
--|--|--|--
Find Min number of coins| int coins[]={15,10,5}<br>|i)Sort coins in descending fashion<br>ii)for(int i=0;i<coins.length;i++){<br>&nbsp;&nbsp;&nbsp;int currCoinsCount=capacity/coins[i];<br> &nbsp;&nbsp;&nbsp;totalCoinsCount+=currCoinsCount;<br>&nbsp;&nbsp;&nbsp;capacity-=(coins[i]*currCoinsCount;)<br>}<br>|i)Go with DP for accurate answer and all possible inputs<br>ii)For some standard scenarios we can go with greedy approach<br><br>Ex:coins[]={18,1,10}<br> amount=20<br> Greedy approach will select 18(1 coin)+1(2 coins)=3 coins<br> but minCoins count is 10(2 coins).i.e it doesn't work for all scenarios<br>
Activity Selection | int start[]={};<br>int end[]={};|i)Sort the end array<br> ii)Iterate start array(start[i]) and add only items which are not within prev end value(end[i-1]) <br>**i.e** start[i]>end[i-1]<br>|i)N meetings in 1 room<br>
Merge Interval | int start[]={};<br>int end[]={};|i)Sort the start array<br> ii)Iterate start array(start[i]) and add only items which are not within prev end value(end[i-1]) <br>**i.e** start[i]>end[i-1]<br>|
Minimum number of platforms required for Railway |int start[]={};<br>int end[]={}; |i)Sort the start array<br>ii)Sort the end array<br>iii)Try to iterate start and end array combined and try to count<br>|i)Minimum Platforms<br>
Job Sequencing Problem|int deadline[]={}<br>int profit[]={}<br>|i)Sort by Profit<br>ii)Maintain a int slot[]=new int[deadline.length]<br>iii)Try to assign the latest deadline based on available slot and add profit to totalProfit<br>while(deadlineIndex>0 && slot[deadlineIndex]!=0){<br>&nbsp;&nbsp;&nbsp;&nbsp;deadlineIndex--;<br>}<br>if(deadlineIndex>0 && slot[deadlineIndex]==0){<br>&nbsp;&nbsp;&nbsp;&nbsp;slot[deadlineIndex]=1;<br>&nbsp;&nbsp;&nbsp;&nbsp;deadlineCounter++;<br>&nbsp;&nbsp;&nbsp;&nbsp;totalProfit+=profit[1];<br>}<br>
Fractional Knapsack|int val[] = {},<br>int wt[] = {},<br>int capacity;<br>|i)Sort by val[i]/wt[i] in descending order<br>if(wt[i]<capacity){<br>&nbsp;&nbsp;&nbsp;capacity-=wt[i];<br>&nbsp;&nbsp;&nbsp;totalProfit+=val[i];<br>}else if(capacity>0){<br>&nbsp;&nbsp;&nbsp;totalProfit+=(capacity*val[i]/wt[i]);<br>}
Range Problems (Important Pattern)|nums = []|while(r<nums.length-1){<br>&nbsp;&nbsp;&nbsp;currFarthest=0;<br>&nbsp;&nbsp;&nbsp;while(l <= r){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;currFarthest=Math.max(currFarthest,l+nums[l]);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;l++;<br>&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;l=r+1;<br>&nbsp;&nbsp;&nbsp;r=currFarthest;<br>&nbsp;&nbsp;&nbsp;count++;<br>}<br>|1)Jump Game 2<br>2)678.Valid Parenthesis String<br>3)1024. Video Stitching<br>|
Huffman Decoding|


**Sorting Algorithms:**

Sample Input| Sorting Steps | Details
--|--|--
int arr[][]|i)Adding this to ArrayList<int[]><br> ii)arrList.sort(Comparator.comparingInt(a) -> a[1]) or <br><br>i)Arrays.sort(intervals,Comparator.comparingInt(a->a[1]));<br>| Sorting by second element of each array row<br>
int arr[][]|i)Adding this to ArrayList<int[]><br> ii)arrList.sort(Comparator.comparingInt(int[] a) -> a[1]).thenComparingInt(a->a[0])| i)Sorting by second element of each array row and then<br>ii)Sorting by first element of each array row<br>
int arr[]|PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a->-a[1]));|If priorityQueue needed to sort in reverse order

**Other Problems under Greedy Patterns topic in Leetcode:**

**Swapping Problem:**<br>
  &nbsp;&nbsp;&nbsp;670. Maximum Swap<br>
  &nbsp;&nbsp;&nbsp;2384. Largest Palindromic Number<br>
  &nbsp;&nbsp;&nbsp;179. Largest Number<br>

**Balance Paranthesis:**<br>
  &nbsp;&nbsp;&nbsp;1963. Minimum Number of Swaps to Make the String Balanced<br>
  &nbsp;&nbsp;&nbsp;2116. Check if a Parentheses String Can Be Valid<br>

**Maximum After adding k to every element:**<br>
  &nbsp;&nbsp;&nbsp;2530. Maximal Score After Applying K Operations<br>

**Consecutive shoudln't contain same character:**<br>
    &nbsp;&nbsp;&nbsp;1405. Longest Happy String (Refer the solutions: Method1)<br>
    &nbsp;&nbsp;&nbsp;1953. Maximum Number of Weeks for Which You Can Work (Refer the solutions: Method2 )<br>
    &nbsp;&nbsp;&nbsp;621. Task Scheduler<br>
    &nbsp;&nbsp;&nbsp;984. String Without AAA or BBB<br>
    &nbsp;&nbsp;&nbsp;767. Reorganize String<br>
    &nbsp;&nbsp;&nbsp;1054. Distant Barcodes<br>
    &nbsp;&nbsp;&nbsp;2335. Minimum Amount of Time to Fill Cups<br>
    &nbsp;&nbsp;&nbsp;358. Rearrange String k Distance Apart (premium)<br>