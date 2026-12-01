[中文](README.md) | [英文](README_EN.md)

# Vocal / Accompaniment Separation (Vocal Extractor)

A demo project that splits a song clip into two independent tracks: **vocals** and **accompaniment**. This repository showcases the separation quality and inference performance, with sample audio for side-by-side listening.

| Item | Details |
| --- | --- |
| Input | Any pop-song clip (MP3) |
| Output | Two tracks with the same base name: `_(Vocals).mp3` and `_(Instrumental).mp3` |
| Model format | ONNX — runs on `onnxruntime` / `onnxruntime-gpu`, **no PyTorch required** at runtime |
| Open-source scope | Model and deployment code are not released; this repo provides samples and measured results |

---

## Contents

- [1. Why This Exists](#1-why-this-exists)
- [2. Scope](#2-scope)
- [3. Inference Benchmarks](#3-inference-benchmarks)
- [4. Results (Listening Comparison)](#4-results-listening-comparison)
- [5. Repository Layout](#5-repository-layout)
- [6. Notes](#6-notes)

---

## 1. Why This Exists

Scrolling short-form video, you often hear a backing track you like but can't name. The most direct fix is to hand an agent the video URL plus start and end timestamps, and let it run the whole chain:

```
video URL + start/end timestamps
      │
      ├─ fetch the video
      ├─ locate and trim the target segment
      ├─ extract the audio
      ├─ separate vocals / accompaniment   ← the step this project covers
      └─ send the backing track to a third-party song-ID service
```

That last step is sensitive to its input: a mix with vocals still in it drags the recognition rate down noticeably. Strip the vocals first, keep only the accompaniment, and both hit rate and accuracy improve considerably. That is the reason this project exists — **to hand the downstream song-ID step a clean backing track**.

The separation capability also stands on its own: karaoke backing tracks, isolated vocal takes, and a second pass on an existing mix can all be built directly from these two tracks.

## 2. Scope

To avoid misunderstandings, here is what you can and cannot get:

- **What you get**: the two separated tracks, inference timings across different hardware, and how to deploy the ONNX model.
- **What you don't get (yet)**: the trained model weights themselves, and the deployment/inference code. Model and deployment code are **not open-sourced** at this time.
- **Deployment**: the model has already been converted to ONNX. Load and run it with `onnxruntime` or `onnxruntime-gpu` — no PyTorch or its ecosystem dependencies needed — so it drops cleanly onto lightweight environments, CPU-only machines, or GPU servers.

## 3. Inference Benchmarks

Same **49-second** input clip, same ONNX model, run on CPU and GPU respectively; each configuration was run twice to show variance:

| Platform | Hardware | Inference time (two runs) | RTF | vs. i7-7700 |
| --- | --- | --- | --- | --- |
| CPU | Intel Core i7-7700 | 46.83 s | 0.96 | 1× |
| CPU | Intel Xeon Platinum 8457C | 13.40 s / 13.82 s | 0.27 – 0.28 | ≈ 3.5× |
| GPU | NVIDIA GeForce 1050Ti（4 GB） | 12.41 s | 0.25 | ≈ 3.8× |
| GPU | NVIDIA RTX 4090D (24 GB) | 5.41 s / 5.29 s | 0.11 | ≈ 8.8× |

> RTF (Real-Time Factor) = inference time ÷ audio duration. RTF < 1 means faster than real time; lower is better.
>
> How to read these numbers:
> - On a quad-core desktop CPU like the i7-7700, 49 seconds of audio takes 46.83 seconds — essentially "as long to process as to play." Fine for offline batch work, not for interactive, latency-sensitive use.
> - On a server-grade Xeon Platinum 8457C the same job finishes in about 13.4 seconds, roughly 3.5× faster — already in "a few seconds per song" territory.
> - On an RTX 4090D it drops to about 5.3 seconds, roughly 8.8× the i7-7700 and 2.5× the Xeon, enough to support near-real-time interactive scenarios.

## 4. Results (Listening Comparison)

### ▶ Online Demo

The sample audio is for demonstration and listening comparison only. Copyright belongs to the respective rights holders; do not use it commercially.

**[Open the online demo →](https://wqzh.github.io/vocal_extractor/)**

One page holds 7 songs and 21 tracks, each with a play button, progress bar, and time display. Two tracks of the same song can play simultaneously, so you can A/B the vocals against the accompaniment directly. Works on mobile too.

> That page is the [`player.html`](player.html) in this repo, served by GitHub Pages. After cloning, you can also double-click `player.html` to use it offline — identical functionality.

### Track-by-Track Listening

Click a link in the table and the browser opens the audio in its built-in player (no download). Right-click → "Save as" to keep the file.
<!-- 
| # | Song | Length | Original | Vocals | Accompaniment |
| --- | --- | --- | --- | --- | --- |
| 1 | Beyond《真的爱你》 | 49.6 s | [▶ Original](https://github.com/wqzh/vocal_extractor/raw/main/examples/in/Beyond%E3%80%8A%E7%9C%9F%E7%9A%84%E7%88%B1%E4%BD%A0%E3%80%8Bcut.mp3) | [▶ Vocals](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/Beyond%E3%80%8A%E7%9C%9F%E7%9A%84%E7%88%B1%E4%BD%A0%E3%80%8Bcut_%28Vocals%29.mp3) | [▶ Accompaniment](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/Beyond%E3%80%8A%E7%9C%9F%E7%9A%84%E7%88%B1%E4%BD%A0%E3%80%8Bcut_%28Instrumental%29.mp3) |
| 2 | 刘若英《后来》 | 23.9 s | [▶ Original](https://github.com/wqzh/vocal_extractor/raw/main/examples/in/%E5%88%98%E8%8B%A5%E8%8B%B1%E3%80%8A%E5%90%8E%E6%9D%A5%E3%80%8B-cut.mp3) | [▶ Vocals](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/%E5%88%98%E8%8B%A5%E8%8B%B1%E3%80%8A%E5%90%8E%E6%9D%A5%E3%80%8B-cut_%28Vocals%29.mp3) | [▶ Accompaniment](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/%E5%88%98%E8%8B%A5%E8%8B%B1%E3%80%8A%E5%90%8E%E6%9D%A5%E3%80%8B-cut_%28Instrumental%29.mp3) |
| 3 | 周杰伦《告白气球》 | 17.3 s | [▶ Original](https://github.com/wqzh/vocal_extractor/raw/main/examples/in/%E5%91%A8%E6%9D%B0%E4%BC%A6%E3%80%8A%E5%91%8A%E7%99%BD%E6%B0%94%E7%90%83%E3%80%8B-cut.mp3) | [▶ Vocals](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/%E5%91%A8%E6%9D%B0%E4%BC%A6%E3%80%8A%E5%91%8A%E7%99%BD%E6%B0%94%E7%90%83%E3%80%8B-cut_%28Vocals%29.mp3) | [▶ Accompaniment](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/%E5%91%A8%E6%9D%B0%E4%BC%A6%E3%80%8A%E5%91%8A%E7%99%BD%E6%B0%94%E7%90%83%E3%80%8B-cut_%28Instrumental%29.mp3) |
| 4 | 朴树《平凡之路》 | 18.8 s | [▶ Original](https://github.com/wqzh/vocal_extractor/raw/main/examples/in/%E6%9C%B4%E6%A0%91%E3%80%8A%E5%B9%B3%E5%87%A1%E4%B9%8B%E8%B7%AF%E3%80%8B-cut.mp3) | [▶ Vocals](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/%E6%9C%B4%E6%A0%91%E3%80%8A%E5%B9%B3%E5%87%A1%E4%B9%8B%E8%B7%AF%E3%80%8B-cut_%28Vocals%29.mp3) | [▶ Accompaniment](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/%E6%9C%B4%E6%A0%91%E3%80%8A%E5%B9%B3%E5%87%A1%E4%B9%8B%E8%B7%AF%E3%80%8B-cut_%28Instrumental%29.mp3) |
| 5 | 梁静茹《暖暖》 | 20.2 s | [▶ Original](https://github.com/wqzh/vocal_extractor/raw/main/examples/in/%E6%A2%81%E9%9D%99%E8%8C%B9%E3%80%8A%E6%9A%96%E6%9A%96%E3%80%8B-cut.mp3) | [▶ Vocals](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/%E6%A2%81%E9%9D%99%E8%8C%B9%E3%80%8A%E6%9A%96%E6%9A%96%E3%80%8B-cut_%28Vocals%29.mp3) | [▶ Accompaniment](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/%E6%A2%81%E9%9D%99%E8%8C%B9%E3%80%8A%E6%9A%96%E6%9A%96%E3%80%8B-cut_%28Instrumental%29.mp3) |
| 6 | 胡歌《逍遥叹》 | 21.6 s | [▶ Original](https://github.com/wqzh/vocal_extractor/raw/main/examples/in/%E8%83%A1%E6%AD%8C%E3%80%8A%E9%80%8D%E9%81%A5%E5%8F%B9%E3%80%8B-cut.mp3) | [▶ Vocals](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/%E8%83%A1%E6%AD%8C%E3%80%8A%E9%80%8D%E9%81%A5%E5%8F%B9%E3%80%8B-cut_%28Vocals%29.mp3) | [▶ Accompaniment](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/%E8%83%A1%E6%AD%8C%E3%80%8A%E9%80%8D%E9%81%A5%E5%8F%B9%E3%80%8B-cut_%28Instrumental%29.mp3) |
| 7 | 郑秀文《终身美丽》 | 17.0 s | [▶ Original](https://github.com/wqzh/vocal_extractor/raw/main/examples/in/%E9%83%91%E7%A7%80%E6%96%87%E3%80%8A%E7%BB%88%E8%BA%AB%E7%BE%8E%E4%B8%BD%E3%80%8B-cut.mp3) | [▶ Vocals](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/%E9%83%91%E7%A7%80%E6%96%87%E3%80%8A%E7%BB%88%E8%BA%AB%E7%BE%8E%E4%B8%BD%E3%80%8B-cut_%28Vocals%29.mp3) | [▶ Accompaniment](https://github.com/wqzh/vocal_extractor/raw/main/examples/out/%E9%83%91%E7%A7%80%E6%96%87%E3%80%8A%E7%BB%88%E8%BA%AB%E7%BE%8E%E4%B8%BD%E3%80%8B-cut_%28Instrumental%29.mp3) | -->

`examples/in` holds the original clips; `examples/out` holds the separated results. Listening order recommended: **original → vocals → accompaniment**.

- **Vocals track**: the singing only; the accompaniment is largely suppressed.
- **Accompaniment track**: vocals removed, instruments and harmonic bed intact — usable directly for song ID or karaoke.

<details>
<summary>Why is there no embedded player in the README?</summary>

GitHub filters HTML in READMEs: audio and video tags (`audio`, `video`) are stripped entirely, and attachment links of the form `repo/assets/<id>/<uuid>` render as plain text links rather than players. You can confirm this by inspecting the rendered page — player tags come out as empty paragraphs.

So the listening experience lives on a standalone [online demo](https://wqzh.github.io/vocal_extractor/), and the README keeps only clickable audio links. If you preview this repo in an editor that supports HTML (VS Code, Typora, etc.), the local `player.html` works just as well.

</details>

### Sample Specs

- Lengths span 17–50 seconds, from short choruses to a full verse-plus-chorus passage, so you can judge separation stability across different lengths and arrangement densities.
- Source bitrates vary between 128 and 192 kbps; all separated output is uniformly 192 kbps MP3, and output length matches the input (±0.03 s, from MP3 frame alignment).
- The vocals and accompaniment tracks are both full-length, so they can be overlaid and aligned directly — handy for re-mixing, karaoke, or A/B comparison.

Headphones recommended: on speakers, low-frequency bleed masks the differences, whereas on headphones it is much easier to hear leftover accompaniment in the vocals track and residual sibilance in the accompaniment track.

## 5. Repository Layout

```
vocal_extractor/
├── README.md              Chinese documentation
├── README_EN.md           This file (English)
├── player.html            Listening page (players with play buttons, hosted on Pages)
├── index.html             Pages entry point, redirects to player.html
├── examples/
│   ├── in/                Original song clips (7)
│   └── out/               Separation results, two tracks per song
├── data-local/            Local records and working data (excluded via .gitignore)
└── .gitignore
```

## 6. Notes

- Sample audio is for demonstration and listening comparison only; copyright belongs to the respective rights holders. Do not use it commercially.
- This repository showcases separation quality and measured performance. It does not include model weights or deployment code; to integrate, follow the ONNX deployment approach in section 2.
- `player.html` builds its playlist with vanilla DOM — no framework, no network resources — and works offline by double-clicking. Audio paths resolve relative to the repository, so keep `player.html` alongside `examples/`.
- Performance figures are project measurements. Results vary with machine, ONNX Runtime version, and thread configuration; re-measure under the same conditions before quoting them.