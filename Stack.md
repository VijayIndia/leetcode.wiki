**Techniques:**

|Techniques|Related Topics|Explanation|Example Problems|Tag|
|----------|--------------|-----------|----------------|---|
|Iterating array in original order|1d array|Maintaining only larger elements index in stack|Previous Greater Element||
|Iterating array in original order and finding difference between index|1d array|Maintaining only larger elements index in stack and finding diff between currentElementIndex and stack peek|Stock Span problem||
|Iterating array in reverse order|1d array|Maintaining only larger elements index in stack|Next Greater Element||
|Using 2 Stack - iterating in both original & reverse order|1d array|1 stack for maintaining smallest element by iterating in original order,<br>1 stack for maintaining smallest element by iterating in reverse order|Largest Rectangular in Histogram||
||1d array|Reverse algorithm|Left rotate the element by d elements||
|Having a temp Variable to hold previous calc result|1d array|Kadane's algorithm|Maximum Sum Subarray|Consecutive SubArray|
|Precaculating sum of first K Consecutive elements and then adding the latest element and removing previous element|1d array|Sliding Window technique|Maximum Sum of K Consecutive elements|Consecutive SubArray|
|i)Precalculate sum until it reaches expected sum in a auxilary space<br>ii)Subtract the start indexes from precalculated sum until expected sum is achieved|1d array|Sliding Window technique with O(1) space |Subarray with given Sum|Consecutive SubArray|
|Precalculate total sum in a auxilary space, subtract the index based on query|1d array|Prefix sum - Using O(n) Auxilary space|Multiple queries for the type of array|Consecutive SubArray|
|i)Precalculate total sum in a variable<br>ii)Iterate array and subtract from totalSum(i.e rightsum) and add the arrayelements(i.e leftSum) and compare|1d array|Prefix sum - Using O(1) Auxilary Space ,similar to sliding window|Find Equilibrium point in given Array of integers|Consecutive SubArray|
|1)Predict an element to be maximum element<br> 2)Counting the predicted element and checking whether its more than half|1d array|Moore's Voting Algorithm|Majority element in an array||
|Using 2 Stack - iterating in both original & reverse order|2d array||Largest Rectangle in with all 1's(Its similar to Largest rectangular in histogram)|Consecutive SubArray|



|Consecutive Sub Array|Altering the array|Non-Consecutive Array|
|-----------------|----|----------|
|Sliding Window Technique with O(1) space technique & O(n) space technique|Reversal Algorithm|Moore's Voting algorithm|
|Kadane's Algorithm|||
|Prefix sum - Using O(n) space technique & O(1) space technique|||
||||


