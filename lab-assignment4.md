### Team : 5

Kiran Rao Boinapally – class ID : 3

Sai Srinivas Vidiyala – class ID : 29

### Video Link : https://drive.google.com/open?id=1MI0yeYbGRw1ydOtCMv1_wkmA2Yzt6Fd7


### Introduction :

In this application, we are using the hardware feature camera to capture the pictures and upload in the firebase storage. In this we are fetching the Instagram profile pic of the specified user name.

### Method of flow:

Initially when the user clicks on the buttons, using the intent activity it switches to different activities

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/main%20activity%20code.PNG )

This is the UI of our application where we are uploading the images and fetching the image from the firebase storage and fetching the profile pic of the user from the Instagram.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/UI.jpg) 

Initially  a project is created in firebase developer.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/FBProjectCreation.PNG)
 

We are changing the few permissions like read and write to ‘true’ from false in the rules.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/FBStorageRulesChange.PNG)
 
![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/FBDatabaseRulesChange.PNG)
 
There are two buttons in fire base activity 
One is to choose the picture from the gallery and the other button is to capture the picture using the camera application.
 
![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/firebase%20upload%20UI.jpg)

In order to choose the picture from the gallery, using the ACTION_GET_CONTENT we are selecting pictures and uploading in database.
 
![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/select%20image%20from%20gallery'.PNG)

In order to upload the picture in firebase , using the byteData of the picture we upload it in the firebase

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/uploading%20image%20to%20firebase.PNG) 

We can select the image from our local storage and upload it in to the firebase.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/Selection%20image%20pic.jpg)

We can also capture the picture using the camera application. Here it is asking for permissions to choose one of the camera application.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/photo%20permission%20pic.jpg)
 

Following screenshots shows the photo uploading process and the image upload successful notification.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/photo%20uploading.jpg)

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/upload%20succesful.jpg)
 
Data storage process in the firebase is done in the following manner.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/ImagesSavedFB.PNG)

For each of the file stored in the database, it generates a url in the following manner.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/URLForImagesDatabase.PNG)

By converting the image to bitmap, we are displaying the images from the firebase.
 
![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/for%20displaying%20the%20image.PNG)


We are giving different layout width and height to display all the images from the firebase in the grid format.
 
![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/fectching%20images.PNG)

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/grid%20layout.jpg)

 
We are fetching the profile pic of the Instagram user using the following API mentioned in the picture.
 
![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/fetching%20instagram%20pic'.PNG)

Following picture shows the UI of Instagram activity.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/InstagramUI.jpg)

If the user name entered is incorrect, it shows as the following.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/no%20user%20exists.jpg)

Output of the Instagram activity. It gives the follower count, profile pics and the follower count of the user.

![](https://github.com/kiranrao139/web-programming/blob/master/lab%20assignments/lab4/documentation/InstagramOutput.jpg) 

### References :

https://db-engines.com/en/system/Firebase+Realtime+Database%3BSQLite

https://stackoverflow.com

https://www.instagram.com/developer/
