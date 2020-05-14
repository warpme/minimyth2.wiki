# OSD E-Mail Notify HOW-TO

For adding mail notification support, following procedure needs to be done:
1. Download [mailnotifier.rc](https://github.com/warpme/minimyth2/blob/master/html/minimyth/conf/mailnotifier.rc) config file
1. Edit mailnotifier.rc accordingly to Your e-mail account settings
1. Enable this functionality by uncommenting `MM_MAIL_NOTIFY_NEW_MAILS='600'` variable in `/var/lib/tftpboot/PXEclient/conf/<fe_host_name>/minimyth.conf` file
1. Customizations will work after next boot of appliance


