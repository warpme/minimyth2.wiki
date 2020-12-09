## Overview

It allows to use OSD for displaying basic information about:

* Current on-going recordings 
* Basic Frontend hardware status like CPU and System temperatures, fans, frontend uptime and resources consumption for major software tasks like mythfrontend process or Xorg server. 
* Basic MythTV server hardware status like CPU and System temperatures, fans, frontend uptime and resources consumption for major software tasks like mythfrontend process or Xorg server. 
* Next recordings which are scheduled by MytTV backend. 

This function was implemented with assumption that MythTV Frontend and Backend are running on the same machine or on separate machines. 

As usually there is always too small amount of free buttons no remote - this function is controlled by single IR remote button KEY_STAR with following mapping:

* single press: show current on-going recordings 
* double-press:  show basic Frontend status 
* triple-press: show basic server Backend status 
* quad-press: show list of up-coming recordings 

### HOW IT WORKS
Function uses simple perl script for gathering CPU/Sys temps,fans and uptime by parsing output of "sensors" and "uptime" commands. For current on-going and next recordings, script parses status XML file downloaded from remote BE. After parsing desired data, script sends XML data structure towards FE via UDP and Frontend sows info on OSD screen. 

### How to setup it 

For proper operation of his function, following conditions must be fulfilled: 

1. Backend system should have installed lm_sesnsors and uptime packages. 

1. lm_sensors configuration (usually sensors.conf) should provide CPU/SYS temps/fans with following labels:

> * "CPU Temp" or "CPU Temp[1|2]" or "core0[1|2|3] 
> * "Sys Temp" 
> * "CPU Fan" 
> * "Sys Fan" 

3. Minimyth2 should be able to execute remote shell commands on Backend machine. 

This requires ssh infrastructure to be correctly setup on Backed machine. It means  correct setup of SSH RSA keys on Backend machine. 
Minimyth2 has already build-in SSH RSA private key for this. 
Corresponding public key which should be installed on Backend machine can be downloaded from Download section and should be added to Backend's `/root/.ssh/authorized_keys` file. 
Added entry should look like this: 

`from="192.168.1.0/24" ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDAOZRnxNV8+Bh+3dU/tQAz3p2LN4AaMmg+HkqDrk9huIYg52wAaLYtCv7VvQEn8dszv8qiKu 
5QifW6FxVyHp4uSIJcHDo/bYfXVZnLrbU3pcNoefKsn8t2ELUQ51VnLw6KUKhgoh6ORUaiPZrR3GmcUmvh77Oc67QSmvhhPz7G1Li699LC9ujwxi9h8nG7c4J4D4Za1EtAec 
pq1RwMZ7uOIYNaUipADge+pPkuvZF6IVwwWXlma0+b2SFOt2HwjQFTfNvqi5RrI+esJn7B/qCe8rihmgHZ9JpfWvF3wUARuIG1p3F+QiPZiGLyu3OPwBNO9xDOKQZ5EcbglV 
Io20Wd Minimyth2`

**IMPORTANT: **For security reasons, it is very important to narrow number of hosts allowed to access Backend machine with this certificate. Ideal solution is to have separated IP subnetwork for all (and only) Frontends and add this IP subnetwork prefix to "from=" field in above certificate. 