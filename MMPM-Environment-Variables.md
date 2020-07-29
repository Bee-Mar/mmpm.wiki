View your current settings by running `mmpm env`, and/or opening the Control Center of the GUI.

Edit the environment variables by running `mmpm open --env`, or using Config Editor of the GUI.

The environment variables are defined in a JSON file named `~/.config/mmpm/mmpm-env.json` to allow for hot-reloading configuration changes in GUI.

### `MMPM_MAGICMIRROR_ROOT`

Set this to the absolute path of the root directory of your MagicMirror
installation, for example: `/home/pi/MagicMirror`

### `MMPM_MAGICMIRROR_URI`

Set this to the IP address of the device hosting MagicMirror, which should also be the device MMPM is installed on, ie. `http://192.168.0.15:8080`. 

**Do not use the default `http://localhost:8080`**

### `MMPM_MAGICMIRROR_PM2_PROCESS_NAME`

If you are using `pm2` to manage MagicMirror, set this to the process name being used. If you are not using `pm2`, leave this as an empty string.

### `MMPM_MAGICMIRROR_DOCKER_COMPOSE_FILE`

If you are using the Docker images of MagicMirror with `docker-compose`, set this to the absolute path of the
`docker-compose.yml` file being used. If you are not using MagicMirror with
`docker-compose`, leave this as an empty string.

### `MMPM_IS_DOCKER_IMAGE`

If you are using the Docker/docker-compose version of MMPM, set this to `true`, otherwise, leave
this `false` as shown in the examples below.

If this is set to `true`, set `MMPM_MAGICMIRROR_DOCKER_COMPOSE_FILE` and
`MMPM_MAGICMIRROR_PM2_PROCESS_NAME` as empty strings.

The MMPM Docker image cannot control MagicMirror through `docker-compose`, `pm2`, or `npm`.

## Example Configurations

- Example Configuration Using docker-compose for Managing MagicMirror

```json
{
  "MMPM_MAGICMIRROR_ROOT": "/home/pi/MagicMirror",
  "MMPM_MAGICMIRROR_URI": "http://192.168.0.15:8080",
  "MMPM_MAGICMIRROR_PM2_PROCESS_NAME": "",
  "MMPM_MAGICMIRROR_DOCKER_COMPOSE_FILE": "/home/pi/docker/magicmirror/docker-compose.yml",
  "MMPM_IS_DOCKER_IMAGE": false
}
```

- Example Configuration Using PM2 for Managing MagicMirror

```json
{
  "MMPM_MAGICMIRROR_ROOT": "/home/pi/MagicMirror",
  "MMPM_MAGICMIRROR_URI": "http://192.168.0.15:8080",
  "MMPM_MAGICMIRROR_PM2_PROCESS_NAME": "MagicMirror",
  "MMPM_MAGICMIRROR_DOCKER_COMPOSE_FILE": "",
  "MMPM_IS_DOCKER_IMAGE": false
}
```

- Example Configuration Using NPM for Managing MagicMirror

```json
{
  "MMPM_MAGICMIRROR_ROOT": "/home/pi/MagicMirror",
  "MMPM_MAGICMIRROR_URI": "http://192.168.0.15:8080",
  "MMPM_MAGICMIRROR_PM2_PROCESS_NAME": "",
  "MMPM_MAGICMIRROR_DOCKER_COMPOSE_FILE": "",
  "MMPM_IS_DOCKER_IMAGE": false
}
```

- Example Configuration Using the MMPM Docker Image

```json
{
  "MMPM_MAGICMIRROR_ROOT": "/home/pi/MagicMirror",
  "MMPM_MAGICMIRROR_URI": "http://192.168.0.15:8080",
  "MMPM_MAGICMIRROR_PM2_PROCESS_NAME": "",
  "MMPM_MAGICMIRROR_DOCKER_COMPOSE_FILE": "",
  "MMPM_IS_DOCKER_IMAGE": true
}
```
