Bitwise Operator


|Operator|Name|Symbol|Example|Explanation|
|--------|----|-----------|-------|-------|
|&|And|a&b|4&5<br>4->0100<br>5->0101<br>A->0100|NA|
||or|aorb|4or5<br>4->0100<br>5->0101<br>A->0101|NA|
|~|Not|~a|~4<br> 4->0100<br>~4->1011|Ex:<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4->0000 0000 0000 0000 0000 0000 0000 0100<br> ~4->(1's complement of 4)->1111 1111 1111 1111 1111 1111 1111 1011<br>Signed numbers are stored as 32 bits in Java<br>Whereas Negative numbers are stored in 2's complement 32 bits in java which is **2^32-x**<br><br>**Shortcut formula to calculate the binary value** of the above binary number is **2^32-1-x**<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; where **x** denotes the value for which negate needs to be calculated<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **2^32-1** means all 31 bits are 1 <br>**Shortcut formula to calculate the decimal value is (-x-1)**<br> For I/P:4 , O/P:-4-1=> **-5** |
|<<|Left Shift|a<<b|1<<31|**Example:**<br>It can convert the value to positive and when overflowing it will convert to negative<br><br>I/P: a=1;//0000 0000 0000 0000 0000 0000 0000 0001<br>O/P:result=a<<1;//0000 0000 0000 0000 0000 0000 0000 0010//**Ans=2**<br><br>I/P:a=1;//0000 0000 0000 0000 0000 0000 0000 0001<br>O/P:result=a<<31;//1 0000 0000 0000 0000 0000 0000 0000 0000//**Ans=-2147483648**
|<<|Left Shift for Negative Number|a<<b|-1<<1|It will **convert only to negative value** because while shifting to left the **trail values are replaced by 1** for negative numbers<br><br>I/P: int a=-1;//1111 1111 1111 1111 1111 1111 1111 1110(2's complement of 1)<br>O/P:a<<31;//1111 1111 1111 1111 1111 1111 1111 1111//**Ans=-2147483648**<br><br>I/P: int a=-1;//1111 1111 1111 1111 1111 1111 1111 1110(2's complement of 1)<br>O/P: a<<33 which is similar to a<<2 because we can have only 5 bits of left shift operator which is between 0-31 <br><br>Ref:https://stackoverflow.com/questions/34193787/weird-result-of-java-integer-left-shift  |
|>>|Right Shift|a>>b|3>>1|Expelling the right most bit from the given number<br>Its like division,it will move the bits to right side just opposite of Left shift<br>Minimum value it can reach is 0<br><br>I/P: 3(011),<br> O/P: 1(001) |
|>>|Right Shift for Negative Number|a>>b|-3>>1||
|>>>|Unsigned Right Shift|a>>>b|3>>>1||


**Algorithms:**

|Name|Usage|Syntax|Explanation|
|----|-----|-------|-----------|
|Brian and Kerningham Algorithm|Counting Number of bits|while(n>0){<br>&nbsp;&nbsp;&nbsp;n=n&(n-1);<br>&nbsp;&nbsp;&nbsp;count++;<br>}|Right most 1 bit will be removed<br> every time 'And' operation is performed with the (n-1) |