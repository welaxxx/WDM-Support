<p align="center">
  <img src="assets/wdm-icon.png" width="128" alt="WDM icon">
</p>

# WDM Support (v3.2.3)

Official public support, changelog, and issue tracker for **WDM — Welaxxx Download Manager**.

> **Closed-Source Proprietary Software:** WDM is commercial software owned by **Welaxxx Co.** This repository contains support templates, documentation, and changelogs only — it does **not** contain WDM source code and grants **no** licence to copy, redistribute, or reverse-engineer WDM.

<p align="center">
  <img src="assets/wdm-downloads-liquid-glass.png" width="88%" alt="WDM 3.2.3 Downloads — Liquid Glass">
</p>

---

## Latest Release: WDM 3.2.3 for macOS (Apple Silicon & Intel)

- **Unified Animated Section Header Icons:** Floating transparent vector icons matching the Sidebar beside **Downloads**, **Active downloads**, **Completed**, and **Torrents**, vertically aligned with the Toolbar below and animating identically to the Sidebar on view switch.
- **Media Library Animation & Button Polish:** Fixed the **Media Library** header book-spine motion on every entry and cleaned up **`+ Add media`** across all locales by removing the trailing ellipsis.
- **Settings Visual Precision:** Pixel-aligned right-column controls (`Refresh`, `✓ Included`, `Coming soon`, `Install`) in *Settings → Browser* and unified `13pt` semibold provider typography (`Real-Debrid`, `AllDebrid`, `TorBox`, `Premiumize`) in *Settings → Downloads*.
- **Browser Companion Extensions v3.2.3:** Added instant direct-link click pre-interception in Chromium, Firefox, and Opera when WDM is connected (zero browser download flash on direct files while keeping inline PDF/image viewing intact).

- **Reboot-Safe & CleanMyMac-Safe APFS File Persistence:** Downloads, Media Library items, Converter files, Metadata Posters, and Folder Watchers lock to permanent macOS **APFS Volume UUID + File ID (`volumeUUID + inode`)** with OneDrive/iCloud hydration protection and `LibraryThumbnails` stored safely in `Application Support` — never showing *"File not found"* after Mac restarts or system cleaners.
- **External VPN / Proxy-Proof Browser Bridge & Opera Air Support:** Hardened native loopback bridge (`connectionProxyDictionary = [:]`) + smart timeout fallback across all extensions (`v3.2.3`) so external VPNs & proxies never disrupt Opera/Chromium/Firefox connections, plus **Opera Air** & **Opera Crypto** support.
- **Instant Safari `✓ Included` Status:** *Settings → Browser* detects the built-in Apple-signed Safari extension instantaneously on frame one.
- **Liquid Glass WDM Browser Start Page:** Sleek translucent macOS vibrancy on the built-in WDM Browser start page in both Dark & Light modes.
- **Butter-Smooth Multi-Download Engine:** In-memory artwork/thumbnail caches, coalesced background state persistence, zero scroll-fighting, and guarded context menus under heavy concurrent downloads.
- **WDM Remote iPhone/iPad Live Transfer Progress (`/save`):** Dedicated local Wi-Fi transfer card with real-time `%`, speed (`MB/s`), ETA, and one-tap **Save to Photos / Files**.
- **Built on WDM 3.2.1 / 3.2.0 / 3.1.0 Pro Features:** 100% Offline Built-In 304 Artworks, 100 GB–1 TB+ Hugging Face & Google Takeout Smart Recovery, Auto PiP & Floating Music Mini Player, WDM Studio (AI Tools, Converter & Editor), Debrid (Real-Debrid, AllDebrid, TorBox, Premiumize), `.dlc/.rsdf/.ccf/.metalink`, Pro BitTorrent + Sequential Streaming, Live Stream DVR, YouTube SponsorBlock, Snail Mode, Per-Site Proxy, Cloud & NAS Drives sync, and Floating Drop Zone.

<p align="center">
  <img src="assets/wdm-browser-liquid-glass.png" width="88%" alt="WDM 3.2.3 Built-in Browser — Liquid Glass">
</p>

---

## Complimentary Bonus Gift: WDM for Android 🎁

- **WDM for macOS** is available now, and **WDM for Windows** is **coming soon**.
- Every customer who purchases an official **WDM Desktop licence** (**macOS** or upcoming **Windows**) receives **WDM for Android as a complimentary gift**!
- **How to claim your Android gift:** Email **[info@welaxxx.com](mailto:info@welaxxx.com)** with your **WDM licence key** and **purchase receipt/invoice**, and we will send your private Android edition directly. *(For piracy and security protection, WDM for Android is never distributed publicly on GitHub).*

---

## Official Links

- **Website:** https://welaxxx.com/wdm.html
- **Release Notes:** https://welaxxx.com/wdm-release-notes.html
- **Official macOS Installer & SHA-256 Checksums:** [`welaxxx/WDM-Releases`](https://github.com/welaxxx/WDM-Releases)
- **Chrome Web Store (v3.2.3):** https://chromewebstore.google.com/detail/wdm/ebonbhhlamblmfbflopmpdenoikpfibg
- **Purchase Licence:** https://welaxxx.com/pricing.html
- **Private Support & Android Gift Claims:** [info@welaxxx.com](mailto:info@welaxxx.com)

---

## Before Opening an Issue

1. Update to **WDM 3.2.3** (and browser extension **v3.2.3**).
2. Restart WDM and your browser, and check existing issues for duplicates.
3. **Never post publicly:** licence keys, Gumroad receipts, passwords, cookies, authentication headers, personal download links, or private media URLs.

See [COPYRIGHT.md](COPYRIGHT.md) and [SECURITY.md](SECURITY.md) for ownership and security policies.

© 2026 Welaxxx Co. All rights reserved.
