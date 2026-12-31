# AtlasLens

**Stay in Path of Exile 2. Know what your loot is worth.**

AtlasLens is a free, lightweight Windows overlay for stash prices, Remnant rewards, rune chains and Ritual Favours. No need to leave the game to look up every reward.

<p align="center">
  <a href="https://github.com/siebirocks/AtlasLens/releases/latest"><strong>Download AtlasLens</strong></a> · Windows x64 · Portable or Installer · English / Deutsch
</p>

<p align="center"><img src="docs/main-window-v0.5.51.png" alt="AtlasLens 0.5.51 main window" width="410"></p>

## Get started

| Version | Download |
| --- | --- |
| **Portable** — unzip and run AtlasLens.exe | [Windows x64 ZIP](https://github.com/siebirocks/AtlasLens/releases/download/v0.5.51/AtlasLens-0.5.51-Windows-x64-Portable.zip) |
| **Installer** — includes a Start menu entry and uninstaller | [Windows x64 EXE](https://github.com/siebirocks/AtlasLens/releases/download/v0.5.51/AtlasLens-0.5.51-Setup-Windows-x64.exe) |

Both contain the same application. The Portable ZIP is just 4.46 MB and contains only the executable, runtime data, a quick-start guide, checksums and license notices. No additional runtime downloads, test files or benchmarks.

Fully exit the older version before upgrading. If you extract the ZIP into a new folder, copy your existing settings.json there to retain your personal rune ratings and hotkeys.

> **Windows security note:** AtlasLens is unsigned. Microsoft Defender SmartScreen or Smart App Control may warn or block the application. Download only from the official GitHub release, verify SHA-256 checksums, and keep Windows security protections enabled.

## What's new in 0.5.51

- **More reliable Ritual recognition.** Additional recovery for compact Unique artwork, framed Omens and strongly colored backgrounds.
- **Remnant rewards and Rune Chain.** Recover missing reward rows and partially obscured rune symbols, with a price star separate from Best Chain. No Best Chain recommendation when all choices are rated Red.
- **Faster scans.** Fine-detail Unique comparison is more efficient while preserving recognition scores; the controlled Ritual board benchmark ran 6–9% faster.
- **Stash prices stay visible.** Holding Ctrl to withdraw a currency no longer dismisses all prices in a confirmed special stash tab.

247 main tests and 226 subtests passed, including race checks and a Windows cross-build. The 255 simulated Ritual boards produced 1,475/1,518 correct Unique cases and 107/108 correct Omen cases. An additional difficult blue-background control improved from 36/108 to 66/108 Omen cases. These are controlled tests, not complete live-game validation. Unknown items receive no speculative price. [Release history](https://github.com/siebirocks/AtlasLens/releases).

## Features

### Stash Price Checker

See individual market prices only on visibly occupied slots in supported special tabs. A game currency icon sits at the upper-right, with a compact price at the bottom. Prices are per item, not per stack. Holding Ctrl to withdraw an item keeps the other prices visible. Clicking an identified item hides its price; clicking free space within a confirmed stash keeps the others visible. Switch tabs or scroll and scan again.

<p align="center"><img src="docs/stash-prices-v0.5.7.png" alt="Illustrative stash with per-item currency prices" width="760"></p>

### Remnant Price Checker

See the value of each readable reward, with a larger gold star for the highest known value. Distinct Divine, Chaos and Exalted icons and colors keep prices easy to compare. Unreadable or unpriced rewards remain —.

<p align="center"><img src="docs/remnant-prices-v0.5.6.png" alt="Illustrative aligned Remnant reward price badges" width="760"></p>

### Rune Chain Checker

Only the gold-framed runes that carry forward are rated. Gold is top priority, Green means keep and Red means consider rerolling. Opulent defaults to Gold, but you can change any of the 34 ratings. BEST CHAIN prioritizes new Gold effects, then Green, then fewer Red effects; equivalent combinations are compared by the highest known reward price.

The compact rune strip shows previously observed choices in the current chain. A red × indicates an already recorded rune; a grey ? indicates uncertainty. Local selection history is inferred from clicks and confirmed area entries, not read from game memory.

<p align="center"><img src="docs/rune-ratings-v0.5.51.png" alt="All 34 customizable rune ratings" width="410"> <img src="docs/rune-dropdown-v0.5.51.png" alt="Direct Gold, Green and Red selection with keyboard focus" width="410"></p>

<p align="center"><img src="docs/selected-runes-v0.4.6.png" alt="Illustrative compact selected-rune strip and hover tooltip" width="760"></p>

### Ritual Price Checker

Open the Favours window and press your normal scan hotkey. Confidently identified stackable rewards show the total value when their quantity is readable. If only the identity and quote are known, /ea labels the individual item price instead of a guessed stack total.

Identifiable Uniques receive an approximate market reference marked ~ across their inventory footprint. This is the lowest available estimated value among listed uncorrupted same-art variants (~* when only corrupted references exist), not the value of individual rolls, corruption or an indistinguishable Runeforged or Runemastered variant. Missing quotes and ambiguous items remain unpriced. Generic rare equipment, tablets and waystones are not appraised.

<p align="center"><img src="docs/ritual-prices-v0.5.7.png" alt="Illustrative Ritual stack price layout" width="600"></p>

<sub>Overlay illustrations use public game references or synthetic test grids and recorded pricing data. They are not live gameplay screenshots. The Ritual illustration shows the stack-price layout.</sub>

## Controls and settings

1. Start AtlasLens and open Path of Exile 2 in borderless windowed mode.
2. Open a supported stash, Remnant or Ritual Favours panel.
3. Press **Alt + F** to scan once. Scan again after a tab change or reroll.
4. Choose Remnant rewards normally. Previously observed carry-over runes are shown when you scan the next panel.
5. Press **Ctrl + Alt + Backspace** to hide the overlay.

Change your hotkey, currency, language, opacity or font size in Settings. Use Edit rune ratings to customize priorities. Check for updates runs in the background when requested and opens the official release page when a new version is available.

<p align="center"><img src="docs/settings-v0.5.51.png" alt="Compact settings" width="410"> <img src="docs/update-available-v0.5.51.png" alt="Illustrative update notification" width="410"></p>

<sub>Application previews are rendered from the current UI layout; the update notification is illustrative.</sub>

## Feedback and source

Found a bug or have an idea? [Open an issue](https://github.com/siebirocks/AtlasLens/issues) with your version and what happened. A native screenshot with the overlay, if you have one, can help improve recognition.

[Source code for 0.5.51](source/AtlasLens-0.5.51-Source.zip) is available separately for developers. You do not need it to run AtlasLens.

---

*AtlasLens is an independent, non-commercial project and is not affiliated with or endorsed by Grinding Gear Games. It reads the screen only when you manually trigger a scan, does not send game inputs and does not read game-process memory. Public market data is refreshed separately and cached; updates are not downloaded or installed automatically. [GGG third-party policy](https://www.pathofexile.com/developer/docs#policy). Game art and references belong to their respective owners; data-source notes and third-party notices are included.*

