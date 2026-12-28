AtlasLens 0.5.6 is a usability and reliability update for Path of Exile 2.

### What's new
- **Clearer prices at a glance:** bold amounts, real currency icons and distinct gold (Divine), violet (Chaos) and blue (Exalted) badges. Remnant rewards have compact, aligned prices and a larger gold star for the highest known value.
- **Stash prices only on occupied slots:** empty, covered and unreadable slots no longer receive speculative prices.
- **Better Remnant recognition:** improved compact-panel detection and a bounded OCR recovery pass on the same manual capture. Unknown reward values are shown as —.
- **Rune Chain:** single and double carry-over combinations, including a best-known choice when only red-rated runes are available; already observed effects are excluded. Uncertain gold-framed rune identities display ?.
- **Rune history:** selection tracking now covers the non-glyph part of a recognized reward strip, including its blank middle. Instance recognition and diagnostic counts also improved.

### Download
Use the Portable ZIP or Windows x64 installer below. Both contain the same AtlasLens application, with no extra runtime download. Close any running AtlasLens instance before starting the new version.

The automated reference tests passed (115 top-level tests and 164 subtests), including the manual-scan recognition/selection pipeline. Native Windows in-game rune-history behavior still needs a practical smoke test; selection tracking is inferred from clicks, not a game-state read. If something doesn't work, please open an issue.

The public market data source and the manual scan workflow are unchanged. No game inputs are sent and no game-process memory is read.

**Windows security:** the builds are unsigned; Defender SmartScreen or Smart App Control may warn or block them. Use only the official GitHub download, verify SHA-256 checksums in `SHA256SUMS.txt`, and keep Windows security protections enabled.
