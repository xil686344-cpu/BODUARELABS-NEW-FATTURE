[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | **🇫🇷 Français** | [🇩🇪 Deutsch](README.de.md)

# ★ Fatture

![Fatture : photographiez, analysez, archivez vos tickets](docs/screenshot-fatture-fr.png)

![Démo Fatture : photographiez, analysez, vérifiez, archivez, pas à pas](docs/demo-fatture-fr.gif)

Web app, vos **archives locales de factures et tickets** : photographiez le ticket, collez le texte, extraction automatique du fournisseur, de la date, du montant et de la TVA — avec alerte données sensibles, total du mois, graphique mensuel, recherche par étiquettes et export CSV/TXT. Tout reste sur votre appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctions

- 🧾 Analyse du texte collé : fournisseur, date (FR + ISO), montant (€ 1.234,56 / 1,234.56), TVA (FR + préfixes UE)
- ⚠️ Alerte données sensibles (IBAN, téléphones, identifiants) avant enregistrement
- 📷 Photo du ticket jointe (compressée, avec limite), graphique mensuel, recherche par étiquettes
- 📤 Export CSV/TXT, 🌐 5 langues, zéro dépendance, installable, 100 % hors ligne

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Fatture.git
cd BoduareLabs-NEW-Fatture
```

1. Ouvrez `index.html` (ou `python3 server.py`).
2. \+ Nouvelle : photographiez, collez le texte, touchez Analyser, vérifiez, Enregistrez.
3. Les Archives montrent le total du mois et le graphique ; Recherche filtre par texte ou étiquette.

## Confidentialité

Tout reste sur votre appareil (localStorage). Documentation interne en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
