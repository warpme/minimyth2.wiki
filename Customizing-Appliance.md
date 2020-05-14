# BASIC APPLIANCE CUSTOMIZATION HOW-TO
 
 Basic customization of MiniMyth2 MythTV frontend appliance usually is addressing following areas:
* Adding favorite theme
* Create minimyth.config file holding customize Minimyth2 settings
* Adding AirPlay RAOP certificate
* Adding Wunderground certificate

## Adding Your favorite theme
1. `sudo mkdir /var/lib/tftpboot/PXEclient/conf/default/themes`
1. Download MiniMyth2 theme archive or prepare Your own theme .sfs archive.
1. `cp <theme>.sfs  /var/lib/tftpboot/PXEclient/conf/default/themes/Default.sfs`

## Create main Minimyth2 appliance settings file
1. `sudo mkdir /var/lib/tftpboot/PXEclient/conf/<fe_host_name>`
1. Download vanilla [minimyth.conf](https://github.com/warpme/minimyth2/blob/master/html/minimyth/conf/minimyth.conf) file
1. Edit minimyth.conf accordingly to Your needs
1. `cp minimyth.conf  /var/lib/tftpboot/PXEclient/conf/<fe_host_name>/`
1. Customization will work after next boot of appliance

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