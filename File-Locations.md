## MagicMirror Snapshots

For the curious, the `MagicMirror-modules-snapshot.json` file is stored in `~/.config/mmpm`

This JSON file contains all the retrieved MagicMirror module data. `MMPM` takes snapshots of the [MagicMirror 3rd Party Modules](https://github.com/MichMich/MagicMirror/wiki/3rd-Party-Modules) every six hours, unless you force a refresh manually (see command line options for instructions).

The refresh process does not run in the background. If a command utilizing the snapshot data is issued, and the snapshot is more than 24 hours hours old, a new one is taken.

Manually editing this file is strongly discouraged.

## External Module Sources

The external sources are saved in a file named `mmpm-external-sources.json`, also in `~/.config/mmpm`.

As before, manually editing this file is strongly discouraged.

## Log Files

- During execution of the CLI, and GUI, log files are written in `~/.config/mmpm/log`
- Please reference any details found in these files prior to creating a GitHub issue

### `mmpm-cli-interface.log`

- This log file contains details captured during the execution of commands invoked by the CLI
- The GUI also makes use of the commands found in the CLI, so errors during API execution will be
  recorded here as well

### `mmpm-gunicorn-access.log` and `mmpm-gunicorn-error.log`

- Gunicorn is the server responsible for running the web interface, which is then proxied by
  `nginx`
- Any errors encountered by the server will be recorded in the `mmpm-gunicorn-error.log`
- Any record of requests made (ie. `GET`, `POST`, `DELETE`, etc) will be recorded in the
  `mmpm-gunicorn-access.log`
- NGINX errors will be recorded in its own set of log files, commonly found in `/var/log/nginx`,
  some of which may be duplicate information found in the Gunicorn log files.
 