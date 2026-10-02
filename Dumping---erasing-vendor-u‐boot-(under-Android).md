If you want to retrieve vendor u-boot, you can do following:

# Connect to device
## By USB
1. start device with factory Android
2. connect box to computer by USB cable
3. enable Developer Mode in box Android:
- go to _Settings > About_ phone and tap Build number seven times
- Return to the previous screen and find _Developer options_ (usually at the bottom)
- Enter _Developer Options_ then switch ON option _USB settings > Connect-disconnect to computer_
4. go to terminal on computer and type:

`./adb devices -l`

You should see your box listed as available devices. 
Now connect to device by typing:

`./adb connect`

then accept connection on device (there should be pop-up asking for debugging access)

## By Network
1. start device with factory Android
2. connect box to computer by Ethernet or by WiFi
3. enable Developer Mode in box Android:
- go to _Settings > About_ phone and tap Build number seven times
- Return to the previous screen and find _Developer options_ (usually at the bottom)
- Enter _Developer Options_ then switch ON option _USB settings > Connect-disconnect to computer_
4. go to terminal on computer and type:

 `./adb connect <IP address of the Android device>`

then accept connection on device (there should be pop-up asking for debugging access)

# Dumping U-Boot

5. When box is connected by ADB, then type in terminal:

`./adb shell`

`su`

You should see change of prompt to '#' - this means You are in developer mode. Good!   

6. Dump vendor u-boot

`dd if=/dev/block/mmcblk0boot0 of=/sdcard/uboot_boot0.bin bs=512 count=8192`

`dd if=/dev/block/mmcblk0 of=/sdcard/uboot_main.bin bs=512 count=8192`

7. Download dumped u-boot to local machine

Exit from `adb` by typing: `exit exit`

Then download binaries:

`./adb pull /sdcard/uboot_boot0.bin uboot_boot0.bin`

`./adb pull /sdcard/uboot_main.bin uboot_main.bin`

# Erasing vendor U-Boot
With connected device and logged to adb shell as developer, type:

`echo 0 > /sys/block/mmcblk0boot0/force_ro`

`echo 0 > /sys/block/mmcblk0boot1/force_ro`

then fill with zeros:

`dd if=/dev/zero of=/dev/block/mmcblk0boot0 bs=512 count=8192`

`dd if=/dev/zero of=/dev/block/mmcblk0boot1 bs=512 count=8192`

and

`dd if=/dev/zero of=/dev/block/mmcblk0 bs=512 count=8192`

You can verify is all zeroed by typig:

`hexdump -C -n 8192 /dev/block/mmcblk0boot0`

`hexdump -C -n 8192 /dev/block/mmcblk0boot1`

`hexdump -C -n 8192 /dev/block/mmcblk0`

In all 3 cases You should see hexdump reports all zeros
