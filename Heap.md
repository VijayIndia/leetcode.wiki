**Heap:**

&emsp;&emsp;&emsp;&emsp;i)Heap is internally implemented using array and not using trees. Heap has a pictorial representation of trees but its only for readability<br>&emsp;&emsp;&emsp;&emsp;ii)Heap is only used when sorting more number of times , if the element needed to be sorted even after removing and readding the modified element<br>

&emsp;&emsp;&emsp;&emsp;Heap has 2 properties<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;i)Complete Binary Tree<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;ii)All child elements should be lesser than parent(max Heap) and Greater than parent(min Heap) 

&emsp;&emsp;&emsp;&emsp;Heap is of 2 types<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;i)Min Heap<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;ii)Max Heap<br>

**Heap Problems template:**<br><br>
&emsp;&emsp;&emsp;&emsp;K Largest Elements:(Opposite Heap to solve the problem)<br>
             &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;-> For this we needed to use MinHeap(Yes,its not Max Heap)<br>
             &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;-> We needed to maintain a minHeap only for K elements(not all elements provided)<br>
             &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;-> Compare all the remaining elements with MinHeap peek element and discard other elements<br>
&emsp;&emsp;&emsp;&emsp;K closest Elements:(Opposite Heap to solve the problem)<br>
             &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;-> For this we needed to use MaxHeap<br>
             &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;-> We maintain the difference pair(differenceValue,ArrIndex) and do maxHeap based on differenceValue<br> 
             &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;-> Compare all the remaining elements with MaxHeap peek element and discard other elements<br>


