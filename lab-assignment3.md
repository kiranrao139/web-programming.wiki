### Team : 5

Kiran Rao Boinapally                  **–**   class ID : **3**

Sai Srinivas Vidiyala                 **–**   class ID : **29**

### Video Link : 

**Link1 :** https://youtu.be/9H2jaO2cwCQ

**Link2 :** Android login output 

https://drive.google.com/open?id=1UiUo-MsZzwvaDcYiu1NKu0bjVQcfLb8G


### Introduction :

We are developing an application to get the friends list of the twitter account using twitter API and the authorization key encoded from the base64encode and visualizing them using D3.js.

### Objective :

In the twitter friendslist application, we written the code in angular.js and express.js and visulaizing the application using D3.js. 

### Task 1:

Initially we are importing all the required libraries like jquery, bootstrap, angular js and css and D3.js.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/1.libraries.PNG)
 
In order to get the authorization key, initially we created an app from this site https://dev.twitter.com/apps/new 

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/2.created%20an%20app.png)
 
In the above website, we created an app and generated the consumer API keys and Access token & access token secret.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/3.api%20key%20and%20secret.PNG)
 

Using the below consumer API keys, we generated authorization key from the base64encode.org website 

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/4.consumer%20api%20key.PNG)

We used the above consumer API keys and pasted them in the text box as shown in the below figure in base64encode.org.
 
![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/5.base64encode.PNG)

Clicking on the encode button, it generates an encoded key.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/6.encoded%20value.PNG)

We used that encoded key  in the apitester.com and generated the authorization key.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/7.apitester.PNG)
 
The following picture shows the generated authorization key.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/8.authorization%20key.PNG)
 
We used the twitter API format to get the twitter friendslist and the above authorization key in the express.js file.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/9.api%20and%20authorization%20code.PNG)
 
Imported the modules required for express.js. We installed the body-parser module and the request module. These are the following commands.

**Npm install body-parser**

**Npm install request**


If the input fields is empty, it throws the following error.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/10.error1.PNG)
 
The following code is written to through an error if the input is empty.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/11.error1%20code.PNG)
 

If there is no existing username in the twitter, it throws the error as shown below.
 
![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/12.error2.PNG)

Following is the code for visualizing the twitter friends list using D3.js

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/13.D3code.PNG)
 

On entering the username of the twitter account in the input field, we get the twitter friendslist and we have done the visulaization using D3.js

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/14.output.PNG)
 


