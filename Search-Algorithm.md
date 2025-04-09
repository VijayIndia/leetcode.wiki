**Types of Search Algorithm when Provided Array is sorted:**<br>
&nbsp;&nbsp;&nbsp;i)Binary Search<br>
&nbsp;&nbsp;&nbsp;ii)Two pointer approach<br> 

**Binary Search:**<br>
 &nbsp;&nbsp;&nbsp;i)Search in a Sorted Rotated Array -> Refer GFG video and practive in Strivers sheet<br>
 &nbsp;&nbsp;&nbsp;ii)Find a Peak Element -> Refer GFG video and practive in Strivers sheet<br>
 &nbsp;&nbsp;&nbsp;iii)Unsorted Array problems (Special case problems) <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Peak Element (Bitonic array- Increasing and then decreasing array),<br>
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Allocate Minimum Pages<br>
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Sorted Rotated Array<br>  
&nbsp;&nbsp;&nbsp;iv)Binary Search on Answers - Array can be unsorted for this, we don't need to sort for this.Check striver sheet for this<br>

Binary Search On Answers|Question - Pattern Details| Example
--|--|--
Pattern1 |i)Given Array is unsorted<br> ii)Split the array based on some common val Ex: Avg val or Max val<br><br>  **Solution to this problem:**<br> i)Find minElement,maxElement and do binary search<br> ii)if binary search value is in expected range then proceed<br> | i)875. Koko Eating Bananas<br> Refer strivers A-Z sheet
Pattern2 |i)Given Array is unsorted<br> ii)Select Adjacent or contiguous elements Ex: total val<br> Same solution as previous + (find currtotal > midElement and maintain counter)<br> |410.Split Array Largest Sum<br>

<br>
**Two pointer approach:**<br> 
 &nbsp;&nbsp;&nbsp;i)

Priority Queue :<br>
&nbsp;&nbsp;&nbsp;i)Whenever we require repeated sorting ,we go with Priority Queue<br>


Overall :<br>
&nbsp;&nbsp;&nbsp;Whenever we think about Sorting , we needed to think about Regular sorting,Priority Queue,Binary search <br>  