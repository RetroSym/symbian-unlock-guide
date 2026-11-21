# 5. Troubleshooting

## "Certificate error" / "Expired certificate" when installing anything

- **Date not set to 2019.** Re-check [prerequisites 2.2](02-prerequisites.md).
- **Online certificate check still On.** App Manager → Settings → set it **Off**.
- Doing this *before* the hack is finished is expected — it's exactly what the hack fixes.
  Finish the wizard, then installs should work without errors.

## "Unable to install – component access denied" / capability errors

- The **Open4All** patch isn't active. Open **ROMPatcher+**, make sure Open4All RP+ shows a
  **green tick**, and that you did **Options → Add to Auto**.
- After a reboot, patches must re-apply. If they didn't, you forgot "Add to Auto" — open
  ROMPatcher+ and enable them again.

## Can't paste into `C:\resource\swicertstore\dat\`

- You must use **SafeManager's** FileMgr (Other → FileMgr), not the stock File manager — the
  stock one can't write to protected folders yet.
- Make sure you navigated fully into `...\swicertstore\dat\` (four levels: C → resource →
  swicertstore → dat), not just `swicertstore`.
- Enter the **confirmation code exactly** as shown on *your* screen.
- Answer **Yes** to "Replace file?".

## `Install Server RP+` shows a red cross and won't turn green

- **Normal on S60v3 FP1 phones (e.g. N82).** Copy `C:\data\installserver.exe` into
  `C:\sys\bin\`, then ignore the red cross. Full steps in [device notes](04-device-notes.md).
- On **FP2 (N79)** it should go green — if it doesn't, redo Step 2 (certificate store copy)
  and confirm the date is 2019.

## HackTest fails to install

- The hack didn't fully apply. Check, in order:
  1. Date = 2019, cert check = Off, software install = All.
  2. `updatedswicertstore.dat` really replaced the one in `C:\resource\swicertstore\dat\`.
  3. Both ROMPatcher patches green **and** added to Auto.
- Re-run the relevant wizard step, then HackTest again.

## SafeManager keeps popping up prompts

- During the hack, **"No" to everything** from SafeManager is correct (except
  "Deny ROMPatcher autostart?" → **Cancel/No**, which means *allow* autostart).

## "Unable to uninstall application. Other applications must be closed."

- During cleanup, press **OK**, close the running apps (hold menu key → close them), then
  uninstall again. Remove **SafeManager first**, then EasyHackKit. **Never** remove ROMPatcher+.

## After a reboot the hack seems gone

- ROMPatcher patches load at boot only if **Add to Auto** was set. Open ROMPatcher+, re-enable
  both patches, and set Add to Auto. If you accidentally **uninstalled ROMPatcher+**, reinstall
  it (it's installed by EasyHackKit's Step 4) and re-apply patches.

## Phone is unresponsive / worried about bricking

- The hack is reversible: removing ROMPatcher+ and restoring the original
  `updatedswicertstore.dat` undoes it. The firmware itself isn't modified (ROMPatcher patches
  live memory at boot, not the ROM). A full **factory reset / firmware reflash** always returns
  the phone to stock if needed.

Next: [6. Glossary](06-glossary.md)
