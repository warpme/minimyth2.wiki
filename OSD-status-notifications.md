## Overview

It allows to use OSD for displaying basic information about:

* Current on-going recordings 
* Basic Frontend hardware status like CPU and system temperatures, fans, frontend uptime and resources consumption for major software tasks like mythfrontend process or Xorg server. 
* Basic MythTV server hardware status like CPU and system temperatures, fans, frontend uptime and resources consumption for major software tasks like mythfrontend process or Xorg server. 
* Next recordings which are scheduled by MytTV backend. 

This function was implemented with assumption that the MythTV Frontend and Backend could be running on the same machine or on separate machines. 

As usually there is always too few free buttons on the remote - this OSD status function is controlled by using the single IR remote button KEY_STAR with following mapping:

* single press: show current on-going recordings 
* double-press: show basic Frontend status 
* triple-press: show basic server Backend status 
* quad-press: show list of up-coming recordings 

### HOW IT WORKS
The OSD status function uses simple perl script for gathering CPU/system temperatures, fans and uptime by parsing output of "sensors" and "uptime" commands. For the current on-going and next recordings, the script parses status XML file downloaded from remote backend. After parsing desired data, the script sends the XML data structure to the frontend via UDP and frontend shows the information on the OSD screen. 

### How to setup it 

For proper operation of the OSD status function the following conditions must be fulfilled: 

1. Backend system should have installed lm_sensors and uptime packages. 

1. lm_sensors configuration (usually sensors.conf) should provide CPU Temp/Sys Temp/Fan with following labels:

> * "CPU Temp" or "CPU Temp[1|2]" or "core0[1|2|3] 
> * "Sys Temp" 
> * "CPU Fan" 
> * "Sys Fan" 

3. Minimyth2 should be able to execute remote shell commands on Backend machine. 

This requires ssh infrastructure to be correctly setup on the Backend machine. It means correct setup of SSH RSA keys on Backend machine. 
Minimyth2 already has a built-in SSH RSA private key for this. 
The corresponding public key (from the frontend) should be installed on Backend machine and can be downloaded from Download section and should be added to Backend's `/root/.ssh/authorized_keys` file. 
Added entry should look like this: 

`from="192.168.1.0/24" ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDAOZRnxNV8+Bh+3dU/tQAz3p2LN4AaMmg+HkqDrk9huIYg52wAaLYtCv7VvQEn8dszv8qiKu 
5QifW6FxVyHp4uSIJcHDo/bYfXVZnLrbU3pcNoefKsn8t2ELUQ51VnLw6KUKhgoh6ORUaiPZrR3GmcUmvh77Oc67QSmvhhPz7G1Li699LC9ujwxi9h8nG7c4J4D4Za1EtAec 
pq1RwMZ7uOIYNaUipADge+pPkuvZF6IVwwWXlma0+b2SFOt2HwjQFTfNvqi5RrI+esJn7B/qCe8rihmgHZ9JpfWvF3wUARuIG1p3F+QiPZiGLyu3OPwBNO9xDOKQZ5EcbglV 
Io20Wd Minimyth2`

**IMPORTANT: **For security reasons, it is very important to narrow number of hosts allowed to access Backend machine with this certificate. Ideal solution is to have separated IP subnetwork for all (and only) Frontends and add this IP subnetwork prefix to "from=" field in above certificate. 