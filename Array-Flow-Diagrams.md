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
    ArrayTypes-->WithoutModifyingArray;
    ArrayTypes-->GeneralArray;
```

```mermaid
graph TD;
    RotatedArray-->|Create|B[LeftRotateby'D',\nRightRotateby'D']; 
    RotatedArray-->|Edit|C[Edit];
    RotatedArray-->|View|D[View];
    RotatedArray-->|Delete|E[Delete]
```

```mermaid
graph TD;
    RotatedArrayAlgo-->|Create|B[LeftRotateby'D',\nRightRotateby'D']; 
    RotatedArrayAlgo-->|Edit|C[UsingTempArr,\n];
    RotatedArrayAlgo-->|View|D[View];
    RotatedArrayAlgo-->|Delete|E[Delete]
```

```mermaid
graph TD;
    SortedArray-->|Create|B[Insert]; 
    SortedArray-->|Edit|C[Sorting]; 
    SortedArray-->|View|D[2Sum,\n3Sum,\n1standLastOccurence,\nCheckSortedArray]; 
    SortedArray-->|Delete|E[Remove Duplicates,\n]; 
```

```mermaid
graph TD;
    SortedArrayAlgo-->|Create|B[Insert]; 
    SortedArrayAlgo-->|Edit|C[Sorting]; 
    SortedArrayAlgo-->|View|D[2Sum,\n3Sum,\n1standLastOccurence,\nCheckSortedArray]; 
    SortedArrayAlgo-->|Delete|E[CountOfElement,\n]; 
```

```mermaid
graph TD;
    GeneralArray-->|Create|B[Insert]
    GeneralArray-->|Edit|C[Sorting,\n MoveZerosToEnd,\n]
    GeneralArray-->|View|D[Searching,\nSubArraySum,\nSubsetSum,\nSortedArray]
    GeneralArray-->|Delete|E[Delete]
```

```mermaid
graph TD;
    GeneralArrayAlgo-->|Create|B[Insert]
    GeneralArrayAlgo-->|Edit|C[CountOfElement,\n]
    GeneralArrayAlgo-->|View|D[Searching,\nSubArraySum,\nSubsetSum,\nSortedArray]
    GeneralArrayAlgo-->|Delete|E[Delete]
```
