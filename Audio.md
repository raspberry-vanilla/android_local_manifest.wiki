### How to change audio output device

3.5mm jack is used for audio output by default.

Edit [device/brcm/rpi4/vendor.prop](https://github.com/raspberry-vanilla/android_device_brcm_rpi4/blob/android-13.0/vendor.prop) and change/add the following lines to change the audio output device.

**3.5mm jack:**
```
# Audio
persist.audio.pcm.card=0
persist.audio.hdmi.device=
```

**HDMI0:**
```
# Audio
persist.audio.pcm.card=1
persist.audio.hdmi.device=vc4hdmi0
```

**HDMI1:**
```
# Audio
persist.audio.pcm.card=1
persist.audio.hdmi.device=vc4hdmi1
```

**DAC:**
```
# Audio
persist.audio.pcm.card=4
persist.audio.hdmi.device=
```

To use GPIO audio DACs you also need to edit [device/brcm/rpi4/boot/config.txt](https://github.com/raspberry-vanilla/android_device_brcm_rpi4/blob/android-13.0/boot/config.txt) and enable driver for your audio DAC (e.g. Hifiberry DAC+) and interfaces it uses.

```
# Audio DAC
dtoverlay=hifiberry-dacplus
```

```
# I2C
dtparam=i2c_arm=on
```

```
# I2S
dtparam=i2s=on
```