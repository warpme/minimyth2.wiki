To run MiniMyth2 on ARM single board computer or TVbox You may go with following procedure:

1. Go to https://github.com/warpme/minimyth2/releases and download SD card image.
1. Write image to SD card.
1. If Your device is different than device for which SD card was prepared - pls do also steep 4 and steep 5.
1. Mount SD card to have R/W access to `BOOT` partition on SD card.
1. On BOOT partition put correct `xxx_dtb` device-tree file for Your board/box. All DT are in dtbs subdirectory. To to this - just copy desired `<device_model>.dtb` file to BOOT partition and rename file to `xxx_dtb`
1. Insert SD card into board/TVbox SD card slot. It should boot!

For any help or discussion - please go to [mythtv forums](https://forum.mythtv.org/viewforum.php?f=39) as it will also benefit others.

happy watching!