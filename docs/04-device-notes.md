# 4. Device notes — per-phone differences

The wizard is the same for every phone; only **phone selection** (Step 3) and one ROMPatcher
quirk change. Find your phone's **Symbian version first**, then follow the matching column.

## Compatibility table

| Platform | Wizard answer | Example phones | Special handling |
|----------|---------------|----------------|------------------|
| **S60v3 FP1** | "S60v3 FP1?" → **Yes** | **N82**, N95, N73*, E71, E66, E90 | `installserver.exe` copy (see below) |
| **S60v3 FP2** | "Other platforms" → **Yes** | **N79**, N86, E72, 6700 | None |
| **S60v5** | "Other platforms" → **Yes** | 5800, N97, X6, 5230 | None |
| **S^3 / Anna / Belle / Belle Refresh / Belle FP1** | "Other platforms" → **Yes** | N8, C7, C6-01, 701, 808* | None |
| **Belle FP2** | "Belle FP2?" → **Yes** | 808 PureView, 701 (FP2) | Its own ROMPatcher path |

\* Varies by exact model/firmware — always confirm the FP level before starting.

> **How to check your version:** dial `*#0000#` for firmware, or look it up by model. FP1 vs
> FP2 matters because they take different wizard branches.

---

## Nokia N79 — S60v3 FP2

- Phone selection: **No** to "S60v3 FP1", **No** to "Belle FP2", **Yes** to "Other platforms".
- Both ROMPatcher patches (**Install Server RP+** and **Open4All RP+**) turn **green** normally.
- **No** `installserver.exe` step needed.
- This is the straightforward path the main [walkthrough](03-full-walkthrough.md) follows.

---

## Nokia N82 — S60v3 FP1 (extra step)

- Phone selection: **Yes** to "Does your phone run S60v3 FP1?".
- EasyHackKit shows **different ROMPatcher instructions** for FP1.
- **Expected quirk:** after enabling patches, **`Install Server RP+.rmp` may show a red cross
  and refuse to turn green. This is normal on FP1.** Fix it manually:
  1. Open **SafeManager** (or any system file manager).
  2. Copy **`C:\data\installserver.exe`**
  3. Paste it into **`C:\sys\bin\`** (replace if asked).
  4. After copying, you can **ignore the red cross** on `Install Server RP+` — the hack still works.
- Everything else (certificate store copy, Open4All patch, Add to Auto, HackTest) is the same.

> In short: on S60v3 FP1 devices (E71, E66, N95, E90, N82, etc.) the `Install Server RP+` patch
> not turning green is expected — copy `installserver.exe` to `C:\sys\bin\` and carry on.

---

## E-series phones (E71, E66, E72, ...)

- Same as their platform's column above (most listed E-series are **FP1**).
- EasyHackKit often **cannot** change the App Manager settings itself — set them **by hand**
  first (see [prerequisites 2.3](02-prerequisites.md)): Software installation = All,
  Online certificate check = Off.

---

## Belle FP2 phones

- Phone selection: answer **Yes** to "Does your phone run Belle FP2?".
- The wizard gives a Belle-FP2-specific ROMPatcher flow; follow its on-screen steps. No
  `installserver.exe` copy, and no red-cross quirk.

Next: [5. Troubleshooting](05-troubleshooting.md)
