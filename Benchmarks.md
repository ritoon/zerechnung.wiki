> Mesures réalisées le 16 novembre 2026 sur quatorze librairies Go. La liste des librairies, leurs licences et ce qu'elles couvrent de la norme sont sur la page [[Grille de la norme|Grille-de-la-norme]].

## Ce qu'il faut retenir

- **Le parsing XML bute sur `encoding/xml`.** Les librairies lisent une facture de 13 Ko en 126 à 260 µs (623 µs pour gobl.de), alors que le simple découpage en jetons par `encoding/xml` prend déjà 94 µs. Pour aller nettement plus vite, il faut un analyseur XML dédié.
- **Le validateur le plus rapide qui donne les bons résultats est pdf0/formalis** : 132 µs pour une facture de 13 Ko, avec exactement les mêmes verdicts que les artefacts officiels. papierleicht, qui exécute ces artefacts en XSLT, rend les mêmes verdicts en 15 ms et alloue 66 Mo par facture. fX est un peu plus rapide que pdf0, mais rejette les 26 factures valides du corpus.
- **L'extraction dépend surtout du lecteur PDF.** Les lecteurs paresseux, qui ne lisent que les objets utiles, extraient le XML d'un PDF de 1,1 Mo en 152 µs (litho) ou 241 µs (speedata via pdfdisassembler). pdfcpu analyse et valide tout le fichier : 2,5 ms, soit seize fois plus. Il échoue en plus sur 29 des 104 PDF du corpus.
- **L'injection coûte de 0,35 à 2 ms pour la plupart des librairies, et 36 ms pour litho**, qui remédie et réécrit tout le PDF. pdf0 est la plus rapide des librairies qui réussissent sur les deux PDF hôtes (545 µs, autant que la recette bas niveau pdfcpu écrite pour ce banc). kanjo est la plus rapide sur un PDF à table xref classique, mais elle produit un PDF cassé quand l'hôte utilise des flux d'objets, comme andee.
- **Le contrôle complet d'un PDF Factur-X** (conteneur, XMP, XML, règles) prend 1,2 ms avec DCNWS, 2,4 ms avec pdf0, 15 ms avec papierleicht et 21 ms avec litho.

## Méthode

### Environnement

| | |
|---|---|
| Machine | Apple M4 Pro, 14 cœurs, 24 Go de mémoire |
| Système | macOS 26.6.2 |
| Go | 1.26.4 ; 1.27.0 pour DCNWS et pdf0, 1.27.3 pour litho (versions minimales exigées par ces modules) |
| Commande | `go test -run xxx -bench . -benchmem -count 3 -benchtime 1s` |
| Valeur retenue | médiane des 3 exécutions |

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

Les validations n'ont pas toutes la même portée. pdf0/formalis, papierleicht et DCNWS appliquent l'équivalent des schematrons officiels ; speedata applique environ 180 règles métier et 580 contrôles de syntaxe ; angelo et fX quelques dizaines de contrôles. La colonne « Valides signalées » indique combien des 26 factures officielles valides chaque validateur rejette (voir la [section 5 de la grille](Grille-de-la-norme#5-résultats-mesurés-sur-le-corpus-officiel)).

### Versions mesurées

speedata/einvoice v0.0.23 et speedata/pdfdisassembler v0.0.9 · andeedotnet/go-xinvoice et go-xinvoice-pdf v0.1.4 · dotwavehq/go-einvoice v0.7.1 (pdfcpu v0.11.1) · invopop/gobl.de.xinvoice v0.0.10 · angelodlfrtr/go-invoice-generator v0.8.0 · papierleicht/go-e-rechnung-validator v0.1.0 · DCNWS/invoicekit.go v0.2.13 · mgilbir/pdf0 v0.9.1 et formalis v0.3.1 · gotenberg/litho v0.0.12 · cyprienbrisset/kanjo v0.3.2 · tahayassine/facturx-go v0.1.0 · solarpush/fX v1.4.0 + 6 commits (`1314f3d`, compilé depuis un clone : l'archive du module est refusée par `go get` à cause d'un nom de fichier invalide) · MarlinKuhn/gopdfattach v0.0.3 · pdfcpu v0.16.4.

## Planchers de référence

Ces mesures ne font aucun travail utile. Elles donnent la limite qu'une approche fondée sur `encoding/xml` ne peut pas franchir.

| Mesure | Temps | Débit | Allocations |
|---|---|---|---|
| `encoding/xml` RawToken sur le XML de 13 Ko | 94 µs | 137 Mo/s | 711 |
| `encoding/xml` RawToken sur le XML de 19 Ko | 149 µs | 127 Mo/s | 1 243 |
| `encoding/xml` RawToken sur le XML de 1,3 Mo | 6,47 ms | 202 Mo/s | 895 |
| Copie mémoire du PDF de 149 Ko | 2,0 µs | — | 0 |

## Résultats

Dans chaque tableau, le meilleur temps est en gras ; « ×n » indique l'écart avec ce meilleur temps. Les lignes sont triées sur la première colonne de mesure (sur l'hôte à xref classique pour l'injection), et les colonnes mémoire et allocations portent sur cette même colonne.

### Extraction du XML

| Librairie | EN 16931, 149 Ko | EN 16931, 1,1 Mo | MINIMUM FNFE, 89 Ko | EXTENDED ZF 2.0, 157 Ko | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- | --- | --- |
| speedata | **74,5 µs** | 241 µs (×1,6) | **26,5 µs** | **84,6 µs** | 401 Ko | 318 |
| litho | 107 µs (×1,4) | **152 µs** | 52,8 µs (×2,0) | 116 µs (×1,4) | 585 Ko | 826 |
| papierleicht | 115 µs (×1,5) | 2,50 ms (×16,5) | 35,9 µs (×1,4) | 123 µs (×1,4) | 417 Ko | 490 |
| DCNWS | 216 µs (×2,9) | 2,44 ms (×16,1) | 111 µs (×4,2) | 208 µs (×2,5) | 184 Ko | 4 926 |
| pdfcpu | 332 µs (×4,5) | 2,47 ms (×16,3) | 228 µs (×8,6) | échec | 613 Ko | 3 628 |
| fX | 345 µs (×4,6) | 2,51 ms (×16,6) | 244 µs (×9,2) | échec | 628 Ko | 3 304 |
| kanjo | 361 µs (×4,9) | 2,79 ms (×18,4) | 259 µs (×9,8) | échec | 628 Ko | 3 307 |
| dotwave | 377 µs (×5,1) | 2,74 ms (×18,1) | 253 µs (×9,5) | échec | 628 Ko | 3 304 |
| angelo | 390 µs (×5,2) | 2,70 ms (×17,8) | 276 µs (×10,4) | échec | 628 Ko | 3 302 |
| gopdfattach | 392 µs (×5,3) | 557 µs (×3,7) | échec | 411 µs (×4,9) | 651 Ko | 3 135 |
| andee | 523 µs (×7,0) | 719 µs (×4,7) | 545 µs (×20,6) | échec | 660 Ko | 4 399 |
| taha | échec | échec | 2,85 ms (×107,6) | échec | — | — |

Les échecs sont ceux décrits sur la page de la grille : pdfcpu (et toutes les librairies qui l'utilisent) refuse `/AFRelationship` dans un PDF 1.3, gopdfattach rejette la date `ModDate` des exemples FNFE, et taha cherche le XML par expression régulière dans les octets bruts, ce qui ne marche pas quand le flux est compressé. pdf0 n'expose pas d'extraction seule : il n'apparaît que dans le contrôle complet.

### Parsing XML → modèle

| Librairie | 13 Ko | 19 Ko | 1,3 Mo | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- | --- |
| fX | **126 µs** | **200 µs** | **6,95 ms** | 53 Ko | 1 165 |
| angelo | 128 µs (×1,0) | 204 µs (×1,0) | 7,22 ms (×1,0) | 56 Ko | 1 268 |
| taha | 147 µs (×1,2) | 239 µs (×1,2) | 9,30 ms (×1,3) | 209 Ko | 1 237 |
| dotwave | 151 µs (×1,2) | 224 µs (×1,1) | 7,31 ms (×1,1) | 64 Ko | 1 253 |
| DCNWS | 174 µs (×1,4) | 260 µs (×1,3) | 7,55 ms (×1,1) | 128 Ko | 2 079 |
| andee | 180 µs (×1,4) | 256 µs (×1,3) | 7,03 ms (×1,0) | 78 Ko | 1 326 |
| speedata | 225 µs (×1,8) | 365 µs (×1,8) | 7,56 ms (×1,1) | 331 Ko | 4 531 |
| kanjo | 257 µs (×2,0) | 392 µs (×2,0) | 13,80 ms (×2,0) | 99 Ko | 2 036 |
| gobl.de | 623 µs (×4,9) | 950 µs (×4,8) | 23,99 ms (×3,5) | 274 Ko | 6 251 |

pdf0, papierleicht et litho n'ont pas de modèle de facture. Un parsing rapide ne dit rien de sa fidélité : fX perd la ventilation de TVA, taha stocke les montants en centimes entiers.

### Validation

| Librairie | Valides signalées /26 | 13 Ko | 19 Ko | 1,3 Mo | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- | --- | --- |
| fX | 26 | **126 µs** | **202 µs** | **6,90 ms** | 58 Ko | 1 225 |
| pdf0 | 6 (= réf.) | 132 µs (×1,0) | 208 µs (×1,0) | 7,40 ms (×1,1) | 67 Ko | 1 462 |
| taha | 15 | 150 µs (×1,2) | 242 µs (×1,2) | 9,41 ms (×1,4) | 209 Ko | 1 246 |
| angelo | 4 | 159 µs (×1,3) | 236 µs (×1,2) | 7,01 ms (×1,0) | 91 Ko | 1 912 |
| andee | 22 | 211 µs (×1,7) | 310 µs (×1,5) | 7,25 ms (×1,1) | 100 Ko | 2 166 |
| kanjo | 9 | 297 µs (×2,3) | 433 µs (×2,1) | 13,74 ms (×2,0) | 120 Ko | 2 106 |
| DCNWS | 2 | 798 µs (×6,3) | 1,31 ms (×6,5) | 8,15 ms (×1,2) | 624 Ko | 15 279 |
| speedata | 0 | 1,34 ms (×10,6) | 2,30 ms (×11,4) | 9,21 ms (×1,3) | 1,9 Mo | 46 462 |
| gobl.de | 20 | 1,88 ms (×14,9) | 2,99 ms (×14,8) | 26,07 ms (×3,8) | 1,0 Mo | 17 558 |
| papierleicht | 6 (réf.) | 15,01 ms (×118,8) | 26,36 ms (×130,7) | 15,75 ms (×2,3) | 65,6 Mo | 254 579 |

Sur le XML de 1,3 Mo, le temps est presque entièrement celui du parsing de la pièce jointe en base64 : toutes les librairies sont proches du plancher `encoding/xml` (6,47 ms).

### Écriture XML

| Librairie | 13 Ko | 19 Ko | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- |
| fX | **20,7 µs** | **37,7 µs** | 32 Ko | 175 |
| dotwave | 23,4 µs (×1,1) | 38,5 µs (×1,0) | 34 Ko | 361 |
| speedata | 32,4 µs (×1,6) | 56,5 µs (×1,5) | 44 Ko | 988 |
| DCNWS | 37,4 µs (×1,8) | 75,7 µs (×2,0) | 72 Ko | 1 130 |
| kanjo | 95,9 µs (×4,6) | 173 µs (×4,6) | 547 Ko | 826 |
| andee | 315 µs (×15,2) | 577 µs (×15,3) | 165 Ko | 2 980 |
| taha | 657 µs (×31,7) | 1,31 ms (×34,8) | 812 Ko | 341 |

### Injection du XML dans un PDF existant

| Librairie | hôte à flux xref | hôte à xref classique | Mémoire/op (xref classique) | Allocations/op |
| --- | --- | --- | --- | --- |
| kanjo | PDF cassé | **355 µs** | 739 Ko | 3 211 |
| DCNWS | 1,90 ms (×3,5) | 425 µs (×1,2) | 2,5 Mo | 6 157 |
| pdf0 | 545 µs (×1,0) | 464 µs (×1,3) | 912 Ko | 9 390 |
| pdfcpu (recette du banc) | **543 µs** | 506 µs (×1,4) | 1,4 Mo | 3 844 |
| andee | PDF cassé | 619 µs (×1,7) | 1,8 Mo | 6 918 |
| gopdfattach | 1,13 ms (×2,1) | 1,06 ms (×3,0) | 4,2 Mo | 7 997 |
| dotwave | 1,36 ms (×2,5) | 1,30 ms (×3,7) | 3,9 Mo | 8 813 |
| litho | 35,96 ms (×66,2) | 35,68 ms (×100,5) | 35,3 Mo | 392 773 |

« PDF cassé » : la librairie renvoie un PDF sans erreur, mais ce PDF ne se relit pas. andee et kanjo réécrivent l'hôte et perdent les objets rangés dans des flux d'objets : le fichier passe de 144 Ko à 25 Ko et référence des objets absents. litho fait plus qu'injecter : il remédie le PDF en PDF/A et le réécrit entièrement.

### Contrôle complet d'un PDF Factur-X

| Librairie | 149 Ko | 1,1 Mo | Mémoire/op | Allocations/op |
| --- | --- | --- | --- | --- |
| DCNWS | **1,18 ms** | 3,34 ms (×1,2) | 896 Ko | 24 617 |
| pdf0 | 2,37 ms (×2,0) | **2,70 ms** | 1,8 Mo | 7 536 |
| papierleicht | 15,29 ms (×13,0) | 18,19 ms (×6,7) | 66,0 Mo | 255 058 |
| litho | 20,61 ms (×17,5) | 21,73 ms (×8,1) | 16,7 Mo | 298 498 |

## Où passe le temps

1. **`encoding/xml`.** Toutes les librairies qui ont un modèle passent par `encoding/xml` (Unmarshal ou jetons). Le meilleur parsing (126 µs) n'est que 1,3 fois au-dessus du simple découpage en jetons (94 µs). Le gain ne viendra pas d'un meilleur usage d'`encoding/xml`, mais d'un analyseur dédié au vocabulaire CII, sans réflexion, qui saute sans les copier les gros contenus comme le base64 des pièces jointes.
2. **La lecture complète du PDF.** pdfcpu lit, décode et valide tous les objets du fichier avant de rendre une pièce jointe. Son temps croît avec la taille du PDF (332 µs pour 149 Ko, 2,5 ms pour 1,1 Mo). Un lecteur paresseux part de la table xref et ne résout que le Catalog, l'arbre des noms, `/AF` et le flux de la facture : litho reste à 152 µs sur 1,1 Mo.
3. **Les schematrons exécutés à la volée.** papierleicht exécute les XSLT officiels avec un moteur XSLT 3.0 en Go : 255 000 allocations et 66 Mo par facture. DCNWS interprète les schematrons avec son propre moteur XPath : 6 fois plus lent que pdf0, qui génère du code Go à partir des mêmes règles et rend les mêmes verdicts en 132 µs.
4. **La réécriture complète du PDF.** Les librairies qui réécrivent tout le fichier pour ajouter une pièce jointe paient le coût de sérialiser 144 Ko et plusieurs milliers d'objets. Une mise à jour incrémentale n'écrit que les objets nouveaux ou modifiés (FileSpec, flux de la facture, arbre des noms, Catalog, XMP) et une nouvelle section xref.

## Objectifs de factur-x

Les objectifs ci-dessous partent du meilleur résultat **correct** mesuré pour chaque opération. Ils seront mesurés avec le même harnais et sur la même machine.

| Opération | Meilleur actuel (correct) | Objectif |
|---|---|---|
| Extraction, PDF de 149 Ko | 74,5 µs (speedata via pdfdisassembler) | ≤ 40 µs |
| Extraction, PDF de 1,1 Mo | 152 µs (litho) | ≤ 60 µs, quelle que soit la taille du PDF |
| Parsing, XML de 13 Ko | 126 µs (fX, qui perd la ventilation TVA) ; 128 µs (angelo) | ≤ 50 µs |
| Validation EN 16931 + Factur-X + BR-FR, XML de 13 Ko | 132 µs (pdf0, sans BR-FR) | ≤ 100 µs, avec les 59 règles BR-FR |
| Écriture, XML de 13 Ko | 20,7 µs (fX) | ≤ 15 µs |
| Injection, PDF de 144 Ko | 545 µs (pdf0) | ≤ 150 µs, mise à jour incrémentale |
| Contrôle complet, PDF de 149 Ko | 1,18 ms (DCNWS) | ≤ 300 µs |

Et sans compromis sur l'exactitude :

- 104 PDF sur 104 extraits ;
- les mêmes verdicts que les artefacts officiels sur les 26 XML valides, et sur les cas négatifs du corpus ;
- injection correcte quelle que soit la structure du PDF hôte (table xref classique, flux xref, flux d'objets, mises à jour incrémentales déjà présentes) ;
- aucun verrou global : un même validateur doit pouvoir servir plusieurs goroutines.

## Reproduire

Le harnais est versionné dans le dépôt, dossier [`bench/ecosystem`](https://github.com/ritoon/factur-x/tree/main/bench/ecosystem). Son [README](https://github.com/ritoon/factur-x/blob/main/bench/ecosystem/README.md) détaille l'organisation, l'appel de chaque librairie et les particularités connues.

```bash
cd bench/ecosystem
./run.sh setup     # corpus ZUGFeRD (sparse), clone de solarpush/fX, PDF hôtes
./run.sh survey    # exactitude sur tout le corpus
./run.sh bench     # benchmarks (COUNT=3, BENCHTIME=1s par défaut)
./run.sh report    # tableaux Markdown dans results/<date>/tables.md
```

Prérequis : Go 1.26 ou plus récent (le script positionne `GOTOOLCHAIN=auto`, qui télécharge Go 1.27 pour les modules qui l'exigent), git et un accès réseau. Les sorties brutes de la campagne du 16 novembre 2026 sont dans `results/2026-11-16/`.
