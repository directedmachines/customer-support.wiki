# Overview

This page helps with narrowing down sensor faults. It covers advanced topics that require knowledge of basic linux commands.

# Camera Faults

On occasion the camera streams will stop and the Manual UI will report sensor malfunction. There are several causes for camera faults:

* USB Cable to camera and to Raspberry PI is loose or damaged
* Camera connector is corroded or damaged
* Camera internal electronics are corroded or damaged

 > A USB level fault will cause other USB peripherals, such as motor controllers and GPS, to also malfunction. If GPS is not reporting, the cause is likely a bad camera.

## Camera not enumerated
Using a laptop,
* SSH into the robot using the robot IP address (either IP addressed used when connected through WIFI (usually 192.168.50.10), or static VPN IP)
* issue the `ls -la /sys/class/video4linux` linux command to enumerate video devices. Expect 10 devices, 5 per camera. Note: you may see additional devices if side USB cameras are installed. 

### Missing Camera Device List

We use two cameras, each produces 6 video devices, for a total of 12.
In the device listing below, note that only one camera, in the USB device tree usb2/2-1/2-1, is present.

```
$ ls -la /sys/class/video4linux/
total 0
drwxr-xr-x  2 root root 0 Jul 25 09:07 .
drwxr-xr-x 65 root root 0 Feb 14  2019 ..
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video0 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb2/2-1/2-1:1.0/video4linux/video0
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video1 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb2/2-1/2-1:1.0/video4linux/video1
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video2 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb2/2-1/2-1:1.0/video4linux/video2
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video3 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb2/2-1/2-1:1.0/video4linux/video3
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video4 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb2/2-1/2-1:1.3/video4linux/video4
lrwxrwxrwx  1 root root 0 Jul 25 09:07 video5 -> ../../devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb2/2-1/2-1:1.3/video4linux/video5

```

### Camera Enumerated as USB2.0 mode (vs 3.0)

The device listing below has all video devices, for both axle and caster camera, but, one camera is enumerated as USB2.0.
Properly enumerated cameras will be under the usb2 sub path. If they enumerate in reduced function mode (USB2.0 vs USB3.0) they will be under the usb1 subpath - /usb2/2-1/2-1:1.3/video4linux/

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
* SSH into the robot using the robot IP address (either IP addressed used when connected through WIFI (usually 192.168.50.10), or static VPN IP)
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

## Damaged camera (corroded electronics)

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

## Camera FW Issues

Sometimes the cameras stop responding to USB commands, but they are otherwise un damaged. This manifests as missing video stream and the following kernel messages

```
$ dmesg
[432426.612732] usb 2-1: Device not responding to setup address.
[432426.832470] usb 2-1: device not accepting address 19, error -71
[432426.840712] usb usb2-port1: unable to enumerate USB device"
```

## Frozen Images
In some cases we have seen the cameras enumerating on startup loading the color/depth for the axle/caster sides then not reporting anything afterwards. In this case please make sure the cables, USB Hubs, and ports are up to the most current versions and topology. Test the camera using the realsense-viewer to makes sure the firmware is up to date and that the cameras work. If the cause cannot be determined you may need to replace the camera. 

# Camera Recovery

The FW faults, badly seated cables, or sometimes kernel driver issues can be resolved in one of two ways:

 1. reboot
 2. unplug/plug camera

## Cable unplug/plug
Sometimes cable is not fully inserted into camera or Raspberry PI. Disconnect cable from both ends, plug back in, then using same linux kernel log command, you might see camera enumeration logs

```
$ dmesg
[19718.233791] usb 2-2: new SuperSpeed Gen 1 USB device number 9 using xhci_hcd
[19718.264707] usb 2-2: New USB device found, idVendor=8086, idProduct=0b5c, bcdDevice=50.d0
[19718.264731] usb 2-2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[19718.264750] usb 2-2: Product: Intel(R) RealSense(TM) Depth Camera 455 
[19718.264767] usb 2-2: Manufacturer: Intel(R) RealSense(TM) Depth Camera 455 
[19718.264785] usb 2-2: SerialNumber: 210523063619
[19718.269271] uvcvideo: Unknown video format 00000050-0000-0010-8000-00aa00389b71
[19718.269462] uvcvideo: Found UVC 1.50 device Intel(R) RealSense(TM) Depth Camera 455  (8086:0b5c)
[19718.277120] input: Intel(R) RealSense(TM) Depth Ca as /devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb2/2-2/2-2:1.0/input/input5
[19718.278637] uvcvideo: Unknown video format 36315752-1a66-a242-9065-d01814a8ef8a
[19718.278674] uvcvideo: Found UVC 1.50 device Intel(R) RealSense(TM) Depth Camera 455  (8086:0b5c)
[19718.290921] hid-generic 0003:8086:0B5C.0006: hiddev96,hidraw0: USB HID v1.10 Device [Intel(R) RealSense(TM) Depth Camera 455  Intel(R) RealSense(TM) Depth Camera 455 ] on usb-0000:01:00.0-2/input5

```

## Reboot

A OS reboot can sometimes resolve kernel driver issues and camera FW.
Execute the command bloe, then wait 2 minutes before attempting connection of VPN / SSH for OS to boot.
```
$ sudo reboot now
```

# IMU Faults
Talk about triage when IMU sensor fault shows up, compass not changing (pico missing, etc)


