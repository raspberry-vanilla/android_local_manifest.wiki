### How to enable experimental H.264 hardware video decoding

Edit [device/brcm/rpi4/media/media_codecs.xml](https://github.com/raspberry-vanilla/android_device_brcm_rpi4/blob/android-13.0/media/media_codecs.xml) and uncomment following line.

```
<Include href="media_codecs_v4l2_c2_video.xml" />
```