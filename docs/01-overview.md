# 1. Overview — what this hack does and why

## What "hacking" means on Symbian

Symbian phones enforce a system called **Platform Security**. It does two things:

1. **Signature check** — every app (`.sis` / `.sisx`) must be digitally **signed** by a
   certificate the phone trusts (Symbian Signed / Nokia). Unsigned apps are refused.
2. **Capabilities** — even a signed app is walled off from the protected drives
   (`C:\sys`, `C:\resource`, `C:\private`) unless it was granted special "capabilities."

"Hacking" (also called **signing**, **unlocking**, or **patching**) means switching both of
these off, so the phone will install anything and apps can reach the whole file system.

## Why you need it today

Symbian's signing certificates **expired years ago**, and Nokia's signing servers are gone.
On an *un-hacked* phone in the present day, almost nothing new installs — you get
**"Certificate error"** or **"Expired certificate."** That is also why Step 0 of this guide
sets the phone's date back to **2019**: it tricks the few remaining checks into seeing a
"valid" date during the hack itself.

Once hacked, the phone no longer cares about certificates or dates.

## What each piece does

| Component | Role |
|-----------|------|
| **EasyHackKit** | The wizard that drives the whole process and installs the other tools. |
| **SafeManager** | A file manager with system-level access, used to overwrite a protected file. |
| **`updatedswicertstore.dat`** | The trusted-certificate store. Replacing the one in `C:\resource\swicertstore\dat\` makes the phone trust self-signed apps. |
| **ROMPatcher+** | Applies live patches to the running OS each boot. |
| **Open4All patch** | Removes the capability walls — full read/write to `C:\sys`, `C:\resource`, `C:\private`. |
| **Install Server RP+ patch** | Lets unsigned `.sis`/`.sisx` install without a signature. |
| **HackTest** | Optional check — installs a sample unsigned app; if it works, the hack worked. |

## Benefits

- **Install any app** — unsigned apps, old abandonware, mods — with no "certificate error."
- **No more expired-certificate wall** — the main reason to do this in 2026.
- **Full file-system access** — file managers (X-plore, FileMgr) can see and edit the system
  drives, enabling themes, fonts, patches and system tweaks.
- **Run system-level tools** — call recorders, battery/CPU mods, custom firmware tweaks that
  need capabilities Nokia normally forbids.

## Risks and limits

- You are **disabling a security layer**. The phone will no longer stop a malicious app for
  you — **only install files you trust.**
- It does **not** unlock a SIM/carrier lock and changes nothing about the cellular network.
  It is purely about software installation and file access.
- **Leave ROMPatcher+ installed.** Its patches reload on each boot (that's the "Add to Auto"
  step). Remove it and the hack effectively turns off until the patches are re-applied.
- Editing protected folders carelessly can break the firmware. Follow the steps as written;
  don't delete system files you don't recognise.

Next: [2. Prerequisites](02-prerequisites.md)
