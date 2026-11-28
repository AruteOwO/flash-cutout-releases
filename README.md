<p align="center">
  <img src="docs/icon.png" width="96" alt="">
</p>

<h1 align="center">Flash Cutout</h1>

<p align="center">
  Turns tattoo flash sheets into transparent PNGs. Free for Windows.<br>
  <a href="https://github.com/AruteOwO/flash-cutout-releases/releases/latest/download/Flash-Cutout.exe"><b>Download the latest version</b></a>
  · <a href="https://github.com/AruteOwO/flash-cutout-releases/releases">All releases</a>
  · <a href="https://aruteowo.github.io/flash-cutout-releases/">Website</a>
</p>

![Flash Cutout: a flash sheet before and after, split down the middle](docs/screenshot.png)

The background goes fully see-through, whether it's white, colored, a gradient or a pattern,
while soft shading stays as see-through color, so designs look right on any skin tone.

## Features
- **Any background**: auto-detect, solid color, gradient or vignette, pattern or texture.
- **AI cutout** for photos, scans and busy sheets. Runs on your GPU (DirectML) when it can,
  on the CPU when it can't. Four models to pick from; they download the first time you use them.
- **Cleanup**: removes specks, smudges and glows, fills pinholes, smooths jagged edges.
- **Erase box / Bring back**: drag a box to wipe titles and numbers, or to rescue art.
- **Looks**: stencil mode, black and white, line darkening and recoloring, sticker outline.
- **Export**: trim, split a sheet into one file per design, 2×/4× upscale, PNG at 300 DPI or WebP,
  one sheet or the whole queue at once.
- Preview on a checkerboard, light skin, deep skin or dark, with a before/after split.
- Updates itself: when a new version is out, a banner offers to install it.

## Install
1. Download **Flash-Cutout.exe** from the [latest release](https://github.com/AruteOwO/flash-cutout-releases/releases/latest).
2. Put it in its own folder (for example `Documents\Flash Cutout`). The AI engine and models are
   saved next to it.
3. Run it. Windows SmartScreen may warn about an unrecognized app the first time: click
   **More info → Run anyway**.

Needs Windows 10 or 11 (64-bit). The AI cutout uses any DirectX 12 GPU (NVIDIA, AMD or Intel)
and falls back to the CPU.

## AI models
| Model | Good for | Download | License |
|---|---|---|---|
| ToonOut (BiRefNet) | illustrations and flash, fine linework | 492 MB | MIT |
| IS-Net Anime | fast, anime-style art | 176 MB | Apache 2.0 |
| BiRefNet Lite | photos of tattoos, general use | 224 MB | MIT |
| RMBG 1.4 (BRIA) | photos and scans | 176 MB | non-commercial use only |

## Privacy
Flash Cutout works offline. It only goes online to check this page for a newer version once per
launch (you can turn that off in **About**), and to download the AI engine or a model when you
click to install one. No images, usage data or personal information ever leave your computer.

## Problems or ideas?
Open an [issue](https://github.com/AruteOwO/flash-cutout-releases/issues). If the app hit an
error, attach `flash-cutout.log` (**About → Open log folder**).

## License
Flash Cutout is free to download and use, including for commercial tattoo work.
The source code is private; © 2026 AruteOwO, all rights reserved. See [LICENSE](LICENSE) and
[third-party notices](THIRD_PARTY_NOTICES.md).
