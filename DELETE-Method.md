DELETE is a method to delete resources.

Usage:

```javascript
//initialize rest client
var client = new REST();

//fire delete request
client.DELETE(url,true,function (responseText, statusCode, statusMessage) { 
    //do something
});

```

DELETE request uses three parameters:
* url
* boolean
* callback function


[[Go back|put method]] | [[Continue reading|post method]]