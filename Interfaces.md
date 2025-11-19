### How to enable I2C, I2S, and SPI interfaces

Edit [device/brcm/rpi5/boot/config.txt](https://github.com/raspberry-vanilla/android_device_brcm_rpi5/blob/android-16.0/boot/config.txt) and uncomment the following lines under relevant sections.

**I2C:**
```
# I2C
dtparam=i2c_arm=on
```

**I2S:**
```
# I2S
dtparam=i2s=on
```

**SPI:**
```
# SPI
dtparam=spi=on
```