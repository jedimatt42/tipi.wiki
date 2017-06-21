# Raspberry PI setup

## Raspberry PI 3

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
git clone https://github.com/jedimatt42/tipi
cd tipi
virtualenv --system-site-packages ENV
pip install pycurl
pip install netifaces
pip install Adafruit_SSD1306
pip install Pillow
pip install pygtail
pip install crccheck
cd libtipi
python setup.py install
cd ..

```
