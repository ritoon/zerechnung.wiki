> État au 17 novembre 2026, branche `main` au commit [`e569630`](https://github.com/ritoon/factur-x/commit/e56963062c2bcec365be4083bf0634a4babf009b). Cette page liste les normes et les jeux de règles que factur-x applique réellement, d'après le code : version de l'artefact officiel, nombre de règles du catalogue, profils couverts, conditions d'application et limites connues. Seul ce qui est fusionné dans `main` y est présenté comme validé ; le travail en cours est signalé à part. La comparaison avec la norme complète et avec les autres librairies est sur la page [[Grille de la norme|Grille-de-la-norme]].

## Sommaire

1. [En bref](#1-en-bref)
2. [Quels jeux s'appliquent](#2-quels-jeux-sappliquent)
3. [Détail par jeu de règles](#3-détail-par-jeu-de-règles)
4. [Ce qui n'est pas validé](#4-ce-qui-nest-pas-validé)
5. [En cours, non fusionné](#5-en-cours-non-fusionné)
6. [Tests sur les artefacts officiels](#6-tests-sur-les-artefacts-officiels)
7. [Identifiants propres au package](#7-identifiants-propres-au-package)

## 1. En bref

La syntaxe validée est **CII** (UN/CEFACT CrossIndustryInvoice, D22B en écriture, D16B accepté en lecture), seule ou dans un PDF hybride. Les règles des schematrons officiels sont réécrites en Go : ni moteur XSLT, ni Java, ni appel réseau. Chaque constat porte l'identifiant officiel de la règle, sa gravité, sa source, le chemin XPath et la ligne.

| Jeu (`validate.RuleSet`) | Norme ou artefact officiel | Version | Règles au catalogue | Erreurs / avert. / info | Appliqué |
|---|---|---|---|---|---|
| `Schema` | XSD Factur-X, un par profil | 1.09.2 (= ZUGFeRD 2.5.2) | 11 contrôles | 10 / 1 / 0 | d'office |
| `EN16931` | Artefacts de validation CEN TC 434, CII | 1.3.17 | 793 | 328 / 465 / 0 | d'office |
| `FacturX` | Schematrons Factur-X MINIMUM et BASIC WL ; XSLT EXTENDED | 1.09 ; 1.09.2 | 229 | 207 / 22 / 0 | d'office |
| `France` | Schematron BR-FR de la réforme (FNFE-MPE, France_RFE) ; profils admis | 1.4.0.04 | 170 + 3 | 172 / 1 / 0 | sur option |
| `Germany` | Schematron XRechnung (KoSIT), CII | 3.0.2 | 52 | 40 / 11 / 1 | d'office pour XRECHNUNG, sinon sur option |
| `GermanyProfile` | Profils acceptés par le BMF (BMF-Schreiben du 15/10/2024) | — | 1 | 1 / 0 / 0 | sur option |
| `ChorusPro` | Spécifications externes Chorus Pro, annexe EDI | V4.23 | 8 | 8 / 0 / 0 | sur option |
| `Peppol` | Schematron Peppol BIS Billing 3.0, CII (`PEPPOL-EN16931-CII.sch`) | 3.0.21 (inchangé en 3.0.22) | 90 | 73 / 17 / 0 | d'office pour un BT-24 Peppol, sinon sur option |
| Conteneur PDF (`facturx.Check`, `CheckContainer`) | Spécification Factur-X 1.08 et 1.09 (§ 5.3, § 6.2.2) ; ISO 19005-3 et 19005-4 | — | 40 contrôles (PDF-01 à PDF-40) | 30 / 10 / 0 | pour tout PDF |

`validate.Catalog(set)` renvoie les règles d'un ensemble de jeux : 1 033 pour `Default` (schéma, EN 16931, Factur-X), 1 357 avec tous les jeux. `facturx rules [-fr] [-de] [-choruspro] [-peppol]` les affiche. Les 40 contrôles du conteneur sont dans `facturx.ContainerCatalog`.

**Profils.** MINIMUM, BASIC WL, BASIC, EN 16931, EXTENDED, EXTENDED-CTC-FR, XRECHNUNG (CII) et PEPPOL (CII) sont reconnus par leur identifiant BT-24, y compris les graphies anciennes ou fautives trouvées dans la nature. `Options.Profile` force un profil.

| Profil | Schéma | EN 16931 | Factur-X | Ajouté d'office |
|---|---|---|---|---|
| MINIMUM | XSD MINIMUM | — (pas une facture EN 16931) | schematron MINIMUM 1.09 | |
| BASIC WL | XSD BASIC WL | — (pas une facture EN 16931) | schematron BASIC WL 1.09 | |
| BASIC | XSD BASIC | toutes les règles | identification du profil | |
| EN 16931 | XSD EN 16931 | toutes les règles | identification du profil | |
| XRECHNUNG | XSD EN 16931 | toutes, gravités de la configuration KoSIT 3.0.2 | identification du profil | BR-DE |
| PEPPOL | XSD EN 16931 | toutes les règles | identification du profil | Peppol |
| EXTENDED | XSD EXTENDED | sous-ensemble retenu par Factur-X, le reste en avertissement | 61 règles BR-FXEXT d'EXTENDED 1.09.2 | |
| EXTENDED-CTC-FR | XSD EXTENDED | comme EXTENDED | comme EXTENDED | |
| inconnu | XSD EXTENDED, avec l'avertissement XSD-PROFILE | toutes les règles | identification du profil (erreur FX-PROFILE-01 ou 02) | |

## 2. Quels jeux s'appliquent

`validate.XML(xml, opts)` valide un XML seul ; `facturx.Check(pdf, opts)` contrôle le conteneur puis le XML. Avec `opts` nil ou vide, le jeu `Default` s'applique, plus BR-DE pour une facture XRECHNUNG et les règles Peppol pour une facture Peppol.

| Option | Jeux appliqués |
|---|---|
| `nil` ou `&validate.Options{}` | `Schema`, `EN16931`, `FacturX` ; plus `Germany` si BT-24 est XRECHNUNG, `Peppol` si BT-24 est l'identifiant Peppol BIS Billing 3.0 |
| `Auto: true` | En plus : `France` pour un vendeur en France (BT-40 = `FR`), `GermanyProfile` pour un vendeur en Allemagne (BT-40 = `DE`) ; `Check` y ajoute l'`/AFRelationship` du pays (PDF-14, PDF-40). `Auto` n'ajoute jamais `Peppol`, ni `Germany` à une facture ZUGFeRD |
| `Rules: …` | Exactement les jeux demandés (`validate.Default \| validate.France`, etc.), plus ceux d'`Auto` si l'option est mise |
| `RejectBasicWL: true` | Avec `France`, BASIC WL devient une erreur (FR-PROFILE-03) |
| `PublicBuyer{ServiceCodeRequired, EngagementRequired}` | Paramétrage de l'acheteur public dans l'annuaire Chorus Pro, lu par `ChorusPro` |
| `Profile: invoice.ProfileBasic` | Valide contre ce profil plutôt que celui que déclare BT-24 |

À savoir : l'ajout d'office de `Germany` et de `Peppol` n'a lieu que si `Rules` vaut zéro. Avec `Rules: validate.Default | validate.France`, une facture XRECHNUNG n'est plus contrôlée contre BR-DE ; il faut ajouter `validate.Germany`. Il en va de même en ligne de commande : `facturx validate -fr` construit un `Rules` explicite, `-de` et `-peppol` rajoutent les jeux correspondants.

## 3. Détail par jeu de règles

### Schéma (`Schema`)

- **Référence** : XSD Factur-X 1.09.2. Le paquet FeRD ZUGFeRD 2.5.2 donne BASIC, EN 16931 et EXTENDED ; le paquet FNFE-MPE 1.09 donne MINIMUM et BASIC WL, que le corrigendum 1.09.2 ne modifie pas. Les cinq schémas sont compilés en tables Go (`internal/schema/tables_gen.go`) par `go generate`.
- **Catalogue** : 11 contrôles, XSD-ROOT, XSD-NAMESPACE, XSD-UNEXPECTED, XSD-ORDER, XSD-MISSING, XSD-COUNT, XSD-ATTRIBUTE, XSD-ATTRIBUTE-MISSING, XSD-TYPE, XSD-TEXT (erreurs) et XSD-PROFILE (avertissement : profil inconnu, contrôlé contre EXTENDED). XSD-TYPE couvre `xs:decimal`, `xs:boolean`, `xs:base64Binary`, les énumérations, les longueurs et les motifs.
- **Limites** : une facture XRECHNUNG est contrôlée contre le XSD Factur-X EN 16931, pas contre le XSD CII D16B que KoSIT utilise ; une facture EXTENDED-CTC-FR contre le XSD EXTENDED, pas contre le XSD FNFE ([#18](https://github.com/ritoon/factur-x/issues/18)).

### EN 16931 (`EN16931`)

- **Référence** : artefacts de validation CEN TC 434 **1.3.17** (`validation-1.3.17`, syntaxe CII). Le catalogue est généré depuis les artefacts (`internal/rules/en16931/catalog_gen.go`), les listes de codes aussi.
- **Catalogue** : 793 assertions (328 erreurs, 465 avertissements) : BR (58), BR-CO (19), BR-CL (23), BR-DEC (21), règles par catégorie de TVA BR-S, BR-Z, BR-E, BR-AE, BR-IC, BR-IG, BR-IP, BR-G, BR-O, BR-B (94), règles de syntaxe CII-SR (478) et CII-DT (100).
- **Profils** : BASIC et au-delà. Rien pour MINIMUM et BASIC WL, qui ne sont pas des factures EN 16931. Gravités ajustées comme chez les validateurs de référence : pour XRECHNUNG, celles de la configuration KoSIT 3.0.2 (CII-SR-452 à 454, 465 et 466 en erreur, BR-CL-21 et 23 en avertissement, CII-SR-475 et 476 en information) ; pour EXTENDED et EXTENDED-CTC-FR, seules les règles que garde le schematron EXTENDED conservent leur gravité, les autres règles métier et listes de codes passent en avertissement et les règles CII-SR qui restreignent CII au jeu EN 16931 ne sont pas signalées.
- **Limites** : les règles suivent le XPath du schematron plutôt que la prose de la norme, pour donner les mêmes verdicts. Les assertions qui ne peuvent jamais échouer dans les artefacts officiels ne sont pas implémentées (BR-CO-05 à 08, BR-IP-08 et 09, BR-IG-08 et 09, CII-SR-039 à 044, CII-DT-010 à 012). La mise à jour des listes de codes du 15/11/2026 reste à suivre ([#20](https://github.com/ritoon/factur-x/issues/20)).

### Factur-X (`FacturX`)

- **Référence** : schematrons Factur-X 1.09 MINIMUM et BASIC WL (`Factur-X_1.09_MINIMUM.sch`, `Factur-X_1.09_BASICWL.sch`, FNFE-MPE / FeRD, 10/06/2026) ; XSLT de validation EXTENDED de Factur-X 1.09.2 (FeRD, ZUGFeRD 2.5.2).
- **Catalogue** : 229 règles (207 erreurs, 22 avertissements) :
  - identification du profil pour tous les profils : FX-PROFILE-01 à 03 et FX-SCH-A-000026 ;
  - MINIMUM et BASIC WL : règles EN 16931 que ces schematrons reprennent (champs obligatoires, totaux BR-CO-11 à 16 calculés depuis les montants d'en-tête, ventilation et catégories de TVA, BR-DEC), assertions structurelles FX-SCH-A-*, et éléments « not used » signalés en avertissement (FX-NOT-USED) ;
  - EXTENDED et EXTENDED-CTC-FR : 61 règles BR-FXEXT-* de l'XSLT 1.09.2, avec ses gravités (sous-types et regroupements de lignes, totaux avec tolérance, frais logistiques BG-X-42, frais pour compte de tiers BG-34, ventilation de TVA par catégorie, taux et motif d'exonération, attributs d'article, notes, immatriculations fiscales), plus BR-FXEXT-G-08, qui vient du schematron MINIMUM ;
  - deux ajouts propres au package : FX-DATE (une date au format 102 est un vrai jour du calendrier) et FX-MIN-CO-15 (avertissement : BR-CO-15 appliquée à MINIMUM, que le schematron officiel ne contrôle pas).
- **Profils** : BASIC, EN 16931, XRECHNUNG et PEPPOL ne reçoivent que l'identification du profil ; leurs règles métier sont celles d'EN 16931.
- **Limites** : les assertions de MINIMUM et BASIC WL qui demandent les listes ISO 3166, ISO 4217, ISO 6523, EAS, VATEX, UNTDID 4451 et 4461 ne sont pas implémentées (FX-SCH-A-000031, 000036, 000040, 000045, 000162, 000181, 000196 et une partie de 000023), ni celles que le schéma du profil impose déjà ou qui ne peuvent pas échouer (BR-CO-05, BR-CO-06, BR-AF-09, BR-AG-09, CII-SR-464, FX-SCH-A-000021). L'identifiant `urn:cen.eu:en16931:2026` est lu comme EN 16931:2017 ([#20](https://github.com/ritoon/factur-x/issues/20)).

### France (`France`)

- **Référence** : schematron « BR-FR-Flux2-Schematron-CII » **1.4.0.04** de la FNFE-MPE (dépôt fnfempe/France_RFE), bloquant au plus tard le 01/10/2026.
- **Catalogue** : 59 règles (29 BR-FR, 10 BR-FR-CO, 4 BR-FR-DEC, 13 BR-FR-MV, 3 BR-FR-BD), déclinées en 170 assertions, toutes en erreur : SIREN et SIRET et leur cohérence, adresses électroniques en schéma 0225 et 0224, mentions obligatoires (notes PMT, PMD, AAB), cadres de facturation BT-23, taux de TVA, codes de pièces jointes, formats décimaux, factures multi-vendeurs et à double sens. S'y ajoutent les 3 contrôles des profils admis, qui ne viennent d'aucun schematron : FR-PROFILE-01 (MINIMUM, erreur), FR-PROFILE-02 (BASIC, avertissement), FR-PROFILE-03 (BASIC WL, erreur avec `RejectBasicWL`).
- **Profils** : le schematron vise EN 16931 et EXTENDED-CTC-FR ; le package l'applique quel que soit le profil, l'appelant décidant quand les règles françaises s'appliquent (`France`, ou `Auto` pour un vendeur en France). Les assertions qui portent sur des éléments du seul jeu EXTENDED (variantes EXT-FR-FE-*, BR-FR-MV-*, BR-FR-BD-*) ne se déclenchent jamais sur une facture EN 16931.
- **Limites** : le schematron compte 171 assertions. BR-FR-DEC-01_BT-111 n'est pas au catalogue : dans la référence, BR-FR-DEC-01_BT-110 a le même contexte et passe avant elle, si bien qu'elle ne se déclenche jamais ; le package fait de même. BR-FR-30 vise un chemin que le schéma CII ne définit pas et ne peut se déclencher que sur un document invalide au schéma ; elle est implémentée telle qu'écrite. L'obligation de l'option pour la TVA sur les débits (BT-8 = 5) ne se contrôle pas : la facture ne dit pas si le fournisseur a opté.

### Allemagne (`Germany`, `GermanyProfile`)

- **Référence** : schematron XRechnung **3.0.2** de KoSIT (`XRechnung-CII-validation.sch`, motifs cii-pattern, cii-extension-pattern et cii-cvd-pattern, variables de `common.sch`).
- **Catalogue** : 52 assertions (40 erreurs, 11 avertissements, 1 information) :
  - 37 de la CIUS (BR-DE-*, BR-DE-TMP-32, BR-TMP-*), appliquées à toute facture ;
  - 7 de l'extension (BR-DEX-*), appliquées quand BT-24 est l'identifiant de l'extension XRechnung ;
  - 8 des données de véhicules utilitaires (BR-DE-CVD-*, BR-TMP-CVD-01), appliquées quand BT-24 est l'identifiant CVD.
  
  `GermanyProfile` ajoute DE-PROFILE-01 (erreur) : MINIMUM et BASIC WL, que le BMF n'accepte pas comme factures électroniques.
- **Profils** : BR-DE s'applique d'office aux factures XRECHNUNG ; `Auto` ne l'applique pas à une facture ZUGFeRD, pour laquelle seul DE-PROFILE-01 est ajouté (vendeur en Allemagne).
- **Limites** : pas de contrôle du format ni de la clé de la Leitweg-ID (BR-DE-15 exige seulement BT-10), ni du format de l'adresse en schéma 0246 ([#17](https://github.com/ritoon/factur-x/issues/17)) ; pas de XSD CII D16B ([#18](https://github.com/ritoon/factur-x/issues/18)) ; parité avec KoSIT et Mustang mesurée en local, pas en CI ([#19](https://github.com/ritoon/factur-x/issues/19)). Le schematron est reproduit tel qu'écrit, y compris ses particularités (BR-DE-16 comparé à la chaîne entière, listes de codes étendues qui laissent passer un `schemeID` vide, BR-TMP-3 qui compare les quantités de base comme des chaînes).

### Peppol BIS Billing 3.0 (`Peppol`)

- **Référence** : schematron Peppol BIS Billing 3.0 pour CII, `PEPPOL-EN16931-CII.sch`, version **3.0.21**, inchangé dans le correctif 3.0.22 (OpenPEPPOL/peppol-bis-invoice-3).
- **Catalogue** : 90 assertions (73 erreurs, 17 avertissements) :
  - 25 règles PEPPOL-EN16931-R* : processus métier BT-23 et identifiant BT-24, référence acheteur ou de commande, adresses électroniques, notes, remises et charges, totaux de TVA dans la devise de comptabilité, périodes et montants de ligne, quantités de base ;
  - 17 contrôles d'identifiants selon leur schéma ICD (PEPPOL-COMMON-R*) : GLN, identifiants norvégiens, danois, belges, italiens, suédois, australiens et néerlandais ;
  - 41 règles nationales de Norvège (NO-R, 2), du Danemark (DK-R, 13), d'Italie (IT-R, 4), de Suède (SE-R, 13) et des Pays-Bas (NL-R, 9), appliquées selon le pays du vendeur, et de l'acheteur pour certaines ;
  - 7 listes de codes et formats restreints (PEPPOL-EN16931-CL*, P0100, F001).
- **Profils** : appliqué d'office quand BT-24 est `urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:billing:3.0` (profil `invoice.ProfilePeppol`, contrôlé contre le XSD EN 16931), sinon seulement sur demande (`validate.Peppol`, `facturx validate -peppol`). Jamais par `Auto` : la plupart des factures Factur-X et ZUGFeRD valides n'ont ni BT-23 Peppol, ni adresse électronique, ni référence acheteur.
- **Limites** : **CII seulement**. Les échanges Peppol se font surtout en UBL, qui n'est pas encore fusionné (voir [section 5](#5-en-cours-non-fusionné)). Le schematron est reproduit tel qu'écrit, y compris là où il vise l'UBL : l'identifiant de TVA est cherché avec le `schemeID` `VAT` de l'UBL (en CII, c'est donc l'adresse du vendeur qui décide des règles norvégiennes et italiennes, et NO-R-001, SE-R-001, SE-R-002 ne voient pas un identifiant `VA`) ; PEPPOL-EN16931-P0100 vise `ram:ExchangedDocument`, absent d'une facture CII ; DK-R-007 cherche le mandat de prélèvement sous le moyen de paiement.

### Chorus Pro (`ChorusPro`)

- **Référence** : spécifications externes Chorus Pro, annexe EDI **V4.23** (règles G1.05, G2.06, G2.07, G2.16 à G2.19, G2.29, G3.01, G3.03, G3.04, S2.04, S2.13), annexe des messages d'erreur V3.02, dossier Chorus Pro des spécifications externes DGFiP v3.1 (numéro de facture de 20 caractères au plus en B2G après la réforme).
- **Catalogue** : 8 contrôles en erreur, CPRO-01 à CPRO-08 : SIRET de la structure publique (BT-46 en schéma 0009, ou BT-47 de 14 caractères en schéma 0002 ou sans schéma) avec clé de Luhn, code service BT-10 et numéro d'engagement BT-13 (ou référence du marché BT-12) selon `PublicBuyer`, longueurs et caractères admis, type 751 refusé, numéro de facture. Chaque message donne le code de rejet Chorus Pro qu'il anticipe.
- **Profils** : tous ; jamais appliqué d'office, rien dans le XML ne disant que l'acheteur est public.
- **Limites** : aucun schematron officiel ne couvre ces contrôles. Ce que Chorus Pro vérifie dans son annuaire (existence du SIRET et du code service, structure active) ne se contrôle pas hors ligne.

### Conteneur PDF (PDF-01 à PDF-40)

- **Référence** : spécification Factur-X 1.08 et 1.09 (nom de fichier, XMP `fx`, § 5.3 et § 6.2.2 pour l'`/AFRelationship`), ISO 19005-3 (PDF/A-3) et ISO 19005-4 (PDF/A-4).
- **Catalogue** : 40 contrôles (30 erreurs, 10 avertissements) :
  - identification PDF/A : PDF/A-3 (A, B, U) ou PDF/A-4 (F, E) déclaré (PDF-04, PDF-05), `pdfaid:rev` (PDF-29), version PDF cohérente avec la partie déclarée (PDF-30) ;
  - pièce jointe de la facture : présente et lisible (PDF-09), nom de fichier (PDF-10, PDF-11), unique (PDF-28), `/AFRelationship` présente et admise (PDF-12, PDF-13), dans le `/AF` du catalogue (PDF-15), type MIME, `/ModDate`, `/F` et `/UF` (PDF-16 à PDF-20) ;
  - `/AFRelationship` selon le profil et le pays : PDF-14 (avertissement : `Data` pour MINIMUM et BASIC WL, `Alternative` ou `Source` au-delà, `Data` admis aussi quand les règles françaises s'appliquent) et PDF-40 (erreur : `Alternative` seule quand les règles allemandes s'appliquent) ;
  - XMP : présent et lisible (PDF-02, PDF-03), schéma Factur-X, ZUGFeRD 2.0 ou 1.0, type de document, nom de fichier et niveau de conformité cohérents avec le XML (PDF-21 à PDF-24, PDF-26, PDF-27), schéma d'extension PDF/A (PDF-25) ;
  - prérequis PDF/A vérifiables sans rendu : chiffrement (PDF-01), output intent et profil ICC (PDF-06, PDF-07), `/ID` (PDF-08), polices incorporées (PDF-31, avertissement), JavaScript, actions interdites et `/AA` (PDF-32 à PDF-34), cohérence entre `/Info` et le XMP (PDF-35), autres pièces jointes avec `/AFRelationship`, type MIME et présence dans un `/AF` (PDF-36, PDF-37, PDF-39), filtre LZW (PDF-38).
- **Limites** : ce n'est pas un validateur PDF/A comme veraPDF. Les espaces de couleur, la transparence, les programmes de police et le contenu des pages ne sont pas analysés ; une police non incorporée n'est qu'un avertissement, faute de savoir si elle affiche du texte visible ; les images en ligne du contenu ne sont pas contrôlées pour LZW ; PDF-35 n'est pas appliqué à PDF/A-4 ; PDF-39 ne trouve pas les associations faites dans le contenu des pages. Un PDF chiffré est signalé (PDF-01), pas déchiffré. `CheckContainer`, qui ne reçoit pas d'options, n'applique PDF-40 qu'à XRECHNUNG ; `Check` l'applique aussi avec `Germany`, `GermanyProfile` ou `Auto` pour un vendeur en Allemagne. Le choix entre rejet explicite, validation complète ou conversion PDF/A reste ouvert ([#8](https://github.com/ritoon/factur-x/issues/8)).

## 4. Ce qui n'est pas validé

| Sujet | État dans `main` | Issue |
|---|---|---|
| Syntaxe UBL 2.1 (socle FR, XRechnung UBL, Peppol) | Non lue : seule la syntaxe CII est traitée | [#11](https://github.com/ritoon/factur-x/issues/11), voir [section 5](#5-en-cours-non-fusionné) |
| XML ZUGFeRD 1.0 (`CrossIndustryDocument`) | XMP reconnu et contrôlé, XML extrait mais ni lu ni validé : `validate` renvoie une seule erreur de syntaxe (CII) | [#13](https://github.com/ritoon/factur-x/issues/13) |
| XSD CII D16B pour XRECHNUNG, XSD FNFE pour EXTENDED-CTC-FR | Contrôlés contre les XSD Factur-X EN 16931 et EXTENDED | [#18](https://github.com/ritoon/factur-x/issues/18) |
| Leitweg-ID et adressage GEBA | Présence exigée (BR-DE-15), format et clé non contrôlés | [#17](https://github.com/ritoon/factur-x/issues/17) |
| Conformité PDF/A complète | Prérequis vérifiables sans rendu seulement | [#8](https://github.com/ritoon/factur-x/issues/8) |
| Parité avec KoSIT et Mustang en CI | Mesurée en local sur le corpus et la suite KoSIT (section 6), pas en CI | [#19](https://github.com/ritoon/factur-x/issues/19) |
| EN 16931:2026, prochaine version Factur-X, listes de codes du 15/11/2026 | Suivi, rien à implémenter tant que les textes ne sont pas publiés ou intégrés | [#20](https://github.com/ritoon/factur-x/issues/20) |
| Annuaire Chorus Pro, plateformes agréées, cycle de vie CDAR, e-reporting | Hors ligne ou hors périmètre | — |

Les règles sont réécrites, pas interprétées : une nouvelle version d'un artefact officiel demande une mise à jour du code. Le catalogue EN 16931, les listes de codes et les tables de schéma sont régénérés par `go generate` ; les règles Factur-X, BR-FR, BR-DE et Peppol sont écrites à la main, et les tests vérifient l'alignement.

## 5. En cours, non fusionné

Rien de ce qui suit n'est dans `main` : ces jeux ne sont **pas** validés par la version actuelle.

- **Syntaxe UBL 2.1** : lecture, écriture et validation EN 16931 des factures et avoirs UBL, [PR #34](https://github.com/ritoon/factur-x/pull/34) ouverte (issue [#11](https://github.com/ritoon/factur-x/issues/11)).
- **Suites de la PR #34**, en préparation : validation contre les XSD UBL 2.1, et règles BR-FR et BR-DE propres à la syntaxe UBL. Avec elles, les règles Peppol pourront porter sur la syntaxe des échanges Peppol.

Cette page sera mise à jour à leur fusion.

## 6. Tests sur les artefacts officiels

`go test ./...` n'a besoin que du dépôt. La CI l'exécute avec `-race` sur Go 1.24 et sur la dernière version, après `gofmt` et `go vet`, et fait tourner 30 secondes de fuzzing sur le lecteur PDF, le codec Flate, le lecteur XML et la lecture de BT-24. Les artefacts officiels ne sont pas dans le dépôt : les tests qui s'en servent s'activent par des variables d'environnement et ne tournent pas en CI ([#19](https://github.com/ritoon/factur-x/issues/19)).

### Ce que chaque variable active

| Variable | Contenu | Tests | Ce qu'ils garantissent |
|---|---|---|---|
| `FX_CORPUS` | Clone complet de [ZUGFeRD/corpus](https://github.com/ZUGFeRD/corpus) | `TestCorpus`, `TestCheckContainerCorpus` (racine) | Chaque PDF du corpus s'ouvre et son XML de facture s'extrait, sauf ceux du dossier `unstructured` (PDF sans pièce jointe), qui doivent être signalés sans facture (`ErrNoInvoice`, PDF-09). Les constats du conteneur sont journalisés par règle, pas vérifiés |
| | | `TestCorpusParity` (EN 16931) | Les 26 XML CII valides de `XML-Rechnung/CII` n'ont que les erreurs que signale le validateur de référence : BR-CL-25 sur 2 fichiers (schéma d'adresse 9958 absent de la liste EAS 1.3.17), CII-SR-465 sur les 4 XRECHNUNG (gravité de la configuration KoSIT) |
| | | `TestCorpus` (schéma) | Chaque XML CII du corpus est valide contre le XSD 1.09.2 de son profil, sauf 7 exemples ZUGFeRD 2.0 et 2.1 plus anciens que les schémas actuels, listés avec leur raison ; l'échantillon `fail` XRechnung 722825203 doit toujours être rejeté |
| | | `TestCorpus` (Factur-X) | Aucune erreur des règles de profil, sauf une exception connue (`Facture_UE_BASICWL.xml`, exemple FNFE de 2017 sans date de livraison : BR-IC-11 et BR-IC-12) |
| | | `TestCorpus` (BR-DE) | Les factures du corpus qui se déclarent XRechnung 3.0 (BT-24) n'ont aucune erreur BR-DE, sauf l'échantillon `fail`, qui doit donner exactement BR-DE-18 ; toute règle signalée est au catalogue |
| | | `TestCorpus` (BR-FR) | Pas de panique, toute règle signalée est au catalogue. Pas de verdict attendu : les exemples du corpus ne sont pas des factures de la réforme française |
| | | `TestCorpusRoundTrip` (`cii`) | Tout XML CII se lit ; ZUGFeRD 1.0 est refusé explicitement ; la réécriture dans le profil puis la relecture redonnent le même modèle, une deuxième écriture est identique à la première ; sans perte signalée, l'arbre complet du document d'origine se retrouve dans le XML réécrit, dans son profil et en EXTENDED. Avec `FX_XSD`, chaque XML écrit est vérifié contre les XSD d'origine |
| | | `TestDifferentialFiles`, `FuzzParse` (`internal/xmltree`) | Le lecteur XML accepte les mêmes documents qu'`encoding/xml` et donne le même arbre. Avec le corpus, ce paquet prend environ 8 minutes |
| `FX_CORPUS_XML` | XML extraits des PDF valides du corpus : `ZUGFeRDv1/correct`, `ZUGFeRDv2/correct` et `XML-Rechnung/FX` (125 fichiers), à la même place relative, avec l'extension `.xml` | `TestCorpusXML` (EN 16931), et les tests ci-dessus qui lisent aussi ce dossier | Les 104 XML CII extraits n'ont que les erreurs attendues (BR-CL-25, CII-SR-465, BR-CL-11, CII-DT-031 sur 15 fichiers), toutes signalées aussi par l'XSLT CEN 1.3.17. `TestCorpus` (racine) compare chaque XML extrait au fichier de même nom dans ce dossier, octet pour octet aux fins de ligne près : la comparaison ne vaut référence que si le dossier a été produit par un autre outil |
| `FX_KOSIT` | Clone de [itplr-kosit/xrechnung-testsuite](https://github.com/itplr-kosit/xrechnung-testsuite) | `TestKoSIT` (BR-DE) | Toutes les factures CII de la suite de tests KoSIT passent les règles BR-DE sans erreur |
| `FX_PEPPOL` | Clone de [OpenPEPPOL/peppol-bis-invoice-3](https://github.com/OpenPEPPOL/peppol-bis-invoice-3), 3.0.21 ou suivante | `TestOfficial` (Peppol) | Les tests unitaires CII officiels (`rules/unit-CII-*`) donnent le résultat attendu par le schematron ; les trois assertions qu'ils ne couvrent pas (PEPPOL-COMMON-R040, R041, R056-2) le sont par les tests du package |
| `FX_XSD` | XSD Factur-X 1.09.2, un dossier par profil | `cii` | Le XML écrit par `cii.Marshal` est valide contre les XSD d'origine |
| `FX_XSD_DIR` | Paquets XSD FeRD ZUGFeRD 2.5.2 et FNFE-MPE 1.09 | `internal/schema/gen` | Les tables de schéma régénérées sont identiques à celles du dépôt |

Le dossier `FX_CORPUS_XML` ne doit pas contenir les XML extraits des PDF des dossiers `fail` : ils sont faits pour échouer, et les tests qui lisent ce dossier attendent des factures valides.

### Résultats du 17 novembre 2026

Mesurés sur `main` (`e569630`), avec ZUGFeRD/corpus au commit `84f8d8f` (10/11/2026, clone complet), la suite KoSIT publiée le 31/08/2026 et le dépôt Peppol en 3.0.22. Tous les tests passent.

| Test | Résultat |
|---|---|
| Extraction (racine) | 151 PDF : 150 extraits, 1 PDF `unstructured` signalé sans facture ; 125 XML identiques à ceux de `FX_CORPUS_XML` (produit ici avec `facturx extract` : la comparaison vérifie la stabilité de l'extraction, pas une référence externe) |
| Conteneur (racine) | 151 PDF lus, une pièce jointe dans les 150 attendus. Constats les plus fréquents, journalisés : PDF-06 (65 fichiers), PDF-35 (61), PDF-11 (59), PDF-14 (40), PDF-40 (7) |
| Parité EN 16931 | 26/26 XML CII avec exactement les erreurs de la référence |
| EN 16931 sur les XML extraits | 104 XML CII, aucune erreur inattendue |
| Schéma | 147 XML CII : 139 valides contre le XSD de leur profil, 7 exceptions connues, l'échantillon `fail` rejeté |
| Factur-X | 147 XML CII : aucune erreur, hors l'exception connue |
| BR-DE, corpus | 147 XML CII, dont 6 qui se déclarent XRechnung 3.0 : aucune erreur, hors l'échantillon `fail` (BR-DE-18) |
| BR-DE, suite KoSIT | 41 factures CII, aucune erreur |
| Peppol | 87 jeux, 351 tests, résultat attendu sur tous |
| Aller-retour `cii` | 147 XML lus (19 ZUGFeRD 1.0 refusés) ; 136 réécrits avec tout leur arbre dans leur profil, 145 en EXTENDED ; les 2 autres portent des données qu'aucun profil Factur-X n'admet, ce que `Marshal` signale |

Pour reproduire :

```bash
export FX_CORPUS=/chemin/vers/corpus FX_CORPUS_XML=/chemin/vers/corpus-xml
export FX_KOSIT=/chemin/vers/xrechnung-testsuite FX_PEPPOL=/chemin/vers/peppol-bis-invoice-3
go test -count=1 -run 'Corpus|KoSIT|Official' . ./cii ./internal/schema ./internal/rules/...
```

## 7. Identifiants propres au package

Ces identifiants ne viennent d'aucun artefact officiel ; les autres reprennent ceux des schematrons, avec leurs messages.

| Identifiants | Jeu | Rôle |
|---|---|---|
| XSD-* | `Schema` | Contrôles du schéma compilé |
| FX-PROFILE-01 à 03, FX-DATE, FX-MIN-CO-15, FX-NOT-USED | `FacturX` | Identification du profil, dates réelles, BR-CO-15 en MINIMUM, éléments « not used » |
| FR-PROFILE-01 à 03 | `France` | Profils admis par la réforme |
| DE-PROFILE-01 | `GermanyProfile` | Profils acceptés par le BMF |
| CPRO-01 à 08 | `ChorusPro` | Rejets Chorus Pro anticipés |
| PDF-01 à PDF-40 | conteneur | Contrôles du PDF hybride |
