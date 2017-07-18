To use the Continous Rest Client you just have to include it in your project.

After that create an instance of the REST object:

```javascript
var client = new REST();
```

Now you can start firing request by using the different request methods given in REST your newly created REST object:

```javascript
client.GET(url,true,function (responseText, statusCode, statusMessage) { 
    //do something...
});
```

There are several different methods you can use. If you need more information about them visit the following wikipages:

* [[Get|GET Method]]
* [[PUT|PUT Method]]
* [[POST|POST Method]]
* [[DELETE|DELETE Method]]
* [[HEAD|HEAD Method]]
* [[TRACE|TRACE Method]]
* [[OPTIONS|OPTIONS Method]]

[[Go back|What is REST?]] | [[Continue reading|Debug mode]]