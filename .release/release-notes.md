## Refined rune tracking and repeat update checks

AtlasLens 0.4.9 is a focused reliability update for the existing three overlays: Stash Prices, Remnant Rewards and Rune Chain.

- **Rune history:** a temporarily unreadable game log no longer erases previous selections. They appear uncertain until the expedition is confirmed again; a confirmed new area still resets the chain.
- **Bait / Power:** the shared rune symbol is no longer treated as a definite Power rune when its recipe cannot be identified. Ambiguous symbols display a grey ? instead of an incorrect recommendation.
- **Check again:** when an update is available, the official release link remains visible and a separate button lets you recheck without restarting AtlasLens. A failed request retains the previous link.

Market pricing and the three overlay features remain unchanged; manual scans only. No extra runtime downloads or automatic updates.

### Downloads
- **Portable ZIP** — extract it to a writable folder and run AtlasLens.exe.
- **Windows x64 installer** — per-user install, Start menu entry and uninstaller.
- SHA256SUMS.txt contains the checksums for both files.

**Windows security note:** The builds are unsigned, so Microsoft Defender SmartScreen or Smart App Control may warn or block them. Download only from the official GitHub release, verify SHA-256 checksums, and keep Windows security protections enabled. Report any detection in GitHub Issues.

Automated tests passed, including Windows cross-compilation, offline screenshot fixtures and the new regression checks. Native Windows gameplay testing remains pending.
