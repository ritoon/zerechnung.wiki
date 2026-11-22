> Mesures réalisées le 22 novembre 2026 sur 32 librairies TypeScript, Python et Rust et sur ZeRechnung au commit [`3a3b11a`](https://github.com/ritoon/zerechnung/commit/3a3b11a2fcf31dc9ae320a86101b1a3e87fcc55b) (30 commits après [v0.1.0](https://github.com/ritoon/zerechnung/releases/tag/v0.1.0)) : temps de réponse et, pour la première fois, allocations par appel. Le protocole est celui de la page [[Benchmarks]] (librairies Go) : mêmes fichiers du corpus officiel ZUGFeRD, mêmes opérations, résultat vérifié avant chaque mesure. Le harnais est versionné dans le dossier [`polyglot`](https://github.com/ritoon/invoice-bench/tree/main/polyglot) du dépôt [invoice-bench](https://github.com/ritoon/invoice-bench).

## Ce qu'il faut retenir

- **ZeRechnung reste le plus rapide dans 10 colonnes sur 16**, face à 13 librairies TypeScript, 8 Python et 11 Rust. Il l'était dans 13 le 17 novembre. Deux des trois nouvelles exceptions viennent du contrôle complet, passé de 75 à 811 µs depuis qu'il vérifie le PDF/A sur tout le fichier. La troisième est l'injection dans un hôte à table xref classique, où pdfa (Rust) va 8 % plus vite. Les six exceptions sont détaillées [plus bas](#les-six-colonnes-où-zerechnung-nest-pas-premier).
- **Rust est le seul écosystème qui s'en approche.** Aucune des librairies suivantes n'applique le schematron EN 16931 complet :
  - einvoice-validator extrait le XML en 32,8 µs (×1,0) ;
  - zugferd-rs lit une facture de 13 Ko en 24,5 µs (×1,4) et l'écrit en 7,0 µs (×2,1) ;
  - pdfa injecte en 88,6 µs, 8 % de moins que ZeRechnung, mais refuse les hôtes à flux xref.
- **Valider avec tout le schematron EN 16931 coûte de 0,5 à 100 ms ailleurs.** einvoice-validator (Rust) met 483 µs, @sweberdev/summand (TypeScript) 854 µs, saxonche avec les XSLT officiels (Python) 900 µs, et les autres jusqu'à 101 ms. ZeRechnung applique les 793 assertions du CEN en 24,8 µs, avec les mêmes verdicts que la référence officielle. Le premier appel de ces validateurs compile les feuilles de style (de 23 à 285 ms) ; les règles de ZeRechnung sont du code compilé, il n'y a rien à charger.
- **ZeRechnung est aussi celui qui alloue le moins sur 4 des 7 opérations mesurées** : lecture, validation, écriture et injection. Il lit une facture de 13 Ko en allouant 28 Ko, contre 81 Ko pour zugferd-rs et pdf-invoice (Rust), qui font pourtant moins d'allocations (77 et 64 contre 111). Les librairies TypeScript et Python allouent bien plus : de 164 Ko à 7,4 Mo pour la même lecture, et des milliers d'allocations en Python, où chaque valeur est un objet. Le détail est dans [Allocations par appel](#allocations-par-appel).
- **Les librairies les plus téléchargées ne valident pas les règles métier.** Hors ligne, @stackforge-eu/factur-x (TypeScript, 94 000 téléchargements par semaine) et factur-x d'Akretion (Python, 411 000 par mois) s'arrêtent au schéma XSD ; @e-invoice-eu/core et node-zugferd ne font que générer.
- **Six librairies seulement rendent les verdicts de la référence** sur les 26 XML valides du corpus : ZeRechnung, @conformo/toolkit, @sweberdev/summand, en16931 (TypeScript), saxonche avec les XSLT officiels et erechnung-validator. Huit autres signalent à tort de 3 à 20 factures valides.
- **Hors ZeRechnung, Rust devance les librairies Go partout, sauf pour la validation complète.** Sur ce point, pdf0 (Go, 128 µs) reste, toutes langues confondues, le validateur fidèle à la référence le plus rapide après ZeRechnung.
- **TypeScript lit plus vite que les librairies Go existantes** (70,8 µs contre 116 µs), mais extrait, injecte et valide plus lentement.
- **Python est derrière, sauf sur deux points.** Pour lire le XML de 1,3 Mo, lxml (écrit en C) l'emporte sur tout le monde, ZeRechnung compris. Pour le contrôle d'un PDF, zugferd-pdf est le plus rapide (213 µs), mais il ne contrôle que le conteneur.

## Le meilleur de chaque langage

Pour chaque opération, la librairie la plus rapide de chaque langage parmi celles qui réussissent. En gras, le meilleur temps de la ligne.

| Opération | ZeRechnung (Go) | Autres librairies Go | TypeScript | Python | Rust |
|---|---|---|---|---|---|
| Extraction, PDF de 149 Ko | **31,5 µs** | 72,6 µs (speedata) | 180 µs (@attestwire/en16931) | 79,5 µs (mcp-einvoicing-de) | 32,8 µs (einvoice-validator) |
| Lecture, XML de 13 Ko | **18,1 µs** | 116 µs (angelo) | 70,8 µs (@ekwo-ai/factur-x) | 224 µs (pycheval, 7 XML lus sur 26) | 24,5 µs (zugferd-rs) |
| Lecture, XML de 1,3 Mo | 1,17 ms | 6,61 ms (dotwave) | 1,71 ms (@conformo/toolkit) | **704 µs** (mcp-einvoicing-de) | 1,72 ms (pdf-invoice) |
| Validation EN 16931 complète, XML de 13 Ko | **24,8 µs** | 128 µs (pdf0) | 854 µs (@sweberdev/summand) | 900 µs (saxonche + XSLT officiels) | 483 µs (einvoice-validator) |
| Écriture, XML de 13 Ko | **3,3 µs** | 20,3 µs (fX) | 11,1 µs (@ekwo-ai/factur-x, modèle construit à la main) | 77,3 µs (pycheval) | 7,0 µs (zugferd-rs) |
| Injection, hôte à xref classique | 96,2 µs | 340 µs (kanjo, PDF cassé sur un hôte à flux xref) | 1,19 ms (@stackforge-eu/factur-x) | 775 µs (mcp-einvoicing-de) | **88,6 µs** (pdfa, refuse un hôte à flux xref) |
| Injection, hôte à flux xref | **96,7 µs** | 451 µs (recette pdfcpu du banc), 529 µs (pdf0) | 1,17 ms (@stackforge-eu/factur-x) | 679 µs (mcp-einvoicing-de) | 180 µs (pdf-invoice) |
| Contrôle complet, PDF de 149 Ko | 811 µs | 1,11 ms (DCNWS) | 368 µs (@attestwire/en16931) | **213 µs** (zugferd-pdf, conteneur seulement) | 489 µs (en16931) |

- « Validation EN 16931 complète » ne retient que les validateurs qui appliquent tout le schematron CEN, par les XSLT officiels ou une réécriture complète. Des validateurs plus partiels sont plus rapides : pdf-invoice (Rust, 14 règles) valide en 26,3 µs mais signale 20 des 26 factures valides ; en16931 (Rust, une partie des règles CII-SR et CII-DT) valide en 77,6 µs.
- Les chiffres des autres librairies Go viennent de la campagne Go du même jour (page [[Benchmarks]]), sur la même machine et avec le même protocole. Ceux de ZeRechnung viennent de cette campagne-ci, en 3 séries. La page Benchmarks en retient 6, et l'écart entre les deux mesures est de 5 % au plus.
- Le contrôle complet de ZeRechnung (811 µs) vérifie depuis la [PR #73](https://github.com/ritoon/zerechnung/pull/73) les exigences PDF/A sur tout le fichier : chaque objet, le contenu des pages, les programmes de police et les images JPEG 2000. Pour une facture EN 16931 dans un PDF, il applique aussi le schematron Factur-X 1.09.2. Il prenait 75,0 µs le 17 novembre. Aucun des contrôles plus rapides ne lit le contenu des pages ni les polices.

### Les six colonnes où ZeRechnung n'est pas premier

- **Extraction du PDF MINIMUM (89 Ko)** : pdfa (Rust) prend le premier flux `/EmbeddedFile` trouvé dans les octets, sans lire la structure du PDF. Cela marche sur ce fichier (504 ns contre 11,1 µs), mais pas sur 72 des 104 PDF du corpus.
- **Lecture du XML de 1,3 Mo** : les lecteurs Python fondés sur lxml (libxml2, écrit en C) gardent la pièce jointe base64 sous forme de texte. mcp-einvoicing-de lit ce fichier en 704 µs, ZeRechnung en 1,17 ms : il décode la pièce jointe.
- **Validation du XML de 19 Ko** : pdf-invoice (Rust) passe devant (40,1 µs contre 45,4 µs) avec 14 règles, contre les 793 assertions du CEN pour ZeRechnung, et signale 20 des 26 factures valides.
- **Injection dans un hôte à table xref classique** : pdfa (Rust) injecte en 88,6 µs contre 96,2 µs, mais échoue sur l'hôte à flux xref. Le 17 novembre, ZeRechnung injectait en 84,6 µs ; il alloue désormais 456 objets au lieu de 301.
- **Contrôle complet, PDF de 149 Ko et de 1,1 Mo** : zugferd-pdf (Python, 213 et 269 µs) ne contrôle que le conteneur ; @attestwire/en16931 (TypeScript, 368 et 403 µs) et en16931 (Rust, 489 et 817 µs) contrôlent le conteneur et le XML, sans lire le contenu des pages ni les polices. ZeRechnung met 811 et 856 µs.

## Méthode

### Environnement

| | |
|---|---|
| Machine | Apple M4 Pro, 14 cœurs, 24 Go de mémoire |
| Système | macOS 26.6 (Darwin 25.6.0) |
| Alimentation | sur batterie, mode hautes performances (`powermode 2`) |
| Go | 1.27.4, ZeRechnung au commit `3a3b11a` |
| TypeScript | Node 22.15.0, sans option |
| Python | CPython 3.13.18 |
| Rust | rustc 1.93.1, profil `release` par défaut, sans option de CPU |
| Commande | `./run.sh bench` dans `polyglot`, dans le dépôt [invoice-bench](https://github.com/ritoon/invoice-bench) (`COUNT=3`, `BENCHTIME=1`), puis `./run.sh alloc` |
| Valeur retenue | médiane des 3 séries |

### Chronométrage

Le chronométrage reproduit `go test -bench . -count 3 -benchtime 1s` :

1. Le nombre d'appels N croît par paliers (1, 2, 5, 10, 20, 50…) jusqu'à ce qu'une série dure au moins 1 s. Cette montée en charge sert aussi d'échauffement (JIT de V8, caches).
2. Suivent 3 séries de N appels, chronométrées avec l'horloge monotone du langage (`process.hrtime.bigint()`, `time.perf_counter_ns()`, `std::time::Instant`).
3. Les mesures se font en processus, sur un seul fil, sans GC forcé, sur des octets déjà en mémoire.

La colonne « Premier appel » donne la durée du tout premier appel dans le processus : chargement paresseux, compilation des schematrons. En TypeScript et en Python, chaque benchmark tourne dans son propre processus, et ce premier appel est donc un appel à froid ; en Rust, un processus sert à toute une librairie. Elle n'est pas mesurée pour Go.

### Allocations

`./run.sh alloc` compte ce qu'alloue un appel de chaque opération, après le même contrôle du résultat que les temps et un échauffement (au moins 3 appels, jusqu'à 100 appels ou 0,2 s). La série comptée dure environ 0,2 s, de 1 à 1 000 appels, et la valeur retenue est la moyenne par appel. Chaque langage a son compteur :

| Langage | Ce qui est compté |
|---|---|
| Go | `go test -benchmem` : octets et nombre d'allocations du tas Go, médiane des séries de temps |
| Rust | l'allocateur global du harnais : chaque `alloc`, `alloc_zeroed` et `realloc` compte pour une allocation de la taille demandée. Hors de la série comptée, il ne lit qu'un indicateur atomique par allocation |
| Python | le processus tourne avec `PYTHONMALLOC=malloc`, et une petite bibliothèque C insérée par le chargeur ([`alloccount.c`](https://github.com/ritoon/invoice-bench/blob/main/polyglot/python/alloccount.c)) compte chaque `malloc`, `calloc` et `realloc` : objets Python et extensions C comprises (libxml2 de lxml, qpdf de pikepdf, pydantic-core). La mémoire qu'une librairie gère elle-même par `mmap` n'est pas vue : c'est le cas du tas de saxonche, compilé avec GraalVM, dont les chiffres sont donc sous-estimés |
| TypeScript | V8 ne compte pas ses allocations. Les octets sont la croissance du tas V8 (`heapUsed`) et des `ArrayBuffer` pendant la série, plus ce que chaque passage du ramasse-miettes a libéré (`v8.GCProfiler`). Le processus a une jeune génération de 64 Mo, et la série est dimensionnée pour qu'aucun ramasse-miettes ne passe. Quand il passe quand même, les `ArrayBuffer` qu'il libère manquent : la valeur est un minimum, notée « ≥ ». Il n'y a pas de nombre d'allocations |

C'est toute la mémoire que l'appel demande, y compris ce qu'il libère avant de rendre la main. Ce n'est pas la mémoire qu'occupe le processus, qui dépend surtout du runtime : Node et CPython chargent leur interpréteur avant la première ligne de la librairie.

### Opérations et fichiers

Les fichiers d'entrée et les opérations sont ceux de la [page Benchmarks](Benchmarks#méthode) : mêmes octets du corpus ZUGFeRD (commit `84f8d8f`), mêmes deux PDF hôtes, mêmes noms de benchmarks. Le contrôle complet (`CheckPDF`) doit passer par une fonction native de la librairie qui contrôle le conteneur et le XML ; une extraction suivie d'une validation ne compte pas.

Règles communes :

- **Vérifier avant de mesurer.** Un premier appel hors mesure contrôle le résultat : le XML extrait doit être un CII, et le PDF produit par une injection doit se relire. En cas de résultat faux ou d'exception, l'opération est notée « échec » et n'est pas mesurée.
- **Validation** : le jeu de règles le plus complet que la librairie applique hors ligne, sans règles françaises (le corpus est allemand).
- **Écriture** : le modèle est construit une fois hors mesure, par le lecteur de la librairie ou, à défaut, à la main à partir du contenu de `EN16931_Einfach`.
- **Librairies écartées** : clients d'API distantes, librairies qui exigent Java, paquets vides. La raison est donnée dans les fiches de chaque langage : [TypeScript](https://github.com/ritoon/invoice-bench/blob/main/polyglot/typescript/COVERAGE.md), [Python](https://github.com/ritoon/invoice-bench/blob/main/polyglot/python/COVERAGE.md), [Rust](https://github.com/ritoon/invoice-bench/blob/main/polyglot/rust/COVERAGE.md).


### Versions mesurées

- **TypeScript** : @attestwire/en16931 0.14.1 · @conformo/toolkit 0.2.4 · @e-invoice-eu/core 3.4.4 · @ekwo-ai/factur-x 0.27.0 (0.25.2 le 17 novembre) · @fin.cx/einvoice 11.3.1 · @kontor-mcp/core 1.0.4 · @lucaapp/zugferd-ts 0.1.0 · @stackforge-eu/factur-x 1.4.7 (1.4.6) · @stafyniaksacha/facturx 0.6.1 · @sweberdev/summand 2.0.1 · en16931 0.1.0 · factur-x-kit 0.3.2 · node-zugferd 0.1.1-beta.1
- **Python** : drafthorse 2025.2.0 · erechnung 0.3.0 · factur-x 7.10 (7.9) · getafix 0.5.0 · mcp-einvoicing-de 0.11.4, avec mcp-einvoicing-core 1.36.0 · pycheval 0.4.0 · saxonche 13.1.1 (avec les XSLT officiels CEN 1.3.17 et KoSIT XRechnung, schematron 2.6.0) · zugferd-pdf 0.1.2
- **Rust** : core-invoice-formats 2.0.3 · einvoice 0.1.1 · einvoice-validator 0.4.0 · en16931-formats 0.10.1 · erechnung-validator 0.1.1 · factur-x 0.3.1 · pdf-invoice 1.5.0 (1.4.0) · pdfa 0.1.10 · zugferd 0.3.0 · zugferd-rs 0.2.2 · lopdf 0.47.0 (plancher : extraction écrite à la main, pas une librairie Factur-X)

## Exactitude sur le corpus

Sur les 26 XML CII valides du corpus, les schematrons officiels (CEN EN 16931 1.3.17 et KoSIT XRechnung) en signalent 6 : BR-CL-25 deux fois, CII-SR-465 quatre fois sur les exemples XRECHNUNG. CII-SR-465 est un avertissement dans les artefacts du CEN, et la configuration KoSIT l'élève au rang d'erreur. Un validateur fidèle au seul CEN en signale donc 2. Les relevés de cette campagne sont identiques à ceux de la précédente.

| Signalés | Librairies |
|---|---|
| 6, comme la référence | **ZeRechnung (Go)**, @conformo/toolkit, @sweberdev/summand, en16931 (TypeScript, sans distinguer avertissements et erreurs), saxonche + XSLT officiels, erechnung-validator ; getafix aussi, mais par 6 exceptions de lecture et non par des règles |
| 2, comme le CEN seul | @attestwire/en16931, @kontor-mcp/core, mcp-einvoicing-de, einvoice-validator, en16931 (Rust) |
| 3 à 20, faux positifs | @ekwo-ai/factur-x (3, des clés IBAN), core-invoice (7), zugferd-rs (7), @lucaapp/zugferd-ts (8), @stafyniaksacha/facturx (12), factur-x Rust (17), factur-x-kit (18), pdf-invoice (20) |
| 0 | @stackforge-eu/factur-x, @fin.cx/einvoice, factur-x (Python), drafthorse : schéma XSD seul ou règles trop partielles |

Les 104 PDF hybrides sont tous extraits par ZeRechnung et par 15 des 19 autres librairies qui savent extraire (et par lopdf, le plancher Rust). Les autres : @stafyniaksacha/facturx 100, pdf-invoice 101, pycheval 65, pdfa 32.

Détail par librairie :

| Librairie | Langage | XML valides signalés | XML lus | PDF extraits |
|---|---|---|---|---|
| **ZeRechnung** | Go | 6/26 | 26/26 | 104/104 |
| @attestwire/en16931 | TypeScript | 2/26 | 26/26 | 104/104 |
| @conformo/toolkit | TypeScript | 6/26 | 26/26 | 104/104 |
| @ekwo-ai/factur-x | TypeScript | 3/26 | 26/26 | 104/104 |
| @fin.cx/einvoice | TypeScript | 0/26 | 26/26 | 104/104 |
| @kontor-mcp/core | TypeScript | 2/26 | 26/26 | 104/104 |
| @lucaapp/zugferd-ts | TypeScript | 8/26 | 19/26 | 104/104 |
| @stackforge-eu/factur-x | TypeScript | 0/26 | — | 104/104 |
| @stafyniaksacha/facturx | TypeScript | 12/26 | 26/26 | 100/104 |
| @sweberdev/summand | TypeScript | 6/26 | — | 104/104 |
| en16931 | TypeScript | 6/26 | — | — |
| factur-x-kit | TypeScript | 18/26 | 13/26 | — |
| drafthorse | Python | 0/26 | 26/26 | — |
| factur-x | Python | 0/26 | 26/26 | 104/104 |
| getafix | Python | 6/26 | 20/26 | 104/104 |
| mcp-einvoicing-de | Python | 2/26 | 20/26 | 104/104 |
| pycheval | Python | — | 7/26 | 65/104 |
| saxonche-schematron | Python | 6/26 | — | — |
| zugferd-pdf | Python | — | — | 104/104 |
| core-invoice | Rust | 7/26 | 23/26 | — |
| einvoice | Rust | — | 26/26 | — |
| einvoice-validator | Rust | 2/26 | — | 104/104 |
| en16931 | Rust | 2/26 | 26/26 | 104/104 |
| erechnung-validator | Rust | 6/26 | — | — |
| factur-x | Rust | 17/26 | 9/26 | — |
| lopdf | Rust | — | — | 104/104 |
| pdf-invoice | Rust | 20/26 | 26/26 | 101/104 |
| pdfa | Rust | — | — | 32/104 |
| zugferd-rs | Rust | 7/26 | 19/26 | 104/104 |

## Résultats

Dans chaque tableau, le meilleur temps de la colonne est en gras et « (×n) » rapporte le temps à celui de ZeRechnung (commit `3a3b11a`). Les lignes sont triées sur la première colonne de mesure ; « Premier appel » donne la durée du premier appel dans le processus pour cette même colonne (non mesurée pour Go). « échec » : résultat faux ou exception ; « — » : opération que la librairie ne propose pas, ou non mesurée (voir les [particularités connues](#particularités-connues)).

### Extraction

| Librairie | Langage | EN 16931, 149 Ko | EN 16931, 1,1 Mo | MINIMUM FNFE, 89 Ko | EXTENDED ZF 2.0, 157 Ko | Premier appel |
|---|---|---|---|---|---|---|
| **ZeRechnung** | Go | **31,5 µs** | **32,9 µs** | 11,1 µs | **36,0 µs** | — |
| einvoice-validator | Rust | 32,8 µs (×1,0) | 42,3 µs (×1,3) | 23,4 µs (×2,1) | 37,7 µs (×1,0) | 1,42 ms |
| lopdf | Rust | 74,0 µs (×2,3) | 97,3 µs (×3,0) | 44,0 µs (×4,0) | 66,5 µs (×1,8) | 734 µs |
| pdfa | Rust | 78,6 µs (×2,5) | échec | **504 ns** (×0,0) | échec | 137 µs |
| mcp-einvoicing-de | Python | 79,5 µs (×2,5) | 115 µs (×3,5) | 52,0 µs (×4,7) | 229 µs (×6,4) | 432 µs |
| zugferd-pdf | Python | 79,8 µs (×2,5) | 116 µs (×3,5) | 52,3 µs (×4,7) | 92,9 µs (×2,6) | 1,95 ms |
| pdf-invoice | Rust | 80,1 µs (×2,5) | 104 µs (×3,2) | 52,8 µs (×4,8) | 75,1 µs (×2,1) | 227 µs |
| zugferd-rs | Rust | 91,9 µs (×2,9) | 116 µs (×3,5) | 54,9 µs (×4,9) | 85,5 µs (×2,4) | 1,11 ms |
| @attestwire/en16931 | TypeScript | 180 µs (×5,7) | 204 µs (×6,2) | 109 µs (×9,8) | 207 µs (×5,8) | 4,33 ms |
| pycheval | Python | 200 µs (×6,3) | échec | 180 µs (×16) | échec | 998 µs |
| getafix | Python | 227 µs (×7,2) | 373 µs (×11) | 210 µs (×19) | 205 µs (×5,7) | 1,27 ms |
| factur-x | Python | 251 µs (×8,0) | 386 µs (×12) | 201 µs (×18) | 271 µs (×7,5) | 2,26 ms |
| @lucaapp/zugferd-ts | TypeScript | 258 µs (×8,2) | 297 µs (×9,0) | 123 µs (×11) | 231 µs (×6,4) | 4,48 ms |
| @ekwo-ai/factur-x | TypeScript | 273 µs (×8,7) | 321 µs (×9,8) | 140 µs (×13) | 247 µs (×6,8) | 4,90 ms |
| @conformo/toolkit | TypeScript | 279 µs (×8,8) | 10,47 ms (×318) | 136 µs (×12) | 243 µs (×6,8) | 4,80 ms |
| @stackforge-eu/factur-x | TypeScript | 283 µs (×9,0) | 330 µs (×10) | 142 µs (×13) | 253 µs (×7,0) | 4,69 ms |
| @stafyniaksacha/facturx | TypeScript | 381 µs (×12) | 3,15 ms (×96) | 175 µs (×16) | 446 µs (×12) | 7,41 ms |
| en16931 | Rust | 393 µs (×12) | 705 µs (×21) | 251 µs (×23) | 284 µs (×7,9) | 1,75 ms |
| @fin.cx/einvoice | TypeScript | 421 µs (×13) | 506 µs (×15) | 144 µs (×13) | 444 µs (×12) | 45,17 ms |
| @kontor-mcp/core | TypeScript | 708 µs (×22) | 1,49 ms (×45) | 811 µs (×73) | 764 µs (×21) | 9,26 ms |
| @sweberdev/summand | TypeScript | 941 µs (×30) | 20,68 ms (×629) | 486 µs (×44) | 1,10 ms (×31) | 3,08 ms |

### Lecture XML → modèle

| Librairie | Langage | 13 Ko | 19 Ko | 1,3 Mo | Premier appel |
|---|---|---|---|---|---|
| **ZeRechnung** | Go | **18,1 µs** | **31,8 µs** | 1,17 ms | — |
| zugferd-rs | Rust | 24,5 µs (×1,4) | 37,7 µs (×1,2) | échec | 1,71 ms |
| pdf-invoice | Rust | 25,6 µs (×1,4) | 39,0 µs (×1,2) | 1,72 ms (×1,5) | 90,2 µs |
| core-invoice | Rust | 45,9 µs (×2,5) | 68,5 µs (×2,2) | 3,67 ms (×3,1) | 325 µs |
| @ekwo-ai/factur-x | TypeScript | 70,8 µs (×3,9) | 115 µs (×3,6) | 26,78 ms (×23) | 1,80 ms |
| en16931 | Rust | 75,2 µs (×4,2) | 130 µs (×4,1) | 7,19 ms (×6,1) | 2,25 ms |
| @conformo/toolkit | TypeScript | 92,8 µs (×5,1) | 160 µs (×5,0) | 1,71 ms (×1,5) | 1,59 ms |
| @attestwire/en16931 | TypeScript | 136 µs (×7,5) | 234 µs (×7,4) | 3,24 ms (×2,8) | 2,26 ms |
| @lucaapp/zugferd-ts | TypeScript | 160 µs (×8,9) | 285 µs (×9,0) | échec | 2,46 ms |
| pycheval | Python | 224 µs (×12) | échec | échec | 900 µs |
| factur-x-kit | TypeScript | 273 µs (×15) | échec | échec | 7,53 ms |
| mcp-einvoicing-de | Python | 332 µs (×18) | 477 µs (×15) | **704 µs** (×0,6) | 1,47 ms |
| einvoice | Rust | 341 µs (×19) | 567 µs (×18) | 12,40 ms (×11) | 1,83 ms |
| drafthorse | Python | 601 µs (×33) | 996 µs (×31) | 1,09 ms (×0,9) | 3,40 ms |
| @stafyniaksacha/facturx | TypeScript | 945 µs (×52) | 1,68 ms (×53) | 5,61 ms (×4,8) | 8,42 ms |
| @kontor-mcp/core | TypeScript | 1,15 ms (×64) | 1,78 ms (×56) | 4,59 ms (×3,9) | 13,18 ms |
| getafix | Python | 1,21 ms (×67) | 2,10 ms (×66) | échec | 3,57 ms |
| factur-x | Python | 1,51 ms (×83) | 2,08 ms (×66) | 12,32 ms (×11) | 5,38 ms |
| @fin.cx/einvoice | TypeScript | 2,16 ms (×119) | 3,85 ms (×121) | 7,30 ms (×6,2) | 12,74 ms |
| factur-x | Rust | échec | échec | 1,67 ms (×1,4) | — |

### Lecture et validation

| Librairie | Langage | Valides signalés /26 | 13 Ko | 19 Ko | 1,3 Mo | Premier appel |
|---|---|---|---|---|---|---|
| **ZeRechnung** | Go | 6/26 | **24,8 µs** | 45,4 µs | **794 µs** | — |
| pdf-invoice | Rust | 20/26 | 26,3 µs (×1,1) | **40,1 µs** (×0,9) | 1,71 ms (×2,2) | 38,2 µs |
| @ekwo-ai/factur-x | TypeScript | 3/26 | 71,1 µs (×2,9) | 115 µs (×2,5) | 27,40 ms (×35) | 1,75 ms |
| core-invoice | Rust | 7/26 | 77,2 µs (×3,1) | 121 µs (×2,7) | 5,28 ms (×6,7) | 1,17 ms |
| en16931 | Rust | 2/26 | 77,6 µs (×3,1) | 131 µs (×2,9) | 6,87 ms (×8,6) | 1,60 ms |
| @attestwire/en16931 | TypeScript | 2/26 | 202 µs (×8,1) | 331 µs (×7,3) | 6,93 ms (×8,7) | 7,98 ms |
| factur-x-kit | TypeScript | 18/26 | 294 µs (×12) | échec | échec | 10,56 ms |
| einvoice-validator | Rust | 2/26 | 483 µs (×19) | 781 µs (×17) | 3,94 ms (×5,0) | 22,63 ms |
| drafthorse | Python | 0/26 | 507 µs (×20) | 542 µs (×12) | 8,21 ms (×10) | 2,45 ms |
| factur-x | Python | 0/26 | 518 µs (×21) | 552 µs (×12) | 5,41 ms (×6,8) | 791 µs |
| @stackforge-eu/factur-x | TypeScript | 0/26 | 831 µs (×33) | 883 µs (×19) | 10,33 ms (×13) | 30,32 ms |
| @sweberdev/summand | TypeScript | 6/26 | 854 µs (×34) | 1,40 ms (×31) | 7,68 ms (×9,7) | 17,64 ms |
| saxonche-schematron | Python | 6/26 | 900 µs (×36) | 1,47 ms (×32) | 12,29 ms (×15) | 136,64 ms |
| getafix | Python | 6/26 | 1,60 ms (×64) | 2,62 ms (×58) | échec | 2,97 ms |
| zugferd-rs | Rust | 7/26 | 2,00 ms (×81) | 2,78 ms (×61) | 5,22 ms (×6,6) | 5,66 ms |
| @fin.cx/einvoice | TypeScript | 0/26 | 3,15 ms (×127) | 5,37 ms (×118) | 10,76 ms (×14) | 17,52 ms |
| en16931 | TypeScript | 6/26 | 14,81 ms (×596) | 26,27 ms (×578) | 41,09 ms (×52) | 164,49 ms |
| erechnung-validator | Rust | 6/26 | 31,86 ms (×1 282) | 55,39 ms (×1 219) | 82,79 ms (×104) | 153,04 ms |
| @kontor-mcp/core | TypeScript | 2/26 | 47,59 ms (×1 915) | 53,48 ms (×1 177) | 74,76 ms (×94) | 146,69 ms |
| @stafyniaksacha/facturx | TypeScript | 12/26 | 63,00 ms (×2 535) | 80,75 ms (×1 777) | 79,63 ms (×100) | 127,70 ms |
| @conformo/toolkit | TypeScript | 6/26 | 72,29 ms (×2 909) | 76,06 ms (×1 674) | 121,35 ms (×153) | 114,69 ms |
| mcp-einvoicing-de | Python | 2/26 | 101,48 ms (×4 084) | 105,54 ms (×2 323) | 159,17 ms (×200) | 285,41 ms |
| @lucaapp/zugferd-ts | TypeScript | 8/26 | 2,70 s (×108 660) | 9,24 s (×203 400) | 4,35 s (×5 475) | 2,91 s |
| factur-x | Rust | 17/26 | échec | échec | 1,63 ms (×2,1) | — |

### Écriture modèle → XML

| Librairie | Langage | 13 Ko | 19 Ko | Premier appel |
|---|---|---|---|---|
| **ZeRechnung** | Go | **3,3 µs** | **5,3 µs** | — |
| zugferd-rs | Rust | 7,0 µs (×2,1) | 12,0 µs (×2,3) | 59,7 µs |
| core-invoice | Rust | 10,7 µs (×3,3) | 17,1 µs (×3,3) | 46,5 µs |
| @ekwo-ai/factur-x | TypeScript | 11,1 µs (×3,4) | — | 431 µs |
| @stackforge-eu/factur-x | TypeScript | 14,1 µs (×4,3) | — | 525 µs |
| @conformo/toolkit | TypeScript | 21,6 µs (×6,6) | 37,5 µs (×7,1) | 1,55 ms |
| zugferd | Rust | 29,4 µs (×9,0) | — | 446 µs |
| einvoice | Rust | 37,5 µs (×11) | 66,1 µs (×13) | 1,91 ms |
| @attestwire/en16931 | TypeScript | 41,9 µs (×13) | 83,6 µs (×16) | 926 µs |
| en16931 | Rust | 46,6 µs (×14) | 80,5 µs (×15) | 708 µs |
| @stafyniaksacha/facturx | TypeScript | 73,4 µs (×22) | 122 µs (×23) | 1,22 ms |
| pycheval | Python | 77,3 µs (×24) | échec | 143 µs |
| @lucaapp/zugferd-ts | TypeScript | 109 µs (×33) | 194 µs (×37) | 5,09 ms |
| mcp-einvoicing-de | Python | 109 µs (×33) | 184 µs (×35) | 179 µs |
| zugferd-pdf | Python | 122 µs (×37) | — | 273 µs |
| erechnung | Python | 124 µs (×38) | — | 328 µs |
| factur-x-kit | TypeScript | 175 µs (×53) | échec | 5,69 ms |
| @fin.cx/einvoice | TypeScript | 354 µs (×108) | 486 µs (×93) | 3,45 ms |
| getafix | Python | 399 µs (×122) | 688 µs (×131) | 817 µs |
| factur-x | Python | 696 µs (×213) | 851 µs (×162) | 2,05 ms |
| node-zugferd | TypeScript | 931 µs (×284) | — | 4,91 ms |
| drafthorse | Python | 983 µs (×300) | 1,39 ms (×264) | 1,38 ms |
| @e-invoice-eu/core | TypeScript | 39,65 ms (×12 104) | — | 81,68 ms |
| factur-x | Rust | échec | échec | — |
| pdf-invoice | Rust | échec | échec | — |

### Injection dans un PDF

| Librairie | Langage | hôte à xref classique | hôte à flux xref | Premier appel |
|---|---|---|---|---|
| pdfa | Rust | **88,6 µs** (×0,9) | échec | 131 µs |
| **ZeRechnung** | Go | 96,2 µs | **96,7 µs** | — |
| pdf-invoice | Rust | 164 µs (×1,7) | 180 µs (×1,9) | 180 µs |
| zugferd-rs | Rust | 206 µs (×2,1) | 221 µs (×2,3) | 218 µs |
| mcp-einvoicing-de | Python | 775 µs (×8,1) | 679 µs (×7,0) | 1,49 ms |
| zugferd-pdf | Python | 888 µs (×9,2) | 782 µs (×8,1) | 5,17 ms |
| @stackforge-eu/factur-x | TypeScript | 1,19 ms (×12) | 1,17 ms (×12) | 14,46 ms |
| @fin.cx/einvoice | TypeScript | 1,88 ms (×20) | 1,95 ms (×20) | 52,01 ms |
| getafix | Python | 2,10 ms (×22) | 2,13 ms (×22) | 2,88 ms |
| drafthorse | Python | 2,13 ms (×22) | 2,16 ms (×22) | 3,38 ms |
| @lucaapp/zugferd-ts | TypeScript | 2,15 ms (×22) | 2,03 ms (×21) | 11,96 ms |
| @ekwo-ai/factur-x | TypeScript | 2,49 ms (×26) | 2,06 ms (×21) | 12,36 ms |
| @conformo/toolkit | TypeScript | 2,50 ms (×26) | 2,54 ms (×26) | 15,69 ms |
| pycheval | Python | 2,55 ms (×27) | 2,65 ms (×27) | 3,48 ms |
| factur-x | Python | 4,32 ms (×45) | 3,98 ms (×41) | 6,58 ms |
| @stafyniaksacha/facturx | TypeScript | échec | échec | — |
| en16931 | Rust | échec | échec | — |

### Contrôle d'un PDF hybride

| Librairie | Langage | 149 Ko | 1,1 Mo | Premier appel |
|---|---|---|---|---|
| zugferd-pdf | Python | **213 µs** (×0,3) | **269 µs** (×0,3) | 589 µs |
| @attestwire/en16931 | TypeScript | 368 µs (×0,5) | 403 µs (×0,5) | 11,29 ms |
| en16931 | Rust | 489 µs (×0,6) | 817 µs (×1,0) | 515 µs |
| **ZeRechnung** | Go | 811 µs | 856 µs | — |
| @sweberdev/summand | TypeScript | 1,90 ms (×2,3) | 21,72 ms (×25) | 18,68 ms |
| erechnung-validator | Rust | 32,88 ms (×41) | 37,11 ms (×43) | 33,75 ms |
| @conformo/toolkit | TypeScript | 75,14 ms (×93) | 95,02 ms (×111) | 118,45 ms |

Les appels mesurés pour chaque librairie et les particularités de chaque harnais sont dans les [tableaux complets de la campagne](https://github.com/ritoon/invoice-bench/blob/main/polyglot/results/2026-11-22/tables.md#notes-des-harnais).

## Allocations par appel

Octets alloués · nombre d'allocations, pour un appel (voir la [méthode](#allocations)). En gras : le moins d'octets alloués de la colonne. « ≥ » : un ramasse-miettes est passé pendant la série (TypeScript), la valeur est un minimum.

| Librairie | Langage | Extraction, PDF de 149 Ko | Lecture, XML de 13 Ko | Validation, XML de 13 Ko | Validation, XML de 1,3 Mo | Écriture, XML de 13 Ko | Injection, hôte à flux xref | Contrôle, PDF de 149 Ko |
|---|---|---|---|---|---|---|---|---|
| **ZeRechnung** | Go | 39 Ko · 228 | **28 Ko · 111** | **23 Ko · 82** | 1,3 Mo · 159 | **8 Ko · 1** | **245 Ko · 456** | 700 Ko · 2 383 |
| @attestwire/en16931 | TypeScript | 397 Ko | 278 Ko | 425 Ko | 3,0 Mo | 174 Ko | — | 755 Ko |
| @conformo/toolkit | TypeScript | 483 Ko | 336 Ko | ≥ 60,9 Mo | ≥ 83,2 Mo | 112 Ko | 1,3 Mo | ≥ 62,2 Mo |
| @e-invoice-eu/core | TypeScript | — | — | — | — | ≥ 184,7 Mo | — | — |
| @ekwo-ai/factur-x | TypeScript | 485 Ko | 164 Ko | 164 Ko | 1,2 Mo | 49 Ko | 1,0 Mo | — |
| @fin.cx/einvoice | TypeScript | 1,1 Mo | 7,4 Mo | 11,8 Mo | 15,1 Mo | 773 Ko | 1,2 Mo | — |
| @kontor-mcp/core | TypeScript | 2,1 Mo | 4,5 Mo | 39,0 Mo | 54,7 Mo | — | — | — |
| @lucaapp/zugferd-ts | TypeScript | 493 Ko | 431 Ko | ≥ 13,2 Go | ≥ 20,3 Go | 419 Ko | 1,1 Mo | — |
| @stackforge-eu/factur-x | TypeScript | 484 Ko | — | 112 Ko | 120 Ko | 44 Ko | 2,4 Mo | — |
| @stafyniaksacha/facturx | TypeScript | 501 Ko | 1,0 Mo | ≥ 145,5 Mo | ≥ 164,5 Mo | 118 Ko | échec | — |
| @sweberdev/summand | TypeScript | 235 Ko | — | 3,1 Mo | 6,2 Mo | — | — | 3,4 Mo |
| en16931 | TypeScript | — | — | ≥ 100,4 Mo | ≥ 118,7 Mo | — | — | — |
| factur-x-kit | TypeScript | — | 638 Ko | 696 Ko | échec | 385 Ko | — | — |
| node-zugferd | TypeScript | — | — | — | — | 2,4 Mo | — | — |
| drafthorse | Python | — | 416 Ko · 5 034 | 819 Ko · 6 235 | 164,9 Mo · 6 716 | 1,3 Mo · 12 116 | 5,3 Mo · 34 504 | — |
| erechnung | Python | — | — | — | — | 222 Ko · 2 166 | — | — |
| factur-x | Python | 545 Ko · 3 108 | 2,2 Mo · 24 916 | 795 Ko · 6 359 | 3,6 Mo · 6 505 | 1,1 Mo · 9 710 | 7,0 Mo · 52 592 | — |
| getafix | Python | 623 Ko · 2 723 | 489 Ko · 5 741 | 787 Ko · 9 188 | échec | 505 Ko · 5 306 | 5,4 Mo · 35 125 | — |
| mcp-einvoicing-de | Python | 186 Ko · 1 553 | 572 Ko · 6 040 | 5,0 Mo · 41 334 | 48,8 Mo · 58 413 | 190 Ko · 1 898 | 3,4 Mo · 5 847 | — |
| pycheval | Python | 544 Ko · 2 637 | 374 Ko · 3 302 | — | — | 122 Ko · 1 254 | 6,0 Mo · 39 854 | — |
| saxonche-schematron | Python | — | — | 321 Ko · 749 | 12,7 Mo · 1 332 | — | — | — |
| zugferd-pdf | Python | 187 Ko · 1 552 | — | — | — | 207 Ko · 1 804 | 3,7 Mo · 5 582 | **466 Ko · 4 008** |
| core-invoice | Rust | — | 120 Ko · 113 | 201 Ko · 141 | 3,9 Mo · 191 | 24 Ko · 396 | — | — |
| einvoice | Rust | — | 409 Ko · 8 465 | — | — | 79 Ko · 981 | — | — |
| einvoice-validator | Rust | 94 Ko · 255 | — | 397 Ko · 7 188 | 1,7 Mo · 8 030 | — | — | — |
| en16931 | Rust | 1,3 Mo · 2 199 | 130 Ko · 1 312 | 131 Ko · 1 330 | 3,5 Mo · 1 656 | 80 Ko · 539 | échec | 1,5 Mo · 3 834 |
| erechnung-validator | Rust | — | — | 151,1 Mo · 850 719 | 317,3 Mo · 1 941 234 | — | — | 151,9 Mo · 851 698 |
| factur-x | Rust | — | échec | échec | 2,6 Mo · 1 133 | échec | — | — |
| lopdf | Rust | 529 Ko · 415 | — | — | — | — | — | — |
| pdf-invoice | Rust | 363 Ko · 447 | 82 Ko · 64 | 84 Ko · 87 | **102 Ko · 86** | échec | 949 Ko · 615 | — |
| pdfa | Rust | **36 Ko · 18** | — | — | — | — | échec | — |
| zugferd | Rust | — | — | — | — | 86 Ko · 529 | — | — |
| zugferd-rs | Rust | 544 Ko · 503 | 81 Ko · 77 | 204 Ko · 2 943 | 221 Ko · 2 945 | 28 Ko · 196 | 1,6 Mo · 979 | — |

- **ZeRechnung alloue le moins sur la lecture, la validation, l'écriture et l'injection.** Lire une facture de 13 Ko lui demande 28 Ko, la valider 23 Ko, l'écrire une seule allocation de 8 Ko (le tampon de sortie), l'injecter 245 Ko. Les plus sobres des autres sont en Rust : pdf-invoice et zugferd-rs allouent 81 à 84 Ko pour lire ou valider, zugferd-rs 28 Ko en 196 allocations pour écrire, pdf-invoice 949 Ko pour injecter.
- **En nombre d'allocations, deux librairies Rust font mieux sur la lecture** : 64 pour pdf-invoice et 77 pour zugferd-rs, contre 111 pour ZeRechnung, mais pour trois fois plus d'octets. Elles allouent de plus gros blocs ; ZeRechnung prend ses textes tels quels dans l'entrée.
- **Trois colonnes ont un autre gagnant, chaque fois une librairie qui en fait moins.** Pour l'extraction, pdfa (36 Ko) cherche le flux dans les octets sans lire le PDF et échoue sur 72 des 104 PDF du corpus ; ZeRechnung alloue 39 Ko. Pour la validation du XML de 1,3 Mo, pdf-invoice (102 Ko, 14 règles) et @stackforge-eu/factur-x (120 Ko, schéma XSD seul) ne gardent pas le texte du fichier ; ZeRechnung alloue 1,3 Mo, l'arbre XML de ce texte, sans copier ni décoder la pièce jointe en base64. Pour le contrôle, zugferd-pdf (466 Ko) ne contrôle que le conteneur ; ZeRechnung alloue 700 Ko, en 2 383 allocations contre 4 008.
- **Python et TypeScript allouent bien plus**, à opération égale. Lire la facture de 13 Ko coûte de 374 Ko (pycheval) à 2,2 Mo (factur-x) et de 3 302 à 24 916 allocations en Python, où chaque valeur est un objet. En TypeScript, la même lecture coûte de 164 Ko (@ekwo-ai/factur-x) à 7,4 Mo (@fin.cx/einvoice).
- **Les validateurs complets se distinguent aussi en mémoire.** Pour valider la facture de 13 Ko, einvoice-validator (Rust) alloue 397 Ko en 7 188 allocations, @sweberdev/summand (TypeScript) 3,1 Mo, erechnung-validator (Rust) 151 Mo en 850 719 allocations, @conformo/toolkit au moins 60,9 Mo et @lucaapp/zugferd-ts au moins 13,2 Go. saxonche affiche 321 Ko, mais son tas GraalVM échappe au compteur.

## Normes appliquées

Ce relevé vient du code des librairies, pas de leur README ; les fichiers et les lignes sont cités dans les fiches `COVERAGE.md` de chaque langage. Le tableau retient les librairies les plus téléchargées et les plus complètes de chaque langage.

| Librairie | Langage | XSD | EN 16931 (CII) | Profils Factur-X | BR-FR | BR-DE (XRechnung) | Peppol BIS 3 en CII | Conteneur PDF/A-3 | UBL |
|---|---|---|---|---|---|---|---|---|---|
| **ZeRechnung (ce projet)** | Go | Factur-X 1.09.2, CII D16B (XRECHNUNG), UBL 2.1 | 793 assertions, CEN 1.3.17 | 544 règles (schematrons 1.09 et 1.09.2) | FNFE-MPE 1.4.0.04 | KoSIT 3.0.2, Leitweg-ID et GEBA | 3.0.21 (90 assertions) | 69 contrôles du conteneur, contenu des pages et polices lus (609 des 614 fichiers invalides de veraPDF signalés), conversion partielle | lecture, écriture, validation EN 16931, BR-FR, BR-DE, Peppol |
| @stackforge-eu/factur-x (94 000/sem.) | TS | Factur-X 1.09 | non | XSD seul | non | non | non | non | non |
| @e-invoice-eu/core (63 000/sem.) | TS | non | non (génération) | génération | non | génération | non | non | écriture |
| @conformo/toolkit | TS | oui | CEN 1.3.17 (SaxonJS) | XSD seul | Flux 2, si `country: "FR"` | KoSIT 3.0.2 | UBL seulement | partiel | oui |
| @sweberdev/summand | TS | oui | CEN 1.3.16 | XMP comparé à BT-24 | non | KoSIT 2.6.0 | non | partiel | validation |
| @stafyniaksacha/facturx | TS | Factur-X 1.09 | via le schematron Factur-X 1.09 (SaxonJS) | oui, sans gravités | non | non | non | non | non |
| factur-x, Akretion (411 000/mois) | Python | Factur-X 1.09 | seulement par un serveur Saxon HTTP | XSD ; schematron par serveur | 124 règles, par serveur | non | non | non | lecture, écriture |
| drafthorse (157 000/mois) | Python | Factur-X 1.0.07 | non | XSD seul | non | non | non | non | non |
| mcp-einvoicing-de | Python | non | FeRD 1.09.2 ou CEN 1.3.16 (saxonche) | oui (saxonche) | non | KoSIT 3.0.2 | non | non | oui |
| en16931 + en16931-formats (9 700 tél.) | Rust | non | CEN 1.3.17 réécrit, 447 des 522 CII-SR et CII-DT | partiel | non | KoSIT 2.6.0 | oui, 3.0.21 | partiel | oui |
| einvoice-validator | Rust | oui | XSLT CEN 1.3.17 exécuté en Rust | seulement avec la feature `fetch` (téléchargement) | idem | idem | idem | non | validation |
| erechnung-validator | Rust | oui | CEN 1.3.16 | Factur-X 1.09.2, 5 profils | non | KoSIT 3.0.2 | non | non | validation |
| zugferd-rs | Rust | Factur-X 1.09.2 | partiel (XPath 1.0) | XSD | non | non | non | 21 règles veraPDF | oui |

Aucune librairie TypeScript, Python ou Rust ne réunit les règles EN 16931 complètes, les règles de profil Factur-X, les règles françaises, les règles allemandes, Peppol en CII et le contrôle du conteneur. Les deux plus proches :

- **@conformo/toolkit** (TypeScript) : CEN, KoSIT et BR-FR, UBL, création de PDF/A-3. Il n'a pas le schematron de profil Factur-X, n'applique Peppol qu'en UBL et dépend de SaxonJS (licence Saxonica). Une validation lui prend 72 ms.
- **erechnung-validator** (Rust) : CEN, KoSIT et schematrons Factur-X des 5 profils. Il n'a ni BR-FR, ni Peppol, ni contrôle du conteneur, ni lecture vers un modèle. Une validation lui prend 32 ms.

La **conversion en PDF/A-3** du PDF hôte, que font zugferd-rs, @lucaapp/zugferd-ts et @conformo/toolkit (mcp-einvoicing-de ajoute un OutputIntent sRGB), existe aussi dans ZeRechnung depuis la [PR #68](https://github.com/ritoon/zerechnung/pull/68) : elle est partielle, en pur Go, et refuse ce qui demanderait un moteur PDF, comme l'incorporation d'une police. Le banc ne la mesure pas. ZeRechnung lit, écrit et valide aussi la syntaxe **UBL**, comme plusieurs de ces librairies (@conformo/toolkit, en16931, zugferd-rs, mcp-einvoicing-de, @lucaapp/zugferd-ts…), ainsi que FatturaPA et Facturae, mais le banc ne mesure que le CII.

## Particularités connues

- **pdfa (Rust)** extrait par recherche d'octets : 504 ns et 36 Ko sur le PDF MINIMUM, mais 32 PDF sur 104 seulement.
- **erechnung-validator** apparaît dans le contrôle complet avec sa propre fonction `beide_pdf`, qui extrait et valide le XML sans contrôler le conteneur.
- **en16931 (Rust)** refuse d'injecter dans les deux PDF hôtes, parce que leur XMP contient déjà des propriétés `fx:`. **@stafyniaksacha/facturx** échoue sur tout hôte dont le trailer a un `/ID`.
- **Modèles construits à la main** pour l'écriture quand la librairie ne sait pas lire le CII : @stackforge-eu/factur-x, @e-invoice-eu/core, node-zugferd, @ekwo-ai/factur-x, zugferd-pdf, erechnung, zugferd (Rust). Leur écriture du XML de 19 Ko n'est pas mesurée.
- **Installation** : `npm ci --ignore-scripts` (le postinstall de @fin.cx/einvoice télécharge des schematrons non figés), wheels Python seulement, `cargo build --ignore-rust-version` pour einvoice-validator, `RAYON_NUM_THREADS=1` pour lopdf, un compilateur C pour le compteur d'allocations de Python.

## Reproduire

Le harnais a son propre dépôt, [ritoon/invoice-bench](https://github.com/ritoon/invoice-bench), dossier [`polyglot`](https://github.com/ritoon/invoice-bench/tree/main/polyglot), avec son [protocole](https://github.com/ritoon/invoice-bench/blob/main/polyglot/PROTOCOL.md) et son [README](https://github.com/ritoon/invoice-bench/blob/main/polyglot/README.md). Chaque langage a son propre dossier, autonome.

```bash
git clone https://github.com/ritoon/invoice-bench.git
cd invoice-bench/polyglot
./run.sh setup     # corpus (via ../ecosystem), npm ci, venv + artefacts XSLT officiels, cargo build --release
./run.sh survey    # exactitude sur le corpus, les quatre langages
./run.sh bench     # benchmarks, un langage après l'autre
./run.sh alloc     # allocations par appel (TypeScript, Python, Rust ; Go les donne avec bench)
./run.sh report    # results/<date>/tables.md et env.txt
```

`survey`, `bench` et `alloc` acceptent une liste de langages (`./run.sh bench rust go`). Prérequis : Go 1.27, Node 22 et npm, Python 3.13 (Homebrew), Rust 1.93, et pour zugferd-rs `libxml2` et `libclang`. Les mesures durent environ 45 minutes sur un Apple M4 Pro, dont 18 pour TypeScript à cause des validateurs lents ; les relevés d'exactitude, une dizaine, et les allocations, une heure et demie, dont 85 minutes pour TypeScript. Les lancer sur une machine au repos, sur secteur ou en mode hautes performances, capot ouvert : `caffeinate` empêche la veille d'inactivité, pas celle du capot fermé.

Les sorties brutes de la campagne du 22 novembre 2026 sont dans [`results/2026-11-22/`](https://github.com/ritoon/invoice-bench/tree/main/polyglot/results/2026-11-22) : `bench_*` pour les temps, `alloc_*.jsonl` pour les allocations, `survey_*` pour l'exactitude. Celles de la campagne du 17 novembre (v0.1.0) restent dans [`results/2026-11-17/`](https://github.com/ritoon/invoice-bench/tree/main/polyglot/results/2026-11-17).

Licences : le harnais est sous licence MIT, et ses dépendances ne sont pas importées par ZeRechnung. Certaines ont des licences restrictives : AGPL-3.0 (pdf-invoice), EUPL-1.2 (@stackforge-eu/factur-x, artefacts CEN), licence Saxonica (SaxonJS, utilisé par @conformo, @kontor-mcp et @stafyniaksacha), MPL-2.0 (saxonche).
