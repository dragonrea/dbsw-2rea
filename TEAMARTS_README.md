# DBZ: Supersonic Warriors 2 - EU Team Arts V0.2V

This download contains a patch, not a Nintendo DS ROM or save file.
Apply it to your own legally obtained, clean European ROM.

## Required original ROM

- Game: Dragon Ball Z: Supersonic Warriors 2 (Europe, En/Fr/De/Es/It)
- Game code: ADBP
- Size: 67,108,864 bytes (64 MiB)
- SHA-256: 61e4e693854a0c27db8a376f35de827d6fe49404c22c86e8519a235a14b63098

US/Japanese, trimmed, already patched or otherwise modified ROMs are not the
supported input. The source ROM filename does not matter, but its hash does.

## Apply the patch

Use an xdelta3-compatible patcher. In a GUI such as xdelta UI:

1. Patch: select DBZ_SW2_EU_TeamArts_V0.2.xdelta.
2. Source: select your clean EU .nds ROM.
3. Output: choose a NEW file, such as DBZ_SW2_EU_TeamArts_V0.2.nds.
4. Apply the patch, then open the resulting ROM in your emulator.

Command-line equivalent (xdelta3 must be installed):

```
xdelta3 -d -s "clean.nds" "DBZ_SW2_EU_TeamArts_V0.2.xdelta" "DBZ_SW2_EU_TeamArts_V0.2.nds"
```

Do not overwrite your original ROM. No ROM download or save file is provided.
Back up existing saves before using a mod. An emulator may expect a save with
the same filename stem as the new output ROM; use a copy, not your only save.

## Check the output

- Expected size: 65,373,384 bytes
- Expected SHA-256: 8c01bea33bb656912d7d1ec42b71de57f4420831aabe25c0758bd7c60f35896e

Linux: sha256sum file.nds
Windows PowerShell: Get-FileHash file.nds -Algorithm SHA256
macOS: shasum -a 256 file.nds

If patching reports a checksum/source error, check the original ROM hash.
Do not force past checksum errors.

## What this build is

The default build of the Team Arts editor: the Soul Punisher Team Art,
implemented for Goku and for SS Goku, authored as data rather than
hand-edited bytes.

- Both Goku forms are wired: Base Goku + Vegeta (gkn) and SS Goku + SS
  Vegeta (gks), each with its own lead/partner actions and KI cost.
- Lead timeline: 31 authored frames with pose, hold, palette and per-frame
  staging tracks; partner runs the native 15-frame fusion lead-in.
- Shared T+1 approach action48: seven 0x03 frame-list holds plus their
  16-halfword directional tables, appended and repointed so the native
  tables shared with actions 7/9/10/41/46/47 stay intact.
- Soul Punisher orb/burst stage parameters, procedural effects and the
  effect palette bank are data-driven from the same project file.
- Camera authoring: opening 0x23 glide length plus optional actor-relative
  pans (0x5C/0x6F) and framing/tracking/reset commands per frame.
- Character-select labels and the private cut-in pose/effect imports are
  applied by compiling the project, never by rewriting the base ROM.

## Known limits

- T+51..T+130 insertion and victim reaction authoring are not implemented.
- Neko Majin support selection and roster/stage extensions from the separate
  Battle Arena line are not part of this build.
- No exhaustive Story/AI/localization/multiplayer verification.
- Verified in Training mode on the SS pair; other pairs inherit native data.

See CREDITS.txt in the release folder for attribution and third-party
license conditions.
