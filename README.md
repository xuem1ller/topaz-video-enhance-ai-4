<h1 align="center">Topaz Video Enhance AI 4 - AI Video Upscaling and Restoration for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0891b2?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Topaz Video Enhance AI 4 - video upscaling, deinterlacing, denoise and sharpening, 4K and 8K export</i></p>

<p align="center"><img src="./assets/cover.png" alt="Topaz Video Enhance AI 4 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download Button</h2>
​
<p align="center">
  <a href="https://xuem1ller.github.io/topaz-video-enhance-ai-4/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added a source-aware resize pass that detects interlaced and progressive input before choosing the upscale model, exposed under Process > Resize Mode.
* Fixed an issue where 8K ProRes 422 HQ exports on Intel Arc GPUs dropped frames after the first minute of a clip.
* Improved batch queue throughput by roughly 18 percent on multi-clip projects by caching model weights between jobs instead of reloading them per clip.
* Removed the legacy 32-bit preview renderer, so the Preview pane now always uses the GPU path and no longer offers the CPU fallback toggle.
* Updated the bundled FFmpeg build to 7.1 and added native ProRes 4444 XQ decode for archival sources.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 4.8.2 | 2026-02-11 | Source-aware resize pass, ProRes 4444 XQ decode, batch queue speedup |
| 4.8.1 | 2026-01-20 | Arc GPU 8K export fix, preview scrubbing stability, FFmpeg 7.1 |
| 4.8.0 | 2025-12-09 | New denoise model set, per-clip model overrides, queue pause |
| 4.7.3 | 2025-11-04 | Sharpen pass memory fix, TIFF sequence import, UI scaling fix |
| 4.7.2 | 2025-10-15 | Deinterlace cadence detection, EXR export, crash on long clips fixed |

## Core features

* Source-aware resizing to 4K and 8K with automatic detection of interlaced, progressive, and mixed cadence footage.
* Deinterlacing pass with cadence detection for archival tape captures and broadcast masters.
* Denoise and sharpen passes that run in sequence on the same clip without intermediate exports.
* Batch queue with per-clip model overrides, pause and resume, and model weight caching between jobs.
* Export to H.264, H.265, ProRes 422 HQ, ProRes 4444 XQ, and image sequences in TIFF and EXR.
* Preview pane with GPU-accelerated scrubbing and side-by-side comparison against the source frame.
* Project files that store per-clip settings, so a queue can be reopened and re-run after a model update.

## Migration from previous versions

Version 4 stores project settings in a new `.tvai4` project format, and the old `.tvai` projects from version 3 open read-only until they are saved under the new format. The CPU preview fallback toggle is gone, and the Sharpen pass moved from the Filters menu to the Process panel, so shortcuts bound to the old menu location no longer fire.

To upgrade, keep your version 3 install until the first batch finishes, then run the version 4 installer over it. Before uninstalling version 3, export any preset library from Preferences > Presets > Export, then import that file in version 4 under Preferences > Presets > Import. Project files are not converted in place; open each `.tvai` file and save it as `.tvai4`.

## FAQ

### Can version 4 reopen projects saved in version 3?

Yes, but read-only. Version 4 opens `.tvai` files with their clips and settings intact, and you save them as `.tvai4` before editing. The original file is left untouched on disk.

### Where did the CPU preview fallback go?

It was removed in 4.8.2 along with the 32-bit preview renderer. The Preview pane now always renders on the GPU, so machines without a supported GPU can still queue exports but will not show live preview frames.
​
### Does the batch queue keep model weights loaded between clips?

Yes, since 4.8.2. Weights are cached for the duration of a queue run and released when the queue finishes or is cleared, which is where the batch throughput gain comes from.

### Which image sequence formats can I export?

TIFF and EXR sequences, added in 4.7.3 and 4.7.2 respectively. Sequences write to a numbered folder you choose in the export dialog, and the frame numbering matches the source clip's timecode start.

## Notes

Topaz Video Enhance AI is a product of Topaz Labs. Windows is a trademark of Microsoft Corporation. Model names and export format names referenced here are the property of their respective owners. Feature availability can differ between minor releases.

<!-- m:9672224cf3 -->

