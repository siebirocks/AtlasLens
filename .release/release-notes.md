# AtlasLens 0.6.7

A small update with more reliable recognition, a refreshed compiler and cleaner downloads.

### What's new
- **Remnant prices:** preserve verified reward rows even when market quotes are missing. Prevent a near-match from receiving another rune's price when its own quote is unavailable.
- **Security:** rebuilt with Go 1.27.5, including security fixes. No new runtime downloads.
- **Portable ZIP:** everything is now grouped in a single AtlasLens folder.
- **Quick start:** clearer English and German instructions, including Windows OCR requirements, update checks, optional autostart and local area-log use.

The overlay design and the customizable Gold, Green and Red rune ratings remain unchanged.

### Downloads
- **Portable ZIP (3.81 MB):** extract the ZIP and open AtlasLens.exe inside the AtlasLens folder.
- **Windows x64 Setup (3.24 MB):** install into your user directory. Existing settings remain compatible.

Close the previous instance from the system tray before upgrading. If moving to a new portable folder, copy settings.json to retain your personal preferences. Windows PowerShell 5.1 and Windows OCR must be available.

414 automated tests passed; the Windows x64 build and installer contents have been verified. Native Windows gameplay testing remains outstanding. [Source code](https://github.com/siebirocks/AtlasLens/blob/main/source/AtlasLens-0.6.7-Source.zip).

AtlasLens is unsigned. Windows may show a security warning. Compare your download with the separate SHA256SUMS.txt and keep security protections enabled.
