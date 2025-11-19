### How to use the official Raspberry Pi 7" Touch Display 

Any HDMI display should be disconnected when using the DSI display.

Edit [device/brcm/rpi5/boot/config.txt](https://github.com/raspberry-vanilla/android_device_brcm_rpi5/blob/android-16.0/boot/config.txt) and uncomment the following lines under relevant sections.

```
# Display panel
dtoverlay=vc4-kms-dsi-7inch
```

```
# I2C
dtparam=i2c_arm=on
```

Edit [device/brcm/rpi5/vendor.prop](https://github.com/raspberry-vanilla/android_device_brcm_rpi5/blob/android-16.0/vendor.prop) and change the following line.

```
# Graphics
vendor.hwc.drm.force_mode=800x480
```

Edit [device/brcm/rpi5/BoardConfig.mk](https://github.com/raspberry-vanilla/android_device_brcm_rpi5/blob/android-16.0/BoardConfig.mk) and change the following line.

```
# Display
TARGET_SCREEN_DENSITY := 120
```

***

### How to use the official Raspberry Pi 7" Touch Display 2

Any HDMI display should be disconnected when using the DSI display.

Edit [device/brcm/rpi5/boot/config.txt](https://github.com/raspberry-vanilla/android_device_brcm_rpi5/blob/android-16.0/boot/config.txt) and uncomment the following lines under relevant sections.

```
# Display panel
dtoverlay=vc4-kms-dsi-ili9881-7inch
```

```
# I2C
dtparam=i2c_arm=on
```

Edit [device/brcm/rpi5/vendor.prop](https://github.com/raspberry-vanilla/android_device_brcm_rpi5/blob/android-16.0/vendor.prop) and change the following line.

```
# Graphics
vendor.hwc.drm.force_mode=720x1280
```

Edit [device/brcm/rpi5/BoardConfig.mk](https://github.com/raspberry-vanilla/android_device_brcm_rpi5/blob/android-16.0/BoardConfig.mk) and change the following line.

```
# Display
TARGET_SCREEN_DENSITY := 160
```