## Docker

An [official docker image](https://hub.docker.com/r/crazymax/csgo-server-launcher/) 🐳 is available for CSGO Server Launcher.<br />
For usage and info, check the README in the [docker](https://github.com/crazy-max/csgo-server-launcher/tree/master/docker) folder.

## Install script

An installation script called `install.sh` is available to perform the commands listed in the [Manual installation](#manual) section.

```console
$ wget https://github.com/crazy-max/csgo-server-launcher/releases/download/v1.13.0/install.sh --no-check-certificate
$ chmod +x install.sh
$ sudo bash install.sh
```

## Manual

As root or sudoer :

```console
$ dpkg --add-architecture i386
$ apt-get update
$ apt-get install -y -q libc6-i386 lib32stdc++6 lib32gcc1 lib32ncurses5 lib32z1 curl gdb screen tar wget
$ wget https://github.com/crazy-max/csgo-server-launcher/releases/download/v1.13.0/csgo-server-launcher.sh -O /etc/init.d/csgo-server-launcher --no-check-certificate
$ chmod +x /etc/init.d/csgo-server-launcher
$ update-rc.d csgo-server-launcher defaults
$ mkdir -p /etc/csgo-server-launcher/
$ wget https://github.com/crazy-max/csgo-server-launcher/releases/download/v1.13.0/csgo-server-launcher.conf -O /etc/csgo-server-launcher/csgo-server-launcher.conf --no-check-certificate
```

And you have to create the dedicated user `steam` and the steamcmd directory :

```console
$ useradd -m steam
$ mkdir -p /var/steamcmd
$ chown -R steam. /var/steamcmd/
```
