# PENGEE

Apps for SPAppstore, the app installer for the head unit.

## Apps

| App | Version | Units | Description |
| --- | --- | --- | --- |
| [SensNES](docs/SensNES.md) | 0.2.0 | 3.0, 3.2 | Nintendo Entertainment System for the head unit |
| [SenSNES9x](docs/SenSNES9x.md) | 0.1.0 | 3.0, 3.1, 3.2 | Super Nintendo Entertainment System for the head unit |
| [SensusProbe](docs/SensusProbe.md) | RH | 3.2 | Storage inventory + selective eMMC/NOR capture |

## Add this repository

In SPAppstore, open **Repositories**, press **Add repository** and type this
repository's GitHub name, `user/repo`, or the web address of this folder.

## For the maintainer

`repo-tool.py` is in the `tools` folder of SPAppstore (a local copy lives in
this folder, untracked); `docs/repositories.md` there explains it.

    python repo-tool.py add    . path/to/app-folder --version 1.0.0 --summary "What it does"
    python repo-tool.py check  .
    python repo-tool.py test   .        # installs every app with the real Store service, on a PC
    python repo-tool.py remove . "App name"

Commit `spappstore.json` and `packages/` and push: the Store reads the published files.
