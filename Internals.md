miracast specification is implemented on miraclecast by:

- [[miracle-wifid]]: Is a daemon which spawns a `wpa_supplicant` with special configuration to pair with other devices by Wifi P2P and manage dhcp on created network
- [[miracle-sinkctl]]: Is a controller connected to `miracle-wifid` which selects interface to use and manage RSTP communication, program to play audio/video screening and UIBC (input on source from sink) interaction.
- [[miracle-wifictl]]: Is a controller connected to `miracle-wifid` to use miraclecast as source (implementation not finished) 
- [[miracle-gst]] and [[gstplayer]]: Players for streamed video
- [[miracle-uibcctl]]: Is a controller runned in parallel with `gstplayer` to send input events
  