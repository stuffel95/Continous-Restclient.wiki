Using the PUT method you usually manipulate an existing resource. You should think of an update of some information of the resource you firing the request at.

If a resource doesn't exist already, put will create it. So put is also another method to create resources. But never the less it shouldn't be used to create. Use it to update resources.

Usage of PUT:
```javascript
//initialize REST client
var client = new REST();

//fire request
client.PUT(url,true,body,function (responseText, statusCode, statusMessage) { 
    //do something ...
});
```


[[Go back|get method]] | [[Continue reading|delete method]]