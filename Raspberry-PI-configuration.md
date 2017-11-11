# Raspberry PI setup

## Raspberry PI 3

We intend to provide an SD-Card image that can be flashed to your own sd-card, with all of these steps pre-configured.
After wards, you'll simply need to set timezone, wifi config, and name your TIPI. 

raspi-config

* Setup timezone, locale, etc... none of this matters to TIPI, but it is all about your preferences.
* Change your pi user password!
* under interfaces, enable SSH, so you can administer TIPI without keyboard/mouse/display (headless)

### TIPI software

```
sudo mkdir -p /var/log/tipi
sudo apt-get install python-dev
sudo apt-get install python-virtualenv
sudo apt-get install python-imaging
sudo apt-get install libcurl4-openssl-dev
sudo apt-get install libssl-dev
sudo apt-get install libjpeg-dev
git config --global user.name "your name"
git config --global user.email you@email.whatever
```

Follow the instructions in INSTALL.md


## tmpfs

tipi logs to /var/log/tipi/tipi.log  logging ruins SD-Cards. so there are some file systems that should be moved to linux version of ram disks. 

Edit /etc/fstab and add:

```
tmpfs    /tmp    tmpfs    defaults,noatime,nosuid,size=100m    0 0
tmpfs    /var/tmp    tmpfs    defaults,noatime,nosuid,size=30m    0 0
tmpfs    /var/log    tmpfs    defaults,noatime,nosuid,mode=0755,size=100m    0 0
```

You may need to reduce log retention as well, depending on your usage. /etc/logrotate.d/rsyslog
