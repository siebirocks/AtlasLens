## AtlasLens 0.5.40

One keypress scans the open Ritual, Remnant or supported stash panel. No automatic clicks or extra runtime downloads.

- Improved recovery for more Unique artwork and Omen appearances, with conservative rejection of ambiguous matches.
- Updated market verification: 506 Unique artwork references, 36 Omens and four Sagas had valid quotes in the December 30 snapshot. In offline tests, 2,184 price badges fitted their item footprints in all four currency settings.
- A readable identity with an uncertain quantity shows a per-item estimate (/ea), rather than a guessed total.
- Known prices fall back to Divine when exchange rates are unavailable. Best Chain ranking uses the underlying Divine prices, not the display currency.
- More accurate market-cache age, backoff and status; withdrawn or renamed listings are not treated as fresh.
- Faster cancellation of superseded scans and more efficient special-stash reference matching.

225 main tests and 158 subtests passed (including the dated market audit); focused race checks and Windows cross-build passed. Real in-game recognition across every item and configuration is not yet verified.

### Downloads
Portable: extract the whole ZIP and start AtlasLens.exe. Installer: installs the same app with a Start menu entry and uninstaller. Fully exit the previous version before upgrading.

**Windows security:** the app is unsigned; SmartScreen or Smart App Control may warn or block it. Verify the SHA-256 checksums and keep protection enabled.

Independent free tool, not affiliated with or endorsed by Grinding Gear Games.
