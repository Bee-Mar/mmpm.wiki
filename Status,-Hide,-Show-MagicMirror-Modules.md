Enabling the hide/show and status of MagicMirror modules feature requires the installation of the MMPM MagicMirror module and an active connection between MMPM and MagicMirror.

### Make sure the value set for the `MMPM_MAGICMIRROR_URI` is correct

You can check your current configuration in the CLI by running `mmpm env`, or in the Control Center of the GUI within the "Environment" section.

See the definitions of the [MMPM Environment Variables](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Environment-Variables)

`MMPM_MAGICMIRROR_URI` should be set to the IP address of the device hosting MagicMirror (which should also be the same device you installed MMPM on). _Do not leave this set to the default value_  `http://localhost:8080`. You can see an example below:

```json
{
  "MMPM_MAGICMIRROR_ROOT": "/home/pi/MagicMirror",
  "MMPM_MAGICMIRROR_URI": "http://192.168.0.192:8080",
  "MMPM_MAGICMIRROR_PM2_PROCESS_NAME": "",
  "MMPM_MAGICMIRROR_DOCKER_COMPOSE_FILE": "",
  "MMPM_IS_DOCKER_IMAGE": false
}
```

The environment variables can be edited in the CLI using `mmpm open --env`, or in the Config Editor of the GUI. If you are editing the variables in the GUI, you should refresh the page afterwards.

### Install the MMPM MagicMirror Module

The MMPM MagicMirror module must be installed for MMPM to retrieve information about active modules.

You can install it through the CLI using `mmpm install MMM-mmpm` or through the Control Center tab of the GUI. The button to install the MMPM module is located on the bottom of the middle panel.

Once the MMPM MagicMirror module is installed, you will need to add it to the modules array in `config/config.js`, which can be edited through the CLI using `mmpm open --config`, or in the Config Editor tab of the GUI. You can see an example of the MMPM module added to the modules array below.

```js

  modules - [
    {
      module: "alert"
    },
     // ... other modules in the array
     // ... more modules
     // now add the MMPM module
    {
      module: "MMM-mmpm"
    }
]
```

### Make sure the MagicMirror `ipWhitelist` is correct

The `ipWhitelist` within `config/config.js` should either be an empty array or contain the specific IP address of the devices you want to connect. You can see an example below of valid configurations.

##### Easiest configuration
```js
var config = {
    // other stuff above
    ipWhitelist: [], // this will allow all IP addresses to connect, and is the easiest method
    // ... more of the config.js below
```

##### Alternative configuration
```js
var config = {
    // other stuff above
    ipWhitelist: [
      // other addresses you have in the array
      "192.168.0.15" // assuming the IP of your device is 192.168.0.15, this will allow only the specific device
    ], 
    // ... more of the config.js below
```

### You May Need to Open MagicMirror in your Browser

After following all the above steps, if you do not see the Active Modules in the Control Center, or `mmpm mm-ctl --status` does not display them, you may need to open your browser to the `MMPM_MAGICMIRROR_URI`. 