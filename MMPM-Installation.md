## MMPM CLI and GUI Requirements

Python `>= 3.7` is a hard dependency. Reference [this article](https://phoenixnap.com/kb/how-to-install-python-3-ubuntu) from PhoenixNAP for instructions on upgrading your Python3 version, if needed.

| Dependecy | Ubuntu/Debian/Raspbian Installation             | Arch Linux Installation         |
|-----------|-------------------------------------------------|---------------------------------|
| `pip3`    | `sudo apt install python3-pip -y`               | `sudo pacman -S python-pip`     |
| `nginx`   | `sudo apt install nginx-full -y`                | `sudo pacman -S nginx-mainline` |
| `curl`    | `sudo apt install curl -y`                      | `sudo pacman -S curl`           |
| `nodejs`  | `curl -sL https://deb.nodesource.com/setup_10.x \| sudo -E bash -` | `curl -sL https://deb.nodesource.com/setup_10.x \| sudo -E bash -` |

NodeJS >= 10 works as well. The instructions above show how to install version 10, but you can substitute it for any other version greater than 10.


## TLDR; How do I install it?

``` sh
$ pip3 install --upgrade --no-cache-dir mmpm
$ mmpm install --gui # optional, installs the MMPM web interface
$ mmpm install --as-module  # required if you want to hide/show MagicMirror modules
```

These are optional:
```sh
$ mmpm --migrate # if you previously installed MMPM 1.x
$ mmpm install --autocomplete # installs the CLI auto-completion feature
```

**=> Next, configure the [MMPM Environment Variables](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Environment-Variables), then the [hide/show modules feature](https://github.com/Bee-Mar/mmpm/wiki/Status,-Hide,-Show-MagicMirror-Modules) <=**

## [khassel](https://github.com/khassel)'s [Docker Image](https://hub.docker.com/r/karsten13/mmpm/)

For information about and instructions for the community created Docker image, please refer to https://gitlab.com/khassel/mmpm

## Installation Notes

Obviously, MagicMirror is required as well. If you do not have it installed, head over to [Magic Mirror](https://github.com/MichMich/MagicMirror)'s home page for instructions. 

Additionally, you can use `mmpm install --magicmirror` to install `MagicMirror` from the CLI.
