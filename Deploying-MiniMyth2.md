# NETWORK BOOT HOW-TO
 
## PXE boot overview 
In PXE based network boot, the following sequence occurs:
1. The appliance BIOS sends a BOOTP request to the DHCP server.
1. The DHCP server tells the appliance BIOS the IP address of the TFTP server and the location of the iPXE boot loader.
1. Appliance BIOS retrieves the iPXE boot loader from the TFTP server.
1. The appliance iPXE sends another DHCP request.
1. The DHCP server tells the iPXE boot loader the URL of the iPXE boot loader configuration file.
1. iPXE boot loader retrieves configuration file. The configuration file tells the iPXE boot loader the URL of the kernel file and the URL of the initial root file system file.
1. The iPXE boot loader retrieves the kernel and the inital root file system found at their respective URLs.
1. The iPXE boot loader passes control to the downloaded kernel.
1. Kernel file expands it’s initramfs and loads minimal set of drivers and creates RAM disk.
1. Kernel finally expands the root file system into RAM disk and starts normal init process which is detecting all hardware, loading drivers and starting MythTV Frontend.

## EXEMPLARY SERVER PREPARATION PROCEDURE

This is high level description of procedure to setup disk-less PXE boot from central server to MythTV Frontend appliance.
Note: Config files in below download link are assuming:

* TFTP/DHCP/WWW servers and MythTV master backend are on the same IP.
* Example config files are assuming IP address of machine with TFTP/DHCP/WWW servers and MythTV master backend is 192.168.1.254. 

If IP address of machine with TFTP/DHCP/WWW/MythTV is different than 192.168.1.254, You need to do appropriate changes in:

1. `/var/lib/tftpboot/PXEclient/ipxe.cfg/Default`
2. `/etc/dhcp/dhcpd.conf` 
  
If TFTP/DHCP/WWW servers have different IP than MythTV master backend, Minimyth2 config-less setup is not possible and user have to add appropriate statements in minimyth.conf file.



### SERVER PREPARATION      

Below is high level description of actions needed to setup PXE boot server: 

1. Download PXE-Bootloaders-and-Configs file. Unpack it.
1. Install, enable start at boot: TFTP/DHCP/HTTP servers 
1. Copy content of: ./pxe-bootloaders-and-configs/ubuntu/var/lib/tftpboot/ to {root} of Your TFTP server
1. Add DHCP statements like in ./pxe-bootloaders-and-configs/ubuntu/etc/dhcp/dhcpd.conf to Your’s DHCP config. Adjust IP addressing to Your’s needs.
1. Enable alias to `/var/lib/tftpboot/PXEclient` as `minimyth2` in Your’s HTTP server. 
1. Enable HTTP PUT to `/var/lib/tftpboot/PXEclient/conf-rw` on Your’s HTTP server.
1. Download MiniMyth2 PXE image (acordingly to your backend version), unpack and put contents into `/var/lib/tftpboot/PXEclient/boot.img/` directory
1. Make sure mysql bind address in `/etc/mysql/my.conf` is set to Your’s machine IP (not 127.0.0.1)


### APPLIANCE PREPARATION

1. Power-on appliance and enter BIOS.
1. Under boot devices options, enable `boot from LAN`.
1. Under boot sequence options, make sure `boot from LAN` is first option to boot from.
1. If You want to wake-up Frontend appliance from IR remote, under BIOS USB options enable `USB wake from S3` option.
1. If Your appliance hardware has on-board integrated graphics (i.e. ION/ION2), make sure Video RAM is set to 512M (otherwise playback HD content might be problematic).
1. Save BIOS settings.
1. Make sure Frontend appliance has network connection to PXE boot machine.
1. Power-on appliance.

Now You should see:

* Appliance BIOS is asking server for IP.
* Server is assigning IP to Frontend appliance.
* Appliance quickly downloading iPXE loader.
* Appliance start to download http://{IP address}/minimyth2/boot.img/kernel
* Appliance start to download http://{IP address}/minimyth2/boot.img/rootfs
* Appliance start to draw splash screen with progress bar.
* Appliance shows MythTV setup screen.


