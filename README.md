# 🎬 Video Deduplicator

> Find and remove duplicate videos from your macOS Photos library — and reclaim your iCloud storage.

**[Leia em Português 🇧🇷](README.pt-BR.md)**

![Platform](https://img.shields.io/badge/platform-macOS%2012%2B-blue)
![Architecture](https://img.shields.io/badge/arch-Apple%20Silicon%20only-orange)
![Version](https://img.shields.io/badge/version-1.0-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

Video Deduplicator scans your Photos library, finds **exact duplicates** (content hash + Photos fingerprint) and **similar videos** (perceptual frame analysis — different resolutions, re-encodes, trimmed copies), and helps you review and remove them. Since your library syncs with iCloud Photos, deleting on the Mac frees space on every device.

## ✨ Features

- **Two detection engines** — exact duplicates via content hashing and Apple's own fingerprint; similar videos via perceptual hashing of sampled frames
- **Smart pre-selection** — the highest-quality copy of each group is kept automatically; you review everything before anything happens
- **Native window** — modern UI with automatic light/dark mode, thumbnails, in-app playback, live stats
- **Signature cache** — the second scan is dramatically faster
- **Safe by design** — the app never deletes anything itself; it only builds a review album in Photos

## 🔒 Read-only guarantee

**The app never modifies your library, your files, your metadata, or your dates. Chronological order is always preserved.**

| What | How it's protected |
|---|---|
| Photos database | Opened read-only via [osxphotos](https://github.com/RhetTbull/osxphotos) — no writes, ever |
| Video files | Opened in binary read mode only; used exclusively as ffmpeg *input* |
| Capture dates / chronology | Stored in the Photos database, which the app never writes to |
| App output | Thumbnails and signatures go to `~/.video_dupes_cache`, logs to `~/Library/Application Support/VideoDeduplicator` — always outside the library |
| Photos integration | Only creates an album and adds items to it — album membership changes no metadata |
| Deletion | Never programmatic. You delete manually inside Photos, by design |

## 📦 Installation

1. Download the latest release and unzip it
2. Drag **Video Deduplicator.app** to **Applications**
3. First launch: **right-click → Open → Open** (the app is not notarized — Gatekeeper asks only once)
4. On first run the app installs its components automatically (~2 min, internet required), then opens

**Requirements:** macOS 12+, Apple Silicon (M1 or later), Apple Command Line Tools (the app offers to install them if missing).

## 🚀 Usage

1. Click **Varrer biblioteca** (Scan library)
2. Review the duplicate groups — the best copy of each group is pre-kept, the rest pre-marked; click any video to toggle
3. Click **Enviar p/ álbum no Fotos** — marked videos go to the **"🗑 Duplicatas para apagar"** album
4. In Photos: open the album → **⌘A** → **⌘⌫** → empty **Recently Deleted** to reclaim iCloud space immediately

> Apple does not allow any third-party app to delete Photos items directly. The final step is always yours — that's your safety net.

## 💡 Tips

- **"Optimize Mac Storage" enabled?** Videos stored only in iCloud are matched by fingerprint/metadata; similarity analysis needs the local original. For a full scan, temporarily enable Photos → Settings → *Download Originals to this Mac*.
- Run Photos' built-in duplicate detector first (Photos → Utilities → Duplicates) — this app catches what it misses.

## 🛠 How it works

1. **Metadata pass** — enumerates all videos via osxphotos
2. **Exact matching** — groups by Photos fingerprint and by MD5 of file head + tail + size
3. **Similarity matching** — extracts 5 frames per video (ffmpeg), computes perceptual hashes (pHash), clusters videos with mean Hamming distance ≤ 12 and duration ratio ≥ 85%
4. **Review UI** — local Flask server rendered in a native WKWebView window

## Consider donate
[Paypal Donate](https://www.paypal.com/paypalme/gustavosaez) or [Stripe Donate](https://donate.stripe.com/bIYg0B4JL5xI0Vy4gl)

## 📄 License

MIT — © 2026 Gustavo Saez
