# Raspberry Pi with HyperPixel 4.0

The ideal configuration for Minimon is Raspberry Pi with a HyperPixel 4.0 attached to it. Modern versions of Raspberry Pi OS already have the HyperPixel drivers embedded so after flashing the OS, in the `config.txt` you need to configure it like so:

```ini
...

[all]
# Enables the HyperPixel drivers
dtoverlay=vc4-kms-dpi-hyperpixel4

# Rotates the display 90° with the headphone jack, HDMI port, and USB power plug facing upwards
# Swaps the X and Y axes for touch actions
# Inverts the Y axis for touch actions
dtparam=rotate=90,touchscreen-swapped-x-y,touchscreen-inverted-y
```

Following that, you'll want to configure LXDE to run some actions on startup. First, you'll want to create an `autostart` file in `~/.config/lxsession/LXDE-pi`. If the path doesn't exist, just create the directories. In the `autostart` file, add this:

```java
@lxpanel --profile LXDE-pi
@pcmanfm --desktop --profile LXDE-pi
@xscreensaver -no-splash
point-rpi
unclutter -idle 5
@chromium-browser --kiosk http://MINIMON_SERVER_IP_ADDRESS:8080
```

Finally, install `unclutter` with:

```commandline
sudo apt-get update
sudo apt-get install unclutter
```

Installing `unclutter` is optional but it is very useful for hiding the mouse cursor after a certain amount of time so it doesn't cover anything on the screen. If you don't want to install it, remove the `unclutter -idle 5` line from the `autostart` file.

Once the steps above are complete, reboot your Raspberry Pi and you should see Chromium launch in kiosk mode and navigate to Minimon.

Product links:
- Raspberry Pi: https://www.raspberrypi.com/products/
- HyperPixel 4.0: https://shop.pimoroni.com/products/hyperpixel-4?variant=12569485443155

# iOS Devices
TODO: Finish this section

# Android Devices
TODO: Finish this section