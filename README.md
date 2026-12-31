# AtlasLens

**Stay in Path of Exile 2. Know what your loot is worth.**

AtlasLens is a free, lightweight Windows overlay for stash prices, Remnant rewards and rune chains. No need to leave the game to look up every reward.

<p align="center">
  <a href="https://github.com/siebirocks/AtlasLens/releases/latest"><strong>Download AtlasLens</strong></a> · Windows x64 · Portable or Installer · English / Deutsch
</p>

<p align="center"><img src="docs/main-window-v0.5.57.png" alt="AtlasLens 0.5.57 main window" width="410"></p>

## Get started

| Version | Download |
| --- | --- |
| **Portable** — unzip and run AtlasLens.exe | [Windows x64 ZIP](https://github.com/siebirocks/AtlasLens/releases/download/v0.5.57/AtlasLens-0.5.57-Windows-x64-Portable.zip) |
| **Installer** — includes a Start menu entry and uninstaller | [Windows x64 EXE](https://github.com/siebirocks/AtlasLens/releases/download/v0.5.57/AtlasLens-0.5.57-Setup-Windows-x64.exe) |

Both contain the same application. The Portable ZIP is just 3.46 MB and contains only the executable, runtime data, a quick-start guide, checksums and license notices. No additional runtime downloads, test files or benchmarks.

Fully exit the older version before upgrading. If you extract the ZIP into a new folder, copy your existing settings.json there to retain your personal rune ratings and hotkeys.

> **Windows security note:** AtlasLens is unsigned. Microsoft Defender SmartScreen or Smart App Control may warn or block the application. Download only from the official GitHub release, verify SHA-256 checksums, and keep Windows security protections enabled.

## What's new in 0.5.57

- **Focused on the essentials.** The Ritual Favours overlay has been removed. AtlasLens now focuses on occupied stash slots, Remnant prices and Rune Chain.
- **More reliable Remnants.** Recover when older window positions prevent recognition, exclude bonus rewards from selectable combinations, and prevent separate text fragments from creating erroneous item quantities or names.
- **Faster recognition preparation.** Optimized image contrast and reward-row geometry without changing recognition thresholds or the look of the overlay.
- **Stash prices stay visible.** Holding Ctrl to withdraw a currency no longer dismisses all prices in a confirmed special stash tab.

337 automated tests passed; the Windows x64 build and installer payload have been verified. Offline recognition tests are not a guarantee of every live in-game result. [Release history](https://github.com/siebirocks/AtlasLens/releases).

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

<p align="center"><img src="docs/rune-ratings-v0.5.57.png" alt="All 34 customizable rune ratings" width="410"> <img src="docs/rune-dropdown-v0.5.57.png" alt="Direct Gold, Green and Red selection with keyboard focus" width="410"></p>

<p align="center"><img src="docs/selected-runes-v0.4.6.png" alt="Illustrative compact selected-rune strip and hover tooltip" width="760"></p>

<sub>Overlay illustrations use public game references or synthetic test grids and recorded pricing data. They are not live gameplay screenshots.</sub>

## Controls and settings

1. Start AtlasLens and open Path of Exile 2 in borderless windowed mode.
2. Open a supported stash or Remnant panel.
3. Press **Alt + F** to scan once. Scan again after a tab change or a new Remnant.
4. Choose Remnant rewards normally. Previously observed carry-over runes are shown when you scan the next panel.
5. Press **Ctrl + Alt + Backspace** to hide the overlay.

Change your hotkey, currency, language, opacity or font size in Settings. Use Edit rune ratings to customize priorities. Check for updates runs in the background when requested and opens the official release page when a new version is available.

<p align="center"><img src="docs/settings-v0.5.57.png" alt="Compact settings" width="410"> <img src="docs/update-available-v0.5.57.png" alt="Illustrative update notification" width="410"></p>

<sub>Application previews are rendered from the current UI layout; the update notification is illustrative.</sub>

## Feedback and source

Found a bug or have an idea? [Open an issue](https://github.com/siebirocks/AtlasLens/issues) with your version and what happened. Include the affected feature and what you expected to see.

[Source code for 0.5.57](source/AtlasLens-0.5.57-Source.zip) is available separately for developers. You do not need it to run AtlasLens.

---

*AtlasLens is an independent, non-commercial project and is not affiliated with or endorsed by Grinding Gear Games. It reads the screen only when you manually trigger a scan, does not send game inputs and does not read game-process memory. Public market data is refreshed separately and cached; updates are not downloaded or installed automatically. [GGG third-party policy](https://www.pathofexile.com/developer/docs#policy). Game art and references belong to their respective owners; data-source notes and third-party notices are included.*

