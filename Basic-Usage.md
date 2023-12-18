### Overview
MMPM is modeled after the `apt` command line interface, and contains many analogous subcommands.

### version
Display MMPM's version:

```sh
mmpm version
```

#### update
Initialize the Package List and check for updates (similar to `apt update`)

```sh
mmpm update
```

### upgrade
Upgrade any packages/applications which have upgrades available

```sh
mmpm upgrade
```

### search
Search for keywords or categories 
```sh
mmpm search sports
```

### install/remove
Install/remove a MagicMirror Package:

```sh
mmpm install -y MMM-mmpm
mmpm remove -y MMM-mmpm
```

### list
List packages or categories

```sh
mmpm list --installed        # currently installed packages
mmpm list --all              # list all packages
mmpm list --categories       # list all package categories
mmpm list --upgradable       # list packages/applications which have available upgrades
```

### show
Display extra detail about the package your interested in:

```sh
mmpm show MMM-mmpm
```

Get details from the repository:
```sh
mmpm show --remote MMM-mmpm
```

### ui
Install/Remove the MMPM UI (`pm2` is required):

```sh
mmpm ui install -y
mmpm ui remove -y
```

### mm-ctl
Requires `MMM-mmpm` be installed:

```sh
mmpm mm-ctl --status          # lists all active modules in MagicMirror
mmpm mm-ctl --hide 4          # hides the module based on it's key shown in status (the example here is key '4')
mmpm mm-ctl --show 4          # similar to '--hide'
mmpm mm-ctl --start           # starts MagicMirror
mmpm mm-ctl --stop            # stops MagicMirror
mmpm mm-ctl --restart         # restarts MagicMirror
```

### env
Dump the current MMPM Environment settings

```sh
mmpm env
```

### open
Edit configuration files and open web applications

```sh
mmpm open --env              # open the MMPM env configuration file
mmpm open --config           # open the MagicMirror config.js
mmpm open --css              # open the MagicMirror custom.css
mmpm open --ui               # open the MMPM UI
mmpm open --mm-wiki          # open the MagicMirror wiki page
mmpm open --mmpm-wiki        # open the MMPM wiki page
mmpm open --magicmirror      # open MagicMirorr
```

### guided-setup
Interactive setup of MMPM

```sh
mmpm guided-setup
```

### mm-pkg
Add Custom Packages to your local database. See [Custom Packages](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Custom-Packages) for more details.


### logs
Display MMPM logs to stdout:

```sh
mmpm logs
mmpm logs --tail    # to tail the logs and follow them live
```

### completion
See [Tab Completion](https://github.com/Bee-Mar/mmpm/wiki/MMPM-CLI-Tab-Completion-Setup) for more details.


### db
Display information about the database

```sh
mmpm db --info    # display metadata including when the database was last updated
mmpm db --dump    # dump the entire database to stdout in JSON format
```