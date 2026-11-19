### How to use official Raspberry Pi Touch Displays 

Any HDMI display should be disconnected when using a DSI display.

Official Raspberry Pi Touch Displays are automatically detected. For third party DSI displays, you need to enable the required driver manually.

Edit [device/brcm/rpi5/boot/config.txt](https://github.com/raspberry-vanilla/android_device_brcm_rpi5/blob/android-17.0/boot/config.txt) and add/uncomment the following lines under relevant sections.

```
# Display panel
display_auto_detect=1
dtoverlay=vc4-kms-dsi-waveshare-panel-v2,5_0_inch_a
```

```
# I2C
dtparam=i2c_arm=on
```

Edit [device/brcm/rpi5/BoardConfig.mk](https://github.com/raspberry-vanilla/android_device_brcm_rpi5/blob/android-17.0/BoardConfig.mk) and change the following line to adjust the density for your display's resolution.

```
# Display
TARGET_SCREEN_DENSITY := 160
```