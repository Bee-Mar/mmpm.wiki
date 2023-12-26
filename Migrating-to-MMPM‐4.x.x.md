MMPM in 4.x.x introduces many breaking changes. If you already have a prior version of MMPM installed:

```sh
sudo systemctl stop mmpm
sudo systemctl disable mmpm
rm -rf ~/.config/mmpm/*
python3 -m pip uninstall mmpm # just to be safe
python3 -m pip install mmpm
```

If you don't need `nginx` installed, please also run `sudo apt purge -y nginx-full` (assuming you've installed that from prior MMPM versions).