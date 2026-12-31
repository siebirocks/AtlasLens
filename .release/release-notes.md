# AtlasLens 0.5.57

A smaller, more focused AtlasLens, built around three things: special stash prices, Remnant rewards and Rune Chain.

### What's new
- Removed the Ritual Favours overlay and its dedicated recognition code and artwork catalogue.
- Remnant recognition can recover from outdated window geometry; only selectable rewards are considered, not the bonus section.
- Quantity and item-name fragments must agree with the physical reward row before they can be combined.
- Faster image preprocessing and leaner code, with the familiar Remnant price layout and customizable rune ratings unchanged.
- Ctrl withdrawal in a recognized stash keeps other prices visible.

### Downloads
- **Portable ZIP** (3.46 MB): extract the entire folder and run AtlasLens.exe.
- **Windows x64 Setup** (2.97 MB): install into your user directory. Existing settings remain compatible.

Close the previous instance from the system tray before upgrading. No extra runtime downloads needed. If moving the portable installation to a new folder, copy your settings.json to retain your preferences.

337 automated tests passed, including existing photo-reference regressions; the cross-compiled executable and installer contents were verified. Native Windows gameplay testing remains outstanding.

Windows may warn about unsigned applications. Verify the SHA-256 checksums and keep security protection enabled.
