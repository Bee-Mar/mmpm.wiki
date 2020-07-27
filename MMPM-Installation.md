## System Dependencies

| Name        | Installation Command           |
| ----------- | ------------------------------ |
| `python3`   | `sudo apt install python3 -y`     |
| `pip3`      | `sudo apt install python3-pip -y` |
| `nginx`   | `sudo apt install nginx-full -y`     |
| `curl`      | `sudo apt install curl -y` |
| `nodejs`   | `curl -sL https://deb.nodesource.com/setup_10.x \| sudo -E bash -`     |
| `npm`      | (comes bundled with `nodejs`) |

Python `>= 3.7` is a hard dependency. If you do not have Python3.7 installed, it will fail, and you will receive an error saying there is no package available for your version of Python.

## TLDR; How do I install it?

Using a virtualenv is **STRONGLY** recommended.

The quickstart guide using a virtualenv:

``` sh
$ pip3 install --user virtualenv
$ python3 -m venv ~/.venv
$ echo "export PATH=$PATH:~/.venv/bin" >> ~/.bashrc
$ source ~/.bashrc; source ~/.venv/bin/activate
$ pip3 install mmpm
$ mmpm install --gui # to install the GUI (you will be prompted for sudo permissions)
$ mmpm install --autocomplete # to install the CLI auto-completion feature
$ mmpm install --as-module  # required to hide/show MagicMirror modules
```

The quickstart without a virtualenv:

``` sh
$ pip3 install --user --no-cache-dir mmpm
$ echo "export PATH=$PATH:~/.local/bin >> ~/.bashrc" # you'll need to add ~/.local/bin to your $PATH, if it is not already
$ source ~/.bashrc # only needed if you executed the previous command
$ mmpm install --gui # to install the GUI (you will be prompted for sudo permissions)
$ mmpm install --autocomplete # to install the CLI auto-completion feature
$ mmpm install --as-module  # required to hide/show MagicMirror modules
```

**After MMPM is installed, you should configure the [MMPM Environment Variables](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Environment-Variables)**

## [khassel](https://github.com/khassel)'s [Docker Image](https://hub.docker.com/r/karsten13/mmpm/)

For information about and instructions for the community created Docker image, please refer to https://gitlab.com/khassel/mmpm

**Installation Notes:**

Obviously, MagicMirror is required as well. If you do not have it installed, head over to [Magic Mirror](https://github.com/MichMich/MagicMirror)'s home page for instructions. Additionally, you can use `mmpm install --magicmirror` to install `MagicMirror` from the CLI.
