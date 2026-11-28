# Third-party notices

Flash Cutout is built on open-source libraries and, when you ask for it, downloads
third-party AI components from their official sources. Those components keep their
own licenses.

## Downloaded on request (not bundled in the exe)

| Component | Source | License |
|---|---|---|
| ONNX Runtime (DirectML build) | Microsoft, NuGet `Microsoft.ML.OnnxRuntime.DirectML` | MIT |
| DirectML | Microsoft, NuGet `Microsoft.AI.DirectML` | Microsoft DirectML License |
| ToonOut (BiRefNet fine-tune), ONNX | huggingface.co/sprited/birefnet-toonout-onnx | MIT |
| IS-Net Anime (anime-seg) | huggingface.co/skytnt/anime-seg | Apache 2.0 |
| BiRefNet Lite, ONNX | huggingface.co/onnx-community/BiRefNet_lite-ONNX (BiRefNet by Peng Zheng et al.) | MIT |
| RMBG 1.4 | huggingface.co/briaai/RMBG-1.4 (BRIA AI) | BRIA RMBG-1.4 license: non-commercial use only; commercial use needs a license from BRIA |

## Compiled into the exe

Rust crates including `eframe`/`egui`, `image`, `png`, `ort`, `rayon`, `rfd`, `ureq`,
`zip`, `serde`, `serde_json`, `self-replace` and their dependencies, used under the
MIT and/or Apache-2.0 licenses (a few dependencies use BSD, ISC, Zlib or Unicode
licenses). Run `cargo tree` in the source repo for the full list.
