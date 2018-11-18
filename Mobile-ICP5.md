# Mobile ICP5


**Name : Kiran Rao Boinapally**

**ClassId : 3**

**Video link :** https://drive.google.com/open?id=16_LjxxqcFhNm4JIU-tcgpLsATg4H9se3

**Source code link:** https://github.com/kiranrao139/web-programming/tree/master/mobile%20programming/ICP5

### Objective : 

In this assignment we are updating the employee/employer details and deleting ther deatils from the SQLite database and we are adding logout feature in firebase application.

### Task : 1 SQlite

In this task we are updating and deleting the deatils of the employees from the sqlite database. The following screenshot shows the code for updating the employee name and phone number. Here we give unique ID to each user data in the SQLite database. So when we press on update button it goes to the particular unique user ID in the sqlite database and updates the data.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/update%20code.PNG)

Following screenshot shows the UI of the application.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/sqlite%20UI.jpg)

We have added the details of three employees in the sqlite database.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/sqlite%20employers%20added%20data.jpg)

Here i am updating the details of the employee "kiran" to "srinivas" 

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/sqlite%20update.jpg) 

The following screenshot shows the list of updated employees data (i.e., from kiran to srinivas)

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/sqlite%20employers%20edited%20data.jpg)

Similarly for deleting the data from the database, when the user clicks on delete button, it checks for the ID of that employee in the database and deletes it. Following screenshot is the code for deleting the data.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/delete%20code.PNG)

Finally, i am deleting the employee srinivas from the database. Here you can see the details of only two employees.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/Sqlite%20deleted.jpg)

### Task : 2 Firebase

In this task i am doing SignUp/SignIn using the firebase by storing the login/register credentials in it. Here i have added a logout feature to it. On clicking on Logout button it gets back to login screen.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/firebase%20signup.jpg)

Here i am registering a new user and the credentials will be stored in firebase.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/firebase%20signup%20screen.jpg)

On clicking on the button create account, these credentials will be stored in firebase and it shows as the following screenshot "inside firebase signup".

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/firebase%20signup%20screen%201.jpg)

On successful registration , it shows as createUserWIthEmail : onComplete : "true" as shown in the following screenshot.
Suppose if the emailID is already registered, it shows as "false" and "email is already registered."

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/firebase%20signup%20true.jpg)

On signing in with the registered credentials, the following UI will be dispalyed. Here we can add the employee data

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/firebase%20UI.jpg)

In the following screenshot you can see the data of the employee "kiran rao".

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/fire%20base%20employer%20data.jpg)

I have added the logout feature to this application. It checks whether there is any current user, if it is not equal to null then it signouts that application user. Following screenshot is the code for the logout feature.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP5/documentation/logout%20code.PNG)

### References: 

https://developer.android.com/training/data-storage/sqlite.html

https://db-engines.com/en/system/Firebase+Realtime+Database%3BSQLite

http://stackoverflow.com
