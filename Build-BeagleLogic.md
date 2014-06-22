## Compiled Device tree overlay and PRU Firmware binary
Download beaglelogic-firmware.tar.gz from http://goo.gl/770FTZ and extract into /lib/firmware on the BeagleBone Black

## Build Instructions
(assuming the BeagleLogic repo has been cloned to ~/BeagleLogic)

### PRU Firmware
You need to set the following environment variables beforehand:
 * PATH=`  \<path-to-clpru\>/bin  `
 * PRU_C_DIR=`  \<path-to-clpru\>/include;\<path-to-clpru\>/lib  `
```
abhishek@abhishek:~$ cd BeagleLogic/beaglelogic-firmware/
abhishek@abhishek:~/BeagleLogic/beaglelogic-firmware$ make
```
This should generate beaglelogic-pru0 and beaglelogic-pru1 which should be copied to /lib/firmware




