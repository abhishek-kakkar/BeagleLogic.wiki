![logo](https://github.com/abhishek-kakkar/BeagleLogic/blob/master/logo.png)  

_Bootstrapped in 2014 as a Google Summer of Code Project under BeagleBoard.org._

***

**NEWS:**
Introducing analog sampling in BeagleLogic through PRUDAQ. Read [here](https://github.com/abhishek-kakkar/BeagleLogic/wiki/PRUDAQ).

BeagleLogic now has a forum at https://groups.google.com/forum/#!forum/beaglelogic . Please use this discussions related to the BeagleLogic project. If you find a bug in the code, please open a GitHub issue.

[BeagleLogic "no-setup-required" setup - get the SD Card image now!](https://github.com/abhishek-kakkar/BeagleLogic/wiki/BeagleLogic-%22no-setup-required%22-setup:-Introducing-System-Image!)

The BeagleLogic cape. [Click here for more details](https://github.com/abhishek-kakkar/BeagleLogic/wiki/The-BeagleLogic-Cape). 

Want to know the internals of BeagleLogic?
  *  [The PRU Side of things](http://theembeddedkitchen.net/beaglelogic-building-a-logic-analyzer-with-the-prus-part-1/449)

*Please consider filling up this [short survey](https://docs.google.com/forms/d/1sFe8bEad2megb7w9yX7mE5_6Nb_NT14OCCaPjtOj6Vk/viewform) if you are interested to be a part of the batch of assembled capes when it becomes available.*

***
BeagleLogic turns your BeagleBone [Black] into a 14-channel, 100Msps Logic Analyzer. Once loaded, it presents itself as a character device node **/dev/beaglelogic**.

The core of the logic analyzer is the 'beaglelogic' kernel module that reserves memory for and drives the two Programmable Real-Time Units (PRU) via the remoteproc interface wherein the PRU directly writes logic samples to the System Memory (DDR RAM) at the configured sample rate one-shot or continuously without intervention from the ARM core.

BeagleLogic can be used stand-alone for doing binary captures without any special client software.
```
dd if=/dev/beaglelogic of=mydump bs=1M count=1
```
is sufficient to grab a binary dump, once sample rate has been configured via [sysfs](http://github.com/abhishek-kakkar/BeagleLogic/wiki/sysfs-attributes-Reference).

When used in conjunction with the [sigrok](http://www.sigrok.org/) library, BeagleLogic supports software triggers and decoding over 30 different digital protocols. Since the BeagleLogic bindings for libsigrok have been merged upstream, the latest built-from-source sigrok libraries and tools support capturing from BeagleLogic.

BeagleLogic also offers a web interface [(demo)](http://beaglelogic.github.io/webapp) which, once installed on the BeagleBone, can be accessed from port 4000 and can be used for low-volume captures (upto 3K samples). It makes BeagleLogic a useful tool for beginners as a learning tool to learn about digital protocols.

Core Specifications:
* **Sample Rate**: 10 Hz to 100 MHz [(100/N) MHz; integer N]
* **Sample Size**: 8-bit or 16-bit [a maximum of 14 inputs: P8_39 to P8_46, P8_27 to P8_30, P8_20 and P8_21 (after disabling the eMMC)]
* **Sample Depth**: Depends on the free RAM in the system. Starting from a minimum of 8 MB upto 320 MB of the system RAM can be reserved for BeagleLogic operation.
* **Sampling Mode**: One-Shot or Continuous Sampling, software-triggered [in conjunction with sigrok]  
*Please Note: Continuous Sampling is subject to constraints on the link between the RAM and secondary storage/PC and CPU processing time before buffers begin to be dropped.*

*** Please set up a place where we can discuss, ask questions, and generally bug you.  :)  For example, my questions are: 1) is the cape a must in order to use this great software?  2) I would love a method of using a host Linux (or if absolutely necessary) a Winbloze laptop, in order to use PulseView for continuous sampling of the UART (serial) and the I2C bus, but I need to have it run many minutes, exceeding the BBB's memory. In other words, let the desktop do the heavy lifting and just let the BBB capture the data and send it (unprocessed?) via ethernet (pref) or USB.  I'm told libsigrok can accommodate that but I can't do that with a Bus Pirate.  A forum or chat room would work, pref.a forum so we can look back over history.  Thanks!