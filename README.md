# AtlasLens for Path of Exile 2

A small, native Windows x64 overlay for Path of Exile 2. AtlasLens is an independent, non-commercial project and is not affiliated with or endorsed by Grinding Gear Games.

## Download

[Latest release](https://github.com/siebirocks/AtlasLens/releases/latest)

- **Portable ZIP** – extract to a writable folder and launch `AtlasLens.exe`. Includes source code, build instructions and test reports.
- **Windows installer** – run the setup executable; installs for your Windows user with a Start menu entry and uninstaller. No additional runtime installation is needed.

Both packages use the same Windows x64 application binary. The installer is unsigned.

## Features

- Individual market prices in supported specialised stash tabs.
- Remnant reward prices with Currency icons and a star for the highest reliably valued reward.
- Rune Chain evaluation: only confirmed gold-framed carry-over runes get marks, a gold star for Opulent when rated green, and best recognised combinations when two or more carry-over runes are available.
- Configurable rune ratings, English by default (German available), configurable manual scan hotkey (Alt+F by default).
- Public market data refreshes independently in the background. Each screen scan is manually triggered; AtlasLens does not send game inputs or read game-process memory.

## Usage

Open the relevant stash tab or Remnant panel in PoE 2's borderless windowed mode and press **Alt+F**. Scan again after changing the panel or rerolling. **Ctrl+Alt+Backspace** hides the overlay. Exit any older price overlays that use the same hotkey before starting AtlasLens.

## Verification and limitations

Version 0.4.0 passed 52 automated tests plus a separate live public-market audit (45 subtests, race detection and static analysis). Portable and installer contents were verified against the same cross-compiled binary. Actual Windows installation, OCR, overlay rendering and live game behaviour still require a Windows/PoE 2 smoke test. Prices are estimates; unknowns, legacy items and derived values are distinguished. Rune advice ranks recognised visible options, not the complete expedition route.

See the bundled README, changelog, data-source documentation and third-party notices. [GGG third-party policy](https://www.pathofexile.com/developer/docs#policy).
