Because MMPM is available on PyPI, you can remove the package with `pip`. 

Before doing so, it is advised to remove the GUI first:

```sh
mmpm uninstall --gui; pip3 uninstall -y mmpm
```

If you've installed MMPM from source, you can uninstall with the following command from the root of the cloned repository:

```sh
make uninstall-from-src
```
