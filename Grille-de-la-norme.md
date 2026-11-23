> État au 23 novembre 2026. Cette page liste les exigences de la norme Factur-X et des règles nationales associées (France, Allemagne, Royaume-Uni, Pays-Bas, Italie, Espagne, Portugal, Roumanie, Slovaquie), puis indique ce que ZeRechnung couvre et ce qui lui reste à faire (avec les issues correspondantes), et enfin ce que couvre chaque librairie Go existante. Le détail de ce que ZeRechnung valide aujourd'hui (versions des artefacts, nombre de règles, profils, limites, tests sur le corpus) est sur la page [[Ce que valide ZeRechnung|Ce-que-valide-ZeRechnung]], les mesures de performance sur [[Benchmarks]], la motivation du projet sur [[Pourquoi ce projet|Pourquoi-ce-projet]].

## Sommaire

1. [Versions de référence](#1-versions-de-référence)
2. [Les librairies Go recensées](#2-les-librairies-go-recensées)
3. [La grille de la norme](#3-la-grille-de-la-norme)
4. [ZeRechnung face à la grille](#4-zerechnung-face-à-la-grille)
5. [Matrice : qui couvre quoi](#5-matrice--qui-couvre-quoi)
6. [Résultats mesurés sur le corpus officiel](#6-résultats-mesurés-sur-le-corpus-officiel)
7. [Fonctionnalités en plus](#7-fonctionnalités-en-plus)
8. [Points ouverts](#8-points-ouverts)
9. [Méthode et sources](#9-méthode-et-sources)

## 1. Versions de référence

| Artefact | Version en vigueur | Date |
|---|---|---|
| Factur-X / ZUGFeRD | **Factur-X 1.09.2 = ZUGFeRD 2.5.2** | publiée le 04/08/2026, applicable au 01/09/2026 |
| Syntaxe CII | UN/CEFACT **D22B** (Factur-X ≥ 1.0.07) ; instances D16B acceptées | — |
| Syntaxe UBL | OASIS **UBL 2.1** (Invoice, CreditNote), liaison EN 16931 de la CEN/TS 16931-3-2 | — |
| EN 16931-1 | 2017+A1:2019 (référence légale) ; édition 2026 approuvée, non rétrocompatible | 18/03/2026 |
| Artefacts de validation CEN | **v1.3.17** | 12/10/2026 |
| Schematrons FNFE (réforme FR) | **France_RFE v1.4.0.04** (fatal à partir du 01/10/2026) | 04/09/2026 |
| AFNOR XP Z12-012 | v1.4 | 30/06/2026 |
| Spécifications externes DGFiP | v3.2 | 30/04/2026 |
| XRechnung | **3.0.2** (4.0.0 en pré-version) | 31/08/2026 |
| KoSIT | schematron 2.6.0, validator 1.6.3, configuration 2026-08-31 | août 2026 |
| Peppol BIS Billing | 3.0.22 (UBL et CII ; schematrons inchangés depuis 3.0.21) | — |
| NLCIUS (Pays-Bas) | **NLCIUS-CII 1.0.3.13** et **SI-UBL 2.0.3.13** (artefacts de validation de l'autorité Peppol néerlandaise, NPa), en vigueur au 17/08/2026 | 21/05/2026 |
| CIUS-IT (Italie) | *Regole tecniche* de l'art. 3 du d.lgs. 148/2018 : **2.6** en vigueur, **2.7** applicable au 11/01/2027 ; règles CIUS-IT de l'appendice 2 inchangées depuis la 2.5, comme celles des extensions de l'appendice 3 à la référence légale de BR-IT-DE-004 près ; aucun schematron officiel | 22/11/2026 |
| FatturaPA (Italie) | spécifications techniques **1.9.1** (XSD 1.2.3) ; 1.10 (XSD 1.2.4) utilisable au 11/01/2027 ; contrôles du SDI sur le contenu (annexe 1, codes 00xxx) inchangés entre les deux | 22/11/2026 |
| SDI (Italie) | spécifications techniques du Sistema di Interscambio **1.8.4** : nommage des fichiers, signature CAdES (`.xml.p7m`) ou XAdES Baseline B (ETSI EN 319 122-1 et EN 319 132-1), contrôles de réception (§5.1.1) | 31/03/2026 |
| Facturae (Espagne) | XSD **3.2.2** de facturae.gob.es ; 3.2 et 3.2.1 encore reçues | — |
| Signature Facturae (Espagne) | **Politique de signature de Facturae v3.1** : XAdES-EPES enveloppée (ETSI TS 101 903 1.2.2 ou suivante), identifiant `http://www.facturae.es/politica_de_firma_formato_facturae/politica_de_firma_formato_facturae_v3_1.pdf`, empreinte SHA-1 `Ohixl6upD6av8N7pEvDABhEL6hM=` ; format de base et format XAdES-X-L | — |
| Facturation B2B (Espagne) | **Real Decreto 238/2026** (« Crea y Crece », en vigueur au 20/04/2026 : CII, UBL, EDIFACT ou Facturae, art. 7.1) ; **Orden HAC/1028/2026** (annexe I : UBL de la solution publique de l'AEAT, extension d'EN 16931:2026) ; règles métier de l'AEAT **v0.1** (brouillon, sans codes d'erreur) | 19/11/2026 |
| CIUS-PT (Portugal) | **CIUS-PT 2.1.1** de l'eSPap, UBL 2.1 seulement : schematron `urn_feap.gov.pt_CIUS-PT_2.1.1.sch` (1 155 assertions : règles BR-CIUS-PT et DT-CIUS-PT, règles UBL et EN 16931 dans leurs versions CIUS-PT) et 15 exemples | 26/02/2021 |
| CIUS-RO (Roumanie) | **CIUS-RO 1.0.1** (OMF 4092/2022), UBL 2.1 et CII D16B ; artefacts de validation **1.0.9** du ministère des Finances (« compatible CIUS-RO 1.0.1 ») : schematron UBL seulement, dont le motif ROmodel compte 100 règles BR-RO, 21 règles BR-DEC-RO et une reprise de BR-27, et exemples UBL et CII de l'ANAF | 05/06/2024 |
| eFaktúra (Slovaquie) | Peppol BIS Billing 3.0 en UBL 2.1 (loi 385/2025 Z.z., applicable au 01/01/2027) ; **transposition de Peppol BIS à la législation slovaque 1.13** de la Finančná správa : un classeur qui marque chaque BT « requis » ou « requis sous condition », sans schematron ni identifiants de règle ; FAQ eFaktúra du 20/11/2026 ; document de données fiscales TDD SK **1.0.0** (14/04/2026) | 29/10/2026 |
| Mustang (référence Java) | 2.26.0 | 25/08/2026 |

### Les profils

| Profil | Identifiant BT-24 | `fx:ConformanceLevel` | Fichier | Statut FR | Statut DE |
|---|---|---|---|---|---|
| MINIMUM | `urn:factur-x.eu:1p0:minimum` | `MINIMUM` | `factur-x.xml` | exclu | pas une facture |
| BASIC WL | `urn:factur-x.eu:1p0:basicwl` | `BASIC WL` | `factur-x.xml` | admis aujourd'hui | pas une facture |
| BASIC | `urn:cen.eu:en16931:2017#compliant#urn:factur-x.eu:1p0:basic` | `BASIC` | `factur-x.xml` | non listé | facture |
| EN 16931 | `urn:cen.eu:en16931:2017` | `EN 16931` | `factur-x.xml` | socle | facture |
| EXTENDED | `urn:cen.eu:en16931:2017#conformant#urn:factur-x.eu:1p0:extended` | `EXTENDED` | `factur-x.xml` | admis | facture |
| EXTENDED-CTC-FR | `urn:cen.eu:en16931:2017#conformant#urn.cpro.gouv.fr:1p0:extended-ctc-fr` (CII et UBL purs) | non normé | `factur-x.xml` | socle | — |
| XRECHNUNG | `urn:cen.eu:en16931:2017#compliant#urn:xeinkauf.de:kosit:xrechnung_3.0` | `XRECHNUNG` | `xrechnung.xml` | — | facture |

## 2. Les librairies Go recensées

Une soixantaine de dépôts ont été examinés (GitHub, pkg.go.dev, GitLab, Codeberg, awesome-go). Le code des dépôts importables a été lu ; les quatorze librairies du premier tableau ont en plus été compilées et mesurées sur le corpus officiel.

### Librairies évaluées en détail

| Abrév. | Dépôt | Licence | Version (date) | ★ | Périmètre |
|---|---|---|---|---|---|
| speedata | [speedata/einvoice](https://github.com/speedata/einvoice) | BSD-3 | v0.0.23 (19/10/2026) | 16 | Modèle CII/UBL, validation EN 16931 en Go, pas de PDF |
| andee | [andeedotnet/go-xinvoice](https://github.com/andeedotnet/go-xinvoice) + [go-xinvoice-pdf](https://github.com/andeedotnet/go-xinvoice-pdf) | MIT | v0.1.4 (02/07/2026) | 0 | Modèle, ~254 règles, injection PDF via pdfcpu ; orienté XRechnung |
| dotwave | [dotwavehq/go-einvoice](https://github.com/dotwavehq/go-einvoice) | AGPL-3.0 | v0.7.1 (14/11/2026) | 10 | Modèle, injection PDF via pdfcpu, pas de validation intégrée |
| gobl.de | [invopop/gobl.de.xinvoice](https://github.com/invopop/gobl.de.xinvoice) | Apache-2.0 | v0.0.10 (11/11/2026) | 2 | Conversion GOBL ↔ CII (ZUGFeRD, XRechnung), pas de PDF |
| angelo | [angelodlfrtr/go-invoice-generator](https://github.com/angelodlfrtr/go-invoice-generator) (`facturx`) | Apache-2.0 | v0.8.0 (06/11/2026) | 149 | Générateur de factures + Factur-X 5 profils, 26 règles BR-FR |
| papierl. | [papierleicht/go-e-rechnung-validator](https://github.com/papierleicht/go-e-rechnung-validator) | MPL-2.0 | v0.1.0 (15/11/2026) | 1 | Validateur : XSD et schematrons officiels exécutés en XSLT pur Go |
| DCNWS | [DCNWS/invoicekit.go](https://github.com/DCNWS/invoicekit.go) | MIT | v0.2.13 (10/11/2026) | 0 | Boîte à outils complète, zéro dépendance, Go 1.27 |
| pdf0 | [mgilbir/pdf0](https://github.com/mgilbir/pdf0) + [formalis](https://github.com/mgilbir/formalis) | MIT | v0.9.1 / v0.3.1 (08/11/2026) | 0 | Moteur PDF avec validateur PDF/A natif, validation Factur-X, Go 1.27 |
| litho | [gotenberg/litho](https://github.com/gotenberg/litho) | AGPL-3.0 + CLA | v0.0.13 (16/11/2026) | 10 | Moteur PDF/A complet, remédiation, validation Factur-X, Go 1.27.3 |
| kanjo | [cyprienbrisset/kanjo](https://github.com/cyprienbrisset/kanjo) | BSL 1.1 | v0.3.2 (17/09/2026) | 0 | Boîte à outils multi-formats (CII, UBL, FatturaPA, EDIFACT) |
| taha | [tahayassine/facturx-go](https://github.com/tahayassine/facturx-go) | MIT | v0.1.0 (08/05/2026) | 0 | Modèle riche (168 BT/BG), génère un PDF neuf |
| fX | [solarpush/fX](https://github.com/solarpush/fX) | AGPL-3.0 | v1.4.0 (04/07/2026) | 12 | Application (CLI, serveur) générant des PDF via Typst |
| gopdfatt. | [MarlinKuhn/gopdfattach](https://github.com/MarlinKuhn/gopdfattach) | Apache-2.0 | v0.0.3 (17/02/2026) | 1 | Attache un XML opaque à un PDF (pdfcpu + go-xmp) |
| pdfcpu | [pdfcpu/pdfcpu](https://github.com/pdfcpu/pdfcpu) | Apache-2.0 | v0.16.4 (27/10/2026) | 8 910 | Bibliothèque PDF générale, base de la plupart des libs ci-dessus |

### Autres dépôts pertinents

- **[invopop/gobl.fr.ctc](https://github.com/invopop/gobl.fr.ctc)** (Apache-2.0, v0.0.18) : addons GOBL pour la réforme française (flux 2, 6 et 10, CDAR). C'est le seul dépôt qui connaît l'identifiant EXTENDED-CTC-FR (en CII et UBL purs) et celui qui référence le plus de règles BR-FR (28 sur 59). Pas de PDF.
- **[invopop/gobl.xinvoice](https://github.com/invopop/gobl.xinvoice)** (Apache-2.0, v0.10.0) : ancien convertisseur GOBL ↔ Factur-X, figé sur gobl.cii v0.9.0. Déclare toujours l'URN EXTENDED, même sans champ EXTENDED.
- **[jxsl13/einvoice](https://github.com/jxsl13/einvoice)** (BSD-3, v0.2.0) : fork de speedata/einvoice avec un jeu de règles XRechnung 3.0.2 en Go, comparé à KoSIT.
- **[knieriem/xinv](https://github.com/knieriem/xinv)** (MIT) : dépend de forks via `replace`, ne compile pas importé ailleurs.
- **[audrenbdb/facturx](https://github.com/audrenbdb/facturx)** (MIT, v0.2.1) : générateur BASIC zéro dépendance ; écrit un SIRET de 14 chiffres sous le schéma 0002 (SIREN).
- **[surfeur5/facturx-go](https://github.com/surfeur5/facturx-go)** (MIT, v0.3.1) : URN BASIC fausse, `/Subtype` doublement échappé, lecture non implémentée.
- **[kOlapsis/gofact](https://github.com/kOlapsis/gofact)** (AGPL) : application (MCP, SIRENE, dépôt PDP), non importable.
- **Générateurs PDF avec option Factur-X** (ils créent le PDF, ils n'en ingèrent pas) : [boxesandglue/bagme](https://github.com/boxesandglue/bagme), [boxesandglue/boxesandglue](https://github.com/boxesandglue/boxesandglue), [speedata/xts](https://github.com/speedata/xts), [tim-riep/pdx](https://github.com/tim-riep/pdx), [ungerik/go-mx](https://github.com/ungerik/go-mx), [edragoev1/pdfjet](https://github.com/edragoev1/pdfjet), [carlos7ags/folio](https://github.com/carlos7ags/folio) (URN BASIC fausse), [speedata/publisher](https://github.com/speedata/publisher) (XMP ZUGFeRD 1.0), [avdoseferovic/paper](https://github.com/avdoseferovic/paper), [Kiefer-Networks/invoice-generator](https://github.com/Kiefer-Networks/invoice-generator) (sans XMP ni OutputIntent).
- **PDF/A en Go** : [voidrab/gopdfrab](https://github.com/voidrab/gopdfrab) (AGPL, PDF/A-1b et 2b), [wudi/pdfkit](https://github.com/wudi/pdfkit), [seehuhn/go-pdf](https://github.com/seehuhn/go-pdf).

### Écartés

Abandonnés, non compilables, sans licence, ou qui délèguent à Java, LibreOffice, qpdf ou un service distant : jankstar/xrechnung-go (dernier commit en janvier 2024), SamyRai/invoiceformats (pas de `go.mod`, XML inatteignable), ganeshdipdumbare/facturx (sans licence), mmuyakwa/ZUGFeRD-XML-Extractor (archivé), sysrqio/zuginbox (Mustang en `java -jar`), tiny-frameworks/nexfact (LibreOffice + Mustang), johnnybravo-xyz/suchi (binaire qpdf), LennardGeissler/xinvo (CLI `internal`), apayne185/en16931-toolkit (sans licence), les SDK de services distants (factpulse, xingen, eleata, d0, Elyonar, go-choruspro…) et les applications (billingcat/crm, papierleicht/E-Rechnung-Studio).

## 3. La grille de la norme

Chaque critère cite sa source. Abréviations : **FX** = spécification Factur-X (1.07.2 lue, 1.09.2 en vigueur) ; **CEN** = artefacts EN 16931 v1.3.17 ; **FNFE** = schematrons France_RFE v1.4.0.04 ; **DGFiP** = tableau des données « MAJ août 2026 » ; **KoSIT** = xrechnung-schematron 2.6.0 ; **NPa** = artefacts de validation de l'autorité Peppol néerlandaise, release du 21/05/2026 ; **RT-IT** = *Regole tecniche* italiennes (art. 3, d.lgs. 148/2018), version 2.7 ; **RD-ES** = Real Decreto 238/2026 ; **OM-ES** = Orden HAC/1028/2026 ; **AEAT** = documents techniques de la solution publique de facturation électronique (SPFE) : *Validaciones* v0.1.0, *Reglas de negocio* (annexes I et II) v0.1 ; **eSPap** = schematron et exemples de la CIUS-PT 2.1.1, publiés par l'eSPap (Entidade de Serviços Partilhados da Administração Pública) ; **ANAF** = schematron 1.0.9 et exemples de la CIUS-RO, publiés par le ministère des Finances roumain et l'ANAF (Agenția Națională de Administrare Fiscală) ; **FS** = Finančná správa, l'administration fiscale slovaque : transposition de Peppol BIS à la législation slovaque 1.13 du 29/10/2026 et FAQ eFaktúra du 20/11/2026.

### X — Données XML (CII, EN 16931)

| ID | Exigence | Référence |
|---|---|---|
| X1 | Syntaxe UN/CEFACT CII D22B, avec acceptation des instances D16B | FX ; KoSIT |
| X2 | Profil MINIMUM (~20 BT, sans lignes) | FX, XSD et schematron MINIMUM |
| X3 | Profil BASIC WL (en-tête seul, sans lignes) | FX |
| X4 | Profil BASIC (lignes simples, sous-ensemble EN 16931) | FX |
| X5 | Profil EN 16931 (~160 BT/BG) | EN 16931-1 ; CEN |
| X6 | Profil EXTENDED, avec les ajouts 1.08 (sous-lignes), 1.09 (BG-34, BT-215/216, prix négatifs) et 1.09.2 (BR-FXEXT-*) | FX ; FeRD 2.5.2 |
| X7 | Profil EXTENDED-CTC-FR (sous-ensemble d'EXTENDED défini par XP Z12-012) | XP Z12-012 ; FNFE |
| X8 | Profil XRECHNUNG, fichier `xrechnung.xml`, variantes extension et CVD | FX ; xeinkauf |
| X9 | BT-24 correct à l'écriture ; détection du profil à la lecture (y compris variantes et futur `urn:cen.eu:en16931:2026`) | FX §6.6 |
| X10 | Validation XSD par profil (Factur-X 1.09.2, D16B pour XRechnung, D22B FNFE) | paquet FX ; FNFE |
| X11 | Règles métier EN 16931 : BR-*, BR-CO-*, BR-S/Z/E/AE/K/G/O/L/M-*, CII-SR-*, CII-DT-*, BR-FXEXT-* | CEN ; FX 1.09.2 |
| X12 | Restrictions par profil (éléments autorisés ou interdits, cardinalités) | XSD et schematrons par profil |
| X13 | Listes de codes versionnées (UNTDID, ISO 4217, ISO 3166, Rec 20/21, EAS/ICD, VATEX), mises à jour les 15/05 et 15/11 | registre CE |
| X14 | Arithmétique : BR-CO-10 à 16, ventilation TVA, précision décimale (BR-DEC-*, BR-FR-DEC-01 à 04) | CEN ; FNFE |
| X15 | Types de document autorisés (BR-FR-04 : 16 codes ; BR-DE-17 : 8 codes ; 751 réservé à MINIMUM/BASIC WL) | FNFE ; KoSIT |
| X16 | Syntaxe UBL 2.1 en lecture et écriture | CEN/TS 16931-3-2 ; Peppol |
| X17 | Pièces jointes BG-24 (BT-122 à 125), codes BT-123 en France, noms uniques en Allemagne | EN 16931 ; FNFE ; KoSIT |
| X18 | Sous-lignes EXTENDED (GROUP, DETAIL, INFORMATION), requises pour le multi-vendeurs FR | FeRD 2.4 ; BR-FR-MV-* |
| X19 | Veille EN 16931-1:2026, XRechnung 4.0, Peppol BIS 4.0 | CE ; xeinkauf |

### P — Conteneur PDF (PDF/A-3 hybride)

| ID | Exigence | Référence |
|---|---|---|
| P1 | Injecter le XML dans un PDF existant déjà PDF/A-3, sans générer de visuel | FX §6 |
| P2 | Un seul fichier de facture : `factur-x.xml` (ou `xrechnung.xml`) ; lecture des noms hérités `zugferd-invoice.xml` et `ZUGFeRD-invoice.xml` | FX §6 |
| P3 | `/AFRelationship` selon profil et pays (Data pour MINIMUM et BASIC WL, Alternative seule en DE) ; tableau `/AF` dans le Catalog | FX §6.2.2 ; ISO 19005-3 |
| P4 | FileSpec : `/Subtype /text#2Fxml`, `/Params` avec `ModDate`, `/F` et `/UF`, entrée dans `/Names /EmbeddedFiles` | FX §6 ; veraPDF 6.8 |
| P5 | XMP `fx:` (DocumentType, DocumentFileName, Version, ConformanceLevel) et schéma d'extension PDF/A complet | FX §6.6 |
| P6 | `pdfaid:part=3` (A, B ou U) ; PDF/A-4 admis | FX §6 |
| P7 | Autres prérequis PDF/A-3 : OutputIntent ICC, `/ID`, polices incorporées, pas de chiffrement ni JavaScript, cohérence Info/XMP | ISO 19005-3 |
| P8 | Conversion d'un PDF quelconque en PDF/A-3, ou détection et rejet explicite | FX §6 |
| P9 | Validation PDF/A de l'entrée et de la sortie (équivalent veraPDF) | veraPDF |
| P10 | Préservation du PDF d'origine (mise à jour incrémentale, signatures) | ISO 32000 |
| P11 | Pièces jointes additionnelles (formats admis, AFRelationship Supplement) | FX |
| P12 | Signature PAdES d'un PDF hybride, signature ou cachet, qualifiés ou non, et vérification des signatures reçues : intégrité, modifications après signature, certification DocMDP, confiance et révocation | ETSI EN 319 142-1 ; ISO 32000-2 §12.8 ; ISO 19005-2 et 19005-3 §6.4.3 |

### R — Lecture et extraction

| ID | Exigence | Référence |
|---|---|---|
| R1 | Extraire le XML embarqué d'un PDF Factur-X ou ZUGFeRD | FX §6 |
| R2 | Recherche via `/AF` et via l'arbre `/EmbeddedFiles` avec `/Kids` ; tolérer les noms hérités et la casse | FX §6 ; Mustang |
| R3 | Lire le XMP `fx:` et les espaces de noms ZUGFeRD 1 et 2.0 ; contrôler la cohérence avec BT-24 et `/F` | FX §6.6 |
| R4 | Modèle typé couvrant les BT/BG d'EN 16931, EXTENDED et CTC-FR | EN 16931-1 ; XP Z12-012 |
| R5 | Lecture ZUGFeRD 1.0 (`CrossIndustryDocument`) | Mustang |
| R6 | Lecture du XML seul (sans PDF) | CEN/TS 16931-3-3 |
| R7 | Lecture UBL 2.1 | CEN/TS 16931-3-2 |
| R8 | Robustesse : PDF/A-4, PDF non PDF/A (avec avertissement), `xrechnung.xml` en hybride | FX |

### W — Écriture

| ID | Exigence | Référence |
|---|---|---|
| W1 | Construire une facture via un modèle typé ou un builder | — |
| W2 | Sérialiser en CII D22B selon le profil (éléments interdits supprimés, ordre XSD, BT-24) | XSD FX |
| W3 | Produire un Factur-X complet : PDF entrant → PDF/A-3 sortant avec XML, XMP et `/AF` | FX §6 |
| W4 | Cohérence automatique profil ↔ nom de fichier ↔ ConformanceLevel ↔ AFRelationship, contrôle du pays | FX §6.2.2 |
| W5 | Calcul automatique des totaux et de la ventilation TVA conforme aux BR-CO et BR-FR-DEC | CEN ; FNFE |
| W6 | Sérialisation UBL 2.1 (socle FR, XRechnung UBL, Peppol BIS) | Peppol BIS 3.0 |

### FR — Réforme française

| ID | Exigence | Référence |
|---|---|---|
| FR1 | SIREN vendeur BT-30 (schéma 0002, 9 chiffres) et acheteur BT-47 ; cohérence SIRET/SIREN (BR-FR-09, 10, 11, 32) | FNFE ; DGFiP |
| FR2 | BT-23 cadre de facturation obligatoire, 20 codes (B1 S1 M1 B2 S2 M2 S3 B4 S4 M4 S5 S6 B7 S7 B8 S8 M8 B9 S9 M9) ; BR-FR-08 | FNFE |
| FR3 | La catégorie de l'opération (biens, services, mixte) est la lettre B, S ou M de BT-23, pas un champ séparé | DGFiP |
| FR4 | Option pour la TVA sur les débits portée par BT-8 | DGFiP |
| FR5 | Date de livraison BT-72 (2026) ; adresse de livraison BT-75 à 80 si différente (01/09/2027) | DGFiP |
| FR6 | Les 59 règles BR-FR du schematron FNFE CII (29 BR-FR, 10 BR-FR-CO, 4 BR-FR-DEC, 13 BR-FR-MV, 3 BR-FR-BD), fatales au 01/10/2026 | FNFE |
| FR7 | Profils admis : socle EN16931 et EXTENDED-CTC-FR ; BASIC WL admis aujourd'hui ; MINIMUM exclu | FNFE ; FX |
| FR8 | B2G Chorus Pro : BT-10 code service, BT-13 engagement, SIRET acheteur ; 751 refusé | FX ; XP Z12-012 |
| FR9 | Notes obligatoires PMT, PMD, AAB (BR-FR-05/06), TXD, BAR (BR-FR-20/31) | FNFE |
| FR10 | Adresses électroniques BT-34 et BT-49 en schéma 0225 commençant par le SIREN (BR-FR-12, 13, 21 à 26) | FNFE |
| FR11 | Identifiants ≤ 35 caractères, jeu de caractères restreint, années 2000 à 2099 (BR-FR-01 à 03) | FNFE |
| FR12 | TVA française : catégories et taux, VATEX, autoliquidation, représentant fiscal, devise étrangère (BR-FR-15/16, BR-FR-CO-12/15) | FNFE |
| FR13 | Codes de pièces jointes BT-123, un seul LISIBLE (BR-FR-17/18) | FNFE |
| FR14 | Références et cas d'usage : avoirs, rectificatives, échéance, multi-vendeurs (BR-FR-MV-*), autofacturation (BR-FR-BD-*) | FNFE |
| FR15 | Statuts de cycle de vie CDAR et e-reporting (concerne les plateformes, hors périmètre d'une librairie Factur-X) | France_RFE |

### DE — Allemagne

| ID | Exigence | Référence |
|---|---|---|
| DE1 | XRechnung 3.0.2 : BR-DE-* (dont BR-DE-15 Leitweg-ID, BR-DE-21), BR-DEX-*, BR-TMP-* ; CII validée contre le XSD D16B | KoSIT |
| DE2 | ZUGFeRD 2.4, 2.5 et 2.5.2 ; le BMF accepte ≥ 2.0.1 sauf MINIMUM et BASIC WL ; le XML fait foi | FeRD ; BMF |
| DE3 | Parité de résultats avec KoSIT 1.6.3 (configuration 2026-08-31) et Mustang 2.26.0 | KoSIT ; Mustang |
| DE4 | Format et chiffre de contrôle de la Leitweg-ID | Formatspezifikation v2.0.2 |
| DE5 | Adressage GEBA (ICD 0246), optionnel | GEBA v1.0.1 |
| DE6 | Veille XRechnung 4.0 | xeinkauf |

### UK — Royaume-Uni

| ID | Exigence | Référence |
|---|---|---|
| UK1 | Peppol BIS Billing 3.0 (UBL, 3.0.21) ; mandat B2B/B2G au 01/04/2029 ; Factur-X sans statut | gov.uk ; Peppol |
| UK2 | Veille sur la syntaxe et la CIUS britanniques (normes finales entre octobre 2027 et avril 2028) | gov.uk |

### NL — Pays-Bas

| ID | Exigence | Référence |
|---|---|---|
| NL1 | NLCIUS, la CIUS néerlandaise d'EN 16931, en CII et en UBL (SI-UBL 2.0) : règles BR-NL (identifiants KVK et OIN, références acheteur et de commande, adresses, types de document, moyens de paiement, données déconseillées, éléments vides) et contrôle de version SI-UBL 2.0 | NPa (NLCIUS-CII 1.0.3.13, SI-UBL 2.0.3.13) |
| NL2 | Extension G-rekening (`urn:fdc:nen.nl:gaccount:v1.0`) : compte G, deux moyens et deux conditions de paiement | NPa (`si-ubl-2.0-ext-gaccount.sch`) |
| NL3 | Parité de résultats avec un validateur qui exécute les artefacts de la NPa (KoSIT avec la configuration de la NPa, phive) | NPa ; phive |

### IT — Italie

| ID | Exigence | Référence |
|---|---|---|
| IT1 | CIUS-IT, la CIUS italienne d'EN 16931, en CII et en UBL : les 61 règles BR-IT de l'appendice 2 (longueurs et jeux de caractères des données, adresses et provinces, identifiants, moyens de paiement, catégories de TVA, split payment), les règles BR-IT-DC-* ne valant que pour un vendeur en Italie ; identifiant BT-24 transfrontalier ou domestique (extension EXT-IT) | RT-IT, appendice 2 et §4.1.3.1 |
| IT2 | Identifiants italiens : Partita IVA (11 chiffres et clé), Codice Fiscale (16 caractères, omocodia comprise, ou 11 chiffres) et code IPA de l'administration destinataire | RT-IT ; DM du 23/12/1976 |
| IT3 | Extensions italiennes EXT-IT de la facture domestique : les 45 règles BR-IT-DE de l'appendice 3, portées par les extensions UBL et les éléments UBL hors EN 16931 de l'appendice 4.2 | RT-IT, appendices 3 et 4.2 ; documentation AgID de la facture domestique |
| IT4 | FatturaPA, le format national du SDI : lecture, écriture et validation XSD (1.2.3, puis 1.2.4) | Spécifications techniques FatturaPA 1.9.1 et 1.10 |
| IT5 | Signature des fichiers FatturaPA : CAdES Baseline B (`.xml.p7m`) ou XAdES Baseline B enveloppée, obligatoire vers une administration (FPA12), facultative entre entreprises ; nommage des fichiers ; vérification d'une signature reçue et contrôles de réception du SDI qui la concernent (codes 00001, 00100 à 00105 et 00107) | Spécifications techniques du SDI 1.8.4, §2.1, §2.2 et §5.1.1 ; ETSI EN 319 122-1 et EN 319 132-1 |
| IT6 | Contrôles du SDI sur le contenu d'un fichier FatturaPA qui ne demandent aucune de ses données, sous leurs codes : identifiants (format et clé), transmission, taux et natures, montants des lignes et des récapitulatifs, dates et numéros, retenue et caisse, parties selon le type de document (00300 à 00476) ; taille du fichier (00003) | Spécifications techniques FatturaPA 1.9.1 et 1.10, annexe 1 |

### ES — Espagne

| ID | Exigence | Référence |
|---|---|---|
| ES1 | Facturae, le format de FACe et l'une des quatre syntaxes du B2B : lecture des versions 3.2, 3.2.1 et 3.2.2, écriture en 3.2.2, validation contre le XSD de sa version | XSD Facturae 3.2.x ; RD-ES art. 7.1 ; Ley 25/2013 |
| ES2 | Correspondance entre Facturae et EN 16931, pour convertir vers et depuis CII et UBL : données sans terme EN 16931 (retenues IRPF, centres administratifs DIR3 de FACe, registre du commerce, acomptes, totaux exécutables) conservées, pertes signalées | RD-ES art. 7.1 et 7.2 (conversion entre syntaxes) |
| ES3 | UBL de la solution publique de l'AEAT et des copies fidèles : BT-24 `urn:cen.eu:en16931:2026#conformant#urn:aeat.es:spfe:1.0.0:extended`, UBL 2.5 (2.1 admis), `Invoice` seul (BT-3 380, 384, 388, 389, 471), NIF en `PartyTaxScheme` (`LOC`, `FC`), éléments espagnols BT-ES et BG-ES | OM-ES, annexe I ; AEAT |
| ES4 | Règles métier BR-ES de l'AEAT (151 identifiants dans l'annexe I) et contrôle du NIF | AEAT, *Reglas de negocio* v0.1 |
| ES5 | Signature XAdES-EPES des factures Facturae selon la politique de signature de Facturae v3.1, que FACe exige, et signature électronique avancée des factures entre entreprises ; vérification d'une signature reçue : politique, rôle du signataire (`emisor`, `receptor`, `tercero`), heure de signature, certificat | Politique de signature de Facturae v3.1 ; ETSI TS 101 903 (XAdES) ; RD-ES art. 7.3 |

### PT — Portugal

| ID | Exigence | Référence |
|---|---|---|
| PT1 | CIUS-PT, la CIUS portugaise d'EN 16931, en UBL 2.1 seulement : règles BR-CIUS-PT et DT-CIUS-PT (données obligatoires, longueurs et formats, notes structurées, codes portugais : types de document `FT`, `NC`, `ND`…, catégories de TVA `NOR`, `INT`, `RED`, `ISE`), identifiant BT-24 `urn:cen.eu:en16931:2017#compliant#urn:feap.gov.pt:CIUS-PT:2.1.1` ; règles UBL et EN 16931 dans leurs versions CIUS-PT (tolérance de ±1,00 sur les totaux, codes portugais admis) | eSPap, schematron CIUS-PT 2.1.1 |
| PT2 | NIF portugais (9 chiffres, clé modulo 11) du vendeur, de l'acheteur et du représentant fiscal (BT-31, BT-48, BT-63) | AT ; CIUS-PT (DT-CIUS-PT-029, 046.1, 061.1 : identifiant précédé du code pays) |
| PT3 | Données du logiciel de facturation certifié dans le XML (ATCUD, hash, numéro de certificat), dans la mesure où la CIUS-PT les impose | CIUS-PT ; DL 28/2019 ; Portaria 195/2020 |
| PT4 | Parité de résultats avec le schematron de l'eSPap exécuté par un processeur XSLT 2.0 | eSPap |
| PT5 | Signature électronique qualifiée (PAdES) d'un PDF écrit par la librairie, sans perte de sa conformité PDF/A : les PDF sans signature qualifiée ne sont admis que jusqu'au 31/12/2026 (31/12/2027 selon le budget 2027) | loi 73-A/2025 ; DL 28/2019 ; ETSI EN 319 142-1 |

### RO — Roumanie

| ID | Exigence | Référence |
|---|---|---|
| RO1 | CIUS-RO 1.0.1, la CIUS roumaine d'EN 16931 que valide RO e-Factura, en UBL 2.1 : identifiant BT-24 `urn:cen.eu:en16931:2017#compliant#urn:efactura.mfinante.ro:CIUS-RO:1.0.1` ; règles BR-RO (types de document 380, 384, 389, 751 et 381, numéro de facture, TVA en RON pour une facture en devise, identifiants du vendeur et de l'acheteur, adresses, code de județ ISO 3166-2:RO et secteurs de Bucarest, dates AAAA-MM-JJ, longueurs et nombres de répétitions maximaux) et BR-DEC-RO (deux décimales au plus) | OMF 4092/2022 ; ANAF, schematron CIUS-RO 1.0.9 |
| RO2 | Les mêmes règles en CII D16B, que l'OMF 4092/2022 admet sans que l'ANAF publie de schematron CII | OMF 4092/2022 ; note de l'ANAF sur l'OMF 4092/2022 |
| RO3 | Code d'identification fiscale roumain (CUI/CIF : 2 à 10 chiffres, le dernier une clé de contrôle) du vendeur, de l'acheteur et du représentant fiscal (BT-31, BT-32, BT-48, BT-63), que la CIUS-RO ne vérifie pas | ANAF |
| RO4 | Parité de résultats avec le schematron de l'ANAF exécuté par un processeur XSLT 2.0 | ANAF |

### SK — Slovaquie

| ID | Exigence | Référence |
|---|---|---|
| SK1 | eFaktúra : Peppol BIS Billing 3.0 en UBL 2.1, avec l'identifiant BT-24 de Peppol, obligatoire au 01/01/2027 entre assujettis à la TVA établis en Slovaquie (B2B et B2G), au 01/07/2030 à l'international ; type 384 admis entre deux parties slovaques (PEPPOL-EN16931-P0112) | loi 385/2025 Z.z. (loi TVA 222/2004) ; Peppol BIS 3.0 |
| SK2 | Exigences de la transposition au-delà de Peppol BIS : adresses postales complètes (rue, ville, code postal) du vendeur, de l'acheteur et du représentant fiscal ; adresse électronique de schéma 0245 (DIČ) d'une partie slovaque (BT-34, BT-49) ; IČ DPH du vendeur et de l'acheteur selon les catégories de TVA (BT-31, BT-48, BT-63) ; IČO d'une société slovaque (BT-30, BT-47) ; forme juridique et inscription au registre du vendeur (BT-33) ; date du fait générateur (BT-7 ou BT-8) quand la livraison n'est pas datée du jour d'émission ; référence de la facture corrigée (BT-25) d'une facture rectificative | FS, transposition 1.13 ; FS, FAQ ; Peppol, exigences de l'autorité slovaque |
| SK3 | Format des identifiants slovaques : DIČ (10 chiffres), IČ DPH (SK suivi de 10 chiffres), IČO (8 chiffres), sans clé de contrôle officielle | FS |
| SK4 | Document de données fiscales TDD SK 1.0.0 (`urn:peppol:taxdata:sk-1`, 87 règles IBR-TDD), que le point d'accès de l'émetteur ou du destinataire tire de la facture et envoie à la Finančná správa (modèle à cinq coins) | OpenPeppol, TDD SK 1.0.0 |
| SK5 | Autofactures (389) et avoirs d'autofacturation (261) de Peppol BIS Self-Billing 3.0, que l'eFaktúra transporte avec les mêmes exigences nationales que la facture 380 | FS, FAQ (exemples 27 et 45) ; Peppol BIS Self-Billing 3.0 |

### N — Non fonctionnel

| ID | Exigence |
|---|---|
| N1 | Pur Go : pas de CGO, de Java, de binaire externe ni de service distant |
| N2 | Licence de la librairie et des artefacts embarqués (Factur-X Apache-2.0, FNFE EUPL, KoSIT Apache-2.0) |
| N3 | Tests sur le corpus officiel, cas négatifs compris |
| N4 | Maintenance au rythme des publications (Factur-X, listes de codes, FNFE, KoSIT) |
| N5 | Performance : streaming, allocations, dépendances |
| N6 | Stratégie de validation : règles réimplémentées en Go ou moteur XSLT 2.0 |

## 4. ZeRechnung face à la grille

État de `main` au commit [`a4f328a`](https://github.com/ritoon/zerechnung/commit/a4f328aaa193295facb50adde529b572b248fa13) du 17/11/2026, après la fusion de la syntaxe UBL 2.1 et de ses suites : lecture, écriture et validation EN 16931 ([PR #34](https://github.com/ritoon/zerechnung/pull/34)), schéma XSD UBL 2.1 ([PR #36](https://github.com/ritoon/zerechnung/pull/36)), schematrons BR-FR et XRechnung UBL ([PR #38](https://github.com/ritoon/zerechnung/pull/38)) et schematron Peppol UBL ([PR #39](https://github.com/ritoon/zerechnung/pull/39)). Les critères X10, DE1 et X7 sont notés au commit [`6f892aa`](https://github.com/ritoon/zerechnung/commit/6f892aa908cd620fe8f2e095587daece3b3ca74d), après la validation des factures XRECHNUNG contre le XSD CII D16B ([PR #45](https://github.com/ritoon/zerechnung/pull/45)). Les critères DE4 et DE5 sont notés au commit [`3905159`](https://github.com/ritoon/zerechnung/commit/3905159be08fa1707e073a74f2427145b050bff8), après le contrôle du format et de la clé de la Leitweg-ID et de la GEBA ([PR #42](https://github.com/ritoon/zerechnung/pull/42)). Le critère R5 est noté au commit [`4767fba`](https://github.com/ritoon/zerechnung/commit/4767fbaa3732a0e7ee04f17ad063f2f1502c6012), après la lecture du XML ZUGFeRD 1.0 ([PR #41](https://github.com/ritoon/zerechnung/pull/41)), et les critères X7 et X11 au commit [`442deb0`](https://github.com/ritoon/zerechnung/commit/442deb0d63945aac75cc9a1eb7b8d7ded0d33803), après les règles de syntaxe du schematron EXTENDED-CTC-FR ([PR #47](https://github.com/ritoon/zerechnung/pull/47)). Les critères DE3 et N3 sont notés au commit [`d63e792`](https://github.com/ritoon/zerechnung/commit/d63e792cfeaae64aa10c44ae1be4e27cbb1f0daf), après la mise en CI des tests sur les artefacts officiels et de la comparaison avec KoSIT et Mustang ([PR #44](https://github.com/ritoon/zerechnung/pull/44)). Les critères X4, X5, X6, X11, DE3, N4 et N6 sont revus au commit [`a580779`](https://github.com/ritoon/zerechnung/commit/a580779a9e31987a65e440f0eac79f4339e73c0e), après l'alignement de BASIC, EN 16931 et EXTENDED sur les schematrons Factur-X 1.09.2 ([PR #51](https://github.com/ritoon/zerechnung/pull/51)) ; ce commit est celui de la première version publiée, [v0.1.0](https://github.com/ritoon/zerechnung/releases/tag/v0.1.0) (17/11/2026). Les critères NL1 à NL3 sont notés, et W6, N3 et N4 revus, au commit [`f23662b`](https://github.com/ritoon/zerechnung/commit/f23662b3ee9cfa79f857bc930bcd6e22cab475e2) du 21/11/2026, après les règles néerlandaises NLCIUS en CII et en UBL ([PR #54](https://github.com/ritoon/zerechnung/pull/54)). Le critère NL2 est noté, et NL3 revu, au commit [`2f803e4`](https://github.com/ritoon/zerechnung/commit/2f803e4aeaedf92159c90bb948dd46edf5304139) du 21/11/2026, après l'extension G-rekening de SI-UBL 2.0 ([PR #57](https://github.com/ritoon/zerechnung/pull/57)). Le critère NL3 est noté, et NL2 revu, au commit [`6d52cb6`](https://github.com/ritoon/zerechnung/commit/6d52cb686e842d0c44c353fe1821c02ef1374c05) du 21/11/2026, après l'écriture de l'extension G-rekening en UBL ([PR #58](https://github.com/ritoon/zerechnung/pull/58)) et la parité NLCIUS avec les XSLT de la NPa ([PR #60](https://github.com/ritoon/zerechnung/pull/60)). Le critère P8 est revu après le rejet explicite d'un hôte non PDF/A ([PR #61](https://github.com/ritoon/zerechnung/pull/61)), et P9 après la validation PDF/A-2 et PDF/A-3 lisible sans rendu ([PR #63](https://github.com/ritoon/zerechnung/pull/63)). Le critère P8 est noté, et W3 revu, au commit [`fe8db5e`](https://github.com/ritoon/zerechnung/commit/fe8db5e1bb2233ac0180c33195f0c92879d9f20f) du 21/11/2026, après la conversion d'un PDF quelconque en PDF/A-3 ([PR #68](https://github.com/ritoon/zerechnung/pull/68)). Le critère P9 est noté, et P8 revu, au commit [`3ab8263`](https://github.com/ritoon/zerechnung/commit/3ab8263ad354b09228e03a2c3a4509b4feebecff) du 21/11/2026, après la lecture du contenu des pages, des programmes de police et des données JPEG 2000 ([PR #73](https://github.com/ritoon/zerechnung/pull/73)). Les critères IT1 à IT4 sont notés au commit [`de24028`](https://github.com/ritoon/zerechnung/commit/de2402826c7262c8e64c986fcc3767384043a3c8) du 21/11/2026, après les règles italiennes CIUS-IT en CII et en UBL ([PR #76](https://github.com/ritoon/zerechnung/pull/76)). Le critère IT4 est revu au commit [`26c5f30`](https://github.com/ritoon/zerechnung/commit/26c5f301fed32c4cb51228e9458d74a37c1bc8f9) du 21/11/2026, après la lecture et l'écriture de FatturaPA ([PR #78](https://github.com/ritoon/zerechnung/pull/78)). Le critère IT4 est noté au commit [`433051c`](https://github.com/ritoon/zerechnung/commit/433051c03a44aef045a528e05e1a47545765d2c3) du 21/11/2026, après la validation de FatturaPA contre son schéma XSD ([PR #79](https://github.com/ritoon/zerechnung/pull/79)). Le critère IT3 est noté au commit [`125f6cd`](https://github.com/ritoon/zerechnung/commit/125f6cddc4bd143b448829a7c9569078f2fb381b) du 22/11/2026, après la lecture et l'écriture des extensions italiennes EXT-IT dans `ubl` ([PR #85](https://github.com/ritoon/zerechnung/pull/85)), qui suivent leurs règles ([PR #82](https://github.com/ritoon/zerechnung/pull/82)). Les critères ES1 à ES4 sont notés au commit [`2349488`](https://github.com/ritoon/zerechnung/commit/2349488721bd1f2ec7d20e6c411911407f058797) du 22/11/2026, après la lecture, l'écriture et la validation de Facturae ([PR #84](https://github.com/ritoon/zerechnung/pull/84)). Le critère IT5 est noté au commit [`351aad4`](https://github.com/ritoon/zerechnung/commit/351aad4342f8b05ef2a53f6df9d02feca21ca5c2) du 22/11/2026, après la signature et la vérification des fichiers FatturaPA ([PR #83](https://github.com/ritoon/zerechnung/pull/83)). Le critère IT6 est noté au commit [`364f543`](https://github.com/ritoon/zerechnung/commit/364f543625d83547359e0db1b0d6c6525222aa07) du 22/11/2026, après les contrôles du SDI sur le contenu des fichiers FatturaPA ([PR #86](https://github.com/ritoon/zerechnung/pull/86)). Les critères PT1 à PT5 sont notés au commit [`94c7c6a`](https://github.com/ritoon/zerechnung/commit/94c7c6a2f9d24e90f7ff5fcf9075e95e3f3641e4) du 22/11/2026, après les règles portugaises de la CIUS-PT ([PR #104](https://github.com/ritoon/zerechnung/pull/104)). Le critère PT4 est noté au commit [`b8c4f35`](https://github.com/ritoon/zerechnung/commit/b8c4f3595a151a9f7600880e25062b3004fbe4fb) du 22/11/2026, après la comparaison de la CIUS-PT au schematron de l'eSPap dans le job de parité ([PR #107](https://github.com/ritoon/zerechnung/pull/107)). Les critères X7, X11, FR7 et FR14 sont notés au commit [`fb54b08`](https://github.com/ritoon/zerechnung/commit/fb54b08cf9d54175f3fb24345113d9d75855f74c) du 22/11/2026, après les règles EXTENDED-CTC-FR de la FNFE en CII et en UBL ([PR #116](https://github.com/ritoon/zerechnung/pull/116)). Le critère P12, signature PAdES des PDF hybrides ([#74](https://github.com/ritoon/zerechnung/issues/74)), est noté au commit [`7beddbe`](https://github.com/ritoon/zerechnung/commit/7beddbe9d4e19da6e520b2239fa6613fe29f00c3) du 22/11/2026 ([PR #122](https://github.com/ritoon/zerechnung/pull/122)). Le critère ES5, signature XAdES-EPES des factures Facturae ([#121](https://github.com/ritoon/zerechnung/issues/121)), est noté au commit [`9b9f489`](https://github.com/ritoon/zerechnung/commit/9b9f489814bb03ca48b4c4a869b185441e5bfbc2) du 22/11/2026 ([PR #123](https://github.com/ritoon/zerechnung/pull/123)). Les critères RO1 à RO4, règles roumaines de la CIUS-RO ([#101](https://github.com/ritoon/zerechnung/issues/101)), sont notés au commit [`f9f60f8`](https://github.com/ritoon/zerechnung/commit/f9f60f8209812783d54c929e61142e8a19012ef9) du 23/11/2026 ([PR #153](https://github.com/ritoon/zerechnung/pull/153)). Les critères SK1 à SK5, Slovaquie ([#102](https://github.com/ritoon/zerechnung/issues/102)), sont notés le 23/11/2026 : SK2 et SK3 restent 🟡 tant que la [PR #155](https://github.com/ritoon/zerechnung/pull/155) est en revue. Les 102 critères sont notés avec la légende de la [section 5](#5-matrice--qui-couvre-quoi). Chaque écart renvoie à une issue étiquetée [`conformité`](https://github.com/ritoon/zerechnung/issues?q=is%3Aissue+label%3Aconformit%C3%A9).

| Famille | ✅ | 🟡 | ❌ | · |
|---|---|---|---|---|
| X — Données XML (19) | 17 | 2 | 0 | |
| P — Conteneur PDF (12) | 12 | 0 | 0 | |
| R — Lecture et extraction (8) | 8 | 0 | 0 | |
| W — Écriture (6) | 6 | 0 | 0 | |
| FR — Réforme française (15) | 14 | 0 | 0 | 1 |
| DE — Allemagne (6) | 5 | 1 | 0 | |
| UK — Royaume-Uni (2) | 1 | 1 | 0 | |
| NL — Pays-Bas (3) | 3 | 0 | 0 | |
| IT — Italie (6) | 6 | 0 | 0 | |
| ES — Espagne (5) | 3 | 2 | 0 | |
| PT — Portugal (5) | 5 | 0 | 0 | |
| RO — Roumanie (4) | 4 | 0 | 0 | |
| SK — Slovaquie (5) | 1 | 2 | 1 | 1 |
| N — Non fonctionnel (6) | 5 | 1 | 0 | |
| **Total (102)** | **90** | **9** | **1** | **2** |

### Reste à faire

Sont faits : la lecture et l'écriture de tout le jeu de données EXTENDED sans perte silencieuse ([#5](https://github.com/ritoon/zerechnung/issues/5), [PR #26](https://github.com/ritoon/zerechnung/pull/26)), le passage à Factur-X 1.09.2 / ZUGFeRD 2.5.2, avec les XSD 1.09.2, BG-34, BT-215/216 et les règles BR-FXEXT ([#4](https://github.com/ritoon/zerechnung/issues/4), [PR #25](https://github.com/ritoon/zerechnung/pull/25)), PDF/A-4 ([#6](https://github.com/ritoon/zerechnung/issues/6)), les prérequis PDF/A-3 du conteneur vérifiables sans rendu : polices incorporées, JavaScript et actions interdites, cohérence entre `/Info` et le XMP ([#7](https://github.com/ritoon/zerechnung/issues/7), [PR #27](https://github.com/ritoon/zerechnung/pull/27)), les pièces jointes complémentaires (`/AFRelationship /Supplement`) à l'écriture et leur contrôle ([#9](https://github.com/ritoon/zerechnung/issues/9), [PR #29](https://github.com/ritoon/zerechnung/pull/29)), l'`/AFRelationship` selon le profil et le pays (« Alternative » seule en Allemagne) à l'écriture et au contrôle ([#10](https://github.com/ritoon/zerechnung/issues/10), [PR #31](https://github.com/ritoon/zerechnung/pull/31)), les règles Peppol BIS Billing 3.0, appliquées aux factures Peppol ou sur option ([#12](https://github.com/ritoon/zerechnung/issues/12), [PR #33](https://github.com/ritoon/zerechnung/pull/33) pour le CII, [PR #39](https://github.com/ritoon/zerechnung/pull/39) pour l'UBL), la syntaxe UBL 2.1 en lecture, écriture et validation : schéma XSD, règles EN 16931, BR-FR, BR-DE et Peppol des schematrons UBL ([#11](https://github.com/ritoon/zerechnung/issues/11), PRs [#34](https://github.com/ritoon/zerechnung/pull/34), [#36](https://github.com/ritoon/zerechnung/pull/36), [#38](https://github.com/ritoon/zerechnung/pull/38) et [#39](https://github.com/ritoon/zerechnung/pull/39)), les profils admis par pays ([#14](https://github.com/ritoon/zerechnung/issues/14)), les contrôles Chorus Pro ([#15](https://github.com/ritoon/zerechnung/issues/15)), l'option pour la TVA sur les débits ([#16](https://github.com/ritoon/zerechnung/issues/16)), la validation des factures XRECHNUNG contre le XSD CII D16B de KoSIT, EXTENDED-CTC-FR gardant le XSD EXTENDED, inclus dans le D22B de la FNFE ([#18](https://github.com/ritoon/zerechnung/issues/18), [PR #45](https://github.com/ritoon/zerechnung/pull/45)), le format et la clé de la Leitweg-ID et de la GEBA ([#17](https://github.com/ritoon/zerechnung/issues/17), [PR #42](https://github.com/ritoon/zerechnung/pull/42)) et les règles de syntaxe du schematron EXTENDED-CTC-FR, appliquées aux factures EXTENDED-CTC-FR en CII ([#48](https://github.com/ritoon/zerechnung/issues/48), [PR #47](https://github.com/ritoon/zerechnung/pull/47)) : la famille FR est entièrement couverte. La lecture du XML ZUGFeRD 1.0 est faite aussi ([#13](https://github.com/ritoon/zerechnung/issues/13), [PR #41](https://github.com/ritoon/zerechnung/pull/41)). La parité avec KoSIT et Mustang est prouvée en CI, avec les tests sur les artefacts officiels et les cas négatifs du corpus ([#19](https://github.com/ritoon/zerechnung/issues/19), [PR #44](https://github.com/ritoon/zerechnung/pull/44)). Enfin, BASIC et EXTENDED reçoivent le schematron Factur-X 1.09.2 de leur profil, et EN 16931 aussi quand le XML vient d'un PDF Factur-X, ce qui supprime les écarts avec Mustang dus aux schematrons Factur-X ([PR #51](https://github.com/ritoon/zerechnung/pull/51)). Les règles néerlandaises NLCIUS sont faites aussi, en CII et en UBL (SI-UBL 2.0), avec leurs tests sur les artefacts de la NPa et les fichiers de test de SimplerInvoicing exécutés à chaque push ([PR #54](https://github.com/ritoon/zerechnung/pull/54)), ainsi que l'extension G-rekening de SI-UBL 2.0, en validation et en écriture UBL ([#55](https://github.com/ritoon/zerechnung/issues/55), [PR #57](https://github.com/ritoon/zerechnung/pull/57) et [PR #58](https://github.com/ritoon/zerechnung/pull/58)). Leur parité avec les XSLT de la NPa est prouvée en CI ([#56](https://github.com/ritoon/zerechnung/issues/56), [PR #60](https://github.com/ritoon/zerechnung/pull/60)) : la famille NL est entièrement couverte. Côté conteneur, `Embed` et `Create` refusent sur option un hôte qui ne déclare pas PDF/A-2, PDF/A-3 ou PDF/A-4 (`EmbedOptions.RequirePDFA`, `zerechnung embed -require-pdfa`) : c'est le premier point de [#8](https://github.com/ritoon/zerechnung/issues/8) ([PR #61](https://github.com/ritoon/zerechnung/pull/61)). `CheckContainer` vérifie aussi les exigences de PDF/A-2 et PDF/A-3 lisibles sans rendu (PDF-41 à PDF-69), confrontées au corpus de tests de veraPDF : c'est le deuxième point de [#8](https://github.com/ritoon/zerechnung/issues/8), désormais fermée ([PR #63](https://github.com/ritoon/zerechnung/pull/63)). La conversion d'un PDF quelconque en PDF/A-3 est faite aussi, en pur Go et partielle : ce qui demanderait un moteur PDF (police à incorporer, DeviceCMYK sans profil, annotation sans apparence…) est refusé avec ses raisons, et veraPDF vérifie en CI les fichiers convertis ([#62](https://github.com/ritoon/zerechnung/issues/62), [PR #68](https://github.com/ritoon/zerechnung/pull/68)). La validation PDF/A lit aussi le contenu des pages, les programmes de police et les données JPEG 2000 : 609 des 614 fichiers invalides du corpus veraPDF sont signalés, et la conversion refuse ce qu'elle laissait jusque-là à veraPDF ([#65](https://github.com/ritoon/zerechnung/issues/65), [PR #73](https://github.com/ritoon/zerechnung/pull/73)) : la famille P est entièrement couverte. Les règles italiennes de la CIUS-IT sont faites en CII et en UBL, avec le contrôle de la Partita IVA et du Codice Fiscale : c'est la première étape de [#69](https://github.com/ritoon/zerechnung/issues/69) ([PR #76](https://github.com/ritoon/zerechnung/pull/76)). FatturaPA est lu et écrit, avec des blocs nationaux typés dans le modèle et les correspondances des annexes 4 et 5 des règles techniques ([PR #78](https://github.com/ritoon/zerechnung/pull/78)), et validé contre son schéma XSD 1.2.4, avec les mêmes verdicts que xmllint ([PR #79](https://github.com/ritoon/zerechnung/pull/79)). Les 45 règles des extensions italiennes EXT-IT (BR-IT-DE) sont vérifiées sur la facture domestique en UBL, BR-IT-DE-052 aussi en CII ([PR #82](https://github.com/ritoon/zerechnung/pull/82)) ; `ubl.Parse` et `ubl.Marshal` les lisent et les écrivent dans les blocs nationaux du modèle, et une FatturaPA convertie en UBL puis retour garde ce qu'elles portent ([PR #85](https://github.com/ritoon/zerechnung/pull/85)). Les fichiers FatturaPA se signent et se vérifient en CAdES (`.xml.p7m`) et en XAdES Baseline B, avec les contrôles de réception du SDI qui portent sur la signature et le nom du fichier ; OpenSSL, xmlsec1 et EU DSS vérifient en CI les fichiers signés par ZeRechnung, et ZeRechnung ceux qu'ils signent ([#72](https://github.com/ritoon/zerechnung/issues/72), [PR #83](https://github.com/ritoon/zerechnung/pull/83)). `validate.XML` applique aussi à un document FatturaPA les 40 contrôles du SDI sur le contenu qui ne demandent aucune de ses données, sous leurs codes (00300 à 00476), et `VerifySignature` celui de la taille du fichier (00003) ([PR #86](https://github.com/ritoon/zerechnung/pull/86)) : la famille IT est entièrement couverte, et tous les points de [#69](https://github.com/ritoon/zerechnung/issues/69) sont faits. Facturae, le format espagnol, est lu (3.2 à 3.2.2), écrit (3.2.2) et validé contre le schéma de sa version, avec une correspondance EN 16931 propre au paquet, faute de correspondance officielle, et des blocs nationaux typés ([#70](https://github.com/ritoon/zerechnung/issues/70), [PR #84](https://github.com/ritoon/zerechnung/pull/84)). L'UBL de la solution publique de l'AEAT (ES3) et les règles BR-ES (ES4) restent à suivre : ils reposent sur EN 16931:2026 et UBL 2.5, et les règles de l'AEAT sont un brouillon sans codes d'erreur ni schematron. Les écarts de `ubl.Marshal` avec l'annexe I sont listés dans la [PR #84](https://github.com/ritoon/zerechnung/pull/84). Les règles portugaises de la CIUS-PT sont faites, en UBL : le schematron de l'eSPap est reproduit et évalué en Go pur, avec les mêmes constats que Saxon sur les 15 exemples officiels, les 3 factures de test et 5 462 des 5 765 variantes (les 303 autres sont des arrêts de Saxon sur une erreur de type XPath), le NIF est contrôlé en avertissement, et un PDF écrit par `Create` reçoit une signature PAdES sans nouvelle erreur PDF/A ([#71](https://github.com/ritoon/zerechnung/issues/71), fermée, [PR #104](https://github.com/ritoon/zerechnung/pull/104)). La comparaison avec Saxon est dans le job de parité depuis la [PR #107](https://github.com/ritoon/zerechnung/pull/107), sans écart (PT4) : la famille PT est entièrement couverte. Les règles métier BR-FREXT du profil EXTENDED-CTC-FR sont faites, en CII et en UBL : les schematrons EXTENDED-CTC-FR de la FNFE (France_RFE 1.4.0.04) remplacent les règles CEN pour ce profil, l'UBL a son mode EXTENDED-CTC-FR comme le CII, et le job de parité compare les constats à ceux des XSLT de la FNFE sur 227 fichiers (chantier A de [#75](https://github.com/ritoon/zerechnung/issues/75), [PR #116](https://github.com/ritoon/zerechnung/pull/116)). Les trois autres chantiers de [#75](https://github.com/ritoon/zerechnung/issues/75), le cycle de vie CDAR, l'e-reporting et le mode plateforme agréée, ont chacun leur issue ([#109](https://github.com/ritoon/zerechnung/issues/109), [#110](https://github.com/ritoon/zerechnung/issues/110), [#111](https://github.com/ritoon/zerechnung/issues/111)). La signature PAdES des PDF hybrides et la vérification des signatures reçues sont faites ([#74](https://github.com/ritoon/zerechnung/issues/74), [PR #122](https://github.com/ritoon/zerechnung/pull/122)) : critère P12. La signature XAdES-EPES des factures Facturae et la vérification des signatures reçues sont faites ([#121](https://github.com/ritoon/zerechnung/issues/121), fermée, [PR #123](https://github.com/ritoon/zerechnung/pull/123)) : critère ES5. Les règles roumaines de la CIUS-RO sont faites ([#101](https://github.com/ritoon/zerechnung/issues/101), fermée, [PR #153](https://github.com/ritoon/zerechnung/pull/153)) : le schematron 1.0.9 de l'ANAF est reproduit et évalué par l'interpréteur XPath 2.0 du CIUS-PT, devenu le paquet `internal/schematron`, transposé en CII faute de schematron CII, et sa parité avec Saxon est prouvée dans le job de parité : critères RO1 à RO4. La Slovaquie est en revue dans la [PR #155](https://github.com/ritoon/zerechnung/pull/155) ([#102](https://github.com/ritoon/zerechnung/issues/102)) : le jeu `Slovakia` (SK-01 à SK-15), ajouté par `Auto` pour un vendeur établi en Slovaquie, contrôle ce que la transposition exige au-delà de Peppol BIS et le format des identifiants slovaques (SK2, SK3) ; le TDD SK est laissé aux points d'accès (SK4) et l'autofacturation Peppol a son issue ([#156](https://github.com/ritoon/zerechnung/issues/156), SK5).

| Thème | Issue | Critères |
|---|---|---|
| Qualité et veille | [#20](https://github.com/ritoon/zerechnung/issues/20) Veille réglementaire et points ouverts de la norme | X9, X13, X19, DE6, UK2, ES3, ES4, N4 |
| Réforme française : cycle de vie, e-reporting, plateforme agréée | [#109](https://github.com/ritoon/zerechnung/issues/109) Statuts du cycle de vie (CDAR), [#110](https://github.com/ritoon/zerechnung/issues/110) E-reporting (flux 10), [#111](https://github.com/ritoon/zerechnung/issues/111) Mode plateforme agréée, sous-issues de [#75](https://github.com/ritoon/zerechnung/issues/75) | FR15 |
| Slovaquie : autofacturation Peppol | [#156](https://github.com/ritoon/zerechnung/issues/156) Décider de la prise en charge de Peppol Self-Billing 3.0 | SK5 |

### Détail par critère

**X — Données XML**

| ID | État | Constat | Issue |
|---|---|---|---|
| X1 | ✅ | Écriture CII selon les schémas Factur-X (D22B) ; lecture des instances D16B et des variantes ZUGFeRD 2.0 et 2.1 | |
| X2 | ✅ | Lecture, écriture, XSD et schematron MINIMUM 1.09 | |
| X3 | ✅ | Lecture, écriture, XSD et schematron BASIC WL 1.09 | |
| X4 | ✅ | Lecture, écriture, XSD ; schematron BASIC 1.09.2 : règles métier du CEN et 48 assertions de listes de codes (FX-SCH-A) à la place des BR-CL | [PR #51](https://github.com/ritoon/zerechnung/pull/51) |
| X5 | ✅ | Lecture, écriture, XSD, 793 assertions CEN pour un XML seul, comme KoSIT ; dans un PDF Factur-X (option `Hybrid`, fixée par `Check` et `Create`), schematron EN 16931 1.09.2, avec 58 assertions de listes de codes à la place des BR-CL | [PR #51](https://github.com/ritoon/zerechnung/pull/51) |
| X6 | ✅ | Sous-lignes 1.08 ; ajouts 1.09 lus et écrits (BG-34, BT-215/216), prix négatifs acceptés ; schematron EXTENDED 1.09.2 : règles CEN retenues, 209 assertions de listes de codes à la place des BR-CL et 61 règles BR-FXEXT-* ; tout le jeu de données du XSD EXTENDED est lu et réécrit, en champs typés ou en extensions | [#5](https://github.com/ritoon/zerechnung/issues/5) (fermée), [PR #51](https://github.com/ritoon/zerechnung/pull/51) |
| X7 | ✅ | Deux graphies de l'identifiant, schéma EXTENDED (inclus dans le XSD CII D22B de la FNFE, vérifié sur les tables), BR-FR sur option. Les schematrons EXTENDED-CTC-FR de la FNFE (France_RFE 1.4.0.04), avec leurs niveaux et leurs messages, à la place des règles CEN : en CII, 763 règles (228 règles métier, dont 35 BR-FREXT, 434 CII-SR, 92 CII-DT et 9 règles propres) ; en UBL, 953 règles (242 règles métier, dont 61 BR-FREXT, 636 UBL-CR, 47 UBL-SR, 24 UBL-DT et 4 règles propres). Mêmes constats que les XSLT de la FNFE exécutées par Saxon, dans le job de parité, sur les 10 exemples officiels, les 4 factures du dépôt et 213 variantes (un écart justifié, un arrêt de la XSLT CII) | [#18](https://github.com/ritoon/zerechnung/issues/18) (fermée), [#48](https://github.com/ritoon/zerechnung/issues/48) (fermée), [PR #47](https://github.com/ritoon/zerechnung/pull/47), [#75](https://github.com/ritoon/zerechnung/issues/75), [PR #116](https://github.com/ritoon/zerechnung/pull/116) |
| X8 | ✅ | `xrechnung.xml`, BR-DE appliquées d'office, niveaux KoSIT des scénarios extension et CVD | |
| X9 | 🟡 | BT-24 écrit selon le profil, détection tolérante des variantes ; `urn:cen.eu:en16931:2026` est lu comme EN 16931:2017 | [#20](https://github.com/ritoon/zerechnung/issues/20) |
| X10 | ✅ | XSD Factur-X 1.09.2 compilés pour les cinq profils ; XSD CII D16B de KoSIT pour XRECHNUNG ; XSD EXTENDED pour EXTENDED-CTC-FR, inclus dans le XSD CII D22B de la FNFE (vérifié sur les tables) ; XSD OASIS UBL 2.1 d'Invoice et CreditNote pour l'UBL (contenu des extensions non vérifié) | [#18](https://github.com/ritoon/zerechnung/issues/18) (fermée) |
| X11 | ✅ | CII : 793 assertions CEN v1.3.17 et 544 règles Factur-X (schematrons MINIMUM et BASIC WL 1.09 ; 315 assertions de listes de codes des schematrons BASIC, EN 16931 et EXTENDED 1.09.2, générées depuis leurs codedb, à la place des BR-CL du CEN ; 61 règles BR-FXEXT-* d'EXTENDED 1.09.2) ; là où le schematron Factur-X s'applique, seules les règles de syntaxe CII qu'il reprend sont signalées, et CII-SR-465 et 466 sont des erreurs ; pour EXTENDED-CTC-FR, les 763 règles du schematron CII de la FNFE à la place des règles CEN. UBL : règles métier et listes de codes avec les contextes et les tests des artefacts CEN UBL, et 759 règles de syntaxe UBL-CR, UBL-SR et UBL-DT ; pour EXTENDED-CTC-FR, les 953 règles du schematron UBL de la FNFE | [#4](https://github.com/ritoon/zerechnung/issues/4) (fermée), [PR #51](https://github.com/ritoon/zerechnung/pull/51), [PR #116](https://github.com/ritoon/zerechnung/pull/116) |
| X12 | ✅ | XSD par profil et éléments « not used » ; `cii.Marshal` n'écrit que ce que le profil autorise | |
| X13 | ✅ | Listes CEN v1.3.17 générées par `go generate` ; mise à jour du 15/11/2026 à suivre | [#20](https://github.com/ritoon/zerechnung/issues/20) |
| X14 | ✅ | Décimaux exacts, BR-CO, BR-DEC, BR-FR-DEC | |
| X15 | ✅ | BR-CL-01, BR-FR-04, BR-DE-17 | |
| X16 | ✅ | `ubl.Parse` et `ubl.Marshal` : Invoice et CreditNote UBL 2.1 dans le même modèle que le CII (liaison CEN/TS 16931-3-2) ; syntaxe détectée d'après l'élément racine par `validate` et la CLI ; un UBL embarqué dans un PDF Factur-X est refusé | [#11](https://github.com/ritoon/zerechnung/issues/11) (fermée) |
| X17 | ✅ | BG-24 lu et écrit (base64), BR-FR-17/18, BR-DE-22 | |
| X18 | ✅ | `ParentLineID`, `LineStatusReasonCode`, totaux qui ignorent GROUP et INFORMATION, BR-FR-MV-* | |
| X19 | 🟡 | Suivi, rien à implémenter tant que les textes ne sont pas publiés | [#20](https://github.com/ritoon/zerechnung/issues/20) |

**P — Conteneur PDF**

| ID | État | Constat | Issue |
|---|---|---|---|
| P1 | ✅ | `Embed` et `Create` sur un PDF existant, sans visuel généré | |
| P2 | ✅ | PDF-10, PDF-11, PDF-28 ; noms hérités acceptés en lecture | |
| P3 | ✅ | `/AF` (PDF-15) et `/AFRelationship` selon le profil et le pays, d'après le tableau FX 1.09 §6.2.2 : `Data` pour MINIMUM et BASIC WL (PDF-14) ; au-delà, `Alternative` seule quand les règles allemandes s'appliquent (PDF-40, erreur : XRECHNUNG, jeux `Germany` ou `GermanyProfile`, `Auto` pour un vendeur en Allemagne), `Data` admis en plus d'`Alternative` et `Source` avec les règles françaises | [#10](https://github.com/ritoon/zerechnung/issues/10), [PR #31](https://github.com/ritoon/zerechnung/pull/31) |
| P4 | ✅ | PDF-16 à PDF-20 | |
| P5 | ✅ | XMP fusionné avec l'existant, schéma d'extension ; PDF-21 à PDF-27 | |
| P6 | ✅ | PDF/A-3 (A, B, U) et PDF/A-4 (F, E) ; `pdfaid:rev` (PDF-29) et version PDF (PDF-30) contrôlés ; `Embed` garde PDF/A-4 et déclare PDF/A-4f un PDF 2.0 | [#6](https://github.com/ritoon/zerechnung/issues/6) (fermée) |
| P7 | ✅ | Chiffrement (PDF-01), output intent et profil ICC (PDF-06, PDF-07), `/ID` (PDF-08) ; polices incorporées (PDF-31, avertissement : polices des ressources, contenu des pages non lu), JavaScript et actions interdites, `/AA` (PDF-32 à PDF-34), cohérence entre `/Info` et le XMP (PDF-35), `/AFRelationship`, type MIME et présence dans un `/AF` des autres pièces jointes (PDF-36, PDF-37, PDF-39), filtre LZW (PDF-38) | [#7](https://github.com/ritoon/zerechnung/issues/7) (fermée) |
| P8 | ✅ | Conversion partielle, en pur Go et sans moteur de rendu : `ConvertPDFA`, `EmbedOptions.ConvertPDFA` (donc `CreateOptions.Embed`), `zerechnung pdfa` et `zerechnung embed -convert-pdfa` réécrivent un PDF 1.x en PDF/A-3 : output intent (profil d'une output intent existante, sinon sRGB v2.1 calculé), XMP PDF/A-3 fusionné et `/ID`, retrait du JavaScript, des actions interdites, des `/AA` et des autres éléments interdits, flux LZW recompressés en Flate, états graphiques, images et annotations nettoyés, ressources écrites dans les pages, formes, motifs et polices Type 3, pièces jointes complétées et associées. Les flux de contenu sont lus selon l'usage, comme veraPDF. Ce qui demanderait un moteur PDF est refusé avec une erreur qui enveloppe `ErrNotConvertible` et en donne les raisons : police non incorporée qui affiche du texte visible, DeviceCMYK sans profil CMYK, annotation masquée ou sans apparence, opérateur hors ISO 32000-1, document signé, XFA dynamique, PDF 2.0. Le fichier converti repasse les règles PDF/A de `CheckContainer`. En CI, veraPDF 1.30.3 accepte 835 des 836 fichiers convertis du corpus veraPDF PDF/A-2b et PDF/A-3b (998 fichiers, 162 refusés, dont un seul valide : un document signé) et les 10 PDF non conformes générés par les tests ; le seul échec connu est un type de valeur d'extension XMP. Depuis la [PR #73](https://github.com/ritoon/zerechnung/pull/73), la conversion refuse aussi ce que les contrôles de P9 relèvent dans les glyphes et les largeurs des polices, les CID et les données JPEG 2000. Rejet sans conversion : avec `EmbedOptions.RequirePDFA` ou `zerechnung embed -require-pdfa`, `Embed` et `Create` refusent un hôte dont le XMP ne déclare pas PDF/A-2, PDF/A-3 ou PDF/A-4 (`ErrNotPDFA`). Sans ces options, un hôte non PDF/A est déclaré PDF/A et `Check` le signale après coup | [#8](https://github.com/ritoon/zerechnung/issues/8) (fermée), [PR #61](https://github.com/ritoon/zerechnung/pull/61), [#62](https://github.com/ritoon/zerechnung/issues/62) (fermée), [PR #68](https://github.com/ritoon/zerechnung/pull/68), [PR #73](https://github.com/ritoon/zerechnung/pull/73) |
| P9 | ✅ | Exigences de PDF/A-2 et PDF/A-3, niveau B, vérifiées sans rendu, en plus des prérequis de P7 : PDF-41 à PDF-69, PDF-71 et PDF-72, clause par clause d'ISO 19005-2 et 19005-3 dans la numérotation des profils veraPDF (syntaxe du fichier, output intents et profils ICC, espaces de couleur, états graphiques, images, XObjects, polices, annotations, formulaires, XMP, contenu optionnel, présentations). Le contenu des pages est lu, avec les formulaires, motifs, masques, glyphes Type 3 et apparences d'annotation qu'il utilise : opérateurs et ressources (PDF-71), syntaxe et imbrication de `q`, images en ligne, espaces de couleur posés par les opérateurs, surimpression, `ri` et transparence ; s'y ajoutent l'en-tête JP2 des images JPEG 2000, les CID des CMap embarquées et le `/ID` du trailer le plus récent d'un fichier linéarisé. Les programmes de police TrueType, CFF et OpenType et les glyphes Type 3 sont lus comme veraPDF les lit : glyphes présents dans le programme, largeurs à une unité près, aucun `.notdef`, `CharSet` et `CIDSet` des polices sous-ensembles exacts (PDF-72), noms d'un tableau `Differences` dans l'Adobe Glyph List avec une table cmap (3,1) (PDF-60). Sur les 998 fichiers PDF/A-2b et PDF/A-3b du corpus veraPDF, aucun des 384 fichiers valides n'a d'erreur PDF/A et 609 des 614 fichiers invalides sont signalés ; restent un type de valeur d'extension XMP et 4 fichiers d'identification PDF/A-2, que PDF-04, qui attend PDF/A-3 ou PDF/A-4, signale déjà comme tout le corpus. L'analyse est toujours active : elle ajoute environ 0,2 ms au contrôle d'une facture de 149 Ko. Hors périmètre, décision écrite dans le README : niveaux A et U (structure logique, correspondance Unicode), Factur-X n'exigeant que B. Non lus : programmes de police Type 1, types de valeur des schémas d'extension XMP ; règles appliquées en partie seulement à PDF/A-4 | [#8](https://github.com/ritoon/zerechnung/issues/8) (fermée), [PR #63](https://github.com/ritoon/zerechnung/pull/63), [#65](https://github.com/ritoon/zerechnung/issues/65) (fermée), [PR #73](https://github.com/ritoon/zerechnung/pull/73) |
| P10 | ✅ | Mise à jour incrémentale, signatures conservées, flux d'objets et flux xref gérés | |
| P11 | ✅ | `EmbedOptions.Attachments` (donc aussi `CreateOptions.Embed`) et `zerechnung embed -attach` ajoutent des pièces jointes écrites comme le XML : `/AFRelationship /Supplement` par défaut, `/F` et `/UF`, `/Params /ModDate`, entrée dans `/EmbeddedFiles` et dans le `/AF` du catalogue ; noms de facture refusés, homonyme de l'hôte remplacé ; format libre, comme PDF/A-3 et PDF/A-4f l'admettent (type MIME déduit de l'extension par défaut). `Check` signale une pièce jointe sans `/AFRelationship` (PDF-36), sans type MIME (PDF-37) ou absente de tout `/AF` (PDF-39) ; les pièces jointes de l'hôte sont conservées | [#9](https://github.com/ritoon/zerechnung/issues/9), [PR #29](https://github.com/ritoon/zerechnung/pull/29) |
| P12 | ✅ | `Sign` ajoute une signature PAdES Baseline B-B par mise à jour incrémentale : champ invisible à l'apparence vide, admis par PDF/A, `/Filter /Adobe.PPKLite`, `/SubFilter /ETSI.CAdES.detached`, CMS détaché avec signing-certificate-v2 et sans signing-time, heure dans `/M` ; ou une certification DocMDP (`SignOptions.Certify`, niveaux 1 à 3). La clé est un `crypto.Signer` (carte, HSM, service distant), en RSA, RSA-PSS ou ECDSA. Les niveaux suivants n'utilisent que des données de l'appelant : B-T avec un `Timestamper` qui rend un jeton RFC 3161, B-LT avec `AddValidationData` (certificats, CRL et réponses OCSP dans le DSS), B-LTA avec `AddDocumentTimestamp` ; le paquet n'appelle ni autorité d'horodatage ni répondeur OCSP. `VerifySignatures`, que `Check` appelle pour un PDF signé, rend SIG-01 à SIG-14 : signature lisible, `/ByteRange` qui couvre tout le fichier hors `/Contents` jusqu'à une fin de révision, condensat et valeur de signature, profil Baseline B, jetons d'horodatage, modifications après chaque signature classées par nature (fichier incorporé, XMP, champs, annotations, pages, autres objets), respect du niveau DocMDP, validité du certificat à l'heure prouvée, chaîne jusqu'aux racines fournies (`validate.Options.Trust`) et révocation d'après les CRL et OCSP fournis ou du DSS ; il décrit chaque signature : signature ou cachet, qualifié, clé dans un QSCD (QCStatements, ETSI EN 319 412-5), niveau PAdES atteint. `Embed` refuse un PDF certifié (`ErrCertified`, aucun niveau n'admet un fichier incorporé) ; après une signature d'approbation, il intègre la facture et `Check` signale qu'elle n'est pas couverte (SIG-05). `EmbedOptions.Sign` signe après l'intégration ; `zerechnung sign` signe avec une clé et une chaîne PEM, `zerechnung validate -roots` vérifie la confiance. Le paquet `pades` du serveur appelle `Sign` et `VerifySignatures`. Prouvé en CI : veraPDF accepte les factures PDF/A-3 signées en B-B, B-T, B-LTA et par une certification suivie d'une approbation ; EU DSS 6.5.1 classe les PDF signés par le paquet PAdES-BASELINE-B, -T et -LTA comme écrits (TOTAL_PASSED pour le B-LTA, qui porte ses données de révocation), sans modification indéfinie après signature, pdfsig les vérifie, et le paquet vérifie les PDF que DSS signe (RSA, RSA-PSS, ECDSA). Hors du critère : apparence visible, appel à une autorité d'horodatage ou à un répondeur OCSP, PKCS#11, liste de confiance de l'UE (les racines sont fournies par l'appelant) ; les modifications après signature sont classées par objet, sans rendu des pages ; veraPDF ne contrôle pas de PDF/A-4 signé | [#74](https://github.com/ritoon/zerechnung/issues/74), [PR #122](https://github.com/ritoon/zerechnung/pull/122) |

**R — Lecture et extraction**

| ID | État | Constat | Issue |
|---|---|---|---|
| R1 | ✅ | 104/104 PDF du corpus | |
| R2 | ✅ | `/AF`, arbre `/EmbeddedFiles` avec `/Kids`, noms hérités | |
| R3 | ✅ | XMP Factur-X, ZUGFeRD 2.0 et 1.0 ; cohérence avec BT-24 et le nom du fichier (PDF-23, PDF-24) | |
| R4 | ✅ | Jeu EN 16931 complet ; données métier EXTENDED en champs typés (parties, livraison, commandes, taux de change, frais logistiques, remises sur le prix, produits inclus) ; les 358 chemins du XSD EXTENDED sans champ (attributs de liste, contacts détaillés, conditions d'escompte…) sont conservés comme extensions, listés par `Unmodeled` et réécrits à leur place | [#5](https://github.com/ritoon/zerechnung/issues/5) (fermée) |
| R5 | ✅ | `rsm:CrossIndustryDocument` (CII de 2013) et `rsm:Invoice` de la release candidate de 2014 lus à travers une vue CII D16B construite en mémoire ; basic, comfort et extended deviennent BASIC, EN 16931 et EXTENDED ; réécrits en Factur-X, pas en ZUGFeRD 1.0. Contrôle structurel minimal (ZF1-01 à ZF1-03) et avertissement ZF1-04 : pas de règles EN 16931 sur un format qui la précède. Les 21 XML de `ZUGFeRDv1/correct` sont lus et réécrits sans perte non signalée | [#13](https://github.com/ritoon/zerechnung/issues/13) (fermée), [PR #41](https://github.com/ritoon/zerechnung/pull/41) |
| R6 | ✅ | `cii.Parse`, `ubl.Parse`, `validate.XML` | |
| R7 | ✅ | `ubl.Parse` ; les 73 factures UBL du corpus (`XML-Rechnung/UBL`) et de la suite KoSIT sont lues, réécrites et relues dans le même modèle | [#11](https://github.com/ritoon/zerechnung/issues/11) (fermée) |
| R8 | ✅ | `xrechnung.xml` en hybride, PDF non PDF/A et PDF/A-4 lus et contrôlés | [#6](https://github.com/ritoon/zerechnung/issues/6) (fermée) |

**W — Écriture**

| ID | État | Constat | Issue |
|---|---|---|---|
| W1 | ✅ | Modèle typé `invoice` | |
| W2 | ✅ | Ordre du XSD, éléments filtrés par profil, option `Strict` qui liste les données perdues ; extensions remises à leur place quand le profil les admet | |
| W3 | ✅ | `Create` ; un hôte qui ne déclare pas PDF/A-2, PDF/A-3 ou PDF/A-4 est converti en PDF/A-3 avec `Embed.ConvertPDFA`, ou refusé quand il ne peut pas l'être ; `Embed.RequirePDFA` le refuse sans conversion | [#62](https://github.com/ritoon/zerechnung/issues/62) (fermée), [PR #68](https://github.com/ritoon/zerechnung/pull/68) |
| W4 | ✅ | Nom du fichier, `ConformanceLevel` et `AFRelationship` déduits du profil ; `Embed` et `Create` refusent une `AFRelationship` que le profil ou le pays du vendeur exclut (autre chose que `Data` pour MINIMUM et BASIC WL, autre chose qu'`Alternative` pour XRECHNUNG ou un vendeur en Allemagne) | [#10](https://github.com/ritoon/zerechnung/issues/10), [PR #31](https://github.com/ritoon/zerechnung/pull/31) |
| W5 | ✅ | `Calculate` : BT-131, BT-106 à BT-115, ventilation BG-23, arrondis à deux décimales | |
| W6 | ✅ | `ubl.Marshal` : CreditNote pour un code d'avoir, ordre du schéma UBL 2.1, BT-24 conservé (EN 16931, XRechnung, Peppol, NLCIUS, EXTENDED-CTC-FR, CIUS-PT, CIUS-RO) ; option `Strict` qui liste les données que la liaison UBL ne porte pas | [#11](https://github.com/ritoon/zerechnung/issues/11) (fermée) |

**FR — Réforme française**

| ID | État | Constat | Issue |
|---|---|---|---|
| FR1 | ✅ | BR-FR-09, 10, 11, 32 | |
| FR2 | ✅ | BR-FR-08 | |
| FR3 | ✅ | BT-23 (`BusinessProcess`), pas de champ séparé | |
| FR4 | ✅ | BT-8 = 5 en CII (3 en UBL) d'après la règle G1.43 de la DGFiP, constante `invoice.TaxPointDebits` ; obligation non contrôlable, la facture ne disant pas s'il y a option (la DGFiP le note) | [#16](https://github.com/ritoon/zerechnung/issues/16) (fermée) |
| FR5 | ✅ | BT-72 et adresse de livraison BG-15 | |
| FR6 | ✅ | 59/59 règles : 170 assertions du schematron CII ; en UBL, 173 assertions du schematron UBL (identifiants scindés ou renommés, dates BR-FR-03 sur BT-134 et BT-135) | |
| FR7 | ✅ | FR-PROFILE-01 (MINIMUM, erreur), FR-PROFILE-02 (BASIC, avertissement), FR-PROFILE-03 (BASIC WL, erreur sur option `RejectBasicWL` tant qu'aucune date de fin n'est publiée) ; EXTENDED-CTC-FR contrôlé par les schematrons de la FNFE en CII et en UBL, règles métier BR-FREXT comprises | [#14](https://github.com/ritoon/zerechnung/issues/14) (fermée), [PR #116](https://github.com/ritoon/zerechnung/pull/116) |
| FR8 | ✅ | Jeu `ChorusPro` (CPRO-01 à 08) : SIRET de la structure publique en BT-46 ou BT-47 avec clé de Luhn, code service et numéro d'engagement selon le paramétrage de l'annuaire (`PublicBuyer`), longueurs et caractères admis, type 751 refusé, numéro de facture de 20 caractères au plus ; l'existence du SIRET et du code service dans l'annuaire ne se contrôle pas hors ligne | [#15](https://github.com/ritoon/zerechnung/issues/15) (fermée) |
| FR9 | ✅ | BR-FR-05, 06, 20, 31 | |
| FR10 | ✅ | BR-FR-12, 13, 21 à 26 | |
| FR11 | ✅ | BR-FR-01 à 03 | |
| FR12 | ✅ | BR-FR-15, 16, BR-FR-CO-12, 15 | |
| FR13 | ✅ | BR-FR-17, 18 | |
| FR14 | ✅ | BR-FR-CO-*, BR-FR-MV-*, BR-FR-BD-* ; en EXTENDED-CTC-FR, les cas d'usage officiels multi-vendeurs (UC10, UC11), sous-lignes (UC12) et autofacturation bidirectionnelle (UC13) passent sans erreur en CII et en UBL, avec les règles BR-FREXT de leurs sous-lignes, de leurs totaux et de leur ventilation de TVA | [PR #116](https://github.com/ritoon/zerechnung/pull/116) |
| FR15 | · | Concerne les plateformes | |

**DE — Allemagne**

| ID | État | Constat | Issue |
|---|---|---|---|
| DE1 | ✅ | BR-DE, BR-DEX, BR-TMP : 52 assertions du schematron CII, 57 du schematron UBL (dont BR-DE-1, BR-DE-23-a à 25-a, BR-DEX-10 à 14, PEPPOL-EN16931-R043) ; les factures CII et UBL de la suite KoSIT passent les règles BR-DE ; le CII est contrôlé contre le XSD D16B de KoSIT, l'UBL contre le XSD UBL 2.1 | [#18](https://github.com/ritoon/zerechnung/issues/18) (fermée) |
| DE2 | ✅ | Aligné sur ZUGFeRD 2.5.2 (= Factur-X 1.09.2) ; 2.0, 2.1 et 2.4 lus ; MINIMUM et BASIC WL signalés pour un vendeur allemand (DE-PROFILE-01) | [#4](https://github.com/ritoon/zerechnung/issues/4) (fermée) |
| DE3 | ✅ | Comparaison en CI à chaque push et pull request : KoSIT 1.6.3 (configuration XRechnung 3.0.2 du 2026-08-31) et Mustang 2.26.0 sur 282 factures du corpus et de la suite KoSIT, règles en erreur comparées facture par facture. KoSIT : mêmes erreurs sur 128/128 ; Mustang : 241/282, les 41 écarts justifiés un à un (Peppol BIS et configuration KoSIT non appliqués par Mustang, schematron XRechnung 2.4.0). Les écarts dus aux schematrons Factur-X 1.09.2 ont disparu avec la PR #51 (223/282 et 59 écarts avant). Un écart nouveau fait échouer le job | [#19](https://github.com/ritoon/zerechnung/issues/19) (fermée), [PR #44](https://github.com/ritoon/zerechnung/pull/44), [PR #51](https://github.com/ritoon/zerechnung/pull/51) |
| DE4 | ✅ | DE-LEITWEG-01 (format de la Formatspezifikation 2.0.2 : Grobadressierung de 2, 3, 5, 8, 9 ou 12 chiffres et code de Land, Feinadressierung facultative) et DE-LEITWEG-02 (clé MOD 97-10), en avertissement, sur BT-10 et sur BT-34 et BT-49 de schéma 0204, en CII et en UBL | [#17](https://github.com/ritoon/zerechnung/issues/17) (fermée), [PR #42](https://github.com/ritoon/zerechnung/pull/42) |
| DE5 | ✅ | DE-GEBA-01 (format de la spécification GEBA 1.0.1 : W-IdNr, Unterscheidungsmerkmal et sous-adresse facultatifs) et DE-GEBA-02 (clé MOD 11,10 de la W-IdNr), en avertissement, sur BT-34 et BT-49 de schéma 0246 | [#17](https://github.com/ritoon/zerechnung/issues/17) (fermée), [PR #42](https://github.com/ritoon/zerechnung/pull/42) |
| DE6 | 🟡 | Suivi | [#20](https://github.com/ritoon/zerechnung/issues/20) |

**UK — Royaume-Uni**

| ID | État | Constat | Issue |
|---|---|---|---|
| UK1 | ✅ | Règles Peppol BIS Billing 3.0 de la syntaxe de la facture : 90 assertions du schematron CII, 165 du schematron UBL vérifiées sur le document UBL (dont 76 propres à l'UBL : éléments vides, devise unique, motifs d'exonération, règles nationales GR, IS et DE), appliquées quand BT-24 est Peppol ou sur option (`validate.Peppol`), jamais par `Auto` ; les 351 tests unitaires CII et les 678 tests unitaires UBL officiels passent, et les 26 exemples officiels sont valides | [#12](https://github.com/ritoon/zerechnung/issues/12) (fermée), PRs [#33](https://github.com/ritoon/zerechnung/pull/33) et [#39](https://github.com/ritoon/zerechnung/pull/39) |
| UK2 | 🟡 | Suivi | [#20](https://github.com/ritoon/zerechnung/issues/20) |

**NL — Pays-Bas**

| ID | État | Constat | Issue |
|---|---|---|---|
| NL1 | ✅ | Jeu `Netherlands`, appliqué d'office quand BT-24 est l'identifiant NLCIUS (profil `invoice.ProfileNLCIUS`, seul ou suivi de l'extension G-rekening), sinon sur option (`validate.Netherlands`, `zerechnung validate -nl`), jamais par `Auto`. CII : les 32 assertions du motif `nlcius` de NLCIUS-CII 1.0.3.13 (10 erreurs, 22 avertissements) ; UBL : les 35 assertions de SI-UBL 2.0.3.13 (14 erreurs, 21 avertissements), dont le contrôle de version (BII2-T10-R001, SI-V20-INV-R000), vérifiées sur le document UBL. Chaque schematron est reproduit tel qu'il est écrit, ordre des règles compris : les assertions qui ne se déclenchent jamais (BR-NL-9 et BR-NL-31 en CII ; BR-NL-32-2, BR-NL-32-3 et celles au message de BR-NL-34 en UBL) ne sont pas écrites. Les règles EN 16931 que ces validateurs incluent sont celles du jeu `EN16931` | [PR #54](https://github.com/ritoon/zerechnung/pull/54) |
| NL2 | ✅ | Une facture UBL dont le `cbc:CustomizationID` déclare l'extension reçoit les 9 assertions du motif `g-account-extension` de `si-ubl-2.0-ext-gaccount.sch` 1.0.2.13, à la place du contrôle de version SI-UBL 2.0 : BR-GA-0 et son SI-V20-INV-R000, deux conditions et deux moyens de paiement (BR-GA-1, BR-GA-2), somme des montants NL-GA-03 égale à BT-115 en décimal exact (BR-GA-3), références et identifiants (BR-GA-4 à BR-GA-6), un seul moyen `GACCOUNT` (BR-GA-7) ; le motif `nlcius` s'applique comme avant. UBL-CR-411, 453 et 459, que la syntaxe CEN modifiée par la NPa retire, ne sont plus levées sur ces factures. La NPa ne publie pas d'extension pour NLCIUS-CII. `ubl.Parse` lit les données de l'extension dans le modèle (`PaymentMeans.ID`, `PaymentTerms.PaymentMeansID`, `PaymentTerms.PartialAmount`) et `ubl.Marshal` les réécrit : l'exemple officiel G-rekening repasse sans perte en `Strict` et sans constat. `cii.Marshal` retire l'extension de BT-24 et signale la perte de ses identifiants et références | [#55](https://github.com/ritoon/zerechnung/issues/55) (fermée), [PR #57](https://github.com/ritoon/zerechnung/pull/57), [PR #58](https://github.com/ritoon/zerechnung/pull/58) |
| NL3 | ✅ | Prouvé en CI à chaque push par le job de parité : les XSLT que la NPa compile de ses schematrons (NLCIUS-CII 1.0.3.13, SI-UBL 2.0.3.13, G-rekening 1.0.2.13), exécutées par Saxon-HE 12.10, sur 290 fichiers : les 107 fichiers de test de SimplerInvoicing repris par phive-rules (`FX_NL_TESTS`), les 3 factures NLCIUS du dépôt et 180 variantes, les documents des tests de mutation de `internal/rules/nl`. Les règles levées en erreur et en avertissement sont comparées fichier par fichier, EN 16931 comprise : 283 fichiers ont les mêmes règles, et les 290 les mêmes règles NLCIUS au même niveau et le même verdict. Les 7 écarts, justifiés un par un dans `known.txt`, portent sur des règles EN 16931 : UBL-SR-57, ajoutée par les artefacts CEN 1.3.17 que suit le package et absente de la version 1.3.16 des XSLT (2 fichiers), et 5 arrêts de la XSLT sur une erreur de type XPath due à un élément répété, que le package signale par une règle de syntaxe. Les 8 assertions qui ne se déclenchent jamais (ordre des règles, SI-INV-R000) sont justifiées aussi ; un nouvel écart fait échouer le job. Les tests sur les artefacts de la NPa et les fichiers de SimplerInvoicing (`FX_NL`, `FX_NL_TESTS`) tournent toujours dans la CI de base | [#56](https://github.com/ritoon/zerechnung/issues/56) (fermée), [PR #60](https://github.com/ritoon/zerechnung/pull/60) |

**IT — Italie**

| ID | État | Constat | Issue |
|---|---|---|---|
| IT1 | ✅ | Jeu `Italy`, appliqué d'office quand BT-24 est un identifiant CIUS-IT (profil `invoice.ProfileCIUSIT`, transfrontalier ou suivi de l'extension EXT-IT), sinon sur option (`validate.Italy`, `zerechnung validate -it`), jamais par `Auto`. Faute de schematron officiel, les règles sont écrites d'après le tableau de l'appendice 2, avec ses identifiants, et le texte italien prévaut quand il diffère de l'anglais (BR-IT-171, BR-IT-190, BR-IT-200). 59 des 61 règles sont vérifiées, dont 3 en avertissement parce qu'elles ne décident que du mappage par le SDI (BR-IT-DC-150, BR-IT-220, BR-IT-250) ; les règles BR-IT-DC-* ne s'appliquent qu'à un vendeur en Italie. BR-IT-DC-291 et BR-IT-DC-480 dépendent de faits absents de la facture (nature de la majoration, assujettissement au droit de timbre) et ne sont pas écrites ; BR-IT-DC-510 (split payment) est vérifiée sans exiger le libellé exact. Les règles tournent sur la vue CII d'une facture UBL, constats localisés dans l'UBL. `cii.Marshal` et `ubl.Marshal` écrivent l'identifiant domestique pour un vendeur en Italie (`Profile.URNFor`), et IT-PROFILE-01 signale un BT-24 qui ne correspond pas aux pays des parties. Chaque règle a son cas de test, joué en CII et en UBL ; aucune parité n'est mesurable, faute d'artefact exécutable officiel | [#69](https://github.com/ritoon/zerechnung/issues/69), [PR #76](https://github.com/ritoon/zerechnung/pull/76) |
| IT2 | ✅ | Format et clé de la Partita IVA (IT-PIVA-01/02) et du Codice Fiscale, omocodia comprise (IT-CF-01/02), en avertissement, partout où la facture les déclare (identifiants, enregistrement légal, préfixe `CF:`, adresse électronique, numéro de TVA `IT`) ; code IPA en schéma 0201, 6 caractères alphanumériques majuscules (BR-IT-190, BR-IT-200) ; IBAN contrôlé par sa clé (BR-IT-270) | [PR #76](https://github.com/ritoon/zerechnung/pull/76) |
| IT3 | ✅ | Jeu `Italy`, pour un vendeur en Italie : les 45 règles de l'appendice 3 (BR-IT-DE-001 à 042, 050 à 052), en erreur, écrites d'après son tableau faute de schematron. Sur une facture UBL, elles lisent les extensions `ext:UBLExtension`, reconnues par leur URI (`urn:fdc:agid.gov.it:fatturapa:` suivi de `SoggettoEmittente`, `TipoDocumento`, `TipoRitenuta`, `Art73`, `RiepilogoIVA:Arrotondamento` ou `ScontoMaggiorazione`, puis d'un indice `::n` éventuel : les règles techniques ne donnent pas ces URI, prises dans la documentation AgID), et les éléments UBL hors EN 16931 de l'appendice 4.2 : retenues (`cac:WithholdingTaxTotal`), facture principale et documents de transport, régime fiscal, établissement stable (`cac:AgentParty`) et tiers intermédiaire (`cac:ServiceProviderParty`) du vendeur, représentant fiscal, transporteur, enlèvement et expédition, conditions de livraison, escompte et pénalités, références de ligne. BR-IT-DE-052 (BT-132 sans BT-13 ni ordre en ligne) s'applique aussi au CII. Les listes de codes (TipoDocumento, TipoRitenuta, RegimeFiscale, SoggettoEmittente) sont celles du XSD FatturaPA 1.2.4. Une facture domestique de test porte les sept extensions et tous ces éléments : aucune erreur, seulement les avertissements UBL-CR attendus ; chaque règle a ses mutations (77 cas). Les règles propres à la documentation AgID (BR-IT-DE-043 à 049…) ne sont pas vérifiées, et deux incohérences de l'appendice 3 sont documentées : plusieurs remises dans une seule `ext:ExtensionContent`, que le schéma UBL 2.1 refuse (XSD-COUNT), et `NA` (règle) contre `0` (appendice 4.2) pour BR-IT-DE-040. Quand BT-24 déclare l'extension, `ubl.Parse` verse ces extensions et ces éléments dans les blocs nationaux du modèle (`invoice.Italy`, `Party.Italy`, `VATBreakdown.Italy`, `PaymentMeans.Italy`), selon l'annexe 4.2 ; une extension qui n'en a pas exactement la forme reste une extension générique. `ubl.Marshal` les écrit pour une facture domestique : la facture de test relue puis réécrite n'a que les avertissements UBL-CR, une FatturaPA convertie en UBL puis de nouveau en FatturaPA est identique à l'octet près, et trois retenues, deux remises et deux documents de transport passent les règles BR-IT-DE. Hors du critère : ce qu'EXT-IT ne porte pas (coordonnées bancaires, codes CIG et CUP au-delà de BT-17 et BT-11, heure de livraison, retenues d'une note de crédit…) reste signalé comme perdu par `Strict` | [#69](https://github.com/ritoon/zerechnung/issues/69), [PR #82](https://github.com/ritoon/zerechnung/pull/82), [PR #85](https://github.com/ritoon/zerechnung/pull/85) |
| IT4 | ✅ | Paquet `fatturapa` : `Parse`, `ParseAll` (lots de plusieurs factures) et `Marshal`, en FPA12 et FPR12, avec la lecture tolérante de `cii` et `ubl` et les pertes signalées par `Strict`. Ce que l'annexe 4 des règles techniques fait correspondre à EN 16931 va dans ses champs, le reste dans des blocs nationaux typés (`invoice.Italy`, `Party.Italy`, `Line.Italy`…), que `cii.Marshal` signale comme perdus en mode strict, et `ubl.Marshal` aussi, hors de ce que portent les extensions EXT-IT d'une facture domestique (IT3). `Marshal` déduit les valeurs FatturaPA des champs EN 16931 quand ces blocs sont vides (annexe 5) : une facture CII ou UBL s'écrit en FatturaPA. Une facture lue a le profil CIUS-IT et, convertie en CII, passe le jeu `Italy`. Les six exemples officiels, dont les conditions d'utilisation interdisent la copie dans le dépôt, sont téléchargés en CI à des SHA-256 figés : lus sans anomalie, écrits sans perte, relus à l'identique ; `zerechnung json` lit FatturaPA. `validate.XML` et `zerechnung validate` vérifient un document FatturaPA contre le schéma XSD 1.2.4, compilé en tables Go par le générateur de `internal/schema` comme les autres schémas ; le XSD, téléchargé à un SHA-256 figé, n'est pas copié dans le dépôt. Les tables couvrent ce que ce schéma ajoute : choix entre `Denominazione` et `Nome` + `Cognome`, bornes, motifs en caractères latins, valeur par défaut de `Nazione` ; le contenu de la signature `ds:Signature` n'est pas vérifié. Le XSD 1.2.3 donne les mêmes tables au régime fiscal RF21 près, qu'elles acceptent donc dès avant le 11/01/2027. xmllint (libxml2) rend les mêmes verdicts en CI sur les documents de test, 24 mutations et les six exemples officiels ; l'un d'eux, FPR02, est invalide (`ContattiTrasmittente` mal placé). Les documents écrits par `Marshal` sont valides. Hors du critère : les contrôles du SDI sur le contenu relèvent d'IT6, la signature d'IT5 | [#69](https://github.com/ritoon/zerechnung/issues/69), [PR #78](https://github.com/ritoon/zerechnung/pull/78), [PR #79](https://github.com/ritoon/zerechnung/pull/79) |
| IT5 | ✅ | Paquet `fatturapa`, en pur Go et sans dépendance : `SignCAdES` écrit un CMS SignedData attaché en DER (`.xml.p7m`), `SignXAdES` une signature XAdES enveloppée, dernier enfant de `FatturaElettronica` ; les deux en Baseline B, avec l'heure de signature, qui porte le *riferimento temporale*, et la référence signée au certificat (signing-certificate-v2, `xades:SigningCertificateV2`). La clé est un `crypto.Signer` : elle peut rester dans une carte, un HSM ou un service de signature distante. RSA PKCS#1 v1.5, RSA-PSS ou ECDSA, avec SHA-256 ; `FileName` et `CheckFileName` appliquent le nommage du §2.2. `Unwrap` ouvre un fichier signé (DER, BER, base64, PEM, enveloppes CAdES imbriquées, XAdES) et ne rend le document qu'après vérification de chaque signature ; `zerechnung json` lit les `.xml.p7m`. `VerifySignature` applique les contrôles du §5.1.1 et rend leurs codes : 00001 (nom du fichier, et extension qui ne correspond pas au format), 00100 (certificat expiré), 00101 (révoqué ou suspendu, d'après les CRL et réponses OCSP fournies), 00102 (signature non valide), 00103 (pas de *riferimento temporale*), 00104 (AC hors des racines de confiance fournies), 00105 (*riferimento temporale* postérieur à la réception) et 00107 (certificat non valide) ; ses règles IT-SIG-01 à IT-SIG-07 signalent un fichier non signé (erreur en FPA12), un certificat non qualifié ou de cachet d'après ses QCStatements (ETSI EN 319 412-5), une confiance ou une révocation non vérifiées, une signature hors Baseline B et un document signé qui n'est pas une FatturaPA. La vérification XML refuse les attaques par enveloppement (une seule signature, enfant de la racine, dont la référence `URI=""` couvre tout le document hors signature), une balise qui répète un attribut ou une déclaration d'espace de noms, SHA-1, et ce qu'aucun outil n'écrit, pour qu'un petit fichier ne puisse pas occuper le vérificateur : plus de 8 références, 16 signataires CMS ou 64 certificats. Une CRL delta, partitionnée ou émise après l'expiration du certificat, et une réponse OCSP produite après cette expiration, ne valent pas preuve de non-révocation. Prouvé en CI à chaque push par le job d'interopérabilité, sur une PKI de test générée à l'exécution : OpenSSL 3.5 (`cms -verify -cades`), xmlsec1 1.3 et EU DSS 6.5.1 vérifient les fichiers signés par le paquet en RSA, RSA-PSS et ECDSA (DSS les classe CAdES-BASELINE-B et XAdES-BASELINE-B, blocs FC, ISC, VCI, CV et SAV de l'ETSI EN 319 102-1 à PASSED), et le paquet vérifie les 13 fichiers qu'ils signent (CMS avec et sans attributs CAdES, en BER ou en PEM, RSA-PSS à sel maximal, C14N exclusive et 1.1, transformations XPath et XPath Filter 2.0). Hors du critère : Baseline B seulement, sans horodatage ; `VerifySignature` ne télécharge rien (racines, CRL et réponses OCSP sont fournies par l'appelant, la liste des AC admises par le SDI n'est pas embarquée) | [#72](https://github.com/ritoon/zerechnung/issues/72), [PR #83](https://github.com/ritoon/zerechnung/pull/83) |
| IT6 | ✅ | `validate.XML` et `zerechnung validate` appliquent à un document FatturaPA, quel que soit le jeu de règles, les 40 contrôles de l'annexe 1 des spécifications techniques qui ne demandent aucune donnée du SDI, sous leurs codes et la source `SDI` ; le catalogue du jeu `Italy` les liste. Identifiants (00300 à 00306) : format et caractère de contrôle de la Partita IVA et du Codice Fiscale, sans consulter l'Anagrafe tributaria, ce qui attrape un code que le SDI ne trouverait pas. Transmission : `CodiceDestinatario` selon le format et réservé `XXXXXXX` aux acheteurs étrangers, `FormatoTrasmissione` et attribut `versione`, PEC du SDI (00313, 00330, 00427, 00428). Taux et natures, des lignes, de la caisse et des récapitulatifs, avec l'exception TD16 et le refus des natures génériques N2, N3 et N6 (00400, 00401, 00413, 00414, 00424, 00429, 00430, 00445). Montants : total de ligne à un cent près, remises et majorations enchaînées (00423), impôt de chaque récapitulatif (00421), base imposable par taux à un euro près, lignes, caisse et arrondis compris (00422), taux et natures sans récapitulatif (00443, qui porte aussi 00419, et 00444). Document et lot : date postérieure à la réception (00403, `Options.ReceivedAt`, comparée en heure italienne), numéro sans chiffre (00425) ou répété dans un lot hors avoir (00409, à la date près avec `Art73`), retenue (00411, 00415), facture liée postérieure (00418), remises sans pourcentage ni montant (00437, 00438), scission des paiements et autoliquidation (00420). Parties selon le type de document (00417, 00471 à 00476). `VerifySignature` signale un fichier de plus de 5 Mio (00003). Chaque code a ses cas de mutation sur les factures de test (72 cas, chaque code déclenché), et les quelque 400 factures valides du corpus converties en FatturaPA ne gardent que des constats dus à leurs sources (prix fois quantité différent du montant de ligne, taux sans sous-total, vendeur égal à l'acheteur). Les exemples officiels échouent à 00300, 00301 et 00306 (identifiants factices 01234567890), FPR02 et FPR03 aussi à 00422 (base de 27,00 pour 25,00 de lignes). `fatturapa.Marshal` n'écrit plus le prix brut et sa remise quand ils ne donnent pas le prix net unitaire. Hors du critère, faute des données du SDI : doublons de fichier et de facture (00002, 00404), codes destinataires (00311, 00312), cohérence avec l'Anagrafe et groupes TVA (00320 à 00327), déclaration d'intention (00477) | [#69](https://github.com/ritoon/zerechnung/issues/69), [PR #86](https://github.com/ritoon/zerechnung/pull/86) |

**ES — Espagne**

| ID | État | Constat | Issue |
|---|---|---|---|
| ES1 | ✅ | Paquet `facturae` : `Parse`, `ParseAll` (lots de plusieurs factures), `ParseTree` et `Marshal`, avec la lecture tolérante de `cii`, `ubl` et `fatturapa` (préfixe quelconque, éléments inconnus gardés en extensions, valeurs illisibles signalées) ; la signature XAdES est ignorée. Les trois versions sont lues, reconnues par l'espace de noms de la racine, et `Marshal` écrit en 3.2.2, dans l'ordre du schéma. `validate.XML` et `zerechnung validate` vérifient un document contre le XSD de sa version, compilé en tables Go par le générateur de `internal/schema` (XSD téléchargés à des SHA-256 figés, `FX_FACTURAE_XSD`), et la lisibilité de ses valeurs (FE-01) ; l'avertissement FE-02 rappelle que les règles EN 16931 ne s'appliquent qu'après conversion. Le contenu de `ds:Signature` et des `Extensions` n'est pas vérifié. Les documents écrits par `Marshal` sont valides, et `zerechnung json` lit Facturae. Aucun exemple officiel 3.2.x n'est publié : les tests utilisent deux factures écrites à la main (B2G vers FACe, professionnel avec retenue IRPF), lues sans anomalie, écrites à l'identique et relues dans les trois versions. Hors du critère : XAdES, EDIFACT, transmission (FACe, plateformes privées, solution publique), états des factures, VERI*FACTU | [#70](https://github.com/ritoon/zerechnung/issues/70), [PR #84](https://github.com/ritoon/zerechnung/pull/84) |
| ES2 | ✅ | Correspondance décrite dans la documentation du paquet (section *Mapping*), faute de correspondance officielle : BT-1 est la série suivie du numéro, une rectificative (OR) se lit en 384, une autofacture (AF) en 389, une rectificative autofacturée en 471, et un avoir s'écrit en rectificative aux montants négatifs, avec un bloc `Corrective` déduit (motif 16, méthode 01 ou 02, période). Le reste va dans des blocs nationaux typés (`invoice.Spain`, `Party.Spain`, `Line.Spain`, `VATBreakdown.Spain`, `PaymentMeans.Spain`, `AdditionalDocument.Spain`) : retenues IRPF, recargo de equivalencia, centres administratifs DIR3, registre du commerce, acomptes, totaux exécutables. `Marshal` déduit les valeurs Facturae des champs EN 16931 quand ces blocs sont vides : une facture CII ou UBL s'écrit en Facturae, et une facture Facturae en CII ou en UBL. `Strict` signale les termes perdus, et `cii.Marshal`, `ubl.Marshal` et `fatturapa.Marshal` signalent les données espagnoles comme pertes `EXT` | [PR #84](https://github.com/ritoon/zerechnung/pull/84) |
| ES3 | 🟡 | L'identifiant BT-24 de la solution publique est reconnu comme édition 2026 et donne `EN16931-EDITION-01`, comme tout identifiant EN 16931:2026 ; BT-23 peut être écrit. `ubl.Marshal` n'écrit pas encore l'UBL de l'annexe I : il écrit UBL 2.1 et `urn:cen.eu:en16931:2017`, un `CreditNote` pour un avoir, le NIF (BT-32) avec `TaxScheme/ID` `FC` au lieu de `LOC`, et aucun élément espagnol (copie fidèle BT-ES-1, tiers émetteur BG-ES-1, retenues BT-ES-17, clé de régime BG-32, rectification et QR BT-ES-25 à 29), alors que les blocs `invoice.Spain` portent déjà la plupart de ces données. La liste des écarts est dans la [PR #84](https://github.com/ritoon/zerechnung/pull/84). L'annexe I suit EN 16931:2026, dont les artefacts de validation ne sont pas publiés (X19) | [#20](https://github.com/ritoon/zerechnung/issues/20) |
| ES4 | 🟡 | Suivi, sans jeu `Spain` : les règles de l'AEAT (annexe I : BR-ES-1 à 31, BR-ES-CO-1 à 24, compatibilités des clés de régime, règles par catégorie de TVA ; annexe II : paiement, rejet, encaissement, impayé) sont un brouillon v0.1 du 19/11/2026, sans codes d'erreur ni schematron, écrit pour UBL 2.5 sur EN 16931:2026. Les documents de l'AEAT excluent le contrôle du NIF, renvoyé à des règles non publiées, et aucun texte n'impose de règles à Facturae, CII ou EDIFACT entre plateformes privées | [#20](https://github.com/ritoon/zerechnung/issues/20) |
| ES5 | ✅ | Paquet `facturae`, en pur Go : `Sign` écrit une signature XAdES-EPES enveloppée, dernier enfant de `fe:Facturae`, au format de base de la politique v3.1 : heure de signature, certificat signataire (`xades:SigningCertificate`, empreinte SHA-256 et `IssuerSerial`), politique (identifiant et empreinte SHA-1), rôle du signataire (`emisor` par défaut, ou d'après `InvoiceIssuerType`), `DataObjectFormat` et `ds:KeyInfo` signé ; RSA PKCS#1 v1.5, RSA-PSS ou ECDSA avec SHA-256, C14N 1.0. La clé est un `crypto.Signer`. `ReadSignature` contrôle l'intégrité et décrit la signature ; `VerifySignature` la contrôle selon la politique et vérifie le certificat à la réception sous 15 règles (ES-SIG-01 à ES-SIG-15) : signature absente ou invalide, politique, heure, rôle et cohérence avec `InvoiceIssuerType`, `ds:KeyInfo` non signé, validité, chaîne, révocation et qualification du certificat, cachet. La lecture admet XAdES 1.3.2 et 1.2.2 et les propriétés EN 319 132-1 ; SHA-1 est refusé hors des empreintes de la politique et du certificat. Le jeu `validate.FACe` (CLI `-face`, serveur `rules=face`) exige la signature et la vérifie contre `validate.Options.Trust` (CLI `-roots`) ; le serveur signe et vérifie sur `/sign` et `/verify`. Le job d'interopérabilité fait vérifier par xmlsec1 et EU DSS 6.5.1 les fichiers signés par le paquet (DSS les classe XAdES-BASELINE-B sous la politique de Facturae, rôle `emisor`, `ds:KeyInfo` signé), et le paquet vérifie les 6 fichiers qu'ils signent. Reste hors périmètre : le format XAdES-X-L de la politique (horodatage, références et valeurs de validation), la liste de confiance espagnole et @firma | [#121](https://github.com/ritoon/zerechnung/issues/121) (fermée), [PR #123](https://github.com/ritoon/zerechnung/pull/123) |

**PT — Portugal**

| ID | État | Constat | Issue |
|---|---|---|---|
| PT1 | ✅ | Jeu `Portugal`, appliqué d'office quand BT-24 est l'identifiant CIUS-PT (profil `invoice.ProfileCIUSPT`, reconnu par `ProfileFromURN` et `ParseProfile`, écrit par `ubl.Marshal`), sinon sur option (`validate.Portugal`, `zerechnung validate -pt`), jamais par `Auto`. Le schematron CIUS-PT 2.1.1 de l'eSPap (1 155 assertions, 1 154 identifiants) est reproduit dans `rules_gen.go`, généré depuis l'archive officielle par `go generate`, et évalué par un interpréteur en Go pur du sous-ensemble de XPath 2.0 qu'il emploie, avec la sémantique de Saxon : valeurs non typées comparées en chaînes ou en nombres selon l'autre opérande, arithmétique décimale exacte, expressions régulières XPath, erreur dans un test tenue pour une assertion échouée, erreur dans le contexte d'une règle pour un élément qui ne correspond pas (XSLT 3.0). Les 355 règles propres à la CIUS-PT (65 BR-CIUS-PT, 290 DT-CIUS-PT, toutes en erreur) vont dans le jeu `Portugal`, source `CIUS-PT`, avec leurs identifiants, niveaux et messages. Les 799 règles UBL et EN 16931 du schematron, dans leurs versions CIUS-PT (tolérance de ±1,00 sur les totaux, codes portugais), remplacent dans le jeu `EN16931` celles des artefacts CEN, dont les listes de codes refusent le type `FT` ou la catégorie `RED`. Une facture CII qui déclare la CIUS-PT reçoit PT-SYNTAX-01 : la CIUS-PT n'a pas de syntaxe CII. Les 15 exemples officiels n'ont aucune erreur | [#71](https://github.com/ritoon/zerechnung/issues/71) (fermée), [PR #104](https://github.com/ritoon/zerechnung/pull/104) |
| PT2 | ✅ | PT-NIF-01 (`PT` suivi de neuf chiffres) et PT-NIF-02 (clé modulo 11), en avertissement, sur les identifiants de TVA portugais du vendeur, de l'acheteur et du représentant fiscal (BT-31, BT-48, BT-63) ; les identifiants étrangers ne sont pas contrôlés. Avertissement et non erreur : la CIUS-PT exige le code pays mais ne contrôle pas le NIF, et les exemples de l'eSPap portent eux-mêmes des NIF dont la clé est fausse (PT-NIF-02 sur l'acheteur et le représentant fiscal) | [#71](https://github.com/ritoon/zerechnung/issues/71) (fermée), [PR #104](https://github.com/ritoon/zerechnung/pull/104) |
| PT3 | ✅ | La CIUS-PT n'impose dans le XML ni l'ATCUD, ni le hash, ni le numéro de certificat du logiciel : elle les admet dans des notes structurées (`#NUMBER@ATCERTIFIEDPROGRAM#…#`, `#HASHCODE@ATCERTIFIEDPROGRAM#…#`), dont le format est contrôlé par les règles DT-CIUS-PT-020_6 à 020_8 du schematron. L'ATCUD et le QR code imprimés, la certification du logiciel et la communication à l'AT (e-fatura, SAF-T (PT)) sont hors périmètre | [#71](https://github.com/ritoon/zerechnung/issues/71) (fermée), [PR #104](https://github.com/ritoon/zerechnung/pull/104) |
| PT4 | ✅ | Le job de parité ([PR #107](https://github.com/ritoon/zerechnung/pull/107)) compile le schematron de l'eSPap avec SchXslt 1.10.1 et l'exécute avec Saxon-HE 12.10 sur 5 783 fichiers : mêmes règles, au même niveau et sur le même élément, sur les 15 exemples officiels (aucune règle levée), les 3 factures de test du dépôt et 5 462 des 5 765 variantes ; les 303 autres sont des arrêts de Saxon sur une erreur de type XPath dans un test (171 `FORG0001`, valeur qui ne se convertit pas en nombre, et 132 `XPTY0004`, élément répété, sur 31 assertions), que le package lève chaque fois. Aucun écart, et tout écart fait échouer le job. 1 077 variantes, avec les règles que Saxon lève pour elles, sont des cas de test (`cases_gen_test.go`) joués à chaque push : 1 105 des 1 154 identifiants sont couverts, les 49 autres sont listés avec leur raison (deux modifications nécessaires, élément absent des factures de test). Les tests sur les exemples et sur le schematron (`FX_PT`, `FX_PT_SCH`) tournent dans la CI des artefacts officiels | [#71](https://github.com/ritoon/zerechnung/issues/71) (fermée), [PR #104](https://github.com/ritoon/zerechnung/pull/104), [PR #107](https://github.com/ritoon/zerechnung/pull/107) |
| PT5 | ✅ | `TestSignVerify` (paquet `pades` du serveur) signe en PAdES un PDF écrit par `Create` et converti en PDF/A-3B (`Embed.ConvertPDFA`), avec quatre algorithmes (RSA PKCS#1 v1.5, RSA-PSS SHA-384, ECDSA P-256, ECDSA P-384 SHA-512) : la signature s'ajoute par mise à jour incrémentale, se vérifie, et `Check` ne relève aucune nouvelle erreur PDF/A. Documenté dans les limites du README. La signature est désormais dans le paquet `zerechnung` (`Sign`, critère P12, [PR #122](https://github.com/ritoon/zerechnung/pull/122)), que le paquet du serveur appelle. Hors du critère : ZeRechnung ne produit pas la signature qualifiée elle-même, qui demande un certificat qualifié et un dispositif qualifié de création de signature | [#71](https://github.com/ritoon/zerechnung/issues/71) (fermée), [PR #104](https://github.com/ritoon/zerechnung/pull/104) |

**RO — Roumanie**

| ID | État | Constat | Issue |
|---|---|---|---|
| RO1 | ✅ | Jeu `Romania` (paquet `internal/rules/ro`, source `CIUS-RO`), appliqué d'office quand BT-24 est un identifiant CIUS-RO (profil `invoice.ProfileCIUSRO`, reconnu par `ProfileFromURN` et `ParseProfile`, écrit par `ubl.Marshal` et `cii.Marshal`), sinon sur option (`validate.Romania`, `zerechnung validate -ro`, serveur `rules=ro`), jamais par `Auto`. Le motif ROmodel du schematron 1.0.9 de l'ANAF est reproduit dans `rules_gen.go`, généré depuis l'archive par `go generate`, et évalué par l'interpréteur XPath 2.0 du CIUS-PT, devenu le paquet partagé `internal/schematron`, qui suit Saxon sur deux points de plus (valeur non typée comparée à un booléen, `and` et `or` qui ne lèvent l'erreur d'un opérande que si l'autre ne décide pas). Ses 121 règles, toutes en erreur, gardent les identifiants (attribut `id`), niveaux et messages du schematron : BR-RO-001 à BR-RO-212, BR-RO-DT001 à DT006 (dates), BR-RO-Lnnn (longueurs), BR-RO-Annn (répétitions), BR-DEC-RO-* (décimales). BR-27, que le motif reprend, reste au jeu `EN16931`. Les 42 codes ISO 3166-2:RO et les secteurs de Bucarest sont dans `internal/codes`. Les anomalies du schematron sont reproduites comme l'ANAF les applique : identifiant écrit dans le message parfois différent de l'attribut `id` (le package rapporte l'attribut, comme le rapport SVRL), 7 assertions qui ne peuvent pas échouer (listées dans `testdata/rule-coverage.txt`), règles au contexte `/ubl:CreditNote` (représentant fiscal, adresse de livraison, remises et charges du document) sans effet sur une note de crédit. Une facture écrite par `ubl.Marshal` ou `cii.Marshal` satisfait la CIUS-RO (`Example_ciusRO`). Les 13 exemples UBL de l'ANAF déclarent la CIUS-RO 1.0.0 et lèvent BR-RO-001, certains aussi BR-RO-030, 110, 111 ou 170, comme le schematron. Hors du critère : transmission à l'ANAF (SPV), signature du ministère, conversion en PDF, RO e-Transport, SAF-T (D406) | [#101](https://github.com/ritoon/zerechnung/issues/101) (fermée), [PR #153](https://github.com/ritoon/zerechnung/pull/153) |
| RO2 | ✅ | Transposition en CII propre au package (`internal/rules/ro/cii.go`), faute de schematron CII officiel : les mêmes règles, sous les mêmes identifiants, sur les éléments CII des mêmes termes métier. Testée par environ 130 cas écrits à la main et sur les 10 exemples CII de l'ANAF (`TestCIUSROExamples`), qui lèvent BR-RO-001 et BR-RO-030, certains aussi BR-RO-120 ou BR-RO-211. Aucune exécution de référence ne permet d'en mesurer la parité | [#101](https://github.com/ritoon/zerechnung/issues/101) (fermée), [PR #153](https://github.com/ritoon/zerechnung/pull/153) |
| RO3 | ✅ | RO-CIF-01 (2 à 10 chiffres) et RO-CIF-02 (clé de contrôle, pondérations 753217532), en avertissement, sur les identifiants de TVA roumains (préfixe `RO`) du vendeur, de l'acheteur et du représentant fiscal (BT-31, BT-48, BT-63) et sur l'identifiant d'enregistrement fiscal d'un vendeur établi en Roumanie (BT-32) ; les identifiants étrangers ne sont pas contrôlés. Avertissement et non erreur : la CIUS-RO exige un identifiant du vendeur (BR-RO-065) sans en contrôler la clé | [#101](https://github.com/ritoon/zerechnung/issues/101) (fermée), [PR #153](https://github.com/ritoon/zerechnung/pull/153) |
| RO4 | ✅ | Le job de parité compile la phase `romodel_phase` du schematron 1.0.9 avec SchXslt 1.10.1 et l'exécute avec Saxon-HE 12.10 sur 2 907 fichiers UBL : les 13 exemples de l'ANAF, les 2 factures UBL du dépôt et leurs 2 892 variantes. Mêmes règles BR-RO et BR-DEC-RO, au même niveau et sur le même élément, sur les 2 718 fichiers que Saxon mène à terme ; les 189 autres sont des arrêts de Saxon : 168 `XPTY0004` (élément répété) dans le test de 87 règles roumaines, que le package tient pour échouées et lève chaque fois, et 21 `FORG0001` dans le test de BR-27, hors comparaison. 114 cas générés (`cases_gen_test.go`) figent ce résultat dans `go test`, sans Java : 114 des 121 règles, les 7 autres ne pouvant pas échouer. La transposition CII n'a pas de référence (RO2) | [#101](https://github.com/ritoon/zerechnung/issues/101) (fermée), [PR #153](https://github.com/ritoon/zerechnung/pull/153) |

**SK — Slovaquie**

| ID | État | Constat | Issue |
|---|---|---|---|
| SK1 | ✅ | Le jeu `Peppol` UBL ([PR #39](https://github.com/ritoon/zerechnung/pull/39)) s'applique d'office à la facture eFaktúra, que son BT-24 fait reconnaître comme `invoice.ProfilePeppol`, y compris PEPPOL-EN16931-P0112 pour le type 384 entre deux parties slovaques ; `ubl.Marshal` l'écrit. | |
| SK2 | 🟡 | En revue dans la [PR #155](https://github.com/ritoon/zerechnung/pull/155). Jeu `Slovakia` (paquet `internal/rules/sk`, source `SK`), ajouté par `Auto` quand le vendeur est établi en Slovaquie (BT-40 = SK), sinon sur option (`validate.Slovakia`, `zerechnung validate -sk`, serveur `rules=sk`) : SK-01 à SK-03 (adresses), SK-04 et SK-05 (adresse électronique 0245 d'une partie slovaque), SK-07 et SK-08 (IČ DPH du vendeur avec une catégorie de payeur de TVA S, Z, AE, K, G, L ou M, de l'acheteur avec AE), SK-10 et SK-11 (IČO d'une société, reconnue à la forme juridique de sa raison sociale : s.r.o., a.s., j.s.a., k.s., v.o.s., družstvo), SK-13 (BT-33 d'une société), SK-14 (BT-7 ou BT-8 quand BT-72 diffère de BT-2), SK-15 (BT-25 d'une facture 384). Une exigence conditionnelle est une erreur quand la facture en montre la condition, un avertissement sinon (vendeur en catégorie E, acheteur hors AE, partie sans forme de société). Testé en UBL et en CII, une facture par contrôle. | [#102](https://github.com/ritoon/zerechnung/issues/102) |
| SK3 | 🟡 | En revue dans la [PR #155](https://github.com/ritoon/zerechnung/pull/155). SK-06 (DIČ de 10 chiffres, sur tout identifiant de schéma 0245 du vendeur ou de l'acheteur : BT-29, BT-30, BT-34, BT-46, BT-47, BT-49), SK-09 (IČ DPH commençant par SK : SK suivi de 10 chiffres), SK-12 (IČO sans schéma d'une partie slovaque : 8 chiffres). Aucune source officielle ne publie de clé de contrôle, et l'IČO slovaque n'a pas de code ISO 6523 (0154 et 0158 sont l'IČO tchèque). | [#102](https://github.com/ritoon/zerechnung/issues/102) |
| SK4 | · | Décidé dans la [PR #155](https://github.com/ritoon/zerechnung/pull/155) : le TDD SK est produit et envoyé par les points d'accès ; ZeRechnung ne l'écrit ni ne le valide. | |
| SK5 | ❌ | `invoice.DetectProfile` ne reconnaît pas Peppol Self-Billing 3.0 : le jeu `Peppol` ne s'applique pas à une autofacture ; le jeu `Slovakia` s'y applique par `Auto` ou sur option. | [#156](https://github.com/ritoon/zerechnung/issues/156) |

**N — Non fonctionnel**

| ID | État | Constat | Issue |
|---|---|---|---|
| N1 | ✅ | Bibliothèque standard uniquement | |
| N2 | ✅ | MIT ; artefacts officiels non embarqués, provenance et licences dans le README | |
| N3 | ✅ | Corpus officiel (CII et UBL), suite KoSIT et configuration du validateur, exemples France_RFE, tests unitaires Peppol CII et UBL, XSD Factur-X et UBL : récupérés en CI à des versions figées (commit ou SHA-256), `go test ./...` avec les 12 variables `FX_*`, échec si un test est ignoré ; les tests NLCIUS sur les artefacts de la NPa et les fichiers de SimplerInvoicing (`FX_NL`, `FX_NL_TESTS`), récupérés en quelques secondes, tournent aussi dans la CI de base ([PR #54](https://github.com/ritoon/zerechnung/pull/54)). Les 26 cas négatifs officiels (`ZUGFeRDv2/fail`, `not_validating`) lèvent les erreurs des références (`TestOfficialNegativeCases`) | [#19](https://github.com/ritoon/zerechnung/issues/19) (fermée), [PR #44](https://github.com/ritoon/zerechnung/pull/44) |
| N4 | 🟡 | Catalogues EN 16931 du CII et de l'UBL, listes de codes, assertions de listes de codes des schematrons Factur-X 1.09.2 et tables de schéma (XSD Factur-X 1.09.2, XSD UBL 2.1) générés ; schematron CIUS-PT reproduit par `go generate` ([PR #104](https://github.com/ritoon/zerechnung/pull/104)), comme celui de la CIUS-RO ([PR #153](https://github.com/ritoon/zerechnung/pull/153)) ; règles FR, DE, Peppol, NL, IT et autres règles Factur-X à la main | [#20](https://github.com/ritoon/zerechnung/issues/20) |
| N5 | ✅ | Voir [[Benchmarks]] | |
| N6 | ✅ | Règles réécrites en Go, catalogue CEN et listes de codes Factur-X générés, alignement vérifié par les tests. Exception depuis la [PR #104](https://github.com/ritoon/zerechnung/pull/104) : le schematron CIUS-PT est reproduit tel quel et évalué par un interpréteur XPath 2.0 en Go pur, sans dépendance ni CGO, plutôt que réécrit règle par règle ; le schematron de la CIUS-RO l'est de même, par le même interpréteur ([PR #153](https://github.com/ritoon/zerechnung/pull/153)) | |

## 5. Matrice : qui couvre quoi

Légende : ✅ complet · 🟡 partiel · ❌ absent · `·` hors périmètre de la librairie · `?` non évalué. Les abréviations des colonnes renvoient au [tableau des librairies](#librairies-évaluées-en-détail) ; la colonne **ZeRechnung** est ce projet, noté sur les 102 critères à la [section 4](#4-zerechnung-face-à-la-grille). Les critères ajoutés en dernier (X18, X19, P11, P12, R8, W4 à W6, FR9 à FR15, DE4 à DE6, UK2, NL1 à NL3, IT1 à IT6, ES1 à ES5, PT1 à PT5, RO1 à RO4, SK1 à SK5) ne sont pas notés librairie par librairie ; la ligne FR6 donne le décompte des règles BR-FR, qui les recouvre en grande partie. Dans les quatre premiers tableaux, les colonnes sont classées par score décroissant, de gauche à droite : ✅ vaut +2, 🟡 +1, ❌ −1, `?` et `·` 0 ; pour FR6, 59 règles valent ✅, de 1 à 58 🟡 et 0 ❌. À score égal, la librairie qui a le plus de ✅ passe devant, puis celle qui a le moins de ❌.

### Données XML

| | ZeRechnung | litho | pdf0 | papierl. | speedata | DCNWS | kanjo | angelo | gobl.de | taha | andee | fX | dotwave |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| X1 CII D22B/D16B | ✅ | 🟡 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | ✅ | ✅ | ✅ |
| X2 MINIMUM | ✅ | ✅ | ✅ | ❌ | ✅ | 🟡 | 🟡 | ✅ | ? | 🟡 | ❌ | ❌ | ❌ |
| X3 BASIC WL | ✅ | ✅ | ✅ | ❌ | ✅ | 🟡 | 🟡 | ✅ | ? | 🟡 | ❌ | ❌ | ❌ |
| X4 BASIC | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | 🟡 | ✅ | 🟡 | 🟡 | ❌ | ❌ | ❌ |
| X5 EN 16931 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 |
| X6 EXTENDED | ✅ 1.09.2 | ✅ | ✅ | ✅ | 🟡 | 🟡 | 🟡 | ✅ | 🟡 | 🟡 | ❌ | 🟡 | ❌ |
| X7 EXTENDED-CTC-FR | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| X8 XRECHNUNG | ✅ | ✅ | 🟡 | ✅ | 🟡 | 🟡 | 🟡 | ? | 🟡 | ? | ✅ | ❌ | 🟡 |
| X9 BT-24 et détection | 🟡 | 🟡 | ✅ | 🟡 | ✅ | 🟡 | 🟡 | ✅ | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 |
| X10 XSD par profil | ✅ 1.09.2, D16B, UBL 2.1 | ✅ | ❌ | ✅ | ❌ | 🟡 | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| X11 Règles EN 16931 | ✅ CII et UBL, schematrons Factur-X 1.09.2 | ✅ officiel | ✅ | ✅ officiel | 🟡 182/200 | ✅ CEN | 🟡 | 🟡 | 🟡 28 | 🟡 60 | 🟡 ~254 | 🟡 | ❌ |
| X12 Restrictions par profil | ✅ | ✅ | ✅ | ✅ | 🟡 | ❌ | ❌ | ? | ? | ❌ | ❌ | ? | ❌ |
| X13 Listes de codes | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | 🟡 | ? | ? | 🟡 | ✅ | 🟡 | 🟡 |
| X14 Arithmétique | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 float64 | ✅ | 🟡 | ✅ | 🟡 | 🟡 | 🟡 float64 | ✅ |
| X15 Types de document | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ? | ? | 🟡 | ✅ | 🟡 | 🟡 |
| X16 UBL 2.1 | ✅ | ❌ | ? | 🟡 | ✅ | ✅ | ✅ | ? | ✅ | 🟡 | ✅ | ❌ | 🟡 |
| X17 Pièces jointes BG-24 | ✅ | 🟡 | ? | ? | ✅ | 🟡 | ✅ | ? | ✅ | ✅ | ✅ | ❌ | ❌ |
| **Score** | **33** | **25** | **23** | **21** | **21** | **19** | **17** | **14** | **13** | **12** | **10** | **2** | **1** |

gopdfattach et pdfcpu traitent le XML comme un fichier opaque : critères X hors périmètre.

### Conteneur PDF

| | ZeRechnung | litho | pdf0 | DCNWS | andee | angelo | dotwave | gopdfatt. | kanjo | fX | taha | pdfcpu | speedata |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 Injection dans un PDF existant | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ PDF neuf | ❌ PDF neuf | 🟡 bas niveau | ❌ |
| P2 Nom du fichier | ✅ | ✅ | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | ? | ? | 🟡 | ❌ |
| P3 AFRelationship et `/AF` | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 `/AF` remplacé | 🟡 `/AF` écrasé | ✅ | ✅ | ✅ | ✅ | 🟡 | ❌ |
| P4 FileSpec | ✅ | 🟡 | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 CheckSum faux | ✅ | 🟡 | ✅ | 🟡 | ❌ |
| P5 XMP `fx:` | ✅ | ✅ | ✅ | ✅ | 🟡 | ✅ | 🟡 | ✅ | ❌ | 🟡 | ✅ | 🟡 manuel | ❌ |
| P6 `pdfaid` | ✅ | ✅ | ✅ | ✅ | 🟡 | ✅ | ✅ | 🟡 | ❌ | ✅ | ✅ | ❌ | ❌ |
| P7 Autres prérequis PDF/A-3 | ✅ | ✅ | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | ❌ | ❌ | 🟡 | ❌ | ❌ | ❌ |
| P8 Conversion ou rejet | ✅ conversion partielle, rejet du reste | ✅ | 🟡 | 🟡 | 🟡 | ? | ❌ | ❌ | ? | ? | ❌ | ❌ | ❌ |
| P9 Validation PDF/A | ✅ PDF/A-2 et PDF/A-3 (B), sans rendu | ✅ | ✅ | 🟡 | ❌ | ? | ❌ | ❌ | 🟡 veraPDF externe | ? | ❌ | ❌ | ❌ |
| P10 Mise à jour incrémentale | ✅ | ✅ | ✅ | ❌ réécrit, écrase `/Names` | 🟡 perd les flux d'objets | ❌ | 🟡 | 🟡 | 🟡 perd les flux d'objets | · | · | 🟡 | ❌ |
| **Score** | **20** | **19** | **17** | **13** | **11** | **10** | **9** | **7** | **6** | **6** | **4** | **2** | **−10** |

gobl.de (pas de PDF) et papierleicht (validateur) sont hors périmètre pour P1 à P8. papierleicht ne valide pas le PDF/A (P9 ❌).

### Lecture et écriture

| | ZeRechnung | DCNWS | kanjo | andee | speedata | dotwave | angelo | fX | gobl.de | pdf0 | taha | litho | papierl. | gopdfatt. | pdfcpu |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| R1 Extraction | ✅ | ✅ | ✅ | ✅ | 🟡 via pdfdisassembler | ✅ | ✅ | ✅ | · | ✅ | 🟡 regex | ✅ | ✅ | 🟡 | ✅ |
| R2 `/AF` et arbre | ✅ | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | · | ✅ | ❌ | ✅ | ✅ | 🟡 | 🟡 |
| R3 XMP et cohérence | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ? | ? | · | ✅ | ❌ | ✅ | ❌ | 🟡 | ❌ |
| R4 Modèle typé | ✅ EN 16931 et EXTENDED | ✅ ~150 BT | ✅ | ✅ | ✅ ~150 BT | 🟡 ~45 BT | ? | 🟡 | 🟡 GOBL | ❌ | ✅ 168 BT | ❌ | ❌ | · | · |
| R5 ZUGFeRD 1.0 | ✅ lu, réécrit en Factur-X | 🟡 | ✅ | ❌ | ❌ | ❌ | ? | ? | ? | 🟡 | ? | 🟡 | ❌ | · | · |
| R6 XML seul | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | ✅ | ❌ | ✅ | · | · |
| R7 Lecture UBL | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ? | ? | ✅ | ? | 🟡 | ❌ | 🟡 | · | · |
| W1 Modèle ou builder | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | · | · | · |
| W2 CII selon le profil | ✅ | 🟡 | 🟡 | ❌ | 🟡 | ❌ | ? | ? | ? | ❌ | ? | ❌ | · | · | · |
| W3 Factur-X complet | ✅ | ✅ | 🟡 | 🟡 | ❌ | 🟡 | 🟡 | ? | ❌ | 🟡 | ❌ | ✅ | · | 🟡 | ❌ |
| **Score** | **20** | **17** | **14** | **9** | **8** | **8** | **8** | **8** | **6** | **6** | **5** | **4** | **4** | **4** | **1** |

### Règles nationales

| | ZeRechnung | DCNWS | speedata | fX | kanjo | andee | angelo | taha | gobl.de | papierl. | litho | pdf0 | dotwave |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FR1 SIREN | ✅ | ✅ | 🟡 | ✅ | ✅ | 🟡 | ✅ | 🟡 | · | ❌ | ❌ | ❌ | ❌ |
| FR2/FR3 BT-23 cadre de facturation | ✅ | 🟡 | 🟡 | ✅ | ❌ | 🟡 | ✅ | 🟡 | · | ❌ | ❌ | ❌ | ❌ forcé Peppol |
| FR4 TVA sur les débits | ✅ | ❌ | 🟡 | ? | 🟡 | 🟡 | ? | ? | · | ❌ | ❌ | ❌ | ? |
| FR5 Livraison | ✅ | ✅ | ✅ | 🟡 BT-72 faux | ✅ | ✅ | ? | ✅ | · | ❌ | ❌ | ❌ | 🟡 |
| FR6 Règles BR-FR (sur 59) | 59 | 0 | 0 | 4 | 1 | 0 | 26 | 3 | · | 0 | 0 | 0 | 0 |
| FR7 Profils admis en France | ✅ | ❌ | ❌ | 🟡 | ? | ❌ | 🟡 | ? | · | ❌ | ❌ | ❌ | ❌ |
| FR8 Chorus Pro | ✅ | 🟡 | 🟡 | 🟡 | ? | ? | ? | 🟡 | · | ❌ | ❌ | ❌ | ? |
| DE1 XRechnung 3.0.2 (BR-DE) | ✅ 52 CII, 57 UBL, XSD D16B | ✅ | 🟡 26/49 | ? | ❌ | 🟡 23/37 | ? | ? | 🟡 ~22 | ✅ 31 | ✅ | 🟡 31 | 🟡 |
| DE2 ZUGFeRD 2.4 à 2.5.2 | ✅ 2.5.2 | 🟡 | 🟡 | ? | 🟡 | ? | ? | ? | 🟡 | ✅ | 🟡 | ✅ | ? |
| DE3 Parité KoSIT et Mustang | ✅ prouvée en CI | 🟡 | 🟡 | ❌ | 🟡 | 🟡 | ❌ | ❌ | 🟡 | ✅ prouvée en CI | 🟡 | 🟡 | ❌ |
| UK1 Peppol BIS 3.0 | ✅ 90 CII, 165 UBL | ✅ | 🟡 9/84 | ? | 🟡 | 🟡 15/23 | ? | ? | ? | ❌ | 🟡 | ? | ? |
| **Score** | **22** | **9** | **8** | **7** | **7** | **6** | **5** | **5** | **3** | **−2** | **−2** | **−3** | **−3** |

### Non fonctionnel

| | ZeRechnung | speedata | andee | dotwave | gobl.de | angelo | papierl. | DCNWS | pdf0 | litho | kanjo | taha | fX | gopdfatt. | pdfcpu |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N1 Pur Go | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 veraPDF optionnel | ✅ | ❌ Typst | ✅ | ✅ |
| N2 Licence | MIT | BSD-3 | MIT | AGPL-3.0 | Apache-2.0 | Apache-2.0 | MPL-2.0 | MIT | MIT | AGPL-3.0 + CLA | BSL 1.1 | MIT | AGPL-3.0 | Apache-2.0 | Apache-2.0 |
| N3 Tests sur corpus officiel | ✅ en CI | ✅ | ✅ | ? | ? | ? | ✅ | ✅ | ✅ | ✅ | ✅ | ? | ? | ✅ | ? |
| N6 Stratégie de validation | règles Go, catalogue CEN généré | règles Go générées des `.sch` | règles Go | aucune (script externe) | addons GOBL | Go à la main | XSLT officiel en pur Go | schematron interprété (XPath maison) | modèle généré des schematrons | schematron compilé + XSD natif | Go à la main | Go à la main | Go à la main | · | · |

## 6. Résultats mesurés sur le corpus officiel

Corpus : [ZUGFeRD/corpus](https://github.com/ZUGFeRD/corpus) (Apache-2.0). 26 XML CII officiels valides (dossier XML-Rechnung, EN 16931 et XRECHNUNG) et 104 PDF hybrides valides (ZUGFeRD 2.x, Factur-X et exemples FNFE, dossiers `ZUGFeRDv2/correct` et `XML-Rechnung/FX`). Le harnais est décrit sur la page [[Benchmarks]] ; les relevés refaits le 17/11/2026 avec ZeRechnung v0.1.0 et litho v0.0.13 donnent les mêmes chiffres que ceux du 16/11. Les tests du dépôt sur ce corpus (variables `FX_CORPUS`, `FX_CORPUS_XML`, `FX_KOSIT`, `FX_PEPPOL`), ce qu'ils garantissent et leurs résultats au 17/11/2026 sur le corpus au commit `84f8d8f` (151 PDF, dossiers `fail`, `unstructured` et ZUGFeRD 1.0 compris) sont sur la page [[Ce que valide ZeRechnung|Ce-que-valide-ZeRechnung]]. Depuis la [PR #44](https://github.com/ritoon/zerechnung/pull/44), la CI exécute ces tests à chaque push et compare ZeRechnung à KoSIT et Mustang sur 282 factures.

### Validation : factures valides signalées en erreur

La référence est papierleicht, qui exécute les XSD et schematrons officiels et dont la parité avec KoSIT et Mustang est vérifiée en intégration continue. Il signale lui-même 6 des 26 exemples, vraisemblablement parce que ces exemples sont plus anciens que les artefacts actuels : FX-SCH-A-000571 sur 2 factures (adresse électronique) et CII-SR-465 sur les 4 XRECHNUNG.

| Librairie | Signalées | Règles en cause | Lecture |
|---|---|---|---|
| speedata | 0/26 | — | Ne contrôle pas les listes de codes, donc ne voit pas les 2 adresses périmées |
| DCNWS | 2/26 | BR-CL-25 | Les 2 mêmes factures que la référence |
| papierleicht (référence) | 6/26 | FX-SCH-A-000571, CII-SR-465 | — |
| pdf0 / formalis | 6/26 | BR-CL-25, FX-DM-EN16931-0020/0094 | Exactement les mêmes factures que la référence |
| ZeRechnung (ce projet) | 6/26 | BR-CL-25, CII-SR-465 | Exactement les mêmes factures que la référence |
| angelo | 4/26 | totaux recalculés, acompte négatif | Faux positifs |
| kanjo (jeu `en16931`) | 9/26 | règles maison | Faux positifs ; avec le jeu par défaut (qui inclut la France), 26/26 |
| taha | 15/26 | BR-CO-13, BR-4, BR-31 | Montants en centimes entiers : un écart d'un centime suffit (5687 contre 5686) |
| gobl.de | 20/26 | GOBL-DE-TAX-IDENTITY-01 | Rejette les numéros de TVA des exemples |
| andee | 22/26 | BR-DE-1/2/15, PEPPOL-EN16931-R*, BR-CL-25 | Règles allemandes et Peppol appliquées sans condition |
| fX | 26/26 | ventilation TVA absente, identifiants requis | Le parseur perd la ventilation TVA (BG-23) |

dotwave, litho, gopdfattach et pdfcpu n'exposent pas de validation XML seule.

### Parsing : XML CII acceptés

Toutes les librairies qui ont un parseur lisent les 26 XML (speedata, andee, dotwave, gobl.de, angelo, DCNWS, kanjo, taha, fX), ZeRechnung aussi. Lire n'est pas comprendre : fX perd la ventilation TVA, taha arrondit les montants. ZeRechnung réécrit en EXTENDED l'arbre complet de 145 des 147 XML CII qu'il lit (XML du corpus, XML extraits de ses PDF hybrides, exemples du dépôt) ; les 2 autres contiennent des données qu'aucun profil Factur-X n'admet, et l'écriture le signale. En UBL, il lit les 73 factures du corpus (`XML-Rechnung/UBL`, 28) et de la suite KoSIT (45), les réécrit et les relit dans le même modèle ; toutes respectent le schéma UBL 2.1 et ne donnent que les 3 erreurs attendues (BR-CL-25 sur les deux exemples au schéma 9958, comme en CII, et l'exemple `not_validating…`, invalide à dessein).

### Extraction : PDF dont le XML est extrait

| Librairie | PDF extraits | Échecs |
|---|---|---|
| ZeRechnung (ce projet), speedata (via pdfdisassembler), papierleicht, DCNWS, pdf0, litho | **104/104** | — |
| gopdfattach | 97/104 | Les 7 exemples FNFE en MINIMUM, BASIC WL et BASIC : `invalid date ModDate` |
| pdfcpu, andee, dotwave, angelo, kanjo, fX | 75/104 | Les 29 PDF ZUGFeRD 2.0 d'intarsys : `AFRelationship unsupported in version 1.3` |
| taha | 48/104 | Recherche par expression régulière sur les octets bruts : échoue dès que le XML est compressé |

### Injection : PDF produit relisible

Hôte : `EN16931_Einfach.pdf` dont la pièce jointe a été retirée, en deux variantes valides pour pdfcpu en mode strict (flux xref compressés, et table xref classique).

| Librairie | Hôte à flux xref | Hôte à xref classique |
|---|---|---|
| ZeRechnung (ce projet), pdfcpu (recette bas niveau), dotwave, DCNWS, pdf0, litho, gopdfattach | ✅ | ✅ |
| andee | ❌ `no entry for obj#20` | ✅ |
| kanjo | ❌ `missing xref entry for obj#20` | ✅ |

andee et kanjo réécrivent l'hôte et perdent les objets rangés dans des flux d'objets : le fichier passe de 144 Ko à 25 Ko et référence des objets absents.

## 7. Fonctionnalités en plus

Ce que les librairies proposent au-delà de la norme :

| Librairie | Fonctionnalités additionnelles |
|---|---|
| speedata | CLI `validate` et `info` en JSON ; avoirs UBL ; détection Peppol ; contrôle IBAN ; règles utilisateur (BR-USER) ; générateurs de règles à partir des `.sch` officiels |
| andee | Test qui vérifie la couverture des règles ; tests de fuzzing ; options d'embarquement configurables (AFRelationship, profil) |
| dotwave | Sérialiseur CII réutilisable ; lecture UBL |
| gobl.de / gobl.fr.ctc | Modèle pivot GOBL (multi-pays) ; addons XRechnung, VESID ; statuts de cycle de vie CDAR ; flux 2, 6 et 10 de la réforme française |
| angelo | Générateur de factures PDF complet ; tampon visuel « FX » |
| papierleicht | CLI avec sortie JSON ; helpers de test `validatortest.AssertValid`/`AssertInvalid` ; artefacts officiels figés par SHA-256 ; badges de parité KoSIT et Mustang |
| DCNWS | CLI `einv` ; build WebAssembly ; GitHub Action ; audit Factur-X (`facturx.Audit`) ; Peppol BIS 3.0.21 |
| pdf0 / formalis | PDF/UA, PDF/X, PDF/VT ; signatures PAdES ; chiffrement ; HTML → PDF/A ; Order-X ; réparation de PDF |
| litho | Signatures PAdES (TSA, OCSP, CRL, LTV) ; PDF/UA ; formulaires AcroForm ; réparation Factur-X ; remédiation PDF/A agressive |
| kanjo | Conversion CII ↔ UBL avec rapport de pertes ; FatturaPA ; EDIFACT ; Order-X ; CSV ; diff ; anonymisation ; stockage SQLite ; interface TUI et Studio ; export HTML |
| taha | Génération UBL ; génération d'un PDF de facture (non PDF/A) |
| fX | CLI ; serveur HTTP avec JWT et websocket ; stockage S3 ; client OpenAI ; interface Angular ; rendu Typst |
| gopdfattach | Fusion avec le XMP existant (go-xmp) |
| pdfcpu | Toutes les opérations PDF classiques (fusion, découpe, filigrane, chiffrement, formulaires…) |

À noter côté sécurité et effets de bord : pdfcpu écrit par défaut un fichier `config.yml` et des certificats dans le répertoire de configuration de l'utilisateur, ce qui touche toutes les librairies qui l'utilisent (andee, dotwave, angelo, kanjo, fX, gopdfattach) : c'est à l'appelant de le désactiver par `model.ConfigPath = "disable"`. gopdfattach tente de le faire dans un `init()`, mais avec la valeur `"disabled"`, que pdfcpu ne reconnaît pas ; litho appelle le réseau pour les horodatages et OCSP et exécute du JavaScript AcroForm (hors chemin Factur-X) ; fX ajoute au PDF une pièce jointe `license.txt` « Powered by fX » et écrit dans `./tmp`.

## 8. Points ouverts

1. **XMP d'un Factur-X EXTENDED-CTC-FR** : la valeur de `fx:ConformanceLevel` n'est pas normée. Mustang écrit « EXTENDED-CTC-FR », le paquet FNFE valide l'URN EXTENDED.
2. **BASIC dans la réforme française** : absent du paquet FNFE et des capacités SMP.
3. **`fx:Version` pour XRECHNUNG** : « 1.0 » ou « 2p1 ».
4. **Valeurs de BT-8** pour l'option TVA sur les débits : résolu. 5 en CII, 3 en UBL (règle G1.43 des spécifications externes v3.2 ; la v2.3 disait 29 et 35).
5. **Suffixes 3, 5, 6 et 7 de BT-23** : définis seulement par des sources secondaires.
6. **Listes de codes du 15/11/2026** : publication non confirmée.
7. **Version CII de CEN/TS 16931-3-3:2026** : non indiquée.
8. **Obligation de BT-34 et BT-49 en XRechnung 3.0** : non vérifiée.
9. **Prochaine version Factur-X** annoncée pour l'automne 2026 : non publiée au 16/11/2026.
10. **Identification de l'acheteur public après la réforme** : l'annexe EDI de Chorus Pro (V4.23) place le SIRET de la structure publique en BT-47 (schéma 0002 ou sans schéma) ; la réforme met le SIREN en BT-47 et le SIRET en BT-46 (schéma 0009). Le circuit B2G via plateforme agréée relève de XP Z12-012, non lue ; ZeRechnung accepte les deux formes.
11. **Sources inaccessibles** : FAQ BMF (erreur 503), spécification 1.09.2 (formulaire e-mail), contenu normatif de XP Z12-012 (AFNOR s'oppose à la fouille de texte et à l'IA ; seuls la couverture et le sommaire ont été lus).

12. **CIUS-IT sans artefact exécutable** : les *Regole tecniche* ne publient pas de schematron ; les règles BR-IT sont écrites d'après le tableau de l'appendice 2, dont les versions italienne et anglaise diffèrent sur quelques règles (BR-IT-171, BR-IT-190, BR-IT-200). L'italien prévaut. Les règles BR-IT-DE le sont d'après le tableau de l'appendice 3 ; les URI des extensions, que les règles techniques ne donnent pas, viennent de la documentation AgID de la facture domestique, qui ajoute des règles absentes de l'appendice 3 (non vérifiées). L'appendice 3 contredit le schéma UBL 2.1 (plusieurs remises dans une seule `ext:ExtensionContent`) et l'appendice 4.2 (`NA` ou `0` pour BR-IT-DE-040).
13. **Conditions d'utilisation de fatturapa.gov.it** : les XSD et les exemples FatturaPA y sont publiés avec une mention qui en interdit la copie et la reproduction sans accord écrit. Les exemples et les XSD sont téléchargés en CI sans être copiés dans le dépôt. Décision prise pour les XSD : les tables de validation Go en sont générées, comme pour les autres schémas ([PR #79](https://github.com/ritoon/zerechnung/pull/79)).
14. **Espagne sans correspondance officielle ni règles définitives** : aucun texte ne fait correspondre Facturae à EN 16931, et le paquet suit la sienne. Les règles BR-ES de l'AEAT sont un brouillon sans codes, le contrôle du NIF n'est pas publié, et le ProfileID (BT-23) de la solution publique diffère entre le BOE (`urn:aeat:names:specification:ubl:schema:profile:B2B`) et le PDF et l'exemple de l'AEAT (sans `ubl:`). Les XSD Facturae sont repris avec la mention de source qu'exige facturae.gob.es (« Origen de los datos: Ministerio de Hacienda y Administraciones Públicas - Ministerio de Industria, Energía y Turismo »). La politique de signature v3.1 que référencent les signatures Facturae a pour empreinte SHA-1 `Ohixl6upD6av8N7pEvDABhEL6hM=`, mais le PDF que facturae.gob.es héberge aujourd'hui donne `f/LPQFpMc/ha+1dJ+Y5y11OPVnM=` : le paquet garde l'empreinte historique ([PR #123](https://github.com/ritoon/zerechnung/pull/123)).

15. **Cachet électronique et AC admises par le SDI** : les spécifications du SDI demandent une *firma elettronica qualificata* pour une FPA12 sans dire si un cachet électronique qualifié (certificat d'une personne morale, QcType eseal) en tient lieu ; `VerifySignature` le signale en avertissement (IT-SIG-03). La liste des AC dont le SDI accepte les certificats (00104) n'est pas embarquée : l'appelant fournit les racines, tirées de la liste des prestataires qualifiés de l'AgID ou des listes de confiance de l'UE.

16. **Contrôles du SDI à l'interprétation incertaine** : pour 00422, le corps des spécifications admet un écart d'un euro entre la base imposable et les lignes, l'annexe 1 d'un cent ; ZeRechnung suit le corps. La limite de 5 Mo (00003) est comptée en Mio. Quand une remise de ligne donne à la fois un pourcentage et un montant, les spécifications ne disent pas lequel s'applique : le total de ligne (00423) est admis avec l'un ou l'autre. 00419 a la même condition que 00443 et est signalé sous 00443.

17. **CIUS-PT : artefacts de l'eSPap** : la page *Normas* de l'eSPap publie le schematron et les exemples sans conditions d'utilisation ; ils sont téléchargés à des SHA-256 figés sans être copiés dans le dépôt, et `rules_gen.go` est généré du schematron, comme les tables des XSD FatturaPA (point 13). Les exemples portent des NIF à la clé fausse, ce qui laisse le contrôle du NIF en avertissement. Le schematron lève des erreurs de type XPath quand certains éléments sont répétés (une fonction qui n'admet qu'une valeur reçoit plusieurs nœuds) : Saxon s'arrête, le package tient l'assertion pour échouée. La version 2.1.1 du 26/02/2021 reste celle que publie l'eSPap au 22/11/2026.

18. **CIUS-RO : artefacts de l'ANAF** : le site du ministère des Finances roumain (mfinante.gov.ro) refuse les accès automatisés ; le schematron 1.0.9 et les exemples viennent de la copie des archives de l'ANAF que tient phax/phive-rules, sous EUPL-1.2 d'après son fichier NOTICE, à un commit figé et à des SHA-256 vérifiés. Leur identité avec les archives du ministère reste à confirmer par un téléchargement à la main. Le schematron porte des coquilles que l'ANAF applique telles quelles et que le package reproduit : identifiants des messages différents de l'attribut `id` (BR-RO-L155 écrit « BR-RO-L200 »), contexte `cac:CreditNote` de BR-DEC-RO-13 et 15 au lieu de la racine, préfixe `ubl` des règles sur la note de crédit, qui ne s'appliquent donc pas. Aucun schematron CII n'est publié : la transposition en CII du package n'a pas de référence. Les exemples de l'ANAF déclarent encore la CIUS-RO 1.0.0.

19. **eFaktúra sans artefact exécutable** : la Finančná správa publie la transposition sous forme de classeur, sans schematron ni identifiants de règle ; les règles SK-01 à SK-15 sont propres à ZeRechnung, écrites d'après la colonne « vyžaduje sa » ou « podmienene vyžadované » de la feuille « Obchod. term.(legis.) validácia » et d'après la FAQ du 20/11/2026. La condition d'une exigence conditionnelle (assujettissement à la TVA, inscription au registre du commerce) n'est souvent lisible qu'en dehors de la facture : ZeRechnung la déduit des catégories de TVA et de la forme juridique de la raison sociale, et avertit faute de mieux. Les factures de la suite slovaque du testbed Peppol, accessible sur compte, ne sont pas utilisées. Si des règles slovaques entrent dans Peppol BIS, elles iront dans le jeu `Peppol` et sortiront du jeu `Slovakia`.

Ces points sont suivis dans l'issue [#20](https://github.com/ritoon/zerechnung/issues/20), les points 12, 13, 15 et 16 viennent de [#69](https://github.com/ritoon/zerechnung/issues/69), fermée le 22/11/2026, le point 17 de [#71](https://github.com/ritoon/zerechnung/issues/71), fermée le 22/11/2026, le point 18 de [#101](https://github.com/ritoon/zerechnung/issues/101), fermée le 23/11/2026, et le point 19 de [#102](https://github.com/ritoon/zerechnung/issues/102).

## 9. Méthode et sources

- **Recensement** : recherche GitHub par mots-clés (factur-x, facturx, zugferd, xrechnung, einvoice, en16931, cii, pdfa), pkg.go.dev, GitLab, Codeberg, awesome-go, et dépendances inverses de pdfcpu.
- **Évaluation** : lecture statique du code de chaque dépôt à la version indiquée, en relevant pour chaque note le fichier ou la fonction qui la justifie. Les quatorze librairies du tableau principal ont été compilées dans un module Go par librairie et exécutées sur le corpus.
- **Sources normatives** :
  - [FNFE-MPE, Factur-X](https://fnfe-mpe.org/factur-x/factur-x_en/) et [FeRD, ZUGFeRD 2.5.2](https://www.ferd-net.de/en/downloads/publications/details/zugferd-252-english)
  - [fnfempe/France_RFE](https://github.com/fnfempe/France_RFE) (schematrons de la réforme)
  - [DGFiP, spécifications externes](https://www.impots.gouv.fr/specifications-externes-b2b) et [données de facture](https://www.impots.gouv.fr/facturation-electronique-donnees-de-facture-et-correspondance-des-flux-de-donnees)
  - [ConnectingEurope/eInvoicing-EN16931](https://github.com/ConnectingEurope/eInvoicing-EN16931/releases) (artefacts CEN)
  - [itplr-kosit/xrechnung-schematron](https://github.com/itplr-kosit/xrechnung-schematron/releases) et [validator-configuration-xrechnung](https://github.com/itplr-kosit/validator-configuration-xrechnung/releases)
  - [xeinkauf.de, versions XRechnung](https://xeinkauf.de/xrechnung/versionen-und-bundles/)
  - [peppolautoriteit-nl/validation](https://github.com/peppolautoriteit-nl/validation) (artefacts NLCIUS-CII et SI-UBL 2.0 de la NPa) et [phax/phive-rules](https://github.com/phax/phive-rules) (fichiers de test de SimplerInvoicing)
  - [Agenzia delle Entrate, textes et règles techniques](https://www.agenziaentrate.gov.it/portale/normativa-prassi-e-regole-tecniche-fatture-elettroniche) (*Regole tecniche* 2.6 et 2.7, CIUS-IT) et [FatturaPA, format](https://www.fatturapa.gov.it/it/norme-e-regole/documentazione-fattura-elettronica/formato-fatturapa/) ; [AgID, facture domestique UBL](https://peppol-docs.agid.gov.it/docs/xml/ITA/peppol-bis-invoice-3/agid-ubl-invoice.html) (URI des extensions EXT-IT)
  - Spécifications techniques FatturaPA [1.9.1](https://www.agenziaentrate.gov.it/portale/documents/d/guest/allegato-a-specifiche-tecniche-vers-1-9-1) et [1.10](https://www.agenziaentrate.gov.it/portale/documents/d/guest/allegato-a-specifiche-tecniche-vers-1-10_) ([version anglaise](https://www.agenziaentrate.gov.it/portale/documents/d/guest/appendix-a-technical-specifications-vers-1-10)), annexe 1 : contrôles du SDI sur le contenu
  - [Spécifications techniques du SDI 1.8.4](https://www.fatturapa.gov.it/export/documenti/Specifiche-tecniche-relative-al-Sistema-di-Interscambio-versione-1.8.4.pdf) (nommage, signature, contrôles de réception) ; ETSI EN 319 122-1 (CAdES), EN 319 132-1 (XAdES), EN 319 412-5 (QCStatements) et EN 319 411-2 (politiques QCP) ; [EU DSS](https://github.com/esig/dss) 6.5.1, référence de validation du job d'interopérabilité
  - [facturae.gob.es](https://www.facturae.gob.es/) (XSD Facturae 3.2, 3.2.1 et 3.2.2, [politique de signature v3.1](https://www.facturae.gob.es/politica_de_firma_formato_facturae/politica_de_firma_formato_facturae_v3_1.pdf)), ETSI TS 101 903 (XAdES 1.2.2 et 1.3.2), [BOE, Real Decreto 238/2026](https://www.boe.es/eli/es/rd/2026/03/25/238) et [Orden HAC/1028/2026](https://www.boe.es/eli/es/o/2026/10/02/hac1028), [AEAT, documentation technique de la solution publique](https://www.agenciatributaria.es/AEAT.desarrolladores/Desarrolladores/_menu_/Documentacion/Solucion_Publica_de_Facturacion_Electronica__SPFE_/Solucion_Publica_de_Facturacion_Electronica__SPFE_.html) (validations, règles métier, exemple)
  - [eSPap, normes](https://www.espap.gov.pt/spfin/normas/Paginas/normas.aspx) (schematron et exemples de la CIUS-PT 2.1.1, documents 267 et 254) ; [loi 73-A/2025](https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/legislacao/diplomas_legislativos/Documents/Lei-73-A-2025.pdf) (PDF sans signature qualifiée, dérogation des PME) ; [Portaria 195/2020](https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/legislacao/diplomas_legislativos/Documents/Portaria_195_2020.pdf) (ATCUD et QR code) ; [SchXslt](https://github.com/schxslt/schxslt) 1.10.1 et Saxon-HE 12.10, référence de parité de la CIUS-PT
  - [ANAF, informations techniques RO e-Factura](https://mfinante.gov.ro/web/efactura/informatii-tehnice) (artefacts de validation CIUS-RO 1.0.9) et leur copie dans [phax/phive-rules](https://github.com/phax/phive-rules/tree/master/phive-rules-cius-ro) ; [OMF 4092/2022](https://static.anaf.ro/static/10/Anaf/legislatie/OMF_4092_2022.pdf) et [note de l'ANAF](https://static.anaf.ro/static/10/Anaf/Informatii_R/Informatii_modificare_CIUS_RO.pdf) (CIUS-RO 1.0.1, UBL et CII) ; SchXslt 1.10.1 et Saxon-HE 12.10, référence de parité de la CIUS-RO
  - [Finančná správa, eFaktúra](https://www.financnasprava.sk/sk/podnikatelia/dane/dan-z-pridanej-hodnoty/e-faktura) : [transposition de Peppol BIS 1.13](https://www.financnasprava.sk/_img/pfsedit/Dokumenty_PFS/Podnikatelia/Dan_z_pridanej_hodnoty/efaktura/2026/2026.10.29_Peppol_Bis3_v1_13.xlsx) et [FAQ du 20/11/2026](https://www.financnasprava.sk/_img/pfsedit/Dokumenty_PFS/Zverejnovanie_dok/Aktualne/DPH/2026/2026.11.20_009_DPH_2026_IM_FAQ_eFakt.pdf) ; [TDD SK 1.0.0](https://docs.peppol.eu/tdd/sk/tdd-sk/) ; [Peppol, profil de la Slovaquie](https://peppol.org/learn-more/country-profiles/slovakia/) ; [Peppol BIS Self-Billing 3.0](https://docs.peppol.eu/poacc/self-billing/3.0/)
  - [gov.uk, feuille de route e-invoicing](https://www.gov.uk/government/publications/e-invoicing-implementation-roadmap/roadmap-for-e-invoicing-implementation) et [Peppol BIS Billing 3.0](https://docs.peppol.eu/poacc/billing/3.0/)
  - ETSI EN 319 142-1 (PAdES Baseline), ISO 32000-2 §12.8 (signatures, DocMDP, DSS), [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161) (horodatage), [RFC 5652](https://www.rfc-editor.org/rfc/rfc5652) (CMS) et [RFC 5035](https://www.rfc-editor.org/rfc/rfc5035) (signing-certificate-v2) ; [EU DSS](https://github.com/esig/dss) 6.5.1 et pdfsig (Poppler), références du job d'interopérabilité pour PAdES
  - [veraPDF, règles PDF/A-3](https://verapdf.org) et [Mustang](https://www.mustangproject.org)
  - [ZUGFeRD/corpus](https://github.com/ZUGFeRD/corpus) (exemples officiels)
