|Usage|Algorithm|Time Complexity|Space Complexity|Example|
|-----|---------|---------------|----------------|-------|
|Array size is bigger, but elements are within smaller range|Counting Sort|O(n+k)|O(k)|n=1000, elements value are between 0-100|
|Array size is bigger, and having elements in higher range |Radix Sort|O(n)|O(n)|n=1000, elements value are between 0-1000,000|
|i)Elements are uniformly distributed<br>ii)Fastest of all sorts for this Uniformly distributed elements|Bucket Sort|O(n)||Ex: n=1000, 100 elements between 0-100, 100 elements between 101-200, 100 elements between 201-300 and so on |
||Selection Sort|O(n^2)|||