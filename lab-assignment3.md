### Team : 5

Kiran Rao Boinapally                  **–**   class ID : **3**

Sai Srinivas Vidiyala                 **–**   class ID : **29**

### Video Link : 

**Link1 :** https://youtu.be/9H2jaO2cwCQ

**Link2 :** Android login output 

https://drive.google.com/open?id=1UiUo-MsZzwvaDcYiu1NKu0bjVQcfLb8G


### Introduction :

1). We are developing an application to get the friends list of the twitter account using twitter API and the authorization key encoded from the base64encode and visualizing them using D3.js.

2). We developed an android app Containing features like login, signup, and social login.


### Objective :

1). In the twitter friendslist application, we written the code in angular.js and express.js and visulaizing the application using D3.js. 

2). In this, we developed android app having signup having user details, Login using registered details , It is having Facebook login.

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
 


### Task : 2

Created app

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/15.FbAppcreation.PNG)
 
Added hash key , Package name to app

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/16.Hashkey.PNG)
 
Enabled to public

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/17.Enable.PNG)


We created our main activity ,we initialised variables.

If user press Signup then onclick will be called and then it navigates to registerActivity

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/18.MainActivity.PNG)
 
If we click Fb button then below code will be called

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/19.Fb%20Logic.PNG)
 
If user press login then validate method will be called

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/20.Validate.PNG)
 
If user presses the register button in signup page, then register method will be called

And data is stored using shared preferences

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/21.Register.PNG)
 
When registration is successful then page is navigated to  SucessActivity class

If user presses login button ,then it will be navigated to mainActivity

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/22.Sucess.PNG)
 
If the user successfully logined , then Welcome Activity will be called

Displaying user details

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/23.LoginedSucessfully.PNG)

Manifest file , We added fb code also

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/24.Manifest.PNG)
 
Explaining with UI

When user doesn’t enters username and clicks login

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/25.Invalid%20User.png)
 
When no password

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/26.invalidpass.png)
 
User clicks Sinup

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/27.Signup.png)
 
After that Clicks Register

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/28.SucessRegister.png)
 
Then Click Login ,Goes to login page

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/29.LoginScreen.png)
 
Click on fb button

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/30.FbLogin.png)
 

After Logging with user details ,if they are valid

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab3/Documentation/32.userdetails.png)
 

### References :

www.stack.overflow.com

www.youtube.com

https://developer.twitter.com/content/developer-twitter/en.html

https://developers.facebook.com/


