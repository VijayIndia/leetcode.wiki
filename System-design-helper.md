**HTTP Status Codes**

|Kind|Type|
|--|--|
|1XX|Information|
|2XX|Success|
|3XX|Redirection|
|4XX|Client Error Ex:Page Not Found|
|5XX|Server Error|

**Detailed HTTP Status Codes**
<table>
<tr>
<td>

|Status Codes | Detailed Kind | 
|--|--|                
|200|OK|        
|201|Created|
|204|No Content|

</td>
<td>

|Status Code|Detailed Kind|
|-----|-|
|301|Moved Permanently|
|304|Not Modified|
|307|Temporary Redirection|

</td>
<td>

|Status Code|Detailed Kind|
|-----|-|
|400|Bad Request|
|401|Unauthorized response|
|403|Forbidden request|
|404|Not Found|

</td>
<td>

|Status Code|Detailed Kind|
|-----|-|
|500|Internal Server Error|
|502|Bad Gateway|

</td>
</tr>
</table>

**Content Negotiation:**

Request & Response format are negotiated betweeen client & Server.
Ex:Both agree data exchange for i/p & o/p as Json format

They are 2 ways to achieve it

        i)Headers

        ii)Url-extensions


**Headers:**

Request & Response formats are set using the following:

|Request|Response|
|-|-|
|Accept Header|Content-Type|

**Url Extensions:**

Url Extensions (it is in which dataformat can be speicified in the url itselfs Ex:post.json,so response will be a json file)
