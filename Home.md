Welcome to `opentrons-emulation` wiki!

Opentrons has various software emulations of their hardware. 

This repository defines a framework to dynamically connect all these emulators together into systems.


## What is an Emulator?

The simplest description of an emulator is: a software model that stands in for a piece of hardware.

In practice, this software model should behave and respond the same way as the hardware being replaced. The
software that is connected to the emulator should not know the difference between an emulator and the actual hardware.
It should interact with the emulator in exactly the same manner that it interacts with the hardware.

## How do the Opentrons Emulators work?

The Opentrons emulators are implemented in one of two ways:

1. Emulating at the firmware level
1. Emulating at the hardware level.

Firmware Emulation replaces the firmware with a software model and the drivers interact with the model. Note that at
this level, the hardware is also theoretically emulated as well.

Hardware Emulation replaces the hardware itself with a software model and the firmware interacts with the model.

Each piece of hardware you emulate in your system will require you to specify whether you are using `firmware` level
emulation or `hardware` level emulation. See [emulation-level](https://github.com/Opentrons/opentrons-emulation/wiki/Configuration-File#emulation-levels-breakdown) for a mapping of hardware to emulation
level.

## Supported Hardware

- OT2
- OT3
- Thermocycler Module
- Temperature Module
- Magnetic Module
- Heater Shaker Module