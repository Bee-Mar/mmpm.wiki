# Log File Locations

- During execution of the CLI, and GUI, log files are written in `~/.config/mmpm/log`
- Please reference any details found in these files prior to creating a GitHub issue

## `mmpm-cli-interface.log`

- This log file contains details captured during the execution of commands invoked by the CLI
- The GUI also makes use of the commands found in the CLI, so errors during API execution will be
  recorded here as well

## `mmpm-gunicorn-access.log` and `mmpm-gunicorn-error.log`

- Gunicorn is the server responsible for running the web interface, which is then proxied by
  `nginx`
- Any errors encountered by the server will be recorded in the `mmpm-gunicorn-error.log`
- Any record of requests made (ie. `GET`, `POST`, `DELETE`, etc) will be recorded in the
  `mmpm-gunicorn-access.log`
- NGINX errors will be recorded in its own set of log files, commonly found in `/var/log/nginx`,
  some of which may contain duplicate information