### More reliable rune selection tracking and stash overlays

- Similar-looking Remnant lists are compared with local visual context from the **same manually requested screenshot**, instead of treating equal recipe lists as equal remnants.
- A red **×** still means a previously recorded rune selection. A grey **?** means an uncertain selection, such as a changed or rerolled list; it is not counted as a definite duplicate or recommended as a definite new effect. Confirmed observed picks, including visible zero, one or two carry-over runes, are handled independently; a new Grand Expedition resets the chain.
- Clicking a recognised stash slot hides only that slot's price. Switching tabs, scrolling, focus changes or other input discard stale labels. Input that changes the scene while the scan is running cancels the outdated result.
- Area detection ignores chat-like log lines. The overlay still captures only on a manual scan, never sends game inputs and never reads game-process memory.
- Market request/cache behaviour, rune preferences, artwork and the AtlasLens icon are unchanged. No proxy, additional dependencies, or fees.

Selection tracking remains a local visual inference from recognised reward clicks, not a read of actual confirmed in-game activation. Real Windows / PoE 2 click tracking and display still need a live smoke test.

**Testing:** 67 full reference-suite tests and 45 subtests, plus an additional passing zero/one/two-carry-over regression test; race check, Windows build and package, icon and integrity checks passed.

**Windows security note:** AtlasLens is unsigned. Microsoft Defender SmartScreen or Smart App Control may warn or block it. Download only from the official GitHub release, verify SHA256SUMS.txt, and keep Windows security protections enabled. Report any detection in GitHub Issues.
