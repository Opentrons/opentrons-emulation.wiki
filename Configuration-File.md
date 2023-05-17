# opentrons-emulation YAML Configuration File

Emulated systems are defined by a [YAML](https://en.wikipedia.org/wiki/YAML) type configuration file.

The configuration file is broken down into 3 blocks:

- `robot` block
- `modules` block
- `<repo>-source` blocks

## `robot` Block

The `robot` block is a singular block that enables you to create either an OT-2 or OT-3

### Universally Supported Robot Fields

> **_Note:_** The following fields will work with either an OT-2 or OT-3 specification

- id
- hardware
- emulation-level
- bound-port
- exposed-port
- robot-server-env-vars
- emulator-proxy-env-vars

### OT-2 Only Fields

> **_Note:_** The following fields are only applicable to an OT-2 specification

- smoothie-env-vars
- hardware-specific-attributes
  - left-pipette
  - right-pipette

### OT-3 (Flex) Only Fields

> **_Note:_** The following fields are only applicable to an OT-3 specification

- can-server-bound-port
- can-server-exposed-port
- ot3-state-manager-exposed-port
- can-server-env-vars
- gripper-env-vars
- gantry-x-env-vars
- gantry-y-env-vars
- pipettes-env-vars
- head-env-vars
- bootloader-env-vars
- state-manager-env-vars

## `modules` blocks

The `modules` block is a list module blocks, where each item in the list creates an emulated module.

All Opentrons modules are available to be emulated. But what emulation level they can use differs from module to module.


|     Module Name      | Configuration File Value | Supports Firmware Emulation | Supports Hardware Emulation |
|:--------------------:|:------------------------:|:---------------------------:|:---------------------------:|
| Temperature Module   |                          |     :heavy_check_mark:      |                             |
|   Magnetic Module    |                          |     :heavy_check_mark:      |                             |
| Thermocycler Module  |                          |     :heavy_check_mark:      |     :heavy_check_mark:      |
| Heater-Shaker Module |                          |     :heavy_check_mark:      |     :heavy_check_mark:      |

### Universally Supported Module Fields

> **_Note:_** The following fields will work with any module specification

- id
- hardware
- emulation-level
- module-env-vars

### Temperature Module Only Fields

> **_Note:_** The following fields are only applicable to a Temperature Module specification

- hardware-specific-attributes
  - temperature
    - degrees-per-tick
    - starting

### Magnetic Module Only Fields

The Magnetic Module does not have any special fields

### Thermocycler Module Only Fields

> **_Note:_** The following fields are only applicable to a Thermocycler Module specification

- hardware-specific-attributes
  - lid-temperature
    - degrees-per-tick
    - starting
  - plate-temperature
    - degrees-per-tick
    - starting

### Heater-Shaker Module Only Fields

> **_Note:_** The following fields are only applicable to a Heater-Shaker Module specification

- hardware-specific-attributes
  - temperature
    - degrees-per-tick
    - starting
  - rpm
    - rpm-per-tick
    - starting

## `<repo>-source` Blocks

The `source` blocks are simple key value fields. Each repository has a single field representing where
to pull source code from. The 3 fields are:

- monorepo-source
- ot3-firmware-source
- opentrons-modules-source

Each field supports the same value options:

- latest
- \<commit-id>
- \<local-repo-folder-path>

## Configuration fields are required to be in kebab-case

## Defining Environment Variables

<!-- ## Required Fields

- id - The name of the robot container. Must be lowercase, alphanumeric, and only use dashes 
- hardware - The type of robot to create. Either `ot2` or `ot3`
- emulation-level - The level at which you want to emulate. This will always be `firmware` for the robot block

## Optional Fields

- bound-port - The port in which the robot-server should listen on. Currently, this is required to be `31950` and is hard-coded
- exposed-port - The port in which you access the robot-server on your host machine
- robot-server-env-vars - Environment variables to add to the robot-server during run time. 
    See the Defining Environment Variables for more information.
- emulator-proxy-env-vars - Environment variables to add to the emulator-proxy during run time. 
    See the Defining Environment Variables for more information.

## OT-2 Optional Fields

- hardware-specific-attributes
  - left-pipette - Define pipette model for left pipette
  - right-pipette - Define pipette model for right pipette
- smoothie-env-vars - See the Defining Environment Variables for more information.

## OT-3 (Flex) Optional Fields

- can-server-bound-port - The port in which the can-server should listen on. Currently, this is required to be `31950` and is hard-coded
- can-server-exposed-port - The port in which you access the can-server on your host machine
- ot3-state-manager-exposed-port - The port in which you access the ot3-state-manager on your host machine
- can-server-env-vars -  See the Defining Environment Variables for more information.
- gripper-env-vars -  See the Defining Environment Variables for more information.
- gantry-x-env-vars -  See the Defining Environment Variables for more information.
- gantry-y-env-vars -  See the Defining Environment Variables for more information.
- pipettes-env-vars -  See the Defining Environment Variables for more information.
- head-env-vars -  See the Defining Environment Variables for more information.
- bootloader-env-vars -  See the Defining Environment Variables for more information.
- state-manager-env-vars -  See the Defining Environment Variables for more information. -->