# Overview

This page helps with narrowing down sensor faults. It covers advanced topics that require knowledge of basic linux commands.

# Camera Faults

On occasion the camera streams will stop and the Manual UI will report sensor malfunction. There are several causes for camera faults:

* USB Cable to camera and to Raspberry PI is loose or damaged
* Camera connector is corroded or damaged
* Camera electronics are corroded or damaged

 > A USB level fault will cause other USB peripherals, such as motor controllers and GPS, to also malfunction. If GPS is not reporting, the cause is likely a bad camera.

## Diagnosis
Using a laptop,
* SSH into the robot using the robot IP address (either IP addressed used when connected through WIFI, or static VPN IP)
* issue the `dmesg` linux command
* look for red USB related error messages

Example of camera USB level errors due to either bad cable or damaged camera connector

```
$ dmesg

...
[351788.919646] usb usb2-port1: attempt power cycle
[351793.609349] usb usb2-port1: Cannot enable. Maybe the USB cable is bad?
[351797.959404] usb usb2-port1: Cannot enable. Maybe the USB cable is bad?
[351797.959770] usb usb2-port1: unable to enumerate USB device
[351802.279471] usb usb2-port1: Cannot enable. Maybe the USB cable is bad?
[351806.819497] usb usb2-port1: Cannot enable. Maybe the USB cable is bad?
[351811.179569] usb usb2-port1: Cannot enable. Maybe the USB cable is bad?
[351811.179935] usb usb2-port1: attempt power cycle
[351815.859646] usb usb2-port1: Cannot enable. Maybe the USB cable is bad?
[351820.199712] usb usb2-port1: Cannot enable. Maybe the USB cable is bad?
[351820.200079] usb usb2-port1: unable to enumerate USB device
[351824.519759] usb usb2-port1: Cannot enable. Maybe the USB cable is bad?
[351829.059798] usb usb2-port1: Cannot enable. Maybe the USB cable is bad?
[351833.399844] usb usb2-port1: Cannot enable. Maybe the USB cable is bad?
...

```



