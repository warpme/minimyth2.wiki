## Overview

This function was developed with aim that user will control it's all audio/video/MythTV equipment with help of single remote. 

Generally, external equipment control allows turning on/off an TV and Audio system when user sleeps/resumes MythTV appliance.

Build-in External equipment control allows to conveniently deal with following scenarios: 

* MythTV appliance is connected to TV and uses TV’s internal audio speakers (so both video and audio content is played on TV) 
* MythTV appliance is connected to TV and to external audio system (so picture is played on TV, while audio is played on audio system) 

MiniMyth2 has also ability to save power when MythTV is in idle (no any playback). When idle period crosses defined value - Minimyth2 will turn-off TV and Audio system for save power. It will  put itself into sleep (suspend-to-RAM) mode. 

Additionally, Minimyth2 has extended power saving support for scenario with audio-only playback. When user has separate TV and Audio system - there might be situations when keeping TV working is not needed as system plays only audio. In such case, after reaching remote/keyboard idle time, Minimyth2 will automatically turn-off TV but will keep Audio system turned ON. Any key-press on remote/keyboard will turn ON TV again allowing user to control audio playabck. 

Here are more details how to setup this function. 

## MORE DETAILS

### How it works
External equipment control implemented with help of following functions: 

* Build-in IR blaster support which allows MythTV to control external equipment by this equipment remote controls 
* Simple scripting language allowing to define command sequences allowing to realize some basic multiple equipment control scenarios 
* Integration of Minimyth2 & MythTV control with external equipment control. 
* Extendability in Minimyth2 configuration allowing to add new external equipment types which user wants to control.Next paragraphs will shortly descrive each of above functions. 

### Build-in IR-blaster support. 

Minimyth2 has build-in IR balster support which is based on LIRC. It has also build-in daemon which allows to send even very long sequences of commands to multiple equipment in background. This allows user to trigger external equipment reconfiguration in background without any interruptions in normal MythTV usage. Minimyth2 has build-in IR blaster support for some equipment. Additional equipment can be added with help of MM_LIRC_FETCH_IRBLASTER_CONF variable in minimyth.conf file.

### Simple scripting language. 

Minimyth2 has build-in ver simple scripting language allowing to define external equipment control sequences. This allows i.e realization following sequence when user resumes Minimyth2 MythTV appliance:

1. turn on TV 
1. wait 2sec 
1. select appropriate HDMI input on TV 
1. turn-on Amplituner 
1. wait 1sec 
1. make Volume down 
1. select appropriate input

For examples how to write such sequences, please look on minimyth.conf section related to external equipment control. 

### Integration with MythTV 

This function allows coordination Minimyth2 MythTV appliance sleep/resume/power saving with external equipment (TV and Audio system) control. It's basic functionality was described at beginning of this page. 

### Extendability allowing to add new equipment types 

Minimyth2 has build-in very-few external equipment definitions (generic SHARP & SAMSUNG TV's and SONY amplituners). There is ability to ask Minmyth2 to download (at boot time) file from central server location which contains additional external equipment definitions. General procedure is following:

* Appropriate remote should be found at http://lirc.sourceforge.net/remotes/.
* Found IR remote config should be put as lircd-irblaster.conf into conf-ro directory on WEB server.
* minimyth.conf file should contain MM_LIRC_FETCH_IRBLASTER_CONF=‘yes’.
* minimyth.conf should also contain command sequences which have references to IR remote(s) name(s) defined in lircd-irblaster.conf and will be controlling external equipment.

