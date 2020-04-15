MMPM creates two `systemd` daemon services that run automatically, and restart automatically after restarting your RaspberryPi.

## `mmpm.service`

This is the Gunicorn systemd daemon responsible for serving the web-application

## `mmpm-webssh.service`

This is the [WebSSH](https://github.com/huashengdun/webssh) daemon allowing users to ssh into their device from the web-application

## Managing the Daemons

Both of these services can be managed via `systemctl`, using all the typical commands, and the files can be found in `/usr/systemd/system/`