## v3.6.2 — January 1, 2027 (macOS Universal · Windows x64 & ARM64 · Android Pro v4.0)

- **Unified Active Frosted Glass on Capture Toasts:** Upgraded both `Download link detected` and `Added to Batch Download` floating alerts to match WDM's active frosted glass surface.
- **Crisp Notification Chime for Batch & Clipboard Toasts:** Added subtle WDM alert sounds whenever `Added to Batch Download` appears and whenever `Download link detected` is shown (including on restore from Dock/Tray).
- **Audio Mini Player Scrubber & `Repeat` Polish:** Fixed horizontal seek-bar dragging so scrubbing moves only the playhead without dragging the Mini Player window, and refined active `Repeat` to tint only the inner icon in the active theme accent color.
- **Universal Cross-Platform Licensing & Windows Auto-Update:** Dedicated per-platform activation pools (macOS, Windows PC & Android Pro), native Windows auto-update feeds (`wdm-update-windows.json`), and synchronized v3.6.2 browser extensions.
- **SHA-256 Checksums:**
  - `WDM-3.6.2-Universal.dmg`: `be6d3d18e5807085b66623188b2bac4f29bb1b1319aa97a5d0d924af023d08a8`
  - `WDM-3.6.2-Windows-x64-Setup.exe`: `5f4bfb2d646f391287f7664ba597124af53d53d38729838c6f9078c3f4f55bd6`
  - `WDM-3.6.2-Windows-arm64-Setup.exe`: `6f72bf50d2ee4e2a3df4ad18e360a511ff3a5956a8c96f5f9c51af0d57ae5647`
  - `WDM-Android-v4.0-Pro.apk`: `954f2d445dd5083538cd925ae1d7ef8525de5ed42f03e2e8ace327d2d41ef31f`

## v3.6.1 — January 1, 2027 (macOS Universal · Windows x64 & ARM64 · Android Pro v4.0)

- **Multi-Platform Synchronized Launch:** Released **WDM 3.6.1** across macOS Universal (Apple Silicon & Intel, Build 4601), Windows 10/11 (x64 & ARM64), and **WDM for Android Pro v4.0** under one Universal Cross-Platform Licence.
- **Engineered Watch While Downloading (Zero Delay · Guaranteed Audio):** Overhauled live playback powered by **WDM Engine** with instant split A/V companion pairing, sub-millisecond MP4 box inspection, codec guarding, and verified AAC-LC Stereo 48 kHz live HLS.
- **Unified 5-Slot Download Rail & Aligned `Add download`:** Identical 5-slot action rail across every download state for razor-sharp progress bar alignment, plus cleanly centered `Add download` button.
- **Redesigned Expandable `Media Info, Poster & Metadata`:** Clean filename header, collapsible `Technical details ▾` drawer, `Show in Finder` / `Show in Explorer`, `Open in WDM Studio`, direct poster `Change`, `Apply to File` embedded metadata writing, and draft-only `Cancel`.
- **Audio Mini Player Scrubber, `Repeat` & Queue Auto-Advance:** Interactive seek scrubber and `Repeat` toggle in the Audio Mini Player / Automatic PiP panel, plus automatic queue advancement.
- **Unified Frosted Glass, Full `KB/MB/GB` Units & Browser Extensions v3.6.1:** Harmonized frosted glass across all alerts & menus, full units on both sides of `Downloaded`, and synchronized v3.6.1 extensions (Chrome Web Store LIVE, Safari built-in, Firefox & Opera coming soon).
- **SHA-256 Checksums:**
  - `WDM-3.6.1-Universal.dmg`: `a8651a01712d57df6e9a2ebc388db688a17ca9e6ea46976000067ca22ef1367b`
  - `WDM-3.6.1-Windows-x64-Setup.exe`: `b4ba237ff9b1d1b9528c0c9468800240b8f85926cd68c45153d892750e5d3b88`
  - `WDM-3.6.1-Windows-arm64-Setup.exe`: `2c7431b77043132a807799ff254c4a36b43b119a5df0cbb545185a7264bb4c28`
  - `WDM-Android-v4.0-Pro.apk`: `954f2d445dd5083538cd925ae1d7ef8525de5ed42f03e2e8ace327d2d41ef31f`

## v3.5.1 (2026-12-31)

- **One-Click `Watch` in Download Progress Window:** Stream active video, audio, and torrent downloads live in WDM Player right beside Pause (`WDMActiveDownloadStreamer`).
- **Sidebar `Drop Zone` Polish & Interface Sounds:** Removed permanent selected border when Drop Zone is active (hover highlight + glowing pulsing dot only) and wired native UI open/close sounds across Drop Zone, Watch, and Media Library card controls.
- **Companion Browser Extensions v3.5.1.1:** Added instant `.msp` direct click capture and `350ms` `wdmFilenameWaitersR5` event waiter for faster Confirmation dialog on redirected links (with VPN-proof loopback fallback preserved).

## v3.5.0 — December 31, 2026 (macOS Universal · Build 4500)

- **Liquid Glass `AirPlay & Playback Devices` Menu:** Frosted native glass picker displaying `This Mac · Selected / Local Hardware Playback`, live-discovered LAN receivers (`AirPlay`, `Chromecast`, `DLNA`) with clean IP badges & virtual-bridge deduplication, `Refresh devices`, and `Apple AirPlay Picker…`.
- **Continuous Playback on `← Back to library` + Card Controls:** Returning to Media Library while playing keeps playback running seamlessly in the Floating Mini Player, with live `Playing` / `Paused` and theme-accent `Stop` buttons on the card in both Grid & List views.
- **Quick `Drop Zone` Toggle in Main Sidebar:** Transparent animated corner-bracket Drop Zone button directly below `Collapse sidebar` (Expanded & Compact modes) synced with Settings, Menu Bar, and shortcuts.
- **Toggle Video Download Button (*Settings → Browser*):** Added `Show video download button on web pages` inside the Browser Extensions card, synced live across WDM Built-in Browser and all 4 companion extensions (`v3.5.0`).
- **SHA-256 (`WDM-3.5.0-Universal.dmg`):** `6d9af07035c51fa04c428caa11106ee195d60be1772406e7035393e91c393cd6`

# WDM Changelog

> Official release history for **WDM — Welaxxx Download Manager**.  
> Full web release notes: https://welaxxx.com/wdm-release-notes.html

---

## 3.2.3 — Crisp Header Alignment, Media Library & Settings Polish & Instant Click Extensions *(2026-12-30)*

- **Pixel-Perfect Header Alignment (*Downloads, Active downloads, Completed, Torrents & Settings*):** Aligned every Downloads section header flush with the Toolbar and download cards below, and aligned the Settings header flush with the 9-tab bar, Search bar, and Settings cards below.
- **Media Library Header Animation & `+ Add media` Polish:** Fixed the **Media Library** header icon so its staggered book-spine motion plays smoothly on every entry, and removed the unnecessary trailing ellipsis (`…`) from **`+ Add media`** across all supported locales.
- **Settings Precision (*Browser Extensions & Debrid Services*):** Unified right-column widths for `Refresh`, `✓ Included`, `Coming soon`, and `Install` in *Settings → Browser*, and matched the `13pt` semibold typography of all four provider rows (`Real-Debrid`, `AllDebrid`, `TorBox`, `Premiumize`) in *Settings → Downloads*.
- **Browser Companion Extensions v3.2.3:** Upgraded Safari (built-in), Chrome Web Store, Firefox Add-ons (AMO), Opera Add-ons, and standalone website ZIPs to **v3.2.3**, adding fast direct-link click pre-interception in Chromium, Firefox, and Opera when WDM is connected (zero browser download shelf flash on direct files, with inline PDF/image viewing and fallback preserved).

## 3.2.2 — Reboot-Safe APFS File Identity, VPN-Proof Bridge, Glass Browser & iPhone Live Transfer *(2026-12-30)*

- **Reboot-Safe & CleanMyMac-Safe File Persistence (*Downloads, Media Library, Converter & Folder Watcher*):** Upgraded file & directory identity from ephemeral macOS APFS device numbers (`st_dev`) to permanent **APFS Volume UUID + File ID (`volumeUUID + inode`)** with automatic background migration of existing 3.2.1 records, OneDrive/iCloud hydration protection, and `LibraryThumbnails` relocated from `~/Library/Caches` into `~/Library/Application Support/WDM/LibraryThumbnails`.
- **VPN & Proxy-Proof Browser Bridge + Opera Air Support:** Hardened `wdm-native-host` with a dedicated proxy-free loopback session (`connectionProxyDictionary = [:]`) and smart timeout fallback across all extensions (`v3.2.2`) so external VPNs and system proxies never disrupt Opera/Chromium/Firefox connections, plus added Native Messaging & detection for **Opera Air** and **Opera Crypto**.
- **Instant Safari `✓ Included` Status:** *Settings → Browser* now verifies the bundled Apple-signed Safari extension synchronously on frame one with zero delay.
- **WDM Browser Start Page — Liquid Glass Polish:** Added translucent native macOS vibrancy to the built-in WDM Browser start page in both Dark & Light themes (honoring Solid mode).
- **Butter-Smooth Multi-Download Performance:** Added in-memory artwork & decoded thumbnail caches, coalesced background download-state persistence, removed scroll-fighting & per-row formatter allocations during live progress ticks, and guarded open glass context menus.
- **WDM Remote iOS Live Transfer Progress (`/save`):** Added a local Wi-Fi transfer card with real-time `%`, `MB/s`, ETA, and one-tap **Save to Photos / Files** on iPhone/iPad, eliminating the iOS PWA blank screen.
- **Unified Browser Extensions v3.2.2:** Synchronized Safari (built-in), Chrome Web Store, Firefox Add-ons (AMO), Opera Add-ons, and standalone website ZIPs to **v3.2.2**.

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

