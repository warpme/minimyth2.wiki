# Overview 

On-line updates system works with concept of rsync daemon running on public server providing updated files to MiniMyth2 appliances.
Selection of rsync was because:
* it can do incremental updates (only changed files are transfered)
* transfer of changed files is using compression (to save bandwidth)

For operation there is need to have rsync daemon running in chroot mode on public server. Files for on-line updates are provided by MiniMyth2 GAR build system.    
On-line full system updates for SD card & USB key booted systems uses rsync to syncing content of:
* remote '<strong>MM_MINIMYTH_ONLINE_UPDATES_URL</strong>/root/' to local '/initrd'
* remote '<strong>MM_MINIMYTH_ONLINE_UPDATES_URL</strong>/boot/' to local '/media/boot'.

Content of remote 'root' and 'boot' dirs is prepared by MiniMyth2 GAR build system
if '<strong>mm_INSTALL_ONLINE_UPDATES</strong>' is set to 'yes'. 
Location of these directories is defined by '<strong>mm_ONLINE_UPDATES</strong>' variable. 
These 2 directories should be available at root location of module 'mm2-updates' at rsync daemon running on remote server.

# Configuration
Exemplary of rsyncd.conf file for rsync daemon running on public on-line updates server:

`port = 7135`
`use chroot = yes`
`list = no`
`[mm2-updates]`
`path = <server path to place where GAR build system puts files pointed by mm_ONLINE_UPDATES>`
`read only = true`
