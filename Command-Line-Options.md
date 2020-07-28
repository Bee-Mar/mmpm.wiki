# MMPM Subcommands

### `--migrate`

Prior to MMPM version 2.01, "External Module Sources" was the database key for the packages manually added to your local database. In version 2.01, the key has been changed to "External Packages". In order to retain the data, the old version needs to be migrated. This only needs to be done once, but if you execute it multiple times, no harm will be done.

This will rename the key, and the file in which the "External Module Sources" were previously stored in.

```sh
$ mmpm --migrate
```

### `--version` / `-v`

Display the version number of MMPM

```sh
$ mmpm --version
```

### `--help` / `-h`

Display the help message for MMPM

```sh
$ mmpm -h
```

# `search`

Search for packages based on a single search term that may be enclosed within quotations, ie. `mmpm
search news`, or `mmpm search 'Development / Core MagicMirror'`. The available `search` subcommand
options may be combined for more precise filtering.

### `--title-only` / `-t`

Only displays the titles of the matching packages

```sh
$ mmpm search --title-only space # search for term in the title or description
$ mmpm search -t "Utility / IOT / 3rd Party / Integration" # search by category name
```

### `--case-sensitive` / `-c`

By default, search is not case-sensitive. By using the `-c` option, the search-term casing is retained.

```sh
$ mmpm search -c "Transport / Travel"
```

### `--exclude-local` / `-e`

The `-e` option excludes locally installed packages from search results.

```sh
$ mmpm search --exclude-local soccer
$ mmpm search -e "Voice Control" # all packages in the Voice Control category that aren't installed
```

# `install`

Install MagicMirror packages, the MagicMirror application itself, the MMPM GUI, or the MMPM
MagicMirror module.

```sh
$ mmpm install MMM-Instagram2020 -y

# You may also make use of command substitution
$ mmpm install $(mmpm search -te news) -y
```

### `--yes` / `-y`

MMPM will prompt you to confirm the installation of MagicMirror packages. If `-y` is supplied as an
option, you will not be prompted for a response. `--yes` may be used only when installing MagicMirror
packages.

### `--magicmirror`

Install the MagicMirror application. This command calls the installation script
found [here](https://raw.githubusercontent.com/sdetweil/MagicMirror_scripts/master/raspberry.sh).

```sh
$ mmpm install --magicmirror
```


### `--autocomplete`

Install the tab-completion feature of the MMPM CLI. Your shell will be detected, and the appropriate
options will be added to your shell configuration file. This feature works with `bash`, `zsh`,
`fish`, and `tcsh`

```sh
$ mmpm install --autocomplete
```

Once executed, you will need to source your shell configuration to enable the autocompletion feature

### `--gui`

The MMPM GUI can be installed using this subcommand. The installation process requires `sudo`
permissions, and you will be prompted beforehand. The installation process involves copying NGINX,
SystemD, and static JavaScript files into directories within `/etc` and `/var`, as well as
initializing MMPM daemons.

```sh
$ mmpm install --gui
```

### `--as-module`

In order to hide/show MagicMirror modules with MMPM, the MMPM MagicMirror module needs to be placed
in your MagicMirror `modules` directory. This command option will do that for you by copying
embedded files to their correct locations.

```sh
$ mmpm install --as-module
```

Once this command is executed, you'll need to add `{ module: "mmpm" }` to your MagicMirror's
`modules` array in `config.js`, then restart MagicMirror

# `remove`

Remove locally installed MagicMirror modules, or the MMPM GUI.

```sh
$ mmpm remove -y MMM-ISS

# command substitution is also usable here
$ mmpm remove -y $(mmpm list -it) # to purge all installed modules
```

### `--yes` / `-y`

MMPM will prompt you to confirm the removal of MagicMirror packages. If `-y` is supplied as an
option, you will not be prompted for a response.

### `--gui`

Remove the MMPM GUI, all MMPM daemons, and configuration files associated with the web interface.

```sh
$ mmpm remove --gui
```

# `update`

Check for upgrades available for each of the installed packages, MagicMirror, and MMPM itself. This
subcommand takes no arguments

```sh
$ mmpm update
```

# `upgrade`

Upgrade packages/applications that have available upgrades. If no upgrades are available, then
nothing is executed. You may also supply the specific name of a package/application to upgrade.

```sh
$ mmpm upgrade -y # upgrade all packages/applications
$ mmpm upgrade -y MMM-Gestures # upgrade only the MMM-Gestures package
```

### `--yes` / `-y`

MMPM will prompt you to confirm the upgrade of MagicMirror packages. If `-y` is supplied as an
option, you will not be prompted for a response.

# `db`

Refresh the database, show basic information about the number of modules, categories, and expiration
date of the current data, and dump the database as formatted JSON.

### `--refresh` / `-r`

By default, MMPM will retrieve new data every 24 hours. By using the `--refresh` option, you can
retrieve updated data on demand.

```sh
$ mmpm db -r # retrieves new list of 3rd Party modules from the MagicMirror wiki
```

### `--details` / `-d`

Display when the database was last updated, when the database will be updated again, the number of
package categories, and total number of packages available (excluding MMPM)

```sh
$ mmpm db -d
```

### `--dump`

Pretty print the MMPM/MagicMirror database in JSON format to your console

```sh
$ mmpm db --dump
```

# `list`

List available packages, installed packages, packages that have available upgrades, and the URI of the MMPM GUI (if installed)

### `--all` / `-a`

List all available packages in the MMPM/MagicMirror marketplace. Can be used with `-t`

```sh
$ mmpm list --all
$ mmpm list -at
```

### `--exclude-local` / `-e`

List all available packages in the MMPM/MagicMirror marketplace, excluding locally installed
packages. Can be combined with `-t` to show the title only

```sh
$ mmpm list -e
$ mmpm list -et
```

### `--installed` / `-i`

List all installed packages. Can be combined with `-t` to show the title only

```sh
$ mmpm list -i
$ mmpm list -it
```

### `--categories` / `-c`

List all module category names. Can be combined with `-t` to show the title only

```sh
$ mmpm list -c
$ mmpm list -ct
```

### `--title-only` / `-t`

Display the title only of packages. Used in combination with `-i`, `-a`, `-e`, and/or `-c`

### `--gui-url`  / `-g`

Display the address of the MMPM GUI

```sh
$ mmpm list --gui-url
```

### `--upgradeable`

List which packages/applications have upgrades available. Run `mmpm update` beforehand to ensure the
output is up to date (patterned after `apt update`)

```sh
$ mmpm list --upgradeaable
```

# `open`

Used to open MagicMirror, MagicMirror/MMPM configuration files, useful links like the MagicMirror Wiki and MMPM Wiki, or the MMPM GUI

### `--config`

Open the MagicMirror `config.js` in your default editor. If your `$EDITOR` environment variable is
set, this will be used. Otherwise, `nano` is tried, and if not, the system `edit` command is called.

```sh
$ mmpm open --config
```

### `--css`

Open the MagicMirror `custom.css` in your default editor. If your `$EDITOR` environment variable is
set, this will be used. Otherwise, `nano` is tried, and if not, the system `edit` command is called.

```sh
$ mmpm open --css
```

### `--gui`

Launch the MMPM GUI in the default browser MMPM is running on. If the display is not accessible,
this will fail

```sh
$ mmpm open --gui
```

### `--magicmirror`

Launch MagicMirror in the default browser MMPM is running on. If the display is not accessible, this
will fail

```sh
$ mmpm open --magicmirror
```

### `--mm-wiki`

Launch the MagicMirror Wiki in the default browser MMPM is running on. If the display is not
accessible, this will fail

```sh
$ mmpm open --mm-wiki
```

### `--mmpm-wiki`

Launch the MMPM Wiki in the default browser MMPM is running on. If the display is not
accessible, this will fail

```sh
$ mmpm open --mmpm-wiki
```

### `--env`

Open the MMPM `mmpm-env.json` environment variables file in your default editor. If your `$EDITOR` environment variable is
set, this will be used. Otherwise, `nano` is tried, and if not, the system `edit` command is called.

```sh
$ mmpm open --env
```

# `show`

Similar to `apt show`, `mmpm show` will display basic information about package(s) provided as
arguments.

```sh
$ mmpm show MMM-NFL MMM-NHL

# command substitution works here as well
$ mmpm show $(mmpm search -et news)
```

### `--remote` / `-r`

To show details about the number of issues, forks, stars, etc, use the `-r` option. This requests
data from the appropriate remote API associated with the package.

**NOTE**: GitHub's API is rate limited, and this will fail if too many requests are made in a given
timespan

```sh
$ mmpm show --remote MMM-ScottishPremierLeague MMM-MyStandings
```

# `add-ext-pkg`

See [MMPM External Packages](https://github.com/Bee-Mar/mmpm/wiki/MMPM-External-Packages) for more details.

Add private or public packages to your local database not found in the [MagicMirror 3rd Party Wiki](https://github.com/MichMich/MagicMirror/wiki/3rd-Party-Modules).

If no arguments are provided, you will be prompted for the required information.

```sh
# if you would like to fill the information via prompts
$ mmpm add-ext-pkg
```

Providing the title, author, repository, and/or description you command line option.

```sh
# to populate the package in a single command
$ mmpm add-ext-pkg \
  -t "MMM-Rick-Roll" \
  -a "Rick Astley" \
  -r "https://github.com/RickAstley/MMM-Rick-Roll" \
  -d "Never gonna give you up, never gonna let you down"
```

You can add private repositories and specific branches, note the `--repo` argument.

```sh

$ mmpm add-ext-pkg \
  --title "MMM-Rick-Roll" \
  --author "Rick Astley" \
  --repo "git@github.com:RickAstley/MMM-Rick-Roll -b develop" \
  --desc "Never gonna give you up, never gonna let you down"

```

After adding the External Package, it will be found in your database under the "External Packages" category. From here, you can install it like any other MagicMirror package.

```sh
# then install
$ mmpm install MMM-Rick-Roll -y
```

### `--title` / `-t`

The title of the External Package

### `--author` / `-a`

The author of the External Package

### `--repo` / `-r`

The repository of the External Package

### `--desc` / `-d`

### `--remove`

Remove the external package from the database. This is patterned after `apt add-apt-repository
--remove`. If you have installed the package, use `mmpm remove` to uninstall the package prior to
removing it from the database.

```sh
$ mmpm add-ext-pkg --remove MMM-Rick-Roll -y
```

### `--yes` / `-y`

Only used when removing an External Package from the database.

MMPM will prompt you to confirm the removal of the External Package. If `-y` is supplied as an
option, you will not be prompted for a response.

# `log`

Display the MMPM log files.

### `--cli` / `-c`

Display only the MMPM CLI log files

```sh
$ mmpm log --cli
```

### `--gui` / `-g`

Display only the MMPM GUI log files

```sh
$ mmpm log --gui
```

### `--tail` / `-t`

Display the log files in real time. This works with `--cli` and `--gui`. If no additional option is
given, both the CLI and GUI log files are displayed.

```sh
$ mmpm log --tail # displays the CLI and GUI logs in real time
$ mmpm log --tail --cli # displays only the CLI log files in real time
$ mmpm log --tail --gui # displays only the GUI log files in real time
```

### `--zip`

Compress the log files into a single ZIP archive and place the file in your current directory.
This is useful when creating an issue on the MMPM GitHub page. No additional arguments are accepted.

```sh
$ mmpm log --zip
```

# `mm-ctl`

Check which modules are currently active, visible, or hidden. Modules may be hidden/shown through
the `mm-ctl` subcommand, and MagicMirror may be started, stopped, or restarted. Additionally, the
screen of the RaspberryPi may be rotated.

**NOTE**: For the `--status`, `--hide` and `--show` options to work, the MMPM MagicMirror module **_must_** be
installed. This can be done through `mmpm install --as-module`.

### `--status`

Display active modules and their hidden/visible status

```sh
$ mmpm mm-ctl --status
```

### `--hide`

Hide module(s) based on their name. If the module is already hidden, nothing will happen.

```sh
$ mmpm mm-ctl --hide compliments clock
```

### `--show`

Make module(s) visible based on their name. If the module is already visible, nothing will happen.

```sh
$ mmpm mm-ctl --show compliments clock
```

### `--start`

Start MagicMirror

The execution of this command varies depending on the value of the following environment variable names:

- `MMPM_MAGICMIRROR_PM2_PROCESS_NAME`
- `MMPM_MAGICMIRROR_DOCKER_COMPOSE_FILE`

See the MMPM Environment Variables page for details.

```sh
$ mmpm mm-ctl --start
```

### `--stop`

Stop MagicMirror

The execution of this command varies depending on the value of the following environment variable names:

- `MMPM_MAGICMIRROR_PM2_PROCESS_NAME`
- `MMPM_MAGICMIRROR_DOCKER_COMPOSE_FILE`

See the MMPM Environment Variables page for details.

```sh
$ mmpm mm-ctl --stop
```

### `--rotate`

**NOTE**: Currently, RaspberryPi 3 is the only device supported. More devices may be added later.

This option takes one of four possible values, `0`, `90`, `180`, or `270`

These values are not relative to the current rotation, but instead relative to the initial, normal
configuration. Once executed, you will have to restart your RaspberryPi for the changes to take
effect.

```sh
$ mmpm mm-ctl --rotate 0
$ mmpm mm-ctl --rotate 270
```

# `env`

Execute this subcommand to display the current environment variable settings

See [MMPM Environment Variables for details](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Environment-Variables)

```sh
$ mmpm env
```