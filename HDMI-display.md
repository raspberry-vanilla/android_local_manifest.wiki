### How to change HDMI display resolution and density

HDMI displays that report supported resolutions using EDID are supported. `1920x1080` display resolution is used by default.

Edit [device/brcm/rpi5/vendor.prop](https://github.com/raspberry-vanilla/android_device_brcm_rpi5/blob/android-17.0/vendor.prop) and change the following line to use some other resolution that your display reports as supported (e.g. `1280x720`).

```
# Graphics
vendor.hwc.drm.force_mode=1280x720
```

Also display density should be changed to adjust to the changed resolution. Edit [device/brcm/rpi5/BoardConfig.mk](https://github.com/raspberry-vanilla/android_device_brcm_rpi5/blob/android-17.0/BoardConfig.mk) and change the following line.

```
# Display
TARGET_SCREEN_DENSITY := 160
```