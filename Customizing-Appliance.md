# BASIC APPLIANCE CUSTOMIZATION HOW-TO
 
 Basic customization of MiniMyth2 MythTV frontend appliance usually is addressing following areas:
* Adding favorite theme
* Modifying minimyth.config file holding customize Minimyth2 settings
* Adding AirPlay RAOP certificate
* Adding Wunderground certificate

## How MiniMyth2 gets it's config files
MiniMyth2 seeks (and reads if found) external config and resource files in following order:
1. `conf-ro` dir on TFTP server: `<root dir on TFTP server>/conf/<fe_host_name>/`
1. `default` configs dir on TFTP server: `<root dit on TFTP server>/conf/default/`
1. `/BOOT` partition on SD card / USB key

You can freely mix destinations of storing of various config / resource files. i.e. You can store custom minimyth.conf on SD card, while theme.sfs on conf-ro dir on TFTP server.  

## Adding Your favorite theme

1. Download MiniMyth2 theme archive or prepare Your own theme .sfs archive.
1. Store it on TFTP server in `conf-ro` or in `default` dir or on `/BOOT` partition on SD card. i.e. for `default` dir you can:
* `sudo mkdir /var/lib/tftpboot/PXEclient/conf/default/themes`
* `cp <theme>.sfs  /var/lib/tftpboot/PXEclient/conf/default/themes/Default.sfs`

## Create main Minimyth2 appliance settings file
1. Download vanilla [minimyth.conf](https://github.com/warpme/minimyth2/blob/master/html/minimyth/conf/minimyth.conf) file
1. Edit minimyth.conf accordingly to Your needs
1. Store it on TFTP server in `conf-ro` or in `default` dir or on `/BOOT` partition on SD card. i.e. for `default` dir you can:
* `cp minimyth.conf  /var/lib/tftpboot/PXEclient/conf/<fe_host_name>/`
Customization will work after next boot of appliance

## Adding AirPlay RAOP certificate
1. Find on Internet and download RAOPkey.rsa file
1. `cp RAOPkey.rsa /var/lib/tftpboot/PXEclient/conf/<fe_host_name>/`
1. Enable/uncomment in minimyth.conf MM_AIRPLAY_ENABLED=‘yes’
1. Customization will work after next boot of appliance

## ADDING WUNDERGROUND CERTIFICATE
1. Generate certificate on Wunderground site. Create file named wunderground.key and copy certificate in this file
1. `cp wunderground.key /var/lib/tftpboot/PXEclient/conf/<fe_host_name>/`
1. Enable/uncomment in minimyth.conf MM_WUNDERGROUND_KEY=‘yes’
1. Customization will work after next boot of appliance