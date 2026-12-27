## AtlasLens 0.4.2 — Custom rune priorities and icons

- All 34 rune-rating rows now show the matching original in-game symbol, in the same compact layout.
- Every rune has three customisable ratings: **Gold ★**, **Green** or **Red**. Opulent defaults to Gold; it can be changed just like any other rune.
- Gold has the highest chain priority. The best recognised carry-over combination is selected by distinct Gold runes, then Green runes, then fewer Red runes. Confirmed Gold carry-over runes get a star.
- Existing preferences migrate safely: old Green Opulent becomes Gold, old Neutral becomes Red. New Green Opulent preferences remain Green.
- Stash pricing, remnant pricing, manual scan and hotkeys retain their previous behaviour.

### Download

Choose the portable ZIP or per-user Windows installer. Both use the same native x64 build; no extra downloads required. Exit the old application from the tray before replacing or installing the update.

> **Windows security note:** AtlasLens is currently unsigned. Microsoft Defender SmartScreen or Smart App Control may warn about or block the application. Download only from this official release, verify `SHA256SUMS.txt`, and keep Windows security protections enabled. If Defender detects a threat, report the exact detection in [GitHub Issues](https://github.com/siebirocks/AtlasLens/issues).

Automated and screenshot regression tests, Windows x64 cross-build, race detector and the public market audit passed. Live in-game Windows testing and installation/uninstallation are still pending.

AtlasLens is an independent, non-commercial project and is not affiliated with Grinding Gear Games. Game artwork belongs to its respective owners.
