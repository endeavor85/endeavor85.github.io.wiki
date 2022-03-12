Using a Raspberry Pi 4 with a fresh install of Raspbian OS Lite (64-bit)

> NOTE: Installation is much easier with a 64-bit OS because docker has pre-built packages for 64-bit.  32-bit is still doable but requires a few more steps.

Copy a fresh **Raspberry Pi OS Lite (64-bit)** image to an [SSD](https://jamesachambers.com/raspberry-pi-cheap-ssd-upgrade-30/) or SD card

Add `ssh` file to the root of the resulting image (when mounted to windows file system)

> NOTE: consider adding the initial setup steps in `firstrun.sh` to the `/boot` directory also, which should be executed at first boot.

Insert the SD card into your Raspberry Pi and power on the Raspberry Pi

Determine the IP address of the raspi (you can use your router to see IPs for connected devices).

Login via `ssh` with user `pi`, password `raspberry`

```sh
ssh pi@RASPI_IP
```

## Initial Setup

(You can run `raspi-config` here if you want)

(Change default password)

Bring packages up to date

```sh
sudo apt update && sudo apt upgrade -y && sudo reboot
```

## Installing Docker

Install docker from official hosted docker script

```sh
curl -sSL https://get.docker.com | sh
```

Setup [rootless docker](https://docs.docker.com/engine/security/rootless/)

```sh
sudo apt-get install -y uidmap
dockerd-rootless-setuptool.sh install
```

Append the following to `~/.bashrc`

```
echo -e "export DOCKER_HOST=unix:///run/user/1000/docker.sock\n" >> ~/.bashrc
```

Source  `~/.bashrc` to set `DOCKER_HOST`

```sh
source ~/.bashrc
```

Check that docker installed successfully

```sh
docker version
```

## Installing `docker-compose`

Install `docker-compose` as a docker image (hosted by linuxserver).

Download `docker-compose` install script

```sh
sudo curl -L --fail https://raw.githubusercontent.com/linuxserver/docker-docker-compose/master/run.sh -o /usr/local/bin/docker-compose
```

Make `docker-compose` executable

```sh
sudo chmod +x /usr/local/bin/docker-compose
```

Set Docker daemon to run at startup

```sh
sudo loginctl enable-linger $USER
```

Reboot the Raspberry Pi

```sh
sudo reboot
```

Once rebooted, verify `docker-compose` setup (this will also download and install the `docker-compose` image)

```sh
docker-compose version
```