# Configuration

Emulated systems are defined by a [YAML](https://en.wikipedia.org/wiki/YAML) type configuration file.

## Configuration File Topology

The configuration file is broken down into 3 sections:

- `robot` block
- `modules` block
- `source` blocks

### `robot` Block

The `robot` block is where you define all fields pertaining to the robot you want to create. 

**Required Fields**

- id - The name of the robot container. Must be lowercase, alphanumeric, and only use dashes 
- hardware - The type of robot to create. Either `ot2` or `ot3`
- emulation-level - The level at which you want to emulate. This will always be `firmware` for the robot block

**Optional Fields**

- bound-port - The port in which the robot-server should listen on. Currently, this is required to be `31950` and is hard-coded
- exposed-port - The port in which you access the robot server on your house machine
- robot-server-env-vars - Environment variables to add to the robot-server during run time. 
    See the Defining Environment Variables for more information.
- emulator-proxy-env-vars - Environment variables to add to the emulator-proxy during run time. 
    See the Defining Environment Variables for more information.

**OT-2 Optional Fields**

- hardware-specific-attributes
  - left-pipette - Define pipette model for left pipette
  - right-pipette - Define pipette model for right pipette
- smoothie-env-vars - Environment variables to add to the smoothie during run time. 
    See the Defining Environment Variables for more information.

```yaml
robot:
  id:
  hardware:
  emulation-level:
```

### `modules` Block
### `source` Blocks

### Configuration fields are required to be in kebab-case

### Defining Environment Variables


# Building

## Docker Build

## Source Build

# Running

## Attached/Detached 
