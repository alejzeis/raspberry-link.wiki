# Using Raspberrylink with a USB Sound card

If you're not using the pi's onboard sound, and instead using a usb device, we'll need to change some configuration options.

First we must ensure the USB sound card is being used as default, which can be seen with a guide [here.](https://www.raspberrypi-spy.co.uk/2019/06/using-a-usb-audio-device-with-the-raspberry-pi/), and then rebooting.

Now we can change our options. First we need to figure out the IDs for the microphone and output (or just output). Run ```amixer controls```. You'll see some output. We want to look for the line that looks somewhat like this:

```numid=6,iface=MIXER,name='Speaker Playback Volume'```

and also the line

```numid=8,iface=MIXER,name='Mic Capture Volume'```

The "numid" might be different, but we need that number. Write those two down and then open ```/etc/raspberrylink-server.conf```

Set the line ```mixer-numid-output=``` to the "numid" from "Speaker Playback Volume", and then ```mixer-numid-input=``` to the "numid" from "Mic Capture Volume".

Reboot, and you should have working USB audio for raspberrylink!