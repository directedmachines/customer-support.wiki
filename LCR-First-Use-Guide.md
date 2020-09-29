# Overview

This guide will help you use your LCR (Land Care Robot) for the first time. It complements the documentation you received via email, along with your access credentials.

## Video Tutorial                        
A video tutorial of this guide is available [here](https://photos.app.goo.gl/KrwPgHAM4bJEnDE59).

## Safety
The LCR is a large, powerful, heavy machine that must be given a large open area in which to operate. The environment in which your LCR operates is challenging and unpredictable. The LCR's software and sensors have severe limitations:  

 * **The LCR cannot detect small objects (fewer than 12” long) or objects within 24” of the ground plane.**
 * **The LCR cannot detect any objects that are on its side, including living things such as humans and animals.**
 * **The LCR cannot always react in time if a person or animal suddenly appears in front of it.**
 * **The LCR, its solar panel, and any implement or attachment, swing quickly during turns.**
 
**For all these reasons and unforeseen circumstances (including software flaws not yet known), make sure that your LCR is always at least 10 feet away from humans (especially small children), animals and property.**

Please always keep the following in mind: 

* Stay at least 10 feet clear of the LCR (including any implements and/or attachments) whenever it is in operation - regardless of whether it is being controlled by a human (including yourself) or performing an autonomous task. This should allow you to react in time in case the LCR turns or moves towards you. 

* If the LCR does not react as expected to your input, or exhibits unpredictable behavior, **press the LCR's e-stop button** [link picture of LCR and its parts] as soon as it is safe to do so, stop using the LCR and contact customer support.

## Connectivity

* The LCR broadcasts a **WiFi** signal, allowing you to connect to WiFi-enabled electronic devices (e.g., smartphone). Once connected, the LCR user interface is available through your device's web browser. 
* The LCR has an LTE (cellular) modem, connecting it to the internet when a signal is available. The LCR uploads its latest sensor data (e.g., position, motion, energy use) and synchronizes data with our cloud service so that its software can be automatically updated, as new versions become available. 

### Connect to WiFi
There are two ways to connect to WiFi:

#### 1. Use QR Codes and Your Phone's Camera
You received a credentials document by email. _Print_ this document and _scan_ the QR Code in it to connect your phone to your LCR. Keep the QR Code in a safe location, away from the LCR, so others do not gain access.

 * _Scan_ the WiFi QR image using your phone's photo app (Apple phones) or a QR Scanner app (Android).<br><br>
   ![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialWiFiQR.PNG)

 * Once connected, you can use the LCR user interface in your phone's web browser to control the LCR.

#### 2. Connect Manually
Alternatively, you can _manually_ connect your phone to the LCR's WiFi. _Go to_ your phone's WiFi settings, _select_ the LCR's WiFi SSID and _enter_ the WiFi password.

### User Interface / Web Browser

There are two ways to launch the LCR user interface:
#### 1. **QR Code Scan** <br>
   * _Scan_ this image into your your phone's photo app (Apple phones) or a QR Scanner app (Android): <br>
    ![QR image](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/QR-NavigationUI.png) <br>
   * _Accept_ the prompt to to open a web browser (Safari on Apple devices, Chrome on Android). <br><br>
    ![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialBrowserQR.PNG) <br><br>
   <!-- @Dan this is an iPhone picture that should be replaced b/c we are giving Android devices  -->
#### 2. **Type It In**
  Alternatively, _open_ your phone's web browser and _type_ **edge.directedmachines.com:8000** in the address bar.

### Credentials

Each LCR has unique wireless credentials but, by default, uses a standard set of operator credentials, given to you in your onboarding documentation.

### Login Screen
* _Enter_ your credentials and _tap_/_click_ on the "Submit" button. If the credentials are accepted, your screen will load the LCR's dashboard.<br><br>
![login](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/LoginPageScreenshot.png)

### Dashboard

* The dashboard shows the LCR's current position. It has shortcuts to other LCR functions and allows you to analyze LCR telemetry.<br><br>
  ![](https://directedmachines-website.s3-us-west-2.amazonaws.com/media/TutorialDashboardUI.png)
* The gamepad icon on the bottom right corner is the shortcut to the navigation user interface.

## Suggested Next Guide
* [Calibration Guide](LCR-Calibration-Guide)
* [Navigation Service Guide](LCR-Navigation-Service-Guide)


