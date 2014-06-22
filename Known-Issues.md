This page contains a list of known issues    
Please contact me to add an issue which you might have found, with clear steps on how to reproduce it.
### Core
* Non-blocking I/O not implemented on /dev/beaglelogic
* Sample buffer may be corrupted at high samplerates and low buffer sizes [especially 100 MHz, 16-bit].  
  Workaround: *Please try to allocate a larger buffer and use one-shot sample rate at this speed*

### libbeaglelogic
*TBD*

### sigrok bindings
*TBD*

### Web Frontend
*TBD*