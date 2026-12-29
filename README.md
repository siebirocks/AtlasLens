# AtlasLens

**Stay in Path of Exile 2. Know what your loot is worth.**

AtlasLens started with a simple idea: spending more time playing and less time switching between the game and price-checking websites. It’s a lightweight Windows overlay focused on four things: stash prices, Remnant rewards, rune chains, and Ritual Favours.

<p align="center">
  <a href="https://github.com/siebirocks/AtlasLens/releases/latest"><strong>Download AtlasLens</strong></a> · Windows x64 · Portable or Installer · English / Deutsch
</p>

<p align="center">
  <img src="docs/main-window-v0.5.14.png" alt="AtlasLens main window with the four overlay features" width="410">
</p>

## Get started

Choose the version that suits you. Both use the same application; no extra runtime downloads are needed. Fully exit AtlasLens before upgrading. If you extract the portable version to a new folder, copy your existing `settings.json` there to keep your preferences.

| Version | Download |
| --- | --- |
| **Portable** — unzip and run `AtlasLens.exe` | [Windows x64 ZIP](https://github.com/siebirocks/AtlasLens/releases/download/v0.5.14/AtlasLens-0.5.14-Windows-x64-Portable.zip) |
| **Installer** — includes a Start menu entry and uninstaller | [Windows x64 EXE](https://github.com/siebirocks/AtlasLens/releases/download/v0.5.14/AtlasLens-0.5.14-Setup-Windows-x64.exe) |

> **Windows security note:** AtlasLens is currently unsigned. Microsoft Defender SmartScreen or Smart App Control may warn about or block the application. Download only from the official GitHub release, verify the SHA-256 checksums in `SHA256SUMS.txt`, and keep Windows security protections enabled. If Defender detects a threat, please report the exact detection in [GitHub Issues](https://github.com/siebirocks/AtlasLens/issues).

## What's new in 0.5.14

**Rune Chain recognition.** Improved recognition of dense gold frames, pale frames and blue-leading Remnant rows. The exact recipe name for embedded-quantity rewards now resolves correctly. Unknown or ambiguous identities still show a grey ? instead of a guessed rating. The familiar Remnant price badges are unchanged.

**Stash prices stay visible.** A click in free space inside a recognized stash keeps its price labels. Clicking a recognized item hides only that price; navigation, scrolling, focus changes and other invalidating inputs clear outdated overlays. Dark Expedition Alloy slots receive an additional guarded occupancy check.

**Ritual prices.** Improved heading detection and quantity recovery using the same manual screenshot. If a supported item and quote are recognized but its stack size is unreadable, a clearly marked `/ea` unit price appears instead of a guessed total.

**Simpler settings.** Pick Gold, Green or Red and other settings directly from dropdowns. Use the mouse or arrow keys, Enter to confirm and Escape to cancel. Custom settings are kept when you reuse your previous `settings.json`. The legacy calibration controls are removed.

<p align="center"><img src="docs/rune-dropdown-v0.5.14.png" alt="Direct Gold, Green and Red rune priorities" width="410"> <img src="docs/settings-dropdown-v0.5.14.png" alt="Direct settings dropdown" width="410"></p>

137 main tests and 49 subtests passed. The focused race checks, Linux and Windows vet, x64 cross-build and installer-content verification passed. Latest reported Remnant reference: all 16 visible carry-over frames matched in three exposure variants with transcribed OCR. Native Windows and live PoE 2 behavior have not been independently verified.

### Improvements introduced in 0.5.9

**Faster Ritual recognition.** The matching stage is about 2.2× faster in offline benchmarks, with additional guarded alignment recovery for shifted icons. 603 of 756 known controlled icon variants were correctly recognized, up from 587 in 0.5.8. Unsupported or ambiguous items and unreadable counts are still left unpriced rather than deliberately guessed.

**Faster stash scans.** The tab detector is roughly twice as fast, with identical classification scores on 42 reference and negative images. The occupied-slot requirement and compact price layout stay the same.

**More reliable Remnant reward text.** A damaged name can now be checked again against the same captured image, requiring the same quantity and verified identity before the price is updated. Rune Chain gold-crown, two-rune, selected-rune and price tie-break regressions passed. The familiar Remnant price badges are unchanged.

111 main tests and 46 subtests passed, plus a separate overlapping Stash-reference suite (8 main and 120 subtests). The full available race test, Linux and Windows vet, cross-build and installer-content verification passed. Benchmark figures refer to individual offline processing stages, not end-to-end live scan times. Native Windows/PoE 2 verification is still pending; unknown lookalikes may be misidentified. See the bundled test report for scope.

### Improvements introduced in 0.5.7

**Cleaner stash prices.** The currency icon now sits in the top-right corner of each occupied slot. A compact, centered amount at the bottom leaves more of the item visible. Silver means Exalted, yellow means Chaos and amber means Divine. Remnant price badges retain the 0.5.6 design.

**Ritual Price Checker.** Open Favours and use the same scan hotkey. AtlasLens shows the whole-stack value of confidently recognized supported Omens and other fixed-market items when their count is readable. This is a first limited version: unreadable or ambiguous items and variable equipment receive no guessed valuation.

**Best Chain fixes.** The additional same-frame frame/spike recognition handles the pale and blue-framed gold crowns from two reported examples. Identical confirmed carry effects still use the highest known reward price to break ties.

The combined automated tests passed (126 top-level tests and 176 subtests), including the reported-photo replays. Native Windows ingame recognition and Ritual quantity OCR still need a smoke test. The market requests and manual single-capture workflow are unchanged.

### Improvements introduced in 0.5.6

**Spot the value instantly.** Prices are now bold, easy to read and color-coded by currency: gold for Divine, violet for Chaos and blue for Exalted. Each badge uses the actual currency icon, and Remnant rewards are neatly aligned with a larger star for the highest known value.

- Stash prices appear only where an item is visibly present, rather than in empty slots.
- Remnant recognition handles compact panels more reliably and can re-read missing reward text from the same manual scan. Unknown prices remain marked with a dash.
- Best Chain compares single and double carry-over choices, including the best known option when all runes are rated red. Unclear rune identities display a grey ? instead of a misleading rating.
- Rune history now recognizes clicks in the blank part of the confirmed reward row to the right of the rune symbols.

The automated tests passed (115 top-level tests and 164 subtests). Native Windows gameplay testing of the rune-history improvements is still pending. Prices and the manual scan workflow remain unchanged.

### Improvements introduced in 0.5.1

**Even faster scans.** Overlapping rune candidates now reuse exact comparisons from the same manually captured frame. The bounded cache is discarded after the scan. Bundled recipe names are indexed once, and the OCR image uses faster lossless PNG encoding.

In offline reference-image benchmarks, rune recognition fell from roughly 168 ms to 90–106 ms. PNG encode/decode for OCR preparation fell from roughly 135–150 ms to 7–8 ms. The latter is image preparation, not OCR recognition itself. All 51 reference recognition results still match exactly, and the translated-recipe and decoded-pixel equivalence tests passed.

The measurements are individual Linux stages, not end-to-end Windows in-game timings. The OCR worker, recognition thresholds, prices, hotkeys and three overlay features remain unchanged.

### Improvements introduced in 0.5.0

**Faster recognition, same results.** AtlasLens now reads and compares pixels more efficiently, reuses sample positions and avoids unnecessary temporary allocations. The fallback that searches for a Remnant title uses a bounded local luminance cache.

In offline RGBA reference-image benchmarks, the rune-symbol detector took roughly 170 ms instead of 365 ms, and the title-search fallback fell from around 1.64 s to 0.15–0.17 s. The exact recognition results matched 0.4.9 across 51 reference images. These are individual recognition stages measured on Linux, not end-to-end Windows in-game timings. Capture and Windows OCR have not been changed.

No changes to prices, custom rune priorities, the three overlay features, recognition thresholds or the manual scan hotkey. No additional downloads or game inputs.

### Improvements introduced in 0.4.9

- **Keep your rune history.** A temporarily missing or unreadable game log no longer erases earlier observations. They are marked uncertain until the expedition is confirmed again; a confirmed new area still resets the chain.
- **Safer Bait / Power recognition.** Both use the same symbol. When the recipe cannot distinguish them, AtlasLens shows a grey ? instead of a misleading Power rating.
- **Check again.** The gold Update available link remains visible, and the separate Check again button lets you recheck without restarting.

The market price requests, stash pricing and manual scan workflow remain as before.

### Improvements introduced in 0.4.8

**Check for updates whenever you want.** Click the new button next to the version number. AtlasLens checks the latest stable GitHub release in the background. It briefly shows **Up to date** or **Check failed** if there is no newer release or the request fails. **Update available** opens the official release page. The startup check still runs automatically. No downloads or installations happen automatically, and the market prices work as before.

### Improvements introduced in 0.4.7

- Nearby Remnants with very similar visuals no longer erase earlier observed rune selections. Ambiguous choices stay visible with a grey ? instead of disappearing.
- Long expeditions retain their rune history even when the last area entry is far back in the game log.
- The compact rune strip and its tooltips avoid the recognised Remnant panel. The familiar centered layout remains whenever there is enough space.

No changes to market prices or the startup update check.

### Features introduced in 0.4.6

**Your chosen runes, at a glance.** The new compact rune strip sits at the top center of the game when space allows while you inspect a manually scanned Remnant. It shows the original rune symbols without duplicates. Hover over any icon to see its name. Uncertain selections display a grey ?. The strip and tooltips move or reflow to avoid the recognised recipe panel when needed. The strip disappears along with the Remnant overlay, so it stays out of the way while you play.

<p align="center"><img src="docs/selected-runes-v0.4.6.png" alt="Compact centered rune-history overlay with Opulent Rune hover tooltip" width="760"></p>

<sub>Illustrative placement and hover design, not a live in-game screenshot.</sub>

**Update notifications.** AtlasLens checks GitHub at startup and when you click Check for updates. If a newer stable release is available, a small gold button appears next to the version number. Click it to open the official release page, or use Check again to refresh the available version. Nothing is downloaded or installed automatically, and the market prices work as before.

<p align="center"><img src="docs/update-available-v0.5.14.png" alt="AtlasLens main window displaying an Update available button" width="410"></p>

### Improvements introduced in 0.4.5

Rune selection tracking now uses visual context from the same manual scan to distinguish similar-looking Remnants. A red × means a previously recorded selection; a grey ? means an uncertain selection, such as a changed recipe list. A click on a supported stash slot hides just its price. As of 0.5.14, clicking free space inside the recognized stash keeps other prices visible; navigation, scrolling and other invalidating input clear the old overlay. No new scans, market endpoints, backend or subscription.

### App icon introduced in 0.4.4

AtlasLens now has its own gold compass icon on the executable, taskbar, tray and installer. The price and rune-chain features from 0.4.3 are unchanged.

<p align="center"><img src="docs/app-icon-v0.4.4.png" alt="AtlasLens gold compass icon at application and system tray sizes" width="640"></p>

<sub>Illustrative icon preview, not a live Windows screenshot.</sub>

### Rune Chain improvements introduced in 0.4.3

**See which runes you have already chosen.** After a normal Remnant scan, AtlasLens remembers the runes from a recognised reward you click in a Grand Expedition. A red × marks previously recorded runes and BEST CHAIN prioritises new effects, including combinations with two propagating runes. No extra confirmation key. The 34 custom Gold, Green and Red ratings and original rune symbols remain available.

<p align="center"><img src="docs/settings-v0.5.14.png" alt="Rounded AtlasLens settings" width="410"> <img src="docs/rune-ratings-v0.5.14.png" alt="All 34 personal rune ratings" width="410"></p>

## What AtlasLens does

### Stash Price Checker

See the individual market value of currency, runes, essences and other supported stash contents directly on their occupied slots. A real currency icon in the upper-right and a compact bold number at the bottom distinguish Exalted (silver), Chaos (yellow) and Divine (amber). Empty or unreadable slots have no speculative prices. The public market data refreshes in the background, so you don't have to look up each item separately.

<p align="center"><img src="docs/stash-prices-v0.5.7.png" alt="Currency stash with per-item Exalted, Chaos and Divine prices" width="760"></p>

<sub>Illustrative preview using a grayscale currency-tab reference and a recorded market snapshot from 27 December 2026. Prices are per item, not per stack.</sub>

### Remnant Price Checker

See what each readable reward is worth in Exalted, Chaos or Divine Orbs. Compact badges display the actual currency icon, amount and denomination. The highest known value gets a larger gold star; an unreadable or unpriced reward remains —.

<p align="center"><img src="docs/remnant-prices-v0.5.6.png" alt="Compact aligned Remnant reward prices with gold and violet currency badges and highest-value star" width="760"></p>

<sub>Illustrative offline rendering of the current price layout on a public game reference using a recorded market snapshot, not a live Windows screenshot.</sub>

### Ritual Price Checker

Open the Favours window and press your normal scan hotkey. The overlay uses the compact inventory price design and values the **entire visible stack** (unlike the per-item Stash display). Supported, confidently identified Omens and other fixed-market items show a total when their quantity and market quote are known. If the quantity is unreadable but the identity and quote are known, the price is explicitly marked `/ea` for one item. Shared currency-tier artwork, ambiguous identities and variable equipment receive no guessed valuation. The feature has its own ON/OFF toggle.

<p align="center"><img src="docs/ritual-prices-v0.5.7.png" alt="Illustrative Ritual Favours test grid showing supported prices and skipped unknown items" width="600"></p>

<sub>Illustrative synthetic test grid using the unchanged 0.5.7 price layout (before the unit-price fallback), public catalog descriptors and recorded market-price data. Not a live gameplay screenshot.</sub>

### Rune Chain Checker

Focus on the runes that actually carry forward. A gold star is the highest priority, green means keep, and red means consider rerolling. Opulent defaults to Gold, but any rune can be assigned Gold, Green or Red. When two or more runes carry forward, AtlasLens compares recognised combinations by distinct Gold runes first, then Green runes, then fewer Red runes.

Click any of the 34 rune rows and choose Gold, Green or Red from the dropdown. Arrow keys move the focus, Enter confirms and Escape cancels without changing your choice. Your preferences are saved locally; Reset ratings restores the defaults. Only visible gold-framed carry-over runes are marked; a crown with an unclear identity shows ?. Currency badge colors are separate from rune ratings.

After a manual Remnant scan, click the reward row to the right of the rune symbols. AtlasLens records the observed choice and its recognized propagating runes locally. A red × means the rune was previously recorded in this tracked chain; it contributes no additional value to BEST CHAIN. A grey ? marks an uncertain earlier selection or a shared Bait/Power glyph that could not be distinguished; it does not count as a confidently new effect. A new logbook area/seed clears the history automatically through the local `Client.txt` area entries. **Clear chain** is available if you change your plan. Selection tracking is inferred from clicks, not a read of actual in-game activation; unreadable rows or a missing log are not guessed. If the log is temporarily unavailable, earlier observations remain visible as uncertain until the area is confirmed again. Rerolls or missed clicks can leave the local history out of sync; ambiguous earlier observations are retained with a grey ? rather than silently discarded.

<p align="center"><img src="docs/rune-chain-v0.4.3.png" alt="Illustrative red cross for already-selected Opulent and BEST CHAIN for two new runes" width="680"></p>

<sub>Main window and settings are offline-rendered previews from the application UI layout. Illustrative overlay previews based on public game references. Gold frames and recorded selection in the rune-chain example are simulated. The native Windows click-tracking path still needs an in-game smoke test.</sub>

## Controls

1. Start AtlasLens and open Path of Exile 2 in borderless windowed mode.
2. Open a supported stash tab, Remnant panel, or Ritual Favours window.
3. Press **Alt + F** to scan. Scan again after switching tabs or rerolling a remnant.
4. Choose a recognized reward by clicking the reward row to the right of the rune symbols, then scan the next Remnant to see the observed rune history.
5. Hover over a selected rune in the compact strip to see its name; press **Ctrl + Alt + Backspace** to hide the overlay.

You can change the scan hotkey, currency, language, opacity and font size in **Settings**. Change rune priorities in **Edit rune ratings**. If another price overlay also uses Alt + F, close it first or choose a different shortcut.

## Feedback

Something missing? Found a bug or a way to make AtlasLens better? [Open an issue](https://github.com/siebirocks/AtlasLens/issues). Please include the version you're using and a short description of what happened.

The Portable ZIP includes the complete source, build instructions, visual-descriptor source attribution and third-party notices.

---

*AtlasLens is an independent, non-commercial project and is not affiliated with or endorsed by Grinding Gear Games. It reads the screen only when you manually trigger a scan, does not send game inputs, and does not read game-process memory. During a manually requested scan and its visible results in the confirmed game window, a local read-only input receiver observes reward and stash-slot clicks and invalidates stale coordinates on other input. Visual context uses only local small brightness descriptors computed from the same manual image; none of those descriptors or captured screens are transmitted. It never saves keyboard codes, typed text or mouse movement. The rune strip uses the current cursor position only to display a local name tooltip while the manual overlay is visible. Each startup or explicit manual update check uses a bounded public GitHub release request; there is no automatic download or installation. Only local rune selections are retained for the current chain; the game log is read for area identity, not chat content. [GGG third-party policy](https://www.pathofexile.com/developer/docs#policy). Game reference images and currency art belong to their respective owners; see the bundled data-source notes.*
