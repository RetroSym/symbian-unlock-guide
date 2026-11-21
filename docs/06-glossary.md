# 6. Glossary — every term and tag explained

Quick reference for the words, components and "tags" that come up in this hack.

## Core concepts

| Term | Meaning |
|------|---------|
| **Hacking (Symbian)** | Removing the phone's Platform Security so it installs unsigned apps and gives full file access. Not intrusion — it's unlocking *your own* phone. |
| **Signing** | Attaching a trusted digital certificate to an app so Symbian accepts it. The hack makes signing unnecessary. |
| **Platform Security** | Symbian's protection model: signature checks + capabilities. The thing this hack switches off. |
| **Capabilities** | Permissions an app is granted (e.g. access to `C:\sys`). Normally restricted; Open4All removes the limits. |
| **Certificate** | Digital credential that proves an app is trusted. Symbian's expired years ago — the core reason hacking is needed now. |
| **Self-signed** | An app signed with a free/personal cert, not Nokia's. Rejected on stock phones, accepted after the hack. |

## Components / apps

| Name | What it is |
|------|------------|
| **EasyHackKit** | The all-in-one wizard (v2.0, by Alireza.M) that runs the whole hack. |
| **SafeManager** | System-level file manager used to overwrite the protected certificate store. |
| **ROMPatcher+** | Applies live OS patches at each boot. Must stay installed. |
| **Open4All (RP+)** | ROMPatcher patch that removes capability walls → full `C:\sys`, `C:\resource`, `C:\private` access. |
| **Install Server RP+** | ROMPatcher patch that lets unsigned `.sis`/`.sisx` install. |
| **HackTest** | Sample app used to confirm the hack worked. |
| **`updatedswicertstore.dat`** | The trusted-certificate database. Replacing it is what makes the phone trust self-signed apps. |
| **`installserver.exe`** | Component copied to `C:\sys\bin\` on FP1 phones (N82) when the patch won't go green. |

## Platform / OS "tags"

These are the Symbian versions (feature packs) you'll see in the wizard and in forums:

| Tag | Full name | Typical phones |
|-----|-----------|----------------|
| **S60v3 FP1** | Series 60 3rd Ed, Feature Pack 1 | N82, N95, E71, E66, E90 |
| **S60v3 FP2** | Series 60 3rd Ed, Feature Pack 2 | **N79**, N86, E72 |
| **S60v5** | Series 60 5th Ed (first touch) | 5800, N97, X6, 5230 |
| **S^3** | Symbian^3 | N8, C7, C6-01 |
| **Anna** | Symbian Anna | 701, E6, N8 (updated) |
| **Belle / Belle Refresh / Belle FP1 / Belle FP2** | Symbian Belle releases | 701, 808 PureView |

In EasyHackKit, everything from **S60v3 FP2 up to Belle FP1** is grouped under
**"Other platforms."** Only **S60v3 FP1** and **Belle FP2** get their own path.

## File-system "tags" (drives & folders)

| Path | What lives there |
|------|------------------|
| **C:** | Phone memory. Install all hacking files here. |
| **E:** | Mass memory (internal). |
| **F:** | Memory card (microSD). |
| **`C:\sys\bin\`** | System executables (where `installserver.exe` goes on FP1). |
| **`C:\resource\swicertstore\dat\`** | The certificate store — destination of `updatedswicertstore.dat`. |
| **`C:\data\`** | User data folder — source of `updatedswicertstore.dat` and `installserver.exe`. |

## GitHub repo topics (tags) for this repo

Suggested topics to add on GitHub (Settings → Topics):

```
nokia  symbian  s60  s60v3  symbian-belle  rompatcher  easyhackkit
nokia-n79  nokia-n82  phone-unlock  retro-mobile  feature-phone
```
