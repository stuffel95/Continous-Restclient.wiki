OPTIONS describes which options you have after requesting a resource. With this information the client knows what to do next or what is possible if you habe gathered this resource.

Usage:

```javascript
//initialize the client
var client = new REST();

//firing the request
client.OPTIONS(url,true,function (responseText, statusCode, statusMessage) {
    //do something
});
```
OPTIONS uses three parameters:
* url
* boolean
* callback function


[[Go back|trace method]]