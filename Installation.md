## In Progress
## Installation Instructions
Before installing, one must decide what capabilities they want to have supported. All features will have the same install tasks, with the exception of *Handsfree Call Support*. If Handsfree call support is needed, then there needs to be some additional steps to install the correct dependencies, but don't worry, it'll be easy!

### 0. Ensure latest software is installed
```
sudo apt update
sudo apt dist-upgrade
```

### 1. Installing the Package
The first step is to download one of the .deb files from one of the [releases](https://github.com/jython234/raspberry-link/releases). Once downloaded, install the package:
```sudo apt install ./[downloaded file name]```

### 2. Installing runtime dependencies
raspberry-link depends on the [python-OBD library](https://github.com/brendan-w/python-OBD) and [dbus-python](https://pypi.org/project/dbus-python/), which isn't installable using apt. We need to use pip:
```
sudo pip3 install obd dbus-python
```

If you get an error that pip isn't found, you'll have to install it:
```sudo apt install python3-pip```

The next step is dependent on what kind of features you want the raspberrylink installation to support. If you want *handsfree call support*, follow the next step. If not, skip it and install bluealsa from your package manager:
```sudo apt install bluealsa```

### 2a. Handsfree call Support
**Skip this step if you don't need handsfree call support, or if the device is only running the agent, not the server**

We'll need to install a few other packages and then compile ```bluealsa``` from source. If you want high-quality audio then we will also have to compile ```fdk-aac```. First install the following dependencies:

```sudo apt install ofono git automake build-essential libtool pkg-config libasound2-dev libbluetooth-dev libdbus-1-dev libglib2.0-dev libsbc-dev```

Next you'll probably want to create a directory in which you'll download the source code for bluealsa and fdk-aac.
```mkdir raspilink-deps && cd raspilink-deps```
Now we'll clone bluealsa and fdk-aac
```
git clone https://github.com/mstorsjo/fdk-aac
git clone https://github.com/Arkq/bluez-alsa
```

Now we can compile. First we do fdk-aac as it's needed by bluealsa.
#### fdk-aac:
**Tip:** Whenever you use the ```make``` command, you can use the ```-j4``` option to use 4 cores if your device has more than one (replace 4 with amount of cores your device has)
```
cd fdk-aac
./autogen.sh
./configure
make
sudo make install
```
#### bluez-alsa:
A more in-depth instruction page can be seen [here](https://github.com/Arkq/bluez-alsa/wiki/Installation-from-source). However, for our purposes, this will suffice:
```
# Return back to your raspilink-deps directory
cd bluez-alsa
autoreconf --install
mkdir build && cd build
../configure --enable-ofono --enable-aac --enable-upower
make
sudo make install
```

All done!

**Make sure to enable handsfree in the [configuration](https://github.com/jython234/raspberry-link/wiki/Configuration)**

### 3. Enable SystemD Services
In order for the program to run on boot, you'll need to enable the services. This will depend on what your device is meant to do.

If your device is the **controller**, enable the server and the audio service:
```
sudo systemctl enable raspberrylink-audio
sudo systemctl enable raspberrylink-server
```

If your device simply **has a camera** and **doesn't run the controller software**, enable the agent:
```sudo systemctl enable raspberrylink-agent```

If your device is **both** the controller and has a camera attached, enable both from above.

### 4. Configure
Now visit the [configuration page](https://github.com/jython234/raspberry-link/wiki/Configuration) to make the features you want are enabled and set up.