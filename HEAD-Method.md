The HEAD method is to collect metadata of an resource.
You could check if something exist for example with using this method.

Usage:

```javascript
//initialize the client
var client = new REST();

//fire the request
client.HEAD(url,true,function (responseText, statusCode, statusMessage) { 
    //do something
});
```

HEAD method uses three parameters:
* url
* boolean
* callback function

In this case the response will be the meta information of the resource.

[[Go back|post method]] | [[Continue reading|trace method]]