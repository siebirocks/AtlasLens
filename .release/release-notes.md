## AtlasLens 0.5.21

More time playing, less time looking up loot.

### What's new since 0.5.14
- **Ritual Uniques:** AtlasLens now recognizes supported Unique rewards across their inventory footprint, alongside Omens and other supported stackable rewards. The built-in catalog contains 506 visual references, with 500 available market references in the development snapshot.
- **Safer estimates:** Unique prices are marked with ~, representing the lowest available estimated value among listed uncorrupted same-art variants, not an appraisal of individual rolls. Unclear identities or missing quotes remain unpriced.
- **Improved Rune Chain:** Better detection of repeated pale blue/gold carry-over frames, including a second visible crown. More efficient image sampling keeps the established display and rune preferences intact.
- **Ritual recognition and prices:** Improved handling of faint slot borders, blue backgrounds and partially unreadable counts. Price refreshes use validated cached market responses.
- **A cleaner download:** The portable ZIP now contains only what you need to run AtlasLens. Source and developer materials are separate.

### Installation
Fully exit AtlasLens first. Extract the entire portable ZIP to a writable folder and run AtlasLens.exe, or use the installer. To preserve your existing rune ratings, hotkeys and preferences when switching folders, copy settings.json from the previous folder after closing the old instance.

165 main tests, 89 subtests and the full race-detector suite passed; Windows x64 cross-build and package verification passed. Live Windows/PoE 2 recognition is still being refined, and not every visual identity can be determined from the icon alone.

**Windows security:** the builds are unsigned; SmartScreen or Smart App Control may warn or block them. Use the official download, verify SHA-256 checksums and keep security protections enabled.
