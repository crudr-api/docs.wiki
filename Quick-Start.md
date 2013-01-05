# Quick Start

To get started ideally you will already have an app that you want to add CRUDr functionality to. CRUDr is designed to get you up and running with minimal effort. If you get stuck at any stage please [shout out for help](http://crudr.com/support). 

<br />
1. Create an account with [crudr.com](http://crudr.com/account/login)

<br />
2. From the Home screen, in the Applications panel click ["Create new application"](http://crudr.com/app/create)

<br />
3. Fill out the information on the page. When you're done, click "Create"

![Create app](http://cdn.crudr.com/assets/img/docs/app_create.png)



You should now be back to the Applications list where you will see your new application.

<br />
4. Click the name of your new application in the list.

You should see your Key and Secret which you will need to setup your app.

Here you can also setup your backends

![App details](http://cdn.crudr.com/assets/img/docs/app_details.png)

<br />
5. Include the CRUDr script tag in your HTML
```	
	<script src="http://crudr.com/client.js"></script>
```

<br />
6. In your app code, call the crudr.connect method passing your key and secret. Following is an example of a JavaScript code snippet:

```
var options = {
	key : "30467c05e5c9f3ebcae811c1a915c21c", 
	secret : "ed931e5c0e4558aa11b7a2cc3f82d41b"
};

crudr.connect( options, function(){
    	
});
```


    