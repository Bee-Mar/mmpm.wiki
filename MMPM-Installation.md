## MMPM CLI and GUI Dependencies

Python `>= 3.7` is a hard dependency. If your Python3 version is less than 3.7, see [this article](https://phoenixnap.com/kb/how-to-install-python-3-ubuntu) for instructions on upgrading.

| Dependecy | Ubuntu/Debian/Raspbian Installation             | Arch Linux Installation         |
|-----------|-------------------------------------------------|---------------------------------|
| `pip3`    | `sudo apt install -y python3-pip`               | `sudo pacman -S python-pip`     |
| `nginx`   | `sudo apt install -y nginx-full`                | `sudo pacman -S nginx-mainline` |

## How do I install it?

If you'd like to install MMPM within a `virtualenv`, or use `pipx`, [read this](https://github.com/Bee-Mar/mmpm/wiki/Installing-MMPM-Within-Isolated-Environments). Otherwise, follow the instructions below.

``` sh
$ pip3 install --upgrade --no-cache-dir mmpm
$ mmpm --guided-setup # if you would like to use the guided-setup feature
```

### Only use the instructions below if you do not want to use the `--guided-setup`
```sh

# if you previously created "External Module Sources" in MMPM version 1.x
$ mmpm --migrate

# everything below are optional features that can be enabled
$ mmpm install --gui # installs the MMPM web interface
$ mmpm install --as-module  # required if you want to hide/show MagicMirror modules
$ mmpm install --autocomplete # installs the CLI auto-completion feature
```

## Next Steps
- Configure the [MMPM Environment Variables](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Environment-Variables)
- Setting up the [hide/show modules feature](https://github.com/Bee-Mar/mmpm/wiki/Status,-Hide,-Show-MagicMirror-Modules)