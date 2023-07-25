### How to change HDMI-CEC device

HDMI0 is used for HDMI-CEC by default.

Edit [device/brcm/rpi4/vendor.prop](https://github.com/raspberry-vanilla/android_device_brcm_rpi4/blob/android-13.0/vendor.prop) and change/add the following lines to change the HDMI-CEC device.

**HDMI0:**
```
# CEC
ro.hdmi.cec_device=cec0
```

**HDMI1:**
```
# CEC
ro.hdmi.cec_device=cec1
```