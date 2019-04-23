## I followed the instructions but it doesn't work.
Follow theses steps before getting mad :
* check on this [diagram](https://github.com/clsergent/USBKeychain/blob/master/Images/Diagram.jpg) that every component is at the right place and correctly wired.
* use an ohmmeter to check the good connection (and direction if required) of every component.

* check the messages when building and loading the firmware to see if everything is correct. Otherwise, debug accordingly to what you get.
* check the fuses of your Atmel Attiny85. In particular, CPU frequency and counters must be correctly set. If necessary, reapply the correct fuses.
*