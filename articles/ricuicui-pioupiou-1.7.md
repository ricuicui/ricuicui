# Ricuicui + Pioupiou JEPA v1.7 : l'IA locale et gratuite, sans carte graphique
*Free local AI for professionals, with no graphics card*

[Français](#en-français) · [English](#in-english)

## En français

La plupart des installations d'« IA locale » commencent par une carte graphique : on télécharge quelques gigaoctets de poids, on lance un serveur, on le branche à une fenêtre de discussion, et on espère que le portable du bureau a assez de mémoire vidéo.

Pour [Ricuicui](https://ricuicui.com/), nous voulions l'inverse : un espace de travail IA pour les professionnels, **gratuit, qui tourne entièrement sur votre machine, sur n'importe quel Mac ou PC Windows, y compris sans carte graphique**.

Cet article présente Ricuicui, explique comment son modèle intégré, Pioupiou JEPA v1.7, se passe de carte graphique, et dit où il a encore ses limites.

### Ce qu'est Ricuicui

Ricuicui est une seule application, écrite en Rust, pour macOS 11 et plus (Apple Silicon et Intel) et Windows 10 et 11. Elle a trois parties.

**1. Un navigateur avec IA intégrée.**
L'IA lit la page, clique et remplit les formulaires sous vos yeux. Tout ce qui vous engage (valider, envoyer, payer) attend votre accord. Les pages sont affichées par notre propre moteur en Rust, Cotcotcodet, avec le JavaScript isolé et les traceurs bloqués.

**2. Des petits logiciels de gestion, les « graines ».**
Plutôt que cinq outils séparés, Ricuicui propose de petites applications ciblées, à côté du navigateur, que l'IA sait piloter :
- un tableur, des devis, des notes, le courriel et des messages chiffrés ;
- une base de données, des statistiques, des prévisions et la prédiction automatique sur un tableau CSV ;
- un scraper, un crawler pour vos propres sites et un registre technique.

Vous demandez en langage courant, et Pioupiou ouvre la bonne graine, la remplit et vous rend le résultat.

**3. Vos modèles.**
Pioupiou est intégré et tourne sur le processeur. Vous pouvez aussi brancher vos propres modèles : n'importe quel fichier `.gguf` sur votre carte graphique, grâce au serveur llama.cpp intégré (sans Ollama ni LM Studio ; ce serveur est inclus dans Pro, 12,90 € par an). Ou bien une IA en ligne comme Claude, GPT ou Mistral, avec votre propre clé, rangée dans le trousseau du système. Les serveurs MCP ajoutent de nouveaux outils au modèle de votre choix.

### Pourquoi un modèle JEPA plutôt qu'un petit LLM de plus

Un LLM prédit le mot suivant (le token) : il relance tout son réseau pour chaque token qu'il écrit. C'est cette boucle qui réclame une carte graphique.

Pioupiou suit l'**architecture prédictive à plongement joint** (JEPA) proposée par Yann LeCun. Il prédit le *sens* de ce qui vient ensuite, pas le mot suivant :

1. La demande est encodée **une seule fois** en un vecteur de sens.
2. Le modèle choisit parmi les actions qu'il connaît : ouvrir une page, traduire, calculer, remplir un modèle de lettre, piloter une graine, etc.
3. Quand il doit écrire, le prédicteur choisit la phrase suivante dans l'espace du sens, pas token par token.

Sans boucle token par token, un simple processeur suffit.

### Pioupiou v1.7 en chiffres

Mesures du 3 décembre 2026 sur un Mac mini de 16 Go (Apple M6), **réseau coupé** dans un bac à sable, sur 425 tâches :

| | Pioupiou JEPA v1.7 |
|---|---|
| Tourne sur | le processeur seul, sans carte graphique |
| Chargement du modèle | 0,6 s |
| Temps de réponse médian | 0,15 s |
| 9 réponses sur 10 en moins de | 0,33 s |
| Débit | 96 mots/s |
| Mémoire maximale | 1,3 Go |
| Erreurs (délai, arrêt) | 0 |

Ces temps couvrent une réponse complète, pas seulement l'arrivée du premier mot.

Nouveau dans la v1.7 : du code, du raisonnement et de l'écriture en progrès, une sécurité renforcée, des réponses vérifiées avant d'être affichées, et la compréhension de « le 2e » ou « plus court » après un brouillon.

### Ce qu'il fait bien, et ce qu'il ne fait pas

Pioupiou est bon sur ce qui fait le travail de bureau. Il comprend et oriente les demandes, extrait et trie l'information, corrige l'orthographe en français et en anglais, met en forme les documents, rédige des lettres à enregistrer en PDF, cherche sur le web avec ses sources et repère l'hameçonnage.

Ce n'est **pas** un chatbot généraliste. Il ne sait que ce qu'on lui a appris : la conversation libre, les longs textes créatifs et le code sont ses points faibles. Pour ces tâches, Ricuicui vous laisse passer à un modèle `.gguf` local sur votre carte graphique ou à une IA en ligne. Vous choisissez tâche par tâche, et rien ne quitte votre machine sans votre décision.

### La confidentialité dès la conception

- L'IA tourne en local. Pioupiou ne demande ni compte ni clé d'API.
- Les cookies sont gardés seulement pour les sites que vous autorisez, chiffrés, et jamais envoyés à l'IA.
- L'application ne contacte qu'une courte liste publiée : les sites que vous ouvrez, les IA en ligne et les serveurs MCP que vous choisissez de brancher, et ricuicui.com pour la licence et les mises à jour. La [page architecture](https://ricuicui.com/architecture) montre exactement ce qui reste chez vous et ce qui sort.

### L'essayer

L'application et Pioupiou sont gratuits. Pro (12,90 € par an) ajoute le serveur local sur carte graphique, et certaines graines viennent avec Pro ou l'édition Ingénieur. Le script d'installation reconnaît votre système et votre puce, vérifie l'empreinte SHA-256 du paquet publiée sur ricuicui.com, puis installe Ricuicui dans votre dossier personnel, sans droits d'administrateur.

**macOS** (Terminal)
```bash
curl -fsSL https://ricuicui.com/installer.sh | sh
```

**Windows 10 et 11** (PowerShell)
```powershell
irm https://ricuicui.com/installer.ps1 | iex
```

Ou téléchargez-le sur [ricuicui.com](https://ricuicui.com/).

Si vous l'essayez, dites-moi quelles tâches Pioupiou réussit et lesquelles il rate : c'est comme ça que la prochaine version s'entraîne.

---

## In English

Most "local AI" setups start with a graphics card. You download a few gigabytes of model weights, start a server, wire it to a chat window, and hope the office laptop has enough VRAM.

We wanted the opposite for [Ricuicui](https://ricuicui.com/en/): an AI workspace for professionals that is **free, runs fully on your machine, and works on any Mac or Windows PC, including the ones with no discrete GPU**.

This post explains what Ricuicui is, how its built-in model Pioupiou JEPA v1.7 manages without a GPU, and where it still falls short.

### What Ricuicui is

Ricuicui is a single desktop app, written in Rust, for macOS 11+ (Apple Silicon and Intel) and Windows 10 and 11. It has three parts:

**1. A browser with a built-in AI.**
The AI reads the page, clicks and fills in forms while you watch. Anything that commits you (submitting, sending, paying) waits for your approval. Pages are rendered by our own Rust engine, Cotcotcodet, with JavaScript isolated and trackers blocked.

**2. Small business apps, called "seeds".**
Rather than five separate tools, Ricuicui ships small, focused apps that live next to the browser and that the AI can drive:
- a spreadsheet, quotes, notes, e-mail and encrypted messages;
- a database, statistics, forecasting and automatic prediction on a CSV;
- a scraper, a crawler for your own sites and a technical log.

You ask in plain language and Pioupiou opens the right seed, fills it in and hands you the result.

**3. Your models.**
Pioupiou is built in and runs on the processor. You can also plug in your own models: any `.gguf` file through the built-in llama.cpp server on your graphics card (no Ollama or LM Studio needed; this server comes with Pro, €12.90 a year), or an online AI such as Claude, GPT or Mistral with your own key, stored in the system keychain. MCP servers add new tools to whichever model you use.

### Why a JEPA model and not another small LLM

An LLM predicts the next token, so it reruns its entire network for every token it writes. That loop is the reason local LLMs want a GPU.

Pioupiou follows the **Joint Embedding Predictive Architecture** (JEPA) proposed by Yann LeCun. It predicts the *meaning* of what comes next, not the next word:

1. The request is encoded **once** into a meaning vector.
2. The model picks among the actions it knows: open a page, translate, compute, fill a letter template, drive a seed and so on.
3. When it has to write, the predictor chooses the next sentence in meaning space, not token by token.

Without a token-by-token loop, a plain CPU is enough.

### Pioupiou v1.7 in numbers

Measured on 3 December 2026 on a 16 GB Mac mini (Apple M6), **with the network cut off** in a sandbox, over 425 tasks:

| | Pioupiou JEPA v1.7 |
|---|---|
| Runs on | CPU only, no graphics card |
| Model load time | 0.6 s |
| Median response time | 0.15 s |
| 90th percentile | 0.33 s |
| Throughput | 96 words/s |
| Peak memory | 1.3 GB |
| Errors (timeouts, crashes) | 0 |

These times cover a full answer, not just the time to the first token.

New in v1.7: better code, reasoning and writing, stronger security checks, answers verified before they are shown, and follow-ups such as "the 2nd one" or "shorter" after a draft.

### What it does well, and what it doesn't

Pioupiou is good at what office work is made of. It understands and routes requests, extracts and sorts information, corrects French and English spelling, formats documents, writes letters you can save as PDF, searches the web with sources and spots phishing.

It is **not** a general chatbot. It only knows what it was taught, so free-form conversation, long creative writing and code are where it is weakest. For those, Ricuicui lets you switch to a local `.gguf` model on your graphics card or to an online AI. You choose per task, and nothing leaves your machine unless you decide it should.

### Privacy by design

- The AI runs locally. There is no account and no API key for Pioupiou.
- Cookies are kept only for sites you allow, encrypted, and never sent to the AI.
- The app contacts a short, published list of hosts: the websites you open, the online AIs and MCP servers you choose to plug in, and ricuicui.com for licences and updates. The [architecture page](https://ricuicui.com/en/architecture) shows exactly what stays and what goes out.

### Try it

The app and Pioupiou are free. Pro (€12.90 a year) adds the local GPU server, and some seeds come with Pro or the Engineer edition. The install script detects your system and chip, checks the package's SHA-256 against the one published on ricuicui.com, and installs into your home folder with no admin rights.

**macOS** (Terminal)
```bash
curl -fsSL https://ricuicui.com/installer.sh | sh
```

**Windows 10 and 11** (PowerShell)
```powershell
irm https://ricuicui.com/installer.ps1 | iex
```

Or download it from [ricuicui.com](https://ricuicui.com/en/).

If you try it, I would like to hear which tasks Pioupiou gets right and which ones it misses. That is how the next version gets trained.
