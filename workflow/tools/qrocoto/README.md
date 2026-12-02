# qrocoto
https://github.com/RRFSx/qrocoto

Scripts that wrap the `rocoto*` commands to check and drive a workflow **Q**uickly. Run them from `EXPDIR` after `source qrocoto/load_qrocoto.sh`.

- `rrun`, `rstat`, `rinfo`: run rocotorun / show status / show general workflow info
- `rboot`, `rcheck`, `rwind`, `rcomplete` `<YYYYMMDDHHMM> <tasks>|-m=<metatasks>`, e.g. `rwind 202405270100 prep_ic,jedivar`
- `rtasks <tasks>`: status of tasks across cycles
- `taskinfo <YYYYMMDDHH> <task>`: log file and COM output locations
- `finddirs`: exp, logs, com and stmp directories
- `checkxml`: list tasks, metatasks and cycledefs in the xml
- `bkg_rrun [seconds]`: run `rrun` repeatedly (default 180 s)
- `bkg_rrun_and_notify [seconds] [email=<seconds>] [address] [tag]`: same, with periodic keep-alive emails
- `prep_satbias.sh <YYYYMMDDHH> [satbias_path]`: stage initial satbias files

Check [Detailed Instructions](https://github.com/rrfsx/qrocoto/wiki/qrocoto) for more.
