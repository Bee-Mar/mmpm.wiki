Because MMPM can be installed through `pip`, it can also be removed through `pip`. 

Remove the GUI first, then the CLI:

```sh
$ mmpm remove --gui; pip3 uninstall -y mmpm
```

If you installed MMPM within a virtualenv:

(This is assuming you named your virtualenv `mmpm-venv`, and created it at `~/mmpm-venv`. Replace the path and name as needed.)
```sh

$ source ~/venv/bin/activate
$ mmpm remove --gui
$ deactivate
$ rm -rf ~/mmpm-venv
```

If you've installed MMPM from source, you can uninstall with the following command from the root of the cloned repository:

```sh
$ make uninstall-from-src
```
