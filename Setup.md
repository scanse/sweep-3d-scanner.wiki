This page details how to install the software on a Raspberry Pi. We recommend you start from a pre-built image, but also highly recommend that you familiarize yourself with the code that comes pre-installed. You'll get a lot more out of the project that way.

---

### Installing a Pre-Built image on a Raspberry Pi
Modifying a fresh raspberry pi to work with the `sweep-3d-scanner` code can be a lengthy process. Additionally, the `sweep-3d-scanner` code and its dependencies will evolve and improve rapidly. You can always ssh into the pi and update the scanner code to the latest revision, but this can be cumbersome. 

As a convenient alternative, we provide pre-built downloadable raspbian images. These images include all of the modifications to the pi, pre-installed dependencies, pre-installed scanner code etc. All you have to do is flash the image to an SD card and you can experiment with the scanner. 

1. Remove the SD card from the raspberry pi. Be sure to properly shutdown before hand using `sudo halt` or `sudo shutdown -h now` 
2. Download the latest pre-built image and unzip it. You can download pre-built images for each release [here](https://github.com/scanse/sweep-3d-scanner/releases).
3. Download [Etcher](https://etcher.io/).
4. Insert the SD card into your computer. You'll likely need an adapter.
5. Open Etcher
6. Select the downloaded image
7. Select the inserted SD card
8. Hit `Flash`
9. When Etcher is finished flashing the SD card, eject and remove the SD card. Then insert it into the raspberry pi.
10. (Optional, but strongly recommended) Expand the filesystem to fill the space on the SD card. Connect the pi to a keyboard+monitor and run `sudo raspi-config`, then select "Expand Filesystem". Alternatively you can do this directly from the command line with:
```bash
sudo raspi-config --expand-rootfs
sudo shutdown -r now
```

**Note:** To ssh into the pi after installing a pre-built image, use ip address `172.24.1.1` and password `raspberry`.

**Note:** While the pre-built images allow one to create a functional-scanner with limited setup, the project is still in development. There are a few dependencies and codebases that all come together to produce a working application. After flashing an image, we suggest you connect (ssh) to the pi and peruse the contents. The more you understand the processes involved, the easier it will be to troubleshoot issues and create lasting solutions.

**Note:** It is likely that the latest pre-built image is out of date with the latest `sweep-3d-scanner` code, bug fixes and features. If you don't want to wait for a new image, you can install the latest image, ssh into the rPi and update the `sweep-3d-scanner` code.

---

### Setting up Raspberry Pi from Scratch
Even if you are developing and modifying the code, it can be easier to start with the pre-built image. However, if you are really determined to set up the Pi from scratch, here are the general steps:

1. Use [Etcher](https://etcher.io/) to install the latest Raspbian image (`Jessie-Lite`) from [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/) onto the Pi.

2. Setup the Pi:
Use a monitor and keyboard to access Raspi-config, and:
  - enable SSH Server
  - enable I2C
  - Disable the serial console

Plug the pi into Ethernet, then SSH into the Pi (using default Raspbian username + password) and update
```bash
sudo apt-get update && sudo apt-get upgrade
```

3. Setup the Pi to host a wireless access point, by following [this tutorial](https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/). After this step, you'll connect to the pi by connecting to it's wifi access point `Pi3-AP` using password `raspberry`. Once connected to the access point, you can ssh into the pi using ip address `172.24.1.1` and password `raspberry`.

4. Install git, cmake and node
```bash
# install git
sudo apt-get install git
# install cmake
sudo apt-get install cmake
#install node 6.10.x
...
```

5. Create the following directory `/home/pi/code/scanse/`:
```bash
mkdir -p /home/pi/code/scanse/
```

6. Install `sweep-sdk`
```bash
# remove any existing libsweep installation
sudo rm /usr/local/lib/libsweep*
# retrieve latest version
cd /home/pi/code/scanse/
git clone https://github.com/scanse/sweep-sdk
cd sweep-sdk
# be sure to checkout the branch with a fix specific to the RaspberryPi
git checkout stop-scanning-buffer-fix
# install libsweep
cd libsweep
mkdir -p build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build .
sudo cmake --build . --target install
sudo ldconfig
```
7. Add `pi` user to dialout group (the sweep will not work without this change)
```bash
sudo adduser pi dialout
sudo reboot
```

8. Install `sweeppy`
```bash
cd /home/pi/code/scanse/sweep-sdk/sweeppy
python setup.py install --user
```

9. Install Adafruit libraries
```bash
# prep
sudo apt-get update
sudo apt-get install build-essential python-pip python-dev python-smbus git

# install Scanse fork (with fixes) of Adafruit's Python GPIO library
cd /home/pi/code/scanse/
git clone https://github.com/scanse/Adafruit_Python_GPIO
cd Adafruit_Python_GPIO
sudo python setup.py install

# install Scanse fork (with fixes) of Adafruit's Python MotorHat library
git clone https://github.com/scanse/Adafruit-Motor-HAT-Python-Library
cd Adafruit-Motor-HAT-Python-Library
sudo apt-get install python-dev
sudo python setup.py install
```

10. Install numPy
```bash
sudo apt-get install python-numpy
```


11. Install `sweep-3d-scanner`
```bash
cd /home/pi/code/scanse/
git clone https://github.com/scanse/sweep-3d-scanner
cd sweep-3d-scanner
npm install
```

12. Run webserver on startup

Modify the `/etc/rc.local` file to launch the node webapp on start. Add the following line before `exit 0`
```bash
...
su pi -c 'node /home/pi/code/scanse/sweep-3d-scanner/app.js < /dev/null &'
exit 0
```