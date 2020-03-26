# MagicMirror Snapshots

For the curious, the `MagicMirror-modules-snapshot.json` file is stored in `~/.config/mmpm`

This JSON file contains all the retrieved MagicMirror module data. `mmpm` takes snapshots of the [MagicMirror 3rd Party Modules](https://github.com/MichMich/MagicMirror/wiki/3rd-Party-Modules) every six hours, unless you force a refresh manually.

However, this is not a process that runs in the background. If a command utilizing the snapshot data is issued, and the snapshot is more than six hours old, a new one is taken.

Manually editing this file is strongly discouraged.


# External Module Sources

The external sources are saved in a file named `mmpm-external-sources.json`, again in `~/.config/mmpm`.

As before, manually editing this file is strongly discouraged.
 