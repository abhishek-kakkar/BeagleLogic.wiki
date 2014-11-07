Clone the 4 principal repositories of sigrok into the directory in which BeagleLogic has been cloned:
* libserialport
* libsigrok
* libsigrokdecode
* sigrok-cli

Get [this package](http://goo.gl/770FTZ/sigrok-arm-libraries.tar.gz) of libraries pulled in from the Debian rootfs that are required for compilation to succeed and extract it into BeagleLogic/usr [not /usr on the PC]

You need arm-linux-gnueabihf to build.

From a shell, run:
```
abhishek@abhishek:~/BeagleLogic$./sigrok-build-beaglebone
```
And let it do the magic :smiley:  

Once done, run
```
abhishek@abhishek:~/BeagleLogic$./sigrok-deploy-beaglebone
```
The modules will be copied over to your BBB. If you have a non-standard hostname, please edit the script.