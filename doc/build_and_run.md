# 1. Build
```
which git-lfs 2>/dev/null ||  module load git-lfs
GIT_LFS_SKIP_SMUDGE=1 git clone -b rrfs-mpas-jedi --recursive https://github.com/NOAA-EMC/rrfs-workflow
cd rrfs-workflow/sorc
./build.all
```
Notes:
1. `git-lfs` is required for cloning RDASApp.
2. `GIT_LFS_SKIP_SMUDGE=1` skips the JEDI ctest data, which rrfs-workflow does NOT need. This avoids checkout failures when JCSDA repositories exceed their LFS budget.
3. If you only run cold start forecasts without data assimilation, run `./build.all noda`.

# 2. Set up an experiment
```
cd ../workflow
cp exp/exp.conus12km exp.conus12km   # pick a template from exp/
vi exp.conus12km                     # usually change OPSROOT, ACCOUNT, QUEUE, PARTITION
source tools/load_pyDAmonitor.sh
./setup_rocoto.py exp.conus12km
```
- Templates are in `workflow/exp/`. The `*_enkf` files set up the ensemble part of an experiment, which has its own `EXPDIR`.
- `OPSROOT` is a convenient top directory for `EXPDIR`, `COMROOT` (outputs and logs) and `DATAROOT` (task work directories). You may set these separately.
- `setup_rocoto.py` creates `EXPDIR` with `rrfs.xml`, `run_rocoto.sh`, `exp.setup` and the `qrocoto/` tools. If `EXPDIR` already exists, it is first backed up to `${EXPDIR}_oldNNNN`.
- Settings in an optional `workflow/config.override` file override the exp file.
- For radiance DA (`DO_JEDI=true` with `SAT_USELIST` set), prepare the initial satbias files as printed by the setup script:
  ```
  cd $EXPDIR && source qrocoto/load_qrocoto.sh && prep_satbias.sh YYYYMMDDHH
  ```
- For realtime runs, set `REALTIME=true`. Realtime runs under role accounts should be coordinated with the POC of each run.

If setup fails or produces an incorrect `rrfs.xml`, your environment may export conflicting variables or modules. Start from a fresh terminal or run `module purge`.

# 3. Run and monitor an experiment
rrfs-workflow uses [rocoto](https://christopherwharrop.github.io/rocoto/). Each `rocotorun` call submits ready tasks, so it must be repeated until the experiment finishes. Use one of the following methods.

### 3.1 qrocoto (recommended for retro runs)
```
cd $EXPDIR
source qrocoto/load_qrocoto.sh   # also loads rocoto
bkg_rrun                         # runs `rrun` (rocotorun) every 3 minutes; use tmux/screen to keep it alive
```
Common commands:
| Command | Purpose |
|---|---|
| `rrun` | run `rocotorun` once |
| `rstat [YYYYMMDDHHMM]` | workflow status (current active cycle by default) |
| `rcheck YYYYMMDDHHMM task` | why a task has (not) been submitted |
| `rwind` / `rboot` / `rcomplete` `YYYYMMDDHHMM task` | rewind / boot / mark complete a task |
| `taskinfo YYYYMMDDHH task` | log file and COM output locations of a task |
| `finddirs` | `exp`, `logs`, `com` and `stmp` directories |

See the [qrocoto README](../workflow/tools/qrocoto/README.md) for more.

### 3.2 crontab / scrontab
`run_rocoto.sh` (under `EXPDIR`) loads rocoto and runs `rocotorun` once. Its header contains a ready-to-use entry for your platform:
- Most platforms: `crontab -e`, then add e.g. `*/5 * * * * $EXPDIR/run_rocoto.sh`
- Gaea C6/C7: `scrontab -e`, then copy the `#SCRON` block from the header. Fill in your account and email, and uncomment the last line, which calls `run_rocoto.sh foreground`.

Remove the entry when the experiment is complete.
