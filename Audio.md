### How to change audio output device

3.5mm jack is used for audio by default. Edit [device/brcm/rpi4/vendor.prop](https://github.com/raspberry-vanilla/android_device_brcm_rpi4/blob/android-13.0/vendor.prop) and change/add the following line to change the audio output.

**3.5mm jack**
```
# Audio
persist.audio.pcm.card=0
persist.audio.hdmi.device=
```

**HDMI0**
```
# Audio
persist.audio.pcm.card=1
persist.audio.hdmi.device=vc4hdmi0
```

**HDMI1**
```
# Audio
persist.audio.pcm.card=1
persist.audio.hdmi.device=vc4hdmi1
```