> Mesures réalisées le 22 novembre 2026 sur quatorze librairies Go existantes et sur ZeRechnung au commit [`3a3b11a`](https://github.com/ritoon/zerechnung/commit/3a3b11a2fcf31dc9ae320a86101b1a3e87fcc55b) (30 commits après [v0.1.0](https://github.com/ritoon/zerechnung/releases/tag/v0.1.0)), avec le même harnais et sur la même machine : temps de réponse et, pour la première fois, empreinte mémoire. La liste des librairies, leurs licences et ce qu'elles couvrent de la norme sont sur la page [[Grille de la norme|Grille-de-la-norme]]. Les librairies TypeScript, Python et Rust sont comparées sur la page [[Benchmarks : autres langages|Benchmarks-autres-langages]].
>
> Depuis ces mesures, le package prend aussi en charge ebInterface, le format autrichien, Finvoice et TEAPPSXML, les formats finlandais, e-arve, le format estonien, les données de facture d'Online Számla 3.0, déclarées à la NAV hongroise, e-SLOG 2.0, le format slovène, et les factures FA(3) et FA_RR(1) du KSeF polonais (lecture, écriture et validation), les codes QR du KSeF (construction, lecture et contrôle), l'OIOUBL danois (validation, et lecture avec son sens danois), les termes espagnols de l'UBL de la solution publique de l'AEAT (lecture et écriture), les registres VERI\*FACTU et les fichiers TicketBAI espagnols (écriture, lecture et vérification), les factures turques UBL-TR 1.2.1 (lecture, écriture et validation, pose et vérification du cachet électronique financier), les statuts du cycle de vie (CDAR) et les rapports d'e-reporting de la réforme française (lecture, écriture et validation) (état de `main` au 5 décembre 2026, commit [`829d049`](https://github.com/ritoon/zerechnung/commit/829d0495abd5b438c99d34c00c9ea0de15a5c113)). Les temps n'ont pas été remesurés : les phrases ci-dessous décrivent le package du 22 novembre.

## Ce qu'il faut retenir

- **ZeRechnung est le plus rapide sur les six opérations, sans rien céder sur l'exactitude.** Il extrait le XML en 30 µs, parse en 18 µs, valide en 25 µs, écrit en 3,3 µs, injecte en 96 à 99 µs et contrôle un PDF complet en 832 µs. Selon l'opération, c'est de 1,3 à 6,4 fois plus vite que la meilleure des autres librairies (détail dans [Objectifs et résultats de ZeRechnung](#objectifs-et-résultats-de-zerechnung)). Il extrait les 104 PDF du corpus et signale exactement les 6 factures valides que signalent les artefacts officiels.
- **Son avance sur le contrôle complet n'est plus que de 1,3 fois** (832 µs contre 1,11 ms pour DCNWS), contre 15 fois le 17 novembre. Depuis, le contrôle vérifie les exigences PDF/A sur tout le fichier : chaque objet, le contenu des pages, les programmes de police. Il est dix fois plus lent qu'avant (74,2 µs le 17 novembre) et manque son objectif de 300 µs.
- **Les autres librairies butent sur `encoding/xml`.** Elles lisent une facture de 13 Ko en 116 à 244 µs (503 µs pour gobl.de), alors que le simple découpage en jetons par `encoding/xml` prend déjà 96 µs. Avec son lecteur XML dédié, ZeRechnung lit la même facture jusqu'au modèle Go en 18,2 µs, cinq fois moins que ce plancher.
- **Parmi les autres, le validateur le plus rapide qui donne les bons résultats est pdf0/formalis** : 128 µs pour une facture de 13 Ko, avec exactement les mêmes verdicts que les artefacts officiels. papierleicht, qui exécute ces artefacts en XSLT, rend les mêmes verdicts en 13,7 ms et alloue 66 Mo par facture. fX est un peu plus rapide que pdf0, mais rejette les 26 factures valides du corpus.
- **L'extraction dépend surtout du lecteur PDF.** Les lecteurs paresseux, qui ne lisent que les objets utiles, extraient le XML d'un PDF de 1,1 Mo en 33 µs (ZeRechnung), 153 µs (litho) ou 237 µs (speedata via pdfdisassembler). pdfcpu analyse et valide tout le fichier : 2,5 ms, seize fois plus que litho. Il échoue en plus sur 29 des 104 PDF du corpus.
- **L'injection coûte de 0,34 à 1,7 ms pour la plupart des librairies, et 35 ms pour litho**, qui remédie et réécrit tout le PDF. ZeRechnung ajoute une mise à jour incrémentale et injecte en 96 à 99 µs sur les deux PDF hôtes. Parmi les autres, pdf0 est la plus rapide des librairies qui réussissent sur les deux hôtes (453 et 529 µs, à peine plus que la recette bas niveau pdfcpu écrite pour ce banc). kanjo la bat sur un PDF à table xref classique, mais produit un PDF cassé quand l'hôte utilise des flux d'objets, comme andee.
- **ZeRechnung est aussi celui qui alloue le moins**, sur chaque opération. Lire une facture de 13 Ko lui demande 104 allocations et 28 Ko, contre 1 165 et 53 Ko pour fX, le plus sobre des autres. La valider lui en demande 75 et 23 Ko, contre 1 462 et 67 Ko pour pdf0. Écrire le XML tient en une seule allocation (détail dans [Allocations par appel](#allocations-par-appel)).
- **Depuis la campagne du 17 novembre, le package fait beaucoup plus**, pour un coût modéré hors contrôle complet. Il lit, écrit et valide FatturaPA et Facturae, applique les règles italiennes et néerlandaises, convertit un PDF en PDF/A-3 et vérifie le PDF/A en profondeur. Sur l'extraction, le parsing, la validation, l'écriture et l'injection, il est de 2 % plus rapide à 11 % plus lent. Go est passé de 1.26.4 à 1.27.4 : le plancher `encoding/xml` a gagné 3 à 5 %, et les autres librairies varient de −18 à +6 % (médiane −4 %).

## Méthode

### Environnement

| | |
|---|---|
| Machine | Apple M4 Pro, 14 cœurs, 24 Go de mémoire |
| Système | macOS 26.6 (Darwin 25.6.0) |
| Alimentation | sur batterie, mode hautes performances (`powermode 2`) |
| Go | 1.27.4 pour tous les modules (la plus récente installée ; elle satisfait les versions minimales de DCNWS, pdf0 et litho) |
| Commande | `go test -run xxx -bench . -benchmem -count 3 -benchtime 1s` |
| Valeur retenue | médiane des 3 exécutions |
| ZeRechnung | mesuré le même jour, sur la même machine, avec `COUNT=6 ./run.sh bench facturx` (médiane des 6 exécutions) |
| Allocations | octets et nombre d'allocations par appel, comptés par `-benchmem` (voir [Allocations par appel](#allocations-par-appel)) |

Chaque benchmark utilise `b.Loop()` et s'exécute sur une seule goroutine. Le débit en parallèle n'est pas mesuré.

### Harnais

- **Un module Go par librairie.** Un module commun est impossible : pdfcpu a cassé son API entre les versions 0.11 et 0.16, que ces librairies utilisent toutes, et certaines dépendent de forks.
- **Un harnais commun** fournit les fichiers d'entrée et les fonctions de mesure.
- **Chaque mesure commence par un contrôle d'exactitude.** Le XML extrait doit être un CII ; le PDF produit par une injection doit être relu par l'extracteur de la même librairie. Si le contrôle échoue, l'opération est notée « échec » et n'est pas mesurée.
- **Chaque librairie est appelée par son API publique**, de la façon la plus directe que sa documentation propose.

### Fichiers d'entrée

Tous viennent du [corpus ZUGFeRD](https://github.com/ZUGFeRD/corpus) (Apache-2.0).

| Nom dans les tableaux | Fichier | Taille |
|---|---|---|
| PDF EN 16931, 149 Ko | `XML-Rechnung/FX/EN16931_Einfach.pdf` | 149 084 octets |
| PDF EN 16931, 1,1 Mo | `XML-Rechnung/FX/EN16931_Elektron.pdf` | 1 104 866 octets |
| PDF MINIMUM FNFE, 89 Ko | `ZUGFeRDv2/correct/FNFE-factur-x-examples/Facture_FR_MINIMUM.pdf` | 89 246 octets |
| PDF EXTENDED ZF 2.0, 157 Ko | `ZUGFeRDv2/correct/intarsys/EXTENDED/zugferd_2p0_EXTENDED_Warenrechnung.pdf` (PDF 1.3) | 157 445 octets |
| XML 13 Ko | `XML-Rechnung/CII/EN16931_Einfach.cii.xml` | 13 Ko |
| XML 19 Ko | `XML-Rechnung/CII/EN16931_Rabatte.cii.xml` (remises et charges) | 19 Ko |
| XML 1,3 Mo | `XML-Rechnung/CII/XRECHNUNG_Elektron.cii.xml` (pièce jointe en base64) | 1,3 Mo |
| Hôte à flux xref | `EN16931_Einfach.pdf` dont la pièce jointe a été retirée par pdfcpu (flux xref et flux d'objets) | 143 841 octets |
| Hôte à xref classique | le même, réécrit avec une table xref classique et sans flux d'objets | 147 345 octets |

Les deux hôtes passent la validation stricte de pdfcpu.

### Opérations

| Opération | Ce qui est mesuré |
|---|---|
| Extraction | PDF en octets → XML de la facture en octets |
| Parsing | XML en octets → modèle Go de la facture |
| Validation | XML en octets → parsing puis validation complète (liste des erreurs) |
| Écriture | modèle Go → XML CII (le parsing est fait une fois, hors mesure) |
| Injection | PDF hôte + XML → PDF Factur-X en octets |
| Contrôle | PDF Factur-X → contrôle complet (conteneur, XMP, XML, règles) |

Les validations n'ont pas toutes la même portée :

- pdf0/formalis, papierleicht et DCNWS appliquent l'équivalent des schematrons officiels ;
- speedata applique environ 180 règles métier et 580 contrôles de syntaxe ;
- angelo et fX appliquent quelques dizaines de contrôles ;
- ZeRechnung applique ses règles par défaut : schéma du profil, 793 assertions EN 16931 des artefacts CEN, règles de profil Factur-X, et règles BR-DE pour les factures XRECHNUNG. Pour un XML EN 16931 seul, ce sont les règles du CEN, comme dans KoSIT. Le schematron Factur-X 1.09.2 s'applique au XML d'un PDF, donc dans le contrôle complet. Les règles françaises BR-FR, en option, sont mesurées à part (voir [plus bas](#objectifs-et-résultats-de-zerechnung)).

La colonne « Valides signalées » indique combien des 26 factures officielles valides chaque validateur rejette (voir la [section 6 de la grille](Grille-de-la-norme#6-résultats-mesurés-sur-le-corpus-officiel)).

### Versions mesurées

| Librairie | Version mesurée |
|---|---|
| ZeRechnung | commit [`3a3b11a`](https://github.com/ritoon/zerechnung/commit/3a3b11a2fcf31dc9ae320a86101b1a3e87fcc55b) (v0.1.0 le 17 novembre) |
| speedata | einvoice v0.0.23, pdfdisassembler v0.0.9 |
| andee | go-xinvoice et go-xinvoice-pdf v0.1.4 |
| dotwave | go-einvoice v0.7.1 (pdfcpu v0.11.1) |
| gobl.de | invopop/gobl.de.xinvoice v0.0.10 |
| angelo | go-invoice-generator v0.8.0 |
| papierleicht | go-e-rechnung-validator v0.1.0 |
| DCNWS | invoicekit.go v0.2.13 |
| pdf0 | mgilbir/pdf0 v0.9.1 et formalis v0.3.1 |
| litho | gotenberg/litho v0.0.18 (v0.0.13 le 17 novembre) |
| kanjo | cyprienbrisset/kanjo v0.3.2 |
| taha | tahayassine/facturx-go v0.1.0 |
| fX | solarpush/fX v1.4.0 + 6 commits (`1314f3d`) |
| gopdfattach | MarlinKuhn/gopdfattach v0.0.3 |
| pdfcpu | v0.16.4 |

fX est compilé depuis un clone : `go get` refuse l'archive du module à cause d'un nom de fichier invalide. Les autres librairies n'ont pas publié de nouvelle version depuis le 17 novembre.

## Planchers de référence

Ces mesures ne font aucun travail utile. Elles donnent la limite qu'une approche fondée sur `encoding/xml` ne peut pas franchir.

| Mesure | Temps | Débit | Allocations |
|---|---|---|---|
| `encoding/xml` RawToken sur le XML de 13 Ko | 96,3 µs | 137 Mo/s | 711 |
| `encoding/xml` RawToken sur le XML de 19 Ko | 150 µs | 126 Mo/s | 1 243 |
| `encoding/xml` RawToken sur le XML de 1,3 Mo | 6,93 ms | 188 Mo/s | 895 |
| Copie mémoire du PDF de 149 Ko | 1,8 µs | — | 0 |

ZeRechnung n'utilise pas `encoding/xml` et passe sous ces planchers : il lit le XML de 13 Ko jusqu'au modèle Go en 18,2 µs (104 allocations), celui de 19 Ko en 32,4 µs et celui de 1,3 Mo en 1,11 ms.

## Résultats

Dans chaque tableau, le meilleur temps est en gras ; « ×n » indique l'écart avec ce meilleur temps. Les lignes sont triées sur la première colonne de mesure (sur l'hôte à xref classique pour l'injection), et les colonnes mémoire et allocations portent sur cette même colonne : c'est la mémoire allouée par opération, que donne `go test -benchmem`. Les allocations de toutes les opérations sont rassemblées dans la section [Allocations par appel](#allocations-par-appel).

### Extraction du XML

| Librairie | EN 16931, 149 Ko | EN 16931, 1,1 Mo | MINIMUM FNFE, 89 Ko | EXTENDED ZF 2.0, 157 Ko | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- | --- | --- |
| **ZeRechnung** | **30,0 µs** | **32,8 µs** | **11,2 µs** | **36,7 µs** | 39 Ko | 228 |
| speedata | 72,6 µs (×2,4) | 237 µs (×7,2) | 25,7 µs (×2,3) | 82,3 µs (×2,2) | 401 Ko | 318 |
| litho | 107 µs (×3,6) | 153 µs (×4,7) | 52,5 µs (×4,7) | 115 µs (×3,1) | 585 Ko | 826 |
| papierleicht | 110 µs (×3,7) | 2,36 ms (×72,0) | 34,5 µs (×3,1) | 118 µs (×3,2) | 417 Ko | 490 |
| DCNWS | 200 µs (×6,7) | 2,35 ms (×71,5) | 104 µs (×9,3) | 182 µs (×5,0) | 184 Ko | 4 926 |
| dotwave | 323 µs (×10,8) | 2,51 ms (×76,3) | 227 µs (×20,2) | échec | 628 Ko | 3 304 |
| pdfcpu | 329 µs (×11,0) | 2,49 ms (×75,9) | 241 µs (×21,5) | échec | 613 Ko | 3 629 |
| fX | 331 µs (×11,0) | 2,53 ms (×76,9) | 233 µs (×20,8) | échec | 628 Ko | 3 305 |
| angelo | 347 µs (×11,6) | 2,52 ms (×76,9) | 246 µs (×21,9) | échec | 628 Ko | 3 303 |
| kanjo | 352 µs (×11,7) | 2,74 ms (×83,4) | 252 µs (×22,5) | échec | 628 Ko | 3 308 |
| gopdfattach | 385 µs (×12,8) | 541 µs (×16,5) | échec | 392 µs (×10,7) | 651 Ko | 3 136 |
| andee | 509 µs (×17,0) | 692 µs (×21,1) | 526 µs (×46,9) | échec | 658 Ko | 4 390 |
| taha | échec | échec | 2,74 ms (×243,9) | échec | — | — |

Les échecs sont ceux décrits sur la page de la grille :

- pdfcpu, et toutes les librairies qui l'utilisent, refuse `/AFRelationship` dans un PDF 1.3 ;
- gopdfattach rejette la date `ModDate` des exemples FNFE ;
- taha cherche le XML par expression régulière dans les octets bruts, ce qui ne marche pas quand le flux est compressé.

pdf0 n'expose pas d'extraction seule : il n'apparaît que dans le contrôle complet.

### Parsing XML → modèle

| Librairie | 13 Ko | 19 Ko | 1,3 Mo | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- | --- |
| **ZeRechnung** | **18,2 µs** | **32,4 µs** | **1,11 ms** | 28 Ko | 104 |
| angelo | 116 µs (×6,4) | 184 µs (×5,7) | 6,75 ms (×6,1) | 56 Ko | 1 268 |
| fX | 119 µs (×6,5) | 189 µs (×5,8) | 7,35 ms (×6,6) | 53 Ko | 1 165 |
| dotwave | 138 µs (×7,6) | 201 µs (×6,2) | 6,61 ms (×5,9) | 64 Ko | 1 253 |
| taha | 138 µs (×7,6) | 224 µs (×6,9) | 8,77 ms (×7,9) | 209 Ko | 1 237 |
| DCNWS | 164 µs (×9,0) | 248 µs (×7,7) | 6,94 ms (×6,2) | 128 Ko | 2 079 |
| andee | 176 µs (×9,7) | 244 µs (×7,5) | 7,06 ms (×6,3) | 78 Ko | 1 326 |
| speedata | 207 µs (×11,4) | 341 µs (×10,5) | 7,26 ms (×6,5) | 331 Ko | 4 531 |
| kanjo | 244 µs (×13,4) | 370 µs (×11,4) | 13,40 ms (×12,0) | 99 Ko | 2 036 |
| gobl.de | 503 µs (×27,7) | 786 µs (×24,2) | 22,19 ms (×19,9) | 256 Ko | 5 246 |

pdf0, papierleicht et litho n'ont pas de modèle de facture. Un parsing rapide ne dit rien de sa fidélité : fX perd la ventilation de TVA, taha stocke les montants en centimes entiers. Le parsing de ZeRechnung a pris de 4 à 9 % depuis le 17 novembre : son modèle porte désormais aussi les données de FatturaPA et de Facturae.

### Validation

| Librairie | Valides signalées /26 | 13 Ko | 19 Ko | 1,3 Mo | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- | --- | --- |
| **ZeRechnung** | 6 (= réf.) | **24,6 µs** | **44,1 µs** | **757 µs** | 23 Ko | 75 |
| fX | 26 | 121 µs (×4,9) | 192 µs (×4,3) | 6,83 ms (×9,0) | 58 Ko | 1 224 |
| pdf0 | 6 (= réf.) | 128 µs (×5,2) | 203 µs (×4,6) | 7,18 ms (×9,5) | 67 Ko | 1 462 |
| angelo | 4 | 141 µs (×5,7) | 214 µs (×4,9) | 6,70 ms (×8,8) | 91 Ko | 1 912 |
| taha | 15 | 141 µs (×5,7) | 227 µs (×5,1) | 8,65 ms (×11,4) | 209 Ko | 1 246 |
| andee | 22 | 203 µs (×8,2) | 293 µs (×6,6) | 7,16 ms (×9,5) | 100 Ko | 2 166 |
| kanjo | 9 | 281 µs (×11,4) | 409 µs (×9,3) | 13,46 ms (×17,8) | 120 Ko | 2 106 |
| DCNWS | 2 | 752 µs (×30,5) | 1,24 ms (×28,1) | 7,41 ms (×9,8) | 624 Ko | 15 279 |
| speedata | 0 | 1,06 ms (×43,0) | 1,94 ms (×43,9) | 8,35 ms (×11,0) | 1,9 Mo | 46 459 |
| gobl.de | 20 | 1,64 ms (×66,5) | 2,57 ms (×58,3) | 23,96 ms (×31,7) | 981 Ko | 15 543 |
| papierleicht | 6 (réf.) | 13,71 ms (×556,3) | 24,28 ms (×550,4) | 14,55 ms (×19,2) | 65,6 Mo | 254 560 |

ZeRechnung signale les 6 mêmes fichiers que papierleicht et pdf0 : BR-CL-25 sur deux exemples (adresse électronique au schéma 9958), CII-SR-465 sur les quatre exemples XRECHNUNG. Les règles citées par chaque validateur sont dans la [section 6 de la grille](Grille-de-la-norme#6-résultats-mesurés-sur-le-corpus-officiel).

Sur le XML de 1,3 Mo, le temps des autres librairies est presque entièrement celui du parsing de la pièce jointe en base64 : elles sont toutes proches du plancher `encoding/xml` (6,93 ms). ZeRechnung valide ce fichier en 757 µs. Sa validation travaille sur l'arbre XML et vérifie le base64 sans le décoder. C'est pourquoi elle prend moins de temps que son parsing jusqu'au modèle (1,11 ms), qui décode la pièce jointe.

### Écriture XML

| Librairie | 13 Ko | 19 Ko | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- |
| **ZeRechnung** | **3,3 µs** | **5,4 µs** | 8 Ko | 1 |
| fX | 20,3 µs (×6,2) | 36,0 µs (×6,7) | 32 Ko | 175 |
| dotwave | 20,4 µs (×6,2) | 33,4 µs (×6,2) | 34 Ko | 361 |
| speedata | 27,1 µs (×8,2) | 49,0 µs (×9,2) | 44 Ko | 988 |
| DCNWS | 36,0 µs (×10,9) | 70,9 µs (×13,2) | 72 Ko | 1 130 |
| kanjo | 101 µs (×30,6) | 175 µs (×32,6) | 547 Ko | 826 |
| andee | 300 µs (×91,1) | 531 µs (×99,1) | 165 Ko | 2 980 |
| taha | 653 µs (×198,3) | 1,29 ms (×241,3) | 812 Ko | 341 |

### Injection du XML dans un PDF existant

| Librairie | hôte à flux xref | hôte à xref classique | Mémoire/op (xref classique) | Allocations/op |
| --- | --- | --- | --- | --- |
| **ZeRechnung** | **98,7 µs** | **96,2 µs** | 249 Ko | 438 |
| kanjo | PDF cassé | 340 µs (×3,5) | 739 Ko | 3 213 |
| DCNWS | 1,70 ms (×17,2) | 406 µs (×4,2) | 2,5 Mo | 6 157 |
| pdfcpu (recette du banc) | 451 µs (×4,6) | 428 µs (×4,4) | 1,5 Mo | 3 840 |
| pdf0 | 529 µs (×5,4) | 453 µs (×4,7) | 912 Ko | 9 390 |
| andee | PDF cassé | 565 µs (×5,9) | 2,0 Mo | 6 913 |
| gopdfattach | 1,18 ms (×11,9) | 1,08 ms (×11,2) | 5,2 Mo | 7 992 |
| dotwave | 1,15 ms (×11,7) | 1,10 ms (×11,4) | 4,9 Mo | 8 797 |
| litho | 35,41 ms (×358,7) | 35,09 ms (×364,6) | 34,7 Mo | 394 045 |

« PDF cassé » : la librairie renvoie un PDF sans erreur, mais ce PDF ne se relit pas. andee et kanjo réécrivent l'hôte et perdent les objets rangés dans des flux d'objets : le fichier passe de 144 Ko à 25 Ko et référence des objets absents. litho fait plus qu'injecter : il remédie le PDF en PDF/A et le réécrit entièrement. ZeRechnung conserve les octets de l'hôte et ajoute une mise à jour incrémentale, ce qui garde valide une signature existante. Son injection a pris 11 % depuis le 17 novembre (86,7 et 89,2 µs) et alloue 438 objets au lieu de 301.

### Contrôle complet d'un PDF Factur-X

| Librairie | 149 Ko | 1,1 Mo | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- |
| **ZeRechnung** | **832 µs** | **860 µs** | 701 Ko | 2 376 |
| DCNWS | 1,11 ms (×1,3) | 3,43 ms (×4,0) | 896 Ko | 24 617 |
| pdf0 | 2,22 ms (×2,7) | 2,56 ms (×3,0) | 1,8 Mo | 7 536 |
| papierleicht | 14,03 ms (×16,9) | 17,04 ms (×19,8) | 66,0 Mo | 255 047 |
| litho | 20,20 ms (×24,3) | 21,40 ms (×24,9) | 16,7 Mo | 298 499 |

Le contrôle de ZeRechnung est passé de 74,2 µs (17 novembre) à 832 µs, et de 508 à 2 376 allocations. Il vérifie désormais les exigences PDF/A sur tout le fichier ([critère P9 de la grille](Grille-de-la-norme#4-zerechnung-face-à-la-grille), [PR #73](https://github.com/ritoon/zerechnung/pull/73)) : il lit chaque objet, le contenu des pages et les programmes de police (CFF, TrueType, OpenType), et contrôle les images JPEG 2000. Ces contrôles attrapent ce que veraPDF rejetterait et restent toujours actifs. Il reste le plus rapide des cinq, mais n'a plus que 1,3 fois d'avance sur DCNWS.

## Allocations par appel

Ce tableau donne, pour un appel de chaque opération, les octets alloués et le nombre d'allocations, tels que `go test -benchmem` les compte (médiane des exécutions). C'est toute la mémoire que l'appel demande, y compris ce qu'il libère avant de rendre la main : le travail laissé au ramasse-miettes. Ce n'est pas la mémoire qu'occupe le processus, qui dépend aussi du runtime et du réglage du ramasse-miettes. Les tableaux de temps donnent les mêmes chiffres pour leur première colonne. En gras : le moins d'octets alloués de la colonne.

| Librairie | Extraction, PDF de 149 Ko | Lecture, XML de 13 Ko | Validation, XML de 13 Ko | Validation, XML de 1,3 Mo | Écriture, XML de 13 Ko | Injection, hôte à flux xref | Contrôle, PDF de 149 Ko |
|---|---|---|---|---|---|---|---|
| **ZeRechnung (ce dépôt)** | **39 Ko · 228** | **28 Ko · 104** | **23 Ko · 75** | **1,3 Mo · 159** | **8 Ko · 1** | **245 Ko · 456** | **701 Ko · 2 376** |
| andee | 658 Ko · 4 390 | 78 Ko · 1 326 | 100 Ko · 2 166 | 7,8 Mo · 2 284 | 165 Ko · 2 980 | — | — |
| angelo | 628 Ko · 3 303 | 56 Ko · 1 268 | 91 Ko · 1 912 | 4,1 Mo · 2 133 | — | — | — |
| DCNWS | 184 Ko · 4 926 | 128 Ko · 2 079 | 624 Ko · 15 279 | 7,1 Mo · 15 945 | 72 Ko · 1 130 | 3,7 Mo · 44 347 | 896 Ko · 24 617 |
| dotwave | 628 Ko · 3 304 | 64 Ko · 1 253 | — | — | 34 Ko · 361 | 5,0 Mo · 8 855 | — |
| fX | 628 Ko · 3 305 | 53 Ko · 1 165 | 58 Ko · 1 224 | 4,1 Mo · 1 506 | 32 Ko · 175 | — | — |
| gobl.de | — | 256 Ko · 5 246 | 981 Ko · 15 543 | 11,1 Mo · 17 829 | — | — | — |
| gopdfattach | 651 Ko · 3 136 | — | — | — | — | 5,3 Mo · 8 043 | — |
| kanjo | 628 Ko · 3 308 | 99 Ko · 2 036 | 120 Ko · 2 106 | 8,1 Mo · 2 535 | 547 Ko · 826 | — | — |
| litho | 585 Ko · 826 | — | — | — | — | 35,1 Mo · 394 412 | 16,7 Mo · 298 499 |
| papierleicht | 417 Ko · 490 | — | 65,6 Mo · 254 560 | 24,1 Mo · 54 181 | — | — | 66,0 Mo · 255 047 |
| pdf0 | — | — | 67 Ko · 1 462 | 6,6 Mo · 1 842 | — | 1,3 Mo · 9 593 | 1,8 Mo · 7 536 |
| pdfcpu | 613 Ko · 3 629 | — | — | — | — | 1,5 Mo · 3 896 | — |
| speedata | 401 Ko · 318 | 331 Ko · 4 531 | 1,9 Mo · 46 459 | 11,4 Mo · 59 403 | 44 Ko · 988 | — | — |
| taha | — | 209 Ko · 1 237 | 209 Ko · 1 246 | 20,3 Mo · 1 562 | 812 Ko · 341 | — | — |
| *plancher : jetons `encoding/xml`* |  | *31 Ko · 711* |  |  |  |  |  |

- **ZeRechnung alloue le moins sur les sept opérations, en octets comme en nombre d'allocations.** Face à la plus sobre des autres librairies, il fait de 1,4 fois moins d'allocations (extraction : 228 contre 318 pour speedata) à 175 fois moins (écriture : 1 contre 175 pour fX).
- **Lire une facture de 13 Ko demande 104 allocations et 28 Ko.** Le plus sobre des autres, fX, en fait 1 165 pour 53 Ko. Le seul découpage en jetons par `encoding/xml` en fait déjà 711 : le lecteur dédié de ZeRechnung prend les textes tels quels dans l'entrée et remplit le modèle sans réflexion.
- **Valider la même facture demande 75 allocations et 23 Ko**, contre 1 462 allocations et 67 Ko pour pdf0, le seul autre validateur aux verdicts exacts, et 254 560 allocations et 65,6 Mo pour papierleicht, qui exécute les XSLT officiels. La validation fait moins d'allocations que la lecture : elle travaille sur l'arbre XML sans construire le modèle.
- **Écrire le XML tient en une seule allocation de 8 Ko**, le tampon de sortie. fX en fait 175, DCNWS 1 130.
- **Injecter demande 456 allocations et 245 Ko**, contre 3 896 et 1,5 Mo pour la recette pdfcpu et 9 593 et 1,3 Mo pour pdf0 : la mise à jour incrémentale n'écrit que les objets nouveaux. litho, qui réécrit tout le PDF, en fait 394 412 pour 35,1 Mo.
- **Le contrôle complet, désormais dix fois plus lent qu'au 17 novembre, reste sobre en mémoire** : 2 376 allocations et 701 Ko, contre 24 617 allocations et 896 Ko pour DCNWS, et 7 536 allocations et 1,8 Mo pour pdf0.
- **Sur le XML de 1,3 Mo, ZeRechnung alloue 1,3 Mo en 159 allocations** : l'arbre garde le texte du fichier, mais la pièce jointe en base64 n'est ni copiée en morceaux ni décodée. Les autres allouent de 4,1 à 24,1 Mo.

## Où passe le temps

1. **`encoding/xml`.** Toutes les autres librairies qui ont un modèle passent par `encoding/xml` (Unmarshal ou jetons). Leur meilleur parsing (116 µs) n'est que 1,2 fois au-dessus du simple découpage en jetons (96 µs) : un meilleur usage d'`encoding/xml` ne peut pas faire beaucoup mieux. ZeRechnung le remplace par un lecteur dédié :
   - un seul passage sur les octets, sans jetons intermédiaires ;
   - des textes pris tels quels dans l'entrée quand ils ne contiennent ni référence ni retour chariot ;
   - un modèle rempli sans réflexion.

   Ce lecteur accepte exactement les documents qu'acceptait `encoding/xml` et construit le même arbre ; un fuzzing différentiel le vérifie (233 millions d'exécutions sans écart).
2. **La lecture complète du PDF.** pdfcpu lit, décode et valide tous les objets du fichier avant de rendre une pièce jointe. Son temps croît avec la taille du PDF (329 µs pour 149 Ko, 2,5 ms pour 1,1 Mo). Un lecteur paresseux part de la table xref et ne résout que le Catalog, l'arbre des noms, `/AF` et le flux de la facture : litho reste à 153 µs sur 1,1 Mo, ZeRechnung à 33 µs. Le contrôle complet de ZeRechnung, lui, lit désormais tout le fichier pour vérifier le PDF/A : c'est l'essentiel de ses 832 µs.
3. **Les schematrons exécutés à la volée.** papierleicht exécute les XSLT officiels avec un moteur XSLT 3.0 en Go : 255 000 allocations et 66 Mo par facture. DCNWS interprète les schematrons avec son propre moteur XPath : il est 6 fois plus lent que pdf0, qui génère du code Go à partir des mêmes règles et rend les mêmes verdicts en 128 µs. ZeRechnung réécrit lui aussi les règles en Go et les évalue sur l'arbre XML : mêmes verdicts en 25 µs.
4. **La réécriture complète du PDF.** Les librairies qui réécrivent tout le fichier pour ajouter une pièce jointe paient le coût de sérialiser 144 Ko et plusieurs milliers d'objets. Une mise à jour incrémentale n'écrit que les objets nouveaux ou modifiés (FileSpec, flux de la facture, arbre des noms, Catalog, XMP) et une nouvelle section xref. C'est ce que fait ZeRechnung : 96 µs sur l'hôte à xref classique, 99 µs sur l'hôte à flux xref.

## Objectifs et résultats de ZeRechnung

Les objectifs partaient du meilleur résultat **correct** mesuré pour chaque opération chez les autres librairies. ZeRechnung est mesuré avec le même harnais, sur la même machine, le même jour.

| Opération | Meilleur des autres (correct) | Objectif | ZeRechnung | Gain |
|---|---|---|---|---|
| Extraction, PDF de 149 Ko | 72,6 µs (speedata via pdfdisassembler) | ≤ 40 µs | **30,0 µs** | ×2,4 |
| Extraction, PDF de 1,1 Mo | 153 µs (litho) | ≤ 60 µs, quelle que soit la taille du PDF | **32,8 µs** | ×4,7 |
| Parsing, XML de 13 Ko | 116 µs (angelo) | ≤ 50 µs | **18,2 µs** | ×6,4 |
| Validation EN 16931 + Factur-X + BR-FR, XML de 13 Ko | 128 µs (pdf0, sans BR-FR) | ≤ 100 µs, avec les 59 règles BR-FR | **38,4 µs** avec BR-FR ; 24,6 µs sans | ×3,3 (×5,2 sans BR-FR) |
| Écriture, XML de 13 Ko | 20,3 µs (fX) | ≤ 15 µs | **3,3 µs** | ×6,2 |
| Injection, PDF de 144 Ko | 529 µs (pdf0, hôte à flux xref) | ≤ 150 µs, mise à jour incrémentale | **98,7 µs** | ×5,4 |
| Contrôle complet, PDF de 149 Ko | 1,11 ms (DCNWS) | ≤ 300 µs | 832 µs, **non atteint** | ×1,3 |

Les objectifs de temps sont atteints, sauf celui du contrôle complet : 832 µs pour 300 µs visés, depuis que le contrôle vérifie le PDF/A sur tout le fichier (il était de 74,2 µs le 17 novembre). Ailleurs, la marge va de 1,3 fois (extraction du PDF de 149 Ko) à 4,5 fois (écriture). La validation avec BR-FR est mesurée à part, avec le même harnais et `Rules: Default | France` (6 exécutions) : 38,4 µs sur le XML de 13 Ko (205 allocations, 35 Ko), 61,7 µs sur celui de 19 Ko, contre 33,6 et 55,1 µs le 17 novembre. Le banc commun utilise les règles par défaut.

Et sans compromis sur l'exactitude :

- **104 PDF sur 104 extraits** : atteint.
- **Les mêmes verdicts que les artefacts officiels sur les 26 XML valides** : atteint, avec les 6 mêmes fichiers signalés que papierleicht. Les cas négatifs du corpus ne sont pas comparés par ce banc. Ils le sont par la CI du dépôt, contre KoSIT et Mustang (critère DE3 de la [grille](Grille-de-la-norme#4-zerechnung-face-à-la-grille)).
- **Une injection correcte quelle que soit la structure du PDF hôte** : vérifiée par le banc sur une table xref classique et sur un hôte à flux xref et flux d'objets. Les hôtes qui contiennent déjà des mises à jour incrémentales ne sont pas couverts par ce banc.
- **Aucun verrou global** : la librairie n'a aucun mutex. L'état partagé se limite à des `sync.Pool` de tampons de décompression, une table initialisée une seule fois (`sync.Once`) et le cache d'internement du lecteur XML, sans verrou (opérations atomiques). Le débit en parallèle n'est pas encore mesuré. Depuis la [PR #151](https://github.com/ritoon/zerechnung/pull/151), `Check` reste sans verrou ; seul le cache de polices d'un `Checker`, facultatif, est protégé par un mutex, et les tables des schémas et des jeux de règles sont construites au premier usage (`sync.OnceValue`).

## Depuis la campagne

Les issues [#94](https://github.com/ritoon/zerechnung/issues/94) et [#95](https://github.com/ritoon/zerechnung/issues/95) ont repris les coûts que la campagne a mis en évidence ([PR #151](https://github.com/ritoon/zerechnung/pull/151), fusionnée en [`cf8e8e4`](https://github.com/ritoon/zerechnung/commit/cf8e8e4fca571b450b7190227fd3ec28c2406e45)). Les chiffres ci-dessous viennent des benchmarks du dépôt (`go test -bench`, Apple M4 Pro, Go 1.27.4), pas du harnais : ils ne se comparent pas directement aux tableaux de cette page. Avant : le commit [`9b9f489`](https://github.com/ritoon/zerechnung/commit/9b9f489), qui contrôlait déjà le PDF de 149 Ko en 567 µs au lieu des 832 µs de la campagne grâce aux PR #91 et #112.

| Opération | Avant (`9b9f489`) | Après |
|---|---|---|
| Contrôle complet, PDF de 149 Ko | 567 µs · 173 Ko · 1 461 allocations | 567 µs · 160 Ko · 854 allocations |
| Contrôle complet avec un `Checker`, mêmes polices | — (567 µs sans cache) | **330 µs** (−42 %) |
| Contrôle `PDFABasic`, PDF de 149 Ko | 81 µs · 582 allocations | 83 µs · 536 allocations |
| Extraction, PDF de 149 Ko | 25,1 µs · 39 Ko · 229 allocations | **23,4 µs** · 36 Ko · 187 allocations |
| Lire et valider le XML de 13 Ko | 40 µs · 179 allocations (`cii.Parse` puis `validate.XML`) | **30 µs** · 109 allocations (`validate.Parse`) |
| Lire et contrôler le PDF de 149 Ko, `PDFABasic` | 131 µs (`Read` puis `Check`) | **87 µs** (`ReadAndCheck`) |
| Import du package, bibliothèque standard comprise | 2,9 Mo · 25 654 allocations · 1,8 ms | **180 Ko** · 1 262 allocations · 0,3 ms |
| Import du package, paquets du module seuls | 2,8 Mo · 25 384 allocations | **125 Ko** · 995 allocations |

- **Le cache des polices** : les factures d'un même émetteur embarquent les mêmes polices, et les décompresser prend la moitié du contrôle complet. Un `Checker` les garde, clé SHA-256 : 34 µs pour hacher les trois polices, contre 7 µs avec `hash/maphash`, mais aucune collision possible, donc aucun verdict faux. Le serveur HTTP en partage un.
- **Le décompresseur Flate** : 777 Mo/s sur les polices, 1,20 Go/s sur le XML, 1,12 Go/s sur les flux de contenu, 819 Mo/s sur les flux d'objets. L'objectif de 800 Mo/s sur les polices n'est pas atteint : le temps part dans la chaîne des recherches de table, et des tables primaires plus grandes coûtent plus qu'elles ne rapportent.
- **L'import** : les tables sont construites au premier document de leur format, ce qui ajoute environ 0,2 ms à la première facture de chaque format dans un processus neuf.
- **La commande `zerechnung`** est compilée avec un profil CPU (PGO) : −2,9 % sur les fichiers de `testdata`, −1,4 % sur le corpus.
- **Des budgets d'allocations** font échouer les tests si `Extract`, `Check`, `cii.Parse` ou `validate.XML` alloue nettement plus (voir [[Testing|Testing#cost-budgets]]).
- **Reste lent** : la validation de la facture `EN16931_Einfach` en UBL (6 Ko) prend 208 µs et 6 700 allocations, contre 22 µs et 80 allocations pour la même facture en CII (13 Ko). Les chemins des règles de syntaxe UBL-CR sont découpés à chaque nœud du document.

## Reproduire

Le harnais a son propre dépôt, [ritoon/invoice-bench](https://github.com/ritoon/invoice-bench), dossier [`ecosystem`](https://github.com/ritoon/invoice-bench/tree/main/ecosystem). Son [README](https://github.com/ritoon/invoice-bench/blob/main/ecosystem/README.md) détaille l'organisation, l'appel de chaque librairie et les particularités connues.

```bash
git clone https://github.com/ritoon/invoice-bench.git
cd invoice-bench/ecosystem
./run.sh setup     # corpus ZUGFeRD (sparse), clone de solarpush/fX, PDF hôtes
./run.sh survey    # exactitude sur tout le corpus
./run.sh bench     # benchmarks (COUNT=3, BENCHTIME=1s par défaut)
./run.sh report    # tableaux Markdown dans results/<date>/tables.md
```

Pour ne remesurer que ZeRechnung, comme pour les chiffres de cette page :

```bash
COUNT=6 ./run.sh bench facturx
```

Le module `facturx` mesure la version de ZeRechnung que requiert son `go.mod`. Pour mesurer un clone local à la place, une branche avant sa fusion par exemple : `ZERECHNUNG_DIR=~/src/zerechnung COUNT=6 ./run.sh bench facturx`. La sortie `bench_facturx.txt` commence par la version mesurée.

Prérequis : Go 1.26 ou plus récent (le script positionne `GOTOOLCHAIN=auto`, qui télécharge Go 1.27 pour les modules qui l'exigent), git et un accès réseau. Une campagne complète prend une dizaine de minutes sur un Apple M4 Pro.

Les sorties brutes de la campagne du 22 novembre 2026 sont dans `results/2026-11-22/` : `bench_*.txt` pour les temps et les allocations (6 exécutions pour ZeRechnung), `survey_*.txt` pour l'exactitude. La mesure avec BR-FR a été faite par un benchmark temporaire, hors du harnais. Les sorties des campagnes précédentes restent dans `results/2026-11-17/` (v0.1.0) et `results/2026-11-16/`.
