To make use of opentrons-emulation there are various `make` commands that can be used to build, run, and test the project.
These commands are defined in the `Makefile` in the root of the project.

The following commands are the most commonly used commands for end users:

## Common Commands

### Building Docker Images

Builds the docker images for the specified configuration file path.
This command will pull all necessary images from Github and build all
the necessary images to run your emulation configuration.

**Notes:**

- This command will take a while to run the first time you run it as it is downloading all the
base images from Github and building the necessary images to run your emulation configuration.
- This command will only build the images that are necessary to run your emulation configuration.
- This command will only rebuild images that have changed since the last time you ran it.
- This command does not actually build any of the Opentrons source code. It only builds the Docker images

```shell
make build file_path=PATH_TO_FILE
```

### Running Emulation

Creates and runs the docker containers for the specified configuration file path. This includes
all emulators, source-code builders, and all auxiliary containers.

Also does the following:

- Creates an isolated docker network for the containers to communicate with each other
- Creates all volumes to share executables between source code containers and emulators
- If local paths are specified for source code, it will mount those paths into the source code containers

```shell
# Runs emulation in the foreground
make run file_path=PATH_TO_FILE

# Runs emulation in the background
make run-detached file_path=PATH_TO_FILE
```

### Building Source Code

Utilizing the source-code builder containers, this command will build all necessary source code, and place the executables in the appropriate volume for the emulators to use.

```shell
make refresh-dev file_path=PATH_TO_FILE
```

### Starting Emulators

Starts the emulators inside the containers for the specified configuration file path.

**Note:**

- This command will also kill any currently running emulators

```shell
make start-executables file_path=PATH_TO_FILE
```

### Removing Emulated System

Removes all containers, networks, and volumes for the specified configuration file path.

```shell
make remove file_path=PATH_TO_FILE
```

## Default Workflow

The following workflow is the most common workflow for end users:

1. Create Configuration File with Github source code
2. Remove any existing Emulator Containers
3. Build Docker Images
4. Run Emulator Containers
5. Build Source Code
6. Start Emulators

Steps 2-6 can be done with the following command:

```shell
make emulation-system file_path=PATH_TO_FILE
```

## Development Workflow

The following workflow is the most common workflow for developers:

1. Create Configuration File with local source code
2. Remove any existing Emulator Containers
3. Build Docker Images
4. Run Emulator Containers
5. Build Source Code
6. Start Emulators
7. Do some development
8. Refresh emulation system with new source code

Steps 2-6 can be done with the following command:

```shell
make emulation-system file_path=PATH_TO_FILE
```

Refreshing the source-code in the emulation system can be done with the following command:

```shell
make refresh-dev file_path=PATH_TO_FILE
```
