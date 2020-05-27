## System Dependencies

| Name        | Installation Command           |
| ----------- | ------------------------------ |
| `python3`   | `sudo apt install python3 -y`     |
| `pip3`      | `sudo apt install python3-pip -y` |
| `nginx`   | `sudo apt install nginx-full -y`     |
| `curl`      | `sudo apt install curl -y` |
| `nodejs`   | `curl -sL https://deb.nodesource.com/setup_10.x \| sudo -E bash -`     |
| `npm`      | (comes bundled with `nodejs`) |

<i>The dependencies will be automatically installed for you, but your are welcome to install them in advance<i>

## Linux Distros

- Currently, the installation process is working under the assumption MagicMirror will be running on Raspbian, or some other Debian based distro. I'm planning on modifying the installation process soon to account for other distributions.

## TLDR; Gimme the one-liner for the full install

```sh
$ git clone https://github.com/Bee-Mar/mmpm.git && \
      cd mmpm && \
      make && \
      echo "export PATH=$PATH:$HOME/.local/bin" >> $HOME/.bashrc && \
      source ~/.bashrc
```

## [khassel](https://github.com/khassel)'s Docker Image

For information about and instructions for the community created Docker image, please refer to https://gitlab.com/khassel/mmpm

## The Full Monty (CLI & GUI)

- **First:** Stop any running `nginx` services, such as PiHole
- Next, clone the repo, `cd` into the `mmpm` directory, and run `make`
- The installation process may take about 5-10 minutes, depending on how long each of the Python3 packages take to build
```sh
$ git clone https://github.com/Bee-Mar/mmpm.git && cd mmpm && make
```

## Just the CLI

- Clone the repo, `cd` into the `mmpm` directory, and run `make cli`

- The installation process may take about 5-10 minutes, depending on how long each of the Python3 packages take to build

```sh
$ git clone https://github.com/Bee-Mar/mmpm.git && cd mmpm && make cli
```

## Just the GUI

- **Installing the GUI without the CLI will not work**. The GUI relies on the CLI to operate

## Requirements
- `$HOME/.local/bin` must be in your `$PATH` to execute any of the `mmpm` commands described in the [MMPM Command Line Options](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Command-Line-Options) section. If you're unsure how to check your $PATH, see below.

```sh
# check if $HOME/.local/bin is in $PATH
$ echo $PATH | grep -o "$HOME/.local/bin" # if any text is returned from this, then it means you're all set

# only run this if nothing is returned
$ echo "export PATH=$PATH:$HOME/.local/bin" >> ~/.bashrc

# check for python3 installation
$ which python3       # if a file path is returned, you have it installed

# check for the installation of pip3
$ which pip3          # if a file path is returned, you have it installed
```

**Installation Notes:**

- Obviously, MagicMirror is required as well. If you do not have it installed, head over to [Magic Mirror](https://github.com/MichMich/MagicMirror)'s home page for instructions. Additionally, you can use `mmpm -M` to install `MagicMirror` from the CLI.

- After executing `make` within the cloned repository, you may remove the folder for `mmpm`, since the executable will now be part of your `$PATH`.

## Python3 Module Installation Issues

- If any of the required Python3 modules fail to install initially, you can attempt to install them
from the `apt` repository using the commands below. This should be a last resort, if any of them fail to install using `pip`.

```sh
$ sudo apt install python3-bs4 python3-colorama python3-tabulate -y
```