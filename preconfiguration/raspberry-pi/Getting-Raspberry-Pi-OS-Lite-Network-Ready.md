In order to mess around with a Raspberry Pi running Raspberry Pi OS Lite, a number of
preconfiguration steps are recommended. I document my general routine for setting up a
Raspberry Pi, here.

## Enabling WiFi

I sometimes take my Pi's on the go, so enabling WiFi is a requirement for me.





## Base setup

There are some basic things that should be done on every Pi, regardless of the use case.

Update the package repo and install the latest updates for the OS.

```bash
sudo apt-get update && sudo apt-get upgrade -y
```

Install a decent editor:

```bash
sudo apt-get install -y vim
```

## Configure Basic Security

Add an additional user account:

```bash
sudo useradd -m stephen -G sudo
```

