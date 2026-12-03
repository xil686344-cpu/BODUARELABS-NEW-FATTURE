[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Fatture

![Fatture: fotografa, analizza, archivia gli scontrini](docs/screenshot-fatture-it.png)

![Demo Fatture: fotografa, analizza, controlla, archivia, passo passo](docs/demo-fatture-it.gif)

Web app, il tuo **archivio locale di fatture e scontrini**: fotografa lo scontrino, incolla il testo, estrazione automatica di fornitore, data, importo e P.IVA — con avviso dati sensibili, totale del mese, grafico mensile, ricerca per tag ed export CSV/TXT. Tutti i dati restano sul tuo dispositivo. Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzioni

- 🧾 Analisi testo incollato: fornitore, data (IT + ISO), importo (€ 1.234,56 / 1,234.56), P.IVA (IT + prefissi UE)
- ⚠️ Avviso dati sensibili (IBAN, telefoni, codici fiscali) prima del salvataggio
- 📷 Foto scontrino allegata (compressa, con limite), grafico a barre mensile, ricerca per tag
- 📤 Export CSV/TXT, 🌐 5 lingue, zero dipendenze, installabile, 100% offline

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Fatture.git
cd BoduareLabs-NEW-Fatture
```

1. Apri `index.html` (oppure `python3 server.py`).
2. \+ Nuova: fotografa, incolla il testo, premi Analizza, controlla, Salva.
3. L'Archivio mostra totale mese e grafico; Cerca filtra per testo o tag.

## Privacy

Tutto resta sul tuo dispositivo (localStorage).

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
