# MMPM CLI and GUI

## System Dependencies

- `Python3 >= 3.7`

- `Pip3`

Python `>= 3.7` is a hard dependency. If you do not have Python3.7 or greater installed, installation will fail.

If you need to update your Python3 version, you can reference [this article](https://phoenixnap.com/kb/how-to-install-python-3-ubuntu) from PhoenixNAP for installation instructions.

# MMPM GUI

## System Dependencies

- `nginx-full` (Ubuntu) or `nginx-mainline` (Arch)
- `curl`
- `nodejs >= 10`
- `npm`



## TLDR; How do I install it?

Using a virtualenv is **STRONGLY** recommended to prevent Python dependencies from conflicting.

The quickstart guide for creating a virtualenv:

``` sh
$ pip3 install virtualenv --upgrade
$ python3 -m venv ~/mmpm-venv
$ source ~/mmpm-venv/bin/activate
```

Installing MMPM:

(_this is the same with or without a virtualenv_)

``` sh
$ pip3 install --upgrade --no-cache-dir mmpm
$ mmpm —migrate # if you previously installed MMPM 1.x
$ mmpm install --gui # optional, installs the MMPM web interface
$ mmpm install --autocomplete # optional, installs the CLI auto-completion feature
$ mmpm install --as-module  # required if you want to hide/show MagicMirror modules
```

**=> Next, configure the [MMPM Environment Variables](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Environment-Variables), then the [hide/show modules feature](https://github.com/Bee-Mar/mmpm/wiki/Status,-Hide,-Show-MagicMirror-Modules) <=**

## [khassel](https://github.com/khassel)'s [Docker Image](https://hub.docker.com/r/karsten13/mmpm/)

For information about and instructions for the community created Docker image, please refer to https://gitlab.com/khassel/mmpm

**Installation Notes:**

Obviously, MagicMirror is required as well. If you do not have it installed, head over to [Magic Mirror](https://github.com/MichMich/MagicMirror)'s home page for instructions. 

Additionally, you can use `mmpm install --magicmirror` to install `MagicMirror` from the CLI.
