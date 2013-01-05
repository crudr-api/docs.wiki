# Quick Start

To get started ideally you will already have an app that you want to add CRUDr functionality to. CRUDr is designed to get you up and running with minimal effort. If you get stuck at any stage please [shout out for help](http://crudr.com/support). 

<br />
**1. Create an account with [crudr.com](http://crudr.com/account/login)**

You can either create an account with CRUDr or if you prefer, connect using your Github account.

![Create account](http://cdn.crudr.com/assets/img/docs/account_register.png)

<br />
**2. Create a data store.**

Click ["Settings"](http://crudr.com/account), then underneath the Connected Storage heading click ["New Store"](http://crudr.com/store/create)

Choose your database type (MongoDB or SimpleDB) and then fill in your database information on the page. When you're done, click "Create".

![Create store](http://cdn.crudr.com/assets/img/docs/store_create.png)

You should now be taken back to your Account Details page and you should see your new store listed underneath the Connected Storage heading.

<br />
**3. Create a new application**

From the Home screen, in the Applications panel click ["Create new application"](http://crudr.com/app/create)


Fill out the information on the page. When you're done, click "Create"

![Create app](http://cdn.crudr.com/assets/img/docs/app_create.png)



You should now be taken back to the Applications list and you should see your new application listed.

Click the name of your new application in the list.

![Application list](http://cdn.crudr.com/assets/img/docs/app_list.png)

You should see your Key and Secret which you will need to setup your app.

Here you can also setup your backends and edit any other setting if desired.

![App details](http://cdn.crudr.com/assets/img/docs/app_details.png)

<br />
**4. Include the CRUDr script tag in your HTML**
```	
	<script src="http://crudr.com/client.js"></script>
```

<br />
**5. In your app code, call the crudr.connect method passing your key and secret.**

Following is an example of a JavaScript code snippet:

```
var options = {
	key : "abcdefghijklmnop123456", 
	secret : "xyzabcdefghijklmnop123456"
};

crudr.connect( options, function(){
    	
});
```


    