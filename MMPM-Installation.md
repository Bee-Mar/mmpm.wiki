## MMPM CLI and GUI Dependencies

Python `>= 3.7` is a hard dependency. If your Python3 version is less than 3.7, see [this article](https://phoenixnap.com/kb/how-to-install-python-3-ubuntu) for instructions on upgrading.

| Dependecy | Ubuntu/Debian/Raspbian Installation             | Arch Linux Installation         |
|-----------|-------------------------------------------------|---------------------------------|
| `libffi`  | `sudo apt install -y libffi-dev`                | `sudo pacman -S python-pip`     |
| `nginx`   | `sudo apt install -y nginx-full`                | `sudo pacman -S nginx-mainline` |

## How do I install it?

If you'd like to install MMPM within a `virtualenv`, or use `pipx`, [read this](https://github.com/Bee-Mar/mmpm/wiki/Installing-MMPM-Within-Isolated-Environments). Otherwise, follow the instructions below.

``` sh
$ python3 -m pip install --upgrade --no-cache-dir mmpm

```
### Enabling features and configuring environment variables

#### You can use the `--guided-setup` option
```sh
$ mmpm --guided-setup
```

#### Or manually enable the features yourself
```sh
$ mmpm --migrate # if you previously created "External Module Sources" in MMPM version 1.x
$ mmpm install --gui # installs the MMPM web interface
$ mmpm install --as-module  # required if you want to hide/show MagicMirror modules
$ mmpm install --autocomplete # installs the CLI auto-completion feature
```

### Please read the following Wiki pages regardless
- Configure the [MMPM Environment Variables](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Environment-Variables)
- Setting up the [hide/show modules feature](https://github.com/Bee-Mar/mmpm/wiki/Status,-Hide,-Show-MagicMirror-Modules)