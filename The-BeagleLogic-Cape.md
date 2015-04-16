With this cape BeagleLogic can be used to debug logic circuits upto 5V safely, so now you can debug all those Arduino circuits as well :) .

Click for the hi-res version:

<a href="http://theembeddedkitchen.net/wp-content/uploads/2015/01/Assembly.jpg" align="center"><img src="http://theembeddedkitchen.net/wp-content/uploads/2015/01/Assembly-201x300.jpg" alt="The cape" /></a>   <a href="http://theembeddedkitchen.net/wp-content/uploads/2015/01/Assembled-PCB-back.jpg" align="center"><img src="http://theembeddedkitchen.net/wp-content/uploads/2015/01/Assembled-PCB-back-241x300.jpg" alt="Assembled PCB - Back"></a>

The cape essentially consists of a TI 74LVCH16T245 16-bit buffer and associated power-on circuitry that ensures that the buffer does not come in the way of the power-up sequence of the BeagleBone (since the AM335x boot pins are shared with the BeagleLogic inputs). There is also a provision for cape EEPROM support that will be coming up shortly.

There are two rows of pins - the upper one is the actual signal input and just below that is an entire row of GND pins. Each pin has its ID printed beside it for easy usage. 

As a value-add feature the BeagleBone expansion headers P8 and P9 are indexed after every 10 pins.

Read more about the [cape design notes](http://theembeddedkitchen.net/introducing-the-beaglelogic-cape/295) and the [assembly and testing of the first prototype](http://theembeddedkitchen.net/the-beaglelogic-cape-assembly-and-testing/344).

You can browse the cape/ folder for the KiCAD design. Gerbers have not yet been uploaded, if requested I will make them available as well.