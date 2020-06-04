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
* ari.conf

`[general]`
`enabled = no        ; When set to no, ARI support is disabled.`

* cli.conf

`[startup_commands]`
`sip set debug on = yes`
`core set verbose 3 = yes`
`core set debug 1 = yes`

* extenssions.conf

`; replace <sip_account_id> to Yours SIP accout ID from your public SIP VoIP provider`

`[wyjscie]`
`include => miejskie`
`include => wewnetrzne`

`[miejskie]`
`;połaczenia na numer alarmowy`
`exten => 112,1,Dial(Sip/${EXTEN}@halonet)`
`;połaczenia wychodzace reszta`
`exten => _XXX.,1,NoOp()`
`exten => _XXX.,n,Gotoif($[!${REGEX("^[0-9]{3}$" ${CALLERID(num)})}]?clip-dla-przekierowan)`
`exten => _XXX.,n,Goto(clip-${CALLERID(num)})`

`; dla numeru 201 ustawia CPA na 48320000015 i bedzie prezentowany`
`exten => _XXX.,n(clip-201),Set(CALLERID(num)=48320000015)`
`exten => _XXX.,n,Goto(koniec-sprawdzania-clipa)`

`; dla numeru 202 ustawia CPA na 48320000016 i bedzie prezentowany`
`exten => _XXX.,n(clip-202),Set(CALLERID(num)=48320000016)`
`exten => _XXX.,n,Goto(koniec-sprawdzania-clipa)`

`; dla numeru 203 ustawia CPA na 48320000017 ale bedzie zastrzezony`
`exten => _XXX.,n(clip-203),Set(CALLERID(num)=48320000017)`
`exten => _XXX.,n,Goto(koniec-sprawdzania-clipa)`

`; dla numeru 204 ustawia CPA na 48320000018 i bedzie prezentowany`
`exten => _XXX.,n(clip-204),Set(CALLERID(num)=48320000016)`
`exten => _XXX.,n,Goto(koniec-sprawdzania-clipa)`

`; dla numeru 205 ustawia CPA na 48320000019 i bedzie prezentowany`
`exten => _XXX.,n(clip-205),Set(CALLERID(num)=48320000016)`
`exten => _XXX.,n,Goto(koniec-sprawdzania-clipa)`

`; dla numeru 206 ustawia CPA na 48320000019 i bedzie prezentowany`
`exten => _XXX.,n(clip-206),Set(CALLERID(num)=48320000016)`
`exten => _XXX.,n,Goto(koniec-sprawdzania-clipa)`

`; dla numeru 207 ustawia CPA na 48320000019 i bedzie prezentowany`
`exten => _XXX.,n(clip-207),Set(CALLERID(num)=48320000016)`
`exten => _XXX.,n,Goto(koniec-sprawdzania-clipa)`

`; dla numeru 208 ustawia CPA na 48320000019 i bedzie prezentowany`
`exten => _XXX.,n(clip-208),Set(CALLERID(num)=48320000016)`
`exten => _XXX.,n,Goto(koniec-sprawdzania-clipa)`

`exten => _XXX.,n(clip-dla-przekierowan),Set(CALLERID(num)=48320000015)`
`exten => _XXX.,n(koniec-sprawdzania-clipa),NoOp()`

`; wywałoanie połaczenia`
`exten => _XXX.,n,Dial(Sip/${EXTEN}@halonet,60,tT)`

`[wewnetrzne]`
`exten => _[2-8]XX,1,Dial(SIP/konto-${EXTEN},30,tTk)`
`exten => _[2-8]XX,n,Hangup()`

`[przychodzace]`
`;exten => 48320000015,1,GoTo(wewnetrzne,201,1)`
`;exten => 48320000016,1,GoTo(wewnetrzne,202,1)`
`;exten => 48320000017,1,GoTo(wewnetrzne,203,1)`

`;Route all incommng calls to 201`
`;exten => <sip_account_id>,1,GoTo(wewnetrzne,201,1)`

`;Ring incomming calls on all local accounts`
`exten => <sip_account_id>,1,Dial(SIP/konto-201&SIP/konto-202&SIP/konto-203&SIP/konto-204&SIP/konto-205&SIP/konto-206&SIP/konto-207&SIP/konto-208, 20)`

* modules.conf

`[modules]`
`autoload=yes`
`noload => pbx_gtkconsole.so`
`load => res_musiconhold.so`
`noload => chan_alsa.so`
`noload => chan_console.so`
`noload => res_ari_events.so`
`noload => res_config_pgsql.so`
`noload => res_config_ldap.so`

* sip.conf

`; Usually public SIP VoIP provider wprovides You SIP service URL like:`
`; <sip_account_id>:<sip_account_pass>@<sip_account_domain>`
`; replace <sip_account_id> to Yours SIP accout ID from your public SIP VoIP provider`
`; replace <sip_accout_pass> to Yours SIP accout password from your public SIP VoIP provider`
`; replace <sip_accout_domain> to Yours public SIP VoIP provider domain`
`;`
`; for local SIP phones and MiniMyth2 frontends replace <local_pass> with password to access`
`; by local SIP clients`

`[general]`
`register => <sip_account_id>:<sip_account_pass>@<sip_account_domain>/<sip_account_id>`
`trustrpid = no`
`sendrpid = yes`
`exten => _.,1,GoTo(przychodzace,${SIP_HEADER(To):5:11},1})`
`; config for out-bound SIP calls`
`[halonet]`
`type=friend`
`host=<sip_account_domain>`
`defaultuser=<sip_account_id>`
`secret=<sip_account_pass>`
`fromuser=<sip_account_id>`
`disallow=all`
`allow=g722`
`allow=alaw`
`allow=ulaw`
`directmedia=no`
`qualify=yes`
`insecure=invite`
`context = przychodzace`
`; template for local SIP account with common params. for all local accouts`
`[szablon](!)`
`type=friend`
`host=dynamic`
`context = wyjscie`
`disallow = all`
`allow=g722`
`allow=alaw`
`allow=ulaw`
`directmedia=no`
`accountcode=<sip_account_id>`
`deny=0.0.0.0/0.0.0.0`
`qualify=yes`
`permit=0.0.0.0/0.0.0.0`
`dtmfmode=rfc2833`
`call-limit=1`
`; local accouts with per-accout speciffic params.`
`[konto-201](szablon)`
`secret=<local_pass>`
`callerid=<201>`

`[konto-202](szablon)`
`secret=<local_pass>`
`callerid=<202>`

`[konto-203](szablon)`
`secret=<local_pass>`
`callerid=<203>`

`[konto-204](szablon)`
`secret=<local_pass>`
`callerid=<204>`

`[konto-205](szablon)`
`secret=<local_pass>`
`callerid=<205>`

`[konto-206](szablon)`
`secret=<local_pass>`
`callerid=<206>`

`[konto-207](szablon)`
`secret=<local_pass>`
`callerid=<207>`

`[konto-208](szablon)`
`secret=<local_pass>`
`callerid=<208>`

Rest of Asterisk configuration files are are factory default (in my working setup).
With above config You should be able to (after starting Asterisk):
* register with Your public IP VoIP telephony provider
* connect local SIP client to local server
* make local-to-local and local-to-public VoIP phone calls

## Setup Mic connected to MiniMyth2 frontend
to be added in future

## Setup & Configure MiniMyth2 VoIP client
to be added in future