MMPM creates two SystemD services that run at startup.

## `mmpm.service`

This is the Gunicorn daemon responsible for serving the web-application

## `mmpm-webssh.service`

This is the [WebSSH](https://github.com/huashengdun/webssh) daemon allowing users to ssh into their device from the GUI.

## Managing the Daemons

Both of these services can be managed via `systemctl`, using all the typical commands.

```sh
sudo systemctl status mmpm
sudo systemctl stop mmpm
sudo systemctl restart mmpm-webssh
# etc ...
```

The files can be found in `/usr/systemd/system/`