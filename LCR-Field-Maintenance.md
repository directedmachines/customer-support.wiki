# Overview

Various topics allowing field maintenance and repair of the Land Care Robot. Work In Progress.

## Reduction Chain Tensioning

 > [Tensioning Instructions](https://github.com/directedmachines/customer-support/blob/master/documentation/instructions/Reductions%20Chain%20Tensioning%20Instructions.PDF)

## Electronics Power Cycle

 > [Hinged Panel and IP65 Electronics](https://photos.app.goo.gl/J2x3m6bkB8jfcdbB8)

 > [Electronics Wiring](https://photos.app.goo.gl/vWmaemEhZYNBkgDC9)

* Press E-Stop button on both sides, confirm in Manual Control UI screen, robot is in e-stop state
* If your robot has metal side panels with a black motor disconnect switch turn it to "off". If your robot does not have metal side panels find the large red handle under the tray (battery disconnect switch) and turn it to disconnect the batteries and wait until your Manual Control UI says "battery disconnected".
* Using the robot user interface, shutdown robot runtime
 * In any UI screen, touch/click "Gear" icon, then touch/click "Power" icon, the touch/click "shutdown"
* Remove finger tight bolts through strut channel on opposite side of panel hinges, so panel can open
* Use panel support rod (kick stand) to keep panel in open position, carefully placing bottom end between bolts in strut channel. If your LCR does not have a panel support rod use a long rod with padding on one end (e.g., broom, 2x4) to prop up the panel. 
* Remove polycarb cover and slide to the left so the solar charge controller (rectangular board with green screw terminals and pink fuses is exposed) 
* Remove pink fuse on the 12V output that connects to the Pi
* Follow instructions in this [video](https://photos.app.goo.gl/5ZkTarULPKMTxx6e9)

 > At this point the CPU is powered down. To restart

* Put Pink Blade Fuse back in
* Wait for a minute, until WiFi with LCR SSID is visible and connect phone to it
* Refresh Manual Control UI page

## Solar Charge Controller

Please review the [SCC reset video](https://photos.app.goo.gl/oDWrm2f9Fs4g9S8r9)

## Diagnosing chassis shorts

Please review the [chassis short mitigation](ChassisShortMitigation.pdf) document

## B3 Drive Reduction Tensioning
 > Only applies to B3 revision LCRs

After 50 hours of use, both left and right #50-2 chains, connecting output shaft of reduction, to driven axles, might need re-tensioning.

* Press E-Stop button on both sides, confirm in navigation UI screen, robot is in e-stop state
* Remove 3PT, if attached to axle side hitch receiver
* Loosen 4 hex nuts on the side grooves of chassis
* Tighten, one full turn at a time, each of the eyebolts, feeling with your fingers the 50-2 chain. It should deflect less than 1/8" or 3mm, when properly tensioned.
* re-tighten exterior, side hex nuts
* If 3PT hitch was removed, you can now re-insert