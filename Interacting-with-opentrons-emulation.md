# Configuration

Emulated systems are defined by a [YAML](https://en.wikipedia.org/wiki/YAML) type configuration file.

## Configuration File Topology

The configuration file is broken down into 3 blocks:

- `robot` block
- `modules` block
- `source` blocks

## `robot` Block

The `robot` block is a singular block that enables you to create either an OT-2 or OT-3

`*` - denotes required field

### Universally Supported Robot Fields

- id*
- hardware*
- emulation-level*
- bound-port
- exposed-port
- robot-server-env-vars
- emulator-proxy-env-vars

### OT-2 Only Fields

- smoothie-env-vars
- hardware-specific-attributes
  - left-pipette
  - right-pipette

### OT-3 (Flex) Only Fields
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

<!-- ### Required Fields

- id - The name of the robot container. Must be lowercase, alphanumeric, and only use dashes 
- hardware - The type of robot to create. Either `ot2` or `ot3`
- emulation-level - The level at which you want to emulate. This will always be `firmware` for the robot block

### Optional Fields

- bound-port - The port in which the robot-server should listen on. Currently, this is required to be `31950` and is hard-coded
- exposed-port - The port in which you access the robot-server on your host machine
- robot-server-env-vars - Environment variables to add to the robot-server during run time. 
    See the Defining Environment Variables for more information.
- emulator-proxy-env-vars - Environment variables to add to the emulator-proxy during run time. 
    See the Defining Environment Variables for more information.

### OT-2 Optional Fields

- hardware-specific-attributes
  - left-pipette - Define pipette model for left pipette
  - right-pipette - Define pipette model for right pipette
- smoothie-env-vars - See the Defining Environment Variables for more information.

### OT-3 (Flex) Optional Fields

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



### `modules` Block

The `modules` block is a list of module definitions to run alongside your robot.

### `source` Blocks

### Configuration fields are required to be in kebab-case

### Defining Environment Variables


# Building

## Docker Build

## Source Build

# Running

## Attached/Detached 
