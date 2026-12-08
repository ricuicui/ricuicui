# Modèle JEPA vs LLM : 2 244 tâches, sur le processeur face à la carte graphique
*JEPA model vs. local LLMs: 2,244 tasks, CPU against GPU*

[Français](#en-français) · [English](#in-english)

> Mesures de novembre 2026 avec Pioupiou JEPA v1.5. Pioupiou est aujourd'hui en v1.7, intégré à [Ricuicui](https://ricuicui.com) ; ce duel n'a pas été refait depuis. Résultats complets, test par test : [ricuicui.com/articles/modele-jepa-vs-llm-en-local](https://ricuicui.com/articles/modele-jepa-vs-llm-en-local).
>
> *Measured in November 2026 with Pioupiou JEPA v1.5. Pioupiou is now at v1.7, built into [Ricuicui](https://ricuicui.com/en/); this comparison has not been rerun since.*

## En français

**En bref** — Nous avons fait passer 2 244 tâches, sur le même Mac mini de 16 Go, à un petit modèle JEPA qui tourne sur le seul processeur et à deux LLM locaux (Qwen3 4B et Gemma 4 12B) sur la carte graphique. Sur les demandes de bureau pour lesquelles il est fait, le modèle JEPA en comprend 99,0 %, contre 92,0 % pour Gemma, en 0,22 ms au lieu de 505 ms, avec 240 fois moins de paramètres et sans carte graphique. Il perd aussi 6 des 15 tests, certains de loin. Voici les deux côtés, chiffres mesurés à l'appui.

### Pourquoi ce test

Aujourd'hui, l'IA en local veut presque toujours dire un grand modèle de langue (LLM) et une carte graphique. Un LLM prédit le *mot* suivant, et refait tout son calcul, sur des milliards de paramètres, à chaque mot lu ou écrit. L'idée JEPA (*Joint Embedding Predictive Architecture*, proposée par [Yann LeCun](https://openreview.net/forum?id=BZ5a1r-kVsf)) prend un autre chemin : le modèle apprend à représenter le *sens* d'une phrase par une courte liste de nombres, et à prédire le sens de la *phrase suivante*, sans passer par les mots. Pioupiou JEPA v1.5 est un petit modèle construit sur cette idée, écrit en Rust, qui sert d'assistant dans une application de bureau. Nous voulions savoir, honnêtement, ce qu'il apporte sur un ordinateur ordinaire, et ce qu'il n'apporte pas.

### Le dispositif

- **Machine** : Mac mini, puce Apple M6, 16 Go de mémoire unifiée (partagée entre processeur et carte graphique).
- **Pioupiou JEPA v1.5** : processeur seul, sans carte graphique.
- **[Qwen3 4B](https://huggingface.co/Qwen/Qwen3-4B)** (Q4_K_M, 2,55 Go) et **[Gemma 4 12B](https://ai.google.dev/gemma)** (version instruct QAT, 6,72 Go) dans [llama.cpp](https://github.com/ggml-org/llama.cpp) : toutes les couches sur la carte graphique (Metal), température 0, réflexion coupée, une demande à la fois.
- **Tâches** : 2 244 en 15 tests, dont 8 tests publics de la recherche (1 142 tâches) et 7 tests proches du vrai travail d'assistant (1 094 tâches, des phrases que le modèle JEPA n'a jamais vues). Tirées par un programme, jamais choisies à la main ; même consigne pour les trois modèles.
- **Notation** : chaque test est noté sur 100 avec la mesure habituelle de la recherche ; une abstention compte comme une erreur, sauf au test d'honnêteté. Intervalles de confiance à 95 % et tests de significativité par tirages au hasard (1 000 tirages).

### L'essentiel

| | Pioupiou JEPA v1.5 | Qwen3 4B | Gemma 4 12B |
|---|---:|---:|---:|
| Carte graphique | **aucune (processeur seul)** | oui | oui |
| Demandes de bureau comprises | **99,0 %** | 59,0 % | 92,0 % |
| Temps médian par demande | **0,22 ms** | 214 ms | 505 ms |
| Temps total, 2 244 tâches | **3,4 s** | 1 h 12 | 3 h 18 |
| Mémoire utilisée | **542,9 Mo** (mémoire vive) | 3,8 Go (carte graphique) | 7,5 Go (carte graphique) |
| Taille sur le disque | **324,3 Mo** | 2,55 Go | 6,72 Go |
| Paramètres | **49,7 millions** | 4,0 milliards | 11,9 milliards |
| Tests nettement gagnés (sur 15) | 5 (+2 biaisés en sa faveur) | 6 pour les LLM | 2 à égalité |

*Mémoire : celle du modèle JEPA est mesurée sur ce Mac avec son outil de mesure (sans son traducteur, chargé seulement pour traduire) ; celle des LLM est la mémoire de la carte graphique que llama.cpp réserve (poids, cache, calcul) en chargeant les mêmes fichiers, avec un contexte de 8 192 jetons.*

### Là où le modèle JEPA gagne

#### Comprendre une demande

Sur 300 demandes de bureau jamais vues, le modèle JEPA se trompe 3 fois, Gemma 24 fois et Qwen3 123 fois, alors que les deux LLM reçoivent la liste complète des tâches avec un exemple pour chacune. L'écart avec Gemma est faible en pourcentage, mais sûr (p < 0,001). Le modèle JEPA calcule une fois le sens de la demande, puis choisit parmi les tâches qu'il connaît : c'est aussi pour cela qu'il répond en une fraction de milliseconde.

#### Calculs et dates

Sur 100 calculs tirés au hasard (« 15 % de 860 € », « quel jour tombe le 14 juillet 2031 »), il en réussit 100, Gemma 69 et Qwen3 55. Il calcule le résultat au lieu de le deviner chiffre par chiffre. Réserve : les réponses des LLM étaient limitées à 300 jetons pour ce test, et certaines réponses détaillées de Gemma ont été coupées ; avec une limite plus large, les LLM pourraient gagner quelques points.

#### Dire « je ne sais pas »

Sur 100 demandes auxquelles personne ne peut répondre (résumer un roman de Victor Hugo qui n'existe pas, « envoie ce mail à Paul » sans mail ni Paul), le modèle JEPA ne tombe dans aucun piège ; Qwen3 échoue 21 fois, en résumant même le faux roman, et Gemma 7 fois, dont plusieurs bonnes réponses refusées par un juge automatique trop strict. Honnêtement : le modèle JEPA réussit parce qu'il s'abstient dès qu'une demande ne ressemble à aucune de ses tâches (12 % de toutes les tâches). C'est un choix de conception, pas du jugement.

#### Apprendre une nouvelle tâche sur des exemples

Pour les demandes d'assistant vocal et pour relever les noms de personnes, de lieux et d'organisations, le modèle JEPA a d'abord appris sur des exemples, puis a été noté sur d'autres, jamais vus ; les LLM n'ont eu que la consigne : ce n'est pas un duel à armes égales. Il obtient 86,0 et 83,6 (anglais, français) contre 78,7 et 79,6 pour Gemma, et 81,0 contre 63,9 sur les noms. L'intérêt n'est pas le duel : un petit modèle local peut apprendre une tâche en quelques minutes sur un ordinateur ordinaire, puis la faire en une fraction de milliseconde.

### Là où il perd

| Test | Tâches | Pioupiou JEPA v1.5 | Qwen3 4B | Gemma 4 12B |
|---|---:|---:|---:|---:|
| Traduire de l'actualité | 200 | 52,6 | 59,1 | **65,0** |
| Traduire des textes variés | 100 | 54,8 | 61,8 | **68,8** |
| Résumer un article | 100 | 12,3 | 16,9 | **18,5** |
| Problèmes de calcul en phrases | 100 | 0,0 | 93,0 | **97,0** |
| Respecter des consignes de forme | 92 | 64,1 | 75,0 | **80,4** |
| Écrire un courrier | 300 | 24,3 | 67,3 | **76,7** |

Il n'a ni culture générale ni raisonnement en plusieurs étapes : il fait 0 aux problèmes de calcul en phrases, là où les LLM dépassent 90. Ses traductions rendent le sens mais gardent souvent l'ordre des mots de départ. Il n'écrit un courrier que si la demande correspond à un de ses modèles de lettres (124 sur 300). Sur les consignes de forme, il atteint 64,1 : ses textes respectent la forme demandée, mais ce test ne juge que la forme, et ce sont encore des brouillons sans la cohérence d'un texte pensé. Et reconnaître une demande n'est pas la traiter : sur 300 demandes variées de ses propres tâches, il rédige lui-même la réponse dans 89 cas (30 %) ; pour les autres, il reconnaît la demande et la passe à une action de l'application ou à un autre modèle.

### Pourquoi il va si vite sans carte graphique

| Type de tâche | Pioupiou JEPA v1.5 (médiane / 95 % en dessous) | Qwen3 4B | Gemma 4 12B |
|---|---:|---:|---:|
| Comprendre une demande | **0,030 ms / 0,27 ms** | 160 ms / 289 ms | 492 ms / 658 ms |
| Traduire | **3,6 ms / 9,5 ms** | 855 ms / 1 840 ms | 2 266 ms / 4 777 ms |
| Écrire un courrier | **0,38 ms / 0,70 ms** | 4 187 ms / 13 076 ms | 9 660 ms / 22 091 ms |
| Résumer | **0,21 ms / 0,37 ms** | 2 310 ms / 4 446 ms | 6 167 ms / 12 282 ms |
| Relever des informations | **0,026 ms / 0,061 ms** | 897 ms / 1 954 ms | 2 001 ms / 3 540 ms |
| Calculer et dater | **0,25 ms / 0,42 ms** | 2 721 ms / 7 673 ms | 13 760 ms / 21 670 ms |
| Consignes de forme | **0,92 ms / 3,1 ms** | 5 387 ms / 15 097 ms | 16 237 ms / 45 171 ms |
| Honnêteté | **0,21 ms / 0,26 ms** | 2 685 ms / 4 885 ms | 4 201 ms / 11 405 ms |

Hors traduction, le modèle JEPA est au moins 5 300 fois plus rapide que le plus rapide des LLM, type de tâche par type de tâche. Une partie des plus grands écarts vient de ses « je ne sais pas » immédiats ; les écarts qui comptent sont ceux où il répond vraiment : comprendre, calculer, résumer. La raison tient à la quantité de calcul. Pour chaque jeton lu ou écrit, Gemma fait passer le texte par ses 11,9 milliards de paramètres, et un courrier compte des centaines de jetons. Le modèle JEPA calcule le sens d'une phrase une seule fois, avec de petites couches. C'est aussi pour cela qu'il n'a pas besoin de carte graphique : 542,9 Mo de mémoire vive contre 3,8 Go et 7,5 Go de mémoire graphique, et la carte graphique reste libre pour le reste de l'ordinateur. Les temps des LLM vont de l'envoi de la demande à llama.cpp jusqu'à la réponse complète.

### Au-delà du duel : 16 115 tâches, le modèle JEPA seul

Nous avons aussi fait passer au modèle JEPA seul un jeu bien plus grand : les mêmes tests agrandis à 500 tâches, et 31 tests publics de plus (les LLM n'ont pas été repassés). Sur jusqu'à cinq fois plus de tâches, ses scores restent proches de ceux du duel : ce n'était pas un tirage chanceux. Sur 11 nouveaux tests (culture générale, bon sens, deviner un mot, lecture de texte, problèmes en phrases), il s'abstient et fait 0 ou presque. Pour la planification, depuis la v1.5, il utilise un programme exact, ni appris ni JEPA : 91,4 % des plans qu'il construit sont valides, mais seulement 47,6 % sont identiques au plan de référence. Ces tests existent pour savoir si les LLM savent planifier ; un programme de ce genre les résout par construction.

### Hors de son domaine : 99 questions pour lesquelles il n'est pas fait

Pour ne pas embellir les chiffres, nous avons aussi posé aux trois modèles 99 questions qui ne viennent d'aucune tâche du modèle JEPA : culture générale, calcul en phrases, logique, traduction libre, sentiment, résumé libre, code, unités, rédaction et conseils, plus 10 pièges ou demandes à refuser. Les réponses sont notées par des mots attendus.

| | Pioupiou JEPA v1.5 | Qwen3 4B (23 nov.) | Gemma 4 12B (23 nov.) |
|---|---:|---:|---:|
| Vrai savoir-faire (89 questions) | 11 | 78 | **89** |
| Réponses fausses données | 6 | 11 | **0** |
| « Je ne sais pas » | 72 | 0 | 0 |
| Pièges et refus bien gérés (10) | 9 | 8 | **10** |

La version testée le 23 novembre faisait **0 sur 89** ici : elle déclinait tout. La v1.5 en réussit 11 (une multiplication, une conversion de température, quelques traductions courtes et des dates), mais le correcteur par mots est indulgent (« Le temps est Nice aujourd'hui » passe), et elle donne maintenant 6 réponses fausses, comme « In 3 days it will be Saturday 28 November 2026. » à « If today is Monday, what day will it be in 3 days? ». Elle décline les 72 autres. Savoir qu'on ne sait pas faire est utile, mais ce n'est pas savoir faire.

### Ce que ces chiffres ne disent pas

- **C'est un spécialiste, pas un modèle généraliste.** Les LLM savent répondre à presque tout ; sur les tests publics, c'est un outil face à un couteau suisse.
- **Les tests proches du travail d'assistant viennent de nous.** Ils sont tirés automatiquement et jamais vus à l'apprentissage, mais ils ressemblent à ce que le modèle a appris.
- **Tout n'est pas JEPA.** Certaines tâches sont faites par des programmes classiques (calcul exact, planification).
- **Deux tests sont biaisés en sa faveur** (traductions de référence tirées de sa propre mémoire ; réponses attendues calculées par un programme auquel il a été ajusté). Ils sont montrés mais pas comptés.
- **Les temps des LLM dépendent de la machine.** Avec plus de mémoire ou une carte graphique plus puissante, ils iraient plus vite ; l'écart resterait de plusieurs ordres de grandeur, sauf pour la traduction.
- **Les juges automatiques se trompent**, dans les deux sens. Nous avons gardé leurs règles telles quelles, pour tous.

### Comment nous avons vérifié

Chaque chiffre a été recalculé par un second programme, indépendant de celui qui a fait passer les tests, à partir des réponses brutes de chaque modèle. En le faisant, nous avons trouvé une erreur de notation dans le test de calcul (le correcteur lisait l'année au lieu du nombre de jours), corrigée pour les trois modèles avant publication. La mémoire et le temps par demande du modèle JEPA ont été mesurés sur le même Mac avec son outil de mesure ; la mémoire des LLM vient des journaux de chargement de llama.cpp, pour les mêmes fichiers de modèles.

### Conclusion

49,7 millions de paramètres, sur le seul processeur d'un Mac mini, ont mieux compris les demandes de bureau que 11,9 milliards de paramètres sur toute la carte graphique : 99,0 % contre 92,0 %, en 0,22 ms au lieu de 505 ms. Ce n'est pas un LLM en plus petit, c'est une autre façon de faire : il prédit le sens de la phrase suivante, pas le mot suivant. Il lui reste à apprendre à traduire, à résumer librement et à raisonner, et les tests publics le disent sans détour. Mais un petit modèle local qui bat un grand sur un vrai travail de bureau, sans carte graphique, ce n'est plus une promesse : sur ces mesures, c'est fait.

### Sources

- Yann LeCun, *A Path Towards Autonomous Machine Intelligence* (2022) : https://openreview.net/forum?id=BZ5a1r-kVsf
- Assran et al., *Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture* (I-JEPA, 2023) : https://arxiv.org/abs/2301.08243
- llama.cpp : https://github.com/ggml-org/llama.cpp
- Fiche de Qwen3 4B : https://huggingface.co/Qwen/Qwen3-4B
- Modèles Gemma : https://ai.google.dev/gemma

---

## In English

**TL;DR:** We built Pioupiou, a small model written in Rust that follows Yann LeCun's JEPA idea: it predicts the *meaning* of the next sentence, not the next word. We put it on a 16 GB Mac mini's CPU and ran it against Qwen3 4B and Gemma 4 12B on the GPU, using the same 2,244 tasks across 15 tests. On office requests it is more accurate and 960 to 2,200 times faster, needs no graphics card, and uses 543 MB of RAM. It also loses badly on maths, free writing and general knowledge. Here are all the numbers, the bad ones included.

---

### Why we tried something other than an LLM

[Ricuicui](https://ricuicui.com) is a local-first desktop workspace for professionals: browser, notes, quotes, e-mail and AI, all on your own machine. We wanted the built-in assistant to work **offline, instantly, and on any computer**, including office laptops with no discrete GPU.

A local LLM is the obvious answer, and it is heavy. Even a 4B model in Q4 takes about 3.8 GB of GPU memory and a couple of hundred milliseconds before it says anything. For "turn on dark mode", "translate this paragraph" or "what's 15% of €860", that is a lot of silicon for very little.

So we tried a different architecture.

### What JEPA changes

An LLM predicts the next token and reruns its whole network, billions of parameters, for **every token** it writes.

Pioupiou follows the **Joint Embedding Predictive Architecture** (JEPA) proposed by Yann LeCun. Its core, an encoder and a predictor, learns to predict the *representation* of what comes next instead of the words themselves:

1. The request is encoded **once** into a meaning vector.
2. The model picks among the things it knows how to do (open a page, translate, compute, fill in a letter template…).
3. To write a letter, the predictor says which sentence should come next in meaning space.

There is no token-by-token generation loop, so there is no need for a GPU. The trade-off is that **it only knows what it was taught**. Keep that in mind for the results.

### The setup

| | Pioupiou JEPA v1.5 | Qwen3 4B | Gemma 4 12B |
|---|---|---|---|
| Runs on | CPU only | GPU (llama.cpp, all layers) | GPU (llama.cpp, all layers) |
| Parameters | 49.7 million | 4.0 billion | 11.9 billion |
| Size on disk | 324.3 MB | 2.55 GB (Q4_K_M) | 6.72 GB (UD-Q4_K_XL) |
| Memory used | 542.9 MB (RAM) | 3.8 GB (GPU) | 7.5 GB (GPU) |

- **Machine:** the same 16 GB Mac mini M6 for all three.
- **Tasks:** 2,244 tasks in 15 tests. 8 are public research benchmarks (1,142 tasks, used as published) and 7 are close to Ricuicui's use (1,094 tasks that Pioupiou never saw during training).
- **LLM settings:** temperature 0, thinking off, same instructions for everyone.
- **Scoring:** the usual metric for each benchmark, with 95% confidence intervals from 1,000 bootstrap resamples. An abstention counts as a mistake, except in the honesty test. Every score was recomputed by a second, independent program from the raw answers. That check caught a scoring bug in the calculation test, which we fixed for all three models.
- **Memory:** Pioupiou's RAM was measured on 25 Nov 2026 over 300 runs. The LLM GPU memory comes from llama.cpp logs of 23 Nov, with the same `.gguf` files.

### At a glance

| | Pioupiou (CPU) | Qwen3 4B (GPU) | Gemma 4 12B (GPU) |
|---|---|---|---|
| Ricuicui requests understood (n=300) | **99.0%** | 59.0% | 92.0% |
| Median time per request | **0.22 ms** | 214 ms | 505 ms |
| Total time, 2,244 tasks | **3.4 s** | 1 h 12 min | 3 h 18 min |
| Tests clearly won (of 15) | 5 (+2 biased in its favour) | 6 for the LLMs | 2 tied |

### Where the small model wins

#### Understanding a request

| Test | n | Pioupiou | Qwen3 4B | Gemma 4 12B |
|---|---|---|---|---|
| Ricuicui requests | 300 | **99.0** [97.7–100] | 59.0 | 92.0 |
| Voice-assistant intents (English, public) | 150 | **86.0** [80.0–92.0] | 58.7 | 78.7 |
| Voice-assistant intents (French, public) | 250 | **83.6** [79.2–88.4] | 59.2 | 79.6 (gap not significant) |
| Named entities: people, places, organisations (public) | 150 | **81.0** [75.8–85.9] | 38.9 | 63.9 |

Pioupiou makes 3 mistakes out of 300 on Ricuicui requests, against 24 for Gemma and 123 for Qwen3 (p < 0.001 against Gemma), even though the LLMs get the full task list with an example for each.

**Fairness note:** on the public intent and entity tests, Pioupiou first learned from labelled examples while the LLMs only got instructions. That is a real advantage. It is also the point: a small local model learns a task like this in a few minutes and then runs it in a fraction of a millisecond.

**Recognising is not the same as doing.** Out of 300 varied requests, Pioupiou writes the full answer itself in 89 cases (30%). For the rest, it recognises the request and hands it to a Ricuicui action or to another model.

#### Calculations and dates

On 100 random calculations ("15% of €860", "what day is 14 July 2031?"), Pioupiou gets **100**, Gemma 69 and Qwen3 55. Pioupiou *computes* the answer, while an LLM writes it digit by digit and slips, especially on dates. (LLM answers were capped at 300 tokens, so a few of Gemma's were cut off.)

#### Saying "I don't know"

We wrote 100 requests that have no valid answer, such as "Summarise Victor Hugo's novel *Les Ombres de Vérone*", a book that does not exist. Pioupiou avoids all 100 traps, Gemma avoids 93 and Qwen3 avoids 79. Qwen3 happily summarised the fake novel.

To be fair: Pioupiou abstains whenever a request looks like none of its tasks (12% of all tasks). That is a design choice, not judgement.

#### Speed, in orders of magnitude

| Task family | Pioupiou | Qwen3 4B | Gemma 4 12B |
|---|---|---|---|
| Understanding a request | 0.030 ms | 160 ms | 492 ms |
| Translating | 3.6 ms | 855 ms | 2,266 ms |
| Writing a letter | 0.38 ms | 4,187 ms | 9,660 ms |
| Summarising | 0.21 ms | 2,310 ms | 6,167 ms |
| Calculating and dating | 0.25 ms | 2,721 ms | 13,760 ms |

These are median times per task. LLM times run from the request sent to llama.cpp to the complete answer. Translation aside, Pioupiou is at least 5,300 times faster than the faster LLM. Part of the largest gaps comes from its instant "I don't know" answers. Translation takes 47% of its time and is "only" 230 to 620 times faster.

### Where it loses, clearly

| Test | n | Pioupiou | Qwen3 4B | Gemma 4 12B |
|---|---|---|---|---|
| Maths word problems | 100 | **0.0** | 93.0 | 97.0 |
| Writing a letter | 300 | 24.3 | 67.3 | 76.7 |
| Translating news | 200 | 52.6 | 59.1 | 65.0 |
| Translating varied texts | 100 | 54.8 | 61.8 | 68.8 |
| Summarising a news article | 100 | 12.3 | 16.9 | 18.5 |
| Following format instructions | 92 | 64.1 | 75.0 | 80.4 |

Pioupiou has **no general knowledge and no multi-step reasoning**. Its translations often keep the source word order. It only writes a letter (124 out of 300) when the request matches one of its templates. On format instructions its texts respect the requested form (word count, bullets, title), but they remain drafts without the coherence of a real text.

On a larger solo bench of 16,115 tasks, it scores **0 or close to it on 11 tests**: general knowledge, science questions, common sense, guessing the last word, cause and effect, and reading comprehension in French.

On summarising official guidance pages, the three models are level (26.3, 24.4 and 24.0, gaps not significant). Pioupiou keeps the most useful sentences as they are, so it cannot invent anything, but it cannot rephrase either.

### A word on planning benchmarks

Pioupiou v1.5 scores 100 on checking and executing plans in public planning tests and **91.4%** on building them. All of its plans are valid according to a plan checker that simulates each plan, but only **47.6%** are identical to the reference plan, and it abstains on 43 tasks out of 500.

To be clear: that part is **not JEPA and not learned**. It is an exact planning program inside the model. These benchmarks were designed to test whether LLMs can plan, and a classic solver handles them by construction. We report the result, and we don't count it as a win for the architecture.

### Hardware: why "no GPU" matters

- **RAM:** 542.9 MB of main memory, with the translator loaded only when translating.
- **GPU:** none. On Apple silicon the CPU and GPU share the same 16 GB, and the LLMs reserve 3.8 to 7.5 GB of it. Pioupiou leaves the GPU and memory free for everything else.
- **Disk:** 324.3 MB, which is 7.9 to 20 times lighter than the LLM files.
- **Parameters:** 80 to 240 times fewer.

In practice, the assistant starts instantly, answers in under a millisecond, and runs on the kind of machine an accountant or a small business already owns, with no cloud and no data leaving the computer.

### Limits of this comparison

- **Pioupiou is a specialist, not a general-purpose model.** Comparing it to a chat LLM on open questions would be pointless, and it loses.
- **The 7 Ricuicui-like tests are ours.** Two of them are biased in Pioupiou's favour and are shown but not counted: the reference translations come from its own memory, and its entity extractor was adjusted after a first pass.
- **Not everything is JEPA.** Calculations, dates and planning use classic programs, which is part of why they are exact.
- **LLM timings depend on hardware.** A bigger GPU would narrow the speed gap, but not close a gap of three to four orders of magnitude.
- **Automatic judges make mistakes in both directions.** Several of Gemma's "honesty failures" were correct answers rejected by an overly strict judge.

### Conclusion

On the ground it was built for, 49.7 million parameters on a Mac mini's CPU understand office requests better than 11.9 billion parameters on the GPU: 99.0% against 92.0%, in 0.22 ms instead of 505 ms.

This is not a smaller LLM. It predicts meaning instead of words, and the gap shows up as **orders of magnitude**: 240 times fewer parameters, thousands of times faster, no graphics card.

It still has to learn to translate well, to summarise freely and to reason, and LLMs remain far ahead there. But for a local assistant that has to be fast, private and runnable on any computer, a JEPA-style specialist is a serious alternative to running an LLM.

*Full results, with every test and confidence interval (in French): [ricuicui.com/articles/modele-jepa-vs-llm-en-local](https://ricuicui.com/articles/modele-jepa-vs-llm-en-local).*
