## Faster recognition, same results

AtlasLens 0.5.0 improves the speed and efficiency of its existing Stash Price, Remnant Price and Rune Chain overlays.

- Direct pixel reads, reused sampling coordinates and exact glyph statistics reduce unnecessary allocations.
- The Remnant-title fallback reuses luminance values with a bounded local cache.
- Offline reference-image measurements: rune-symbol recognition roughly 365 ms → 170 ms; title-search fallback roughly 1.64 s → 0.15–0.17 s.
- Exact recognition output matched the previous version across 51 screenshot and rune-panel references. No changes to matching thresholds, market price requests, custom rune ratings, Windows OCR or the manual scan workflow.

Benchmarks measure individual recognition stages on Linux. Actual Windows scan latency includes capture and OCR and depends on hardware and resolution.

### Downloads
- **Portable ZIP** — extract to a writable folder and run AtlasLens.exe.
- **Windows x64 installer** — per-user install, Start menu entry and uninstaller.
- SHA256SUMS.txt contains checksums for both files.

**Windows security note:** These builds are unsigned; Microsoft Defender SmartScreen or Smart App Control may warn or block them. Use the official GitHub download, verify the SHA-256 checksums, and keep Windows security protections enabled. Report detections in GitHub Issues.

Automated tests and Windows cross-compilation passed; native Windows in-game testing is still pending.
