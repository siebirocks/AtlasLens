AtlasLens 0.5.7 brings a cleaner inventory price display, a first Ritual price checker, and fixes for missed carry-over runes.

### What's new
- **Stash prices:** the actual price currency icon is in the top-right corner and the compact bold amount is centered at the bottom of occupied slots. Silver for Exalted, yellow for Chaos and amber for Divine. Per-item prices and occupancy checks are unchanged.
- **Remnant prices:** the 0.5.6 price design is unchanged.
- **Best Chain:** an additional same-frame geometry check recognizes pale and blue-framed runes with visible golden rims and raised gold spikes. Two reported in-game photos now replay with the intended best choice. Equal carry-over effects still use the highest known reward value as a tie-break.
- **Ritual Price Checker (first limited version):** open Favours and press your normal scan hotkey. Confidently recognized supported Omens and other one-cell market items with an explicitly readable quantity receive a whole-stack price. Uncertain identities, indistinguishable currency tiers, unreadable quantities and variable rare/unique equipment intentionally do not receive a guessed price. Toggle the feature from the main window.

### Download
Use the portable ZIP or Windows x64 installer below. Both contain the same application, with no extra runtime download. Fully close older AtlasLens instances before switching.

Reference and automated tests passed (126 top-level tests and 176 subtests). Native Windows in-game Ritual recognition and the crown-recognition changes still need a practical smoke test; the supplied photos were replayed offline with transcribed OCR anchors.

The market data source and the manual single-capture workflow are unchanged. No automated game inputs, process-memory reading or runtime icon downloads.

**Windows security:** the builds are unsigned; Defender SmartScreen or Smart App Control may warn or block them. Use only the official GitHub download, verify SHA-256 checksums in `SHA256SUMS.txt`, and keep Windows security protections enabled.
