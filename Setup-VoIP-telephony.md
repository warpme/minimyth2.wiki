# Overview
MiniMyth2 offers very basic support to receiving/making calls via SIP based VoIP telephony. Functionally it means that i.e. when there is incoming call - MiniMyth2 frontend will:
* pause playback
* display OSD with 4 choices
> * key1 on remote: receive incoming call
> * key2 on remote: reject, resume playback and play voice-mail
> * key3 on remote: reject, play voice-mail & listen 
> * key4 on remote: reject and resume playback
* act accordingly to choice.
Voice communication is realised by speakers connected to MiniMyth2 fronted (the same used as audio output in all MythTV functions) and microphone connected to MiniMyth2 frontend (currently only analog Mic was tested)

# How It Works
MiniMyth2 has build-in simple SIP daemon. This MiniMyth2 build-in SIP daemon will:
* register to local SIP server (i.e. Asterisk running on Your backed)
* connect to MiniMyth2 connected audio speakers and microphone for audio channel
* control MythTV frontend (displaying OSD, controlling playback, showing phone-book, playback voice-mails)
* listen remote keys to receive user commands
  
# Setup
To have working Sip telephony - basically You need to:
1. setup central local SIP server (i.e. Asterisk)
1. manage to get working Mic connected to MiniMyth2 frontend
1. enable & configure SIP VoIP client function in MiniMyth2

## Local SIP server setup
I developed MiniMyth2 VoIP functionality using Asterisk as local SIP server. In my setup it is asterisk package installed on my home central server which also runs MythTV backend.
Following configuration was need to get my local SIP server working with multiple MiniMyth2 frontends and also with public VoIP provider offering me public phone number usable as normal public phone number for incoming and outgoing calls:

* [ari.conf](https://raw.githubusercontent.com/warpme/minimyth2/master/html/minimyth/conf/asterisk/ari.conf)
* [cli.conf](https://raw.githubusercontent.com/warpme/minimyth2/master/html/minimyth/conf/asterisk/cli.conf)
* [extensions.conf](https://raw.githubusercontent.com/warpme/minimyth2/master/html/minimyth/conf/asterisk/extensions.conf)
* [modules.conf](https://raw.githubusercontent.com/warpme/minimyth2/master/html/minimyth/conf/asterisk/modules.conf)
* [sip.conf](https://raw.githubusercontent.com/warpme/minimyth2/master/html/minimyth/conf/asterisk/sip.conf)

Rest of Asterisk configuration files are can be factory default (they are my working setup).
With above config You should be able to (after starting Asterisk):
* register with Your public IP VoIP telephony provider
* connect local SIP phone to this local SIP server
* make local-to-local and local-to-public VoIP phone calls

## Setup Mic connected to MiniMyth2 frontend
to be added in future

## Setup & Configure MiniMyth2 VoIP client
To Setup & Configure MiniMyth2 VoIP client You need to do following steeps:
* First You need to configure MiniMyth2 SIP client by editing 
[sip-daemon.conf](https://raw.githubusercontent.com/warpme/minimyth2/master/html/minimyth/conf/sip-daemon.conf).
Key parameters to edit are:
`sip_registrar                = <IP addr. of Asterisk SIP server>`
`user                         = konto-201[202..208]`
`password                     = <local_pass set in Asterisks sip.conf>`
Their values should be corresponding to values You set in Asterisk config.
When You correctly fill this file - You need to put in in conf-ro dir.
* Next You may edit phone-book and add desired phones numbers:
[phone-book.xml](https://raw.githubusercontent.com/warpme/minimyth2/master/html/minimyth/conf/phone-book.xml)
When You correctly fill this file - You need to put in in conf-ro dir.
* Last steep is enable VoIP SIP feature in minimyth.conf file by adding: `MM_VOIP_ENABLED='yes'`
and `MM_VOIP_LOAD_CONFIG='yes'`
