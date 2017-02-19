Welcome to the flyingarm wiki!
===============================

this wiki is intended to capture everything did to setup the device

Image
=====

We use a classic ARM Ubuntu image, which was available for the raspberrypi 2 at the time of this writing.
See https://wiki.ubuntu.com/ARM/RaspberryPi. The concrete image could be found at http://cdimage.ubuntu.com/ubuntu/releases/16.04/release/ubuntu-16.04-preinstalled-server-armhf+raspi2.img.xz

Initial Installation
====================
[change keyboard layout permanently](http://askubuntu.com/questions/155424/changing-tty-keyboard-layout-on-a-server):
```
sudo dpkg-reconfigure keyboard-configuration 
```

[connect to wireless](http://unix.stackexchange.com/questions/186705/how-do-i-use-nmcli-to-create-a-wifi-connection-connect-to-ssid-over-wpa):
Run ``nmtui`` as admin from the command line to initialize WIFI, it is extremely intuitive.
```
sudo apt-get install network-manager wireless-tools wpasupplicant
sudo nmtui 
```

[set git global config](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
```
git config --global user.name "Stephan Sahm"
git config --global user.email Stephan.Sahm@gmx.de
```

install further packages:
```
sudo apt-get update
sudo apt-get install -y python3-gpiozero python3-rpi.gpio
sudo apt-get install -y htop zsh tmux vim psmisc
```
see [gpiozero](https://github.com/RPi-Distro/python-gpiozero/tree/v1.3.1.post1), [rpi.gpio](https://sourceforge.net/p/raspberry-gpio-python/wiki/Home/)


Further Setup
=============
zsh
---


