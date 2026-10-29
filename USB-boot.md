### How to boot from USB/NVME device

Edit [device/brcm/rpi5/ramdisk/fstab.rpi5](https://github.com/raspberry-vanilla/android_device_brcm_rpi5/blob/android-17.0/ramdisk/fstab.rpi5) and change `/dev/block/mmcblk0p*` (sdcard/eMMC) entries to `/dev/block/sda*` (USB) or `/dev/block/nvme0n1p*` (NVME) for `/system`, `/vendor`, `/metadata`, and `/data` partitions.