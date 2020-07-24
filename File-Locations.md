Manually editing any of the below files is **STRONGLY** discouraged.

## MagicMirror Modules Database

For the curious, the `MagicMirror-3rd-party-packages-db.json` file is stored in `~/.config/mmpm`

This JSON file contains all the retrieved MagicMirror module data. `MMPM` takes snapshots of the [MagicMirror 3rd Party Modules](https://github.com/MichMich/MagicMirror/wiki/3rd-Party-Modules) every 24 hours, unless you force a refresh manually (see command line options for instructions).

Manually editing this file is **STRONGLY** discouraged.

## External Packages

The External Packages are saved in a file named `mmpm-external-packages.json`, also in `~/.config/mmpm`.

## Log Files

Log data is written to `~/.config/mmpm/log/mmpm-cli-interface.log` for the CLI. NGINX/Gunicorn log
data is written to `/var/log/nginx/mmpm-access.log` and `/var/log/nginx/mmpm-error.log`

### `mmpm-cli-interface.log`

- This log file contains details captured during the execution of commands invoked by the CLI
- The GUI also makes use of the commands found in the CLI, so errors during API execution will be recorded here as well

### `/var/log/nginx/mmpm-access.log` and `/var/log/nginx/mmpm-error.log`

Gunicorn is the server responsible for running the web interface, which is then proxied by NGINX.
Any errors encountered by the server will be recorded in the `mmpm-error.log`. Any record of
requests made (ie. `GET`, `POST`, `DELETE`, etc) will be recorded in the `mmpm-access.log`

