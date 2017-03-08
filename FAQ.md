* My setup didn't work, how can I send info about my system? [Log for support](#log-for-support)
* What dependencies are required for ubuntu? [Ubuntu requirements](#ubuntu-requirements)

#### Log for support

        $ sudo journalctl -f |& tee journal.log
        $ sudo miracle-wifid --log-level trace |& tee wifid.log
        $ sudo miracle-sinkctl --log-level trace |& tee sink.log

add `wifid.log`, `sink.log` and `journal.log` to a zip and upload to a new or existing issue. Is handy to include exact command line used `miracle-wifid --log-level trace` `miracle-sinkctl --log-level trace run 3` etc. 

#### Ubuntu requirements