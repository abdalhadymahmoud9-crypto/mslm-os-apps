# MSLM OS: Islamic apps

The offline Islamic apps of MSLM OS, with their tests and user guides. MSLM OS is an Arabic-first Linux system built on Arch Linux and KDE Plasma. Website: https://mslm-os.vercel.app

This repository holds only the apps and their docs. The system, installer and ISO build are not part of it.

## Apps (`modules/`)
Each app is one folder with a `manifest.json`, an `index.html` and an icon. They work offline, with no network requests.
- `prayer`: prayer times and adhan
- `quran`: Quran reader
- `adhkar`: morning, evening and after-prayer adhkar
- `qibla`: qibla direction

## Tests (`tests/`)
- `python3 tests/check_modules.py` checks every module: manifest, files, no network requests, JS syntax (when node is installed), RTL and language attributes, and the Quran credit notice.
- `tests/post_install_check.sh` and `tests/POST-INSTALL.md`: checks to run in a VM after the first boot of an installed system.
- `tests/first-boot-checklist.md`: a manual checklist for a fresh install.

## Docs (`docs/`)
- `USER-GUIDE.en.md`, `USER-GUIDE.ar.md`, `USER-GUIDE.system.ar.md`: short user guides.
- `VERIFY-ISO.md`: how to check an ISO download with its SHA256 checksum.

## Status
MSLM OS is in preview (0.1). The apps are tested offline and in a software-rendered VM, not on real hardware.

## Licence
MIT for the code (see `LICENSE`). The Quran text (CC BY 3.0), the adhan audio (CC BY-SA 4.0), the adhkar data (MIT) and the places data (CC BY 4.0) keep their own licences: see `NOTICE.md`.
