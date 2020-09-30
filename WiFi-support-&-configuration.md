# WiFi Support

MiniMyth2 supports WLAN connectivity as much as Linux kernel supports WLAN hardware and MiniMyth2 image has desired WLAN firmware (if WLAN chipset requires firmware).

Usage WiFi in MiniMyth2 is a bit tricky as MiniMyth2 by design is state-less. It means all machine specific configuration is:
* auto-configured by HW auto-detection
* defined in DHCP offer
* configured in minimyth.conf

In case of WLAN networking - any communication with external world needs first attaching MiniMyth2 machine to WLAN network. To attach to WLAN network - required WLAN credentials ( `SSID` and `password`) needs to be provided. 
MiniMyth2 is getting WLAN credentials in following way:
1. trying to mount partition with label `boot`
1. if such partition is found, MiniMyth2 mounts it and looks for file `minimyth.conf`
1. if file  `minimyth.conf` is found, it looks for WLAN credentials
1. if WLAN credentials are found - MiniMyth2 tries to connect to WLAN network
1. if connection is successful, MiniMyth2 goes with standard process (exactly the same like in case LAN connectivity)

If connection is unsuccessful - MiniMyth2 fallback to LAN interface and continues like with LAN connectivity    

# Enabling WiFi
To enable WLAN connectivity, pleas do following:
insert USB key or SD card with MiniMyth2 image into PC
1. mount `boot` partition
1. open `minimyth.conf` in editor and edit:
> * `MM_WLAN_SSID=`'WLAN_SSID'
> * `MM_WLAN_PASS=`'WLAN_Password'
3. save minimyth.conf file
1. unmount boot partition

Now You can insert USB key / SD card into MiniMyth2 machine and it should connect successfully to WLAN.

# Troubleshooting
In case of unsuccessful WLAN connectivity:
1. keep WLAN credentials in `minimyth.conf` file on `boot` partition
1. allow to boot MiniMyth2 with fallback to LAN connectivity
1. telnet to MiniMyth2 and examine /var/log/iwctl.log

If 
WiFi using Connman 

connecting to access point

Start connman daemon
connmand --nodevice=eth0 -n

Start wpa_supplicant
wpa_supplicant -u -O /run/wpa_supplicant


Run the command connmanctl, it will take you to the prompt

connmanctl> enable wifi 
Enabled wifi

connmanctl> agent on
Agent registered

connmanctl> scan wifi

connmanctl> services 
WarpedNET-2.4        wifi_88835ddee7af_5761727065644e45542d322e34_managed_psk
………………….
Scan completed for wifi

connmanctl> connect wifi_88835ddee7af_5761727065644e45542d322e34_managed_psk
<This asks for a pwd enter you pwd and the it says connected>



   