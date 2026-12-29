## AtlasLens 0.5.26

This update focuses on identifying Ritual rewards more reliably.

- Better recognition of Unique item artwork across bright, dark and small inventory slots.
- Reworked the dim orange rarity-frame path: it now uses the same conservative artwork recovery as the brighter frame path. This addresses a mismatch found in a player's Windows log.
- Improved recognition of faint Omen artwork, including per-item pricing when the stack count is not readable.
- Unique prices are approximate market references, not individual appraisals of rolls or corruption. Ambiguous identities and unavailable quotes remain unpriced.
- The existing Remnant price badges, Best Chain, Stash layout and manual scan controls are unchanged.

181 main tests and 101 subtests passed, including focused race-detector checks and Windows cross-build verification. Actual in-game coverage remains dependent on the screenshot and item artwork; not every Unique or Omen has been verified live.

### Download

Choose the Portable ZIP or the Windows x64 Installer below. Both use the same executable and contain only the application and its runtime files. No extra runtime download is required. Fully exit the old version via the notification area before updating.

**Windows security:** the app is unsigned. Microsoft Defender SmartScreen or Smart App Control may warn or block it. Verify the SHA-256 checksums and keep Windows protection enabled.

AtlasLens is independent and free. It performs one screen read per manually triggered scan, sends no game inputs, and does not read game process memory.
