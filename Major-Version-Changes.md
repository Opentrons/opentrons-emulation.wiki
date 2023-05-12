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