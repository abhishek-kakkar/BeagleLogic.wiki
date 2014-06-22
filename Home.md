Welcome to the BeagleLogic wiki!

BeagleLogic is a Google Summer of Code 2014 Project with BeagleBoard.org that aims to realize a logic analyzer as a learning tool using the Programmable Real-Time Units (PRUs) on the BeagleBone Black.

The core of the logic analyzer is a kernel driver that interfaces to the PRU Firmware via the remoteproc interface and performs memory management wherein the PRU directly writes logic samples to the DDR RAM.

The Specifications:
* **Sample Rate**: 100 kHz to 100 MHz [(100/n) MHz n=integer]
* **Sample Size**: 8-bit or 16-bit [a maximum of 12 pins though: P8_39 to P8_46, P8_27 to P28_30]
* **Sample Depth**: Depends on the free RAM in the system. Starting from a minimum of 8 MB upto 320 MB of the system RAM can be reserved for BeagleLogic operation.
* **Sampling Mode**: One-Shot or Continuous Sampling. 
However continuous sampling at high sample rates [more than 50 MHz 8-bit] are likely result in buffer drops, recommended running at 20 MHz or less.

Choose a page on the right to know more about the project.