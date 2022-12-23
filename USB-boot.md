### How to boot from USB device

Edit [device/brcm/rpi4/ramdisk/fstab.rpi4](https://github.com/raspberry-vanilla/android_device_brcm_rpi4/blob/android-13.0/ramdisk/fstab.rpi4) and change `/dev/block/mmcblk0p*` entries to `/dev/block/sda*` for system, vendor, and data partitions.