### Three quality-of-life fixes

- **Reliable rune history:** nearby Remnants with very similar visuals no longer overwrite earlier observed selections. An ambiguous earlier rune stays in the list with a ? rather than disappearing or being treated as definitely active. Identical effects are deduplicated.
- **Long expeditions:** area recognition now handles long Client.txt logs, including log rotation and incomplete records, without losing the chain just because the last area entry is far back.
- **Cleaner overlay:** the compact rune strip and hover tooltips avoid the recognised Remnant panel; they move or reflow only when needed.

Price refresh behavior and the startup GitHub update check are unchanged. No additional game screen captures or game inputs.

### Download

Choose the portable ZIP or the Windows x64 installer. No additional runtime is required. Extract the portable archive completely before launching it. Close any older AtlasLens instance first.

**Windows security:** the app is unsigned. SmartScreen or Smart App Control may warn or block it. Download only from this official repository, verify SHA-256 checksums, and keep Windows protection enabled.

83 main tests and 71 subtests passed, including race and package verification. Actual Windows/PoE 2 in-game smoke testing is still pending. Rune tracking records observed choices, not direct confirmation from the game.
