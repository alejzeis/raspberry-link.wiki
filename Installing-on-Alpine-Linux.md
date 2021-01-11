## In Progress
### 0. Enable Community repository
Open /etc/apk/repositories and uncomment the community repository lines. Make sure it's not the edge ones, just the normal community ones.

Then
```
apk update
apk upgrade
```

## 0a. Expand Filesystem and create swapfile
**If you're not running in diskless mode then skip to the next step.**
TODO

### 1. Install Build Dependencies
The following dependencies are required for building bluealsa.
```
apk add fdk-aac fdk-aac-dev bluez-dev alsa-lib-dev dbus-dev glib-dev sbc-dev git build-base gcc autoconf automake libtool
```

### 2. Compile Bluealsa
A more in-depth instruction page can be seen [here](https://github.com/Arkq/bluez-alsa/wiki/Installation-from-source). However, for our purposes, this will suffice:
```
git clone https://github.com/Arkq/bluez-alsa
cd bluez-alsa
autoreconf --install --force
./configure --enable-ofono --enable-aac
make
make install
```

If you're running diskless mode you'll need to tell ```lbu``` about bluealsa and then commit those changes. You can do it like this: 
```
lbu inc /usr/bin/bluealsa
lbu inc /usr/bin/bluealsa-aplay

```

### 3a. Remove unnecessary packages
We don't need the following packages anymore so we can remove them:
```
apk del autoconf automake 
```

### 3b. Install Runtime Dependencies
```
apk add python3 py3-pip ofono dbus dbus-openrc dbus-libs bluez alsa-lib alsa-tools glib sbc cairo-dev
```

### 4. Install RaspberryLink
Install raspberrylink using Pip. No-binary is needed due to wheel distributions not supporting absolute paths for data files:
```
pip3 install --no-binary :all: raspberrylink
```