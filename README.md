<h1 align="center">Native Instruments Maschine Mk3 - Groove Production Controller for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-7c3aed?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Native Instruments Maschine Mk3 - groove production controller, sampling workstation, pad controller, beat making hardware, Windows audio interface</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Native Instruments Maschine Mk3 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Install on Windows 10/11</h2>

<p align="center">
  <a href="https://dungtorres.github.io/native-instruments-maschine-mk3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added dual display waveform zoom and per-pad level metering in the Sampling view.
* Fixed pad sensitivity drift after resume from sleep on Windows 11 24H2.
* Improved 96 kHz audio interface latency by reducing buffer renegotiation on USB reconnect.
* Removed the legacy Maschine 2.x project importer from the File menu.
* Updated the bundled driver package to version 5.2.1 with signed WHQL installers.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 3.4.0 | 2026-02-10 | Display waveform zoom, 96 kHz latency fix, driver 5.2.1 |
| 3.3.2 | 2025-11-18 | Pad calibration fix, scene sync, browser tag search |
| 3.3.1 | 2025-09-30 | MIDI clock jitter fix, 4D encoder acceleration |
| 3.3.0 | 2025-07-22 | Arranger clip reorder, group bus routing, sample slicing |
| 3.2.4 | 2025-05-06 | Audio dropout fix, project autosave, export dialog rework |

## Core features

* 16 velocity-sensitive pads with per-pad color feedback and aftertouch response.
* Dual color displays with the 4D encoder for browsing, slicing, and parameter edits.
* Integrated 96 kHz / 24-bit audio interface with two line inputs and stereo outputs.
* Step sequencer, note repeat, and fixed velocity modes for pattern entry.
* Sample browser with tagging, preview playback, and drag-to-pad assignment.
* Arranger view for chaining scenes and exporting audio stems.
* MIDI in/out over USB and 5-pin DIN for external gear sync.
* Project files stored in the MASCHINE 3 format with autosave recovery.

## Migration from previous versions

Projects saved in MASCHINE 2.x no longer open directly. Existing users must convert them once through the last 2.x build, which writes a MASCHINE 3 project file. Custom pad layouts and controller mappings move into the new `Controller Profiles` folder under `Documents\Native Instruments\Maschine 3`, and the legacy Maschine 2.x controller editor is no longer installed.

Back up the `Documents\Native Instruments\Maschine 2` folder and your project directories before upgrading. Install 3.4.0 over the existing 2.x installation, launch the conversion utility from the Start menu, then re-import pad layouts through Preferences > Controller Profiles. Keep the 2.x backup until every project has been converted and verified.
​
## FAQ

### Can I use Maschine Mk3 as an audio interface without opening the software?

Yes. The Mk3 enumerates as a Windows audio device once the driver is installed, so other applications can select its inputs and outputs while the Maschine software is closed. Sample rate and buffer size are set in the driver control panel.

### Does the 4D encoder control third-party plugins?

Yes. The encoder can be mapped to plugin parameters through the Controller Editor, and mappings are saved per project or as reusable profiles. Mouse-free browsing works in the Maschine browser and in hosted VST3 plugins.

### What happens to my 2.x expansions after upgrading?

Expansions remain installed in the shared Native Instruments content folder and appear in the Maschine 3 browser after a rescan. No re-download is needed unless the expansion predates the current content format.

### Can I run two Maschine controllers at once?

Only one Maschine Mk3 can be the primary controller in a session. A second unit can be connected for MIDI input, but pad and display feedback stays with the primary device.

## Notes

Maschine, Maschine Mk3, and Native Instruments are trademarks of Native Instruments GmbH. Windows is a trademark of Microsoft Corporation. This page documents software releases for the Maschine Mk3 controller and is not affiliated with or endorsed by Native Instruments.

<!-- m:d95a92ff40 -->
