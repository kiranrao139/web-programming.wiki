# Mobile ICP4


**Name : Kiran Rao Boinapally**

**ClassId : 3**

**Video link :** https://drive.google.com/open?id=1yx0TYy3DfeCTUW6YdjEVDJeQsLQKKr8G

**Source code link:** https://github.com/kiranrao139/web-programming/tree/master/mobile%20programming/ICP4/source%20code

### Objective : 

In this assignment, we are accessing the different hardware components of the Android system like the camera, location, microphone, storage.

1. we are displaying the users current location

2. capturing a picture

3. recording a voice

4. storing text

Initailly giving all the permissions for the task like the internet, location, record, external storage.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP4/documentation/giving%20required%20permissions.PNG)

The following picture shows the UI of my application with four buttons for accessing the location, for capturing picture, for recording and for storing the text.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP4/documentation/UI.jpg)

When each buttons in the above picture is clicked, the onclick methods as shown in the below figure will be called and from here it will be redirected into different activities.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP4/documentation/methods%20for%20calling%20each%20activity.PNG)

In the following code, initially it checks for the location permissions and then it displays the current location.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP4/documentation/code%20for%20permissions.PNG)

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP4/documentation/code%20for%20getting%20current%20location.PNG)

The following picture shows my current location

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP4/documentation/maps.jpg)

When the camera button is clicked CAMERA_REQ activity will be started and the image will be stored in the form of bitmap and it will be dispalyed.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP4/documentation/code%20for%20capture%20image.PNG)

In the following picture, it is asking to select one of the camera application.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP4/documentation/camera1.jpg)

The output of the camera activity.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP4/documentation/camera2.jpg)

The following methods are written for starting and stopping the record as well as for playing and pausing the records.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP4/documentation/code%20for%20record%20activity.PNG)


Following picture shows the output for record activity.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP4/documentation/record.jpg)

Here two methods are written, one is for saving the data and the other is for loading the data using the try catch statments.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP4/documentation/code%20for%20storage.PNG)

The following picture shows the output for the storage activity. It displays the text at the bottom.

![](https://github.com/kiranrao139/web-programming/blob/master/mobile%20programming/ICP4/documentation/storage.jpg)


### References : 

https://developer.android.com/

https://stackoverflow.com/

https://www.youtube.com/



