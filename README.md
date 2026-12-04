# Ricuicui
**L'écosystème de travail local pour les professionnels, dopé à l'IA française.**
Site officiel : [ricuicui.com](https://ricuicui.com)

**Article :** [Ricuicui + Pioupiou JEPA v1.7 : l'IA locale et gratuite, sans carte graphique](https://github.com/ricuicui/ricuicui/blob/main/articles/ricuicui-pioupiou-1.7.md) · *Free local AI with no graphics card*

## En français

Ricuicui est un écosystème de travail pour les professionnels, sur Mac et Windows : un navigateur, une IA, des agents et des outils réunis dans une seule appli.

L'IA lit, clique et remplit les pages sous vos yeux, et demande votre accord avant chaque action qui engage. Elle ne tape jamais un mot de passe ni un numéro de carte. Elle tourne au choix sur votre ordinateur, sans internet ni clé d'API, ou chez le fournisseur de votre choix. Le mode Agent mène une tâche jusqu'au bout, et plusieurs agents peuvent travailler ensemble.

Autour du navigateur, des graines ajoutent les outils du quotidien : notes, tableur, devis et factures, PDF, e-mail, base de données, dessin. Tout est écrit en Rust, avec Cotcotcodet, notre moteur de pages web, qui bloque traqueurs et publicités.

Ricuicui est freemium : l'appli de base s'installe sans frais, Ricuicui Pro ajoute l'IA locale sur la carte graphique, et l'édition Ingénieur apporte les outils des développeurs.

[Télécharger](https://ricuicui.com/telecharger)

## In English

Ricuicui is a work ecosystem for professionals on Mac and Windows: a web browser, an AI, agents and tools in a single app.

The AI reads, clicks and fills in pages before your eyes, and asks for your approval before any action that commits you. It never types a password or a card number. It runs either on your own computer, with no internet and no API key, or with the provider of your choice. Agent Mode carries a task through to the end, and several agents can work together.

Around the browser, seeds add everyday tools: notes, spreadsheet, quotes and invoices, PDF, email, database, drawing. Everything is written in Rust, including Cotcotcodet, our own web engine, which blocks trackers and ads.

Ricuicui is freemium: the core app costs nothing to install, Ricuicui Pro adds local AI on your graphics card, and the Engineer edition brings developer tools.

[Download](https://ricuicui.com/en/)

## Installation

**Mac et Linux** · Terminal
```bash
curl -fsSL https://ricuicui.com/installer.sh | sh
```

**Windows 10 et 11** · PowerShell
```powershell
irm https://ricuicui.com/installer.ps1 | iex
```

Le script reconnaît le système et la puce (Apple Silicon ou Intel), vérifie l'empreinte SHA-256 du paquet publiée sur ricuicui.com, puis installe Ricuicui dans votre dossier personnel, sans droits d'administrateur. Sur Mac, la notarisation d'Apple est aussi vérifiée. La version Linux est en préparation : la même commande l'installera dès sa sortie.

*The script detects your system and chip, checks the package's SHA-256 against the one published on ricuicui.com, then installs Ricuicui in your home folder, with no admin rights. The Linux version is coming soon.*

**Ricuicui Ingénieur** (Engineer edition)
```bash
curl -fsSL https://ricuicui.com/installer.sh | sh -s -- --ingenieur
```
```powershell
$env:RICUICUI_EDITION='ingenieur'; irm https://ricuicui.com/installer.ps1 | iex
```

**Désinstaller** · *Uninstall* (vos données sont gardées ; ajoutez `--tout` sur Mac et Linux pour les retirer aussi)
```bash
curl -fsSL https://ricuicui.com/desinstaller.sh | sh
```
```powershell
irm https://ricuicui.com/desinstaller.ps1 | iex
```

Lire les scripts avant de les lancer · *Read the scripts first* : [installer.sh](https://ricuicui.com/installer.sh) · [installer.ps1](https://ricuicui.com/installer.ps1) · [installation.txt](https://ricuicui.com/installation.txt) · Plus de détails : [ricuicui.com/ia-locale/terminal](https://ricuicui.com/ia-locale/terminal)

Vous préférez un fichier à double-cliquer ? · *Prefer a regular installer?* [ricuicui.com/telecharger](https://ricuicui.com/telecharger)

---

Édité par Tony dev web, France.
