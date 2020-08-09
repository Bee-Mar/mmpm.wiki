Installing MMPM within a `virtualenv` is strongly recommended, and you can read a brief explanation of why you should use a `virtualenv` [here](https://help.pythonanywhere.com/pages/VirtualenvsExplained/). You can manually create a `virtualenv`, or you can use a Python CLI tool like `pipx` to install packages within isolated environments for you. Both of these methods are shown below. Neither approach is more "correct", but there is simplicity in using `pipx`. If you'd like to read more about `pipx`, you can check out [pipx's GitHub page](https://pipxproject.github.io/pipx/).

### You can manually create a `virtualenv` and install MMPM

```sh
$ pip3 install --user virtualenv
$ python3 -m venv venv
$ source venv/bin/activate
$ pip3 install mmpm
```

### Or you can use `pipx` to create a `virtualenv` and install MMPM

```sh
$ pip3 install --user pipx
$ pipx install mmpm
```

### The remaining steps for enabling features and configuring environment variables mirror [the standard installation](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Installation#enabling-features-and-configuring-environment-variables)