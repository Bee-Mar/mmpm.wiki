If you are controlling your MagicMirror via `pm2`, MMPM will look for a process specifically named `MagicMirror`. The reason for this, is the main installation script used by the community starts the MagicMirror using this process name. Eventually, there will be more flexibility in this setup.

In order to change process name to `MagicMirror`:

(Assuming you're current process is named `mm`)

1) Remove the old pm2 process: `pm2 delete mm`
2) Rename the `mm.sh` script to `MagicMirror.sh`
3) Start the process: `pm2 MagicMirror.sh`
4) Save the state: `pm2 save`
