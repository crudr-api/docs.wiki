Although authentication is decoupled from the core library, the need is supplemented by supporting middleware that are executed during the connect() method. 

If you want to use authentication - and in most cases you would - you supply an authentication function when crudr is initialized. This is triggered when a client want to connect. 

The response is handled by the client.js lib - which expects a response object like: 
```
{ 
  access_token: "dvjytresdfghjytrsddfgy564rhjuy654refgh", 
  expires_in : "2013-08-10"
}
```
the cookie created will be set to expire at the "expires_in" date. 

