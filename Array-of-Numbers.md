**Techniques:**<br>

|Techniques|Related Topics|Explanation|Example Problems|Tag|
|----------|--------------|-----------|----------------|---|
||1d array|Reverse algorithm|Left rotate the element by d elements||
|Having a temp Variable to hold previous calc result|1d array|Kadane's algorithm|Maximum Sum Subarray|Consecutive SubArray|
|Precaculating sum of first K Consecutive elements and then adding the latest element and removing previous element|1d array|Sliding Window technique|Maximum Sum of K Consecutive elements|Consecutive SubArray|
|i)Precalculate sum until it reaches expected sum in a auxilary space<br>ii)Subtract the start indexes from precalculated sum until expected sum is achieved|1d array|Sliding Window technique with O(1) space |Subarray with given Sum|Consecutive SubArray|
|Precalculate total sum in a auxilary space, subtract the index based on query|1d array|Prefix sum - Using O(n) Auxilary space|Multiple queries for the type of array|Consecutive SubArray|
|i)Precalculate total sum in a variable<br>ii)Iterate array and subtract from totalSum(i.e rightsum) and add the arrayelements(i.e leftSum) and compare|1d array|Prefix sum - Using O(1) Auxilary Space ,similar to sliding window|Find Equilibrium point in given Array of integers|Consecutive SubArray|
|1)Predict an element to be maximum element<br> 2)Counting the predicted element and checking whether its more than half|1d array|Moore's Voting Algorithm|Majority element in an array||
|1)Find the first occurence of that element in the array(logn time)<br>2)Find the last occurence of that element in the array(logn time)<br>3)Subtract lastOccurenceIndex and firstOccurenceIndex|1d array|Binary Search Algorithm|Count occurences of a number in a sorted Array||
|1)Have 2 nested For loops and initialize int j=i |2d array|Transpose of a Matrix|Transpose of a Matrix||
|Start iterating from top right corner as from this end<br>we can decrement on left side and increment on down side|2d array| |Search in a row-wise & column-wise sorted matrix||
|1)Do Transpose of a Matrix<br>2)Do Swap of bottom rows to top rows<br>|2d array||Rotate Matrix Anti-clockwise by 90||
|To avoid auxilary space in a 2d array<br>1) Store first row and first col details as a boolean flag,<br>2)From 2...n col or row details , maintain all those data in first row and first col|2d array||Boolean Matrix(GFG-Matrix)||
|i)Find Median count based on (r*c)/2<br>ii)Find min,max,mid element <br>iii)Search using binarySearch<br>|2d array||Find Median of a row-wise sorted Matrix||


**Algorithms:**<br>

|Consecutive Sub Array|Altering the array|Non-Consecutive Array|Sorted Array|
|-----------------|----|----------|--------|
|Sliding Window Technique with O(1) space technique & O(n) space technique|Reversal Algorithm|Moore's Voting algorithm(Search)|Binary Search Algo(Find only 1 Element)|
|Kadane's Algorithm||Using Array elements as Index by marking with -1(InArray Search)|Find Two elements(Two pointer approach)|
|Prefix sum - Using O(n) space technique & O(1) space technique||To Maintain 2 elements in sameIndex using Modulo multiply technique(InArray Sorting)|Unbounded Binary Search(Multiples of 2 search and then binarySearch)|
|BinarySearch(Searching)||Tortoise-Hare (for finding duplicate)|

**Operation Algorithms:**<br>

|Operations |Algorithm|Time Complexity|Space Complexity|
|-----------|---------|---------------|----------------|
|Reversing Array|Two Pointer approach|O(n)|O(1)|
|Remove Duplicates from Sorted Array||||
|Left Rotate Array||||
|||||

**Searching Algorithms:**<br>

Finding Duplicate Element Algorithms:<br>

|Searching an Array|Algorithm|Time Complexity|Space Complexity|
|------------------|---------|---------------|----------------|
|Majority Element(Element present more than half)|Moore's Voting Algorithm|O(n)|O(1)|
|Duplicate Element in a sorted Array|Binary Search|O(logn)|O(1)|
|Duplicate Element , where elements are within array size|Using Array Elements as Index|O(n)|Modifying the given Array|
|Duplicate Element , where elements are within array size and without modifying given array|Tortoise-Hare Algorithm|O(n)|O(1)|

Finding an Element Algorithms:<br>

|Search an Array|Algorithm|Time Complexity|Space Complexity|
|---------------|---------|---------------|----------------|
|Index of first/last occurrence of an element in an sorted Array|Modified Binary Search - Keeping track of found element index and still searching|O(log n)|O(1)|
|Search an element in an Infinite Sized sorted Array|Find the range which contains element by incrementing exponential range of 2,<br> Find element using Binary Search   |O(log n)|O(1)|
|Search an element in an Sorted Rotated Array|Modified Binary Search - Add extra conditions based on minIndex & middleIndex if its rotated|O(log n)|O(1)|
|Peak Element in a sorted Array- Greater than Surrounding elements|Modified Binary Search - whichever side has greater element proceed with that side|O(log n)|O(1)|
|Largest Element in Array|Linear Search|O(n)|O(1)|
|||||

Find multiple Array Elements:<br>

|Search an Array|Algorithm|Time Complexity|Space Complexity|
|---------------|---------|---------------|----------------|
|Two Sum in a sorted Array|Two pointer Approach|O(n)|O(1)|
|Three sum in a sorted Array|Iterate using for loop and use two pointer Approach|O(n2)|O(1)|
|Leaders in Array - No element greater on Right side |Reverse Iteration|O(n)|O(1)|

**Questions to ask for Array Problems ?**<br>
||
|--|
|1)Sorted or Unsorted ? Rotated or Unrotated|
|2)Array elements within range ?|