# Configuration

Configuration files are in the INI format. Sections are notated using brackets ([sectionname]). 

**Notice:** If you're not hearing any audio even though you're paired and playing something over bluetooth, your raspberry pi may be set to put audio through HDMI (which is default). You'll need to change it to Analog to get audio out of the analog 3.5mm jack, or use [USB audio.](https://github.com/jython234/raspberry-link/wiki/USB-Audio)**

## Controller/Server Configuration
The controller configuration is located at ```/etc/raspberrylink-server.conf```

By default, audio and camera support is enabled, although handsfree support isn't. If you followed the installation steps for handsfree support, you  can enable it by setting ```handsfree-enabled=yes```

You can also change various audio settings, such as the pi's output volume, the microphone input volume, and the Bluetooth device name that shows up when pairing.

If you're using a USB soundcard, see [this page](https://github.com/jython234/raspberry-link/wiki/USB-Audio)


## Agent Configuration
The agent configuration file is stored in ```/etc/raspberrylink-agent.conf```

The out of the box configuration will work just fine.