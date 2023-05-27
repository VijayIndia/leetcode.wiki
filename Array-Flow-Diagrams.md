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
    ArrayTypes-->SortedArray; 
    ArrayTypes-->RotatedArray;
    ArrayTypes-->Without Modifying Array;
    ArrayTypes-->GeneralArray;
```

```mermaid
graph TD;
    SortedArray-->Create; 
    SortedArray-->Edit; 
    SortedArray-->|View|D[2Sum,\n3Sum,\n,1st and last occurence,\n Check Sorted Array]; 
    SortedArray-->Delete; 

```mermaid
graph TD;
    General Array-->|Create|B[Insert]
    General Array-->|Edit|C[Sorting]
    General Array-->|View|D[Searching,\nSubArraySum,\nSubsetSum,\nSortedArray]
    General Array-->|Delete|E[Delete]
```
