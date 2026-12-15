<h1 align="center">Tracktion Biotek 3 - Hybrid Synthesizer Workstation on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-44cc11?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Tracktion Biotek 3 - hybrid synthesizer, sample playback, FM synthesis, subtractive synthesis, VST3 plugin</i></p>

<p align="center"><img src="./assets/cover.png" alt="Tracktion Biotek 3 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Grab the Installer</h2>
​
<p align="center">
  <a href="https://tc3lik.github.io/tracktion-biotek-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added wavetable import in the Oscillator page, accepting 24-bit WAV files up to 512 frames per cycle.
* Fixed a crash when switching FM operator routing while the arpeggiator was running in Latch mode.
* Improved sample browser indexing speed by roughly 40 percent on libraries over 20 GB.
* Removed the legacy 32-bit VST2 build from the Windows installer, leaving VST3 and standalone only.
* Updated the bundled filter models to use the new zero-delay feedback path, reducing aliasing above 12 kHz.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 3.2.4 | 2026-02-11 | Wavetable import, FM routing crash fix, faster browser indexing |
| 3.2.1 | 2025-12-18 | New filter models, preset tag search, reduced CPU on idle voices |
| 3.2.0 | 2025-11-04 | Sample layering rework, mod matrix expanded to 16 slots |
| 3.1.6 | 2025-09-22 | Fixed envelope retrigger, VST3 preset recall, installer cleanup |
| 3.1.0 | 2025-07-30 | Granular sample engine, redesigned Oscillator page |

## Core features
​
* Combines sample playback, subtractive filters, and FM operator stacks in a single voice architecture.
* Loads WAV, AIFF, and FLAC samples with per-slice pitch, level, and loop point control.
* Provides a 16-slot modulation matrix with LFOs, envelopes, and MIDI source routing.
* Includes a four-operator FM engine that can be blended with or routed into the sample layer.
* Ships a dual filter section with ladder, state-variable, and comb models per voice.
* Runs as a standalone application or as a VST3 plugin inside any compatible Windows host.
* Stores presets as single files with embedded sample references and mod matrix state.
* Supports MIDI learn on most parameters plus MPE input for per-note modulation.

## Migration from previous versions

Version 3 uses a new preset format that bundles sample references alongside modulation data, so presets saved in Biotek 2 will load with their sample paths resolved but their mod matrix slots remapped into the first 8 of the 16 available positions. The old VST2 plugin is no longer installed, and the settings folder moved from `Documents\Biotek 2` to `Documents\Tracktion\Biotek 3`.

Before upgrading on Windows, open Biotek 2 and use File > Export Preset Library to write a `.btkpack` backup, then copy any custom sample folders out of the old documents location. Install the 3.x package, launch it once in standalone mode, and choose Import Preset Library from the setup prompt to bring the exported pack across.

## FAQ

### Can presets made in Biotek 2 be opened in version 3?
​
Yes. Version 3 reads the older preset files and converts them on load, though modulation slots above 8 are dropped and must be reassigned manually.

### Which plugin formats does the Windows build register?

Only VST3 and the standalone executable are installed. The 32-bit VST2 target was retired in 3.2.4 and is not coming back.

### Where do custom wavetables belong on disk?

Place them in `Documents\Tracktion\Biotek 3\Wavetables`, or use the Add Folder button in the Oscillator page so the browser keeps them indexed.

### Does the FM engine change the sound of existing patches?

Existing presets keep their original operator routing. The updated filter models only apply when a filter is switched to a new model type.

## Notes

Tracktion and Biotek are trademarks of Tracktion Corporation. Windows is a trademark of Microsoft Corporation. All product names are used for identification only, and this page documents release history independently of the vendor.

<!-- m:e2c5cb918a -->

