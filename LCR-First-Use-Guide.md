# Overview

This guide will help use your Land Care Robot for the first time. It complements the documentation you received on email, along with your access credentials.

## Video Tutorial                        
Video tutorial of this guide is available [here](https://photos.app.goo.gl/KrwPgHAM4bJEnDE59)

## Safety
The Land Care Robot is a large, heavy vehicle that should be given a wide berth when in operation. The environment the robot operates in is challenging and unpredictable. Both the software and the sensors have severe limitations:  

 * **The robot cannot detect small objects (less then 12”) or objects within 24” of the ground plane**

 * **The robot cannot detect objects, including living things such as humans and animals that are on its side, or react always in time if a person or animal suddenly appears next or in front of it**

 * **During turns, the robot can swing its solar panel, and any attachment, quickly and has limited ability to detect obstacles to its side**
 
For all those reasons, plus unforeseen circumstances (including software flaws not yet known), please operate the robot a safe distance (at least 10 feet) from property, animals and humans, especially small children. 

Please always keep in mind the following: 

* Stay clear of the robot when it is being controlled by a human (including yourself) or when it is performing an autonomous task. A minimum of ten feet separation allows you to react in time in case the robot turns or moves towards you 

* Stay clear of any implement or attachment since a robot turn can move the implement rapidly. 

If the robot is not reacting to your input, or exhibits unpredictable behavior, **press the e-stop button** when it is safe to do so, and contact customer support

## Connectivity

The robot broadcasts a **WiFi** signal, allowing the user to connect to it using any electronic device. Once connected the robot interactive user interface is available through your web browser. The robot has an LTE (cellular) modem, connecting to the internet when a signal is available, uploading its latest sensor data (position, motion, energy use) and synchronizing data with the cloud service so it can update its software, on demand. 

### WiFi join using QR Codes and your phone's camera

You received an email with a credentials document. You can print the document and scan the image to connect to your robot. Please keep the image at a safe location, away from the robot so others do not gain access.

 1. Scan the Wi Fi QR image using your phone photo application (Apple phones) or a QR Scanner application (Android).
   1. ![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialWiFiQR.PNG)

 1. Once Wi Fi connection is established, you can use your web browser to control the robot 

 1. Alternatively, you can manually select the robot Wi Fi SSID and input the Wi Fi password 

### User Interface / Web Browser

You have two ways to start the web browser and the robot application:
 1. scan this image ![QR image](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/QR-NavigationUI.png)
   1. ![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialBrowserQR.PNG)
 1. You will be prompted to open a web browser (Safari on Apple devices, Chrome on Android). Accept the prompt. 
 1. Alternatively, start your web browser and type the following in the address bar: **edge.directedmachines.com:8000**

### Credentials

Each robot has unique wireless credentials but by default, uses a standard set of operator credentials, given to you in your onboarding documentation.

### Login Screen
![login](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/LoginPageScreenshot.png)
Enter your credentials, the touch / click on the "submit" button. If the credentials are accepted, your screen will load the robot dashboard.

### Dashboard

  The dashboard web page renders the robots current position, has shortcuts to other robot functions and allows you to analyze robot telemetry.

* ![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialDashboardUI.png)
* The game pad icon, on the bottom right corner is the shortcut to the navigation user interface.

## Suggested Next Guide
You can continue on to the [Navigation Service Guide](LCR-Navigation-Service-Guide)


