> Mesures réalisées le 16 novembre 2026 sur quatorze librairies Go existantes et sur ZeRechnung, avec le même harnais et sur la même machine. La liste des librairies, leurs licences et ce qu'elles couvrent de la norme sont sur la page [[Grille de la norme|Grille-de-la-norme]]. Les librairies TypeScript, Python et Rust sont comparées sur la page [[Benchmarks : autres langages|Benchmarks-autres-langages]].

## Ce qu'il faut retenir

- **ZeRechnung est le plus rapide sur les six opérations, sans rien céder sur l'exactitude.** Il extrait le XML en 28 µs, parse en 15 µs, valide en 23 µs, écrit en 2,7 µs, injecte en 80 µs et contrôle un PDF complet en 55 µs : de 2,6 à 21,5 fois plus vite que la meilleure des autres librairies, selon l'opération (détail dans [Objectifs et résultats de ZeRechnung](#objectifs-et-résultats-de-zerechnung)). Il extrait les 104 PDF du corpus et signale exactement les 6 factures valides que signalent les artefacts officiels.
- **Les autres librairies butent sur `encoding/xml`.** Elles lisent une facture de 13 Ko en 126 à 260 µs (623 µs pour gobl.de), alors que le simple découpage en jetons par `encoding/xml` prend déjà 94 µs. Avec son lecteur XML dédié, ZeRechnung lit la même facture jusqu'au modèle Go en 14,7 µs, six fois moins que ce plancher.
- **Parmi les autres, le validateur le plus rapide qui donne les bons résultats est pdf0/formalis** : 132 µs pour une facture de 13 Ko, avec exactement les mêmes verdicts que les artefacts officiels. papierleicht, qui exécute ces artefacts en XSLT, rend les mêmes verdicts en 15 ms et alloue 66 Mo par facture. fX est un peu plus rapide que pdf0, mais rejette les 26 factures valides du corpus.
- **L'extraction dépend surtout du lecteur PDF.** Les lecteurs paresseux, qui ne lisent que les objets utiles, extraient le XML d'un PDF de 1,1 Mo en 34 µs (ZeRechnung), 152 µs (litho) ou 241 µs (speedata via pdfdisassembler). pdfcpu analyse et valide tout le fichier : 2,5 ms, seize fois plus que litho. Il échoue en plus sur 29 des 104 PDF du corpus.
- **L'injection coûte de 0,35 à 2 ms pour la plupart des librairies, et 36 ms pour litho**, qui remédie et réécrit tout le PDF. ZeRechnung, qui ajoute une mise à jour incrémentale, injecte en 77 à 80 µs sur les deux PDF hôtes. Parmi les autres, pdf0 est la plus rapide des librairies qui réussissent sur les deux hôtes (545 µs, autant que la recette bas niveau pdfcpu écrite pour ce banc). kanjo la bat sur un PDF à table xref classique, mais produit un PDF cassé quand l'hôte utilise des flux d'objets, comme andee.
- **Le contrôle complet d'un PDF Factur-X** (conteneur, XMP, XML, règles) prend 55 µs avec ZeRechnung, 1,2 ms avec DCNWS, 2,4 ms avec pdf0, 15 ms avec papierleicht et 21 ms avec litho.

## Méthode

### Environnement

| | |
|---|---|
| Machine | Apple M4 Pro, 14 cœurs, 24 Go de mémoire |
| Système | macOS 26.6.2 |
| Go | 1.26.4 ; 1.27.0 pour DCNWS et pdf0, 1.27.3 pour litho (versions minimales exigées par ces modules) |
| Commande | `go test -run xxx -bench . -benchmem -count 3 -benchtime 1s` |
| Valeur retenue | médiane des 3 exécutions |
| ZeRechnung | mesuré le même jour, sur la même machine, avec `COUNT=6 ./run.sh bench facturx` (médiane des 6 exécutions) |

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

Les validations n'ont pas toutes la même portée. pdf0/formalis, papierleicht et DCNWS appliquent l'équivalent des schematrons officiels ; speedata applique environ 180 règles métier et 580 contrôles de syntaxe ; angelo et fX quelques dizaines de contrôles. ZeRechnung applique ses règles par défaut : schéma du profil, 793 assertions EN 16931 des artefacts CEN, règles de profil Factur-X, et règles BR-DE pour les factures XRECHNUNG ; les règles françaises BR-FR, en option, sont mesurées à part (voir [plus bas](#objectifs-et-résultats-de-zerechnung)). La colonne « Valides signalées » indique combien des 26 factures officielles valides chaque validateur rejette (voir la [section 5 de la grille](Grille-de-la-norme#5-résultats-mesurés-sur-le-corpus-officiel)).

### Versions mesurées

ZeRechnung : branche `main` après la [PR n° 3](https://github.com/ritoon/zerechnung/pull/3) (lecteur XML dédié) · speedata/einvoice v0.0.23 et speedata/pdfdisassembler v0.0.9 · andeedotnet/go-xinvoice et go-xinvoice-pdf v0.1.4 · dotwavehq/go-einvoice v0.7.1 (pdfcpu v0.11.1) · invopop/gobl.de.xinvoice v0.0.10 · angelodlfrtr/go-invoice-generator v0.8.0 · papierleicht/go-e-rechnung-validator v0.1.0 · DCNWS/invoicekit.go v0.2.13 · mgilbir/pdf0 v0.9.1 et formalis v0.3.1 · gotenberg/litho v0.0.12 · cyprienbrisset/kanjo v0.3.2 · tahayassine/facturx-go v0.1.0 · solarpush/fX v1.4.0 + 6 commits (`1314f3d`, compilé depuis un clone : l'archive du module est refusée par `go get` à cause d'un nom de fichier invalide) · MarlinKuhn/gopdfattach v0.0.3 · pdfcpu v0.16.4.

## Planchers de référence

Ces mesures ne font aucun travail utile. Elles donnent la limite qu'une approche fondée sur `encoding/xml` ne peut pas franchir.

| Mesure | Temps | Débit | Allocations |
|---|---|---|---|
| `encoding/xml` RawToken sur le XML de 13 Ko | 94 µs | 137 Mo/s | 711 |
| `encoding/xml` RawToken sur le XML de 19 Ko | 149 µs | 127 Mo/s | 1 243 |
| `encoding/xml` RawToken sur le XML de 1,3 Mo | 6,47 ms | 202 Mo/s | 895 |
| Copie mémoire du PDF de 149 Ko | 2,0 µs | — | 0 |

ZeRechnung n'utilise pas `encoding/xml` et passe sous ces planchers : il lit le XML de 13 Ko jusqu'au modèle Go en 14,7 µs (80 allocations), celui de 19 Ko en 25,9 µs et celui de 1,3 Mo en 1,12 ms.

## Résultats

Dans chaque tableau, le meilleur temps est en gras ; « ×n » indique l'écart avec ce meilleur temps. Les lignes sont triées sur la première colonne de mesure (sur l'hôte à xref classique pour l'injection), et les colonnes mémoire et allocations portent sur cette même colonne.

### Extraction du XML

| Librairie | EN 16931, 149 Ko | EN 16931, 1,1 Mo | MINIMUM FNFE, 89 Ko | EXTENDED ZF 2.0, 157 Ko | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- | --- | --- |
| **ZeRechnung** | **28,1 µs** | **33,8 µs** | **9,5 µs** | **32,6 µs** | 38 Ko | 212 |
| speedata | 74,5 µs (×2,6) | 241 µs (×7,1) | 26,5 µs (×2,8) | 84,6 µs (×2,6) | 401 Ko | 318 |
| litho | 107 µs (×3,8) | 152 µs (×4,5) | 52,8 µs (×5,6) | 116 µs (×3,5) | 585 Ko | 826 |
| papierleicht | 115 µs (×4,1) | 2,50 ms (×74,1) | 35,9 µs (×3,8) | 123 µs (×3,8) | 417 Ko | 490 |
| DCNWS | 216 µs (×7,7) | 2,44 ms (×72,3) | 111 µs (×11,7) | 208 µs (×6,4) | 184 Ko | 4 926 |
| pdfcpu | 332 µs (×11,8) | 2,47 ms (×73,1) | 228 µs (×24,0) | échec | 613 Ko | 3 628 |
| fX | 345 µs (×12,3) | 2,51 ms (×74,4) | 244 µs (×25,7) | échec | 628 Ko | 3 304 |
| kanjo | 361 µs (×12,9) | 2,79 ms (×82,7) | 259 µs (×27,3) | échec | 628 Ko | 3 307 |
| dotwave | 377 µs (×13,4) | 2,74 ms (×81,2) | 253 µs (×26,6) | échec | 628 Ko | 3 304 |
| angelo | 390 µs (×13,9) | 2,70 ms (×79,8) | 276 µs (×29,1) | échec | 628 Ko | 3 302 |
| gopdfattach | 392 µs (×13,9) | 557 µs (×16,5) | échec | 411 µs (×12,6) | 651 Ko | 3 135 |
| andee | 523 µs (×18,6) | 719 µs (×21,3) | 545 µs (×57,5) | échec | 660 Ko | 4 399 |
| taha | échec | échec | 2,85 ms (×300,5) | échec | — | — |

Les échecs sont ceux décrits sur la page de la grille : pdfcpu (et toutes les librairies qui l'utilisent) refuse `/AFRelationship` dans un PDF 1.3, gopdfattach rejette la date `ModDate` des exemples FNFE, et taha cherche le XML par expression régulière dans les octets bruts, ce qui ne marche pas quand le flux est compressé. pdf0 n'expose pas d'extraction seule : il n'apparaît que dans le contrôle complet.

### Parsing XML → modèle

| Librairie | 13 Ko | 19 Ko | 1,3 Mo | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- | --- |
| **ZeRechnung** | **14,7 µs** | **25,9 µs** | **1,12 ms** | 26 Ko | 80 |
| fX | 126 µs (×8,6) | 200 µs (×7,7) | 6,95 ms (×6,2) | 53 Ko | 1 165 |
| angelo | 128 µs (×8,7) | 204 µs (×7,9) | 7,22 ms (×6,4) | 56 Ko | 1 268 |
| taha | 147 µs (×10,0) | 239 µs (×9,2) | 9,30 ms (×8,3) | 209 Ko | 1 237 |
| dotwave | 151 µs (×10,3) | 224 µs (×8,6) | 7,31 ms (×6,5) | 64 Ko | 1 253 |
| DCNWS | 174 µs (×11,8) | 260 µs (×10,0) | 7,55 ms (×6,7) | 128 Ko | 2 079 |
| andee | 180 µs (×12,3) | 256 µs (×9,9) | 7,03 ms (×6,2) | 78 Ko | 1 326 |
| speedata | 225 µs (×15,3) | 365 µs (×14,1) | 7,56 ms (×6,7) | 331 Ko | 4 531 |
| kanjo | 257 µs (×17,5) | 392 µs (×15,1) | 13,80 ms (×12,3) | 99 Ko | 2 036 |
| gobl.de | 623 µs (×42,4) | 950 µs (×36,7) | 23,99 ms (×21,3) | 274 Ko | 6 251 |

pdf0, papierleicht et litho n'ont pas de modèle de facture. Un parsing rapide ne dit rien de sa fidélité : fX perd la ventilation de TVA, taha stocke les montants en centimes entiers.

### Validation

| Librairie | Valides signalées /26 | 13 Ko | 19 Ko | 1,3 Mo | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- | --- | --- |
| **ZeRechnung** | 6 (= réf.) | **22,8 µs** | **40,4 µs** | **744 µs** | 23 Ko | 75 |
| fX | 26 | 126 µs (×5,5) | 202 µs (×5,0) | 6,90 ms (×9,3) | 58 Ko | 1 225 |
| pdf0 | 6 (= réf.) | 132 µs (×5,8) | 208 µs (×5,1) | 7,40 ms (×9,9) | 67 Ko | 1 462 |
| taha | 15 | 150 µs (×6,6) | 242 µs (×6,0) | 9,41 ms (×12,6) | 209 Ko | 1 246 |
| angelo | 4 | 159 µs (×7,0) | 236 µs (×5,9) | 7,01 ms (×9,4) | 91 Ko | 1 912 |
| andee | 22 | 211 µs (×9,3) | 310 µs (×7,7) | 7,25 ms (×9,7) | 100 Ko | 2 166 |
| kanjo | 9 | 297 µs (×13,0) | 433 µs (×10,7) | 13,74 ms (×18,5) | 120 Ko | 2 106 |
| DCNWS | 2 | 798 µs (×35,0) | 1,31 ms (×32,5) | 8,15 ms (×11,0) | 624 Ko | 15 279 |
| speedata | 0 | 1,34 ms (×58,8) | 2,30 ms (×57,0) | 9,21 ms (×12,4) | 1,9 Mo | 46 462 |
| gobl.de | 20 | 1,88 ms (×82,6) | 2,99 ms (×74,1) | 26,07 ms (×35,0) | 1,0 Mo | 17 558 |
| papierleicht | 6 (réf.) | 15,01 ms (×657,6) | 26,36 ms (×653,2) | 15,75 ms (×21,2) | 65,6 Mo | 254 579 |

ZeRechnung signale les 6 mêmes fichiers que papierleicht et pdf0 : BR-CL-25 sur deux exemples (adresse électronique au schéma 9958), CII-SR-465 sur les quatre exemples XRECHNUNG. Les règles citées par chaque validateur sont dans la [section 5 de la grille](Grille-de-la-norme#5-résultats-mesurés-sur-le-corpus-officiel).

Sur le XML de 1,3 Mo, le temps des autres librairies est presque entièrement celui du parsing de la pièce jointe en base64 : elles sont toutes proches du plancher `encoding/xml` (6,47 ms). ZeRechnung valide ce fichier en 744 µs. Sa validation travaille sur l'arbre XML et vérifie le base64 sans le décoder, d'où un temps inférieur à celui de son parsing jusqu'au modèle (1,12 ms), qui décode la pièce jointe.

### Écriture XML

| Librairie | 13 Ko | 19 Ko | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- |
| **ZeRechnung** | **2,7 µs** | **4,5 µs** | 8 Ko | 1 |
| fX | 20,7 µs (×7,6) | 37,7 µs (×8,4) | 32 Ko | 175 |
| dotwave | 23,4 µs (×8,6) | 38,5 µs (×8,6) | 34 Ko | 361 |
| speedata | 32,4 µs (×11,8) | 56,5 µs (×12,6) | 44 Ko | 988 |
| DCNWS | 37,4 µs (×13,7) | 75,7 µs (×16,9) | 72 Ko | 1 130 |
| kanjo | 95,9 µs (×35,1) | 173 µs (×38,7) | 547 Ko | 826 |
| andee | 315 µs (×115,1) | 577 µs (×128,9) | 165 Ko | 2 980 |
| taha | 657 µs (×240,1) | 1,31 ms (×293,2) | 812 Ko | 341 |

### Injection du XML dans un PDF existant

| Librairie | hôte à flux xref | hôte à xref classique | Mémoire/op (xref classique) | Allocations/op |
| --- | --- | --- | --- | --- |
| **ZeRechnung** | **79,9 µs** | **77,1 µs** | 229 Ko | 289 |
| kanjo | PDF cassé | 355 µs (×4,6) | 739 Ko | 3 211 |
| DCNWS | 1,90 ms (×23,8) | 425 µs (×5,5) | 2,5 Mo | 6 157 |
| pdf0 | 545 µs (×6,8) | 464 µs (×6,0) | 912 Ko | 9 390 |
| pdfcpu (recette du banc) | 543 µs (×6,8) | 506 µs (×6,6) | 1,4 Mo | 3 844 |
| andee | PDF cassé | 619 µs (×8,0) | 1,8 Mo | 6 918 |
| gopdfattach | 1,13 ms (×14,1) | 1,06 ms (×13,7) | 4,2 Mo | 7 997 |
| dotwave | 1,36 ms (×17,0) | 1,30 ms (×16,8) | 3,9 Mo | 8 813 |
| litho | 35,96 ms (×449,8) | 35,68 ms (×462,8) | 35,3 Mo | 392 773 |

« PDF cassé » : la librairie renvoie un PDF sans erreur, mais ce PDF ne se relit pas. andee et kanjo réécrivent l'hôte et perdent les objets rangés dans des flux d'objets : le fichier passe de 144 Ko à 25 Ko et référence des objets absents. litho fait plus qu'injecter : il remédie le PDF en PDF/A et le réécrit entièrement. ZeRechnung conserve les octets de l'hôte et ajoute une mise à jour incrémentale, ce qui garde valide une signature existante.

### Contrôle complet d'un PDF Factur-X

| Librairie | 149 Ko | 1,1 Mo | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- |
| **ZeRechnung** | **54,8 µs** | **70,5 µs** | 68 Ko | 301 |
| DCNWS | 1,18 ms (×21,5) | 3,34 ms (×47,3) | 896 Ko | 24 617 |
| pdf0 | 2,37 ms (×43,2) | 2,70 ms (×38,3) | 1,8 Mo | 7 536 |
| papierleicht | 15,29 ms (×278,9) | 18,19 ms (×257,9) | 66,0 Mo | 255 058 |
| litho | 20,61 ms (×375,9) | 21,73 ms (×308,0) | 16,7 Mo | 298 498 |

## Où passe le temps

1. **`encoding/xml`.** Toutes les autres librairies qui ont un modèle passent par `encoding/xml` (Unmarshal ou jetons). Leur meilleur parsing (126 µs) n'est que 1,3 fois au-dessus du simple découpage en jetons (94 µs) : un meilleur usage d'`encoding/xml` ne peut pas faire beaucoup mieux. ZeRechnung le remplace par un lecteur dédié : un seul passage sur les octets, sans jetons intermédiaires, des textes pris tels quels dans l'entrée quand ils ne contiennent ni référence ni retour chariot, et un modèle rempli sans réflexion. Ce lecteur accepte exactement les documents qu'acceptait `encoding/xml` et construit le même arbre ; un fuzzing différentiel le vérifie (233 millions d'exécutions sans écart).
2. **La lecture complète du PDF.** pdfcpu lit, décode et valide tous les objets du fichier avant de rendre une pièce jointe. Son temps croît avec la taille du PDF (332 µs pour 149 Ko, 2,5 ms pour 1,1 Mo). Un lecteur paresseux part de la table xref et ne résout que le Catalog, l'arbre des noms, `/AF` et le flux de la facture : litho reste à 152 µs sur 1,1 Mo, ZeRechnung à 34 µs.
3. **Les schematrons exécutés à la volée.** papierleicht exécute les XSLT officiels avec un moteur XSLT 3.0 en Go : 255 000 allocations et 66 Mo par facture. DCNWS interprète les schematrons avec son propre moteur XPath : 6 fois plus lent que pdf0, qui génère du code Go à partir des mêmes règles et rend les mêmes verdicts en 132 µs. ZeRechnung réécrit lui aussi les règles en Go et les évalue sur l'arbre XML : mêmes verdicts en 23 µs.
4. **La réécriture complète du PDF.** Les librairies qui réécrivent tout le fichier pour ajouter une pièce jointe paient le coût de sérialiser 144 Ko et plusieurs milliers d'objets. Une mise à jour incrémentale n'écrit que les objets nouveaux ou modifiés (FileSpec, flux de la facture, arbre des noms, Catalog, XMP) et une nouvelle section xref. C'est ce que fait ZeRechnung : 77 µs sur l'hôte à xref classique, 80 µs sur l'hôte à flux xref.

## Objectifs et résultats de ZeRechnung

Les objectifs partaient du meilleur résultat **correct** mesuré pour chaque opération chez les autres librairies. ZeRechnung est mesuré avec le même harnais, sur la même machine, le même jour.

| Opération | Meilleur des autres (correct) | Objectif | ZeRechnung | Gain |
|---|---|---|---|---|
| Extraction, PDF de 149 Ko | 74,5 µs (speedata via pdfdisassembler) | ≤ 40 µs | **28,1 µs** | ×2,6 |
| Extraction, PDF de 1,1 Mo | 152 µs (litho) | ≤ 60 µs, quelle que soit la taille du PDF | **33,8 µs** | ×4,5 |
| Parsing, XML de 13 Ko | 126 µs (fX, qui perd la ventilation TVA) ; 128 µs (angelo) | ≤ 50 µs | **14,7 µs** | ×8,7 (angelo) |
| Validation EN 16931 + Factur-X + BR-FR, XML de 13 Ko | 132 µs (pdf0, sans BR-FR) | ≤ 100 µs, avec les 59 règles BR-FR | **32,5 µs** avec BR-FR ; 22,8 µs sans | ×4,1 (×5,8 sans BR-FR) |
| Écriture, XML de 13 Ko | 20,7 µs (fX) | ≤ 15 µs | **2,7 µs** | ×7,6 |
| Injection, PDF de 144 Ko | 545 µs (pdf0) | ≤ 150 µs, mise à jour incrémentale | **79,9 µs** | ×6,8 |
| Contrôle complet, PDF de 149 Ko | 1,18 ms (DCNWS) | ≤ 300 µs | **54,8 µs** | ×21,5 |

Tous les objectifs de temps sont atteints, avec une marge qui va de 1,4 fois (extraction du PDF de 149 Ko) à plus de 5 fois (écriture, contrôle complet). La validation avec BR-FR est mesurée à part, avec le même harnais et `Rules: Default | France` (6 exécutions) : 32,5 µs sur le XML de 13 Ko, 53,4 µs sur celui de 19 Ko. Le banc commun utilise les règles par défaut.

Et sans compromis sur l'exactitude :

- **104 PDF sur 104 extraits** : atteint.
- **Les mêmes verdicts que les artefacts officiels sur les 26 XML valides** : atteint, avec les 6 mêmes fichiers signalés que papierleicht. Les cas négatifs du corpus ne sont pas encore comparés par ce banc.
- **Une injection correcte quelle que soit la structure du PDF hôte** : vérifiée par le banc sur une table xref classique et sur un hôte à flux xref et flux d'objets. Les hôtes qui contiennent déjà des mises à jour incrémentales ne sont pas couverts par ce banc.
- **Aucun verrou global** : la librairie n'a aucun mutex. L'état partagé se limite à des `sync.Pool` de tampons de décompression, une table initialisée une seule fois (`sync.Once`) et le cache d'internement du lecteur XML, sans verrou (opérations atomiques). Le débit en parallèle n'est pas encore mesuré.

## Reproduire

Le harnais est versionné dans le dépôt, dossier [`bench/ecosystem`](https://github.com/ritoon/zerechnung/tree/main/bench/ecosystem). Son [README](https://github.com/ritoon/zerechnung/blob/main/bench/ecosystem/README.md) détaille l'organisation, l'appel de chaque librairie et les particularités connues.

```bash
cd bench/ecosystem
./run.sh setup     # corpus ZUGFeRD (sparse), clone de solarpush/fX, PDF hôtes
./run.sh survey    # exactitude sur tout le corpus
./run.sh bench     # benchmarks (COUNT=3, BENCHTIME=1s par défaut)
./run.sh report    # tableaux Markdown dans results/<date>/tables.md
```

Pour ne remesurer que ZeRechnung, comme pour les chiffres de cette page :

```bash
COUNT=6 ./run.sh bench facturx
```

Prérequis : Go 1.26 ou plus récent (le script positionne `GOTOOLCHAIN=auto`, qui télécharge Go 1.27 pour les modules qui l'exigent), git et un accès réseau. Les sorties brutes de la campagne du 16 novembre 2026 sont dans `results/2026-11-16/` ; celles de ZeRechnung (`bench_facturx.txt`) correspondent à la version de `main` qui suit la PR n° 3.
