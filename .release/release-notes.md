### What's new

- **Selected rune strip:** a compact, centered row of the original rune icons appears at the top of the game while a scanned Remnant is being inspected. Hover over an icon to see its name. Previously observed selections are deduplicated; a grey ? indicates an uncertain selection.
- **Update notification:** AtlasLens checks GitHub once at startup. A gold "Update available" button opens the official release page when a newer stable version is available. Nothing is downloaded or installed automatically.
- The existing price checks and poe.ninja refresh behavior are unchanged.

### Download

Choose the portable ZIP or the Windows x64 installer. No additional runtime is required. Extract the portable archive completely before launching it. Close any older AtlasLens instance first.

AtlasLens uses a single manual scan (Alt+F by default), does not read game memory or send game inputs, and hides its overlay when the scan is invalidated. Rune tracking is based on observed selections, not direct confirmation from the game.

**Windows security:** the app is unsigned. SmartScreen or Smart App Control may warn or block it. Download only from this official repository, verify SHA-256 checksums, and keep Windows protection enabled.

Built and tested with 74 main tests and 71 subtests, plus race and package verification. Actual Windows/PoE 2 in-game smoke testing is still pending.
