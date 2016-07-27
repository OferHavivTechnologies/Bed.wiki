### Stage 1 - Hack the remote control ![done](https://github.com/oferhaviv/Bed/raw/master/img/done%20green.png)
* Learn electronics
* Learn the bed and build this master plan

### Stage 2 - Build Ardunio solution with remote control ![done](https://github.com/oferhaviv/Bed/raw/master/img/done%20green.png)
##### Stage 2.1 - Connect Arduino with relays and create a sort-of remote control ![done](https://github.com/oferhaviv/Bed/raw/master/img/done%20green.png)
* [use relay pack with Arduino](https://github.com/oferhaviv/Bed/raw/master/img/8realysBoard.jpg)
* breadboard as remote control

##### Stage 2.2 - IR remote control using TV _cabels_ remote control ![done](https://github.com/oferhaviv/Bed/raw/master/img/done%20green.png)
* use IR receiver using [IRLib.h](https://github.com/z3t0/Arduino-IRremote)
* learn the remote control and arduino to work together and define buttons

### Stage 3 - Transistors, 2 beds support and boxing<img src="https://github.com/oferhaviv/Bed/raw/master/img/finger-left.png" width="36">
##### Stage 3.1 - Replace relays technology with transistors keeping the IR ![done](https://github.com/oferhaviv/Bed/raw/master/img/done%20green.png)
* build NPN solution with breadboard see [Transistor learning Sample in 123D Circuit](https://123d.circuits.io/circuits/1652744-transistor-learning)
* update the code

##### Stage 3.1.1 **New Parts arrived!!** <img src="https://github.com/oferhaviv/Bed/raw/master/img/Work-in-Progress.jpg" width="36">
* replace DIN5 connections to DSUB (only F arrived waiting for M)
* new Dev board replace the breadboard with home made shield
* IR connection using 3.5 Jack

##### Stage 3.2 - enable 2 beds support using relays model 
* build board with DIN5 connector and switch based on relays

##### Stage 3.3 - box the project, build connectors to beds and to the IR receiver
* order parts and start soldering...

### Stage 4 - replace Arduino Uno with WeMos D1/ESP/... other WiFi technology
* learn how to work with WeMos 
* check solutions such as Blynk

### Stage 5 - attach accelerometer and switch (magnetic/reed/micro) 
* use angels to store positions of the bed per user (such as reading mode, TV mode...)