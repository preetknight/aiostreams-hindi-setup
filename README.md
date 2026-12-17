# AIOStreams Premium Templates — Hindi & English (`v2.1.1`)

Ready-to-import, speed-optimized AIOStreams configuration templates for **Stremio** and **Nuvio**, engineered for **strict single-language 3-tier auto-play**, **4K DV/HDR sorting**, **tiered parallel scraper groups**, **auto-failover**, **next-episode precaching**, **surround audio tie-breakers**, and **clean stream badges**.

---

## Quick Import URLs

Copy and paste either URL inside AIOStreams **Templates -> Import from URL**:

### 1. Hindi (Premium) Setup (`v2.1.3`)
Strictly **Hindi, Punjabi & Urdu-origin titles** (using TMDB `originalLanguage` + `languageInference`, plus native StremThru Torz 4K cache) — returns `0 streams` on English-only titles so multi-addon auto-play falls through cleanly to your next addon:
```text
https://raw.githubusercontent.com/preetknight/aiostreams-hindi-setup/main/hindi-premium-template.json
```

### 2. English (Premium) Setup (`v2.1.1`)
Strictly **English only** — returns original **4K BluRay REMUX / DV / WEB-DL** English streams and blocks fake-English ESub rips or pure regional leaks on Indian titles (`0 streams` when genuine English audio is unavailable):
```text
https://raw.githubusercontent.com/preetknight/aiostreams-hindi-setup/main/english-premium-template.json
```

---

## Recommended 3-Tier Auto-Play Setup (Nuvio / Stremio)

Install both addons alongside your personal Debrid library addon and order them according to your language preference:

- **Hindi-First Profile:** `1. Library Addon` ➔ `2. Hindi (Premium)` ➔ `3. English (Premium)`
- **English-First Profile:** `1. Library Addon` ➔ `2. English (Premium)` ➔ `3. Hindi (Premium)`

In **Nuvio → Playback Settings**:
- **Auto Stream Selection:** `Auto-play first source` (`First stream` on mobile)
- **Allowed Addons:** Enable your Library Addon + `Hindi (Premium)` + `English (Premium)`
- **Stream Selection Timeout:** `7s`

Because Nuvio waits for allowed addons (up to `7s`) and selects strictly in installed addon order, each tier hands off cleanly to the next whenever a title isn't available in that language.

---

## How to Configure (Under 1 Minute)

1. Open your AIOStreams configuration page (for example, `https://aiostreams.fortheweak.cloud/configure` or any AIOStreams instance).
2. Go to **Templates -> Import from URL** and paste one of the URLs above.
3. Select the template and follow the prompt to add your own Debrid credentials (**TorBox**, **Real-Debrid**, **AllDebrid**, **Premiumize**, etc.).
4. Open **Save & Install** and install into Stremio or Nuvio.

---

## Key Features Included in Both Templates

- **Strict Single-Language Isolation (`v2.1.1`):**
  - **Hindi (Premium):** `requiredLanguages: ["Hindi", "Punjabi"]` with regional fake-Hindi guard — zero English clutter when Hindi isn't available.
  - **English (Premium):** `requiredLanguages: ["English"]` with Indian-release ESub guard — zero regional/Bollywood leakage when genuine English audio isn't present.
- **4K & Quality Hierarchy:**
  - Cached streams first ➔ `4K (2160p)` ➔ `DV / HDR10+ / HDR10` ➔ `BluRay REMUX > BluRay > WEB-DL` ➔ highest bitrate ➔ `Atmos / TrueHD / 7.1 / 5.1` audio & `HEVC` tie-breakers.
  - Safe 1080p SDR preference when available (never drops streams if only 1080p HDR exists).
- **Speed & Reliability:**
  - **Tiered Parallel Groups:** Fast core (`MediaFusion` + `StremThru Torz` + `Torrentio`) with `Comet` as automatic fallback only when needed.
  - **Smart Service Wrap + Native StremThru Torz:** Wraps `MediaFusion`, `Torrentio`, and `Comet` for reliable instant Debrid playback while running `StremThru Torz` natively against your Debrid cache to unlock all cached 4K packs.
  - **Auto-Failover & Next-Episode Precaching:** Seamless fallback if a CDN link hiccups, plus background warming for the next episode while binge-watching.
  - **Clean Library Isolation:** Excludes Comet `DebridAccount` library results so dedicated library addons stay separate.

---

## Privacy & Safety

Both templates contain **zero personal API keys, tokens, passwords, or account IDs**. Each user enters their own Debrid service credentials upon import.
