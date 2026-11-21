# 2. Prerequisites — do these before opening EasyHackKit

Do all four. Skipping any of them is the usual cause of installs failing later.

## 2.1 Remove the SIM card

Take the SIM out of the phone. You can put it back **after** the hack is finished.

## 2.2 Set the phone date to 2019

The certificates are long expired, so the phone must believe it is 2019.

**Menu → Settings → Phone → Date and time** (wording varies slightly by firmware):

- Set **Date** to a 2019 date — the video uses **02/10/2019**.
- Time and time zone don't matter; just the year.

> On the N79 (keypad, no touchscreen) use the D-pad and number keys to edit the date field.

## 2.3 App Manager settings

Open **Application Manager** (App. mgr). It lives under **Applications**, or **Tools**, or
**Installations**, or **Settings → Application Manager** depending on firmware.

Open **Options → Settings** and set:

| Setting | Value |
|---------|-------|
| Software installation | **All** |
| Online certificate check | **Off** |

> On some phones (especially E-series) EasyHackKit can't change these for you, which is why
> you set them by hand here.

## 2.4 Put the installer on the phone

1. On your PC, unzip **`EasyHackKit 2.0.zip`**. Inside:
   - `EasyHackKit 2.0.sisx` ← the installer
   - `ReadMe_Help.txt` ← the original help (also reproduced in this repo)
2. Connect the phone by **USB in "Mass storage" / "Media transfer" mode**, or send the file
   by **Bluetooth**.
3. Copy `EasyHackKit 2.0.sisx` onto the phone (anywhere you can reach from File manager —
   e.g. the memory card root or `C:\`).

> **Install everything to C: (Phone memory), not the memory card.** The help file is explicit
> about this: all hacking files go on C:. You can still *transfer* the installer via the card,
> but when the installer asks where to install, choose **C:**.

Next: [3. Full walkthrough](03-full-walkthrough.md)
