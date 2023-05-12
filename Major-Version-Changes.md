# v2 -> v3

## Breaking Changes

Any robot block with a hardware value of ot3 now REQUIRES that opentrons-hardware-source-type and opentrons-hardware-source-location be defined.

## Migration Steps

Add `opentrons-hardware-source-type` and `opentrons-hardware-source-location` to your `robot` block in your YAML file

# v3 -> v4

## Breaking Changes

- `source-type` fields have been removed completely
- `source-location` fields have been consolidated into: 
  - `monorepo-source`
  - `ot3-firmware-source`
  - `opentrons-modules-source`

## Migration Steps

- **REMOVE** any/all `source-type` and `source-location` fields
- At the top level of the YAML file add:
  - `monorepo-source`
  - `ot3-firmware-source`
  - `opentrons-modules-source`
- For each of the source fields specify on of the 3 values:
  - `latest` - Pull the latest source code for the repository.
  - `<commit-sha>` - A full commit sha to the commit you want to build from
  - `<local-file-path>` - An absolute path to the repository on your local system

## Example

- The monorepo will be pulling the latest source code
- ot3-firmware will be building from a local version of the repo at `/home/derek-maggio/Documents/repos/ot3-firmware`
- opentrons-modules will be building from the commit with the sha value of `3aabe310a3fc78968f95fc787168b01cde1ccafc`

```yaml
system-unique-id: ot3-only
robot:
  id: otie
  hardware: ot3
  emulation-level: hardware
  exposed-port: 31950
  can-server-exposed-port: 9898

monorepo-source: latest
ot3-firmware-source: /home/derek-maggio/Documents/repos/ot3-firmware
opentrons-modules-source: 3aabe310a3fc78968f95fc787168b01cde1ccafc

```