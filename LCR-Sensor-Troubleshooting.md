# Overview

This page helps with narrowing down sensor faults. It covers advanced topics that require knowledge of basic linux commands.

# Camera Faults

On occasion the camera streams will stop and the Manual UI will report sensor malfunction. There are several causes for camera faults:

* USB Cable to camera and to Raspberry PI is loose or damaged
* Camera connector is corroded or damaged
* Camera electronics are corroded or damaged

 > A USB level fault will cause other USB peripherals, such as motor controllers and GPS, to also malfunction. If GPS is not reporting, the cause is likely a bad camera.

## Camera not enumerated
Using a laptop,
* SSH into the robot using the robot IP address (either IP addressed used when connected through WIFI, or static VPN IP)
* issue the `ls -la /sys/class/video4linux` linux command to enumerate video devices. Expect 10 devices, 5 per camera

> Properly enumerated cameras will be under the usb2 sub path. If they enumerate in reduced function mode (USB2.0 vs USB3.0) they will be under the usb1 subpath - /usb2/2-1/2-1:1.3/video4linux/

```
$ ls -la /sys/class/video4linux/
total 0
drwxr-xr-x  2 root root 0 Jul 25 09:07 .
drwxr-xr-x 65 root root 0 Feb 14  2019 ..
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video0 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb2/2-1/2-1:1.0/video4linux/video0
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video1 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb2/2-1/2-1:1.0/video4linux/video1
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video10 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.2/1-1.2:1.3/video4linux/video10
lrwxrwxrwx  1 root root 0 Jul 25 09:21 video11 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.2/1-1.2:1.3/video4linux/video11
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video2 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb2/2-1/2-1:1.0/video4linux/video2
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video3 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb2/2-1/2-1:1.0/video4linux/video3
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video4 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb2/2-1/2-1:1.3/video4linux/video4
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video5 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb2/2-1/2-1:1.3/video4linux/video5
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video6 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.2/1-1.2:1.0/video4linux/video6
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video7 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.2/1-1.2:1.0/video4linux/video7
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video8 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.2/1-1.2:1.0/video4linux/video8
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video9 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.2/1-1.2:1.0/video4linux/video9

```



## Bad Cable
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

## Damaged camera (corrode electronics)

Another symptom of a faulty camera, manifests as UVC video kernel error messages

```
$ dmesg
[ 2698.590869] uvcvideo: Failed to set UVC probe control : -32 (exp. 48).
[ 2698.591144] uvcvideo: Failed to set UVC probe control : -32 (exp. 48).
[ 2705.820078] uvcvideo: Failed to set UVC probe control : -32 (exp. 48).
[ 2705.820357] uvcvideo: Failed to set UVC probe control : -32 (exp. 48).
[ 2712.788413] uvcvideo: Failed to set UVC probe control : -32 (exp. 48).
[ 2712.788699] uvcvideo: Failed to set UVC probe control : -32 (exp. 48).
[ 2719.616349] uvcvideo: Failed to set UVC probe control : -32 (exp. 48).
[ 2719.616633] uvcvideo: Failed to set UVC probe control : -32 (exp. 48).
```

Camera must be unplugged and replaced. Camera case should be opened and electronics inspected for corrosion


# IMU Faults
Talk about triage when IMU sensor fault shows up, compass not changing (pico missing, etc)
## Warning: Magnetic calibration needed

