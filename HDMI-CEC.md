### How to change HDMI-CEC device

HDMI0 is used for HDMI-CEC by default.

Edit [device/brcm/rpi5/vendor.prop](https://github.com/raspberry-vanilla/android_device_brcm_rpi5/blob/android-16.0/vendor.prop) and change the following line to change the HDMI-CEC device.

**HDMI0:**
```
# CEC
persist.vendor.hdmi.cec_device=cec0
```

**HDMI1:**
```
# CEC
persist.vendor.hdmi.cec_device=cec1
```