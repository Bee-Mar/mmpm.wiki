
Similar to Ubuntu PPAs, External Packages let you add additional private or public packages to
your database that are not found in the [MagicMirror 3rd Party Wiki](https://github.com/MichMich/MagicMirror/wiki/3rd-Party-Modules). Once you've added an External Package, you can then install it using the normal installation methods.

All packages available in the Marketplace contain a `title`, `author`, `repository`, and `description`. In order to create an External Package, you'll need to provide this information. This can be done through the CLI using the `add-ext-pkg` subcommand, or in the "External Packages" tab of the GUI.

The options below allow you to build a script to load many External Packages into the
MMPM/MagicMirror database. If you do not supply any options, you will be prompted for the missing
information.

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

You can add private repositories and specific branches. Note the `--repo` argument.

```sh

$ mmpm add-ext-pkg \
  --title "MMM-Rick-Roll" \
  --author "Rick Astley" \
  --repo "git@github.com:RickAstley/MMM-Rick-Roll -b develop" \
  --desc "Never gonna give you up, never gonna let you down"

```

After adding the External Package, it will be found in your database under the "External Packages" category. From here, you can install it like any other MagicMirror package.

```sh
$ mmpm install -y MMM-Rick-Roll
```

If you would like to remove an External Package from your database, supply the `--remove` option to the `add-ext-pkg` subcommand along with the name of the External Package. However, if you have installed the External Package, you should uninstall it first. If you do not uninstall it before removing the External Package from the database, it will no longer be visible as package that can be uninstalled.

The choice for the option names was done in an attempt to mimic much of the `apt-get` CLI.

Removing an External Package:

```sh
mmpm add-ext-pkg --remove MMM-Rick-Roll
```

There is no `-y` option for this combination of commands, so if you have multiple External Packages you would like to remove, you can pipe the `yes` command into the `add-ext-pkg` subcommand.

```sh
$ yes | mmpm add-ext-pkg --remove MMM-SomePackage MMM-AnotherPackage MMM-And-So-On
```
