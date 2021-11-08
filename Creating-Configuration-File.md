The `opentrons-emulation` repository requires that you specify a `configuration.json` file in the root of the
repository. See `configuration_sample.json` for an example. 

**File Format**

- `global-settings` - global settings used by all functionality subsets in the repo
  - `default-folder-paths` - folder paths on your local system
    - `opentrons` - path to the `opentrons` mono repo
    - `ot3-firmware` - path to the `ot3-firmware` repo
    - `modules` - path to the `opentrons-modules` repo
- `emulation-settings` - settings that affect only emulation
  - `source-download-locations` - settings defining where to pull remote source code from
    - `heads` - where to download the latest version of repositories from. 
    (On Github, link can be found by copying the download link)
      - `opentrons` - link to the head of the `opentrons` mono repo
      - `ot3-firmware` - link to the head of the `ot3-firmware` repo
      - `modules` - link to the head of the `opentrons-modules` repo
    - `commits` - template for downloading a specific commit from repo. Use `{{commit-sha}}` variable
    as denote where to insert sha
      - `opentrons` - template for downloading specific commit from the `opentrons` mono repo
      - `ot3-firmware` - template for downloading specific commit from the `ot3-firmware` repo
      - `modules` - template for downloading specific commit from the `opentrons-modules` repo
  - `heater-shaker-settings` - settings pertaining to the Heater-Shaker module
    - `host` - url to socket connection at
    - `port` - port to access socket connection at
- `virtual-machine-settings`
  - `dev-vm-name` - the name for your development vm
  - `prod-vm-name` - the name for your production vm
  - `vm-memory` - the amount of memory in MB to allocate to each vm
  - `vm-cpus` - the number of cpus to allocate to each vm
  - `num-socket-can-networks` - the number of virtual SocketCan networks to create on VM startup