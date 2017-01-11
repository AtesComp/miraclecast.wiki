* [My setup didn't work, how can I send info about my system?](#log-for-support)

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

a

* [My setup didn't work, how can I send info about my system?](https://github.com/albfan/miraclecast/wiki/FAQ#log-for-support)


        $ sudo journalctl -f |& tee journal.log
        $ sudo miracle-wifid --log-level trace |& tee wifid.log
        $ sudo miracle-sinkctl --log-level trace |& tee sink.log

add `wifid.log`, `sink.log` and `journal.log` to a zip and upload to a new or existing issue