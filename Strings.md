
**ASCII Vs UTF:**

|Ascii|UTF|
|-----|---|
|It is 8 bits which can store 128 characters|It's of types UTF-8 and UTF-16<br> UTF-8 which is 8 bits with extra parity(MSB) bit so it can store 256(-128 to +127)<br> UTF-16 which is 16 bits can store 2^16 characters|
|It can only store the default english characters and special characters and numbers|It can store all other languages like Chinese,Japanese etc along with default Ascii characters |
|Its used in C/C++|UTF-16 is by default used in Java|

|String|String Buffer/String Builder|
|------|----------------------------|
|Immutable - once object is created we can't change the string|Mutable - We can change the object even after creating the string|
||StringBuff|

|Class Name|Mutablity|Multi-threading support|
|---|----|----------|
|String|Mutable-once object is created we can't change the string|Doesn't Matter -Not required as String can't be modified|
|String Buffer|Immutable - It can be changed at runtime|Thread-Safe class, Shared Object is being used by Multiple Thread|
|String Builder |Immutable - It can be changed at runtim|Not Thread-Safe, Used only by Single Thread|

|equals()|compareTo()|
|--------|-----------|
|It compares by Object reference(address)|It compares Lexicographically and returns which string is greater or lesser|
