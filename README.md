<h1 align="center">Fxpansion Strobe 2 - Virtual Analog Synth Plugin on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2b8a3e?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><i>Fxpansion Strobe 2 - analog synth plugin, dual oscillator, step sequencer, VST instrument</i></p>

<p align="center"><img src="./assets/cover.png" alt="Fxpansion Strobe 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Open the Setup Guide</h2>

<p align="center">
  <a href="https://joaquwe.github.io/fxpansion-strobe-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a sequencer lane mute page in the Edit menu so individual step patterns can be toggled without rewriting the pattern.
* Fixed a crash when recalling presets saved with more than four envelopes after a DAW project reload.
* Improved voice allocation so held chords no longer drop notes when the multimode filter is set to bandpass with high resonance.
* Removed the bundled 32-bit VST2 build; the installer now deploys 64-bit VST3, VST2 and AAX only.
* Updated the preset browser to index `.fxp` and `.fxb` files on first launch instead of on every scan.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2.9.4 | 2026-02-11 | Sequencer lane mutes, filter resonance fix, 64-bit only installer |
| 2.9.0 | 2025-11-19 | Multi-envelope preset recall fix, faster preset browser scan |
| 2.8.2 | 2025-08-04 | Step pattern copy and paste, VST3 wrapper update |
| 2.8.0 | 2025-05-22 | Dual oscillator detune curves, AAX DSP support |
| 2.7.6 | 2025-02-03 | Oscillator sync fix, high DPI editor scaling |

## Core features

* Dual oscillator section with sync, ring modulation and per-oscillator tuning offsets.
* Multimode filter with lowpass, bandpass, highpass and notch responses plus resonance drive.
* Integrated step sequencer with per-step pitch, gate, velocity and modulation values.
* Four envelopes and three LFOs assignable to any modulation destination.
* Preset browser with tag filtering, search and direct saving of `.fxp` and `.fxb` files.
* 64-bit VST3, VST2 and AAX plugin builds for Windows 10 and 11 DAWs.
* MIDI learn on every parameter, with mapping stored per preset and exportable with the patch.
* Undo and redo history for synth edits inside the plugin editor window.

## Migration from previous versions

Version 2.9 drops the 32-bit plugin build and moves user preset and mapping storage from the old `%ProgramData%\FXpansion` folder to `%APPDATA%\FXpansion\Strobe 2`. Presets saved in the older folder are not listed by the browser until they are moved, and MIDI learn maps from 2.8 carry over only if the mapping file is copied across by hand.

Before upgrading, back up the old `%ProgramData%\FXpansion` folder and export any MIDI learn maps from the plugin's editor. Install version 2.9.4, run it once so it creates `%APPDATA%\FXpansion\Strobe 2`, then copy your `.fxp` and `.fxb` files into the Presets subfolder there. Open each of your DAW projects once and re-point any missing preset slots.

## FAQ

### Can step patterns be saved with a preset?

Yes. Step sequencer patterns are written into `.fxp` files along with the rest of the synth state, and the sequencer page has its own export action if you want a pattern as a standalone file.

### Do 32-bit hosts still open Strobe 2?

No. As of 2.9.4 the installer only deploys 64-bit VST3, VST2 and AAX, so hosts such as older 32-bit Windows DAWs will not scan the plugin. Keep 2.8.2 installed if a 32-bit host is still required.
​
### Where does the plugin look for user presets?

It reads from `%APPDATA%\FXpansion\Strobe 2\Presets`. Files placed there appear in the browser after a rescan, which can be triggered from the browser's refresh control without restarting the DAW.

### Can the sequencer run from a hosted clock instead of its own?

Yes. The sequencer clock source can be set to host tempo or internal, and host mode follows the tempo and transport position reported by the DAW.

## Notes

Fxpansion and Strobe are trademarks of FXpansion Audio UK Ltd. Windows is a trademark of Microsoft Corporation. Version numbers and release dates listed here describe the Windows builds only and may differ from releases for other platforms.

<!-- m:c225621235 -->

