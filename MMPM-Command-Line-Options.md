## `-h` or `--help`

Displays the help message.

```sh
$ mmpm -h

# Long form
$ mmpm --help
```

## `-u` or `--update`

This command line option takes no additional arguments. The master branches of all currently installed modules are queried to determine if any new commits have been made, and returns a message indicating which modules have available updates.

Example usage:

```sh
$ mmpm -u

# Long form
$ mmpm --update
```

## `-U` or `--upgrade`

This command line option may take one or more additional arguments. If no arguments are provided, **all** modules that have available updates will be upgraded. You may however upgrade specific modules by supplying the name of those modules as additional argument(s).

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

This command line option takes no additional arguments. The version available on the GitHub repo is
checked against the one currently installed. If there is a newer version available, the user is
prompted to install the newest version. If accepted, the repository is cloned, and the installation
process is executed for the user.

```sh
$ mmpm -e

# Long form
$ mmpm --enhance-mmpm
```

## `-a` or `--all`

This command line option takes no arguments, and displays the category, title, repository link, author, and description of each module currently available. For any field that does not have valid information, a string of `N/A` is displayed.

Example usage:

```sh
# to view every single module available

$ mmpm -a

# Long form
$ mmpm --all
```

## `-f` or `--force-refresh`

This comamnd line option takes no arguments, and retrieves a new snapshot of the [MagicMirror 3rd Party Modules](https://github.com/MichMich/MagicMirror/wiki/3rd-Party-Modules). Once the new snapshot is retrieved, the function associated with displaying the snapshot details is called, and the timestamp and module count is displayed to the user.

```sh
$ mmpm -f

# Long form
$ mmpm --force-refresh
```

## `-c` or `--categories`

This command line option takes no arguments, and lists all category names found on [MagicMirror 3rd Party Modules](https://github.com/MichMich/MagicMirror/wiki/3rd-Party-Modules).

```sh
$ mmpm -c

# Long form
$ mmpm --categories
```

## `-s` or `--search`

This command line option requires at least one argument. Without reading this section, the search functionality may seem slightly odd when first used. However, the actions are intentional.

When a query is entered, first, an attempt to match the query to a category name is made. The search in this instance is case-sensitive. If no category name matches the query **exactly**, the search becomes non-case-sensitive, and attempts to match text within the _title_, _author_, or _description_ are made. If any one of those fields contains matching text, that module is returned as a search result. For any search query that contains more than one word, surround the text in quotation marks. This was done intentionally to prevent bombarding the user with large numbers of search results.

When searching for a category name that is lengthy, it is best to list the categories using `mmpm -c` first, then copy and paste the **exact** category name into terminal. See the examples below:

Example usage:

```sh
# this search will return all modules within the "Finance" category
$ mmpm -s Finance

# however, this search will return only modules that contain the term "finance" within the title, author, or description
# which may return far fewer results than anticipated
$ mmpm -s finance

# when searching for modules within a category with a lengthy category name
$ mmpm -s "Utility / IOT / 3rd Party / Integration"

# searching for modules that contain the term "facial recognition"
$ mmpm -s "facial recognition"

# this will return the same results as the previous example
$ mmpm --search "FACIAL RECOGNITION"
```

## `-d` or `--snapshot-details`

This command line option takes no arguments, and displays the details of the most recent MagicMirror 3rd Party Modules snapshot. The snapshot may be forcibly refreshed by executing `mmpm -f` or `mmpm --force-refresh` (see above).

```sh
$ mmpm -d

# Long form
$ mmpm --snapshot-details
```

## `-i` or `--install`

This command line option requires at least one argument. The spelling of the modules is case-sensitive, and each of the module names must be separated by at least one space. If any module name(s) contain a space, surround the name of the module in quotation marks.

```sh
# install a single package
$ mmpm -i MMM-Facial-Recognition

# or install multiple packages at once
$ mmpm -i MMM-Simple-Swiper MMM-pages MMM-soccer

# Long form
$ mmpm --install MMM-Facial-Recognition
$ mmpm --install MMM-Simple-Swiper MMM-pages MMM-soccer
```

Following the installation, there may be additional manual steps required. For example, resolving package version conflicts, running make within the module directory, etc. In the future, I plan on doing my best to automate the entire process, but again, baby steps.

## `-r` or `--remove`

This command line option requires at least one argument, but may take more than one. The directories associated with the specified modules are removed from the `~/MagicMirror/modules` directory.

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

This command line option takes no arguments, and lists all the modules you currently have installed within the `~/MagicMirror/modules` directory.

```sh
$ mmpm -l

# Long form
$ mmpm --list-installed
```

## `-M` or `--magicmirrror`

This option will execute the MagicMirror installer found on MagicMirror's GitHub page. It does not take any additional arguments.

```sh
$ mmpm -M

# Long form
$ mmpm --magicmirror
```