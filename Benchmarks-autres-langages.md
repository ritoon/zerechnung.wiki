> Mesures réalisées le 17 novembre 2026 sur 32 librairies TypeScript, Python et Rust et sur ZeRechnung, avec le protocole de la page [[Benchmarks]] (librairies Go) : mêmes fichiers du corpus officiel ZUGFeRD, mêmes opérations, résultat vérifié avant chaque mesure. Le harnais est versionné dans le dossier [`bench/polyglot`](https://github.com/ritoon/zerechnung/tree/main/bench/polyglot) du dépôt.

## Ce qu'il faut retenir

- **ZeRechnung reste le plus rapide dans 13 colonnes sur 16**, face à 13 librairies TypeScript, 8 Python et 11 Rust. Les trois exceptions sont détaillées [plus bas](#les-trois-colonnes-où-zerechnung-nest-pas-premier).
- **Rust est le seul écosystème qui s'en approche.** einvoice-validator extrait le XML en 32,4 µs (×1,1), zugferd-rs lit une facture de 13 Ko en 23,9 µs (×1,5) et l'écrit en 6,7 µs (×2,3), pdfa injecte en 87,6 µs (×1,1) mais refuse les hôtes à flux xref. Aucune de ces trois librairies n'applique le schematron EN 16931 complet.
- **Valider avec tout le schematron EN 16931 coûte de 0,5 à 100 ms ailleurs.** einvoice-validator (Rust) met 510 µs, @sweberdev/summand (TypeScript) 866 µs, saxonche avec les XSLT officiels (Python) 903 µs, et les autres jusqu'à 104 ms. ZeRechnung applique les 793 assertions du CEN en 23,3 µs, avec les mêmes verdicts que la référence officielle. Le premier appel de ces validateurs compile les feuilles de style (de 26 à 290 ms) ; les règles de ZeRechnung sont du code compilé, il n'y a rien à charger.
- **Les librairies les plus téléchargées ne valident pas les règles métier.** Hors ligne, @stackforge-eu/factur-x (TypeScript, 94 000 téléchargements par semaine) et factur-x d'Akretion (Python, 411 000 par mois) s'arrêtent au schéma XSD ; @e-invoice-eu/core et node-zugferd ne font que générer.
- **Six librairies seulement rendent les verdicts de la référence** sur les 26 XML valides du corpus : ZeRechnung, @conformo/toolkit, @sweberdev/summand, en16931 (TypeScript), saxonche avec les XSLT officiels et erechnung-validator. Huit autres signalent à tort de 3 à 20 factures valides.
- **Hors ZeRechnung, Rust devance les librairies Go partout, sauf pour la validation complète.** Sur ce point, pdf0 (Go, 132 µs) reste, toutes langues confondues, le validateur fidèle à la référence le plus rapide après ZeRechnung. TypeScript lit plus vite que les librairies Go existantes (73,6 µs contre 126 µs), mais extrait, injecte et valide plus lentement. Python est derrière, sauf pour la lecture du XML de 1,3 Mo, où lxml (écrit en C) l'emporte sur tout le monde, ZeRechnung compris.

## Le meilleur de chaque langage

Pour chaque opération, la librairie la plus rapide de chaque langage parmi celles qui réussissent. En gras, le meilleur temps de la ligne.

| Opération | ZeRechnung (Go) | Autres librairies Go | TypeScript | Python | Rust |
|---|---|---|---|---|---|
| Extraction, PDF de 149 Ko | **28,9 µs** | 74,5 µs (speedata) | 182 µs (@attestwire/en16931) | 81,9 µs (mcp-einvoicing-de) | 32,4 µs (einvoice-validator) |
| Lecture, XML de 13 Ko | **16,0 µs** | 126 µs (fX) | 73,6 µs (@ekwo-ai/factur-x) | 229 µs (pycheval, 7 XML lus sur 26) | 23,9 µs (zugferd-rs) |
| Lecture, XML de 1,3 Mo | 1,14 ms | 6,95 ms (fX) | 1,81 ms (@conformo/toolkit) | **713 µs** (mcp-einvoicing-de) | 1,63 ms (pdf-invoice) |
| Validation EN 16931 complète, XML de 13 Ko | **23,3 µs** | 132 µs (pdf0) | 866 µs (@sweberdev/summand) | 903 µs (saxonche + XSLT officiels) | 510 µs (einvoice-validator) |
| Écriture, XML de 13 Ko | **3,0 µs** | 20,7 µs (fX) | 11,0 µs (@ekwo-ai/factur-x, modèle construit à la main) | 78,7 µs (pycheval) | 6,7 µs (zugferd-rs) |
| Injection, hôte à xref classique | **79,4 µs** | 355 µs (kanjo, PDF cassé sur un hôte à flux xref) | 1,14 ms (@stackforge-eu/factur-x) | 780 µs (mcp-einvoicing-de) | 87,6 µs (pdfa, refuse un hôte à flux xref) |
| Injection, hôte à flux xref | **81,9 µs** | 543 µs (recette pdfcpu du banc), 545 µs (pdf0) | 1,15 ms (@stackforge-eu/factur-x) | 679 µs (mcp-einvoicing-de) | 167 µs (pdf-invoice) |
| Contrôle complet, PDF de 149 Ko | **85,6 µs** | 1,18 ms (DCNWS) | 376 µs (@attestwire/en16931) | 218 µs (zugferd-pdf, conteneur seulement) | 482 µs (en16931) |

- « Validation EN 16931 complète » ne retient que les validateurs qui appliquent tout le schematron CEN, par les XSLT officiels ou une réécriture complète. Des validateurs plus partiels sont plus rapides : pdf-invoice (Rust, 14 règles) valide en 25,7 µs mais signale 20 des 26 factures valides ; en16931 (Rust, une partie des règles CII-SR et CII-DT) valide en 80 µs.
- Les chiffres des autres librairies Go viennent de la campagne du 16 novembre (page [[Benchmarks]]), sur la même machine et avec le même protocole. Ceux de ZeRechnung viennent de la campagne du 17 novembre : sur les opérations communes, ils y sont de 2 à 11 % plus lents que le 16, la machine étant sur batterie.
- Le contrôle complet de ZeRechnung est passé de 54,8 µs (16 novembre) à 85,6 µs (17 novembre) avec l'ajout des contrôles PDF/A du conteneur : polices, JavaScript et actions, `/Info`, LZW. Une optimisation pas encore fusionnée le ramène à 68 µs sans retirer de contrôle (mesure du 17 novembre sur une machine chargée), soit 3,2 fois moins que zugferd-pdf.

### Les trois colonnes où ZeRechnung n'est pas premier

- **Extraction du PDF MINIMUM (89 Ko)** : pdfa (Rust) prend le premier flux `/EmbeddedFile` trouvé dans les octets, sans lire la structure du PDF. Cela marche sur ce fichier (499 ns contre 10,0 µs), mais pas sur 72 des 104 PDF du corpus.
- **Lecture du XML de 1,3 Mo** : les lecteurs Python fondés sur lxml (libxml2, écrit en C) gardent la pièce jointe base64 sous forme de texte. mcp-einvoicing-de lit ce fichier en 713 µs, ZeRechnung en 1,14 ms : il décode la pièce jointe.
- **Validation du XML de 19 Ko** : pdf-invoice (Rust) est à égalité (39,3 µs contre 40,8 µs) avec 14 règles, contre les 793 assertions du CEN pour ZeRechnung.

## Méthode

### Environnement

| | |
|---|---|
| Machine | Apple M4 Pro, 14 cœurs, 24 Go de mémoire |
| Système | macOS 26.6 (Darwin 25.6.0) |
| Alimentation | sur batterie, mode hautes performances (`powermode 2`) |
| Go | 1.26.4, ZeRechnung au commit `4194b98` |
| TypeScript | Node 22.15.0, sans option |
| Python | CPython 3.13.18 |
| Rust | rustc 1.93.1, profil `release` par défaut, sans option de CPU |
| Commande | `./run.sh bench` dans `bench/polyglot` (`COUNT=3`, `BENCHTIME=1`) |
| Valeur retenue | médiane des 3 séries |

### Chronométrage

Le chronométrage reproduit `go test -bench . -count 3 -benchtime 1s`. Le nombre d'appels N croît par paliers (1, 2, 5, 10, 20, 50…) jusqu'à ce qu'une série dure au moins 1 s ; cette montée en charge sert aussi d'échauffement (JIT de V8, caches). Suivent 3 séries de N appels, chronométrées avec l'horloge monotone du langage (`process.hrtime.bigint()`, `time.perf_counter_ns()`, `std::time::Instant`). Les mesures se font en processus, sur un seul fil, sans GC forcé, sur des octets déjà en mémoire.

La colonne « Premier appel » donne la durée du tout premier appel dans le processus : chargement paresseux, compilation des schematrons. En TypeScript et en Python, chaque benchmark tourne dans son propre processus, et ce premier appel est donc un appel à froid ; en Rust, un processus sert à toute une librairie. Elle n'est pas mesurée pour Go.

### Opérations et fichiers

Les fichiers d'entrée et les opérations sont ceux de la [page Benchmarks](Benchmarks#méthode) : mêmes octets du corpus ZUGFeRD (commit `84f8d8f`), mêmes deux PDF hôtes, mêmes noms de benchmarks. Le contrôle complet (`CheckPDF`) doit passer par une fonction native de la librairie qui contrôle le conteneur et le XML ; une extraction suivie d'une validation ne compte pas.

Règles communes :

- **Vérifier avant de mesurer.** Un premier appel hors mesure contrôle le résultat : le XML extrait doit être un CII, et le PDF produit par une injection doit se relire. En cas de résultat faux ou d'exception, l'opération est notée « échec » et n'est pas mesurée.
- **Validation** : le jeu de règles le plus complet que la librairie applique hors ligne, sans règles françaises (le corpus est allemand).
- **Écriture** : le modèle est construit une fois hors mesure, par le lecteur de la librairie ou, à défaut, à la main à partir du contenu de `EN16931_Einfach`.
- **Librairies écartées** : clients d'API distantes, librairies qui exigent Java, paquets vides. La raison est donnée dans les fiches de chaque langage : [TypeScript](https://github.com/ritoon/zerechnung/blob/main/bench/polyglot/typescript/COVERAGE.md), [Python](https://github.com/ritoon/zerechnung/blob/main/bench/polyglot/python/COVERAGE.md), [Rust](https://github.com/ritoon/zerechnung/blob/main/bench/polyglot/rust/COVERAGE.md).

Le Mac s'est mis en veille pendant la campagne (capot fermé, de 10 h 27 à 12 h 19). Les deux librairies TypeScript mesurées pendant ce temps, factur-x-kit et @lucaapp/zugferd-ts, ont été remesurées ensuite ; toutes les autres mesures ont été prises machine éveillée.

### Versions mesurées

- **TypeScript** : @attestwire/en16931 0.14.1 · @conformo/toolkit 0.2.4 · @e-invoice-eu/core 3.4.4 · @ekwo-ai/factur-x 0.25.2 · @fin.cx/einvoice 11.3.1 · @kontor-mcp/core 1.0.4 · @lucaapp/zugferd-ts 0.1.0 · @stackforge-eu/factur-x 1.4.6 · @stafyniaksacha/facturx 0.6.1 · @sweberdev/summand 2.0.1 · en16931 0.1.0 · factur-x-kit 0.3.2 · node-zugferd 0.1.1-beta.1
- **Python** : drafthorse 2025.2.0 · erechnung 0.3.0 · factur-x 7.9 · getafix 0.5.0 · mcp-einvoicing-de 0.11.4 · pycheval 0.4.0 · saxonche 13.1.1 (avec les XSLT officiels CEN 1.3.17 et KoSIT XRechnung, schematron 2.6.0) · zugferd-pdf 0.1.2
- **Rust** : core-invoice-formats 2.0.3 · einvoice 0.1.1 · einvoice-validator 0.4.0 · en16931-formats 0.10.1 · erechnung-validator 0.1.1 · factur-x 0.3.1 · pdf-invoice 1.4.0 · pdfa 0.1.10 · zugferd 0.3.0 · zugferd-rs 0.2.2 · lopdf 0.47.0 (plancher : extraction écrite à la main, pas une librairie Factur-X)

## Exactitude sur le corpus

Sur les 26 XML CII valides du corpus, les schematrons officiels (CEN EN 16931 1.3.17 et KoSIT XRechnung) en signalent 6 : BR-CL-25 deux fois, CII-SR-465 quatre fois sur les exemples XRECHNUNG. CII-SR-465 est un avertissement dans les artefacts du CEN, et la configuration KoSIT l'élève au rang d'erreur. Un validateur fidèle au seul CEN en signale donc 2.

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

Dans chaque tableau, le meilleur temps de la colonne est en gras et « (×n) » rapporte le temps à celui de ZeRechnung (commit `4194b98`). Les lignes sont triées sur la première colonne de mesure ; « Premier appel » donne la durée du premier appel dans le processus pour cette même colonne (non mesurée pour Go). « échec » : résultat faux ou exception ; « — » : opération que la librairie ne propose pas, ou non mesurée (voir les [particularités connues](#particularités-connues)).

### Extraction

| Librairie | Langage | EN 16931, 149 Ko | EN 16931, 1,1 Mo | MINIMUM FNFE, 89 Ko | EXTENDED ZF 2.0, 157 Ko | Premier appel |
|---|---|---|---|---|---|---|
| **ZeRechnung** | Go | **28,9 µs** | **34,5 µs** | 10,0 µs | **33,4 µs** | — |
| einvoice-validator | Rust | 32,4 µs (×1,1) | 41,9 µs (×1,2) | 23,8 µs (×2,4) | 38,2 µs (×1,1) | 1,62 ms |
| lopdf | Rust | 71,6 µs (×2,5) | 94,5 µs (×2,7) | 42,9 µs (×4,3) | 65,0 µs (×1,9) | 678 µs |
| pdfa | Rust | 77,3 µs (×2,7) | échec | **499 ns** (×0,1) | échec | 154 µs |
| pdf-invoice | Rust | 79,5 µs (×2,7) | 105 µs (×3,0) | 48,5 µs (×4,9) | 74,6 µs (×2,2) | 682 µs |
| mcp-einvoicing-de | Python | 81,9 µs (×2,8) | 117 µs (×3,4) | 53,5 µs (×5,4) | 237 µs (×7,1) | 432 µs |
| zugferd-pdf | Python | 82,0 µs (×2,8) | 120 µs (×3,5) | 53,2 µs (×5,3) | 96,0 µs (×2,9) | 1,76 ms |
| zugferd-rs | Rust | 91,6 µs (×3,2) | 116 µs (×3,4) | 54,1 µs (×5,4) | 84,4 µs (×2,5) | 1,36 ms |
| @attestwire/en16931 | TypeScript | 182 µs (×6,3) | 205 µs (×6,0) | 111 µs (×11) | 215 µs (×6,5) | 4,43 ms |
| pycheval | Python | 205 µs (×7,1) | échec | 182 µs (×18) | échec | 1,02 ms |
| getafix | Python | 230 µs (×8,0) | 388 µs (×11) | 212 µs (×21) | 215 µs (×6,4) | 1,01 ms |
| @lucaapp/zugferd-ts | TypeScript | 251 µs (×8,7) | 305 µs (×8,8) | 124 µs (×12) | 235 µs (×7,1) | 4,64 ms |
| factur-x | Python | 252 µs (×8,7) | 390 µs (×11) | 202 µs (×20) | 280 µs (×8,4) | 2,47 ms |
| @ekwo-ai/factur-x | TypeScript | 276 µs (×9,5) | 317 µs (×9,2) | 141 µs (×14) | 255 µs (×7,6) | 4,98 ms |
| @stackforge-eu/factur-x | TypeScript | 288 µs (×10,0) | 335 µs (×9,7) | 145 µs (×15) | 251 µs (×7,5) | 4,72 ms |
| @conformo/toolkit | TypeScript | 288 µs (×10,0) | 10,45 ms (×303) | 139 µs (×14) | 261 µs (×7,8) | 4,58 ms |
| @stafyniaksacha/facturx | TypeScript | 375 µs (×13) | 3,12 ms (×90) | 173 µs (×17) | 437 µs (×13) | 7,50 ms |
| en16931 | Rust | 392 µs (×14) | 718 µs (×21) | 254 µs (×26) | 291 µs (×8,7) | 1,48 ms |
| @fin.cx/einvoice | TypeScript | 412 µs (×14) | 511 µs (×15) | 142 µs (×14) | 469 µs (×14) | 47,56 ms |
| @kontor-mcp/core | TypeScript | 743 µs (×26) | 1,53 ms (×44) | 704 µs (×71) | 820 µs (×25) | 9,18 ms |
| @sweberdev/summand | TypeScript | 946 µs (×33) | 20,93 ms (×607) | 456 µs (×46) | 1,13 ms (×34) | 3,23 ms |

### Lecture XML → modèle

| Librairie | Langage | 13 Ko | 19 Ko | 1,3 Mo | Premier appel |
|---|---|---|---|---|---|
| **ZeRechnung** | Go | **16,0 µs** | **28,2 µs** | 1,14 ms | — |
| zugferd-rs | Rust | 23,9 µs (×1,5) | 37,0 µs (×1,3) | échec | 1,11 ms |
| pdf-invoice | Rust | 25,5 µs (×1,6) | 38,8 µs (×1,4) | 1,63 ms (×1,4) | 1,06 ms |
| core-invoice | Rust | 45,1 µs (×2,8) | 69,3 µs (×2,5) | 3,65 ms (×3,2) | 283 µs |
| @ekwo-ai/factur-x | TypeScript | 73,6 µs (×4,6) | 116 µs (×4,1) | 26,84 ms (×24) | 1,79 ms |
| en16931 | Rust | 76,5 µs (×4,8) | 131 µs (×4,6) | 7,28 ms (×6,4) | 2,34 ms |
| @conformo/toolkit | TypeScript | 93,4 µs (×5,8) | 169 µs (×6,0) | 1,81 ms (×1,6) | 1,57 ms |
| @attestwire/en16931 | TypeScript | 137 µs (×8,5) | 245 µs (×8,7) | 3,46 ms (×3,0) | 2,18 ms |
| @lucaapp/zugferd-ts | TypeScript | 162 µs (×10) | 294 µs (×10) | échec | 2,48 ms |
| pycheval | Python | 229 µs (×14) | échec | échec | 1,06 ms |
| factur-x-kit | TypeScript | 272 µs (×17) | échec | échec | 8,72 ms |
| einvoice | Rust | 321 µs (×20) | 547 µs (×19) | 11,89 ms (×10) | 2,00 ms |
| mcp-einvoicing-de | Python | 341 µs (×21) | 491 µs (×17) | **713 µs** (×0,6) | 1,68 ms |
| drafthorse | Python | 597 µs (×37) | 1,00 ms (×35) | 1,10 ms (×1,0) | 3,24 ms |
| @stafyniaksacha/facturx | TypeScript | 968 µs (×60) | 1,69 ms (×60) | 5,56 ms (×4,9) | 7,99 ms |
| @kontor-mcp/core | TypeScript | 1,18 ms (×74) | 1,96 ms (×69) | 4,69 ms (×4,1) | 13,91 ms |
| getafix | Python | 1,24 ms (×77) | 2,14 ms (×76) | échec | 2,87 ms |
| factur-x | Python | 1,47 ms (×92) | 2,07 ms (×73) | 12,08 ms (×11) | 7,48 ms |
| @fin.cx/einvoice | TypeScript | 2,19 ms (×137) | 4,01 ms (×142) | 7,34 ms (×6,5) | 13,06 ms |
| factur-x | Rust | échec | échec | 1,63 ms (×1,4) | — |

### Lecture et validation

| Librairie | Langage | Valides signalés /26 | 13 Ko | 19 Ko | 1,3 Mo | Premier appel |
|---|---|---|---|---|---|---|
| **ZeRechnung** | Go | 6/26 | **23,3 µs** | 40,8 µs | **755 µs** | — |
| pdf-invoice | Rust | 20/26 | 25,7 µs (×1,1) | **39,3 µs** (×1,0) | 1,68 ms (×2,2) | 53,4 µs |
| @ekwo-ai/factur-x | TypeScript | 3/26 | 71,1 µs (×3,1) | 116 µs (×2,9) | 21,20 ms (×28) | 1,67 ms |
| core-invoice | Rust | 7/26 | 77,4 µs (×3,3) | 120 µs (×2,9) | 5,42 ms (×7,2) | 739 µs |
| en16931 | Rust | 2/26 | 80,0 µs (×3,4) | 130 µs (×3,2) | 6,93 ms (×9,2) | 1,40 ms |
| @attestwire/en16931 | TypeScript | 2/26 | 203 µs (×8,7) | 349 µs (×8,6) | 7,04 ms (×9,3) | 8,72 ms |
| factur-x-kit | TypeScript | 18/26 | 284 µs (×12) | échec | échec | 10,67 ms |
| drafthorse | Python | 0/26 | 510 µs (×22) | 548 µs (×13) | 8,38 ms (×11) | 3,27 ms |
| einvoice-validator | Rust | 2/26 | 510 µs (×22) | 839 µs (×21) | 4,34 ms (×5,7) | 25,89 ms |
| factur-x | Python | 0/26 | 518 µs (×22) | 548 µs (×13) | 5,41 ms (×7,2) | 824 µs |
| @stackforge-eu/factur-x | TypeScript | 0/26 | 819 µs (×35) | 891 µs (×22) | 10,18 ms (×13) | 34,15 ms |
| @sweberdev/summand | TypeScript | 6/26 | 866 µs (×37) | 1,45 ms (×36) | 7,83 ms (×10) | 16,74 ms |
| saxonche-schematron | Python | 6/26 | 903 µs (×39) | 1,48 ms (×36) | 13,34 ms (×18) | 257,28 ms |
| getafix | Python | 6/26 | 1,59 ms (×68) | 2,66 ms (×65) | échec | 3,13 ms |
| zugferd-rs | Rust | 7/26 | 2,02 ms (×86) | 2,79 ms (×69) | 5,21 ms (×6,9) | 5,07 ms |
| @fin.cx/einvoice | TypeScript | 0/26 | 3,08 ms (×132) | 5,52 ms (×135) | 10,99 ms (×15) | 17,67 ms |
| en16931 | TypeScript | 6/26 | 15,06 ms (×646) | 27,64 ms (×678) | 41,81 ms (×55) | 170,62 ms |
| erechnung-validator | Rust | 6/26 | 34,05 ms (×1 461) | 56,30 ms (×1 380) | 84,82 ms (×112) | 170,79 ms |
| @kontor-mcp/core | TypeScript | 2/26 | 47,74 ms (×2 048) | 54,14 ms (×1 328) | 74,70 ms (×99) | 144,50 ms |
| @stafyniaksacha/facturx | TypeScript | 12/26 | 60,07 ms (×2 577) | 77,06 ms (×1 890) | 78,74 ms (×104) | 133,37 ms |
| @conformo/toolkit | TypeScript | 6/26 | 72,53 ms (×3 111) | 80,08 ms (×1 964) | 126,70 ms (×168) | 116,81 ms |
| mcp-einvoicing-de | Python | 2/26 | 104,01 ms (×4 462) | 106,26 ms (×2 606) | 168,66 ms (×223) | 288,17 ms |
| @lucaapp/zugferd-ts | TypeScript | 8/26 | 2,85 s (×122 445) | 9,34 s (×229 106) | 4,35 s (×5 764) | 3,00 s |
| factur-x | Rust | 17/26 | échec | échec | 1,64 ms (×2,2) | — |

### Écriture modèle → XML

| Librairie | Langage | 13 Ko | 19 Ko | Premier appel |
|---|---|---|---|---|
| **ZeRechnung** | Go | **3,0 µs** | **4,8 µs** | — |
| zugferd-rs | Rust | 6,7 µs (×2,3) | 11,6 µs (×2,4) | 401 µs |
| core-invoice | Rust | 10,8 µs (×3,7) | 17,1 µs (×3,6) | 1,58 ms |
| @ekwo-ai/factur-x | TypeScript | 11,0 µs (×3,7) | — | 450 µs |
| @stackforge-eu/factur-x | TypeScript | 14,5 µs (×4,9) | — | 536 µs |
| @conformo/toolkit | TypeScript | 22,4 µs (×7,6) | 38,5 µs (×8,0) | 1,66 ms |
| zugferd | Rust | 28,4 µs (×9,6) | — | 240 µs |
| einvoice | Rust | 36,1 µs (×12) | 62,8 µs (×13) | 1,06 ms |
| @attestwire/en16931 | TypeScript | 43,2 µs (×15) | 82,5 µs (×17) | 1,02 ms |
| en16931 | Rust | 47,0 µs (×16) | 81,3 µs (×17) | 1,06 ms |
| @stafyniaksacha/facturx | TypeScript | 74,9 µs (×25) | 122 µs (×25) | 1,55 ms |
| pycheval | Python | 78,7 µs (×27) | échec | 151 µs |
| @lucaapp/zugferd-ts | TypeScript | 111 µs (×37) | 200 µs (×42) | 9,40 ms |
| mcp-einvoicing-de | Python | 111 µs (×37) | 189 µs (×39) | 178 µs |
| zugferd-pdf | Python | 124 µs (×42) | — | 297 µs |
| erechnung | Python | 130 µs (×44) | — | 513 µs |
| factur-x-kit | TypeScript | 172 µs (×58) | échec | 5,79 ms |
| @fin.cx/einvoice | TypeScript | 352 µs (×119) | 490 µs (×102) | 3,47 ms |
| getafix | Python | 407 µs (×138) | 711 µs (×148) | 895 µs |
| factur-x | Python | 718 µs (×243) | 861 µs (×180) | 1,57 ms |
| node-zugferd | TypeScript | 921 µs (×312) | — | 5,90 ms |
| drafthorse | Python | 1,00 ms (×340) | 1,34 ms (×279) | 1,50 ms |
| @e-invoice-eu/core | TypeScript | 39,37 ms (×13 324) | — | 81,43 ms |
| factur-x | Rust | échec | échec | — |
| pdf-invoice | Rust | échec | échec | — |

### Injection dans un PDF

| Librairie | Langage | hôte à xref classique | hôte à flux xref | Premier appel |
|---|---|---|---|---|
| **ZeRechnung** | Go | **79,4 µs** | **81,9 µs** | — |
| pdfa | Rust | 87,6 µs (×1,1) | échec | 137 µs |
| pdf-invoice | Rust | 155 µs (×2,0) | 167 µs (×2,0) | 180 µs |
| zugferd-rs | Rust | 200 µs (×2,5) | 216 µs (×2,6) | 205 µs |
| mcp-einvoicing-de | Python | 780 µs (×9,8) | 679 µs (×8,3) | 1,53 ms |
| zugferd-pdf | Python | 890 µs (×11) | 797 µs (×9,7) | 5,29 ms |
| @stackforge-eu/factur-x | TypeScript | 1,14 ms (×14) | 1,15 ms (×14) | 15,20 ms |
| @fin.cx/einvoice | TypeScript | 1,93 ms (×24) | 1,94 ms (×24) | 52,51 ms |
| drafthorse | Python | 2,12 ms (×27) | 2,12 ms (×26) | 3,32 ms |
| getafix | Python | 2,16 ms (×27) | 2,31 ms (×28) | 2,96 ms |
| @lucaapp/zugferd-ts | TypeScript | 2,21 ms (×28) | 2,29 ms (×28) | 12,84 ms |
| @ekwo-ai/factur-x | TypeScript | 2,22 ms (×28) | 2,22 ms (×27) | 13,56 ms |
| @conformo/toolkit | TypeScript | 2,26 ms (×28) | 2,56 ms (×31) | 16,86 ms |
| pycheval | Python | 2,57 ms (×32) | 2,65 ms (×32) | 3,52 ms |
| factur-x | Python | 4,29 ms (×54) | 4,01 ms (×49) | 6,38 ms |
| @stafyniaksacha/facturx | TypeScript | échec | échec | — |
| en16931 | Rust | échec | échec | — |

### Contrôle d'un PDF hybride

| Librairie | Langage | 149 Ko | 1,1 Mo | Premier appel |
|---|---|---|---|---|
| **ZeRechnung** | Go | **85,6 µs** | **106 µs** | — |
| zugferd-pdf | Python | 218 µs (×2,6) | 280 µs (×2,6) | 517 µs |
| @attestwire/en16931 | TypeScript | 376 µs (×4,4) | 421 µs (×4,0) | 11,79 ms |
| en16931 | Rust | 482 µs (×5,6) | 818 µs (×7,7) | 497 µs |
| @sweberdev/summand | TypeScript | 1,95 ms (×23) | 22,49 ms (×211) | 19,29 ms |
| erechnung-validator | Rust | 32,10 ms (×375) | 36,28 ms (×341) | 32,94 ms |
| @conformo/toolkit | TypeScript | 76,88 ms (×898) | 102,65 ms (×965) | 128,97 ms |


Les appels mesurés pour chaque librairie et les particularités de chaque harnais sont dans les [tableaux complets de la campagne](https://github.com/ritoon/zerechnung/blob/main/bench/polyglot/results/2026-11-17/tables.md#notes-des-harnais).

## Normes appliquées

Ce relevé vient du code des librairies, pas de leur README ; les fichiers et les lignes sont cités dans les fiches `COVERAGE.md` de chaque langage. Le tableau retient les librairies les plus téléchargées et les plus complètes de chaque langage.

| Librairie | Langage | XSD | EN 16931 (CII) | Profils Factur-X | BR-FR | BR-DE (XRechnung) | Peppol BIS 3 en CII | Conteneur PDF/A-3 | UBL |
|---|---|---|---|---|---|---|---|---|---|
| **ZeRechnung (ce projet)** | Go | Factur-X 1.09.2 | 793 assertions, CEN 1.3.17 | 229 règles (1.09, 1.09.2) | FNFE-MPE 1.4.0.04 | KoSIT 3.0.2 | 3.0.21 (90 assertions) | 40 contrôles | non au commit mesuré ; oui depuis #34, #38 et #39 (lecture, écriture, validation EN 16931, BR-FR, BR-DE, Peppol) |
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

- **@conformo/toolkit** (TypeScript) : CEN, KoSIT et BR-FR, UBL, création de PDF/A-3. Il n'a pas le schematron de profil Factur-X, n'applique Peppol qu'en UBL et dépend de SaxonJS (licence Saxonica). Une validation lui prend 73 ms.
- **erechnung-validator** (Rust) : CEN, KoSIT et schematrons Factur-X des 5 profils. Il n'a ni BR-FR, ni Peppol, ni contrôle du conteneur, ni lecture vers un modèle. Une validation lui prend 34 ms.

Ce que d'autres font et que ZeRechnung ne fait pas : la **conversion en PDF/A-3** du PDF hôte (zugferd-rs, @lucaapp/zugferd-ts, @conformo/toolkit ; mcp-einvoicing-de ajoute un OutputIntent sRGB). La syntaxe **UBL**, que traitent plusieurs librairies (@conformo/toolkit, en16931, zugferd-rs, mcp-einvoicing-de, @lucaapp/zugferd-ts…), manquait à ZeRechnung au commit mesuré ; il la lit, l'écrit et la valide depuis les PR #34, #38 et #39. Le banc ne mesure que le CII.

## Particularités connues

- **pdfa (Rust)** extrait par recherche d'octets : 499 ns sur le PDF MINIMUM, mais 32 PDF sur 104 seulement.
- **erechnung-validator** apparaît dans le contrôle complet avec sa propre fonction `beide_pdf`, qui extrait et valide le XML sans contrôler le conteneur.
- **en16931 (Rust)** refuse d'injecter dans les deux PDF hôtes, parce que leur XMP contient déjà des propriétés `fx:`. **@stafyniaksacha/facturx** échoue sur tout hôte dont le trailer a un `/ID`.
- **Modèles construits à la main** pour l'écriture quand la librairie ne sait pas lire le CII : @stackforge-eu/factur-x, @e-invoice-eu/core, node-zugferd, @ekwo-ai/factur-x, zugferd-pdf, erechnung, zugferd (Rust). Leur écriture du XML de 19 Ko n'est pas mesurée.
- **Installation** : `npm ci --ignore-scripts` (le postinstall de @fin.cx/einvoice télécharge des schematrons non figés), wheels Python seulement, `cargo build --ignore-rust-version` pour einvoice-validator, `RAYON_NUM_THREADS=1` pour lopdf.

## Reproduire

Le harnais est versionné dans le dossier [`bench/polyglot`](https://github.com/ritoon/zerechnung/tree/main/bench/polyglot), avec son [protocole](https://github.com/ritoon/zerechnung/blob/main/bench/polyglot/PROTOCOL.md) et son [README](https://github.com/ritoon/zerechnung/blob/main/bench/polyglot/README.md). Chaque langage a son propre dossier, autonome.

```bash
cd bench/polyglot
./run.sh setup     # corpus (via bench/ecosystem), npm ci, venv + artefacts XSLT officiels, cargo build --release
./run.sh survey    # exactitude sur le corpus, les quatre langages
./run.sh bench     # benchmarks, un langage après l'autre
./run.sh report    # results/<date>/tables.md et env.txt
```

`survey` et `bench` acceptent une liste de langages (`./run.sh bench rust go`). Prérequis : Go 1.26, Node 22 et npm, Python 3.13 (Homebrew), Rust 1.93, et pour zugferd-rs `libxml2` et `libclang`. Les mesures durent environ 45 minutes sur un Apple M4 Pro, dont 18 pour TypeScript à cause des validateurs lents ; les relevés d'exactitude, une dizaine. Les lancer sur une machine au repos, sur secteur ou en mode hautes performances, capot ouvert.

Les sorties brutes de la campagne du 17 novembre 2026 sont dans [`results/2026-11-17/`](https://github.com/ritoon/zerechnung/tree/main/bench/polyglot/results/2026-11-17).

Licences : le harnais est sous licence MIT, comme le dépôt, et ses dépendances ne sont pas importées par ZeRechnung. Certaines ont des licences restrictives : AGPL-3.0 (pdf-invoice), EUPL-1.2 (@stackforge-eu/factur-x, artefacts CEN), licence Saxonica (SaxonJS, utilisé par @conformo, @kontor-mcp et @stafyniaksacha), MPL-2.0 (saxonche).
