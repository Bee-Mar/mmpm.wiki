## MMPM CLI and GUI Dependencies

MMPM 4.x.x **requires** `python >= 3.8`. 

If your Python3 version is less than 3.8, see [this article](https://phoenixnap.com/kb/how-to-install-python-3-ubuntu) for instructions on upgrading. Or explore using [pyenv](https://github.com/pyenv/pyenv) or [conda](https://docs.conda.io/projects/conda/en/stable/user-guide/getting-started.html) to use different versions of Python.

### Installing MMPM

``` sh
python3 -m pip install --upgrade --no-cache-dir mmpm

```
### Enabling features and configuring environment variables

#### You can use the `guided-setup` option:
```sh
mmpm guided-setup
```

#### Or manually enable the features yourself
```sh
mmpm ui install -y # install the MMPM UI
mmpm install MMM-mmpm # install the helper module to work with MagicMirror
mmpm completion --shell=bash >> ~/.bashrc && source ~/.bashrc # enable tab-completion for bash
```

### Please read the following Wiki pages regardless
- Configure the [MMPM Environment Variables](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Environment-Variables)
- Setting up the [hide/show modules feature](https://github.com/Bee-Mar/mmpm/wiki/Status,-Hide,-Show-MagicMirror-Modules)