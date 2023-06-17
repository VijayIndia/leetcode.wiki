|Stable Sorting Algorithm|Unstable Sorting Algorithm|
|------------------------|--------------------------|
|This is only required for Objects such as Integer,Custom Object and not required for primitives|This is only required for Objects such as Integer,Custom Object and not required for primitives|
|Ex:<br>Given Array is ordered by rollNumber <br>{cs,101},{ECE,205},{ECE,203},{cs,105}<br>Requirement is to Order by Department<br>if the sorting algorithm only fulfills the requirement and skips to maintain the order of rollNumber then its called Unstable algorithm<br> if its sorted as {cs,105},{cs,101},{ECE,205},{ECE,203}|If sorting algorithm preservers the order and also fulfills the requirement then its a stable algorithm<br> {cs,101},{cs,105},{ECE,203},{ECE,205}<br> Ex: Merge Sort|
|Ex: Bubble Sort, Insertion Sort,Merge Sort| Ex: Selection sort, Quick sort, Heap Sort|

|Usage|Algorithm|Time Complexity|Space Complexity|Example|
|-----|---------|---------------|----------------|-------|
|Array size is bigger, but elements are within smaller range|Counting Sort|O(n+k)|O(k)|n=1000, elements value are between 0-100|
|Array size is bigger, and having elements in higher range |Radix Sort|O(n)|O(n)|n=1000, elements value are between 0-1000,000|
|i)Elements are uniformly distributed<br>ii)Fastest of all sorts for this Uniformly distributed elements|Bucket Sort|O(n)||Ex: n=1000, 100 elements between 0-100, 100 elements between 101-200, 100 elements between 201-300 and so on |
|Reduce Costly Memory writes||O(n^2)||Ex: EEPROM<br>Selection Sort - Does minimum number of swaps compared to other algorithms<br> Cycle Sort- Better than Selection sort, its Optimal|
|Swap only Adjacent elements|Bubble sort|O(n^2)|Inplace , so no extra memory|i)It traverses from left to right<br>ii)Optimized version of Bubble sort is called Cocktail sort, it traverses on both the sides|
|Small number of elements to Sort|Insertion sort|||i)Also for small number of elements|
|Sort in a embedded system with very less memory|Shell sort|(O(nlog^2 n) or O(n(logn)^2)||i)Shell sort doesn't use extra memory and have a better time complexity.<br>ii)Even Insertionsort or Selectionsort doesn't use extra memory but takes more time<br>|

Generic Algorithms:<br>
Unknown Array size - Best Time Complexity  - O(nlogn) - MergeSort, HeapSort Worst case time complexity is O(nlogn)<br>
Quick Sort - O(n2) in worst case , but works better than MergeSort, Heapsort on average.Its <br>


|Merge Sort|Heap Sort|Quick Sort|
|----------|---------|----------|
|Stable Sort Algorithm|Not Stable Sort|Not Stable Sort|
|Time Complexity - O(nlogn)|Time Complexity - O(nlogn)|Time Complexity - O(n^2) in worst case but works better in Average case|
|Extra Space for recursion calls and merging (logn)|--|Extra Space for recursion calls(logn)|
|Its best suited for LinkedList|It can't be modified for LinkedList, bcoz it needs random access|It needs random access, but can work on linked list with same time complexity|
|Its good for Tape drive , where data can be accessed in sequential way or <br>General Purpose Sorting algorithm or<br> For External Sorting|||
|Divide and Conquer algorithm<br>They are best suited for Parallel Processing||Divide and Conquer algorithm<br>They are best suited for Parallel Processing|

Hybrid Sorting:(Used in Libraries):<br>

TimSort -  InsertionSort - Smaller inputs or input becomes small in case of recursive calls, MergeSort - General Input<br>
IntroSort<br> - Insertion Sort - Smaller inputs ,QuickSort - General Input,HeapSort - When quicksort creates partitioning more than log(n) <br>

Sorting Algorithm used in Java:<br>
|Java| Sorting Algorithm |
|-------------------------|----------------------------|
|Primite DataTypes|Dual Pivot Quicksort - Unstable algorithm as stability is not a concern|
|Non-Primitive DataTypes|Merge sort adaption of Timsort - Stable algorithm as stability is a concern|

|Java|Sorting Algorithm|Notes|
|----|-----------------|---|
|Primitive DataTypes | Arrays.sort() ||
|Non Primitive DataTypes| Arrays.sort() with Comparator,Comparable<br><br>Collections.sort with Comparable,Comparator|Wrapper of Primitives types such as Integer,Character - Arrays.sort() with Comparable Interface<br> Collections.reverseOrder()|


|Algorithm Name |How it works|Type|Space|Time|Stability|
|----|---|---|---|---|---|
|Bubble sort|Storing the higher elements at the end of the array|Iteration|In-Place|O(n^2)|Stable|
|Selection sort|Storing the lower value elements at the start of the array|Iteration|In-Place|O(n^2)|Un-stable|
|Insertion sort|Keep the elements sorted and keep adding current elements to the sorted array|Reverse Iteration|In-Place|O(n^2)<br> BestCase-O(n) when given array is sorted|Stable|
|Merge Sort||Recursion|Extra Space |O(nlogn)|Stable|
|Quick Sort|It outperforms MergeSort for Arrays<br>|||||
