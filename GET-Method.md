GET is a method to collect information of a resource. Any time you fire a GET request you will get the same information as response. This method is save to use bacause you never manipulate resources in any way.

Usage:

```javascript

//initialize REST client
var client = new REST();

//fire request
client.GET(url,true,function (responseText, statusCode, statusMessage) {
    //do something...
});
```
GET method uses three parameters:
* url -> This is the url used as identifier for the requested resource.
* boolean -> This is a flag which decides if the request is actually a-/synchronous.
* callback function -> A function which will be executed after a request was successfully executed. There are several parameters which will be injected into this function. A response text which is the body of the requested resource, a http status code and a status message which could be helpful for visualizing successfully executed requests.


[[Go back|debug mode]] | [[Continue reading|put method]]