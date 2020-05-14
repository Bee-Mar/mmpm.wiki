## `-h` or `--help`

- Takes no additional arguments
- Displays help message to user

## `-u` or `--update`

- Takes no additional arguments
- Does a `git fetch --dry-run` on **all** currently installed modules
- If new commits have been made to any of the modules, the user is made aware

## `-U` or `--upgrade`

- Takes additional arguments
- You may specify specific names of modules as arguments
- If no arguments are provided, **all** modules that have available updates will be upgraded

Example usage:

```sh
# upgrade every single currently installed module
$ mmpm -U

# upgrade specific modules
$ mmpm -U MMM-Simple-Swiper MMM-pages

# Long form
$ mmpm --upgrade
$ mmpm --upgrade MMM-Simple-Swiper MMM-pages
```

## `-e` or `--enhance-mmpm`

- Takes no additional arguments
- Checks the `MMPM` repository to see if a newer version is available for installation
- If a newer version is found, the user is prompted to upgrade

## `-a` or `--all`

- Takes no additional arguments
- Displays all available MagicMirror modules in table format

## `-f` or `--force-refresh`

- Takes no additional arguments
- Retrieves new snapshot of MagicMirror modules for user to query

## `-c` or `--categories`

- Takes no additional arguments
- Displays all categories of MagicMirror modules, along with count of modules available in each category

## `-s` or `--search`

- Requires at least one addtional argument
- If searching by category name, searches are case-sensitive
- If searching for substring within a module title, author, or description, the search is not case-sensitive

Example usage:

```sh
# this search will return all modules within the "Finance" category
$ mmpm -s Finance

# however, this search will return only modules that contain the term "finance" 
# within the title, author, or description  which may return far fewer
# results than anticipated
$ mmpm -s finance

# when searching for modules within a category with a lengthy category name
$ mmpm -s "Utility / IOT / 3rd Party / Integration"

# searching for modules that contain the term "facial recognition"
$ mmpm -s "facial recognition"

# this will return the same results as the previous example
$ mmpm --search "FACIAL RECOGNITION"
```

## `-d` or `--snapshot-details`

- Takes no additional arguments
- Displays basic details about the most recent MagicMirror modules snapshot

## `-i` or `--install`

- Requires at least one additional argument
- The name of the module(s) to install is case-sensitive
- Since the installation process isn't standardized, no guarantees can be made about success, but it works most of the time
- After installation, the MagicMirror config may need to be edited

```sh
# install a single package
$ mmpm -i MMM-Facial-Recognition

# or install multiple packages at once
$ mmpm -i MMM-Simple-Swiper MMM-pages MMM-soccer

# Long form
$ mmpm --install MMM-Facial-Recognition
$ mmpm --install MMM-Simple-Swiper MMM-pages MMM-soccer
```

## `-r` or `--remove`

- Requires at least one additional argument
- Removes one or more module from user's module directory

```sh
# remove one module at a time
$ mmpm -r MMM-soccer

The following modules were successfully deleted:
MMM-soccer

# or remove multiple modules at once
$ mmpm -r MMM-pages MMM-Simple-Swiper MMM-Facial-Recognition

The following modules were successfully deleted:
MMM-pages MMM-Simple-Swiper MMM-Facial-Recognition

# Long form
$ mmpm -r MMM-soccer
$ mmpm --remove MMM-pages MMM-Simple-Swiper MMM-Facial-Recognition
```

## `-l` or `--list-installed`

- Takes no additional arguments
- Displays all currently installed modules in table format

## `-M` or `--magicmirrror`

- Takes no additional arguments
- Executes the installation script for MagicMirror
- If MagicMirror is currently installed, it checks for updates to the repo

## `-X` or `--add-ext-module-src`

- Takes no additional arguments
- Prompts the user to provide a `Title`, `Author`, `Repository`, and `Description` for an external resource not listed in the MagicMirror 3rd Party Modules
- Each external source must be uniquely named
- The `Repository` ection allows for the user to specify additional target commands, such as cloning a repo then checking out a branch other than the master (see below)
- There is no validation done for the provided `Repository`, so `MMPM` will not be able to handle resulting errors
- This has also been tested with private repositories, and the use of `ssh` keys
- A file named `~/.config/mmpm/mmpm-external-sources.json` will contain any additional resources
- Once added, the external resource can be installed just like any other module
- All external modules will be found under the category of "External Module Sources"

```sh
# with specifying a branch
$ mmpm -X
Register external module source

Title: A Uniquely Named Example External Module
Author: John Doe
Repository: https://github.com/Bee-Mar/mmpm.git -b develop # note this last portion
Description: A short and sweet description

# just a regular repo url
$ mmpm --add-ext-module-source
Register external module source

Title: Another Unique Module Name
Author: Jane Doe
Repository: https://github.com/some-github-user/some-repo.git
Description: Another short and sweet description

# using ssh keys
$ mmpm --add-ext-module-source
Register external module source

Title: Another Unique Module Name
Author: Jane Doe
Repository: git@github.com:some-ssh-keyed-user-user/some-repo.git
Description: Another short and sweet description

```

- The external modules are stored in `~/.config/mmpm/mmpm-external-sources.json`
- This file does not exist by default, and is only created manually by the user, or when first registering an external module
- The format of the file is as follows, if you choose to populate this manually

```js
{
  "External Module Sources": [
    {
      "Title": "<module title>",
      "Repository": "<repo url>",
      "Author": "<author>",
      "Description": "<description>"
    },
    {
      "Title": "<module title>",
      "Repository": "<repo url>",
      "Author": "<author>",
      "Description": "<description>"
    },
    // and so on ...
  ]
}
```

## Removing the External Module Sources

- An external module source can be removed by using `--ext-module-src` flag in conjunction with `-r` or `--remove`
- The `--ext-module-src` must be at the end of the argument(s)
- Each of the external module sources must be unique

```sh
# just one external source
$ mmpm -r "Unique Name" --ext-module-src

# multiple external sources
$ mmpm --remove "Unique Name" "Another Unique Name" --ext-module-src
```

## `-C` or `--magicmirror-config`

- Takes no additional arguments
- Attempts to open your MagicMirror config file using your `$EDITOR`
- If the `$EDITOR` is not set, `nano` is used, and if `nano` is not installed, the `edit` command is used