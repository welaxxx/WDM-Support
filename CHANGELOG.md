# WDM Changelog

> Official release history for **WDM — Welaxxx Download Manager**.  
> Full web release notes: https://welaxxx.com/wdm-release-notes.html

---

## 3.2.1 — Offline Artworks, Browser Install Hub & Player Settings Upgrade *(2026-12-28)*

- **100% Offline Built-In 304 File-Type Artworks:** Bundled all 304 Retina WebP file-type artworks directly inside signed `WDM.app` (`~6.4 MB`) for instant artwork rendering on fresh Intel and Apple Silicon installs with zero server dependency.
- **New Browser Extensions Install Hub (`Settings → Browser`):** Interactive hub displaying official icons and live install detection (`✓ Included` vs `Not included`) for **Chrome, Edge & Brave (most Chromium browsers)** with 1-click Chrome Web Store install, native **Safari** integration, **Firefox**, and **Opera**.
- **Refined Media Player Settings Menu:** Sleek right-aligned rounded accent checkboxes (`Auto Picture-in-Picture`, `Always on top`, speed, sleep timer, shuffle, repeat, audio & subtitles) that stay open while toggling multiple options.
- **Unified Browser Extensions v3.2.1:** Synchronized Safari, Chrome Web Store (live), Firefox AMO (in review), Opera Add-ons (in review), and standalone ZIPs to v3.2.1.

## 3.2.0 — 100 GB – 1 TB+ Hardening, Google Takeout Recovery & Auto PiP *(2026-12-28)*

- **Massive File & Hugging Face AI Hardening (100 GB – 1 TB+):** Single-flight presigned CDN URL refresh (`401/403/404/410`) across 16–32 workers, decoupled 12-second background checkpointing with zero UI stalls, 64-bit segment coalescing, same-volume external drive staging, sparse-file & block-aware disk space checks, high-endurance retries, and first-class support for `.gguf`, `.safetensors`, `.onnx`, `.pt`, `.ckpt`, `.parquet`, `.jsonl`, `.zst`.
- **Bulletproof Google Takeout & Auth Restart Resume:** Preserves Google's 5-attempt quota safely across app restarts, network drops, and macOS sleep/wake cycles.
- **Auto Picture-in-Picture & Floating Music Mini Player:** Automatically detaches Media Library playback into an always-on-top Video PiP or Frosted Glass Music Mini Player when navigating inside WDM or switching to other apps (enabled by default).
- **Progressive Video Button Size Icons:** Distinct progressive scale icons for the 5 overlay button size presets.

## 3.1.0 — Debrid, Pro Torrents, Live Stream DVR, Snail Mode & Crystal Glass Extensions *(2026-12-28)*

- **Debrid & Link Containers:** Native integration for Real-Debrid, AllDebrid, TorBox, and Premiumize; local Click'N'Load 2 (`CNL2`) listener; and container import for `.dlc`, `.rsdf`, `.ccf`, `.metalink`, and `.meta4`.
- **Pro BitTorrent Upgrades:** Pre-download Selective File Picker, Sequential Streaming Mode, configurable seed ratio/time caps, and instant `.torrent` artwork & metadata accuracy.
- **Live Stream DVR & YouTube SponsorBlock:** Live stream recording for YouTube, Twitch & Facebook Live with *Record from Start*, plus optional SponsorBlock segment skipping.
- **Snail Mode, Native FTP/FTPS, Per-Site Proxy & User Scripts:** Automatic call-aware bandwidth throttling (`Snail Mode`), native resumable `ftp://`/`ftps://`, per-domain SOCKS5/HTTP proxy rules, and event-driven automation hooks.
- **Crystal Optical Glass Browser Extensions:** Live desktop theme & accent-color sync, Extra Small overlay button size with instant focus-sync, and expanded web media/Shadow DOM capture.

## 3.0.1 — Compatibility, Media & Bridge Refinements *(2026-12-26)*

- Hardened Native Messaging bridge pairing and extension ID validation across Safari, Chromium, Firefox, and Opera.
- Improved confirmation dialog metadata accuracy and torrent folder artwork resolution.

## 3.0 — Next-Generation Universal macOS Architecture

- Introduced **WDM Studio** (Media Converter, Video Editor, On-Device AI Voice Cleaner, Video Upscaler, Auto-Subtitles), **WDM Browser** with built-in **WDM Shield** ad blocker & media capture, **WDM Connect & Web Remote**, **Cloud & NAS Drives** sync, **Media Library & Equalizer Player**, Floating **Drop Zone**, Liquid Glass UI themes, and high-speed Rust multi-stream download engine.

## 1.0 — Initial Public Release

- Apple Silicon and Intel Mac builds, browser companion extensions, resumable multi-stream downloads, video/audio capture, torrents & magnet links, speed controls, categories, notifications, 7-day trial, and lifetime licences.
