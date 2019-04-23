## I followed the instructions but it doesn't work.
Follow theses steps before getting mad :
* Check on this [diagram](https://github.com/clsergent/USBKeychain/blob/master/Images/Diagram.jpg) that every component is at the right place and correctly wired.
* Use an ohmmeter to check the good connection (and direction if required) of every component.

* Check the messages when building and loading the firmware to see if everything is correct. Otherwise, debug accordingly to what you get.
* Check the fuses of your Atmel Attiny85. In particular, CPU frequency and counters must be correctly set. If necessary, reapply the correct fuses.
* Check if your key is recognised by the operating system (i. e. using `lsusb` or `system_profiler SPUSBDataType`). It should appear with a vendor ID = 0x16c0 and a product ID = 0x27db, and a device name = USBKeychain.
* Check that there is no other USB device with the same vendor and product IDs. If so, remove this device before plugging your key as the python script only relies on theses information to select the right USB device to talk to.