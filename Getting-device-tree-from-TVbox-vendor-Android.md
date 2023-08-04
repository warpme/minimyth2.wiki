If you want to retrieve Android kernel device-tree, you can do following:

# By USB
1. start device with factory Android
2. connect box to computer by USB cable or by Ethernet or by WiFi
3. enable Developer Mode in box Android:
- go to _Settings > About_ phone and tap Build number seven times
- Return to the previous screen and find _Developer options_ (usually at the bottom)
- Enter _Developer Options_ then switch ON option _USB settings > Connect-disconnect to computer_
4. go to terminal on computer and type:
- If box is connected by USB cable 

`./adb devices -l`

You should see your box listed as available devices. 
- if box is connected by Ethernet or WiFi: type in terminal:

 `./adb connect <IP address of the Android device>`

then accept connection on device (there should be pop-up asking for debugging access)

5. When box is connected by ADB, then type in terminal:

`./adb shell`

`su`

`cat /sys/firmware/fdt > /sdcard/extracted.dtb`

`exit`

6. Download extracted.dtb. Im Terminal type:

`./adb pull /sdcard/extracted.dtb box.dtb`

7. Decompile dtb: install DTC and in terminal type:

`dtc -I dtb -O dts extracted.dtb -o box.dts`
