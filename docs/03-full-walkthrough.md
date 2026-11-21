# 3. Full walkthrough — the EasyHackKit wizard, start to finish

This is the complete process. Finish the [prerequisites](02-prerequisites.md) first.

> **Touchscreen note:** the video uses a touchscreen Nokia C7. On keypad phones like the
> **N79 / N82**, use the D-pad, the centre key to select, and the left/right **soft keys** for
> the on-screen buttons (Options, Install, Next, etc.).

---

## Step 0 — Install EasyHackKit

1. Open **File manager**, find `EasyHackKit 2.0.sisx`, open it.
2. Security warning *"Application is untrusted..."* → **Continue**.
3. Choose install drive → **C: (Phone memory)**.
4. Say **Yes / OK / Continue** to the remaining prompts. (It installs the "m Runtime
   Environment" component too — allow it.)

Then open **EasyHackKit** from the menu (look under **Applications** or **Installations**).

On the welcome screen press **Start**.
Prompt *"Is SIM card removed?"* → **Yes**.

The wizard then shows two info screens (what it needs, and a reminder about the App Manager
settings from [step 2.3](02-prerequisites.md)). Press **OK** through them.

---

## Step 1 — Install SafeManager

1. On the "Installing SafeManager" screen, press **Install**.
2. Choose drive → **C:**. Say **OK / Yes** to install prompts.
3. SafeManager usually **opens by itself**. If it doesn't, open it from the menu.
4. **Press "No" to EVERY prompt SafeManager shows.** (It is a Chinese security-manager app;
   its pop-ups are not part of the hack — just decline them all.)

---

## Step 2 — Copy the certificate store (the key step)

Inside **SafeManager**:

1. Go to **Other → FileMgr**.
2. Browse to **`C:\data\`** and find **`updatedswicertstore.dat`**.
3. Select it → **Options → Copy**.
4. Browse to **`C:\resource\swicertstore\dat\`**.
   - Path is: `C:` → `resource` → `swicertstore` → `dat`.
5. **Options → Paste**.
6. It asks for a **confirmation code** — type the number shown on screen
   (it was **1278** in the video; yours may differ — type what *your* screen shows) → **OK**.
7. *"Replace file?"* → **Yes**.
8. **Close SafeManager** and switch back to **EasyHackKit**.
9. Press **Next**.

> This is the step that makes the phone trust self-signed apps. If the paste fails, see
> [troubleshooting](05-troubleshooting.md).

---

## Step 3 — Phone selection

Press **Select**. The wizard asks yes/no questions to identify your phone:

| Prompt | N79 (FP2) | N82 (FP1) |
|--------|-----------|-----------|
| "Does your phone run **S60v3 FP1**?" | **No** | **Yes** |
| "Does your phone run **Belle FP2**?" | **No** | — |
| "**Other platforms** selected. Continue?" | **Yes** | — |

- **N79** → answer **No**, **No**, then **Yes** to "Other platforms."
  "Other platforms" covers S60v3 FP2, S60v5, S^3, Anna, Belle, Belle Refresh, Belle FP1.
- **N82** → answer **Yes** to "S60v3 FP1" and follow the FP1 path, which has an extra step —
  see [device notes](04-device-notes.md).

Then the wizard moves to ROMPatcher.

---

## Step 4 — ROMPatcher

1. A **RomPatcher note** pops up first: *"If SafeManager asks to 'Deny ROMPatcher autostart',
   press Cancel / No."* Press **OK** to dismiss the note.
2. Press **Install**, choose **C:**, allow the install prompts.
3. **If** SafeManager pops up *"Deny ROMPatcher autostart?"* / *"Deny program autostart?"* →
   press **Cancel** or **No**. (You *want* autostart.)
4. Open **ROMPatcher+** from the menu.
5. For **each** patch in the list — **Install Server RP+** and **Open4All RP+**:
   - Select it and apply it. It should show a **green tick**.
   - Then **Options → Add to Auto** so it re-applies on every boot.
6. Close ROMPatcher+, switch back to EasyHackKit, press **Next**.

> **N79 note:** both patches should turn green normally. If `Install Server RP+` shows a red
> cross, that is the **FP1** case (N82) — see [device notes](04-device-notes.md).

---

## Step 5 — Test the hack (optional but recommended)

1. On the "Testing the hack" screen press **Test**.
2. It installs **"HackTest App" v1.00**. Allow it.
3. **If it installs with no error → the hack succeeded.** If it errors → not hacked; see
   [troubleshooting](05-troubleshooting.md).
4. If any *"Deny program autostart? [ROMPatcher Plus]"* prompt appears → **Cancel / No**.
5. Press **End**. Confirm *"Hacking wizard ended"* → **OK**.
   A reminder appears: *"Don't remove ROMPatcher"* → **OK**.

---

## Step 6 — Cleanup

You can remove the two helper apps, but **keep ROMPatcher+**.

1. Uninstall **SafeManager first** (Menu → Options → Delete / App manager → remove).
   - *"Unable to uninstall, other applications must be closed"* → **OK**, close them, retry.
   - *"... associated content will be removed. Continue?"* → **Yes**.
   - A final Chinese prompt may appear → **No**.
2. Then uninstall **EasyHackKit**.
3. **Do NOT remove ROMPatcher+** — the hack depends on it reloading each boot.
4. **Reinsert your SIM card.**

Done. The phone will now install unsigned apps and give full file-system access.

Next: [4. Device notes](04-device-notes.md) · [5. Troubleshooting](05-troubleshooting.md)
