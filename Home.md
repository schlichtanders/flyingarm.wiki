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
sudo apt install network-manager wireless-tools wpasupplicant
sudo nmtui 
```

[set git global config](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
```
git config --global user.name "Stephan Sahm"
git config --global user.email Stephan.Sahm@gmx.de
```

install further packages:
```
sudo apt update
sudo apt install -y python3-gpiozero python3-rpi.gpio
sudo apt install -y htop zsh tmux vim psmisc autojump
```
see [gpiozero](https://github.com/RPi-Distro/python-gpiozero/tree/v1.3.1.post1), [rpi.gpio](https://sourceforge.net/p/raspberry-gpio-python/wiki/Home/)


Further Setup
=============

Capslock -> Escape
------------------
[taken from https://www.emacswiki.org/emacs/MovingTheCtrlKey#toc9]

1. edit the file ``/etc/default/keyboard``
1. change the line which reads ``XKBOPTIONS=""`` to ``XKBOPTIONS="caps:escape"``	(Some people prefer "caps:swapeescape"), save and close
1. run ``sudo dpkg-reconfigure -phigh console-setup``



wifi DHCP
---------
Unfortunately there are many tutorials out there which go in entirely different directions and many don't work break with an undocumented/hard-to-find error.
[``nmtui`` breaks, ``wpa_supplicant`` breaks, directly setting ``/etc/network/interfaces`` to static IP didn't work either.]

The following however worked for me (DHCP):

1. run an elevated shell by e.g. running ``sudo bash`` (this is to be able to export parameters to subprocess which need sudo)
1. run ``export WLAN=`iwconfig | grep -i wl | cut -d" " -f1` `` to make the name of the network-device easily accessable. Please adapt accordingly if the name is does not start with "wl" for instance.
1. open ``vim /etc/network/interfaces`` and add the following lines
    ```
    auto <CTRL+r>=$WLAN<ENTER>
    allow-hotplug <CTRL+r>=$WLAN<ENTER>
    iface <CTRL+r>=$WLAN<ENTER> inet dhcp
    wlan-ssid "THE NAME OF YOUR WIFI NETWORK"
    wlan-psk "THE PASSWORD OF YOUR WIFI NETWORK"
    ```
    Things inbetween `<` and `>` refer to special keys referring to a vim feature

1. reboot
1. in case reboot again


WIFI static local IP
--------------------
I tried a lot to get the IP static and finally I was able to do so:

1. go to Router Configuration at 192.168.0.1, go to Network, go to LAN, and reduce DNS "Lease Pool End" from 192.168.0.254 to 192.168.0.200 (for instance)
1. first set up WIFI via DHCP from above
1. again `sudo bash` and ``export WLAN=`iwconfig | grep -i wl | cut -d" " -f1` ``
1. `sudo vim /etc/network/interfaces`, comment out the dhcp configuration and add the following:

    ```
    auto <CTRL+r>=$WLAN<ENTER>
    iface <CTRL+r>=$WLAN<ENTER> inet static
    address 192.168.201  # not within DHCP range, but I think still within netmask
    netmask <usually 255.255.255.0 | or see `ifconfig` (networkmask, broadcast address)>
    gateway <usually 192.168.0.1 | router info at 192.168.0.1 / Network / LAN / IPv4 Address>
    dns-nameservers <router info at 192.168.0.1 / Network / WAN / IPv4 DNS Servers |  or look at output of [`nmcli device show $WLAN [or your iface ]| grep IP4`](http://askubuntu.com/questions/191563/how-to-view-the-dns-address-assigned-by-dhcp)> 
    ```

in general you can get network information from 
- the admin page of the router
- `ifconfig`
- `nmcli`
- ``iwconfig``


dns
---
use http://www.duckdns.org/faqs.jsp
to it seemed to be the best, it is directly supported by my current router, and has several tutorials on how to configure it on everything imaginable.

Alternative free dns server: 
- supported by router: [changeip](https://www.changeip.com/dns.php), [dnsexit](http://www.dnsexit.com/), [dnsdynamic](http://dnsdynamic.org/)
- others: [afraid](https://freedns.afraid.org/), [xname](http://www.xname.org/)
- my favourit order: duckdns, changeip, afraid, dnsexit, xname, dnsdynamic

clone this repository
---------------------
```
cd 
git clone git@github.com:schlichtanders/flyingarm.git
```
furthermore, we have to setup ssh keys
- For generating the ssh keys see [githubs help](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)
- For adding them to github via command line use the github api e.g. like described [here]
(http://unix.stackexchange.com/questions/136894/command-line-method-or-programmatically-add-ssh-key-to-github-com-user-account) use:

    ```
    curl -u "schlichtanders" --data "{\"title\":\"rasp2key\", \"key\":\"$(cat ~/.ssh/id_rsa.pub)\"}" https://api.github.com/user/keys
    ```

zsh
---
1. run ``chsh -s $(which zsh)`` and confirm with password.
1. On next login zsh will be available and asks for initial configuration. Take the recommendations by pressing "2".
1. install oh-my-zsh by running ``sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"``
1. install additional plugins

    ```
    git clone https://github.com/zsh-users/zsh-completions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-completions
    git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
    git clone git://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
    ```

1. make a symbolic link to the `.zshrc` in this repository by running:

    ```
    cd
    ln -s flyingarm/.zshrc .zshrc
    ```


