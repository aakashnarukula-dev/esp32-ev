# ESP32-EV — Electric Scooter Companion

A dark, minimal, CRED-style iOS companion app for a connected electric scooter. Bluetooth telemetry, live GPS, ride analytics, battery health, and a reliable remote lock — wrapped in a quiet typographic dark UI.

**🔗 Live web app → https://aakashnarukula-dev.github.io/esp32-ev/**

> The live app is the Expo / React Native web build of the real source, running a dummy vehicle simulation entirely in the browser — synthetic GPS drift, battery drain, lock/unlock responses. No ESP32 required. Unlock from the **Drive** tab and watch the **Maps** tab come alive.

---

## Screens

<p align="center">
  <img src="images/screens/screen-home.png"    width="200" alt="Drive — home dashboard" />
  <img src="images/screens/screen-track.png"   width="200" alt="Track — live GPS" />
  <img src="images/screens/screen-stats.png"   width="200" alt="Stats — ride analytics" />
</p>
<p align="center">
  <img src="images/screens/screen-power.png"   width="200" alt="Power — battery detail" />
  <img src="images/screens/screen-devices.png" width="200" alt="Devices — bluetooth" />
  <img src="images/screens/screen-me.png"      width="200" alt="Me — profile" />
</p>

| Screen | Purpose |
|---|---|
| **Drive** — home | Battery ring, range, unlock gesture |
| **Track** — map | Live position, route line, ETA |
| **Stats** — analytics | Weekly distance, efficiency, trips |
| **Power** — battery | State of charge, health, schedule |
| **Devices** — bluetooth | Paired devices, active link pulse |
| **Me** — profile | Rider, security, next service |

---

## Design System

| | |
|---|---|
| Background | `#0A0A0A` near-black |
| Text / accent | `#F2EEE5` warm ivory |
| Warn · Danger · Success | `#D6B17A` · `#D97B7B` · `#9FBF9F` |
| Display serif | Fraunces (variable) |
| UI sans | Inter |
| Numerics / labels | JetBrains Mono |
| Device | iPhone 360 × 780 |

Full tokens & motion: [`docs/design.md`](docs/design.md). Per-screen walkthrough: [`docs/screens.md`](docs/screens.md).

---

## Repo layout

```
.
├── _expo/ · assets/ · index.html · metadata.json   ← prebuilt web build (GitHub Pages)
├── demo/                  ← editable HTML and JSX design preview
├── images/screens/        ← rendered phone mockups
└── docs/
    ├── design.md
    └── screens.md
```

## Preview locally

The Expo export was built for the `/esp32-ev/` path. From the repository root,
serve the checkout at that path and open `http://127.0.0.1:8000/esp32-ev/`.

```sh
preview_root=$(mktemp -d)
ln -s "$PWD" "$preview_root/esp32-ev"
python3 -m http.server 8000 --bind 127.0.0.1 --directory "$preview_root"
```

The editable design preview is at `http://127.0.0.1:8000/esp32-ev/demo/`.

---

## About

Design by [Aakash Narukula](https://github.com/aakashnarukula-dev).
