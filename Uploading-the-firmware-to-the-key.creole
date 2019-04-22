# Prerequisites

* AVR-GCC to build the [firmware](https://github.com/clsergent/USBKeychain/tree/master/firmware).
* AVRDUDE to upload the firmware to the chip using the in-system programming (ISP) technique.
* A programmer to link the computer to the chip, like [USBasp](https://www.fischl.de/usbasp/) which is inexpensive, open source, and supported by AVRDUDE. It's the one used by default in the [Makefile](https://github.com/clsergent/USBKeychain/blob/master/firmware/Makefile).

# Settings
It is necessary to modify the [Makefile](https://github.com/clsergent/USBKeychain/blob/master/firmware/Makefile) to fit your configuration.

Go to `# binaries` and modify the following constants :
* `AVRDUDE` : set it to your `avrdude` path
* `OBJ2HEX` : set it to your `avr-objcopy` path (usually shipped with AVRDUDE)

Go to `# flags` and check `AFLAGS` (AVRDUDE flags) : after the `-c` directive, replace `usbasp` by the name of the programmer you are using (see the prerequisites).

# Compilation

While in the [firmware](https://github.com/clsergent/USBKeychain/tree/master/firmware) folder, call `make build`.

# Upload

While in the [firmware](https://github.com/clsergent/USBKeychain/tree/master/firmware) folder, call `make flash`.

# Set fuses

**Caution : improper fuses settings can brick your chip.**

While in the [firmware](https://github.com/clsergent/USBKeychain/tree/master/firmware) folder, call `make fuse` to apply the right fuses settings for this project.