```
crudr.connect('api_key', options, function(){ ... });
```

Apart from subscribing to messages you can store them automatically in a variety of key-value stores


### URL schema 
following the default Backbone.sync() method to map CRUD to REST operations:

POST /crudr/create/:domain/:id
GET /crudr/read/:domain/:id
PUT /crudr/update/:domain/:id
DELETE /crudr/delete/:domain/:id

:domain can be identical to a backend defined in the configuration or a substring of a backend following the syntax: 
```
backend = name_domain
```