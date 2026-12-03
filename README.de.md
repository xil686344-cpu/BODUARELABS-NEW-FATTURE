[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | **🇩🇪 Deutsch**

# ★ Fatture

![Fatture: fotografieren, auswerten, Belege archivieren](docs/screenshot-fatture-de.png)

![Fatture-Demo: fotografieren, auswerten, prüfen, archivieren, Schritt für Schritt](docs/demo-fatture-de.gif)

Web-App, dein **lokales Rechnungs- und Belegarchiv**: Beleg fotografieren, Text einfügen, automatische Erkennung von Lieferant, Datum, Betrag und USt-Nr. — mit Warnung vor sensiblen Daten, Monatssumme, Monatsdiagramm, Tag-Suche und CSV/TXT-Export. Alles bleibt auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 🧾 Auswertung eingefügten Texts: Lieferant, Datum (DE + ISO), Betrag (€ 1.234,56 / 1,234.56), USt-Nr. (DE + EU-Präfixe)
- ⚠️ Warnung vor sensiblen Daten (IBAN, Telefone, Kennnummern) vor dem Speichern
- 📷 Belegfoto angehängt (komprimiert, mit Limit), Monatsdiagramm, Tag-Suche
- 📤 CSV/TXT-Export, 🌐 5 Sprachen, null Abhängigkeiten, installierbar, 100 % offline

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Fatture.git
cd BoduareLabs-NEW-Fatture
```

1. Öffne `index.html` (oder `python3 server.py`).
2. \+ Neu: fotografieren, Text einfügen, Auswerten drücken, prüfen, Speichern.
3. Das Archiv zeigt Monatssumme und Diagramm; Suche filtert nach Text oder Tag.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage). Interne Doku auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — Volltext in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
