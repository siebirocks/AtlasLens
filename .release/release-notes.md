### A proper AtlasLens logo

AtlasLens now uses its own gold compass icon rather than the Windows default application icon.

- The new icon appears on the EXE, taskbar/window, system tray and installer.
- Nine embedded sizes, from 16 to 256 px, keep the icon readable even next to the clock.
- The Remnant, Rune Chain and Stash Price Checkers are unchanged from 0.4.3. All personal rune ratings and automatic selection tracking remain available.

Both releases contain the same application. No extra runtime downloads needed. Automated offline tests and race check passed; the executable and installer icon resources match the artwork byte-for-byte, and both packages passed integrity checks. Actual Windows rendering and in-game click tracking still need a Windows smoke test.

**Windows security note:** AtlasLens is unsigned. Microsoft Defender SmartScreen or Smart App Control may warn or block it. Download only from the official GitHub release, verify SHA256SUMS.txt, and keep Windows security protections enabled. Report any detection in GitHub Issues.
