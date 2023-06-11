|Operator|Name|Symbol|Example|Explanation|
|--------|----|-----------|-------|-------|
|&|And|a&b|4&5<br>4->0100<br>5->0101<br>A->0100|NA|
|\||or|aorb|4or5<br>4->0100<br>5->0101<br>A->0101|NA|
|&|xor|a xor b|4 xor 5<br>4->0100<br>5->0101<br>A->001|NA|
|~|Not|~a|~4<br> 4->0100<br>~4->1011|Ex:<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4->0000 0000 0000 0000 0000 0000 0000 0100<br> ~4->(1's complement of 4)->1111 1111 1111 1111 1111 1111 1111 1011<br>Signed numbers are stored as 32 bits in Java<br>Whereas Negative numbers are stored in 2's complement 32 bits in java which is **2^32-x**<br><br>**Shortcut formula to calculate the binary value** of the above binary number is **2^32-1-x**<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; where **x** denotes the value for which negate needs to be calculated<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **2^32-1** means all 31 bits are 1 <br>**Shortcut formula to calculate the decimal value is (-x-1)**<br> For I/P:4 , O/P:-4-1=> **-5** |
|<<|Left Shift|a<<b|1<<31|**Example:**<br>It can convert the value to positive and when overflowing it will convert to negative<br><br>I/P: a=1;//0000 0000 0000 0000 0000 0000 0000 0001<br>O/P:result=a<<1;//0000 0000 0000 0000 0000 0000 0000 0010//**Ans=2**<br><br>I/P:a=1;//0000 0000 0000 0000 0000 0000 0000 0001<br>O/P:result=a<<31;//1 0000 0000 0000 0000 0000 0000 0000 0000//**Ans=-2147483648**
|<<|Left Shift for Negative Number|a<<b|-1<<1|It will **convert only maximum upto zero or else only negative value** because while shifting to left the **trail values are replaced by 0**<br> so even if all the 32 bits are 0 (first sign bit is set to '0' which is +ve) , then the remaining trail zero's are filled ,so the max value can come only to '0'<br> |
|>>|Right Shift|a>>b|3>>1|Expelling the right most bit from the given number<br>Its like division,it will move the bits to right side just opposite of Left shift<br>Minimum value it can reach is 0<br><br>I/P: 3(011),<br> O/P: 1(001) |
|>>|Right Shift for Negative Number|-a>>b|-3>>1|It will convert only to negative value because while shifting to right side the trail values are replaced by 1 (this is only for negative numbers) <br> I/P: int a=-2;//1111 1111 1111 1111 1111 1111 1111 1110(2's complement of -2)<br>O/P:a>>1;//1111 1111 1111 1111 1111 1111 1111 1111//**Ans=-1**<br><br>I/P: int a=-2;//1111 1111 1111 1111 1111 1111 1111 1110(2's complement of -2)<br>O/P: a>>32 which is similar to a>>1 because we can have only 5 bits of left shift operator which is between 0-31 <br><br>Ref:https://stackoverflow.com/questions/34193787/weird-result-of-java-integer-left-shift|
|>>>|Unsigned Right Shift for Negative Number|-a>>>b|-3>>>1|It will convert to Positive value because while shifting to right side the trail values are replaced by 0 ,because the sign bit is changed to '0'(+ve sign) at firsthand<br><br>Ex:<br> I/P:int a=-2;//1111 1111 1111 1111 1111 1111 1111 1110(2's complement of -2)<br> O/P: -2>>>2; // 0111 1111 1111 1111 1111 1111 1111 1111 //**Ans:2147483647**|


**Algorithms:**

|Name|Usage|Syntax|Explanation|
|----|-----|-------|-----------|
|Brian and Kerningham Algorithm|Counting Number of bits|while(n>0){<br>&nbsp;&nbsp;&nbsp;n=n&(n-1);<br>&nbsp;&nbsp;&nbsp;count++;<br>}|Right most 1 bit will be removed<br> every time 'And' operation is performed with the (n-1) |

**Applications:**

**ShortCuts:**
|Usage|Command|
|-----|-------|
|Rightmost bit|Math.log(n&-n)/Math.log(2.0)|
|LeftMost bit|(int)(Math.log(N)/Math.log(2))|
|Counting bit|n&(n-1)|
|Identify Sparse bit(2 or more consecutive 1 bits)|n&(n>>1)|
|Decimal Value of odd bits ...10101010|0xAAAAAAAA|
|Decimal Value of even bits ....10101|0x55555555|
|Binary to Gray|n^(n>>1)|
|Current Bit is dependent on all Previous bits(Inverse formulae)(Gray to Binary)|while(n!=0){<br> &nbsp;&nbsp;&nbsp;&nbsp;inv^ =n; <br> &nbsp;&nbsp;&nbsp;&nbsp;n=n>>1;<br>} |
|Count of Total Set bits|Ans=(Possibilities when MSB is set as 0)+(Possibilities when MSB is set as 1)<br>Possibilities when MSB is set as 0=(1<<(msb-1))*msb)<br>Count of MSB is set as 1=(n-(1<<msb))+1//Counting only the MSB element * Number of times it occurs(1 * No of times)<br>Recursively finding for the next elements=countSetBits(n-(1<<msb))<br>|

How does ~(negate) operation works and why they choose 2's complement :<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)We store negative numbers in the form of 2's complement.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)2's complement means Taking 1's complement and Add 1 to it.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Reason is in other formats representing 0 as +ve Zero and -ve Zero is different, but only in this 2's complement its represented the same way<br>  

|Problems which needs to be practiced|
|----|
|PowerSet|
|Two Odd Occuring|
|Count total Set bits|
|Gray Code to Binary|
|Binary to Gray Code|

