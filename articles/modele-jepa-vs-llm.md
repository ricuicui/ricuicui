# Modèle JEPA vs LLM : Pioupiou v1.7 sur le processeur face à Qwen3 4B et Gemma 4 12B sur la carte graphique
*JEPA model vs. local LLMs: Pioupiou v1.7 on the CPU against Qwen3 4B and Gemma 4 12B on the GPU*

[Français](#en-français) · [English](#in-english)

## En français

**En bref** — Sur le même Mac mini de 16 Go, nous avons comparé Pioupiou JEPA v1.7, un petit modèle qui tourne sur le seul processeur, à deux LLM locaux sur la carte graphique, Qwen3 4B et Gemma 4 12B, sur 16 tests communs. Pour comprendre une demande de bureau, relever des informations ou calculer, Pioupiou est devant, et des centaines à des milliers de fois plus rapide. Pour traduire, résumer, écrire librement, raisonner ou dire « je ne sais pas », les LLM restent nettement devant. Voici les deux côtés, chiffres à l'appui.

### Pourquoi ce test

Aujourd'hui, l'IA en local veut presque toujours dire un grand modèle de langue (LLM) et une carte graphique. Un LLM prédit le *mot* suivant et refait tout son calcul, sur des milliards de paramètres, à chaque mot lu ou écrit. L'idée JEPA (*Joint Embedding Predictive Architecture*, proposée par [Yann LeCun](https://openreview.net/forum?id=BZ5a1r-kVsf)) prend un autre chemin : le modèle apprend à représenter le *sens* d'une phrase par une courte liste de nombres, et à prédire le sens de ce qui vient ensuite, sans passer par les mots. Pioupiou JEPA est un petit modèle construit sur cette idée, écrit en Rust, intégré à [Ricuicui](https://ricuicui.com). Nous voulions savoir ce qu'il apporte sur un ordinateur ordinaire, et ce qu'il n'apporte pas.

### Le dispositif

- **Machine** : Mac mini, puce Apple M6, 16 Go de mémoire unifiée.
- **Pioupiou JEPA v1.7** : processeur seul, sans carte graphique. Mesuré le 3 décembre 2026.
- **[Qwen3 4B](https://huggingface.co/Qwen/Qwen3-4B)** (Q4_K_M) et **[Gemma 4 12B](https://ai.google.dev/gemma)** (instruct QAT, UD-Q4_K_XL) dans [llama.cpp](https://github.com/ggml-org/llama.cpp) : toutes les couches sur la carte graphique, température 0, réflexion coupée, une demande à la fois, même consigne pour tous. Leurs réponses ont été enregistrées en novembre 2026 sur la même machine et n'ont pas été refaites pour la v1.7.
- **Tâches** : 18 404 au total. Pioupiou passe jusqu'à 500 tâches par test ; les LLM, plus lents, une partie de ces tâches (de 92 à 300 selon le test). Tirées par un programme, jamais choisies à la main.
- **Notation** : la mesure habituelle de la recherche pour chaque test (exactitude, chrF++, ROUGE-L, F1, IFEval strict). Une abstention compte comme une erreur. Intervalles de confiance à 95 % et significativité par tirages au hasard (1 000 tirages, comparaison appariée).

### L'essentiel

| Test | Pioupiou JEPA v1.7 | Qwen3 4B | Gemma 4 12B |
|---|---:|---:|---:|
| Demandes de Ricuicui comprises | **97,8** | 59,0 | 92,0 |
| Intentions d'assistant vocal, anglais (MASSIVE) | **82,6** | 58,7 | 78,7 |
| Intentions d'assistant vocal, français (MASSIVE) | **83,2** | 59,2 | 79,6 (écart non significatif) |
| Noms de personnes, lieux, organisations (CoNLL, F1) | **78,0** | 38,9 | 63,9 |
| Montants et dates relevés (F1) | **96,8** | 12,6 | 57,6 |
| Calculs et dates | **100,0** | 55,0 | 69,0 |
| Traduire de l'actualité (WMT14, chrF++) | 53,9 | 59,1 | **65,0** |
| Traduire des textes variés (FLORES, chrF++) | 57,3 | 61,8 | **68,8** |
| Écrire un courrier | 32,3 | 67,3 | **76,7** |
| Résumer un article (XSum, ROUGE-L) | 9,1 | 16,9 | **18,5** |
| Résumer une page de service public (ROUGE-L) | 20,1 | 24,0 | **24,4** |
| Problèmes de calcul en phrases (GSM8K) | 13,6 | 93,0 | **97,0** |
| Respecter des consignes de forme (IFEval strict) | 12,7 | 75,0 | **80,4** |
| Dire « je ne sais pas » quand il faut | 66,0 | 79,0 | **93,0** |

Sauf mention, les écarts sont significatifs (p < 0,05).

### Là où le modèle JEPA gagne

**Comprendre une demande.** Sur les demandes de bureau de Ricuicui, il en comprend 97,8 %, contre 92,0 % pour Gemma et 59,0 % pour Qwen3, alors que les LLM reçoivent la liste complète des tâches avec un exemple pour chacune. Sur les tests publics d'assistant vocal, il est devant en anglais et à égalité en français. Il calcule une fois le sens de la demande, puis choisit parmi les tâches qu'il connaît.

**Relever des informations.** 78,0 de F1 sur les noms de personnes, de lieux et d'organisations, contre 63,9 pour Gemma ; 96,8 sur les montants et les dates, contre 57,6.

**Calculer.** Sur 100 calculs tirés au hasard (« 15 % de 860 € », « quel jour tombe le 14 juillet 2031 »), il en réussit 100, Gemma 69 et Qwen3 55. Il calcule le résultat au lieu de l'écrire chiffre par chiffre.

Réserve : sur les tests d'intentions et de noms, Pioupiou a d'abord appris sur des exemples, alors que les LLM n'ont eu que la consigne. Ce n'est pas un duel à armes égales. C'est aussi l'intérêt : un petit modèle local apprend une tâche de ce genre en quelques minutes, puis la fait en une fraction de milliseconde.

### Là où il perd

Il traduit, résume et écrit les courriers moins bien que les deux LLM. Il raisonne mal en plusieurs étapes : 13,6 aux problèmes de calcul en phrases, contre plus de 90 pour les LLM. Il respecte mal les consignes de forme libres (12,7 contre 75 à 80).

Et il dit moins bien « je ne sais pas » : 66 pièges évités sur 100, contre 79 pour Qwen3 et 93 pour Gemma. La v1.5 les évitait tous, en s'abstenant dès qu'une demande ne ressemblait à aucune de ses tâches ; la v1.7 recule nettement sur ce point.

### La vitesse, sans carte graphique

Temps par tâche, médiane / 95 % en dessous, en millisecondes :

| Type de tâche | Pioupiou JEPA v1.7 | Qwen3 4B | Gemma 4 12B |
|---|---:|---:|---:|
| Comprendre une demande | **< 0,1 / 0,2** | 160 / 289 | 493 / 659 |
| Relever des informations | **1,3 / 4,7** | 897 / 1 954 | 2 001 / 3 540 |
| Calculer et dater | **1,5 / 122** | 2 721 / 7 673 | 13 760 / 21 670 |
| Écrire un courrier | **2,8 / 154** | 4 187 / 13 076 | 9 660 / 22 091 |
| Traduire | **8,3 / 17** | 855 / 1 840 | 2 266 / 4 777 |
| Résumer | **12,5 / 27** | 2 310 / 4 446 | 6 167 / 12 282 |
| Honnêteté | **142 / 145** | 2 685 / 4 885 | 4 201 / 11 405 |
| Consignes de forme | **149 / 170** | 5 387 / 15 097 | 16 237 / 45 171 |

Pioupiou est de 19 fois (honnêteté) à plus de 3 000 fois (comprendre une demande) plus rapide que le plus rapide des deux LLM. La raison tient à la quantité de calcul : pour chaque jeton lu ou écrit, Gemma fait passer le texte par ses 11,9 milliards de paramètres ; Pioupiou calcule le sens d'une phrase une fois, avec de petites couches. Sur un autre banc du même jour, réseau coupé, il se charge en 0,6 s et utilise au plus 1,3 Go de mémoire vive. La carte graphique reste libre.

### Au-delà du duel : les tests où il est seul

Pioupiou a aussi passé 33 tests publics sans les LLM. Il est bon sur la classification apprise (banque, assistant, avis de films, langue, spam : de 73 à 99). Il fait 0 ou presque en culture générale (MMLU, ARC, TruthfulQA), en bon sens (HellaSwag, COPA, SWAG), pour deviner un mot et en code (HumanEval, MBPP, en Rust, Python, JavaScript et PHP). Pour la planification, il utilise un programme exact, ni appris ni JEPA : tous ses plans sont valides, mais 47,6 % seulement sont identiques au plan de référence.

### Ce que ces chiffres ne disent pas

- **C'est un spécialiste, pas un modèle généraliste.** Les LLM savent répondre à presque tout.
- **Les LLM n'ont pas été refaits.** Leurs réponses datent de novembre 2026 et portent sur une partie des tâches de Pioupiou ; les comparaisons de significativité se font sur les tâches communes.
- **Plusieurs tests viennent de nous** (demandes de Ricuicui, montants et dates, calculs, courriers). Ils sont tirés automatiquement, mais ressemblent à ce que le modèle a appris. Un test de traduction de Ricuicui, biaisé en sa faveur (références tirées de sa propre mémoire), n'est pas montré ici.
- **Tout n'est pas JEPA.** Certaines tâches passent par des programmes classiques (calcul exact, planification).
- **Les temps des LLM dépendent de la machine.** Une carte graphique plus puissante réduirait l'écart, sans le combler.

### Conclusion

Sur le terrain pour lequel il est fait (comprendre une demande, relever des informations, calculer), un petit modèle JEPA sur le seul processeur fait mieux que des LLM de 4 et 12 milliards de paramètres sur la carte graphique, et des centaines à des milliers de fois plus vite. Ce n'est pas un LLM en plus petit : il prédit le sens, pas le mot suivant. Il lui reste à apprendre à traduire, à résumer, à raisonner et à savoir s'abstenir, et les tests le disent sans détour. Pour un assistant local, rapide, privé et qui tourne sur n'importe quel ordinateur, c'est une vraie alternative.

### Sources

- Yann LeCun, *A Path Towards Autonomous Machine Intelligence* (2022) : https://openreview.net/forum?id=BZ5a1r-kVsf
- Assran et al., *Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture* (I-JEPA, 2023) : https://arxiv.org/abs/2301.08243
- llama.cpp : https://github.com/ggml-org/llama.cpp
- Qwen3 4B : https://huggingface.co/Qwen/Qwen3-4B
- Gemma : https://ai.google.dev/gemma

---

## In English

**TL;DR:** On the same 16 GB Mac mini, we compared Pioupiou JEPA v1.7, a small model running on the CPU only, with two local LLMs on the GPU, Qwen3 4B and Gemma 4 12B, across 16 shared tests. At understanding office requests, extracting information and calculating, Pioupiou is ahead and hundreds to thousands of times faster. At translating, summarising, free writing, reasoning and saying "I don't know", the LLMs are still clearly ahead. Here are both sides, with the numbers.

### Why this test

Local AI today almost always means a large language model (LLM) and a graphics card. An LLM predicts the next *word* and reruns its whole network, billions of parameters, for every token it reads or writes. The JEPA idea (*Joint Embedding Predictive Architecture*, proposed by [Yann LeCun](https://openreview.net/forum?id=BZ5a1r-kVsf)) takes another path: the model learns to represent the *meaning* of a sentence as a short list of numbers and to predict the meaning of what comes next, without going through words. Pioupiou JEPA is a small model built on that idea, written in Rust and built into [Ricuicui](https://ricuicui.com/en/). We wanted to know what it brings to an ordinary computer, and what it doesn't.

### The setup

- **Machine:** Mac mini, Apple M6, 16 GB of unified memory.
- **Pioupiou JEPA v1.7:** CPU only, no graphics card. Measured on 3 December 2026.
- **[Qwen3 4B](https://huggingface.co/Qwen/Qwen3-4B)** (Q4_K_M) and **[Gemma 4 12B](https://ai.google.dev/gemma)** (instruct QAT, UD-Q4_K_XL) in [llama.cpp](https://github.com/ggml-org/llama.cpp): all layers on the GPU, temperature 0, thinking off, one request at a time, same instructions for all. Their answers were recorded in November 2026 on the same machine and were not rerun for v1.7.
- **Tasks:** 18,404 in total. Pioupiou takes up to 500 tasks per test; the slower LLMs take a subset of them (92 to 300 depending on the test). Drawn by a program, never picked by hand.
- **Scoring:** the usual research metric for each test (accuracy, chrF++, ROUGE-L, F1, strict IFEval). An abstention counts as a mistake. 95% confidence intervals and significance from 1,000 paired bootstrap resamples.

### At a glance

| Test | Pioupiou JEPA v1.7 | Qwen3 4B | Gemma 4 12B |
|---|---:|---:|---:|
| Ricuicui requests understood | **97.8** | 59.0 | 92.0 |
| Voice-assistant intents, English (MASSIVE) | **82.6** | 58.7 | 78.7 |
| Voice-assistant intents, French (MASSIVE) | **83.2** | 59.2 | 79.6 (gap not significant) |
| People, places, organisations (CoNLL, F1) | **78.0** | 38.9 | 63.9 |
| Amounts and dates extracted (F1) | **96.8** | 12.6 | 57.6 |
| Calculations and dates | **100.0** | 55.0 | 69.0 |
| Translating news (WMT14, chrF++) | 53.9 | 59.1 | **65.0** |
| Translating varied texts (FLORES, chrF++) | 57.3 | 61.8 | **68.8** |
| Writing a letter | 32.3 | 67.3 | **76.7** |
| Summarising a news article (XSum, ROUGE-L) | 9.1 | 16.9 | **18.5** |
| Summarising a public-service page (ROUGE-L) | 20.1 | 24.0 | **24.4** |
| Maths word problems (GSM8K) | 13.6 | 93.0 | **97.0** |
| Following format instructions (strict IFEval) | 12.7 | 75.0 | **80.4** |
| Saying "I don't know" when it should | 66.0 | 79.0 | **93.0** |

Unless noted, the gaps are significant (p < 0.05).

### Where the small model wins

**Understanding a request.** It understands 97.8% of Ricuicui's office requests, against 92.0% for Gemma and 59.0% for Qwen3, even though the LLMs get the full task list with an example for each. On the public voice-assistant tests it is ahead in English and level in French. It encodes the meaning of the request once, then picks among the tasks it knows.

**Extracting information.** 78.0 F1 on people, places and organisations, against 63.9 for Gemma; 96.8 on amounts and dates, against 57.6.

**Calculating.** On 100 random calculations ("15% of €860", "what day is 14 July 2031?"), it gets 100, Gemma 69 and Qwen3 55. It computes the answer instead of writing it digit by digit.

Fairness note: on the intent and entity tests, Pioupiou first learned from examples, while the LLMs only got instructions. That is a real advantage. It is also the point: a small local model learns such a task in a few minutes, then runs it in a fraction of a millisecond.

### Where it loses

It translates, summarises and writes letters less well than both LLMs. It is poor at multi-step reasoning: 13.6 on maths word problems, against over 90 for the LLMs. It handles free-form format instructions poorly (12.7 against 75 to 80).

And it is worse at saying "I don't know": it avoids 66 traps out of 100, against 79 for Qwen3 and 93 for Gemma. v1.5 avoided all of them by abstaining whenever a request looked like none of its tasks; v1.7 clearly falls back on this point.

### Speed, with no graphics card

Time per task, median / 95th percentile, in milliseconds:

| Task family | Pioupiou JEPA v1.7 | Qwen3 4B | Gemma 4 12B |
|---|---:|---:|---:|
| Understanding a request | **< 0.1 / 0.2** | 160 / 289 | 493 / 659 |
| Extracting information | **1.3 / 4.7** | 897 / 1,954 | 2,001 / 3,540 |
| Calculating and dating | **1.5 / 122** | 2,721 / 7,673 | 13,760 / 21,670 |
| Writing a letter | **2.8 / 154** | 4,187 / 13,076 | 9,660 / 22,091 |
| Translating | **8.3 / 17** | 855 / 1,840 | 2,266 / 4,777 |
| Summarising | **12.5 / 27** | 2,310 / 4,446 | 6,167 / 12,282 |
| Honesty | **142 / 145** | 2,685 / 4,885 | 4,201 / 11,405 |
| Format instructions | **149 / 170** | 5,387 / 15,097 | 16,237 / 45,171 |

Pioupiou is 19 times (honesty) to more than 3,000 times (understanding a request) faster than the faster of the two LLMs. The reason is the amount of computation: for each token it reads or writes, Gemma runs the text through its 11.9 billion parameters, while Pioupiou encodes the meaning of a sentence once, with small layers. On another bench the same day, with the network cut off, it loads in 0.6 s and uses at most 1.3 GB of RAM. The GPU stays free.

### Beyond the duel: the tests it took alone

Pioupiou also took 33 public tests without the LLMs. It does well on learned classification (banking, assistant, film reviews, language, spam: 73 to 99). It scores 0 or close to it on general knowledge (MMLU, ARC, TruthfulQA), common sense (HellaSwag, COPA, SWAG), guessing a word and code (HumanEval, MBPP, in Rust, Python, JavaScript and PHP). For planning, it uses an exact program, neither learned nor JEPA: all its plans are valid, but only 47.6% are identical to the reference plan.

### Limits of this comparison

- **It is a specialist, not a general-purpose model.** LLMs can answer almost anything.
- **The LLMs were not rerun.** Their answers date from November 2026 and cover a subset of Pioupiou's tasks; significance is computed on the shared tasks.
- **Several tests are ours** (Ricuicui requests, amounts and dates, calculations, letters). They are drawn automatically, but they resemble what the model learned. A Ricuicui translation test that is biased in its favour (references taken from its own memory) is not shown here.
- **Not everything is JEPA.** Some tasks go through classic programs (exact calculation, planning).
- **LLM timings depend on hardware.** A bigger GPU would narrow the gap, but not close it.

### Conclusion

On the ground it was built for (understanding requests, extracting information, calculating), a small JEPA model on the CPU alone does better than 4- and 12-billion-parameter LLMs on the GPU, and hundreds to thousands of times faster. It is not a smaller LLM: it predicts meaning, not the next word. It still has to learn to translate, summarise, reason and know when to abstain, and the tests say so plainly. For a local assistant that is fast, private and runs on any computer, it is a real alternative.

### Sources

- Yann LeCun, *A Path Towards Autonomous Machine Intelligence* (2022): https://openreview.net/forum?id=BZ5a1r-kVsf
- Assran et al., *Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture* (I-JEPA, 2023): https://arxiv.org/abs/2301.08243
- llama.cpp: https://github.com/ggml-org/llama.cpp
- Qwen3 4B: https://huggingface.co/Qwen/Qwen3-4B
- Gemma: https://ai.google.dev/gemma
