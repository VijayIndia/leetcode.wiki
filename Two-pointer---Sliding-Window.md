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

Types of Problem | Solution|Code |Sample Problems
---|---|---|---| 
Basic 2 Pointer Pattern(Medium problem)||Map<Integer,Integer> map = new HashMap<>();<br>&nbsp;while(rightPtr<arr.length){<br>&nbsp;&nbsp;currVal = map.getOrDefault(arr[rightPtr],0);<br>&nbsp;&nbsp;map.put(arr[rightPtr],currVal+1);<br>&nbsp;&nbsp;&nbsp;&nbsp;while(map.size()>2){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(leftPtr<rightPtr){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;currVal=map.get(arr[leftPtr]);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(currVal>1){<br>map.put(arr[leftPtr],currVal-1);<br>&nbsp;&nbsp;&nbsp;}else{<br>&nbsp;&nbsp;&nbsp;&nbsp;map.remove(arr[leftPtr]);<br>&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;leftPtr++;<br>&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;maxLength=Math.max(rightPtr-leftPtr+1,maxLength);<br>&nbsp;&nbsp;&nbsp;rightPtr++;<br>&nbsp;&nbsp;&nbsp;}|3.Longest Substring Without Repeating Characters|
Count of Subarrays with Sum 'K'|This is an extension of 2 pointer instead of maintaining pointers,we maintain the frequency in map<br>  &nbsp;&nbsp;&nbsp;i)Store total, frequency in Map<br>&nbsp;&nbsp;&nbsp;ii)Store the frequency as follows(0,1)<br>&nbsp;&nbsp;&nbsp;iii)All other logic is similar to 2 pointer |Map<Integer,Integer> hashMap = new HashMap<>();<br>hashMap.put(0,1);<br>for(int i=0;i<nums.length;i++){<br>&nbsp;&nbsp;total+=nums[i];<br>&nbsp;&nbsp;int currVal=hashMap.getOrDefault(total-k,0);<br>&nbsp;&nbsp;subArrayCount+=currVal;<br>&nbsp;&nbsp;int insertVal=hashMap.getOrDefault(total,0);<br>&nbsp;&nbsp;hashMap.put(total,insertVal+1);<br>}<br>|560. Subarray Sum Equals K<br>930. Binary Subarrays With Sum<br>|


678. Valid Parenthesis String<br>

**Prefix Sum:** <br>

&nbsp;&nbsp;&nbsp;i)We try to calculate the sum of entire array and store it in 1d array<br>
&nbsp;&nbsp;&nbsp;ii)When negative numbers are present in array, Ex:  1546. Maximum Number of Non-Overlapping Subarrays With Sum Equals Target (This is must-do)<br> 
&nbsp;&nbsp;&nbsp;iii)Its only suitable for Subarray,not for  subsequence or subset<br>
