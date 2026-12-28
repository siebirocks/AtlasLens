## Even faster recognition and OCR image preparation

AtlasLens 0.5.1 improves the performance of its existing Stash Price, Remnant Price and Rune Chain overlays without changing matching thresholds or the manual scan workflow.

- Overlapping rune candidates reuse exact comparison results within the same manually captured frame. The bounded local cache is discarded after each scan.
- Bundled recipe names and translations are indexed once instead of repeatedly searched.
- The OCR worker receives the same lossless PNG pixels, with uncompressed encoding for normal-sized crops and quick compression for larger images.

Offline reference-image measurements: rune-symbol recognition roughly 168 ms → 90–106 ms; local PNG encode/decode roughly 135–150 ms → 7–8 ms. The latter is image preparation, not OCR recognition itself. 51 screenshot/reference recognition results remain exactly identical, and the indexed recipe and PNG pixel-equivalence tests passed. Actual Windows capture, OCR and end-to-end delay depend on hardware and remain unmeasured.

No new runtime dependencies, extra screen scans, automated game inputs or market-price changes.

### Downloads
- **Portable ZIP** — extract to a writable folder and run AtlasLens.exe. Includes the source and build instructions.
- **Windows x64 installer** — per-user install, Start menu entry and uninstaller.
- SHA256SUMS.txt contains checksums for both files.

**Windows security note:** These builds are unsigned; Microsoft Defender SmartScreen or Smart App Control may warn or block them. Use the official GitHub download, verify the SHA-256 checksums, and keep Windows security protections enabled. Report detections in GitHub Issues.

Automated tests and Windows cross-compilation passed; native Windows in-game testing is still pending.
