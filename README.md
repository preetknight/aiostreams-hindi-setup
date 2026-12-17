# AIOStreams Premium Templates — Hindi & English

Ready-to-import, speed-optimized AIOStreams configuration templates for **Stremio** and **Nuvio**, featuring **4K DV/HDR sorting**, **tiered parallel scraper groups**, **auto-failover**, **next-episode precaching**, **surround audio tie-breakers**, and **clean stream badges**.

---

## Quick Import URLs

Copy and paste either URL inside AIOStreams **Templates -> Import from URL**:

### 1. Hindi (Premium) Setup (`v1.4.2`)
Best as your primary addon — prioritizes **Hindi & Punjabi** (with automatic **English fallback** when Hindi is unavailable):
```text
https://raw.githubusercontent.com/preetknight/aiostreams-hindi-setup/main/hindi-premium-template.json
```

### 2. English (Premium) Setup (`v1.0.0`)
Best for original **English 4K BluRay REMUX / DV** playback on Hollywood & global titles, while keeping clean **4K Hindi** on Indian movies (blocking pure regional leaks):
```text
https://raw.githubusercontent.com/preetknight/aiostreams-hindi-setup/main/english-premium-template.json
```

---

## How to Configure (Under 1 Minute)

1. Open your AIOStreams configuration page (for example, `https://aiostreams.fortheweak.cloud/configure` or any AIOStreams instance).
2. Go to **Templates -> Import from URL** and paste one of the URLs above.
3. Select the template and follow the prompt to add your own Debrid credentials (**TorBox**, **Real-Debrid**, **AllDebrid**, **Premiumize**, etc.).
4. Open **Save & Install** and install into Stremio or Nuvio.

---

## Key Features Included in Both Templates

- **Smart Language Curation:**
  - **Hindi (Premium):** Hindi & Punjabi top priority, hides English-only when Hindi exists, and falls back to English automatically if a title has no Hindi track yet.
  - **English (Premium):** Strict English priority on Hollywood & global titles, with smart Indian-aware Hindi support on Indian releases so low-res ESub rips or pure regional tracks never break 4K results.
- **4K & Quality Hierarchy:**
  - Cached streams first ➔ `4K (2160p)` ➔ `DV / HDR10+ / HDR10` ➔ `BluRay REMUX > BluRay > WEB-DL` ➔ highest bitrate ➔ `Atmos / TrueHD / 7.1 / 5.1` audio & `HEVC` tie-breakers.
  - Safe 1080p SDR preference when available (never drops streams if only 1080p HDR exists).
- **Speed & Reliability:**
  - **Tiered Parallel Groups:** Fast core (`MediaFusion` + `StremThru Torz` + `Torrentio`) with `Comet` as automatic fallback only when needed.
  - **Full Service Wrap (`reconfigureService: true`):** Reliable instant Debrid playback across all scrapers.
  - **Auto-Failover & Next-Episode Precaching:** Seamless fallback if a CDN link hiccups, plus background warming for the next episode while binge-watching.
  - **Clean Library Isolation:** Excludes Comet `DebridAccount` library results so dedicated library addons stay separate.

---

## Privacy & Safety

Both templates contain **zero personal API keys, tokens, passwords, or account IDs**. Each user enters their own Debrid service credentials upon import.
