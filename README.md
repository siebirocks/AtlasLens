# AtlasLens

**Stay in Path of Exile 2. Know what your loot is worth.**

AtlasLens is a free, lightweight Windows overlay for stash prices, Remnant rewards and rune chains. No need to leave the game to look up every reward.

<p align="center">
  <a href="https://github.com/siebirocks/AtlasLens/releases/latest"><strong>Download AtlasLens</strong></a> · Windows x64 · Portable or Installer · English / Deutsch
</p>

<p align="center"><img src="docs/main-window-v0.6.7.png" alt="AtlasLens 0.6.7 main window" width="410"></p>

## Get started

| Version | Download |
| --- | --- |
| **Portable** — unzip the AtlasLens folder and run AtlasLens.exe | [Windows x64 ZIP](https://github.com/siebirocks/AtlasLens/releases/download/v0.6.7/AtlasLens-0.6.7-Windows-x64-Portable.zip) |
| **Installer** — includes a Start menu entry and uninstaller | [Windows x64 EXE](https://github.com/siebirocks/AtlasLens/releases/download/v0.6.7/AtlasLens-0.6.7-Setup-Windows-x64.exe) |

Both contain the same application. The Portable ZIP is just 3.81 MB and contains only the executable, runtime data, a quick-start guide, checksums and license notices. No additional runtime downloads, test files or benchmarks. Windows PowerShell 5.1 and Windows OCR must be available.

Fully exit the older version before upgrading. If you extract to a new location, copy your existing settings.json into the new AtlasLens folder to retain your personal rune ratings and hotkeys.

> **Windows security note:** AtlasLens is unsigned. Microsoft Defender SmartScreen or Smart App Control may warn or block the application. Download only from the official GitHub release, compare the downloaded file with the separate SHA256SUMS.txt on the release page, and keep Windows security protections enabled.

## What's new in 0.6.7

- **More reliable Remnant prices.** Recovered rows remain distinct even when some rewards have no market price. A similar-looking but different rune will no longer receive another item's price just because its own quote is missing.
- **Safer build.** Updated to Go 1.27.5, including security fixes. There is no new runtime to install.
- **Cleaner downloads.** The Portable ZIP keeps everything together in one AtlasLens folder, with clearer English and German instructions.
- **Same familiar overlay.** Stash pricing, reward badges and editable rune ratings stay in place.

414 automated tests passed; the Windows x64 build and installer payload have been verified. Controlled offline results are not a guarantee of every live in-game result. [Release history](https://github.com/siebirocks/AtlasLens/releases).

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

<p align="center"><img src="docs/rune-ratings-v0.6.7.png" alt="All 34 customizable rune ratings" width="410"> <img src="docs/rune-dropdown-v0.6.7.png" alt="Direct Gold, Green and Red selection with keyboard focus" width="410"></p>

<p align="center"><img src="docs/selected-runes-v0.4.6.png" alt="Illustrative compact selected-rune strip and hover tooltip" width="760"></p>

<sub>Overlay illustrations use public game references or synthetic test grids and recorded pricing data. They are not live gameplay screenshots.</sub>

## Controls and settings

1. Start AtlasLens and open Path of Exile 2 in borderless windowed mode.
2. Open a supported stash or Remnant panel.
3. Press **Alt + F** to scan once. Scan again after a tab change or a new Remnant.
4. Choose Remnant rewards normally. Previously observed carry-over runes are shown when you scan the next panel.
5. Press **Ctrl + Alt + Backspace** to hide the overlay.

Change your hotkey, currency, language, opacity or font size in Settings. Use Edit rune ratings to customize priorities. AtlasLens checks the latest public GitHub release at startup or when you select Check for updates. A newer release links to the official download page; nothing is installed automatically. Start with Windows is optional and uses a per-user AtlasLens startup entry. Windows OCR runs locally, preferring English (en-US), then the Windows profile language if unavailable. The UI language is independent.

<p align="center"><img src="docs/settings-v0.6.7.png" alt="Compact settings" width="410"> <img src="docs/update-available-v0.6.7.png" alt="Illustrative update notification" width="410"></p>

<p align="center"><img src="docs/settings-dropdown-v0.6.7.png" alt="Settings dropdown" width="410"></p>

<sub>Application previews are rendered from the current UI layout; the update notification is illustrative.</sub>

## Feedback and source

Found a bug or have an idea? [Open an issue](https://github.com/siebirocks/AtlasLens/issues) with your version and what happened. Include the affected feature and what you expected to see.

[Source code for 0.6.7](source/AtlasLens-0.6.7-Source.zip) is available separately for developers. You do not need it to run AtlasLens.

---

*AtlasLens is an independent, non-commercial project and is not affiliated with or endorsed by Grinding Gear Games. It reads the screen only when you manually trigger a scan, does not send game inputs and does not read game-process memory. During a manual Remnant scan it may read the game’s local Client.txt area-generation records to distinguish map instances for rune tracking; it does not save or transmit raw log lines or chat history. Public market data is refreshed separately and cached; updates are not downloaded or installed automatically. [GGG third-party policy](https://www.pathofexile.com/developer/docs#policy). Game art and references belong to their respective owners; data-source notes and third-party notices are included.*

