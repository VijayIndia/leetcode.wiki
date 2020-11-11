Bitwise Operator


|Operator|Name|Symbol|Example|Explanation|
|--------|----|-----------|-------|-------|
|&|And|a&b|4&5<br>4->0100<br>5->0101<br>A->0100|NA|
||or|aorb|4or5<br>4->0100<br>5->0101<br>A->0101|NA|
|~|Not|~a|~4<br> 4->0100<br>~4->1011|Ex:<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4->0000 0000 0000 0000 0000 0000 0000 0100<br> ~4->(1's complement of 4)->1111 1111 1111 1111 1111 1111 1111 1011<br>Signed numbers are stored as 32 bits in Java<br>Whereas Negative numbers are stored in 2's complement 32 bits in java<br><br>**Shortcut formula to calculate the binary value** of the above binary number is **2^32-1-x**<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; where **x** denotes the value for which negate needs to be calculated<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **2^32-1** means all 31 bits are 1 <br>**Shortcut formula to calculate the decimal value is (-x-1)**<br> For I/P:4 , O/P:-4-1=> **-5** |
|>>|Right Shift|a>>b|3>>1|Expelling the right most bit from the given number<br>I/P:3(011),<br> O/P: 1(001) |
|>>|Right Shift for Negative Number|a>>b|-3>>1||
