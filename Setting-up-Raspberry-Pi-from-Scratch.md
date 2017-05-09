1. Use [Etcher](https://etcher.io/) to install the latest Raspbian image (`Jessie-Lite`) from [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/) onto the Pi.

2. Setup the Pi:
Use a monitor and keyboard to access Raspi-config, and:
  - enable SSH Server
  - enable I2C
  - Disable the serial console

Plug the pi into Ethernet, then SSH into the Pi and update
```bash
sudo apt-get update && sudo apt-get upgrade
```

3. Setup the Pi to host a wireless access point, by following [this tutorial](https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/).

4. Install git, cmake and node
```bash
# install git
sudo apt-get install git
# install cmake
sudo apt-get install cmake
#install node 6.10.x
...
```



5. Create the follow directory `/home/pi/code/scanse/`:
```bash
mkdir -p /home/pi/code/scanse/
```

6. Install `sweep-sdk`
```bash
cd /home/pi/code/scanse/
git clone https://github.com/scanse/sweep-sdk
cd sweep-sdk/libsweep
mkdir -p build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build .
sudo cmake --build . --target install
sudo ldconfig
```
6. Install `sweeppy`
```bash
cd /home/pi/code/scanse/sweep-sdk/sweeppy
python setup.py install --user
```

7. Install Adafruit libraries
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

8. Install numPy
```bash
sudo apt-get install python-numpy
```


9. Install `sweep-3d-scanner`
```bash
cd /home/pi/code/scanse/
git clone https://github.com/scanse/sweep-3d-scanner
cd sweep-3d-scanner
npm install
```

10. Run webserver on startup
Modify the `/etc/rc.local` file to launch the node webapp on start. Add the following line before `exit 0`
```bash
...
su pi -c 'node /home/pi/code/scanse/sweep-3d-scanner/app.js < /dev/null &'
exit 0
```

