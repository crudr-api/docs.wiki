
Although authentication is decoupled from the core library, the need is supplemented by supporting middleware that are executed during the connect() method. 

If you want to use authentication - and in most cases you would - you supply an authentication function when crudr is initialized. This is triggered when a client want to connect. 

The response is handled by the client.js lib - which expects an OAuth 2 compatible response. 

