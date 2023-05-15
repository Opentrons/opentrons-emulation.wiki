# Basic (VSCode Dev Container)

TODO: Josh

# Advanced (pyenv, poetry, make, local docker)

## Required Software

### `opentrons-emulation` Git Repo

Clone this repository to your system

```shell
git clone https://github.com/Opentrons/opentrons-emulation.git
```

### Docker

1. [Mac Instructions](https://docs.docker.com/desktop/mac/install/)
   1. Make sure that you have rosetta installed if you are running on an M1 Mac, `softwareupdate --install-rosetta`
2. [Linux Instructions](https://docs.docker.com/engine/install/#server)

### Docker-Compose

1. Mac Instructions: Installed when you install Docker
2. [Linux Instructions](https://docs.docker.com/compose/install/)

### Pyenv

<details>

<summary>Mac Setup Instructions</summary>

1. Install [pyenv](https://github.com/pyenv/pyenv) using brew

   ```
   brew update
   brew install pyenv
   ```

2. Configure your shell env

   ```
   echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
   echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
   echo 'eval "$(pyenv init -)"' >> ~/.zshrc
   ```

3. Restart your terminal
   1. Install Python Build Dependencies

   ```
   brew install openssl readline sqlite3 xz zlib
   ```

4. Pyenv is now ready to use

</details>

<details>
    <summary>Linux Setup Instructions</summary>

   1. Checkout [pyenv](https://github.com/pyenv/pyenv)
      ```
      git clone https://github.com/pyenv/pyenv.git ~/.pyenv
      ```
   2. Configure your shell env
      ```
       echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
       echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
       echo 'eval "$(pyenv init -)"' >> ~/.bashrc
       echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.profile
       echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.profile
       echo 'eval "$(pyenv init -)"' >> ~/.profile
      ```
   3. Restart your shell
      ```
      exec $SHELL 
      ```
   4. Install Python Build Dependencies
      ```
      sudo apt-get update
      sudo apt-get install \
      make \
      build-essential \
      libssl-dev \
      zlib1g-dev \
      libbz2-dev \
      libreadline-dev \
      libsqlite3-dev \
      wget \
      curl \
      llvm \
      libncursesw5-dev \
      xz-utils \
      tk-dev \
      libxml2-dev \
      libxmlsec1-dev \
      libffi-dev \
      liblzma-dev
      ```
   5. Pyenv is now ready to use

</details>

### Python

1. Run `pyenv install --list` to get a list of all available Python versions.
   1. Choose the latest 3.10 version. For the purpose of this document we will say the latest version is `3.10.8`
   2. Run `pyenv install 3.10.8` to install Python
   3. Run `pyenv global 3.10.8`  to set the system version to 3.10.8
   4. Verify that you are running the correct Python version by running `pyenv version`
      1. It should say `3.10.8` (set by /something/something/something/pyenv/version)

#### Common pyenv troubleshooting errors

_Problem_

When trying to run `pyenv install 3.10.x` you get:

`✘ Failed... Something went wrong... python-build: definition not found: 3.10.8`

_Soulution_

You need to update pyenv. Follow [these](https://github.com/pyenv/pyenv#upgrading) instructions. Then try again.

### Poetry

1. [Poetry Installed Globally](https://python-poetry.org/docs/master/#installing-with-the-official-installer)
   1. Run `curl -sSL https://install.python-poetry.org | python3 -`
   1. Add poetry dir to `PATH` environment variable
      1. **Mac** - `echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc`
      1. **Linux** - `echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.profile`.
         Note: On Linux this might already be on your path variable.
