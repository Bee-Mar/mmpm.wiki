## System Dependencies

| Name        | Installation Command           |
| ----------- | ------------------------------ |
| `pip3`      | `sudo apt install python3-pip -y` |
| `nginx`     | `sudo apt install nginx-full -y`     |
| `curl`      | `sudo apt install curl -y` |
| `nodejs`    | `curl -sL https://deb.nodesource.com/setup_10.x \| sudo -E bash -`     |
| `npm`       | (comes bundled with `nodejs`) |

Python `>= 3.7` is a hard dependency. If you do not have Python3.7 or greater installed, installation will fail.

If you do not have Python3.7, you can reference [this article](https://phoenixnap.com/kb/how-to-install-python-3-ubuntu) from PhoenixNAP for installation instructions.

## TLDR; How do I install it?

Using a virtualenv is **STRONGLY** recommended.

The quickstart guide for creating a virtualenv:

``` sh
$ pip3 install virtualenv --upgrade
$ python3 -m venv ~/mmpm-venv
$ source ~/mmpm-venv/bin/activate
```

Full install of MMPM:

(_this is the same with or without a virtualenv_)

``` sh
$ pip3 install --upgrade --no-cache-dir mmpm
$ mmpm —migrate # if you previously installed MMPM 1.x
$ mmpm install --gui # installs the MMPM web interface
$ mmpm install --autocomplete # installs the CLI auto-completion feature
$ mmpm install --as-module  # required to hide/show MagicMirror modules
```

**=> Next, configure the [MMPM Environment Variables](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Environment-Variables), then the [hide/show modules feature](https://github.com/Bee-Mar/mmpm/wiki/Status,-Hide,-Show-MagicMirror-Modules) <=**

## [khassel](https://github.com/khassel)'s [Docker Image](https://hub.docker.com/r/karsten13/mmpm/)

For information about and instructions for the community created Docker image, please refer to https://gitlab.com/khassel/mmpm

**Installation Notes:**

Obviously, MagicMirror is required as well. If you do not have it installed, head over to [Magic Mirror](https://github.com/MichMich/MagicMirror)'s home page for instructions. Additionally, you can use `mmpm install --magicmirror` to install `MagicMirror` from the CLI.
