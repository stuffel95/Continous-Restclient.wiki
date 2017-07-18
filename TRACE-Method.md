TRACE allows the client to see what is being received at the other end of the request chain and use that data for testing or diagnostic information.

Usage:

```javascript
//initialize the client
var client = new REST();

//fire the request
client.TRACE(url,body,true,function (responseText, statusCode, statusMessage) { 
    //do something
});
```

TRACE method uses foud parameters:
* url
* body
* boolean
* callback function


[[Go back|head method]] | [[Continue reading|options method]]