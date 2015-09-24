# ![logo](https://github.com/abhishek-kakkar/BeagleLogic/blob/master/logo.png)  

###### _Bootstrapped in 2014 as a Google Summer of Code Project under BeagleBoard.org._

[BeagleLogic "no-setup-required" setup - get the SD Card image now!](https://github.com/abhishek-kakkar/BeagleLogic/wiki/BeagleLogic-%22no-setup-required%22-setup:-Introducing-System-Image!)

Want to know the internals of BeagleLogic? Here's a series of blog articles that describe the internals of BeagleLogic:
  *  [The PRU Side of things](http://theembeddedkitchen.net/beaglelogic-building-a-logic-analyzer-with-the-prus-part-1/449)
  * [Coming Soon] Kernel Driver

The BeagleLogic cape. [Click here for more details](https://github.com/abhishek-kakkar/BeagleLogic/wiki/The-BeagleLogic-Cape). 

*Please consider filling up this [short survey](https://docs.google.com/forms/d/1sFe8bEad2megb7w9yX7mE5_6Nb_NT14OCCaPjtOj6Vk/viewform) if you are interested to be a part of the batch of assembled capes when it becomes available.*

[Click Here](https://github.com/abhishek-kakkar/BeagleLogic/wiki/BeagleLogic-Primer-:-Getting-Started) to get started with BeagleLogic.

[Click Here](https://github.com/abhishek-kakkar/BeagleLogic/wiki/Build-BeagleLogic) for instructions on how to build BeagleLogic kernel modules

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