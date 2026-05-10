# CashBox

Offline-first cash register management tool for tracking denominations, logging transactions, and calculating change — packaged as a single HTML file with zero dependencies.

![HTML](https://img.shields.io/badge/HTML-single%20file-E34F26?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Storage](https://img.shields.io/badge/Storage-localStorage-4A90D9?style=flat-square)
![PWA](https://img.shields.io/badge/PWA-ready-5A0FC8?style=flat-square)

---

## Screenshots

| Übersicht | Einzahlung |
|-----------|------------|
| ![Übersicht](docs/screenshots/01_uebersicht.png) | ![Einzahlung](docs/screenshots/02_einzahlung.png) |

| Bestand setzen | Verlauf |
|----------------|---------|
| ![Bestand setzen](docs/screenshots/03_bestand.png) | ![Verlauf](docs/screenshots/04_verlauf.png) |

---

## Features

- **Denomination tracking** — all Euro denominations from €500 down to €0.01
- **Deposits & withdrawals** — log cash in/out per denomination; balance updates instantly
- **Set balance** — directly overwrite the current stock (e.g. after a cash count)
- **Change calculator** — enter an amount, pick a target denomination, get the breakdown; handles multiple exchange operations at once
- **Transaction history** — last 50 bookings with type, timestamp, and resulting balance
- **Overview** — denomination breakdown with percentage bars, bill/coin totals
- **Dark mode** — automatic via `prefers-color-scheme`
- **Offline-first** — no server, no build step, no dependencies; state persists in `localStorage`
- **Mobile-ready** — responsive layout, PWA meta tags, touch-optimised inputs

## Usage

Open `bargeldkasse.html` in any modern browser — that's it.

```bash
open bargeldkasse.html
```

No installation, no build, no internet connection required. Works on desktop and mobile.

## How It Works

All state is stored in two `localStorage` keys:

| Key        | Content                              |
|------------|--------------------------------------|
| `kasse_c`  | Current denomination counts (object) |
| `kasse_h`  | Transaction history (array, max 50)  |

Every deposit, withdrawal, balance reset, and exchange operation writes to both keys immediately.

## Tech

| Aspect      | Detail                                      |
|-------------|---------------------------------------------|
| Stack       | Vanilla HTML / CSS / JavaScript             |
| Persistence | `localStorage` (no backend)                 |
| Styling     | CSS custom properties, system font stack    |
| Dark mode   | `prefers-color-scheme: dark`                |
| Mobile      | PWA meta tags, no tap highlight, no spinners|
