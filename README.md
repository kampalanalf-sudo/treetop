# 🌳 Treetop SDR — Phone RF Scanner

A phone web app that **scans and displays RF activity around you**, tunes FM / AM / SSB / CW, and can **transmit** with TX-capable hardware. Built for **Samsung Galaxy A20** and any Android phone. Hosted on **GitHub Pages**.

**Live site (after merge to `main`):** https://kampalanalf-sudo.github.io/treetop/

> ⚠️ **Honest hardware note:** The Samsung A20's built-in radio is **FM receive-only (76–108 MHz)** — it has **no FM transmitter and no SDR**. No app can make it transmit or scan wideband RF by itself. This app therefore works as your **phone display + scanner + controller**, connected to an **external SDR dongle** (RTL-SDR for receive, HackRF/PlutoSDR for receive+transmit) via **USB-OTG or WiFi**. A full **Demo simulator** is included so you can use the app instantly with no hardware.

---

## What it does

- 📡 **Live spectrum + waterfall** (canvas FFT, 1024–4096 points)
- 🔍 **Band sweep scanner** with automatic peak detection and signal log
- 🎛️ **Tuning** — big frequency readout, ±10k/±100k steps, band presets (FM, Airband, Ham 2 m/70 cm, ADS-B, NOAA, Marine, ISM…)
- 🔊 **Audio demod** — FM / AM / SSB / CW via WebAudio
- 🔌 **Connect:**
  - **Demo / Simulator** — synthetic RF, works offline, no hardware
  - **RTL-SDR via USB (WebUSB)** — plug dongle into A20 via OTG, use Chrome
  - **Network SDR (rtl_tcp)** — Pi/PC with dongle on same WiFi (best on Android)
- 📢 **Transmit panel** — FM/CW/tone/RTTY, power control, hold-to-PTT, licence interlock (requires HackRF/Pluto/ham radio + licence)
- 📲 **PWA** — install to home screen, works offline after first load
- 📊 **Signals list + activity log** with export

## Quick start (Samsung A20)

1. Open the live site in **Chrome** → ⋮ → **Add to Home screen**.
2. Tap **Demo / Simulator** — you get a live waterfall + audio immediately.
3. For real RF, easiest path: run `rtl_tcp -a <pi-ip> -p 1234` on a Raspberry Pi/PC with your RTL-SDR, enter the IP in the app, tap **Connect**.
4. Or plug the RTL-SDR into your A20 via USB-OTG and tap **RTL-SDR via USB** (Chrome required for WebUSB).
5. Pick a band preset → **Sweep** → tap detected signals to tune.

## Transmit — legal warning

Transmitting requires **TX-capable hardware** (HackRF, PlutoSDR, LimeSDR, or a ham radio) **and a valid licence** for the band/power in your country (Kenya: Communications Authority). Never transmit on FM broadcast, airband, or emergency frequencies. The app disables PTT until you confirm your licence.

## Deploy (GitHub Pages)

This repo is a **static site** (no build step). The workflow `.github/workflows/pages.yml` deploys `main` to GitHub Pages automatically. Enable Pages in repo Settings → Pages → Source: **GitHub Actions**.

## Files

| File | Purpose |
|---|---|
| `index.html` | Entire app (UI + spectrum + SDR drivers + TX) |
| `manifest.json` | PWA manifest |
| `sw.js` | Service worker (offline cache) |
| `favicon.svg` | Icon |
| `.github/workflows/pages.yml` | Pages deploy |

## Tech

Single-file HTML/CSS/JS, no dependencies, no build. WebUSB for RTL-SDR, WebSocket for rtl_tcp bridge, WebAudio for demod/PTT tone, Canvas for FFT/waterfall.

## Licence

For personal / educational use. RF use must comply with local law.
