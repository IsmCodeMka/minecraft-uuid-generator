# ⛏️ Minecraft UUID Generator

A single-file, rainbow, mobile-friendly UUID v4 generator for Minecraft
Bedrock packs, manifests and add-ons. No ads, no account, no external
dependencies — open `index.html` in any browser (or add it to your
iPhone Home Screen from Safari) and it works offline.

## Features

- Generate **1, 5, 10 or 50** UUID v4s at once
- **Copy** each UUID individually, or **Copy all**
- **Download .txt** (`minecraft-uuids.txt`, one UUID per line)
- **History** saved on-device (`localStorage`, last 200) with copy/clear
- Uses `crypto.randomUUID()` with a `crypto.getRandomValues` fallback
  (correct version-4 / variant bits), plus a last-resort fallback
- Rainbow Minecraft style, big tap targets, safe-area aware

## Tip

Bedrock behavior packs and resource packs each need their **own
different** UUID in `manifest.json`. Generate at least 2 and use one
per pack — never reuse the same UUID for both.

## Files

- `index.html` — the whole app (HTML + CSS + JS inline)
