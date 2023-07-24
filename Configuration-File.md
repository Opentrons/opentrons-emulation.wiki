Emulated systems are defined by a [YAML](https://en.wikipedia.org/wiki/YAML) type configuration file.

## Sample Files

Sample configuration files can be found in the `samples` directory of the project.

If, after reading the documentation, you still need help creating your own, open a ticket in this project.

## Structure

The configuration file is broken down into 4 blocks:

- `robot` block
- `modules` block
- `<repo>-source` blocks
- `extra-mounts` block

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

## `extra-mounts` Blocks

> **_Note:_** This block works exactly the same on an OT-2 or Flex.

The `extra-mounts` block allows you to specify files and/or folders you want to add from your host system into a container

----

----

## Configuration File Field Reference (Basic Fields)

### system-unique-id

`Optional`

**Description:**

`system-unique-id` is used to differentiate multiple emulation systems running on the same host.
The value of this field is prepended to all Docker container, volume, and network names.

**Expected Value Type:**

string

**Default Value:**

Empty string

**Quirks:**

- Can only contain, upper and lower case letters, numbers and dashes
- Minimum length of 1 character
- Regex `^[A-Za-z0-9-]+$`

----

### id

`Required`

**Description:**

`id` is used to create names for the Docker Containers.

**Expected Value Type:**

string

**Default Value:**

None, required to be specified

**Quirks:**

Based on what hardware the id is for the value is either:

- Used directly at the container name
- Used as a portion of the name when generating the container name

----

### hardware

`Required`

**Description:**

`hardware` is used to specify what type of emulator to create.

Accepted Values:

- heater-shaker-module
- magnetic-module
- thermocycler-module
- temperature-module
- ot2
- ot3

**Expected Value Type:**

string

**Default Value:**

None, required to be specified

**Quirks:**

- The framework will not accept any values other than the one specified above.

----

### emulation-level

`Required`

**Description:**

`emulation-level` is used to specify at what level, in the Opentrons software stack, opentrons-emulation
should replace with a software model.

Accepted Values:

- firmware
- hardware

Refer to [Emulation Levels Breakdown](https://github.com/Opentrons/opentrons-emulation/wiki/Configuration-File#emulation-levels-breakdown) to figure out what levels are available to each type of hardware.

**Expected Value Type:**

string

**Default Value:**

None, required to be specified

**Quirks:**

- The framework will not accept any values other than the one specified above.
- The framework will not accept a value that does not line up with the [Emulation Levels Breakdown]((https://github.com/Opentrons/opentrons-emulation/wiki/Configuration-File#emulation-levels-breakdown)) table.

----

### bound-port

`Optional`

**Description:**

`bound-port` is the port that one normally connects to the robot with. This is the port that Docker will
internally connect to. Currently in the `opentrons` repository it is hard-coded to `31950` and should not be changed in emulation.

**Expected Value Type:**

integer

**Default Value:**

39150

**Quirks:**

- Don't specify this

----

### exposed-port

`Optional`

**Description:**

`exposed-port` is the port that Docker exposes to the host system, allowing you to connect to the
Docker container. Currently in the Opentrons App it defaults to looking at port `31950` and cannot be
chaned.

**Expected Value Type:**

integer

**Default Value:**

39150

**Quirks:**

- Don't specify this

----

### can-server-bound-port

`Optional`

**Description:**

`can-server-bound-port` is the port that the CAN server will utilize.
This is the port that Docker will connect to internally. This is only necessary to change
if the port used by the can-server container changes

**Expected Value Type:**

Integer

**Default Value:**

9898

**Quirks:**

None

----

### can-server-exposed-port

`Optional`

**Description:**

`can-server-exposed-port` is the port that the Docker will expose to the host system.
This is the port that is utilized when using can-monitoring or sending CAN messages from your host system.
This is only necessary to change if you have conflicts with the default port.

**Expected Value Type:**

Integer

**Default Value:**

9898

**Quirks:**

None

----

### ot3-state-manager-exposed-port

`Optional`

**Description:**

`ot3-state-manager-exposed-port` is the port that the OT-3 State Manager will expose to the host system.
This is the port that the ot3-firmware containers will connect to.

**Expected Value Type:**

Integer

**Default Value:**

9999

**Quirks:**

None

----

### monorepo-source

`Optional`

**Description:**

`monorepo-source` allows you to configure the source of the Opentrons monorepo when building emulation.
There are 3 options for this value:

- latest: This will pull the latest version of the monorepo from Github
- \<commit-id> - This will pull the specified commit from Github
- \<path-to-local-repo> - This will utilize a local copy of the monorepo

**Expected Value Type:**

string

**Default Value:**

latest

>Note: If you want to use the latest version of the monorepo, you can omit this value from your configuration file.

**Quirks:**

- Will throw an error if the specified commit-id or path-to-local-repo is invalid
- The full sha of the commit-id must be specified
- An absolute path must be specified for the path-to-local-repo

### ot3-firmware-source

`Optional`

**Description:**

`ot3-firmware-source` allows you to configure the source of the OT-3 firmware when building emulation.
There are 3 options for this value:

- latest: This will pull the latest version of ot3-firmware from Github
- \<commit-id> - This will pull the specified commit from Github
- \<path-to-local-repo> - This will utilize a local copy of the ot3-firmware repo

**Expected Value Type:**

string

**Default Value:**

latest

>Note: If you want to use the latest version of the ot3-firmware repo, you can omit this value from your configuration file.

**Quirks:**

- Will throw an error if the specified commit-id or path-to-local-repo is invalid
- The full sha of the commit-id must be specified
- An absolute path must be specified for the path-to-local-repo

### opentrons-modules-source

`Optional`

**Description:**

`opentrons-modules-source` allows you to configure the source of the opentrons-modules repo when building emulation.
There are 3 options for this value:

- latest: This will pull the latest version of opentrons-modules from Github
- \<commit-id> - This will pull the specified commit from Github
- \<path-to-local-repo> - This will utilize a local copy of the opentrons-modules repo

**Expected Value Type:**

string

**Default Value:**

latest

>Note: If you want to use the latest version of the ot3-firmware repo, you can omit this value from your configuration file.

**Quirks:**

- Will throw an error if the specified commit-id or path-to-local-repo is invalid
- The full sha of the commit-id must be specified
- An absolute path must be specified for the path-to-local-repo

## Configuration File Field Reference (Advanced Fields)

### Environment Variables in Emulation

`opentrons-emulation` supports defining environment variables for any of the containers that it builds.

There are 2 different classifications of environment variables that can be defined:

- Robot Block Environment Variables
- Module Block Environment Variables

#### Available Robot Block Environment Variables

Robot Block Environment Variables are environment variables that are defined for the robot-server, emulator-proxy, and the robot's firmware emulators. Which firmware environment variables are available depends on the robot model that is being emulated.

##### Universal - Robot Block Environment Variables

These environment variables are available for all robot models.

- robot-server-env-vars
- emulator-proxy-env-vars

##### OT-2 Only - Robot Block Environment Variables

These environment variables are available only for the OT-2.

- smoothie-env-vars

##### OT-3 Only - Robot Block Environment Variables

These environment variables are available only for the OT-3.

- can-server-env-vars
- gripper-env-vars
- gantry-x-env-vars
- gantry-y-env-vars
- pipettes-env-vars
- head-env-vars
- bootloader-env-vars
- state-manager-env-vars

#### Defining Robot Block Environment Variables

To define a Robot Block Environment Variable, you must define a block with one of the [Available Robot Block Environment Variables](#available-robot-block-environment-variables) as the key. The values inside the block must be key-value pairs with the environment variable name as the key and the environment variable value as the value.

##### OT-2 Example

```yaml
robot:
  id: otie
  hardware: ot2
  emulation-level: firmware
  exposed-port: 31950
  robot-server-env-vars:
    SOME_ENV_VAR: "Robots"
  emulator-proxy-env-vars:
    SOME_OTHER_ENV_VAR: "are"
  smoothie-env-vars:
    YET_ANOTHER_ENV_VAR: "my friends"
```

##### OT-3 Example

```yaml
robot:
  id: otie
  hardware: ot3
  emulation-level: hardware
  exposed-port: 31950
  robot-server-env-vars:
    ROBOT-SERVER_ENV_VAR: "Robots"
  emulator-proxy-env-vars:
    EMULATOR-PROXY_ENV_VAR: "are"
  can-server-env-vars:
    CAN-SERVER_ENV_VAR: "not"
  gripper-env-vars:
    GRIPPER_ENV_VAR: "going"
  gantry-x-env-vars:
    GANTRY-X_ENV_VAR: "to"
  gantry-y-env-vars:
    GANTRY-Y_ENV_VAR: "take"
  pipettes-env-vars:
    PIPETTES_ENV_VAR: "over"
  head-env-vars:
    HEAD_ENV_VAR: "the"
  bootloader-env-vars:
    BOOTLOADER_ENV_VAR: "world"
  state-manager-env-vars:
    STATE-MANAGER_ENV_VAR: "yet"
```

#### Available Module Block Environment Variables

Module Block Environment Variables are defined per-module with the key `module-env-vars`

##### Defining Module Block Environment Variables

To define a Module Block Environment Variable, you must define a block with `module-env-vars` as the key. The values inside the block must be key-value pairs with the environment variable name as the key and the environment variable value as the value.

##### Example

```yaml
robot:
  id: otie
  hardware: ot2
  emulation-level: firmware
  exposed-port: 31950
modules:
  - id: temp
    hardware: temperature-module
    emulation-level: firmware
    module-env-vars:
      MODULE_ENV_VAR: "I'm a temperature module"
  - id: mag
    hardware: magnetic-module
    emulation-level: firmware
    module-env-vars:
      MODULE_ENV_VAR: "I'm a magnetic module"
  - id: thermo
    hardware: thermocycler-module
    emulation-level: hardware
    module-env-vars:
      MODULE_ENV_VAR: "I'm a thermocycler module"
  - id: hs
    hardware: heater-shaker-module
    emulation-level: hardware
    module-env-vars:
      MODULE_ENV_VAR: "I'm a heater-shaker module"
```

### Hardware Specific Attributes

`opentrons-emulation` supports attributes that are specific to the hardware that is being emulated. These attributes are defined in the `hardware-specific-attributes` block.

There are 2 different classifications of hardware specific attributes that can be defined:

- Emulator Behavior Models
- Pipette Specification

#### Emulator Behavior Models

##### `temperature` Model

The `temperature` model is used to control the behavior of the any module that has a temperature control system. This includes the Temperature Module, Thermocycler Module, and Heater-Shaker Module.

The model contains 2 configurable values: 

- starting - The start temperature of the module in degrees Celsius.
- degrees-per-tick - The number of degrees Celsius that the module will change per tick (second). When heating
the value will go up by `degrees-per-tick`. When cooling the value will go down by `degrees-per-tick`.

###### Temperature Module Temperature Example

```yaml
modules:
  - id: temp
    hardware: temperature-module
    emulation-level: firmware
    hardware-specific-attributes:
      temperature:
        starting: 25
        degrees-per-tick: 1
```

###### Thermocycler Module Temperature Example

Since the Thermocycler has 2 heating sources, the lid and the plate, the `temperature` model is differentiated into: `lid-temperature` and `plate-temperature`. Both have the same configurable values as the `temperature` model.

```yaml
modules:
  - id: thermo
    hardware: thermocycler-module
    emulation-level: hardware
    hardware-specific-attributes:
      lid-temperature:
        starting: 25
        degrees-per-tick: 1
      plate-temperature:
        starting: 25
        degrees-per-tick: 1
```

###### Heater-Shaker Module Temperature Example

```yaml
modules:
  - id: hs
    hardware: heater-shaker-module
    emulation-level: hardware
    hardware-specific-attributes:
      temperature:
        starting: 25
        degrees-per-tick: 1
```


##### `rpm` Model

The `rpm` model is used to control the behavior of the any module that has a motor. At this time this is only the Heater-Shaker Module.

The model contains 2 configurable values:

- starting - The start RPM of the module.
- rpm-per-tick - The number of RPM that the module will change per tick (second). When increasing the value will go up by `rpm-per-tick`. When decreasing the value will go down by `rpm-per-tick`.

###### Heater-Shaker Module RPM Example

```yaml
modules:
  - id: hs
    hardware: heater-shaker-module
    emulation-level: hardware
    hardware-specific-attributes:
      rpm:
        starting: 0
        rpm-per-tick: 50
```

#### Pipette Specification

`Optional`

**Description:**

`left-pipette` and `right-pipette` specify, on the OT-2, what pipette to emulate for the given side

**Expected Value Type:**

YAML Block

It is specified in the format of:

```yaml
  hardware-specific-attributes:
    left-pipette:
      model: <pipette-model-string>
      id: <pipette-id-string>
    right-pipette:
      model: <pipette-model-string>
      id:  <pipette-id-string>
```

**Default Value:**

```yaml
  hardware-specific-attributes:
    left-pipette:
      model: p20_single_v2.0
      id: P20SV202020070101
    right-pipette:
      model: p20_single_v2.0
      id: P20SV202020070101
```

**Valid Pipette Models:**

**P10 Single V1:**
`p10_single_v1` `p10_single_v1.3` `p10_single_v1.4` `p10_single_v1.5`

**P10 Multi V1:**
`p10_multi_v1` `p10_multi_v1.3` `p10_multi_v1.4` `p10_multi_v1.5` `p10_multi_v1.6`

**P50 Single V1:**
`p50_single_v1` `p50_single_v1.3` `p50_single_v1.4` `p50_single_v1.5`

**P50 Single V1:**
`p50_multi_v1` `p50_multi_v1.3` `p50_multi_v1.4` `p50_multi_v1.5`

**P300 Single V1:**
`p300_single_v1` `p300_single_v1.3` `p300_single_v1.4` `p300_single_v1.5`

**P300 Multi V1:**
`p300_multi_v1` `p300_multi_v1.3` `p300_multi_v1.4` `p300_multi_v1.5`

**Version 2 Pipette Models**

**P20 Single V2:**
`p20_single_v2.0` `p20_single_v2.1` `p20_single_v2.2`

**P20 Single V2:**
`p20_multi_v2.0` `p20_multi_v2.1`

**P300 Single V2:**
`p300_single_v2.0` `p300_single_v2.1`

**P300 Multi V2:**
`p300_multi_v2.0` `p300_multi_v2.1`

**P1000 Single V1:**
`p1000_single_v1` `p1000_single_v1.3` `p1000_single_v1.4` `p1000_single_v1.5`

**P1000 Single V2:**
`p1000_single_v2.0` `p1000_single_v2.1` `p1000_single_v2.2`

**Version 3 Pipette Models**

**P1000 Single V3:**
`p20_single_v3.0` `p300_single_v3.0` `p1000_single_v3.0`

----

### Emulation Levels Breakdown

|    Hardware Name     | Configuration File Value | Supports Firmware Emulation | Supports Hardware Emulation |
|:--------------------:|:------------------------:|:---------------------------:|:---------------------------:|
| OT-2                 | ot2                      | :heavy_check_mark:          |                             |
| OT-3                 | ot3                      |                             | :heavy_check_mark:          |
| Temperature Module   | temperature-module       | :heavy_check_mark:          |                             |
| Magnetic Module      | magnetic-module          | :heavy_check_mark:          |                             |
| Thermocycler Module  | thermocycler-module      | :heavy_check_mark:          | :heavy_check_mark:          |
| Heater-Shaker Module | heater-shaker-module     | :heavy_check_mark:          | :heavy_check_mark:          |


### Extra Mounts Specfication

Extra mounts are specified by using the `extra-mounts` field. This field is a list of objects. It is formatted as follows:
```yaml
extra-mounts:
  - container-names: [container, names, to, add, mount, to]
    host-path: /host/path
    container-path: /container/path
```

To create a valid extra-mount object the following conditions must be met:

1. All names inside of `container-names` must map to valid Docker Container in system
1. `host-path` must be an existing path on your local machine

#### Map File

To map a file (dev.env) into containers (otie and ot3-state-manager) do the following

1. Create file on host sytem
1. Verify the `extra-mounts` block is added at the top level of the yaml file
1. Add an entry to the `extra-mounts` block
1. For the `container-names` field specify `[otie, ot3-state-manager]`
1. For the `host-path` field specify the absolute path to `dev.env`
1. For the `container-path` field specify an absolute path of where you want the file to be created
  1. Note you can map the file to a different name inside the container by changing the name of the mapped file in this field. See below for example

**Example:**

```yaml
robot:
  id: otie
  hardware: ot3
  emulation-level: hardware

extra-mounts:
  - container-names: [otie, ot3-state-manager]
    host-path: /home/dmaggio/Documents/dev.env
    container-path: /dev.env
```

**Example (File mapped to different name inside container):**

```yaml
robot:
  id: otie
  hardware: ot3
  emulation-level: hardware

extra-mounts:
  - container-names: [otie, ot3-state-manager]
    host-path: /home/dmaggio/Documents/dev.env
    container-path: /.env
```

#### Map Folder

Building off of the previous example, to map a folder (protocols) into containers (otie) do the following

1. Create folder on host sytem
1. Add an entry to the `extra-mounts` block
1. For the `container-names` field specify `[otie]`
1. For the `host-path` field specify the absolute path to the `protocols` folder
1. For the `container-path` field specify an absolute path of where you want the folder to be created
  1. Note you can map the folder to a different name inside the container by changing the name of the mapped folder in this field. See below for example

**Example:**

```yaml
robot:
  id: otie
  hardware: ot3
  emulation-level: hardware

extra-mounts:
  - container-names: [otie, ot3-state-manager]
    host-path: /home/dmaggio/Documents/dev.env
    container-path: /dev.env

  - container-names: [otie]
    host-path: /home/dmaggio/Desktop/protocols/
    container-path: /protocols
```

**Example (File mapped to different name inside container):**

```yaml
robot:
  id: otie
  hardware: ot3
  emulation-level: hardware

extra-mounts:
  - container-names: [otie, ot3-state-manager]
    host-path: /home/derek-maggio/Documents/dev.env
    container-path: /.env

  - container-names: [otie]
    host-path: /home/dmaggio/Desktop/protocols/
    container-path: /testing-protocols
```

