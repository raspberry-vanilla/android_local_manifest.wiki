### How to use the official 7" DSI touchscreen

Any HDMI display should be disconnected when using the DSI display.

Edit [device/brcm/rpi4/boot/config.txt](https://github.com/raspberry-vanilla/android_device_brcm_rpi4/blob/android-13.0/boot/config.txt) and uncomment following lines under relevant sections.

```
# Display panel
dtoverlay=vc4-kms-dsi-7inch
dtoverlay=rpi-backlight
```

```
# I2C
dtparam=i2c_arm=on
```

Edit [device/brcm/rpi4/vendor.prop](https://github.com/raspberry-vanilla/android_device_brcm_rpi4/blob/android-13.0/vendor.prop) and change the following line.

```
# Display
debug.drm.mode.force=800x400
```

Edit [device/brcm/rpi4/BoardConfig.mk](https://github.com/raspberry-vanilla/android_device_brcm_rpi4/blob/android-13.0/BoardConfig.mk) and change the following line.

```
# Display
TARGET_SCREEN_DENSITY := 120
```