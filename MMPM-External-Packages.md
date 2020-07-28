
Similar to Ubuntu PPAs, External Packages let you add additional private or public packages to
your database that are not found in the [MagicMirror 3rd Party Wiki](https://github.com/MichMich/MagicMirror/wiki/3rd-Party-Modules). Once you've added an External Package, you can then install it using the normal installation methods.

All packages available in the Marketplace contain a `title`, `author`, `repository`, and `description`. In order to create an External Package, you'll need to provide this information. This can be done through the CLI using the `add-ext-pkg` subcommand, or in the "External Packages" tab of the GUI.

The options below allow you to build a script to load many External Packages into the
MMPM/MagicMirror database. If you do not supply any options, you will be prompted for the missing
information.

```sh
# if you would like to fill the information via prompt
$ mmpm add-ext-pkg

# to populate the package in a single command
$ mmpm add-ext-pkg \
  -t "MMM-Rick-Roll" \
  -a "Rick Astley" \
  -r "https://github.com/RickAstley/MMM-Rick-Roll" \
  -d "Never gonna give you up, never gonna let you down"

# you can add private repositories and specific branches, note the --repo argument
$ mmpm add-ext-pkg \
  --title "MMM-Rick-Roll" \
  --author "Rick Astley" \
  --repo "git@github.com:RickAstley/MMM-Rick-Roll -b develop" \
  --desc "Never gonna give you up, never gonna let you down"

# then install
$ mmpm install MMM-Rick-Roll -y
```