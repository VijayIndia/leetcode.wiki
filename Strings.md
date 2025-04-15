
**ASCII Vs UTF:**

|Ascii|UTF|
|-----|---|
|It is 8 bits which can store 128 characters|It's of types UTF-8 and UTF-16<br> UTF-8 which is 8 bits with extra parity(MSB) bit so it can store 256(-128 to +127)<br> UTF-16 which is 16 bits can store 2^16 characters|
|It can only store the default english characters and special characters and numbers|It can store all other languages like Chinese,Japanese etc along with default Ascii characters |
|Its used in C/C++|UTF-16 is by default used in Java|


|Class Name|Mutablity|Multi-threading support|
|---|----|----------|
|String|Mutable-once object is created we can't change the string<br>Still String concatenation is possible s1(new)=s1(old)+s2; but now s1(new) which is concatenated will create a new object than the s1(old) object |Doesn't Matter -Not required as String can't be modified|
|String Buffer|Immutable - It can be changed at runtime|Thread-Safe class, Shared Object is being used by Multiple Thread|
|String Builder |Immutable - It can be changed at runtim|Not Thread-Safe, Used only by Single Thread|

|String|String Builder|String Buffer|
|------|-------------|--------------|
|String shouldn't be used for concatenation operator|It can used for concatenation operator in single threaded scenario|It can be used for concatenated operation in multi-threaded scenario , because logical parallelism will corrupt the data| 

|equals()|compareTo()|
|--------|-----------|
|It compares by Object reference(address)|It compares Lexicographically(Ascii Value) and returns which string is greater or lesser|

|Usage|Algorithm|Command|
|----|----------|----|
|For String(Character) count ||for(int i=0;i<str1.length;i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;arr1[str1.charAt(i)-'a']++;&nbsp;&nbsp;**//Storing the Count Value**<br>}<br>for(inti=0;i<str1.length;i++){<br>&nbsp;&nbsp;&nbsp;&nbsp;if(arr1[i]!=arr2[i]){&nbsp;&nbsp;**//Retrieving Count Value**<br>&nbsp;&nbsp;&nbsp;&nbsp;return false;<br>}<br>|
|String Reverse||while(low<=high){**//Reverse the Character first**<br>&nbsp;&nbsp;&nbsp;&nbsp;char temp=str[low];<br>&nbsp;&nbsp;&nbsp;&nbsp;str[low]=str[high];<br>&nbsp;&nbsp;&nbsp;&nbsp;str[high]=temp;<br>&nbsp;&nbsp;&nbsp;&nbsp;low++;high--;<br>}<br> <br> for(int end=0;end<n;end++){**//Reverse the String second**<br>&nbsp;&nbsp;&nbsp;&nbsp;if(str[end]==' '){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;reverse(str,start,end-1);<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;start=end+1;<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>}<br>reverse(str,start,n-1);<br>reverse(str,0,n-1);<br>}|
|Substring/Pattern Matching|1.Naive<br>2.Rabin-Karp Algorithm<br> 3.KMP Algorithm|**Rabin-Karp Algorithm:**<br>It works based on Hashing by Comparing the hash value of Pattern string with Text string<br> Ordinay Hash is made efficient & spurious kit(duplicate hash values) are prevent by using following ways <br>&nbsp;&nbsp;&nbsp;&nbsp;**1.Rolling Hash**//For Efficiency<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.%q**//For Efficiency<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.Multiplying by d;**//Ex: when d=5, we will use 5^2 , <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Similarly when d=256,256^2<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Preventing Spurious kit<br> Rabin-Karp Formulae: **t<sub>i+1</sub>=(d\*(t<sub>i</sub>-txt[i]\*d<sup>m-1</sup>)+txt[m+i])%q** <br>&nbsp;&nbsp;&nbsp;&nbsp;where d=256//No of different characters possible or bits in UTF-16<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;m=Length of the Pattern<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;q=Modulo value<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;txt[]= String in which pattern needs to be matched<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ti=Previous <br>**Steps**<br>&nbsp;&nbsp;&nbsp;&nbsp;Step 1:Find Hashing for Pattern<br> &nbsp;&nbsp;&nbsp;&nbsp;Step 2: Find Hashing for String - t<sub>0</sub> <br>&nbsp;&nbsp;&nbsp;&nbsp;Step 3: Generate the Hashing for String t<sub>1</sub> ...............t<sub>n</sub><br>&nbsp;&nbsp;&nbsp;&nbsp;Step 4: Also handle for Negative hash values<br>&nbsp;&nbsp;&nbsp;&nbsp;Step 5:Match the Pattern Hash value with t<sub>0</sub>......t<sub>n</sub><br>&nbsp;&nbsp;&nbsp;&nbsp;Step 6:Then Chek Character by Character manually to verify the Pattern and return matching indexes<br>|
|Palindromic Substrings|Expand around center|647. Palindromic Substrings<br>|

Substring / Pattern Matching:

|Algorithm|Usage|<div style="width:490px">Formulae</div>|Description|Steps|
|---------|-----|--------|-----------|-----|
|Rabin-Karp<br> Algorithm|Pattern<br> Matching|<p>**t<sub>i+1</sub>=(d\*(t<sub>i</sub>-txt[i]\*d<sup>m-1</sup>)+txt[m+i])%q**<p>|It works based on Hashing<br>Pattern str <==Comparing HashValue==> Text str<br><br> Ordinay Hash is replaced with **RollingHash** & **%q** <br>Spurious kit(duplicate hash values) are prevented <br> by using following ways<br>Multiplying by d;//Preventing Spurious kit<br>Ex: when d=5, we will use 5^2 ,<br>Similarly when d=256,256^2<br>|Step 1:Find Hashing for Pattern<br>Step 2: Find Hashing for String - t<sub>0</sub> <br>Step 3: Generate the Hashing for String t<sub>1</sub> ....t<sub>n</sub><br>Step 4: Also handle for Negative hash values<br>Step 5:Match the Pattern Hash value with t<sub>0</sub>..t<sub>n</sub><br>Step 6:Check Character by character manually<br>Step 7:Return matching indexes<br>|
|KMP|Pattern Matching||||
|Z algorithm|Pattern Matching||||
|Boyer Moore|||||
|Manachers algorithm|||||
|Wildcard pattern matching|||||

**Subsequence String:**<br>
