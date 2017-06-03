* My setup didn't work, how can I send info about my system? [Log for support](#log-for-support)
* What dependencies are required for ubuntu? [Ubuntu requirements](#ubuntu-requirements)
* Is my hardware supported? [Checking hardware](#does-my-hardware-supports-miraclecast-requirements)
* How to run on a raspberry pi? [raspberry pi instructions](#raspberry-pi-instructions)

#### Does my hardware supports miraclecast requirements:

Check it running [res/test-hardware-capabilities.sh](https://github.com/albfan/miraclecast/blob/master/res/test-hardware-capabilities.sh)

#### Log for support

    $ sudo journalctl -f |& tee journal.log
    $ sudo miracle-wifid --log-level trace |& tee wifid.log
    $ sudo miracle-sinkctl --log-level trace --log-journal-level trace |& tee sink.log

add `wifid.log`, `sink.log` and `journal.log` to a zip and upload to a new or existing issue. Is handy to include exact command line used `miracle-wifid --log-level trace` `miracle-sinkctl --log-level trace run 3` etc. 

Security concerns: If you're afraid to upload your mac address on logs, add this filter before tee

    sed 's/..:..:..:..:..:../00:00:00:00:00:00/g'

to hide your mac address.

To provide logs for dbus you can use

    $ sudo dbus-monitor --system |& tee dbus.log

#### Ubuntu requirements

    - ubuntu-restricted-extras
    - gstreamer1.0
    - libglib2.0-dev 
    - libreadline-dev
    - libudev-dev
    - libsystemd-dev
    - libusb-dev
    - build-essential

optional:

    - git
    - check
    - cmake

### Raspberry pi instructions

See details on [[raspberry pi 3]]