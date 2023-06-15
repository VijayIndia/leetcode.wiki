|Usage|Algorithm|Time Complexity|Space Complexity|Example|
|-----|---------|---------------|----------------|-------|
|Array size is bigger, but elements are within smaller range|Counting Sort|O(n+k)|O(k)|n=1000, elements value are between 0-100|
|Array size is bigger, and having elements in higher range |Radix Sort|O(n)|O(n)|n=1000, elements value are between 0-1000,000|
|i)Elements are uniformly distributed<br>ii)Fastest of all sorts for this Uniformly distributed elements|Bucket Sort|O(n)||Ex: n=1000, 100 elements between 0-100, 100 elements between 101-200, 100 elements between 201-300 and so on |
|Reduce Costly Memory writes||O(n^2)||Ex: EEPROM<br>Selection Sort - Does minimum number of swaps compared to other algorithms<br> Cycle Sort- Better than Selection sort, its Optimal|
|Swap only Adjacent elements|Bubble sort|||i)It traverses from left to right<br>ii)Optimized version of Bubble sort is called Cocktail sort, it traverses on both the sides|
|Small number of elements to Sort|Insertion sort|||i)Also for small number of elements|
|Sort in a embedded system with very less memory|Shell sort|(O(nlog^2 n) or O(n(logn)^2)||i)Shell sort doesn't use extra memory and have a better time complexity.<br>ii)Even Insertionsort or Selectionsort doesn't use extra memory but takes more time<br>|

Generic Algorithms:<br>
&emsp;&emsp;&emsp;&emsp;Quick Sort - Extra Space for recursion calls(logn)<br>
&emsp;&emsp;&emsp;&emsp;Merge Sort - Extra Space for recursion calls and merging (logn)<br>
Unknown Array size - Best Time Complexity  - O(nlogn) - MergeSort, HeapSort Worst case time complexity is O(nlogn)<br>
Quick Sort - O(n2) in worst case , but works better than MergeSort, Heapsort on average.Its <br>

General Purpose Algorithm:<br>

|Usage|Algorithm|Time Complexity|Space Complexity|Example|
|-----|---------|---------------|----------------|-------|