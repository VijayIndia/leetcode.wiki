```mermaid
graph TD;
    ArrayElement-->Numeric;
    ArrayElement-->Text;
```

```mermaid
graph TD;
    ArrayDimension-->1dArray; 
    ArrayDimension-->2dArray;
```

```mermaid
graph TD;
    Array-->|Create|B[Insert]
    Array-->|Edit|C[Sorting]
    Array-->|View|D[Searching,\nSubArraySum,\nSubsetSum,\nSortedArray]
    Array-->|Delete|E[Delete]
```

**Operation Algorithms:**<br>

|Operations |Algorithm|Time Complexity|Space Complexity|
|-----------|---------|---------------|----------------|
|Reversing Array|Two Pointer approach|O(n)|O(1)|
|Remove Duplicates from Sorted Array|Iterative|O(n)|O(1)|
|Left Rotate Array||||
|||||

**Searching Algorithms:**<br>

**Finding Duplicate Element Algorithms:**<br>

|Searching an Array|Algorithm|Time Complexity|Space Complexity|
|------------------|---------|---------------|----------------|
|Majority Element(Element present more than half)|Moore's Voting Algorithm|O(n)|O(1)|
|Duplicate Element in a sorted Array, only if elements are consecutive|Binary Search|O(logn)|O(1)|
|Duplicate Element , where elements are within array size|Using Array Elements as Index|O(n)|Modifying the given Array|
|Duplicate Element , where elements are within array size and without modifying given array|Tortoise-Hare Algorithm|O(n)|O(1)|

**Finding an Element Algorithms:**<br>

|Search an Array|Algorithm|Time Complexity|Space Complexity|
|---------------|---------|---------------|----------------|
|Index of first/last occurrence of an element in an sorted Array|Modified Binary Search - Keeping track of found element index and still searching|O(log n)|O(1)|
|Search an element in an Infinite Sized sorted Array|Find the range which contains element by incrementing exponential range of 2,<br> Find element using Binary Search   |O(log n)|O(1)|
|Search an element in an Sorted Rotated Array|Modified Binary Search - Add extra conditions based on minIndex & middleIndex if its rotated|O(log n)|O(1)|
|Peak Element in a sorted Array- Greater than Surrounding elements|Modified Binary Search - whichever side has greater element proceed with that side|O(log n)|O(1)|
|Largest Element in Array|Linear Search|O(n)|O(1)|
|||||

**Find multiple Array Elements:**<br>

|Search an Array|Algorithm|Time Complexity|Space Complexity|
|---------------|---------|---------------|----------------|
|Two Sum in a sorted Array|Two pointer Approach|O(n)|O(1)|
|Three sum in a sorted Array|Iterate using for loop and use two pointer Approach|O(n2)|O(1)|
|SubSet sum(any combo of elements) in a Array|Recursion||O(1)|
|Leaders in Array - No element greater on Right side |Reverse Iteration|O(n)|O(1)|
|Previous Greater Element for All array elements - Closest greater element on Left side<br> or<br> Next Greater Element for All array elements - Closest greater element on Right Side<br> or<br> Stock Span problem for all Array elements - Consecutive Smaller elements on left side<br>  |Stack|O(n)|O(n)|

|Definition|Explanation|
|----------|-----------|
|SubSequence|Elements should be in increasing Order|
|SuperSequence|We need to have SubSequence of 2 strings in increasing order<br>Ex: S1="GEEK"<br> S2="GEFK"<br> SuperSequence="GEEFK"  |