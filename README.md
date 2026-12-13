# Hindi (Premium) — AIOStreams Template

A ready-to-import AIOStreams configuration template tailored for **Hindi & Punjabi** viewers, with automatic **English fallback** when Hindi audio is not available.

---

## Quick Import URL

Copy and paste this URL inside AIOStreams **Templates -> Import**:

```text
https://raw.githubusercontent.com/preetknight/aiostreams-hindi-setup/main/hindi-premium-template.json
```

---

## How to Configure (Under 1 Minute)

1. Open your AIOStreams configuration page (for example, `https://aiostreams.fortheweak.cloud/configure` or any AIOStreams host you prefer).
2. Open the **Templates** section in the sidebar.
3. Choose **Import from URL** and paste the Quick Import URL above (or download and import `hindi-premium-template.json` directly).
4. Select **Hindi (Premium) Setup** and follow the prompt to enter your own Debrid service credentials (**TorBox**, **Real-Debrid**, **AllDebrid**, **Premiumize**, etc.).
5. Go to **Save & Install** and add the addon to Stremio or Nuvio.

---

## What's Configured

- **Language Priority & Smart Fallback:**
  - Prioritizes **Hindi** and **Punjabi** tracks (including Dual Audio / Multi-Audio releases).
  - Automatically hides English-only streams whenever Hindi or Punjabi is available.
  - Falls back to **English** streams automatically if a title does not have Hindi audio yet.
  - Filters out mislabeled regional-only files that do not actually contain Hindi/Punjabi audio.
- **4K & Quality Hierarchy:**
  - Cached streams first for instant playback.
  - Resolution cascade (`4K / 2160p` -> `1080p` -> `720p`) with Dolby Vision & HDR10 prioritization on 4K and clean SDR preference on 1080p.
- **Full Service Wrap Enabled:**
  - Routes scraper playback through AIOStreams Service Wrap (`reconfigureService: true`) for reliable TorBox and Debrid link resolution.
- **Clean Stream Layout:**
  - Concise custom stream labels displaying cached status, resolution, HDR/DV tags, encode, file/pack size, languages, and source.
- **Pre-configured Addon Presets:**
  - MediaFusion, StremThru Torz, Torrentio, Comet, and Knaben.

---

## Privacy & Safety

This template contains **no API keys, tokens, passwords, or private account data**. Every user enters their own Debrid credentials during import.
