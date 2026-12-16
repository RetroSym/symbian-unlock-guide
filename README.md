# Symbian Unlock Guide

A personal, step-by-step reference for **hacking (unlocking) Nokia Symbian phones** with
**EasyHackKit 2.0** — so old phones can install software again in an era where the official
certificate servers are long gone.

> "Hacking" here does **not** mean breaking into anything. On Symbian it means removing the
> phone's **Platform Security** restrictions so it will install unsigned apps and give full
> access to the protected system folders. See [docs/01-overview.md](docs/01-overview.md).

---

## Who this is for

My own phones, documented so I can repeat the process years from now:

| Phone | Symbian version | Wizard selection | Extra step? |
|-------|-----------------|------------------|-------------|
| **Nokia N79** | S60v3 **FP2** | "Other platforms" | No |
| **Nokia N82** | S60v3 **FP1** | "S60v3 FP1" = **Yes** | Yes — `installserver.exe` copy |

If you have a different phone, find its OS version first and use the
[compatibility table](docs/04-device-notes.md).

---

## Read in this order

1. **[Overview](docs/01-overview.md)** — what the hack does, benefits, and risks.
2. **[Prerequisites](docs/02-prerequisites.md)** — date, SIM, App Manager settings, transfer the installer.
3. **[Full walkthrough](docs/03-full-walkthrough.md)** — the complete EasyHackKit wizard, start to finish.
4. **[Device notes](docs/04-device-notes.md)** — per-phone differences (N79, N82, E-series, others).
5. **[Troubleshooting](docs/05-troubleshooting.md)** — fixes for the common errors.
6. **[Glossary](docs/06-glossary.md)** — every term and tag explained (hack, sign, ROMPatcher, capabilities, ...).

---

## The hack in one screen

```
Set date to 2019  →  remove SIM  →  App Manager: Software install = All, Cert check = Off
        │
        ▼
Install EasyHackKit  →  Start wizard
        │
        ├─ Step 1  Install SafeManager (say "No" to all its prompts)
        ├─ Step 2  SafeManager → Other → FileMgr:
        │            copy C:\data\updatedswicertstore.dat
        │            into  C:\resource\swicertstore\dat\   (replace, enter code)
        ├─ Step 3  Phone selection:
        │            "S60v3 FP1?"  →  No   (N79)   |   Yes (N82)
        │            "Other platforms? Continue?" → Yes
        ├─ Step 4  Install ROMPatcher → open it →
        │            enable BOTH patches (green tick) → Options → Add to Auto
        └─ Step 5  (optional) HackTest → installs cleanly = success → End
        │
        ▼
Cleanup: uninstall SafeManager, then EasyHackKit.  KEEP ROMPatcher+.  Reinsert SIM.
```

---

## Credits

- **EasyHackKit 2.0** — by **Alireza.M**, http://s60world.ir
- Original `ReadMe_Help.txt` by Alireza Elahi (2025)
- This guide written up from the EasyHackKit video tutorial + help file. See [CREDITS.md](CREDITS.md).

## Credit

If you build on this, a link back to this repository is appreciated.
