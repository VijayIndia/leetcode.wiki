# Two Pointer/Sliding Window:

&nbsp;&nbsp;&nbsp;i)Constant size Sliding Window<br>
&nbsp;&nbsp;&nbsp;ii)Longest Subarray/Substring where < condition > <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Template for this format is Implement in the following order<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)BruteForce <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b)Better<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;c)Optimal<br>
&nbsp;&nbsp;&nbsp;iii)No of Subarrays where < condition > -> VVIP topic<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Using Pattern 2 <br>
&nbsp;&nbsp;&nbsp;iv)Shortest/ Minimum window (Not important)<br>

# When to use Two Pointer/Sliding window : 

   i)Subarray - find a specific window <br>

# Patterns 

Types of Problem | Solution |Tip|Code |Sample Problems
---|---|---|---|---| 
Count of Subarrays with Sum 'K'|This is an extension of 2 pointer instead of maintaining pointers,we maintain the frequency in map<br>  &nbsp;&nbsp;&nbsp;i)Store total, frequency in Map<br>&nbsp;&nbsp;&nbsp;ii)Store the frequency as follows(0,1)<br>&nbsp;&nbsp;&nbsp;iii)All other logic is similar to 2 pointer || Map<Integer,Integer> hashMap = new HashMap<>();<br>hashMap.put(0,1);<br>for(int i=0;i<nums.length;i++){<br>&nbsp;&nbsp;total+=nums[i];<br>&nbsp;&nbsp;int currVal=hashMap.getOrDefault(total-k,0);<br>&nbsp;&nbsp;subArrayCount+=currVal;<br>&nbsp;&nbsp;int insertVal=hashMap.getOrDefault(total,0);<br>&nbsp;&nbsp;hashMap.put(total,insertVal+1);<br>}<br>|560. Subarray Sum Equals K<br>930. Binary Subarrays With Sum<br>|
