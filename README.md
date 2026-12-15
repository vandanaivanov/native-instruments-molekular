<h1 align="center">Native Instruments Molekular - Modular Effects Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-166534?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Native Instruments Molekular - modular effects plugin, effect modules, routing chains, parameter morphing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Molekular on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Install in One Click</h2>

<p align="center">
  <a href="https://vandanaivanov.github.io/native-instruments-molekular/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a Morph Snapshot browser panel that stores up to 64 named morph states per preset and recalls them from the plugin header.
* Fixed an audio dropout that occurred when reordering modules in chains longer than eight slots while the host transport was running.
* Improved CPU efficiency for the Delay and Reverb module groups by roughly 12 percent on multi-core systems.
* Updated the VST3 wrapper to SDK 3.7.6 and the AAX wrapper to the current Avid build for better host compatibility.
* Removed the legacy 32-bit installer and the standalone helper utility from the Windows package.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-10 | Morph Snapshot browser, chain reorder fix, lower CPU use |
| 2026.1 | 2026-01-14 | New Pitch Drift module, preset tagging, host crash fix |
| 2025.4 | 2025-11-19 | VST3 wrapper update, undo history depth increase |
| 2025.3 | 2025-09-30 | Routing chain copy and paste, UI scaling fix |
| 2025.2 | 2025-08-12 | 12 additional effect modules, WAV export fix |

## Core features

* Route up to six effect modules in freely orderable chains with per-slot wet and dry mixing.
* Browse a library of more than 120 effect modules spanning modulation, delay, dynamics, pitch, and spectral processing.
* Morph between any two parameter states with the XY pad or automate morph position from the host.
* Store and recall named morph snapshots inside every preset file.
* Use sidechain input to drive envelope followers, LFOs, and dynamics modules independently of the main signal.
* Control any parameter through the modulation matrix, with up to eight assignable modulation sources.
* Run as VST3, VST2, and AAX plugins inside Windows DAWs with full parameter automation and state recall.
* Save and share routing chains and module banks as .nksr preset files.

## Migration from previous versions

Version 2026.2 drops support for the legacy 32-bit plugin format, which means existing projects that still load the 32-bit build will open with the plugin missing. Preset files created in 2025.x versions load without conversion, but the old standalone helper utility is no longer installed and any shortcuts pointing to it should be deleted. Morph snapshots are stored inside the preset file rather than in a separate folder, so no manual relocation is needed for new saves.

Before upgrading, back up your preset folder at `Documents\Native Instruments\User Content\Molekular` and export any routing chains you rely on through the plugin's Save Chain option. Install the 2026.2 package over the existing installation, then reopen your DAW and rescan plugins. If your host still lists the 32-bit entry, remove it manually from the plugin manager, then confirm your saved presets appear in the browser under User Presets.

## FAQ
​
### Why did my existing project fail to load Molekular after the update?

The 2026.2 release removed the 32-bit plugin binary, so 32-bit hosts and 32-bit project sessions cannot instantiate it. Open those projects in a 64-bit host after reinstalling, or keep an older 2025.x installer available for archiving only.

### Where are Molekular presets and morph snapshots stored on disk?

Presets live under `Documents\Native Instruments\User Content\Molekular` in the .nksr format. Morph snapshots are embedded in the preset file itself, so copying a single .nksr file carries the snapshots with it.

### Can I move a routing chain from one preset to another?

Yes. Select the chain in the routing view, use Copy Chain, then load a different preset and choose Paste Chain from the same menu. Slot assignments and modulation settings travel with the chain; the module selection is preserved as is.
​
### Does Molekular support sidechain input in all host formats?

Sidechain routing works in VST3 and AAX hosts that expose aux inputs. VST2 hosts vary, and some will not show the sidechain bus, in which case you can still drive modulation from the internal envelope followers.
​
## Notes

Molekular is a product of Native Instruments GmbH. This page documents release notes and update guidance for the Windows edition. Product names and trademarks are the property of their respective owners.

<!-- m:7800d332ee -->

