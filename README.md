**🇬🇧 English** | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Fatture

![Fatture: snap, parse, archive your receipts](docs/screenshot-fatture-en.png)

![Fatture demo: snap, parse, check, archive, step by step](docs/demo-fatture-en.gif)

Web app, your **local invoice and receipt archive**: photograph the receipt, paste its text, auto-extract supplier, date, amount and VAT no. — with sensitive-data warning, current-month total, monthly spending chart, tag search and CSV/TXT export. All data stays on your device. Runs on **Mac, PC, iOS and Android**. ★ BoduareLabs ©.

## Features

- 🧾 Paste-text parsing: supplier, date (IT + ISO), amount (€ 1.234,56 / 1,234.56), VAT no. (IT + EU prefixes)
- ⚠️ Sensitive-data warning (IBAN, phones, fiscal codes) before saving
- 📷 Receipt photo attached (compressed, size-guarded), monthly bar chart, tag search
- 📤 CSV/TXT export, 🌐 5 UI languages, zero dependencies, installable, 100% offline

## Quick start

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Fatture.git
cd BoduareLabs-NEW-Fatture
```

1. Open `index.html` (or `python3 server.py`).
2. \+ New: snap the receipt, paste the text, press Parse, check, Save.
3. Archive shows the month total and the chart; Search filters by text or tag.

## Privacy

Everything stays on your device (localStorage). Internal docs are in Italian.

## Monterey on Mac Pro 2013 (Trashcan): TIPS and WORKAROUNDS

Written for this Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-core Xeon, 64 GB RAM, dual AMD FirePro D500 — running macOS Monterey (12.x)**, the last official macOS for this machine. Catalina is still supported: below are extra notes for Monterey.

- **Browser**: on Monterey use up-to-date Chrome or Firefox (Safari 16 is fine for basics; mic and dictation work best on Chrome). Everything runs locally: open `index.html` or run `python3 server.py 808X`, then http://localhost:808X.
- **Microphone**: grant it to the browser in System Settings → Privacy & Security; dictation uses the browser's built-in voice.
- **Installable and offline**: on iPhone/Android Share → Add to Home; on Mac/PC it works as an offline page. No account, no cloud.
- **WORKAROUND ports**: if the port is busy change it (`python3 server.py 8085`) or quit the other app — the Trashcan Pack uses 8081–8098.

## License

**MIT © 2026 BoduareLabs** — full text in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
