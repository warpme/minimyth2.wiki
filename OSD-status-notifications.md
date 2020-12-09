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