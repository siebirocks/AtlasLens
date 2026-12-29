## AtlasLens 0.5.14

A collection of recognition fixes and quality-of-life improvements since 0.5.9.

- **More reliable Rune Chain:** dense gold frames, pale frames and blue-leading Remnant rows receive stricter visual checks. Embedded-quantity recipes are matched correctly. Uncertain identities still show `?` instead of an invented rating.
- **Stash prices stay visible:** clicking empty space inside a recognized stash leaves prices intact; clicking a recognized item hides only that item's label. Improved recognition of dark Expedition Alloy slots.
- **Ritual prices:** separate title checks when necessary; when item identity and market price are known but stack size is unreadable, a clearly marked `/ea` unit price is shown.
- **Simpler settings:** direct dropdowns for all settings and 34 rune ratings, with arrow keys, Enter and Escape. Custom ratings and hotkeys are preserved when keeping your existing `settings.json`. Removed the legacy calibration controls.
- Fewer redundant market league-list requests. The familiar Remnant price badges, manual scan behavior and four features remain unchanged.

**Downloads:** choose the portable ZIP or Windows x64 setup. Both contain the same tested executable, with no extra runtime downloads. Fully exit the old instance before upgrading. For a fresh portable folder, copy your existing `settings.json` if you want to keep your preferences.

137 main tests and 49 subtests passed; focused race tests, Linux/Windows vet, x64 cross-build, and installer contents verified. The latest reported Remnant reference matched all 16 visible carry-over frames in three exposure variants using transcribed OCR. Native Windows and live PoE 2 behavior have not been independently verified.

**Windows security:** the builds are unsigned, so SmartScreen or Smart App Control may warn or block them. Use only the official release, verify SHA-256 checksums, and keep Windows protection enabled.

AtlasLens is independent and not endorsed by Grinding Gear Games. It scans only on your manual hotkey; no automated game inputs or process-memory access.
