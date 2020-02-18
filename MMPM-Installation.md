## System Dependencies

| Name        | Installation Command           |
| ----------- | ------------------------------ |
| `python3`   | `sudo apt install python3 -y`     |
| `pip3`      | `sudo apt install python3-pip -y` |

## TLDR; Gimme the one-liner

```sh
$ sudo apt install python3 python3-pip -y && \
      git clone https://github.com/Bee-Mar/mmpm.git && \
      cd mmpm && \
      make && \
      echo "export PATH=$PATH:$HOME/.local/bin" >> $HOME/.bashrc && \
      source ~/.bashrc
```

## Explanation
Clone this repository anywhere you like (I prefer `$HOME/Downloads`), change into the `mmpm` directory, and execute `make` from a terminal. The required Python3 packages will be installed, and the command line program will be placed in `$HOME/.local/bin`. Assuming `$HOME/.local/bin` is already part of your `$PATH`, you'll be able to execute any of the `mmpm` commands described in the "Overview of Commands" section. If you're not sure if `$HOME/.local/bin` is part of your `$PATH` variable, see below:

```sh
# check if $HOME/.local/bin is in $PATH
$ echo $PATH | grep -o "$HOME/.local/bin" # if any text is returned from this, then it means you're all set

# only run this if nothing is returned
$ echo "export PATH=$PATH:$HOME/.local/bin" >> ~/.bashrc
```

```sh
# check for python3 installation
$ which python3       # if a file path is returned, you have it installed

# check for the installation of pip3
$ which pip3          # if a file path is returned, you have it installed

# execute inside the mmpm cloned repository
$ make
```

**Full Installation:**

```sh
$ sudo apt install python3 python3-pip -y
$ git clone https://github.com/Bee-Mar/mmpm.git && cd mmpm && make
```

Obviously, MagicMirror is required as well. If you do not have it installed, head over to [Magic Mirror](https://github.com/MichMich/MagicMirror)'s home page for instructions. I intend to add an option to install MagicMirror from `mmpm` in the future.

After executing `make install` within the cloned repository, you may remove the folder for `mmpm`, since the executable will now be part of your `$PATH`.

## Python3 Module Installation Issues

If any of the required Python3 modules fail to install initially, you can attempt to install them
from the `apt` repository using the commands below. Note, they have intentionally been broken into
separate commands because it is recommended you first try to install the modules using `pip3`. The
reason for this is the `pip3` versions are almost always more recent than the ones available in
`apt`. This should be a last resort, if any of them fail to install initially.

```sh
$ sudo apt install python3-bs4 -y
$ sudo apt install python3-colorama -y
$ sudo apt install python3-tabulate -y
```