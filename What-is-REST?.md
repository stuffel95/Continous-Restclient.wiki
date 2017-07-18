REST stands for -> representational state transfer. 
It allows you to create a representation of any resource and share them via a restful service which provides an interface for clients to interact with.

For really deep an detailed information visit [wikipedia](https://en.wikipedia.org/wiki/Representational_state_transfer).

The benefit of using this technology is having stateless interaction and easy accessability.

Example:

Link to resource -> http://host:port/users

The link provides information about the users on the example system.
Now you have the ability to fire a so called "GET request" using this URI (uniform resource identifier) and access the information. Most restful services are using standard formats like Json, xml. They also should follow the standard defined in RFC's ([request for comments](https://www.ietf.org/rfc.html)).

The response of that kind of a request might look like this:

```javascript
{
   results: [
      [
         {
            first: "Veda",
            last: "Sanford",
            email: "skybluegiraffe55@gmail.com",
            address: "7680 Sydni Crossroad",
            created: "May 4, 2016",
            balance: "$6,766.87"
         },
         {
            first: "Zola",
            last: "Towne",
            email: "Zola.Towne@orland.biz",
            address: "365 Andres Port",
            created: "July 1, 2012",
            balance: "$253.86"
         },
      ]
   ]
}
```
source [randomapi.com](https://randomapi.com/api/6de6abfedb24f889e0b5f675edc50deb)

Because this is written in json it will be easiliy parsed in any language.
I think there is no need to explain more than this. The provided links in this page will explain you a lot more than I could ever do here.

So find out more about REST and have fun using it!

[[Go back|introduction]] | [[Continue reading|getting started]]