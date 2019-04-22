## Prerequisites

* AVR-GCC to build the [firmware](https://github.com/clsergent/USBKeychain/tree/master/firmware).
* AVRDUDE to upload the firmware to the chip using the in-system programming (ISP) technique.
* A programmer to link the computer to the chip, like [USBasp](https://www.fischl.de/usbasp/) which is inexpensive, open source, and supported by AVRDUDE. It's the one used by default in the [Makefile](https://github.com/clsergent/USBKeychain/blob/master/firmware/Makefile).

## Settings
### Make settings
Edit the [Makefile](https://github.com/clsergent/USBKeychain/blob/master/firmware/Makefile) to fit your configuration :
* Jump to `# binaries` and modify the following constants :
    - `AVRDUDE` : set it to your `avrdude` path
    - `OBJ2HEX` : set it to your `avr-objcopy` path (usually shipped with AVRDUDE)
* Jump to `# flags` and check `AFLAGS` (AVRDUDE flags) : after the `-c` directive, replace `usbasp` by the name of the programmer you are using (see the prerequisites).

### Keyboard layout
By default, the firmware mimics a French AZERTY Macintosh keyboard, using the [keyboard-azerty-mac.h](https://github.com/clsergent/USBKeychain/blob/master/firmware/keyboard-azerty-mac.h) header. Alternatively, you can set the key to mimics an English QWERTY keyboard using [keyboard-qwerty-win.h](https://github.com/clsergent/USBKeychain/blob/master/firmware/keyboard-qwerty-win.h).

Edit [main.c](https://github.com/clsergent/USBKeychain/blob/master/firmware/main.c) and replace `#include "./keyboard-azerty-mac.h"`by `#include "keyboard-qwerty-win.h"`.

## Compilation

While in the [firmware](https://github.com/clsergent/USBKeychain/tree/master/firmware) folder, call `make build`.

## Upload

While in the [firmware](https://github.com/clsergent/USBKeychain/tree/master/firmware) folder, call `make flash`.

## Set fuses

**Caution : improper fuses settings can brick your chip.**

While in the [firmware](https://github.com/clsergent/USBKeychain/tree/master/firmware) folder, call `make fuse` to apply the right fuses settings for this project.