# Overview

This guide will help use your LCR (Land Care Robot) for the first time. It complements the documentation you received via email, along with your access credentials.

## Video Tutorial                        
A video tutorial of this guide is available [here](https://photos.app.goo.gl/KrwPgHAM4bJEnDE59)

## Safety
The LCR is a large, heavy vehicle that should be given a wide berth when in operation. The environment the LCR operates in is challenging and unpredictable. The LCR's software and the sensors have severe limitations:  

 * **The LCR cannot detect small objects (fewer than 12” in length) or objects within 24” of the ground plane**

 * **The LCR  cannot detect objects, including living things such as humans and animals that are on its side, or react always in time if a person or animal suddenly appears next or in front of it**

 * **The LCR, its solar panel, and any attachment, swing quickly during turns. The LCR has limited ability to detect obstacles to its side**
 
For all those reasons, plus unforeseen circumstances (including software flaws not yet known), operate the LCR a safe distance (at least 10 feet) from property, animals and humans, especially small children. 

Please always keep in mind the following: 

* Stay at least 10 feet clear of the LCR (including any implements and/or attachments) whenever it is in operation - regardless of whether it is being controlled by a human (including yourself) or performing an autonomous task. This should allow you to react in time in case the LCR turns or moves towards you. 

* If the LCR is not reacting to your input, or exhibits unpredictable behavior, **press the e-stop button** on the LCR when it is safe to do so, and contact customer support.

## Connectivity

* The LCR broadcasts a **WiFi** signal, allowing you to connect to it using certain electronic devices. Once connected, the LCR user interface is available through your device's web browser. 
* The LCR has an LTE (cellular) modem, connecting it to the internet when a signal is available. It uploads its latest sensor data (e.g., position, motion, energy use) and synchronizes data with the cloud service so its software can be updated on the fly as new versions become available. 

### Connect to WiFi using QR Codes and Your Phone's Camera

You received an email with a credentials document. You can print the document and scan the QR Code in it to your phone to your LCR over WiFi. Please keep the image in a safe location, away from the LCR, so others do not gain access.

 1. _Scan_ the WiFi QR image using your phone photo application (Apple phones) or a QR Scanner application (Android).<br><br>
   ![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialWiFiQR.PNG)

 1. Once a WiFi connection is established, you can use the LCR user interface in your phone's web browser to control the LCR.

 1. Alternatively, you can _manually_ select the LCR's WiFi SSID on your phone and input the WiFi password.

### User Interface / Web Browser

There are two ways to start the web browser and the LCR application:
 1. _Scan_ this image: <br><br>
   ![QR image](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/QR-NavigationUI.png)
 1. You will be prompted to open a web browser (Safari on Apple devices, Chrome on Android). _Accept_ the prompt. <br><br>
   ![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialBrowserQR.PNG)
 1. Alternatively, _open_ your web browser and _type_ the following in the address bar: **edge.directedmachines.com:8000**

### Credentials

Each LCR has unique wireless credentials but, by default, uses a standard set of operator credentials, given to you in your onboarding documentation.

### Login Screen
![login](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/LoginPageScreenshot.png)
_Enter_ your credentials and _tap_ / _click_ on the "Submit" button. If the credentials are accepted, your screen will load the LCR's dashboard.

### Dashboard

  The dashboard web page shows the LCR's current position, has shortcuts to other LCR functions and allows you to analyze LCR telemetry.

* ![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialDashboardUI.png)
* The game pad icon on the bottom right corner is the shortcut to the navigation user interface.

## Suggested Next Guide
You can continue on to the [Navigation Service Guide](LCR-Navigation-Service-Guide)


