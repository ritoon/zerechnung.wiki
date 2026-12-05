> État au 21 novembre 2026. Cette page recense, pays par pays, les normes et obligations de facturation électronique en Europe : celles qui sont obsolètes, celles qui sont en vigueur et celles en cours de mise en place, avec leurs dates et un lien vers le texte ou la page officielle de référence. Elle couvre les 27 États membres de l'UE, les trois autres pays de l'EEE (Islande, Liechtenstein, Norvège), la Suisse, le Royaume-Uni, les Balkans occidentaux, la Turquie, l'Ukraine et la Moldavie. Ce que ZeRechnung valide aujourd'hui est sur [[Ce que valide ZeRechnung|Ce-que-valide-ZeRechnung]], les exigences détaillées de la France, de l'Allemagne, du Royaume-Uni et des Pays-Bas sur [[Grille de la norme|Grille-de-la-norme]].

## Sommaire

1. [Lire cette page](#1-lire-cette-page)
2. [Le cadre européen](#2-le-cadre-européen)
3. [Vue d'ensemble](#3-vue-densemble)
4. [Calendrier des prochaines échéances](#4-calendrier-des-prochaines-échéances)
5. [Europe de l'Ouest](#5-europe-de-louest)
6. [Europe du Sud](#6-europe-du-sud)
7. [Europe centrale et orientale](#7-europe-centrale-et-orientale)
8. [Europe du Nord](#8-europe-du-nord)
9. [Irlande et Royaume-Uni](#9-irlande-et-royaume-uni)
10. [Balkans occidentaux, Turquie, Ukraine et Moldavie](#10-balkans-occidentaux-turquie-ukraine-et-moldavie)
11. [Ce que cela implique pour ZeRechnung](#11-ce-que-cela-implique-pour-zerechnung)
12. [Points ouverts](#12-points-ouverts)
13. [Méthode et sources](#13-méthode-et-sources)

## 1. Lire cette page

**Périmètre.** B2G : factures adressées au secteur public. B2B : factures entre entreprises. B2C : factures aux particuliers. E-reporting : transmission à l'administration des données de facture, de paiement ou de livres comptables, à côté de la facture elle-même.

**Statuts.**

| Statut | Sens |
|---|---|
| obsolète | remplacé, retiré ou plus accepté |
| en vigueur | applicable au 21/11/2026 |
| en cours de mise en place | adopté, pas encore applicable ou applicable par phases |
| en cours d'adoption | projet de loi ou de décret déposé, pas encore voté |
| annoncé | décision du gouvernement, consultation ou étude, sans texte adopté |

**Dates.** Au format jj/mm/aaaa. Quand une obligation a été reportée, le tableau donne la date retenue aujourd'hui et la note en dessous rappelle les dates précédentes.

**Références.** Le lien renvoie de préférence à la source officielle : journal officiel ou texte de loi, administration fiscale, plateforme publique, organisme de normalisation, autorité Peppol. Quand aucune source officielle n'a pu être lue (plusieurs sites refusent les accès automatisés), le lien renvoie à une source secondaire (cabinet, éditeur ou presse spécialisée), signalée par la mention « (secondaire) ». Les fiches « eInvoicing in … » de la Commission européenne servent de complément ; certaines contiennent des informations dépassées.

En gras, la version ou le dispositif principal en vigueur.

## 2. Le cadre européen

La directive 2014/55/UE impose depuis 2019 à tous les acheteurs publics de l'UE et de l'EEE de recevoir les factures conformes à la norme EN 16931, en UBL 2.1 ou en CII. Elle ne fixe ni le B2B ni l'émission par les fournisseurs : chaque pays a ajouté ses propres obligations, d'où la diversité des formats ci-dessous. Le paquet ViDA de 2025 laisse désormais chaque État imposer la facture électronique B2B sans demander de dérogation, et rendra la facture électronique et la déclaration numérique obligatoires pour les échanges intra-UE au 01/07/2030.

| Texte ou norme | Objet | Statut | Dates | Référence |
|---|---|---|---|---|
| Directive 2014/55/UE | B2G : les acheteurs publics doivent recevoir et traiter les factures conformes à EN 16931 | en vigueur ; révision en préparation | adoptée le 16/04/2014 ; transposition au 27/11/2018 ; réception obligatoire le 18/04/2019, le 18/04/2020 pour les entités infra-centrales | [EUR-Lex, directive 2014/55/UE](https://eur-lex.europa.eu/eli/dir/2014/55/oj) |
| Décision d'exécution (UE) 2017/1870 | publie la référence d'EN 16931-1:2017 et la liste des syntaxes : UBL 2.1 et UN/CEFACT CII D16B | en vigueur | 16/10/2017 | [EUR-Lex, décision 2017/1870](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32017D1870) |
| EN 16931-1:2017 et amendement A1:2019 | modèle sémantique de la facture électronique | remplacée par l'édition 2026 au CEN ; reste la référence légale pendant la transition | 2017 ; A1 en 2019 | [EVS, historique des éditions](https://www.evs.ee/en/evs-en-16931-1-2026) |
| **EN 16931-1:2026** | nouvelle édition, adaptée à ViDA, non rétrocompatible | approuvée ; durée de transition pas encore publiée par la Commission | texte définitif le 18/03/2026 ; disponible depuis mai 2026 | [Commission, annonce du 30/03/2026](https://ec.europa.eu/newsroom/digital/items/930407/en) ; [Commission, normes et spécifications](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108661/European+Standard+and+Specifications) |
| CEN/TS 16931-3-2 (liaison UBL, ISO/IEC 19845) et CEN/TS 16931-3-3 (liaison CII d'UN/CEFACT) | correspondance entre le modèle sémantique et chaque syntaxe ; les éditions 2020 visaient UBL 2.1 et CII D16B, les titres et résumés des éditions 2026 n'indiquent plus de version | éditions 2020 retirées ; éditions **2026** en vigueur | 17/08/2026 | [EVS, CEN/TS 16931-3-2:2026](https://www.evs.ee/et/cen-ts-16931-3-2-2026) ; [EVS, CEN/TS 16931-3-3:2026](https://www.evs.ee/en/cen-ts-16931-3-3-2026) |
| Artefacts de validation EN 16931 (schematrons CEN) | validation en UBL et en CII | 1.3.17 en vigueur | 1.3.16 le 13/04/2026 ; **1.3.17** le 12/10/2026 | [ConnectingEurope/eInvoicing-EN16931](https://github.com/ConnectingEurope/eInvoicing-EN16931/releases) |
| **Peppol BIS Billing 3.0** | CIUS Peppol d'EN 16931, en UBL (et CII) | en vigueur | 3.0.21 publiée le 20/05/2026, obligatoire depuis le 17/08/2026 ; 3.0.22 publiée le 04/11/2026 ; 3.1.0, avec Self-Billing 3.1.0, publiée le 23/11/2026, obligatoire au 22/02/2027 (règles de cardinalité, identifiants luxembourgeois, règles slovaques) | [Peppol, BIS Billing 3.0](https://docs.peppol.eu/poacc/billing/3.0/) ; [notes de version](https://docs.peppol.eu/poacc/billing/3.0/release-notes/) ; [OpenPEPPOL/peppol-bis-invoice-3](https://github.com/OpenPEPPOL/peppol-bis-invoice-3/releases) |
| Peppol PINT EU | architecture internationale de Peppol, sans écart sémantique avec BIS 3.0 | en vigueur, en parallèle de BIS 3.0 | 1.1.1, obligatoire depuis le 07/09/2026 | [Peppol, PINT EU](https://docs.peppol.eu/poac/eu/pint-eu/specialized-release-notes/) |
| **Directive (UE) 2025/516 (ViDA)** | modifie la directive TVA 2006/112/CE | en vigueur ; application échelonnée | adoptée le 11/03/2025 ; publiée le 25/03/2025 ; en vigueur le 14/04/2025 ; voir le calendrier ci-dessous | [EUR-Lex, directive 2025/516](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=OJ:L_202500516) ; [Commission, VAT in the Digital Age](https://taxation-customs.ec.europa.eu/taxation/vat/vat-digital-age-vida_en) |
| Révision de la directive 2014/55/UE | harmonisation et alignement sur ViDA | en préparation ; pas encore de proposition | consultation publique du 18/03 au 10/06/2026 | [Commission, consultation](https://single-market-economy.ec.europa.eu/news/commission-launches-public-consultation-revision-einvoicing-directive-2026-03-18_en) |

Les étapes de ViDA qui touchent la facture :

| Date | Étape |
|---|---|
| 14/04/2025 | Un État membre peut imposer la facture électronique domestique sans dérogation de l'article 395 ni accord du destinataire. |
| 01/01/2027 | Application de l'article 2 (transposition au 31/12/2026). |
| 01/07/2028 | Plateformes et enregistrement TVA unique (article 3). |
| 01/07/2030 | Déclaration numérique quasi en temps réel des opérations intra-UE ; la facture électronique EN 16931 devient la règle, émise sous dix jours ; fin de l'état récapitulatif ; cadre commun pour les déclarations domestiques. |
| 01/01/2035 | Les systèmes nationaux existant au 01/01/2024 doivent s'aligner sur le modèle commun. |

## 3. Vue d'ensemble

Une ligne par pays. « Émission » : les fournisseurs doivent envoyer des factures électroniques. « Réception » : seuls les destinataires sont tenus de les accepter. Un tiret signifie qu'aucune obligation n'existe ni n'est annoncée.

### Union européenne

| Pays | B2G | B2B | E-reporting | Formats principaux | Prochaine échéance |
|---|---|---|---|---|---|
| [Allemagne](#allemagne-de) | émission depuis 2020 (Fédération) | réception depuis 2025 ; émission en 2027 et 2028 | annoncé, sans date | XRechnung, ZUGFeRD | 01/01/2027 |
| [Autriche](#autriche-at) | émission depuis 2014 (Fédération) | — | — | ebInterface, Peppol BIS | ebInterface 7.0, sans date |
| [Belgique](#belgique-be) | émission depuis 2022-2023 | depuis le 01/01/2026 | 01/01/2028 (en cours d'adoption) | Peppol BIS | 01/01/2028 |
| [Bulgarie](#bulgarie-bg) | réception depuis 2019 | 01/07/2028 (en cours d'adoption) | SAF-T depuis 2026 | EN 16931 (UBL, CII) | vote du projet de loi |
| [Chypre](#chypre-cy) | réception ; émission à l'étude | — | — | EN 16931, Peppol BIS | 01/07/2030 (ViDA) |
| [Croatie](#croatie-hr) | émission depuis 2019 | depuis le 01/01/2026 | depuis 2026 | CIUS croate (UBL) | 01/01/2027 |
| [Danemark](#danemark-dk) | émission depuis 2005 | volontaire | — | OIOUBL 2.1, Peppol BIS | 01/03/2027 |
| [Espagne](#espagne-es) | émission depuis 2015 | 06/10/2027 et 06/10/2028 | SII depuis 2017 | Facturae, UBL, CII | 01/01/2027 (VERI\*FACTU, report annoncé) |
| [Estonie](#estonie-ee) | émission depuis 2019 | à la demande de l'acheteur depuis 2025 | 2027 | EN 16931, e-arve | 01/01/2027 |
| [Finlande](#finlande-fi) | émission depuis 2019 | à la demande de l'acheteur depuis 2020 | — | Finvoice, TEAPPSXML, Peppol BIS | — |
| [France](#france-fr) | émission depuis 2017-2020 | réception depuis le 01/09/2026 ; émission en 2026 et 2027 | 2026 et 2027 | Factur-X, UBL, CII | 01/09/2027 |
| [Grèce](#grèce-gr) | émission depuis 2023 | depuis 2026, en deux phases | myDATA depuis 2020-2021 | Peppol BIS (B2G) ; EN 16931 et règles de Peppol BIS (B2B), émises par des prestataires certifiés | 01/02/2027 |
| [Hongrie](#hongrie-hu) | réception depuis 2019 | — | en temps réel depuis 2018 | Online Számla 3.0 | — |
| [Irlande](#irlande-ie) | réception depuis 2019 | 01/11/2028 | 01/11/2028 | EN 16931, Peppol | 01/11/2028 |
| [Italie](#italie-it) | émission depuis 2014-2015 | depuis 2019 | SDI ; caisses enregistreuses | FatturaPA | 11/01/2027 |
| [Lettonie](#lettonie-lv) | émission depuis 2025 | 01/01/2028 | B2G depuis 2026 ; B2B en 2028 | Peppol BIS | 01/01/2028 |
| [Lituanie](#lituanie-lt) | émission depuis 2017 | — | i.SAF depuis 2016 | Peppol BIS | — |
| [Luxembourg](#luxembourg-lu) | émission depuis 2022-2023 | 2028 et 2029 (en cours d'adoption) | — | Peppol BIS, XRechnung | 01/01/2028 |
| [Malte](#malte-mt) | réception | — | — | EN 16931 | 01/07/2030 (ViDA) |
| [Pays-Bas](#pays-bas-nl) | émission depuis 2017 (État) | 01/07/2030 (annoncé) | 2030 et 2031 (annoncé) | NLCIUS, Peppol BIS | 16/12/2026 (fin de la consultation) |
| [Pologne](#pologne-pl) | via le KSeF depuis 2026 | depuis 2026 (KSeF) | JPK | FA(3), Peppol BIS (PEF) | 01/01/2027 |
| [Portugal](#portugal-pt) | grandes entreprises depuis 2021 ; PME en 2027 ou 2028 | — | mensuel depuis 2023 | CIUS-PT | 24/11/2026 (vote du budget 2027) |
| [Roumanie](#roumanie-ro) | émission depuis 2022 | depuis 2024 ; B2C depuis 2025 | e-Transport, SAF-T | CIUS-RO (UBL, CII) | — |
| [Slovaquie](#slovaquie-sk) | réception ; émission en 2027 | 01/01/2027 | 01/01/2027 | Peppol BIS | 01/01/2027 |
| [Slovénie](#slovénie-si) | émission depuis 2015 | 01/01/2028 | — | e-SLOG 2.0, Peppol BIS | 01/01/2028 |
| [Suède](#suède-se) | émission depuis 2019 | à l'étude | à l'étude | Peppol BIS | 30/11/2027 (rapport) |
| [Tchéquie](#tchéquie-cz) | réception | — | recettes B2C en 2027 | ISDOC | 01/01/2027 |

### Hors Union européenne

| Pays | B2G | B2B | E-reporting | Formats principaux | Prochaine échéance |
|---|---|---|---|---|---|
| [Albanie](#albanie-al) | depuis 2021 | depuis 2021 | fiscalisation | UBL, CII | — |
| [Bosnie-Herzégovine](#bosnie-herzégovine-ba) | Fédération : d'ici 2030 environ | Fédération : d'ici 2030 environ | fiscalisation | EN 16931 (Fédération) | vers août 2027 |
| [Islande](#islande-is) | émission depuis 2020 | — | — | TS 236 (Peppol BIS) | — |
| [Liechtenstein](#liechtenstein-li) | réception | — | — | EN 16931 | — |
| [Macédoine du Nord](#macédoine-du-nord-mk) | 01/10/2027 (annoncé) | 01/04/2027 (annoncé) | — | e-Faktura | 01/04/2027 |
| [Moldavie](#moldavie-md) | depuis 2021 | contribuables listés par le SFS ; pas d'obligation générale | — | e-Factura | — |
| [Monténégro](#monténégro-me) | annoncé, sans loi | fiscalisation depuis 2021 | fiscalisation | — | — |
| [Norvège](#norvège-no) | émission depuis 2019 | émission en 2027 ; réception en 2030 | — | EHF (Peppol BIS) | 01/01/2027 |
| [Royaume-Uni](#royaume-uni-gb) | réception depuis 2019 | 01/04/2029 | — | Peppol, norme à choisir | printemps 2027 (loi) |
| [Serbie](#serbie-rs) | depuis 2022 | depuis 2023 | TVA pré-remplie en 2027 | UBL 2.1 (CIUS serbe) | 01/01/2027 |
| [Suisse](#suisse-ch) | émission depuis 2016 (Confédération, au-delà de CHF 5 000) | — | — | QR-facture, eBill | — |
| [Turquie](#turquie-tr) | e-Fatura reçue par les administrations depuis 2019 (sources secondaires) | e-Fatura depuis 2010, selon le chiffre d'affaires | e-Arşiv | UBL-TR | 01/01/2027 |
| [Ukraine](#ukraine-ua) | aucune obligation | factures fiscales de TVA électroniques, enregistrées depuis 2015 | SAF-T UA sur demande | XML national | — |

## 4. Calendrier des prochaines échéances

Les dates marquées « projet » dépendent d'un texte pas encore adopté.

| Date | Pays | Échéance |
|---|---|---|
| 24/11/2026 | Portugal | vote du budget 2027, qui reporterait l'obligation B2G des PME, la tolérance des PDF et le SAF-T de comptabilité |
| 06/12/2026 | Slovénie | publication attendue du règlement d'application de la loi ZIERDED |
| 16/12/2026 | Pays-Bas | fin de la consultation sur la facture B2B obligatoire |
| 31/12/2026 | Pologne | fin des tolérances du KSeF |
| décembre 2026 | Belgique | arrêt de Mercurius |
| 01/01/2027 | Allemagne | émission B2B obligatoire au-delà de 800 000 € de chiffre d'affaires |
| 01/01/2027 | Pologne | KSeF pour les entreprises qui facturent au plus 10 000 PLN par mois |
| 01/01/2027 | Slovaquie | eFaktura : facture B2B et B2G en Peppol, avec e-reporting |
| 01/01/2027 | Norvège | émission B2B obligatoire vers les acheteurs inscrits dans ELMA |
| 01/01/2027 | Croatie | émission par les non-assujettis à la TVA |
| 01/01/2027 | Espagne | VERI\*FACTU pour les sociétés (report à octobre 2028 annoncé) |
| 01/01/2027 | Estonie | déclaration de TVA fondée sur les données |
| 01/01/2027 | Serbie | déclaration de TVA pré-remplie |
| 01/01/2027 | Tchéquie | EET 2.0, déclaration des recettes B2C |
| 01/01/2027 | Turquie | e-Arşiv pour tous les montants chez les petits contribuables |
| 01/01/2027 | Irlande | Revenue devient l'autorité Peppol |
| 11/01/2027 | Italie | spécifications FatturaPA 1.10 (XSD 1.2.4) utilisables |
| 01/02/2027 | Grèce | fin de la transition de la phase 2 |
| 22/02/2027 | Réseau Peppol | release 3.1.0 de Peppol BIS Billing et Self-Billing obligatoire |
| 01/03/2027 | Danemark | inscription par défaut des entreprises dans Nemhandel |
| 01/04/2027 | Macédoine du Nord | obligation pour les assujettis à la TVA (projet) |
| printemps 2027 | Royaume-Uni | loi de finances et consultation technique |
| printemps 2027 | Allemagne | version finale de XRechnung 4.0 attendue |
| 01/07/2027 | Espagne | VERI\*FACTU pour les autres contribuables (report à octobre 2028 annoncé) |
| 31/07/2027 | Allemagne | XRechnung 3.0.x garantie au moins jusqu'à cette date |
| 01/09/2027 | France | émission et e-reporting pour les PME et les micro-entreprises |
| 01/10/2027 | Serbie | bons de livraison électroniques en B2B |
| 06/10/2027 | Espagne | facture B2B pour les entreprises de plus de 8 M€ de chiffre d'affaires |
| 31/12/2027 | Italie | fin de la dérogation de l'UE pour la facture B2B |
| 01/01/2028 | Allemagne | émission B2B obligatoire pour toutes les entreprises |
| 01/01/2028 | Lettonie | facture B2B et déclaration au VID |
| 01/01/2028 | Slovénie | facture B2B obligatoire |
| 01/01/2028 | Belgique | e-reporting quasi en temps réel (projet) |
| 01/01/2028 | Luxembourg | réception B2B obligatoire (projet) |
| 01/01/2028 | Macédoine du Nord | obligation pour tous (projet) |
| 01/07/2028 | Bulgarie | facture B2B et B2G (projet) |
| 01/07/2028 | Luxembourg | émission B2B pour les grandes entreprises (projet) |
| 06/10/2028 | Espagne | facture B2B pour les autres entreprises |
| 01/11/2028 | Irlande | phase 1 : grandes entreprises, réception pour toutes |
| 01/01/2029 | Luxembourg | émission B2B pour les autres entreprises (projet) |
| 01/04/2029 | Royaume-Uni | facture électronique obligatoire entre personnes immatriculées à la TVA |
| 01/11/2029 | Irlande | phase 2 : entreprises qui commercent dans l'UE |
| 2029 | Danemark | fin prévue d'OIOUBL 2.1 |
| 01/01/2030 | Norvège | réception obligatoire ; EHF et Peppol BIS seuls admis |
| 01/07/2030 | Union européenne | ViDA : facture électronique et déclaration numérique intra-UE |
| 01/07/2030 | Pays-Bas | facture B2B obligatoire (annoncé) |
| 01/07/2031 | Pays-Bas | déclaration numérique domestique (annoncé) |
| 01/01/2035 | Union européenne | alignement des systèmes nationaux sur ViDA |

## 5. Europe de l'Ouest

### France (FR)

B2G sur Chorus Pro depuis 2017. Réforme B2B en vigueur depuis le 01/09/2026 : échanges par plateformes agréées, en UBL, CII ou Factur-X, et e-reporting des autres opérations.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| **Chorus Pro** (ordonnance 2014-697) | B2G | en vigueur ; plateforme du secteur public depuis septembre 2026 | réception par l'État et les collectivités au 01/01/2017 ; émission obligatoire au 01/01/2017 (grandes entreprises et personnes publiques), 01/01/2018 (ETI), 01/01/2019 (PME), 01/01/2020 (micro-entreprises) | [Légifrance, ordonnance 2014-697](https://www.legifrance.gouv.fr/eli/ordonnance/2014/6/26/FCPX1413059R/jo/texte) ; [collectivites-locales.gouv.fr](https://www.collectivites-locales.gouv.fr/commande-publique/facturation-electronique) ; [impots.gouv.fr, Chorus Pro reste la plateforme du secteur public](https://www.impots.gouv.fr/actualite/chorus-pro-restera-la-plateforme-de-reference-pour-la-facturation-electronique-du-secteur) |
| **Réforme B2B** (art. 289 bis du CGI), par plateformes agréées (PA) | B2B domestique | en vigueur pour la réception et pour les grandes entreprises et ETI ; en cours de mise en place pour les PME | réception par toutes les entreprises le 01/09/2026 ; émission le 01/09/2026 (grandes entreprises, ETI) et le 01/09/2027 (PME, micro-entreprises) | [impots.gouv.fr, calendrier](https://impots.gouv.fr/professionnel/questions/partir-de-quand-suis-je-concerne-par-la-reforme-de-la-facturation) ; [service-public.gouv.fr, 02/09/2026](https://entreprendre.service-public.gouv.fr/actualites/A18953) ; [LF 2024, art. 91](https://www.legifrance.gouv.fr/jorf/article_jo/JORFARTI000048727444) |
| **E-reporting** (art. 290 et 290 A du CGI) : B2C, opérations internationales, paiements des prestations de services | e-reporting | en vigueur pour les grandes entreprises et ETI ; en cours de mise en place pour les PME | 01/09/2026 et 01/09/2027, comme l'émission | [impots.gouv.fr, facturation électronique](https://www.impots.gouv.fr/actualite/facturation-electronique) ; [LF 2026, art. 123](https://www.legifrance.gouv.fr/eli/loi/2026/2/19/CPPX2524517L/jo/article_123) |
| Formats et profils que les PA doivent traiter : UBL et CII aux profils EN16931 et EXTENDED-CTC-FR, Factur-X (art. 41 septies C de l'annexe IV du CGI) | B2B | en vigueur | rédaction issue de l'arrêté du 27/07/2026, en vigueur le 29/07/2026 | [Légifrance, arrêté du 27/07/2026](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000054499535) ; [décret 2026-677](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000054499487) |
| **Factur-X 1.09.2** (= ZUGFeRD 2.5.2) | B2B, B2G | en vigueur | publiée le 04/08/2026, applicable le 01/09/2026 | [FNFE-MPE, Factur-X](https://fnfe-mpe.org/factur-x/factur-x_en/) |
| Schematrons BR-FR de la FNFE (France_RFE 1.4.0.04) | B2B | en vigueur ; bloquants depuis le 01/10/2026 | 04/09/2026 | [fnfempe/France_RFE](https://github.com/fnfempe/France_RFE) |
| Portail public de facturation (PPF) comme plateforme d'échange | B2B | abandonné | abandon annoncé en octobre 2024 ; seuls l'annuaire central et la collecte des données restent publics | [CE, eInvoicing in France](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108885/eInvoicing+in+France) |

- Calendrier reporté deux fois : 2023-2025 dans la LF 2020, puis 2024-2026 dans la [LFR 2022 (art. 26)](https://www.legifrance.gouv.fr/jorf/article_jo/JORFARTI000046186698), enfin 2026-2027 dans la LF 2024. Le report supplémentaire possible par décret n'a pas été utilisé, et la date du 01/09/2026 a été tenue. La [LF 2026](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000053508155) élargit l'e-reporting sans changer les dates.
- Sanctions relevées par la LF 2026 : 50 € par facture non électronique (plafond 15 000 € par an), 500 € par e-reporting manquant ([service-public.gouv.fr](https://entreprendre.service-public.gouv.fr/actualites/A18802)).
- Le détail des règles françaises appliquées par ZeRechnung est sur [[Grille de la norme|Grille-de-la-norme]] (section FR). ZeRechnung lit, écrit et valide aussi les rapports d'e-reporting et les statuts du cycle de vie (messages CDAR D22B, règles BR-FR-CDV de France_RFE), voir la [section 11](#11-ce-que-cela-implique-pour-zerechnung).
- Guide d'utilisation en français, avec des exemples : [[Facturer en France|Facturer-en-France]].

### Belgique (BE)

Facture électronique B2B obligatoire depuis le 01/01/2026 en Peppol BIS Billing 3.0. Un e-reporting quasi en temps réel est prévu pour 2028.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Facture électronique des marchés publics (loi du 07/04/2019, AR du 09/03/2022) | B2G | en vigueur | réception le 01/04/2019 ; émission le 01/11/2022 (au-dessus du seuil européen), le 01/04/2023 (de 30 000 € au seuil), le 01/10/2023 (moins de 30 000 €) ; exemption jusqu'à 3 000 € | [AR du 09/03/2022 (copie du Moniteur)](https://assets.vlaanderen.be/image/upload/v1664970920/KB_e-invoicing_van_9_maart_2022_ty3q3w.pdf) |
| Mercurius, plateforme fédérale de réception | B2G | en vigueur ; fin annoncée en décembre 2026 | nouveau contrat-cadre attribué le 19/06/2026 | [UVCW](https://www.uvcw.be/marches-publics/actus/art-10280) ; [be.brussels, transition](https://be.brussels/en/about-region/structure-and-organisations/administrations-and-institutions-region/paradigm/mercurius-service-transition-information-fidus-users) |
| Hermes, conversion Peppol vers PDF par e-mail | B2B, B2G | obsolète | envoi et réception arrêtés le 31/12/2025 ; archives consultables jusqu'au 31/03/2026 | [Banqup](https://www.banqup.com/fr-be/resources/blog/belgium-retires-the-hermes-platform-why-your-e-invoicing-strategy-must-change-before-2026) (secondaire) |
| **Peppol BIS Billing 3.0** obligatoire (loi du 06/02/2024, AR du 08/07/2025) | B2B domestique | en vigueur | 01/01/2026 ; tolérance jusqu'au 31/03/2026 (30/06/2026 pour l'autofacturation) ; amendes de 1 500 € à 5 000 € | [efacture.belgium.be](https://efacture.belgium.be/fr/article/les-factures-electroniques-structurees-entre-entreprises-sont-obligatoires-depuis-2026) ; [fin de la tolérance](https://efacture.belgium.be/fr/news/fin-de-la-periode-de-tolerance-pour-le-facturation) ; [Chambre, projet de loi 55 3743](https://www.dekamer.be/FLWB/PDF/55/3743/55K3743001.pdf) |
| E-reporting quasi en temps réel (modèle Peppol à cinq coins) | e-reporting B2B | en cours d'adoption | projet déposé à la Chambre le 27/10/2026 ; entrée en vigueur visée au 01/01/2028 | [Sovos](https://sovos.com/regulatory-updates/global-vat/belgium-e-reporting-bill-advances-to-parliament/) (secondaire) |

- Un autre réseau ou un autre format EN 16931 n'est permis qu'avec l'accord des deux parties.

### Pays-Bas (NL)

B2G obligatoire en NLCIUS (SI-UBL 2.0) ou Peppol BIS Billing 3.0. La facture B2B obligatoire est annoncée pour le 01/07/2030, en consultation jusqu'au 16/12/2026.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| SI-UBL 1.0, 1.1 et 1.2 | B2G | obsolète | facultatif sur Peppol au 01/07/2022 ; refusé par l'administration centrale depuis le 01/01/2023 | [peppolautoriteit-nl/validation](https://github.com/peppolautoriteit-nl/validation) |
| **NLCIUS** : SI-UBL 2.0.3.13 (UBL), NLCIUS-CII 1.0.3.13, extension G-rekening 1.0.2.13 | B2G ; B2B volontaire | en vigueur | artefacts publiés le 21/05/2026, en vigueur au 17/08/2026 | [peppolautoriteit-nl/validation](https://github.com/peppolautoriteit-nl/validation) |
| Peppol BIS Billing 3.0 | B2G ; B2B volontaire | en vigueur | — | [Ondernemersplein, facture électronique à l'État](https://ondernemersplein.overheid.nl/wetten-en-regels/een-e-factuur-versturen-naar-de-overheid/) |
| Facture électronique à l'État ; réception par tous les acheteurs publics | B2G | en vigueur | fournisseurs de l'administration centrale depuis le 01/01/2017 ; réception par tous les acheteurs publics depuis le 18/04/2019 | [RVO](https://www.rvo.nl/onderwerpen/kenniscentrum-e-procurement/digitaal-zakendoen-voor-rijksoverheden) ; [Stb. 2018, 216](https://zoek.officielebekendmakingen.nl/stb-2018-216.pdf) |
| Facture B2B obligatoire et déclaration numérique | B2B, e-reporting | annoncé ; en consultation | décision du gouvernement le 11/09/2026 : facture et déclaration intra-UE le 01/07/2030, déclaration domestique le 01/07/2031 ; consultation du 18/11 au 16/12/2026 | [Rijksoverheid, 11/09/2026](https://www.rijksoverheid.nl/actueel/nieuws/2026/09/11/kabinet-kiest-voor-invoering-e-facturatie-en-rapportage-voor-bedrijven) ; [consultation](https://www.internetconsultatie.nl/efactuur/b1) |

- Les entreprises en franchise (KOR, jusqu'à 20 000 €) seraient exemptées. Le texte ne dit pas encore si Peppol sera imposé.
- ZeRechnung applique les règles NLCIUS en CII et en UBL : voir [[Grille de la norme|Grille-de-la-norme]] (section NL).
- Guide d'utilisation en néerlandais, avec des exemples : [[E-facturen in Nederland|E-facturen-in-Nederland]].

### Luxembourg (LU)

B2G obligatoire depuis 2022-2023, en Peppol BIS Billing 3.0 ou XRechnung. Le projet de loi n° 8815 prévoit la facture B2B en 2028-2029.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Facture électronique des marchés publics (loi du 16/05/2019, RGD du 13/12/2021) | B2G | en vigueur | réception le 18/04/2019 (18/04/2020 pour les pouvoirs sous-centraux) ; émission le 18/05/2022 (grandes entreprises), le 18/10/2022 (moyennes), le 18/03/2023 (petites) | [Guichet.lu](https://guichet.public.lu/fr/entreprises/gestion-juridique-comptabilite/marche-public-concession/facturation/transmission-facture-electronique-marche-public-contrat-concession.html) ; [Legilux, loi du 16/05/2019](https://legilux.public.lu/eli/etat/leg/loi/2019/05/16/a345/jo) |
| Peppol BIS Billing 3.0 ; XRechnung 3.0.1 (UBL ou CII) | B2G | en vigueur | — | [Guichet.lu](https://guichet.public.lu/fr/entreprises/gestion-juridique-comptabilite/marche-public-concession/facturation/transmission-facture-electronique-marche-public-contrat-concession.html) |
| XRechnung 2.2.0 et 2.3.1 | B2G | obsolète | refusées depuis le 01/10/2026 | [Guichet.lu](https://guichet.public.lu/fr/entreprises/gestion-juridique-comptabilite/marche-public-concession/facturation/transmission-facture-electronique-marche-public-contrat-concession.html) |
| Facture B2B obligatoire (projet de loi n° 8815) | B2B domestique | en cours d'adoption | déposé le 30/07/2026 ; réception le 01/01/2028 ; émission le 01/07/2028 (grandes entreprises) et le 01/01/2029 (les autres) | [Chambre des députés, dossier 8815](https://www.chd.lu/fr/dossier/8815) |

- L'avis du Conseil d'État n'était pas encore rendu au 23/10/2026 : les dates peuvent bouger. L'envoi par e-mail est interdit en B2G.

### Allemagne (DE)

B2G en XRechnung depuis 2020. Réception B2B obligatoire depuis le 01/01/2025 ; émission en 2027 au-delà de 800 000 € de chiffre d'affaires, pour toutes les entreprises en 2028.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| E-Rechnungsverordnung (ERechV, Fédération) | B2G fédéral | en vigueur | réception le 27/11/2018 (organes suprêmes), le 27/11/2019 (autres entités) ; émission par les fournisseurs le 27/11/2020 ; exemption jusqu'à 1 000 € | [ERechV](https://www.gesetze-im-internet.de/erechv/BJNR355500017.html) |
| OZG-RE, plateforme de réception de la Fédération | B2G fédéral | en vigueur | plateforme unique depuis septembre 2025 | [e-rechnung-bund.de](https://e-rechnung-bund.de/) |
| XRechnung 1.0 à 2.3.1 | B2G, B2B | obsolète | du 01/06/2017 au 31/01/2024 | [xeinkauf.de, versions](https://xeinkauf.de/xrechnung/versionen-und-bundles/) |
| **XRechnung 3.0.x** (3.0.2) | B2G, B2B | en vigueur | depuis le 01/02/2024, au moins jusqu'au 31/07/2027 | [xeinkauf.de, versions](https://xeinkauf.de/xrechnung/versionen-und-bundles/) |
| XRechnung 4.0 | B2G, B2B | annoncée | préversion le 15/09/2026 ; version finale attendue au printemps 2027 | [xeinkauf.de, versions](https://xeinkauf.de/xrechnung/versionen-und-bundles/) |
| ZUGFeRD 1.0 | B2B | obsolète | 25/06/2014 ; non conforme EN 16931, refusé par le BMF | [FeRD, archives des versions](https://www.ferd-net.de/standards/zugferd-versionsarchiv) |
| ZUGFeRD 2.0.1 à 2.5 | B2B, B2G | remplacées ; encore admises par le BMF | 2.0.1 le 15/10/2019 ; 2.3 le 18/09/2024 ; 2.5 (= Factur-X 1.09) le 10/06/2026 | [FeRD, archives des versions](https://www.ferd-net.de/standards/zugferd-versionsarchiv) |
| **ZUGFeRD 2.5.2** (= Factur-X 1.09.2) | B2B, B2G | en vigueur | 04/08/2026 | [FeRD, ZUGFeRD 2.5.2](https://www.ferd-net.de/en/downloads/publications/details/zugferd-252-english) |
| **Facture électronique B2B** (§ 14 UStG, Wachstumschancengesetz) | B2B domestique | réception en vigueur ; émission en cours de mise en place | réception le 01/01/2025 ; émission le 01/01/2027 (chiffre d'affaires > 800 000 €), le 01/01/2028 (toutes) | [BGBl. 2024 I n° 108](https://www.recht.bund.de/bgbl/1/2024/108/VO.html) ; [BMF, FAQ](https://www.bundesfinanzministerium.de/Content/DE/FAQ/e-rechnung.html) |
| Lettres du BMF du 15/10/2024, du 15/10/2025 et du 15/10/2026 | B2B | en vigueur | la lettre de 2026 prolonge plusieurs tolérances jusqu'au 30/06/2030 | [BMF, lettre du 15/10/2026](https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/Umsatzsteuer-Anwendungserlass/2026-10-15-obligatorische-elektronische-rechnung.pdf?__blob=publicationFile&v=2) |
| Système de déclaration (Meldesystem) | e-reporting | annoncé, sans date | — | [BMF, FAQ](https://www.bundesfinanzministerium.de/Content/DE/FAQ/e-rechnung.html) |

- Le BMF admet XRechnung et ZUGFeRD à partir de 2.0.1, sauf les profils MINIMUM et BASIC WL. Dans une facture hybride, le XML fait foi. Aucun report des dates de 2027 et 2028 n'a été annoncé.
- Les calendriers B2G propres aux Länder ne sont pas couverts ici.
- Guide d'utilisation en allemand, avec des exemples : [[E-Rechnungen in Deutschland|E-Rechnungen-in-Deutschland]].

### Autriche (AT)

B2G fédéral obligatoire depuis 2014, en ebInterface ou en UBL Peppol. Pas d'obligation B2B.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| E-Rechnung an den Bund : portail ERB, USP, Peppol | B2G fédéral | en vigueur | 01/01/2014 | [e-rechnung.gv.at](https://www.erechnung.gv.at/erb) ; [bases légales](https://www.erechnung.gv.at/erb/de_AT/legal) |
| ebInterface 3.0 et 3.02 | B2G, B2B | obsolète | refusées depuis janvier 2016 | [e-rechnung.gv.at, ebInterface](https://www.erechnung.gv.at/erb/de_AT/tec_formats_ebinterface) |
| ebInterface 4.0, 4.1 et 4.2 | B2G, B2B | obsolète | refusées depuis avril 2022 | [e-rechnung.gv.at, ebInterface](https://www.erechnung.gv.at/erb/de_AT/tec_formats_ebinterface) |
| **ebInterface 4.3, 5.0, 6.0 et 6.1** | B2G ; B2B volontaire | en vigueur | 6.1 recommandée | [e-rechnung.gv.at, ebInterface](https://www.erechnung.gv.at/erb/de_AT/tec_formats_ebinterface) |
| ebInterface 7.0, alignée sur EN 16931-1:2026 | B2G, B2B | en préparation | — | [WKO, procès-verbal du 02/09/2026](https://www.wko.at/oe/netzwerke/protokoll-ak-e-billing-20260902.pdf) |
| UBL 2.1, Peppol BIS Billing 3.0 | B2G | en vigueur | — | [e-rechnung.gv.at, UBL](https://www.erechnung.gv.at/erb/de_AT/tec_formats_ubl) |

- Aucun projet d'obligation B2B trouvé. La WKO évoque une future déclaration fiscale via Peppol, sans date.
- ebInterface 4.3 à 6.1 : ZeRechnung les lit, écrit la 6.1 et valide chaque document contre le XSD de sa version (paquet `ebinterface`) ; la 7.0 n'est pas encore publiée, et la transmission à e-Rechnung.gv.at reste au logiciel de l'appelant ([PR #181](https://github.com/ritoon/zerechnung/pull/181)).

### Suisse (CH)

Hors UE. Facture électronique exigée par l'administration fédérale au-delà de CHF 5 000 depuis 2016. Côté paiement, la QR-facture a remplacé les bulletins de versement ; elle n'est pas une facture EN 16931.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Facture électronique à l'administration fédérale | B2G fédéral | en vigueur | 01/01/2016, contrats au-delà de CHF 5 000 ; plus de PDF via un prestataire depuis le 30/06/2023 | [AFF, envoyer des e-factures](https://www.efv.admin.ch/de/e-rechnungen-zustellen) ; [AFF, émettre et recevoir](https://www.efv.admin.ch/de/elektronische-rechnungen-stellen-und-empfangen) |
| Bulletins de versement rouges et orange | paiement | obsolète | remplacés par la QR-facture le 01/10/2022 | [SIX, QR-facture](https://www.six-group.com/de/products-services/banking-services/payment-standardization/standards/qr-bill.html) |
| **QR-facture** (SIX) | paiement, B2B et B2C | en vigueur | depuis le 01/10/2022 ; guide 2.4 en vigueur le 14/11/2026, guide 2.3 valable jusqu'en novembre 2027 | [SIX, QR-facture](https://www.six-group.com/de/products-services/banking-services/payment-standardization/standards/qr-bill.html) |
| eBill (facture dans l'e-banking) | B2C, B2B | en vigueur | — | [eBill](https://www.ebill.ch/en/home/about/news/ebill-breaks-the-4-million-mark.html) |

- Les formats structurés (swissDIGIN, ZUGFeRD/Factur-X, Peppol BIS) sont volontaires. Aucune obligation B2B ni e-reporting annoncée.
- La QR-facture (Swiss Implementation Guidelines QR-bill 2.4 et 2.3 de SIX) : ZeRechnung construit le contenu du Swiss QR Code depuis la facture, le lit et le contrôle ligne par ligne, et produit le symbole avec la croix suisse (paquet `qrbill`) ; la mise en page de la section paiement et du récépissé reste au logiciel de l'appelant, et eBill est hors périmètre ([PR #172](https://github.com/ritoon/zerechnung/pull/172)).

### Liechtenstein (LI)

Membre de l'EEE : la directive 2014/55/UE s'applique, mais seule la réception est imposée.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Réception des factures EN 16931 (loi sur les marchés publics, art. 49b) | B2G, marchés au-dessus des seuils UE | en vigueur | article inséré par LGBl. 2017 n° 412 | [gesetze.li, ÖAWG](https://www.gesetze.li/konso/html/1998135000?version=13) ; [CE, eInvoicing in Liechtenstein](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108904/eInvoicing+in+Liechtenstein) |

- Pas de plateforme ni de Peppol : envoi par e-mail, en XML EN 16931 ou en PDF. Aucune obligation B2B.

## 6. Europe du Sud

### Italie (IT)

Plateforme centrale de dédouanement (SDI) et format national FatturaPA, obligatoires en B2G depuis 2014-2015 et en B2B et B2C depuis 2019, en vertu d'une dérogation de l'UE valable jusqu'au 31/12/2027.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| FatturaPA via le SDI (loi 244/2007) | B2G | en vigueur | 06/06/2014 pour les administrations centrales ; 31/03/2015 pour toutes les administrations | [FatturaPA, normes](https://www.fatturapa.gov.it/it/norme-e-regole/normativa/) |
| FatturaPA via le SDI, obligation générale (loi 205/2017, D.Lgs. 127/2015) | B2B, B2C | en vigueur | 01/01/2019 ; régime forfaitaire au 01/07/2022 (plus de 25 000 €) puis au 01/01/2024 (tous) ; dérogation UE jusqu'au 31/12/2027 | [Agenzia delle Entrate, textes](https://www.agenziaentrate.gov.it/portale/normativa-prassi-e-regole-tecniche-fatture-elettroniche) ; [EUR-Lex, décision 2024/3150](https://eur-lex.europa.eu/eli/dec_impl/2024/3150/oj/eng) |
| Spécifications techniques jusqu'à 1.9 ; XSD FatturaPA 1.2.2 | B2B, B2G | obsolète | XSD 1.2.2 valable jusqu'au 31/03/2025 ; spécifications 1.9 (XSD 1.2.3) au 01/04/2025, remplacées par 1.9.1 | [Agenzia delle Entrate, spécifications](https://www.agenziaentrate.gov.it/portale/fatturazione-elettronica-e-dati-fatture-transfrontaliere-new) |
| **Spécifications techniques 1.9.1** (XSD FatturaPA 1.2.3) | B2B, B2G | en vigueur | publiées le 31/03/2026 ; utilisables depuis le 15/05/2026 | [Agenzia delle Entrate, spécifications](https://www.agenziaentrate.gov.it/portale/fatturazione-elettronica-e-dati-fatture-transfrontaliere-new) |
| Spécifications techniques 1.10 (XSD FatturaPA 1.2.4) | B2B, B2G | annoncées | publiées le 20/11/2026 ; utilisables à partir du 11/01/2027 ; rétrocompatibles | [Agenzia delle Entrate, spécifications 1.10](https://www.agenziaentrate.gov.it/portale/specifiche-tecniche-versione-1.10-utilizzabili-dall-11-gennaio-2027) ; [FatturaPA, format](https://www.fatturapa.gov.it/it/norme-e-regole/documentazione-fattura-elettronica/formato-fatturapa/) |
| Factures EN 16931 (UBL, CII) selon la CIUS italienne, via le SDI (D.Lgs. 148/2018) | B2G, réception | en vigueur | 18/04/2019 (administrations centrales) ; 18/04/2020 (autres) ; règles techniques 2.7 à partir du 11/01/2027 | [Agenzia delle Entrate, provvedimento du 18/04/2019](https://www.agenziaentrate.gov.it/portale/web/guest/normativa-e-prassi/provvedimenti/2019/aprile-2019-provvedimenti/provvedimento-18042019-fatturazione-elettronica-europea) |
| Esterometro | e-reporting des opérations transfrontalières | obsolète | remplacé par le SDI le 01/07/2022 | [Agenzia delle Entrate, textes](https://www.agenziaentrate.gov.it/portale/normativa-prassi-e-regole-tecniche-fatture-elettroniche) |
| Corrispettivi telematici ; liaison entre terminaux de paiement et caisses | B2C, e-reporting | en vigueur | liaison obligatoire en 2026 | [Agenzia delle Entrate, collegamento POS-RT](https://www.agenziaentrate.gov.it/portale/collegamento-pos-rt) |

- La durée pendant laquelle les spécifications 1.9.1 resteront acceptées après le 11/01/2027 n'est pas publiée. Avec ViDA, une nouvelle dérogation de l'UE n'est en principe plus nécessaire après 2027.
- Guide d'utilisation en italien, avec des exemples : [[Fatturazione elettronica in Italia|Fatturazione-elettronica-in-Italia]].

### Espagne (ES)

B2G sur FACe en Facturae depuis 2015. Facture B2B obligatoire à partir du 06/10/2027 (loi « Crea y Crece »). Le logiciel de facturation certifié (VERI\*FACTU) est reporté.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| FACe, point d'entrée général (loi 25/2013) | B2G | en vigueur | 15/01/2015 ; exemption possible jusqu'à 5 000 € | [BOE, loi 25/2013](https://www.boe.es/buscar/act.php?id=BOE-A-2013-13722) ; [FACe](https://proveedores.face.gob.es/es) |
| **Facturae 3.2.2** (versions 3.2 et 3.2.1 antérieures) | B2G ; B2B (l'une des quatre syntaxes admises) | en vigueur | — | [Facturae, version 3.2](https://www.facturae.gob.es/formato/Paginas/version-3-2.aspx) |
| SII, tenue des livres de TVA en ligne | e-reporting | en vigueur | 01/07/2017 ; délai de quatre jours ouvrés | [AEAT, SII](https://sede.agenciatributaria.gob.es/Sede/iva/suministro-inmediato-informacion/informacion-general.html) |
| VERI\*FACTU, logiciels de facturation (RD 1007/2023) | B2B, B2C | reporté | prévu le 01/07/2025, puis en 2026 ; dates légales actuelles : 01/01/2027 (sociétés) et 01/07/2027 (autres), fixées par le RDL 15/2025 ; report à octobre 2028 annoncé le 05/10/2026, pas encore publié | [BOE, RD 1007/2023](https://www.boe.es/buscar/act.php?id=BOE-A-2023-24840) ; [BOE, RDL 15/2025](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2025-24446) ; [AEAT, VERI\*FACTU](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu.html) |
| TicketBAI (Álava, Gipuzkoa, Biscaye) | B2B, B2C | en vigueur | Álava en 2022 ; Gipuzkoa de 2022 à 2023 ; Biscaye de 2024 au 01/01/2026 | [Gipuzkoa, TicketBAI](https://www.gipuzkoa.eus/es/web/ogasuna/ticketbai) ; [Álava, TicketBAI](https://web.araba.eus/es/hacienda/ticketbai) |
| **Facture électronique B2B** (loi 18/2022 « Crea y Crece », RD 238/2026, arrêté HAC/1028/2026) | B2B ; déclaration des états de facture | en cours de mise en place | 06/10/2027 (chiffre d'affaires > 8 M€) ; 06/10/2028 (les autres) ; 06/10/2029 (états des personnes physiques) | [BOE, RD 238/2026](https://www.boe.es/eli/es/rd/2026/03/25/238) ; [AEAT, arrêté HAC/1028/2026](https://sede.agenciatributaria.gob.es/Sede/iva/novedades-iva/novedades-normativa-2026/orden-hac-1028-2026-2-electronica.html) ; [AEAT, solution publique](https://sede.agenciatributaria.gob.es/Sede/todas-noticias/2026/octubre/7/solucion-publica-facturacion-electronica.html) |

- Format B2B : modèle EN 16931 dans l'une des quatre syntaxes UBL, CII, EDIFACT ou Facturae (RD 238/2026, art. 7.1), sans version imposée. La solution publique et gratuite de l'AEAT utilise UBL ; Peppol est admis sur les plateformes privées. Les états de facture se déclarent sous quatre jours.
- Solution publique et copies fidèles que les plateformes privées lui envoient : UBL seul (annexe I de l'arrêté HAC/1028/2026). La référence est UBL 2.5, UBL 2.1 étant admis si le contenu minimal y est. Seul le document `Invoice` est accepté (types 380, 384, 388, 389 et 471), avec BT-24 `urn:cen.eu:en16931:2026#conformant#urn:aeat.es:spfe:1.0.0:extended`, une extension d'EN 16931:2026, et des éléments espagnols BT-ES et BG-ES (tiers émetteur, retenues, clé de régime de TVA, références de rectification, QR VERI\*FACTU). Les règles métier de l'AEAT (v0.1 du 19/11/2026) sont un brouillon sans codes d'erreur ni schematron, et le contrôle du NIF n'est pas publié.
- Entre plateformes privées, les factures portent une signature électronique avancée (art. 7.3), et les plateformes convertissent entre les quatre syntaxes (art. 7.2). Aucune correspondance officielle entre Facturae et EN 16931 n'est publiée.
- VERI\*FACTU et la facture B2B sont deux chantiers distincts ; le gouvernement veut les caler tous deux sur octobre 2028, ce qui suppose de modifier le RD 1007/2023.
- VERI\*FACTU (Orden HAC/1177/2024, spécifications de l'AEAT) : ZeRechnung écrit, lit et contrôle les registres de facturation, chaîne leurs empreintes, vérifie une chaîne reçue et construit et contrôle le QR code des factures (paquet `verifactu`) ; l'envoi des registres à l'AEAT reste au logiciel de facturation ([PR #180](https://github.com/ritoon/zerechnung/pull/180)).
- TicketBAI (Álava, Bizkaia, Gipuzkoa) : ZeRechnung écrit, lit, contrôle, signe et vérifie les fichiers TicketBAI 1.2.2, chaîne chaque fichier au précédent, et construit et contrôle le code TicketBAI et le QR code de la facture (paquet `ticketbai`) ; l'envoi aux diputaciones reste au logiciel de facturation ([PR #185](https://github.com/ritoon/zerechnung/pull/185)).
- Solution publique de l'AEAT : ZeRechnung lit et écrit en UBL 2.1 les éléments BT-ES et BG-ES de l'annexe I quand BT-24 déclare l'extension de l'AEAT ; l'UBL 2.5 et ses cargos pour compte de tiers, les règles métier de l'AEAT et le contrôle du NIF ne sont pas couverts ([PR #186](https://github.com/ritoon/zerechnung/pull/186)).
- Guide d'utilisation en espagnol, avec des exemples : [[Facturación electrónica en España|Facturación-electrónica-en-España]].

### Portugal (PT)

B2G en CIUS-PT, avec une dérogation pour les PME. Pas d'obligation B2B structurée, mais les factures sont communiquées chaque mois à l'administration et les PDF devront porter une signature qualifiée.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| CIUS-PT (UBL 2.1, version 2.1.1 du 26/02/2021) | B2G | en vigueur ; dérogation pour les PME | réception depuis avril 2019 ; grandes entreprises au 01/01/2021 ; PME dispensées jusqu'au 31/12/2026 (loi 73-A/2025), jusqu'au 31/12/2027 selon le budget 2027 | [eSPap, normes](https://www.espap.gov.pt/spfin/normas/Paginas/normas.aspx) ; [loi 73-A/2025](https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/legislacao/diplomas_legislativos/Documents/Lei-73-A-2025.pdf) ; [proposition de budget 2027](https://www.eo.gov.pt/politicaorcamental/OrcamentodeEstado/OE2027_doc01_Lei.pdf) |
| Factures PDF sans signature électronique qualifiée | B2B, B2C | transition | admises jusqu'au 31/12/2026 ; jusqu'au 31/12/2027 selon le budget 2027 | [loi 73-A/2025](https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/legislacao/diplomas_legislativos/Documents/Lei-73-A-2025.pdf) |
| Communication des factures à l'AT (e-fatura, SAF-T (PT) de facturation) | e-reporting mensuel | en vigueur | avant le 5 du mois suivant depuis le 01/01/2023 | [Portal das Finanças, FAQ](https://info.portaldasfinancas.gov.pt/pt/faturas/Pages/faqs-00978.aspx) |
| ATCUD et QR code (DL 28/2019, Portaria 195/2020) | toutes les factures | en vigueur | ATCUD obligatoire depuis le 01/01/2023 | [Portaria 195/2020](https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/legislacao/diplomas_legislativos/Documents/Portaria_195_2020.pdf) |
| SAF-T (PT) de comptabilité | e-reporting annuel | reporté | exercices 2027 (dépôt en 2028) ; exercices 2028 selon le budget 2027 | [loi 73-A/2025](https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/legislacao/diplomas_legislativos/Documents/Lei-73-A-2025.pdf) |

- Le budget 2027 doit être voté le 24/11/2026 : les reports à 2027 et 2028 ne sont encore que proposés.
- La CIUS-PT n'impose dans le XML ni l'ATCUD, ni le hash, ni le numéro de certificat du logiciel de facturation : elle les admet dans des notes structurées. ZeRechnung applique son schematron (jeu `Portugal`, voir la [section 11](#11-ce-que-cela-implique-pour-zerechnung)).
- L'ATCUD et le QR code (Portaria 195/2020, spécifications techniques de l'AT, version 1.1) : ZeRechnung les construit et les contrôle avec les paquets `atcud` et `qrcode`, sans les apposer sur le document ([PR #170](https://github.com/ritoon/zerechnung/pull/170)).

### Grèce (GR)

Déclaration des factures dans myDATA depuis 2020-2021. Facture électronique B2B obligatoire, émise par un prestataire certifié (ΥΠΑΗΕΣ) ou par l'application timologio de l'AADE, depuis le 02/03/2026 pour les grandes entreprises et le 02/11/2026 pour les autres. Son format est celui de la décision A.1017/2020 : EN 16931 et les règles métier de Peppol BIS.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| myDATA (livres électroniques de l'AADE) | e-reporting B2B, B2C | en vigueur | depuis 2020-2021 ; API 2.0.2 en septembre 2026 | [AADE, myDATA](https://www.aade.gr/mydata) |
| Facture électronique B2G (loi 4601/2019) : prestataires certifiés, Peppol BIS Billing 3.0 avec règles grecques | B2G | en vigueur | marchés lancés depuis le 12/09/2023 (plus de 2 500 € HT) ; autres dépenses publiques au 01/09/2025 | [Peppol, règles UBL](https://docs.peppol.eu/poacc/billing/3.0/rules/ubl-peppol/) ; [EY](https://www.ey.com/en_gr/technical/tax/tax-alerts/greece-e-invoicing-on-public-procurement-contracts-b2g-transactions) (secondaire) |
| **Facture électronique B2B** (loi 4308/2014, art. 14 et 15, remplacés par les art. 239 et 240 de la loi 5222/2025 ; décision A.1128/2025, modifiée par A.1044/2026 et A.1197/2026) | B2B domestique, exportations hors UE, dépenses B2G | phase 1 en vigueur ; phase 2 en période de transition | réception obligatoire le 02/03/2026 ; phase 1 (chiffre d'affaires 2023 > 1 M€) le 02/03/2026, transition jusqu'au 03/05/2026 ; phase 2 le 02/11/2026, transition jusqu'au 31/01/2027 | [ΦΕΚ Α' 134/2025](https://ia37rg02wpsa01.blob.core.windows.net/fek/01/2025/20250100134.pdf) (loi 5222/2025) ; [ΦΕΚ Β' 4937/2025](https://ia37rg02wpsa01.blob.core.windows.net/fek/02/2025/20250204937.pdf) (A.1128/2025) ; [ΦΕΚ Β' 880/2026](https://ia37rg02wpsa01.blob.core.windows.net/fek/02/2026/20260200880.pdf) (A.1044/2026) ; [ΦΕΚ Β' 5905/2026](https://ia37rg02wpsa01.blob.core.windows.net/fek/02/2026/20260205905.pdf) (A.1197/2026) ; [Taxheaven, A.1128/2025 consolidée](https://www.taxheaven.gr/circulars/51018/a-1128-2025) (secondaire) ; [EY, 02/10/2026](https://www.ey.com/el_gr/technical/tax/tax-alerts/nees-prothesmies-ilektroniki-timologisi-psifiaka-parastatika-diakinisis) (secondaire) |
| **Format de la facture B2B** (décision A.1017/2020) : EN 16931-1:2017 et règles métier de Peppol BIS Billing 3.0, sans syntaxe imposée ; numéro de facture BT-1 en six segments (ΑΦΜ de l'émetteur, date, établissement, type de document myDATA, série, numéro) ; champs nationaux (numéro ΓΕ.ΜΗ. en BT-30, adresse de livraison des produits, retenues et autres taxes) | B2B, hors marchés publics | en vigueur, sans abrogation trouvée | ΦΕΚ du 14/02/2020 | [ΦΕΚ Β' 457/2020](https://ia37rg02wpsa01.blob.core.windows.net/fek/02/2020/20200200457.pdf) |
| **Données des prestataires certifiés** (décision A.1112/2025, art. 7 et annexe B) : nom et site du prestataire, MARK, date et heure d'émission, identifiant UID (SHA-1 sur six champs), chaîne d'authentification (SHA-1 sur dix champs), QR code de type URL tiré de la réponse de myDATA ; numéro de licence sur la facture imprimée | factures émises par un prestataire certifié | en vigueur | ΦΕΚ du 01/08/2025 | [ΦΕΚ Β' 4206/2025](https://ia37rg02wpsa01.blob.core.windows.net/fek/02/2025/20250204206.pdf) |
| Bons de livraison numériques | B2B | en cours de mise en place | phase B au 01/01/2027 | [EY, 02/10/2026](https://www.ey.com/el_gr/technical/tax/tax-alerts/nees-prothesmies-ilektroniki-timologisi-psifiaka-parastatika-diakinisis) (secondaire) |

- Dates initiales : 02/02/2026 pour la phase 1, 01/10/2026 pour la phase 2. Des organisations professionnelles demandent un nouveau report de la phase 2, non accordé à ce jour.
- Les lois et décisions sont lues dans les ΦΕΚ du Journal officiel (Εθνικό Τυπογραφείο), que sert [search.et.gr](https://search.et.gr/). Le site de l'AADE, qui publie le schéma myDATA et les spécifications techniques des prestataires, refuse les accès automatisés.
- A.1017/2020 ne nomme pas de syntaxe et marque d'un astérisque, sans le définir, une vingtaine de champs (BT-1, BT-27, BT-31, BT-48, BG-15 pour une livraison de produits…) ; elle donne « 0 » comme code d'exonération en BT-151, ce que les codes d'EN 16931 n'admettent pas. Aucun texte de 2026 ne la cite : son application se déduit de l'article 14 de la loi 4308/2014, qui renvoie le format à une décision ministérielle « selon la norme européenne ».
- A.1112/2025 renvoie aux spécifications de l'AADE le séparateur, l'encodage et le format des champs de l'UID et de la chaîne d'authentification, et les détails du QR code. Le XML myDATA est la synthèse fiscale transmise à l'AADE, pas la facture remise à l'acheteur.
- ZeRechnung valide la facture B2B en UBL avec le jeu `Peppol` et ses règles grecques, quand BT-24 déclare Peppol BIS ; il ne calcule ni l'UID, ni la chaîne d'authentification, ni le QR code (voir la [section 11](#11-ce-que-cela-implique-pour-zerechnung), [PR #188](https://github.com/ritoon/zerechnung/pull/188)).

### Chypre (CY)

Seule la réception B2G est imposée, en Peppol BIS Billing 3.0. Une obligation d'émission par les fournisseurs du secteur public est à l'étude.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Réception des factures EN 16931 (loi du 26/06/2019 transposant la directive 2014/55/UE) ; Peppol BIS Billing 3.0, sans CIUS nationale | B2G | en vigueur | 18/04/2019 ; 18/04/2020 pour les entités infra-centrales | [CE, eInvoicing in Cyprus](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108880/eInvoicing+in+Cyprus) |
| Émission obligatoire par les fournisseurs (projet de loi modifiant la loi de 2019) | B2G | annoncé | consultation close le 28/03/2025 ; aucun texte adopté | [CE, eInvoicing in Cyprus](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108880/eInvoicing+in+Cyprus) ; [OEB, projet de loi](https://www.oeb.org.cy/en/bill-entitled-law-amending-the-law-on-the-issuance-of-electronic-invoices-in-the-context-of-public-procurement-of-2019/) (secondaire) |
| Facture électronique B2B | B2B | aucune obligation | ViDA : 01/07/2030 pour l'intra-UE | [CE, eInvoicing in Cyprus](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108880/eInvoicing+in+Cyprus) |

- Le ministère des Finances gère la réception ; la plateforme nationale est facultative pour les fournisseurs, qui peuvent passer par Peppol. Ni B2C ni déclaration en temps réel.

### Malte (MT)

Seule la réception B2G est imposée.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Electronic Invoicing in Public Procurement Regulations 2018 (LN 404/2018) ; Peppol BIS Billing 3.0, sans CIUS nationale | B2G, réception des factures EN 16931 | en vigueur | publiées le 30/11/2018 | [Legislation.mt, LN 404/2018](https://legislation.mt/eli/ln/2018/404/eng) ; [CE, eInvoicing in Malta](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108894/eInvoicing+in+Malta) |
| Facture électronique B2B | B2B | aucune obligation | ViDA : 01/07/2030 pour l'intra-UE | [CE, eInvoicing in Malta](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108894/eInvoicing+in+Malta) |

### Croatie (HR)

Fiscalisation 2.0 : facture électronique B2B obligatoire depuis le 01/01/2026, en UBL 2.1 selon une CIUS nationale, avec fiscalisation de l'émission et de la réception.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Facture électronique des marchés publics (NN 94/18), plateforme FINA | B2G | en vigueur | 01/07/2019 | [Porezna uprava, eRačun](https://porezna-uprava.gov.hr/hr/izdavanje-i-primanje-eracuna-i-fiskalizacija-eracuna-azurirano-30-01-2026/8047) |
| Fiskalizacija 1.0 (paiements en espèces) | B2C | obsolète | 2013 → 31/12/2025 | [Porezna uprava, B2C](https://porezna-uprava.gov.hr/hr/fiskalizacija-racuna-u-krajnjoj-potrosnji-b2c-poslovanje-azurirano-5-1-2026/8033) |
| **Fiskalizacija 2.0 / eRačun** (loi sur la fiscalisation, NN 89/25) | B2B domestique, B2G | en vigueur ; deuxième phase en 2027 | 01/01/2026 : les assujettis à la TVA émettent et reçoivent, les autres reçoivent ; 01/01/2027 : émission par les non-assujettis | [Porezna uprava, guide Fiskalizacija 2.0](https://porezna-uprava.gov.hr/hr/vodic-kroz-fiskalizaciju-2-0-8151/8151) ; [Porezna, eRačun](https://porezna.gov.hr/fiskalizacija/bezgotovinski-racuni/eracun) |
| eIzvještavanje | e-reporting (encaissements, livraisons sans eRačun, rejets) | en vigueur | 2026 | [Porezna, fiscalisation des factures](https://porezna.gov.hr/fiskalizacija/bezgotovinski-racuni/fiskalizacija-bezgotovinskih-racuna) |
| CIUS croate et extension (UBL 2.1, HRN EN 16931-1) | B2B, B2G | en vigueur | version 1.0 du 25/04/2025 ; version 1.8 du 12/03/2026 | [Porezna, spécification](https://porezna.gov.hr/fiskalizacija/api/dokumenti/196) |
| Schematron CIUS-HR et EXT-HR 2025 ; schémas « UBL2.1 eRačun » | B2B, B2G | en vigueur | schematron 1.0.0 du 13/03/2026 ; schémas du 15/04/2026 | [Porezna, schematron](https://porezna.gov.hr/fiskalizacija/api/dokumenti/197) ; [Porezna, schémas](https://porezna.gov.hr/fiskalizacija/api/dokumenti/198) |

- Identifiant BT-24 : `urn:cen.eu:en16931:2017#compliant#urn:mfin.gov.hr:cius-2025:1.0#conformant#urn:mfin.gov.hr:ext-2025:1.0`. Aucune syntaxe CII n'est documentée.
- ZeRechnung applique les règles du CIUS-HR et de son extension, en UBL (jeu `Croatia`, voir la [section 11](#11-ce-que-cela-implique-pour-zerechnung)) ; la fiscalisation et l'eIzvještavanje restent hors périmètre.

### Slovénie (SI)

B2G par l'UJP depuis 2015, en e-SLOG ou Peppol. Facture électronique B2B obligatoire au 01/01/2028 (loi ZIERDED).

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Factures à l'administration via l'UJP (portail, prestataires, Peppol) | B2G | en vigueur | 01/01/2015 | [gov.si, envoi des e-factures](https://www.gov.si/zbirke/storitve/posiljanje-eracunov/) |
| e-SLOG 1.6 et 1.6.1 | B2G, B2B | historique | 2014 et 2016 | [ePOS, e-SLOG](https://www.epos.si/eslog) |
| **e-SLOG 2.0** (conforme EN 16931) | B2G, B2B | en vigueur | documentation de la facture d'août 2020 ; mise à jour prévue pour EN 16931-1:2026 | [ePOS, e-SLOG](https://www.epos.si/eslog) |
| Facture électronique B2B (loi ZIERDED, Uradni list RS 85/2025, en vigueur le 06/12/2025 : e-SLOG ou syntaxes d'EN 16931, autre norme par contrat) | B2B | en cours de mise en place | 01/01/2028 ; règlement d'application dû le 06/12/2026, encore en projet au 04/12/2026 ; API de l'UJP au 01/04/2027 ; liste officielle des prestataires au 01/10/2027 | [ePOS, 15e forum national](https://www.epos.si/novice/na-15-srečanju-nacionalnega-foruma-za-e-račun-predstavljen-pravilnik-o-izvajanju-zakona-o-izmenjavi-elektronskih-računov-in-drugih-elektronskih-dokumentov) ; [PISRS, ZIERDED](https://pisrs.si/api/datoteke/integracije/393617324) |
| Règlement sur l'échange des factures électroniques par le point d'entrée unique de l'UJP (Uradni list RS 2010/2026) | B2G | adopté ; en vigueur le 08/12/2026 | publié le 23/11/2026 ; l'UJP reçoit e-SLOG et la norme européenne | [PISRS, Uradni list RS 2010/2026](https://pisrs.si/api/uradni-list/objava/u20262010.pdf) |

- e-SLOG 2.0 : ZeRechnung le lit, l'écrit et valide chaque facture contre le XSD de la GZS (paquet `eslog`), avec la correspondance EN 16931 de l'annexe A de sa documentation et ses extensions nationales ; la signature n'est pas vérifiée, et la transmission par l'UJP, les prestataires des e-routes ou Peppol reste hors du paquet ([PR #194](https://github.com/ritoon/zerechnung/pull/194)).
- Le règlement d'application du ZIERDED (art. 27) n'est pas publié au 04/12/2026 : le projet présenté au 15e Forum national e-račun (commentaires jusqu'au 15/11/2026) porte sur l'inscription des prestataires des e-routes, leurs protocoles (AS2, AS4, API), les contrôles du schéma et des règles métier et deux messages de réponse e-SLOG 2.0 (remise, contenu), que ZeRechnung ne prend pas encore en charge ([#135](https://github.com/ritoon/zerechnung/issues/135)). Il ne change pas les formats admis.

## 7. Europe centrale et orientale

### Pologne (PL)

Plateforme centrale de dédouanement (KSeF) avec un schéma XML national, FA(3), qui n'est pas une syntaxe EN 16931. Le B2G passe par la PEF, en Peppol.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| KSeF 1.0, facultatif | B2B, B2G | obsolète | 01/01/2022 ; arrêt le 01/02/2026 | [MF, étapes du KSeF](https://ksef.podatki.gov.pl/etapy-wdrozenia-ksef/) |
| Schéma FA(1) | B2B | obsolète | 01/01/2022 → 31/08/2023 | [MF, brochure FA(3)](https://ksef.podatki.gov.pl/media/0ivha0ua/broszura-informacyjna-dotyczaca-struktury-logicznej-fa-3.pdf) |
| Schéma FA(2) | B2B | obsolète | 01/09/2023 → 31/01/2026 | [MF, brochure FA(3)](https://ksef.podatki.gov.pl/media/0ivha0ua/broszura-informacyjna-dotyczaca-struktury-logicznej-fa-3.pdf) |
| Schéma **FA(3)** ; FA_RR(1) pour les factures VAT RR | B2B, B2G ; B2C facultatif | en vigueur | publié le 25/06/2025 ; seul schéma depuis le 01/02/2026 ; FA_RR(1) facultatif depuis le 01/04/2026 | [MF, structure FA(3)](https://ksef.podatki.gov.pl/informacje-ogolne-ksef-20/struktura-logiczna-fa-3/) |
| **KSeF 2.0** obligatoire (loi du 16/06/2023) | B2B, B2G | en vigueur ; dernière phase en cours de mise en place | réception pour tous le 01/02/2026 ; émission le 01/02/2026 (ventes 2024 > 200 M PLN TTC), le 01/04/2026 (les autres), le 01/01/2027 (au plus 10 000 PLN TTC de factures par mois) | [MF, bases légales et dates](https://ksef.podatki.gov.pl/informacje-ogolne-ksef-20/podstawy-prawne-oraz-kluczowe-terminy/) ; [MF, périmètre](https://ksef.podatki.gov.pl/informacje-ogolne-ksef-20/zakres-obowiazkowego-ksef/) |
| Sanctions du KSeF (art. 106ni) | B2B | report en cours d'adoption | 01/01/2027 selon la loi ; le projet voté par le Sejm le 06/11/2026 les repousse au 01/01/2028 (Sénat et Président à venir) | [Sejm, projet n° 3245](https://api.sejm.gov.pl/sejm/term10/processes/3245) |
| PEF, Peppol BIS Billing 3.0 | B2G | en vigueur, raccordée au KSeF | réception obligatoire par les acheteurs publics depuis le 18/04/2019 ; depuis 2026, la facture PEF n'a valeur de facture qu'une fois transmise au KSeF | [gov.pl, PEF](https://www.gov.pl/web/rozwoj-technologia/platforma-elektronicznego-fakturowania-dla-sfery-finansow-publicznych) |
| JPK_V7M/K (SAF-T) ; livres électroniques JPK_KR_PD, JPK_ST_KR, JPK_PKPIR, JPK_EWP | e-reporting | JPK_V7 en vigueur ; livres en cours de mise en place | livres tenus dès 2026 (premier envoi en 2027) pour les assujettis au JPK_V7M, dès 2027 pour les autres | [gov.pl, livres électroniques](https://www.gov.pl/web/kss/elektroniczne-ksiegi-i-ewidencje-podatkowe) |

- L'obligation était d'abord prévue au 01/07/2024 puis au 01/01/2025 ; la loi du 09/05/2024 l'a reportée, celle du 05/08/2025 a fixé le phasage actuel.
- Jusqu'au 31/12/2026, des factures hors KSeF restent tolérées tant qu'elles ne dépassent pas 10 000 PLN TTC par mois, ainsi que les tickets de caisse avec NIP jusqu'à 450 PLN. Ces tolérances tombent le 01/01/2027.
- FA(3) et FA_RR(1) : ZeRechnung les lit, les écrit et valide chaque facture contre le XSD de sa structure logique du ministère des Finances (paquet `ksef`), avec une correspondance EN 16931 propre au paquet, que le ministère ne publie pas ; une facture FA(3) reçoit aussi les 18 règles de contenu de la brochure FA(3) que ses données tranchent (KSF-03 à KSF-20), et les codes QR du KSeF (code I de vérification, code II des factures hors ligne) sont construits, lus et contrôlés ([PR #196](https://github.com/ritoon/zerechnung/pull/196), qui contient [PR #198](https://github.com/ritoon/zerechnung/pull/198) et [PR #197](https://github.com/ritoon/zerechnung/pull/197) ; [PR #202](https://github.com/ritoon/zerechnung/pull/202)). L'API du KSeF, le numéro KSeF qu'il attribue, ses contrôles à la réception, les règles de la brochure FA_RR(1) et le JPK restent hors du paquet.

### Tchéquie (CZ)

Pas d'obligation B2B. Le format national ISDOC reste le plus répandu entre entreprises.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| ISDOC 5.x à 6.0.1 | B2B, B2G | obsolète | 6.0.1 du 26/05/2014 | [ministère de l'Intérieur, archive ISDOC](https://archiv.mv.gov.cz/isdoc/clanek/aktualni-verze.aspx) |
| **ISDOC 6.0.2** | B2B, B2G, facultatif | en vigueur | version du 23/03/2022 | [isdoc.cz](https://isdoc.cz/) |
| EN 16931, sans CIUS nationale | B2G, réception | en vigueur | loi 134/2016 Sb. sur les marchés publics | [CE, eInvoicing in Czech Republic](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108881/eInvoicing%2Bin%2BCzech%2BRepublic) |
| EET 2.0 (loi 180/2026 Sb.) | B2C : déclaration des recettes encaissées sur place | en cours de mise en place | votée en 2026 ; obligations au 01/01/2027 | [MF, communiqué](https://mf.gov.cz/cs/ministerstvo/media/tiskove-zpravy/2026/snemovna-prehlasovala-senat-a-stvrdila-zavedeni-ee-65151) ; [Finanční správa](https://financnisprava.gov.cz/cs/financni-sprava/media-a-verejnost/tiskove-zpravy-gfr/tiskove-zpravy-2026/snemovna-schvalila-eet-2-0) |

- Aucun projet d'obligation B2B domestique trouvé ; le seul horizon est la déclaration intra-UE de ViDA au 01/07/2030.

### Slovaquie (SK)

Facture électronique B2B obligatoire au 01/01/2027, en Peppol BIS Billing 3.0 avec déclaration des données à l'administration (modèle à cinq coins).

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| IS EFA, plateforme centrale B2G (loi 215/2019 Z.z.) | B2G | remplacée le 01/01/2027 | loi applicable depuis le 01/08/2019 ; déploiement plusieurs fois reporté | [CE, eInvoicing in Slovakia](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eInvoicing+in+Slovakia) |
| **eFaktúra** (loi 385/2025 Z.z., modifiant la loi TVA) | B2B et B2G domestiques ; e-reporting | en cours de mise en place | publiée le 19/12/2025 ; phase volontaire en 2026 ; obligation le 01/01/2027 ; transfrontalier le 01/07/2030 | [Finančná správa, e-faktúra](https://www.financnasprava.sk/sk/podnikatelia/dane/dan-z-pridanej-hodnoty/e-faktura) ; [Slov-Lex, loi 385/2025](https://static.slov-lex.sk/static/SK/ZZ/2025/385/vyhlasene_znenie.html) |
| Peppol BIS Billing 3.0, transposition SK v1.13 | B2B, B2G | en cours de mise en place | v1.13 du 29/10/2026 ; obligatoire le 01/01/2027 | [Finančná správa, FAQ du 20/11/2026](https://www.financnasprava.sk/_img/pfsedit/Dokumenty_PFS/Zverejnovanie_dok/Aktualne/DPH/2026/2026.11.20_009_DPH_2026_IM_FAQ_eFakt.pdf) |
| SK Tax Data Document 1.0.0 | e-reporting | en cours de mise en place | version du 14/04/2026 ; déclaration sous cinq jours | [Peppol, TDD SK](https://docs.peppol.eu/tdd/sk/tdd-sk/) |
| Projet de loi n° 1454 (modification de la loi TVA) | B2B | en cours d'adoption | déposé le 27/08/2026 ; adoption attendue fin 2026 | [Finančná správa, FAQ du 20/11/2026](https://www.financnasprava.sk/_img/pfsedit/Dokumenty_PFS/Zverejnovanie_dok/Aktualne/DPH/2026/2026.11.20_009_DPH_2026_IM_FAQ_eFakt.pdf) |

- Aucun report du 01/01/2027 n'a été annoncé. Le projet n° 1454 supprimerait la déclaration côté acheteur et accorderait une tolérance sur les sanctions jusqu'au 31/03/2027 ou au 30/06/2027 selon les versions.
- L'autorité Peppol est la direction des finances (Finančné riaditeľstvo SR).
- La transposition 1.13 n'a ni schematron ni identifiants de règle ; la FAQ du 20/11/2026 étend ses exigences aux autofactures (389) et avoirs d'autofacturation (261) de Peppol BIS Self-Billing 3.0.
- ZeRechnung applique les exigences slovaques au-delà de Peppol BIS, en UBL comme en CII (jeu `Slovakia`, ajouté par `Auto` pour un vendeur établi en Slovaquie, voir la [section 11](#11-ce-que-cela-implique-pour-zerechnung)), autofactures et avoirs d'autofacturation de Peppol BIS Self-Billing compris ; le jeu `Peppol` y ajoute, depuis la release 3.1.0, les avertissements SK-R-001 à SK-R-007 de la facture domestique. Le TDD SK est laissé aux points d'accès.

### Hongrie (HU)

Déclaration en temps réel de toutes les factures (RTIR, Online Számla) depuis 2018. Pas encore d'obligation de facture électronique B2B générale.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Online Számla 1.0 et 1.1 | e-reporting des factures B2B (TVA ≥ 100 000 HUF) | obsolète | 01/07/2018 → 31/03/2020 | [NAV, 2018](https://nav.gov.hu/sajtoszoba/hirek/A_reszvetel_kotelezo_20180608) |
| Online Számla 2.0 | e-reporting de toutes les factures domestiques | obsolète | 01/04/2020 → 31/03/2021 ; seuil supprimé le 01/07/2020 | [NAV, 2021](https://nav.gov.hu/print/sajtoszoba/hirek/Partnersegben_az_adoz20210429) |
| **Online Számla 3.0** | e-reporting B2B, B2C (depuis le 04/01/2021), export | en vigueur | applicable le 01/01/2021 ; seul schéma depuis le 01/04/2021 | [NAV, annonce 3.0](https://nav.gov.hu/sajtoszoba/hirek/Online_Szamla__indulha20201002) ; [nav-gov-hu/Online-Invoice](https://github.com/nav-gov-hu/Online-Invoice) |
| EN 16931, sans CIUS nationale | B2G, réception | en vigueur | depuis le 01/11/2019 | [CE, eInvoicing in Hungary](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eInvoicing+in+Hungary) |
| Facture électronique de l'énergie | B2B : électricité et gaz des clients non résidentiels | en vigueur | 01/07/2025 | [KPMG](https://kpmg.com/hu/en/home/insights/2025/01/taxalert-2025-01-20.html) (secondaire) |
| eÁFA, déclaration de TVA pré-remplie | e-reporting | en vigueur, facultative | obligation proposée par la NAV en 2027 (grandes entreprises) et 2028 (autres), non adoptée | [NAV, 15/10/2026](https://nav.gov.hu/sajtoszoba/hirek/Tobb_idot_adna_a_NAV_a_digitalis_atallasra) |
| Concept ViDA : facture EN 16931 obligatoire en B2B et B2G | B2B, B2G | annoncé, sans date | consultation du 21/11/2025 au 20/01/2026 | [NAV, consultation ViDA](https://nav.gov.hu/sajtoszoba/hirek/Indul_a_ViDA-konzultacio_NAV_es_vallalkozasok_egyutt_az_afadigitalizacioban) |

- Le schéma Online Számla n'est pas une syntaxe EN 16931. Aucun texte ne fixe encore de date pour la facture électronique B2B générale.
- Online Számla 3.0 : ZeRechnung lit, écrit et valide les données de facture (`InvoiceData`) contre le XSD 3.0 de la NAV (paquet `onlineszamla`), avec une correspondance EN 16931 propre au paquet ; il ne transmet rien : l'API de la NAV, l'annulation technique et l'eÁFA restent hors du paquet, et les validations métier que la NAV exécute à la réception ne sont pas reprises ([PR #191](https://github.com/ritoon/zerechnung/pull/191)).

### Roumanie (RO)

Plateforme centrale de dédouanement (RO e-Factura) avec une CIUS nationale d'EN 16931, en UBL et en CII. Obligatoire en B2G, B2B et B2C.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| RO e-Factura (OUG 120/2021) | plateforme de dédouanement | en vigueur | ouverte en novembre 2021 | [ANAF, RO e-Factura](https://www.anaf.ro/anaf/internet/ANAF/despre_anaf/strategii_anaf/proiecte_digitalizare/?uri=nm:oid:Z6_H1H6H282J8FQC0QR1LEAK000O2) ; [CE, eInvoicing in Romania](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108898/eInvoicing+in+Romania) |
| CIUS-RO 1.0.0 | B2G | obsolète | 2021 → 14/11/2022 | [OMF 4092/2022](https://static.anaf.ro/static/10/Anaf/legislatie/OMF_4092_2022.pdf) |
| **CIUS-RO 1.0.1** (UBL 2.1 et CII) | B2G, B2B, B2C | en vigueur | depuis l'OMF 4092 du 14/11/2022 | [OMF 4092/2022](https://static.anaf.ro/static/10/Anaf/legislatie/OMF_4092_2022.pdf) |
| Obligation B2G | B2G | en vigueur | émission via RO e-Factura depuis le 01/07/2022 | [CE, eInvoicing in Romania](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108898/eInvoicing+in+Romania) |
| Obligation B2B (loi 296/2023) | B2B domestique | en vigueur | 01/01/2024 ; sanctions au 01/04/2024 ; seul le XML fait foi depuis le 01/07/2024 | [CE, eInvoicing in Romania](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108898/eInvoicing+in+Romania) |
| Obligation B2C (OUG 69/2024, 138/2024) | B2C | en vigueur | 01/01/2025 | [CE, eInvoicing in Romania](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108898/eInvoicing+in+Romania) |
| Délai de transmission (OUG 89/2025) | B2B, B2C | en vigueur | cinq jours ouvrés pour les factures émises depuis le 01/01/2026 (cinq jours calendaires auparavant) | [OUG 89/2025](https://static.anaf.ro/static/10/Anaf/legislatie/OUG_89_2025.pdf) |
| RO e-Transport (OUG 41/2022) | e-reporting des transports de biens à risque | en vigueur | depuis 2022 | [ANAF, guide 2025](https://static.anaf.ro/static/10/Anaf/AsistentaContribuabili_r/Ghid_RO_e_Transport_2025.pdf) |
| SAF-T D406 | e-reporting | en vigueur | grandes entreprises 2022, moyennes 2023, petites 2025 | [EDICOM](https://edicomgroup.com/blog/how-saf-t-reporting-work-in-romania) (secondaire) |

- Les personnes physiques identifiées par leur CNP devaient entrer dans le système le 15/01/2026, puis le 01/06/2026 ; la loi 88/2026 a rendu leur adhésion facultative ([loi 88/2026](https://static.anaf.ro/static/10/Anaf/legislatie/L_88_2026.pdf)).
- Identifiant BT-24 : `urn:cen.eu:en16931:2017#compliant#urn:efactura.mfinante.ro:CIUS-RO:1.0.1`.
- ZeRechnung applique les règles de la CIUS-RO, en UBL comme en CII (jeu `Romania`, voir la [section 11](#11-ce-que-cela-implique-pour-zerechnung)).

### Bulgarie (BG)

Seul le B2G est obligatoire. La loi sur la facture électronique B2B est en cours d'examen au Parlement.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| EN 16931, sans CIUS nationale | B2G, réception | en vigueur | depuis 2019 | [CE, eInvoicing in Bulgaria](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eInvoicing+in+Bulgaria) |
| Facture électronique structurée, EN 16931 en UBL 2.1 ou CII (projet de loi 52-602-01-60) | B2B, B2G ; TVA pré-remplie | en cours d'adoption | déposé le 05/11/2026, adopté en première lecture le 12/11/2026 ; registre des adresses le 01/01/2028 ; mise en production le 01/07/2028 ; sanctions le 01/01/2029 | [Assemblée nationale, projet 52-602-01-60](https://www.parliament.bg/bg/bills/ID/167624) |
| SAF-T | e-reporting | vague 1 en vigueur | 01/01/2026 (grandes entreprises), 01/01/2028, 01/01/2030 | [KPMG](https://kpmg.com/bg/en/home/insights/2025/03/amendments-to-the-tsspc-introduction-of-saf-t-ni-bulgaria.html) (secondaire) |

- Le projet mis en consultation en septembre 2026 visait le 01/01/2028 avec un modèle de dédouanement ; le texte déposé retient le 01/07/2028 et un modèle décentralisé, sans Peppol.

## 8. Europe du Nord

### Danemark (DK)

Pionnier du B2G (2005). Pas d'obligation d'émettre en B2B, mais les logiciels comptables enregistrés doivent savoir émettre et recevoir via Nemhandel. OIOUBL 3.0 a été abandonnée au profit d'une variante nationale de Peppol BIS 4.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| OIOXML | B2G | obsolète | obligation B2G en 2005 ; remplacé par OIOUBL en 2007 | [Erhvervsstyrelsen, stratégie documentaire (§ 3.1)](https://nemhandel.dk/sites/default/files/2026-03/Dokumentstrategi_h%C3%B8ringsnotat_ERST_040326_alirodocs-a_WA.pdf) |
| **OIOUBL 2.1** (personnalisation nationale d'UBL 2.1, antérieure à EN 16931) | B2G ; B2B volontaire via Nemhandel | en vigueur ; sortie prévue | sortie envisagée entre novembre 2028 et mai 2029 | [Erhvervsstyrelsen, stratégie documentaire (§ 4.2)](https://nemhandel.dk/sites/default/files/2026-03/Dokumentstrategi_h%C3%B8ringsnotat_ERST_040326_alirodocs-a_WA.pdf) |
| OIOUBL 3.0 | B2G, B2B | abandonnée avant d'entrer en vigueur | version candidate en novembre 2024 ; obligation prévue au 15/11/2025, puis au 15/05/2026 ; abandon acté le 05/03/2026 | [Erhvervsstyrelsen, stratégie documentaire](https://nemhandel.dk/sites/default/files/2026-03/Dokumentstrategi_h%C3%B8ringsnotat_ERST_040326_alirodocs-a_WA.pdf) |
| **Peppol BIS Billing 3.0** | B2G ; B2B volontaire | en vigueur | BEK n° 346 de 2019 : 18/04/2019 pour l'État, 18/04/2020 pour les autres acheteurs publics | [Retsinformation, BEK 346/2019](https://www.retsinformation.dk/eli/lta/2019/346/pdf) |
| Nemhandel Faktura (4), fondée sur Peppol BIS 4 et PINT | B2G, B2B | en cours de mise en place | consultation en mars 2026, décision maintenue le 18/05/2026 ; développement en 2027 ; migration sur 18 mois jusqu'en 2029 | [Erhvervsstyrelsen, synthèse de la consultation](https://nemhandel.dk/sites/default/files/2026-05/Hoeringsnotat-dokumentstrategi-18052026_WA.pdf) |
| Loi comptable de 2022 et BEK n° 811 du 22/09/2026 | B2B : exigences sur les logiciels comptables | en vigueur ; nouvelles étapes | BEK 811 en vigueur le 29/09/2026 ; inscription par défaut dans Nemhandel au 01/03/2027 ; données CVR verrouillées sur les documents au 01/01/2028 | [Retsinformation, BEK 811/2026](https://www.retsinformation.dk/eli/lta/2026/811/pdf) ; [Erhvervsstyrelsen, guide](https://erhvervsstyrelsen.dk/vejledning-nye-krav-til-registrerede-bogfoeringssystemer-effektiv-og-sikker-e-fakturering) |

- La facture électronique B2B reste volontaire ; pas d'e-reporting. Le calendrier de Nemhandel Faktura (4) dépend de la publication de Peppol BIS 4 et de la nouvelle édition d'EN 16931.
- La page de la Commission européenne sur le Danemark annonce encore OIOUBL 3.0 : elle n'est pas à jour.
- OIOUBL 2.1 : ZeRechnung valide les factures et avoirs contre le schéma UBL 2.1 et le schematron OIOUBL 1.17.2 d'Erhvervsstyrelsen (jeu `Denmark`, [PR #182](https://github.com/ritoon/zerechnung/pull/182)) et les lit avec leur sens danois ([PR #184](https://github.com/ritoon/zerechnung/pull/184)) ; il ne les écrit pas, NemHandel acceptant Peppol BIS Billing 3.0. OIOUBL 2.1 est une personnalisation d'UBL 2.1, et non d'UBL 2.0 : ses exemples officiels déclarent `cbc:UBLVersionID` 2.1.

### Suède (SE)

B2G obligatoire en EN 16931 depuis 2019, Peppol BIS Billing 3.0 recommandé. Pas d'obligation B2B ; une enquête ViDA étudie aussi le domestique.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Svefaktura 1.0 (UBL 1.0) | B2G, B2B | obsolète | support SFTI arrêté le 01/04/2021 ; admise par l'État seulement pour les relations nouées avant le 01/03/2021 | [DIGG, MDFFS 2021:1 (§ 21)](https://digg.se/download/18.129a4fef1939e2e1c1f1dfc6/1650633990302/diggs-foreskrifter-om-hantering-av-bestallningar-och-standarder-vid-elektroniskt-informationsutbyte.pdf) |
| Svefaktura BIS 5A 2.0 (PEPPOL BIS 2.0) | B2G, B2B | obsolète | fin de vie de PEPPOL BIS 2.0 au 31/12/2019 | [Upphandlingsmyndigheten](https://www.upphandlingsmyndigheten.se/en/public-procurement/e-commerce/mandatory-e-invoicing-in-the-public-sector/) |
| SFTI Fulltextfaktura 2.3 et 2.4 | entre administrations | héritée, tolérée | admise seulement avec d'autres messages | [DIGG, MDFFS 2021:1](https://digg.se/download/18.129a4fef1939e2e1c1f1dfc6/1650633990302/diggs-foreskrifter-om-hantering-av-bestallningar-och-standarder-vid-elektroniskt-informationsutbyte.pdf) |
| **Peppol BIS Billing 3.0** (EN 16931 exigée par la loi 2018:1277) | B2G | en vigueur | 01/04/2019 ; agences de l'État équipées depuis le 01/03/2021 | [Riksdagen, loi 2018:1277](https://www.riksdagen.se/sv/dokument-och-lagar/dokument/svensk-forfattningssamling/lag-20181277-om-elektroniska-fakturor-till-folja_sfs-2018-1277/) ; [Upphandlingsmyndigheten](https://www.upphandlingsmyndigheten.se/en/public-procurement/e-commerce/mandatory-e-invoicing-in-the-public-sector/) |
| Enquête ViDA, facture électronique et déclaration domestiques (dir. 2026:9) | B2B, e-reporting | à l'étude | directive du 05/02/2026 ; rapport au plus tard le 30/11/2027 | [Regeringen, dir. 2026:9](https://www.regeringen.se/rattsliga-dokument/kommittedirektiv/2026/02/dir.-20269) |

- Le rôle d'autorité Peppol du DIGG devait passer à l'Upphandlingsmyndigheten au 01/07/2026 ([décision du gouvernement](https://www.regeringen.se/contentassets/a88005edf00b45aba8d8443601b29ad8/uppdrag-till-upphandlingsmyndigheten-att-forbereda-inordnandet-av-vissa-uppgifter-fran-myndigheten-for-digital-forvaltning-och-kammarkollegiet.pdf)) ; les pages e-facture du DIGG ont migré.

### Finlande (FI)

B2G obligatoire et, depuis 2020, droit pour tout acheteur d'exiger une facture électronique. Les formats nationaux Finvoice et TEAPPSXML coexistent avec Peppol.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Loi 241/2019 sur la facturation électronique | B2G ; droit de l'acheteur en B2B | en vigueur | 01/04/2019 ; depuis le 01/04/2020, un acheteur peut exiger une facture conforme EN 16931 d'un fournisseur dont le chiffre d'affaires dépasse 10 000 € | [Finlex, loi 241/2019](https://www.finlex.fi/fi/laki/ajantasa/2019/20190241) ; [Valtiokonttori](https://www.valtiokonttori.fi/en/e-invoicing-fast-and-safe/) |
| Finvoice 1.3, 2.0 et 2.01 | B2B | héritées, encore publiées | schémas de 2011 à 2013 | [Finanssiala, Finvoice](https://www.finanssiala.fi/en/topics/finvoice-standard) |
| **Finvoice 3.0** | B2G, B2B | en vigueur | schéma modifié le 17/12/2020, republié le 27/09/2023 avec les feuilles de style ; conforme EN 16931 sous conditions | [Finanssiala, Finvoice](https://www.finanssiala.fi/en/topics/finvoice-standard) |
| TEAPPSXML 3.0 | B2G, B2B | en vigueur | schéma des factures du 26/03/2018, modifié le 30/09/2019 ; table de correspondance avec Finvoice 3.0 et EN 16931 du 07/06/2021 | [Tieto, TEAPPSXML](https://www.tieto.com/en/campaign/2026/teappsxml/) ; [Valtiokonttori](https://www.valtiokonttori.fi/en/e-invoicing-fast-and-safe/) |
| Peppol BIS Billing 3.0 | B2G, B2B | en vigueur | — | [Valtiokonttori](https://www.valtiokonttori.fi/en/e-invoicing-fast-and-safe/) |
| Pièces commerciales électroniques (factures, messages Peppol, reçus) | B2B, B2C | à l'étude | consultation du 02/02 au 13/03/2026 ; synthèse publiée le 27/05/2026 ; pas de projet de loi | [Valtiokonttori, synthèse](https://www.valtiokonttori.fi/en/uutinen/opinions-on-the-state-treasury-prepared-assessment-memorandum-on-electronic-business-vouchers-have-been-processed/) |

- Depuis le 17/11/2026, Chrome et Edge n'appliquent plus les feuilles XSL : une facture Finvoice ne s'affiche plus lisiblement dans le navigateur ([Finanssiala, 13/11/2026](https://www.sttinfo.fi/tiedote/72501039/finvoice-laskujen-katselu-selaimessa-muuttuu-17112026-muutos-voi-vaatia-yritykseltasi-toimenpiteita?lang=fi)).
- Finvoice 3.0 et 2.01 : ZeRechnung les lit, écrit la 3.0 et valide chaque document contre le XSD de sa version (paquet `finvoice`), avec la correspondance EN 16931 de la liste de données de Finanssiala ; l'affichage par les feuilles XSL comme la transmission entre banques et opérateurs restent hors du paquet ([PR #190](https://github.com/ritoon/zerechnung/pull/190)).
- TEAPPSXML 3.0 : ZeRechnung le lit et l'écrit, lots de plusieurs factures compris, et valide chaque document contre le XSD de Tieto (paquet `teappsxml`), avec la correspondance EN 16931 de la table Finvoice 3.0 – TEAPPSXML 3.0 de Tieto ; TEAPPSXML 2.x, les autres messages de TEAPPSXML et les cadres de transport des opérateurs restent hors du paquet ([PR #195](https://github.com/ritoon/zerechnung/pull/195)).

### Norvège (NO)

B2G en EHF (Peppol BIS) depuis 2019. La facture électronique B2B est votée : émission au 01/01/2027, réception obligatoire et formats Peppol seuls au 01/01/2030.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| EHF Invoice & Credit Note 2.0 (PEPPOL BIS 2.0) | B2G, B2B | obsolète | fin de vie le 01/01/2020 | [DFØ, retrait des anciennes spécifications](https://anskaffelser.dev/postaward/g2/announcement/2019-11-14-removal-old-invoicing-specifications/) |
| **EHF Billing 3.0** (Peppol BIS Billing 3.0) | B2G | en vigueur | règlement FOR-2019-04-01-444, 02/04/2019 | [Lovdata, FOR-2019-04-01-444](https://lovdata.no/dokument/SF/forskrift/2019-04-01-444) |
| Facture électronique B2B (loi comptable modifiée, LOV-2026-06-19-39 ; règlement du 29/09/2026) | B2B domestique | adoptée ; en vigueur le 01/01/2027 | émission le 01/01/2027 si l'acheteur est inscrit dans ELMA ; numéro d'organisation de l'acheteur obligatoire le 01/01/2028 ; réception obligatoire le 01/01/2030, avec EHF ou Peppol BIS ≥ 3.0 seuls admis | [Skatteetaten, e-facture obligatoire](https://www.skatteetaten.no/bedrift-og-organisasjon/starte-og-drive/rutiner-regnskap-og-kassasystem/pliktig-efaktura/) ; [Lovdata, loi du 19/06/2026](https://lovdata.no/dokument/LTI/lov/2026-06-19-39) ; [Lovdata, règlement du 29/09/2026](https://lovdata.no/dokument/LTI/forskrift/2026-09-29-1933) |
| Comptabilité numérique obligatoire | B2B | adoptée | 01/01/2030 | [Skatteetaten](https://www.skatteetaten.no/bedrift-og-organisasjon/starte-og-drive/rutiner-regnskap-og-kassasystem/pliktig-efaktura/) |

- Le calendrier a été avancé : la consultation de juillet 2025 visait une émission en 2028. Jusqu'au 31/12/2029, d'autres formats électroniques (EDIFACT, E2B) restent possibles par accord. Un PDF n'est pas une facture électronique.
- Exemptés : chiffre d'affaires d'au plus 50 000 NOK, services financiers, assurance.

### Islande (IS)

B2G obligatoire en TS 236 (EN 16931, Peppol BIS Billing 3.0) ; l'État refuse les PDF depuis 2020. Pas d'obligation B2B.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| NES (TS 135) | B2G | obsolète | déclarée caduque dans les conditions d'achat de l'État de 2022 | [Stjórnarráðið, conditions d'achat 2022](https://www.stjornarradid.is/library/03-Verkefni/Rekstur-og-eignir-rikisins/Vidskiptaskilmalar-rikisins2022.pdf) |
| **TS 236** (EN 16931, Peppol BIS Billing 3.0) | B2G ; B2B volontaire | en vigueur | règlement 44/2019 : réception obligatoire le 18/04/2019 pour l'État, le 18/04/2020 pour les communes ; PDF refusés par l'État depuis le 01/01/2020 | [règlement 44/2019](https://files.reglugerd.is/pdf/0044-2019/current) ; [Stjórnarráðið, 2019](https://www.stjornarradid.is/efst-a-baugi/frettir/stok-frett/2019/10/24/Nutimavaett-vidskiptaumhverfi-rikisins-med-rafraenum-reikningum-/) |
| Projet de nouvelle loi comptable | B2B (comptabilité électronique) | en consultation | mis en consultation le 19/10/2026 ; pas de facture électronique obligatoire | [Stjórnarráðið, 19/10/2026](https://www.stjornarradid.is/efst-a-baugi/frettir/stok-frett/2026-10-19-drog-ad-nyjum-logum-um-bokhald-logd-fram-i-samradsgatt/) |

- L'édition en vigueur de TS 236 (2017 ou 2021) reste à confirmer.

### Estonie (EE)

B2G obligatoire depuis 2019. Depuis le 01/07/2025, tout acheteur inscrit au registre du commerce peut exiger une facture électronique. L'obligation B2B générale envisagée pour 2027 n'est pas adoptée.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Facture électronique B2G (loi comptable, § 7¹) | B2G | en vigueur | 01/07/2019 ; régime général depuis le 01/07/2025 | [CE, eInvoicing in Estonia](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eInvoicing+in+Estonia) |
| Droit de l'acheteur à exiger une facture EN 16931 (loi comptable, § 7¹) | B2B, B2G | en vigueur | 01/07/2025 | [Riigi Teataja, loi comptable](https://www.riigiteataja.ee/akt/RPS) |
| EVS 923:2014/AC:2017, format national « e-arve » | B2B, B2G | en vigueur ; sortie prévue, sans date | 05/06/2014 ; rectificatif le 05/07/2017 | [EVS, EVS 923:2014](https://www.evs.ee/en/evs-923-2014) |
| Description e-arve 1.2.EN de l'ITL : la 1.2 et une extension qui porte les données d'EN 16931 | B2B, B2G | en vigueur | 28/08/2018 ; liaison syntaxique avec EN 16931 d'août 2018 | [ITL, spécification de la facture électronique](https://www.itl.ee/en/estonian-ict-cluster/real-time-economy/e-invoice-specification) |
| Obligation B2B générale et suppression du seuil de 1 000 € de l'annexe KMD INF | B2B, e-reporting | annoncée, non adoptée | avant-projet de décembre 2024 visant 2027 | [EMTA, annuaire](https://www.emta.ee/eraklient/maksu-ja-tolliameti-aastaraamat/kmd-andmepohine-deklareerimine-kmd-inf-piirmaara-kaotamine-ja-e-arved) |
| Déclaration de TVA « fondée sur les données » (XBRL GL) | e-reporting | en cours de mise en place | nouveau formulaire au 01/01/2027 ; dépôt des données à partir d'avril 2027 | [EMTA, TVA 2027](https://www.emta.ee/ariklient/maksud-ja-tasumine/kaibemaks/kaibedeklaratsiooni-ja-aruannete-esitamine/kaibedeklaratsiooni-esitamine-muutub-2027-aastal-andmepohiseks) |

- e-arve 1.2 et 1.2.EN : ZeRechnung les lit, écrit la 1.2.EN et valide chaque fichier contre le XSD 1.2.EN de l'ITL (paquet `earve`), avec la correspondance EN 16931 de la liaison syntaxique de l'ITL ; les fichiers bancaires d'e-arve, les opérateurs et la déclaration de TVA XBRL GL restent hors du paquet ([PR #189](https://github.com/ritoon/zerechnung/pull/189)).

### Lettonie (LV)

B2G obligatoire depuis 2025 en Peppol BIS Billing 3.0. Le B2B et sa déclaration au VID, prévus au 01/01/2026, sont reportés au 01/01/2028.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Facture structurée, Peppol BIS Billing 3.0 (LVS EN 16931-1) | B2G | en vigueur | 01/01/2025 | [VID, e-rēķini](https://www.vid.gov.lv/lv/e-rekini) |
| Transmission des données de facture au VID (règlement MK n° 749 du 09/12/2025) | e-reporting B2G ; volontaire en B2B | en vigueur | 01/01/2026, sous cinq jours ouvrés | [Likumi, règlement 749](https://likumi.lv/ta/id/365040) ; [VID, e-rēķini](https://www.vid.gov.lv/lv/e-rekini) |
| Obligation B2B et déclaration au VID (loi comptable) | B2B, e-reporting | reportée ; en cours de mise en place | prévue le 01/01/2026 ; reportée au 01/01/2028 par la loi du 05/06/2025 ; B2C exclu | [Likumi, loi du 05/06/2025](https://likumi.lv/ta/id/361104) |
| Modification de la loi TVA (facture structurée sans accord du destinataire) | B2B | annoncée | proposée le 12/11/2026 | [LV portāls, 12/11/2026](https://lvportals.lv/dienaskartiba/397020-fm-rosina-izmainas-pvn-likuma-lai-nodrosinatu-atbilstibu-e-rekinu-prasibam-un-pilnveidotu-pvn-registracijas-kartibu-2026) |

- Canaux : e-adrese, système EDS du VID et opérateurs Peppol. Le VID conseille de valider le XML avec l'outil de la Commission européenne.

### Lituanie (LT)

B2G obligatoire depuis 2017, via SABIS depuis 2024 ; registres de factures déclarés chaque mois (i.SAF) depuis 2016. Pas d'obligation B2B. Le ministère des Finances et la page officielle de SABIS refusent les accès automatisés : la fiche de la Commission les remplace.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| eSąskaita | B2G | obsolète | 01/07/2017 → 30/08/2024 | [CE, eInvoicing in Lithuania](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eInvoicing+in+Lithuania) |
| **SABIS** (Peppol BIS Billing 3.0, UBL et CII) | B2G | en vigueur | 01/09/2024 ; factures sur contrat oral via SABIS depuis le 01/01/2025 | [CE, eInvoicing in Lithuania](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eInvoicing+in+Lithuania) |
| i.SAF, registres des factures émises et reçues | e-reporting | en vigueur | 01/10/2016, mensuel | [VMI, i.SAF](https://imas.vmi.lt/isaf/aboutIsaf/) ; date et fréquence : [EDICOM](https://edicomgroup.com/blog/automate-reporting-of-issued-and-received-invoices-with-the-i-saf-system-in-lithuania) (secondaire) |
| i.VAZ, lettres de voiture électroniques | e-reporting | en vigueur | — | [VMI, i.VAZ](https://imas.vmi.lt/ivaz/aboutIvaz/) |
| i.SAF-T, fichier d'audit fiscal sur demande | e-reporting | en vigueur | — | [VMI, i.SAF-T](https://imas.vmi.lt/isaf/dynamicPage/aboutIsaft) |
| Obligation B2B domestique | B2B | évoquée, sans texte | la Commission cite un objectif au 01/01/2028 sans en préciser le périmètre | [CE, eInvoicing in Lithuania](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eInvoicing+in+Lithuania) |

## 9. Irlande et Royaume-Uni

### Irlande (IE)

Seule la réception B2G est imposée aujourd'hui. Revenue a fixé un calendrier en trois phases : facture électronique et déclaration en temps réel le 01/11/2028 pour les grandes entreprises, avec réception obligatoire pour toutes.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| S.I. n° 258/2019 ; Peppol BIS Billing 3.0 et CIUS nationales : collectivités locales (CIUS de la LGMA sur bon de commande v1.5 et sans bon de commande v1.3), NSSO (non publiée), éducation (codes des sites des ETB) | B2G, réception | en vigueur | 12/06/2019 ; CIUS de la LGMA d'août 2019 | [Irish Statute Book, S.I. 258/2019](https://www.irishstatutebook.ie/2019/en/si/0258.html) ; [CE, fiche Irlande 2026](https://ec.europa.eu/digital-building-blocks/sites/spaces/einvoicingCFS/pages/956171289/2026+Ireland+2026+eInvoicing+Country+Sheet) ; [LGMA, CIUS sur bon de commande v1.5](http://web.archive.org/web/20231001151734id_/https://localgov.einvoicingireland-project.eu/download/Local_Government_CIUS_Ireland_for_Purchase_Order_based_invoicing_v1.5.pdf) (copie de l'Internet Archive) |
| Facture électronique B2B et déclaration en temps réel à Revenue (EN 16931-1, Peppol, modèle à cinq coins) | B2B domestique et intra-UE ; e-reporting | en cours de mise en place ; base légale dans le Finance Bill (No. 2) 2026, en cours d'adoption | phase 1 le 01/11/2028 : environ 2 400 grandes entreprises émettent et déclarent, toutes les entreprises doivent savoir recevoir ; phase 2 le 01/11/2029 : entreprises qui commercent dans l'UE ; phase 3 le 01/07/2030 : exigences ViDA | [Revenue, mise à jour 2026](https://www.revenue.ie/en/corporate/documents/consultations/einvoicing/implementation-einvoice-2026.pdf) ; [Revenue, phases](https://www.revenue.ie/en/corporate/consultations-and-submissions/modernising-vat/einvoicing/implementation-phases/index.aspx) ; [Revenue, communiqué du 22/10/2026](https://www.revenue.ie/en/corporate/press-office/press-releases/2026/pr-102226-vat-modernisation.aspx) |
| Autorité Peppol nationale | — | OGP aujourd'hui, Revenue à partir du 01/01/2027 | 01/01/2027 | [Peppol, autorités](https://peppol.org/members/peppol-authorities/) |

- Aucun report : le calendrier d'octobre 2025 est maintenu. Un PDF n'est pas une facture électronique. Les spécifications techniques et les règles de validation restent à publier.
- Le site des CIUS des collectivités locales (localgov.einvoicingireland-project.eu) est hors ligne ; leurs fichiers ne restent que dans l'Internet Archive. La CIUS sur bon de commande s'ajoute aux règles Peppol : la collectivité en vérifie les exigences après réception ; la CIUS sans bon de commande vise les factures d'électricité et de téléphone.

### Royaume-Uni (GB)

Hors UE. B2G : réception des factures EN 16931 depuis 2019. Facture électronique obligatoire entre personnes immatriculées à la TVA le 01/04/2029, via Peppol ; la norme de contenu n'est pas encore choisie.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Public Procurement (Electronic Invoices etc.) Regulations 2019 (SI 2019/624) ; règlement écossais SSI 2019/7 | B2G, réception des factures EN 16931 | en vigueur en Écosse ; ailleurs, remplacé par le Procurement Act 2023 pour les marchés lancés depuis le 24/02/2025 | 18/04/2019 ; 18/04/2020 pour les autres entités | [SI 2019/624](https://www.legislation.gov.uk/uksi/2019/624/regulation/1/made) ; [SSI 2019/7](https://www.legislation.gov.uk/ssi/2019/7/regulation/1/made) |
| Procurement Act 2023, section 67 : acceptation des factures BS EN 16931-1:2017 | B2G | en vigueur | 24/02/2025 | [Procurement Act 2023, s. 67](https://www.legislation.gov.uk/ukpga/2023/54/section/67) |
| Stratégie e-procurement du NHS (GS1, Peppol) | B2G santé (NHS England) | en vigueur | stratégie du 07/05/2014 | [gov.uk, NHS eProcurement Strategy](https://www.gov.uk/government/publications/nhs-e-procurement-strategy) |
| Facture électronique TVA obligatoire (Peppol, modèle décentralisé) | B2B et B2G entre personnes immatriculées à la TVA ; B2C et transfrontalier exclus | annoncée ; en cours de mise en place | feuille de route du 28/10/2026 ; loi au printemps 2027 ; exigences finales entre octobre 2027 et avril 2028 ; entrée en vigueur le 01/04/2029 | [gov.uk, feuille de route](https://www.gov.uk/government/publications/e-invoicing-implementation-roadmap/roadmap-for-e-invoicing-implementation) ; [gov.uk, exigences](https://www.gov.uk/government/publications/vat-electronic-invoicing/e-invoicing-requirements) ; [réponse à la consultation](https://www.gov.uk/government/consultations/promoting-electronic-invoicing-across-uk-businesses-and-the-public-sector/outcome/promoting-electronic-invoicing-across-uk-businesses-and-the-public-sector-consultation-response) |

- Pas d'échelonnement par taille. Aucune décision sur une déclaration en temps réel. Ni EN 16931, ni Peppol BIS, ni UBL ne sont désignés à ce jour ; Factur-X n'a aucun statut.
- L'autorité Peppol est aujourd'hui NHS Supply Chain ; elle doit passer à HMRC, sans date fixée.

## 10. Balkans occidentaux, Turquie, Ukraine et Moldavie

### Serbie (RS)

Plateforme centrale de dédouanement (SEF) obligatoire en B2G depuis 2022 et en B2B depuis 2023, en UBL 2.1 selon une CIUS serbe d'EN 16931.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| **SEF** (loi sur la facturation électronique, Sl. glasnik 44/2021 et modifications) | B2G, B2B ; enregistrement de la TVA | en vigueur | secteur public le 01/05/2022 ; réception par le privé le 01/07/2022 ; B2B le 01/01/2023 | [PURS, loi consolidée](https://purs.gov.rs/upload/media/2025/2/4/417371/Zakonoelektronskomfakturisanju.pdf) ; [eFaktura, actualités](https://www.efaktura.gov.rs/vesti/en/5353/news.php) |
| UBL 2.1, CIUS serbe de SRPS EN 16931-1 et son extension | B2G, B2B | en vigueur | spécification du 22/08/2024 (fichier marqué « Верзија од 06.06.2025. ») | [eFaktura, spécification](https://www.efaktura.gov.rs/tekst/en/5370/updated-specification-for-the-adapted-implementation-of-the-en-16931-1-standard-for-electronic-invoices-in-domestic-trade-in-the-republic-of-serbia.php) ; [eFaktura, PDF de la spécification](https://www.efaktura.gov.rs/extfile/en/5384/) |
| Catégories de TVA et codes d'exonération des factures électroniques | B2G, B2B | en vigueur | catégories du 30/12/2022, en vigueur au 01/01/2023 ; codes d'exonération au 01/09/2024 | [eFaktura, catégories de TVA](https://www.efaktura.gov.rs/extfile/en/6294/) ; [eFaktura, catégories et codes au 01/09/2024](https://www.efaktura.gov.rs/extfile/en/6287/) |
| Déclaration de TVA pré-remplie (loi 80/2026) | e-reporting | en cours de mise en place | 01/01/2027 ; 01/07/2027 pour les achats agricoles et les exportations ; deux fois reportée | [eFaktura, loi du 31/08/2026](https://www.efaktura.gov.rs/tekst/en/8683/law-on-amendments-to-the-law-on-electronic-invoicing-31082026.php) |
| Bons de livraison électroniques (e-Otpremnica) | B2G, B2B | phase 1 en vigueur | 01/01/2026 (secteur public, produits soumis à accise) ; 01/10/2027 (B2B) | [e-Otpremnica](https://eotpremnica.efaktura.gov.rs/) |

- Identifiant BT-24 : `urn:cen.eu:en16931:2017#compliant#urn:mfin.gov.rs:srbdt:2022`, suivi de `#conformant#urn:mfin.gov.rs:srbdtext:2022` quand la facture porte l'extension. Le ministère des Finances ne publie ni schematron, ni validateur, ni XSD de l'extension, ni identifiants de règle : sa page sur la validation des fichiers UBL renvoie au validateur UBL générique d'ecosio, qui ne contrôle que le schéma. La [documentation de l'API publique du SEF](https://www.efaktura.gov.rs/extfile/en/5376/) du 31/07/2026 donne les contrôles que la version 3.14 du SEF a ajoutés à l'import d'un document UBL, avec leurs codes d'erreur.
- Plusieurs exigences serbes contredisent EN 16931 : catégories de TVA R, OE, SS et N, taux de la catégorie AE, codes d'exonération `PDV-RS-*` hors de la liste VATEX, ventilation de la TVA en RSD d'une facture dans une autre devise, comptée avec celle de la devise de la facture.
- Les [17 exemples XML du SEF](https://www.efaktura.gov.rs/tekst/en/5392/) (11/07/2025) sont, comme tout le contenu d'efaktura.gov.rs, sous licence CC BY-NC-ND 3.0 Serbie, qui interdit les œuvres dérivées.
- ZeRechnung applique la CIUS-RS et son extension, en UBL (jeu `Serbia`, RS-01 à RS-38, appliqué d'office quand BT-24 déclare la CIUS-RS, voir la [section 11](#11-ce-que-cela-implique-pour-zerechnung)), et vérifie les 17 exemples du SEF sans les copier ([PR #212](https://github.com/ritoon/zerechnung/pull/212)). Le jeu `EN16931` signale les écarts avec EN 16931 comme les artefacts du CEN. La transmission au SEF, la déclaration de TVA pré-remplie et les bons de livraison électroniques restent hors périmètre.

### Macédoine du Nord (MK)

Plateforme centrale e-Faktura en test depuis janvier 2026, avec un format JSON national qui n'est ni UBL ni EN 16931 ; la loi n'est pas encore adoptée.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| e-Faktura (UJP) : document JSON national signé en JWS, envoyé à l'API de la plateforme | B2B, B2G | en test | pilote lancé le 05/01/2026 ; phase 2 (téléchargement, acceptation, rejet, storno) le 08/05/2026 ; phase 3 (application web) le 04/06/2026 | [UJP, 05/01/2026](https://www.ujp.gov.mk/mk/javnost/soopstenija/pogledni/1181) ; [UJP, 08/05/2026](https://www.ujp.gov.mk/mk/javnost/soopstenija/pogledni/1242) ; [UJP, 04/06/2026](https://www.ujp.gov.mk/mk/javnost/soopstenija/pogledni/1252) |
| Projet de loi sur la facturation électronique | B2B, B2G | annoncé | publié sur ENER en août 2026, pas adopté au 05/12/2026 ; adhésion volontaire au 01/10/2026 ; obligation au 01/04/2027 (assujettis à la TVA), 01/07/2027 (autres entreprises), 01/10/2027 (utilisateurs du budget, institutions publiques, Banque nationale), 01/01/2028 (tous) | [KPMG, 24/08/2026](https://kpmg.com/us/en/taxnewsflash/news/2026/08/tnf-north-macedonia-draft-law-on-e-invoicing.html) (secondaire) ; [Denar.mk, 26/08/2026](https://denar.mk/347363/ekonomija/makedonija-ekonomija/makedonija-se-podgotvuva-za-efakturi-predlog-zakonot-nosi-centralen-sistem-fazno-voveduvanje-i-kazni) (secondaire) ; [Fiscal Solutions, 04/09/2026](https://www.fiscal-requirements.com/news/5923-north-macedonia-e-invoicing-draft-law-proposes-phased-mandatory-rollout-from-april-2027) (secondaire) |

- Format : un document JSON de l'UJP, fait d'un en-tête (`header`) et d'un contenu (`payload`), avec les codes de ses nomenclatures (type de document, indicateurs fiscaux, modes de paiement). Signé en JWS avec le certificat qualifié de l'assujetti, il est contrôlé par la plateforme sur ses registres, ses nomenclatures, ses formules de totaux et la signature ; elle renvoie un identifiant (EUID), l'heure de réception et un lien à imprimer sur la facture en QR code. Storno, correction, acceptation et rejet passent par d'autres appels, eux aussi signés en JWS. La phase 2 « a changé la structure des appels API et le format JSON » (UJP, 04/06/2026) ; les exemples de la page API datent du 25/08/2026. Les factures de test n'ont aucune valeur juridique ni fiscale.
- Le wiki de la spécification (`efakturawiki.ujp.gov.mk`), la plateforme de test et ENER ne répondaient pas le 05/12/2026 : la page API n'a été lue que dans la copie qu'en garde le dépôt public [florent-fejzula/e-faktura](https://github.com/florent-fejzula/e-faktura/tree/main/docs/ujp) (commit du 21/09/2026), non vérifiée sur l'original. Les communiqués suivants de l'UJP, jusqu'au 26/10/2026, parlent encore d'e-Faktura au futur ; aucun n'annonce l'ouverture de la phase volontaire ni l'adoption de la loi.
- ZeRechnung ne prend pas en charge e-Faktura ([#140](https://github.com/ritoon/zerechnung/issues/140), [PR #210](https://github.com/ritoon/zerechnung/pull/210)) : la lecture, l'écriture et la validation du JSON attendent une loi adoptée et une spécification stable, téléchargeable pour être figée. La transmission à la plateforme et ses autres services restent hors périmètre.

### Albanie (AL)

Fiscalisation et facture électronique centralisées depuis 2021, en B2G, B2B et B2C.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Fiscalisation et facture électronique (loi 87/2019, décision du Conseil des ministres 239/2020, instruction n° 20 du 01/06/2020) ; UBL 2.1 ou CII 16B, selon la directive 2014/55/UE | B2G, B2B, B2C | en vigueur | B2G le 01/01/2021 ; B2B le 01/07/2021 ; B2C le 01/09/2021 | [Direction générale des impôts, fiscalisation](https://tatime.gov.al/fiskalizimi/) ; [DPT, instruction n° 20](https://tatime.gov.al/wp-content/uploads/2026/01/UDHEZIM-Nr.-20-date-1.6.2020-PER-ELEMENTET-BAZE-DHE-TEKNIKE-LESHIMIN-DHE-SHKEMBIMIN-E-FATURAVE-ELEKTRONIKE-DHE-FATURAVE-SHOQERUESE.pdf) ; [PwC, calendrier](https://www.pwc.com/al/en/Law_on_fiscalization.pdf) (secondaire) |
| Spécification de base EN 16931 de la DPT (UBL 2.1) : identifiant BT-24 `urn:cen.eu:en16931:2017#compliant#urn:akshi.al:2019:1.0`, processus P1 à P12 ; spécifications techniques des services de facture électronique (version 3, janvier 2021) et de fiscalisation (version 9, mai 2021) | B2G, B2B | en vigueur | version anglaise du 29/06/2020 | [DPT, spécification du service de fiscalisation v9](https://tatime.gov.al/wp-content/uploads/2026/10/Fiscalization-Service-Technical-v09_eng.pdf) ; [copie publique des spécifications de la facture électronique](https://github.com/mariksel/Fiscalization-project) |

- Le site de l'administration fiscale publie les textes, mais plus le calendrier de 2021 : les dates viennent de PwC. Depuis sa refonte d'octobre 2026, la page de la fiscalisation liste toujours les spécifications de la facture électronique, mais leurs fichiers répondent 404 : la spécification de base et la version 3 de la spécification technique ont été lues dans la copie du dépôt public mariksel/Fiscalization-project (commit du 02/02/2021), dont la copie de la spécification de fiscalisation v07 a la même taille que celle de la DPT ; la version 4 de la spécification technique, que la DPT liste, répond 404 elle aussi.
- L'instruction n° 20 du 01/06/2020 (Fletorja Zyrtare n° 103 du 04/06/2020) exige une facture conforme à EN 16931, en UBL 2.1 ou en CII D16B, et son article 4 rend obligatoires des termes qu'EN 16931 laisse facultatifs. La DPT ne publie pas de schematron : sa spécification de base, traduite de la spécification croate, ne reprend que les règles d'EN 16931, sans identifiants propres. La décision n° 239/2020 (exigences du logiciel de facturation, modifiée par les décisions 433/2021 et 725/2023) ne contient pas de règle sur le contenu de la facture.
- ZeRechnung applique ces exigences au-delà d'EN 16931, en UBL comme en CII (jeu `Albania`, AL-01 à AL-11, appliqué d'office quand BT-24 donne la spécification albanaise et ajouté par `Auto` pour un vendeur établi en Albanie, voir la [section 11](#11-ce-que-cela-implique-pour-zerechnung)) ([PR #211](https://github.com/ritoon/zerechnung/pull/211)). La fiscalisation, la signature et l'échange par la plateforme centrale (CIS) de la DPT restent hors périmètre.

### Monténégro (ME)

Fiscalisation en temps réel depuis 2021. La facture électronique structurée est annoncée, sans loi ni projet de loi au 05/12/2026.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Fiscalisation électronique (loi sur la fiscalisation, Sl. list CG 46/2019, 73/2019 et 8/2021) : chaque facture est transmise à l'administration fiscale et n'est valable qu'avec le code unique qu'elle renvoie | B2C, B2B | en vigueur | 01/01/2021 (reportée du 01/01/2020) ; temps réel obligatoire au 01/06/2021 | [gov.me, projet e-Faktura](https://www.gov.me/clanak/efaktura) ; [Paragraf, 05/01/2021](https://www.paragraf.me/dnevne-vijesti/05012021/05012021-vijest2.html) (secondaire) ; [Paragraf, 29/03/2021](https://www.paragraf.me/dnevne-vijesti/29032021/29032021-vijest2.html) (secondaire) |
| Facture électronique structurée, plateforme sous licence du SEF serbe | B2G, B2B | annoncée, sans loi | licence signée le 27/10/2023 à Belgrade par les deux ministres des Finances, pour trois ans et sans redevance ; terme vers le 27/10/2026, aucun renouvellement annoncé | [Ministère des Finances de Serbie](https://mfin.gov.rs/sr/aktivnosti-1/srbija-ustupa-na-korienje-crnoj-gori-licencu-za-platformu-za-e-fakture-1) ; [gouvernement de Serbie](https://www.srbija.gov.rs/vest/en/214806/serbia-assigns-licence-for-e-invoice-platform-to-montenegro.php) |
| Programme de réforme de la gestion des finances publiques 2027-2031 : système de factures électroniques à l'administration fiscale | non précisé | annoncé | projet en consultation à partir du 22/06/2026 ; programme adopté par le gouvernement le 24/09/2026 ; système opérationnel d'ici fin 2028, selon le projet | [Unija, 22/07/2026](https://unija.com/cg/e-faktura-u-poreskoj-upravi-crne-gore/) (secondaire) ; [RTNK](https://rtnk.me/politika/vlada-usvojila-program-reforme-upravljanja-javnim-finansijama-za-period-2027-2031/) (secondaire) ; [Dan, 25/09/2026](https://www.dan.co.me/vijesti/ekonomija/vlada-usvojila-strateski-dokument-o-javnim-finansijama-u-programu-reformi-do-2031-ni-slova-o-spajicevom-modelu/) (secondaire) |

- Malgré son nom, le projet e-Faktura du ministère de l'Administration publique fournit des logiciels de fiscalisation gratuits aux assujettis payés uniquement sans espèces ; ce n'est pas une facture électronique structurée.
- La licence du SEF a été signée le 27/10/2023, et non le 31/10/2023 : cette seconde date est celle où [Unija](https://unija.com/sr/srbija-i-crna-gora-licenca-za-e-fakture/) (secondaire) a repris la dépêche.
- Ni les modifications de la loi sur la TVA (Sl. list CG 12/2026 du 06/02/2026, [KPMG, mars 2026](https://assets.kpmg.com/content/dam/kpmgsites/me/pdf/2026/03/KPMG-Poreske-vijesti-Izmjene-Zakona-o-PDV-u-Crnoj-Gori-mart-2026.pdf.coredownload.inline.pdf), secondaire) ni le chapitre 16 (fiscalité) du [rapport 2025 de la Commission européenne sur le Monténégro](https://www.ecoi.net/en/file/local/2132149/montenegro-report-2025.pdf) (SWD(2025) 754, 04/11/2025) ne parlent de facture électronique. Le texte adopté du programme 2027-2031 n'a pas été trouvé sur gov.me, et la presse ne cite pas la mesure : elle n'est attestée que dans le projet, par une source secondaire.
- Aucun texte ne fixe de format. Si le Monténégro reprend le SEF, il serait proche de la CIUS serbe : c'est une hypothèse.
- ZeRechnung ne lit ni n'écrit les messages de fiscalisation (`e-fiskalizacija`) ; rien n'est à implémenter tant qu'aucune loi n'existe ([#143](https://github.com/ritoon/zerechnung/issues/143), [PR #208](https://github.com/ritoon/zerechnung/pull/208)).

### Bosnie-Herzégovine (BA)

Pas de régime au niveau de l'État. La Fédération a adopté en 2026 une loi qui impose la facture EN 16931, avec une mise en conformité B2B étalée jusque vers 2030.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Fédération : loi sur la fiscalisation des transactions (Sl. novine FBiH 9/2026) ; facture électronique structurée conforme à EN 16931 (art. 12), échangée par la plateforme centrale de fiscalisation (CPF) | B2C, B2B, B2G | en cours de mise en place | application au plus tard 18 mois après le mois d'entrée en vigueur (vers août 2027) ; mise en conformité dans les deux ans (B2C) et les trois ans (B2B, B2G) qui suivent | [Parlement FBiH, loi adoptée](https://parlamentfbih.gov.ba/v2/userfiles/file/Usvojeni%20materijali_2026/Zakon_fisk_transak%20-%20BOS.pdf) ; [Porezna uprava FBiH, 18/05/2026](https://pufbih.ba/v1/public/upload/javne%20nabavke/18052026istrazivanje/18_05_2026_Poziv%20za%20istrazivanje%20trzista_BHS-Final.pdf) |
| Republika Srpska : loi sur la fiscalisation (2022) | B2C | en vigueur | — | [Paragraf, loi](https://www.paragraf.ba/propisi/republika-srpska/zakon-o-fiskalizaciji.html) (secondaire) |

- Fédération : la facture électronique est obligatoire en B2B quand le paiement se fait sans espèces ou en partie sans espèces (art. 15), et pour toutes les factures aux organismes publics (art. 16). La loi entre en vigueur le huitième jour après sa publication et s'applique dès l'adoption des règlements d'application, attendus dans les 180 jours (art. 88 et 90). « Vers août 2027 » suppose une entrée en vigueur en février 2026 ([Paragraf, 17/02/2026](https://www.paragraf.ba/dnevne-vijesti/17022026/17022026-vijest2.html), secondaire).

### Turquie (TR)

Système national e-Fatura en UBL-TR depuis 2010, obligatoire au-delà d'un seuil de chiffre d'affaires ; e-Arşiv pour les autres destinataires. Ni EN 16931 ni Peppol.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| **e-Fatura** (UBL-TR 1.2.1) | B2B entre utilisateurs inscrits | en vigueur | depuis le 05/03/2010 ; obligatoire au-delà de 3 M TRY de chiffre d'affaires (communiqué VUK 509), au 1er juillet de l'année suivante | [GİB, e-Fatura](https://ebelge.gib.gov.tr/efaturahakkinda.html) ; [GİB, textes et paquets UBL-TR](https://ebelge.gib.gov.tr/efaturamevzuat.html) |
| e-Arşiv Fatura | factures aux non-inscrits, dont B2C | en vigueur ; généralisation en cours | tous montants au 01/01/2026 (communiqué 573) ; report au 01/01/2027 pour les petits contribuables (communiqué 589) | [GİB, communiqué 573](https://ebelge.gib.gov.tr/dosyalar/tebligler/Vergi_Usul_Kanunu_Genel_Tebligi_%28Sira_No_509%29%27nde_Degisiklik_Yapilmasina_Dair_Teblig_%28Sira_No_573%29.pdf) ; [GİB, communiqué 589](https://ebelge.gib.gov.tr/dosyalar/tebligler/Vergi_Usul_Kanunu_Genel_Tebligi_%28Sira_No_509%29%27nde_Degisiklik_Yapilmasina_Dair_Teblig_%28Sira_No_589%29.pdf) |
| Paquet UBL-TR 1.2.1 (schémas, exemples, feuilles de style) ; paquet e-Fatura (schematron UBL-TR, listes de codes, exemples signés) | e-Fatura, e-Arşiv | en vigueur | schematron : fichiers du 21/08/2026, historique arrêté au 01/07/2026 | [GİB, textes et paquets UBL-TR](https://ebelge.gib.gov.tr/efaturamevzuat.html) |

- D'autres documents électroniques suivent les mêmes seuils : e-İrsaliye (bon de livraison), e-Defter (livres), e-Müstahsil, e-SMM.
- UBL-TR est le profil national d'UBL 2.1 de la GİB, reconnu à son identifiant de personnalisation `TR1.2` ; ses montants et ses taxes (KDV, autres taxes, retenues de KDV) suivent les règles de la GİB, pas celles d'EN 16931. Une facture e-Fatura ou e-Arşiv porte le cachet électronique financier (mali mühür) du contribuable ou de son intégrateur privé, ou la signature électronique qualifiée d'un entrepreneur individuel : une signature XAdES-BES dans la première extension UBL. La GİB ne publie aucune licence pour ses paquets.
- ZeRechnung lit et écrit UBL-TR 1.2.1 (paquet `ubltr`, données turques dans le bloc `invoice.Turkey`), valide chaque facture contre le XSD UBL-TR 1.2.1 et le schematron UBL-TR de la GİB (jeu `Turkey`, quels que soient les jeux), et pose et vérifie le cachet (`ubltr.Sign`, `ubltr.VerifySignature`), voir la [section 11](#11-ce-que-cela-implique-pour-zerechnung) ([PR #213](https://github.com/ritoon/zerechnung/pull/213), [PR #214](https://github.com/ritoon/zerechnung/pull/214), [PR #215](https://github.com/ritoon/zerechnung/pull/215)). Le serveur HTTP ne reconnaît pas encore UBL-TR (en revue dans la [PR #219](https://github.com/ritoon/zerechnung/pull/219)). La transmission à la GİB ou par un intégrateur privé, les réponses applicatives, l'e-İrsaliye et l'e-Defter restent hors périmètre.

### Ukraine (UA)

Factures fiscales de TVA exclusivement électroniques et enregistrées dans un registre central depuis 2015 ; pas de facture commerciale électronique obligatoire.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| Facture fiscale électronique (податкова накладна) enregistrée dans le registre unifié (ЄРПН), avec le système d'administration électronique de la TVA | B2B entre assujettis à la TVA | en vigueur | factures exclusivement électroniques depuis le 01/01/2015 ; administration électronique de la TVA en test du 01/01 au 01/07/2015, permanente ensuite | [DFS, lettre du 19/01/2015](https://tax.gov.ua/zakonodavstvo/podatki-ta-zbori/zagalnoderjavni-podatki/podatok-na-dodanu-vartist/listi/arhiv/2015-rik/print-179740.html) |
| Formulaires XML de la facture fiscale (J1201016, F1201016) et du calcul de correction (J1201216) : arrêté du ministère des Finances n° 1307 du 31/12/2015, modifié par le n° 400 du 09/08/2024 | B2B entre assujettis à la TVA | en vigueur | XSD et PDF du 06/09/2024 ; registre mis à jour le 30/11/2026 | [DPS, registre des formulaires électroniques](https://tax.gov.ua/data/material/000/006/58768/Forms_deklar.htm) |
| Signature électronique qualifiée DSTU 4145-2002 (hachage GOST 34.311-95, ou Kupyna, DSTU 7564:2014) et chiffrement GOST 28147-89, dans le conteneur de transport de l'arrêté de la DPA n° 499 | enregistrement dans le ЄРПН | en vigueur | arrêté du 12/07/2010 ; Kupyna pour les certificats émis par la DPS depuis le 26/08/2026 | [Verkhovna Rada, arrêté de la DPA n° 499](https://zakon.rada.gov.ua/rada/show/v0499225-10) ; [DPS, API du cabinet électronique](https://cabinet.tax.gov.ua/help/api.html) ; [Dtkt, passage à Kupyna](https://news.dtkt.ua/accounting/automation/113833-z-26-serpnia-2026-roku-idd-dps-perexodit-na-kupinu-algoritm-dii-dlia-otrimuvaciv-ecp) (secondaire) |
| SAF-T UA (XML fondé sur le SAF-T de l'OCDE) | e-reporting : grandes entreprises, sur demande lors d'un contrôle | en vigueur | remise dans les deux jours ouvrés suivant la demande | [DPS, SAF-T UA](https://wvp.tax.gov.ua/media-ark/news-ark/927500.html) ; [DPS, questions-réponses du 30/12/2025](https://tax.gov.ua/baneryi/saf-t-ua/rozyasnennya--pitannya-vidpovidi/967695.html) |
| Échanges pilotes de factures électroniques en Peppol BIS Billing 3.0 avec la Pologne et l'Arménie | B2B transfrontalier | pilote réalisé | 2021 | [Gouvernement de l'Ukraine, 05/10/2021](https://www.kmu.gov.ua/news/za-koordinaciyi-mincifri-realizovani-obmini-elektronnimi-invojsami-z-polshcheyu-i-virmeniyeyu-nastupna-moldova) |

- Un projet de loi du ministère des Finances de 2021 prévoyait un dépôt annuel du SAF-T, par les grandes entreprises au 01/01/2025 puis par tous les assujettis au 01/01/2027. Les explications de la DPS publiées en 2025 décrivent toujours une remise sur demande, au titre de l'article 85.2 du Code des impôts et de l'arrêté du ministère des Finances n° 1393 du 07/11/2011.
- La facture fiscale est un document fiscal, distinct de la facture commerciale. Aucune facture électronique n'est obligatoire en Ukraine, ni entre entreprises ni envers les acheteurs publics.
- Les XSD sont publiés dans des archives ARJ, en windows-1251 et sans espace de noms, sous la licence CC BY 4.0 de tax.gov.ua (« sauf mention contraire »). Le site refuse les téléchargements automatisés. L'annexe 3 de l'arrêté n° 499, qui donne la spécification cryptographique du conteneur de transport, n'est pas publiée.
- La facture fiscale est hors du périmètre de ZeRechnung ([#145](https://github.com/ritoon/zerechnung/issues/145), [PR #209](https://github.com/ritoon/zerechnung/pull/209)). La bibliothèque standard de Go n'implémente aucun des algorithmes de la signature ni du chiffrement, et une facture fiscale ni signée ni enregistrée ne sert à rien. Les échanges pilotes de 2021 suivaient Peppol BIS Billing 3.0, que le jeu `Peppol` contrôle. L'enregistrement dans le ЄРПН et le SAF-T UA restent hors périmètre.

### Moldavie (MD)

Plateforme nationale e-Factura du Service fiscal d'État (SFS), obligatoire dans des cas précis : marchés publics, contribuables inscrits sur une liste du SFS, carburants. Aucune obligation B2B générale n'est adoptée. La facture est un XML national, pas une syntaxe d'EN 16931.

| Norme ou système | Périmètre | Statut | Dates | Référence |
|---|---|---|---|---|
| e-Factura, facture signée électroniquement dans le système du SFS ; cas obligatoires du Code fiscal (art. 117, al. 1¹ à 1⁵) | B2G ; B2B pour les contribuables listés et certains secteurs | en vigueur | marchés publics depuis le 01/01/2021 | [Agence des marchés publics, communiqué](https://tender.gov.md/ro/content/comunicat-privind-utilizarea-obligatorie-%C3%AEn-cadrul-achizi%C8%9Biilor-publice-serviciului-1) ; [SFS, liste des contribuables obligés](https://sfs.md/ro/route.e-invoice-users) ; [WizContabil, 21/10/2026](https://wizcontabil.com/resurse/facturare-electronica) (secondaire) |
| SIA e-Factura : API SOAP (WCF, `basicHttpBinding`, 15 méthodes) et facture en XML national (`Documents`, `Document`, `SupplierInfo`, lignes `Merchandises/Row`, `AdditionalInformation`), valide selon un XSD de la plateforme | B2G ; B2B pour les contribuables listés et certains secteurs | en vigueur | guide d'intégration semi-automatisé du 08/09/2025 ; manuel d'utilisation v3.0 de 2013 | [SFS, guide d'intégration semi-automatisé](https://efactura.sfs.md/Help/Ghid_integrare_Semi_Automatizata.pdf) ; [e-Factura, manuel d'utilisation v3.0](https://egov.md/sites/default/files/document/attachments/e-factura_manual_de_operare_v3_0.pdf) |
| Projet de loi du ministère des Finances sur la facturation électronique dans les marchés publics (transposition de la directive 2014/55/UE) : factures conformes à EN 16931, en UBL ou en CII, reçues par SIA e-Factura, refondue d'ici là sur EN 16931-1:2017 (art. 5 et 9, annexe 1) | B2G | annoncé | projet du 17/02/2026 ; entrée en vigueur à l'adhésion de la Moldavie à l'UE | [Ministère des Finances, projet de loi](https://mf.gov.md/sites/default/files/Proiect%20Lege%20eFactura%2017.02.2026.docx) |
| Obligation B2B générale | B2B | aucune obligation | le 01/10/2026 cité par plusieurs éditeurs ne repose sur aucun texte publié | [WizContabil, 21/10/2026](https://wizcontabil.com/resurse/facturare-electronica) (secondaire) ; [Invoice Data Extraction, 22/10/2026](https://invoicedataextraction.com/blog/moldova-e-factura-requirements) (secondaire) |

- sfs.md, legis.md (dont l'ordre du SFS 317/2020, règlement de SIA e-Factura), monitorul.fisc.md et tender.gov.md refusent les accès automatisés : la liste du SFS et le communiqué de l'Agence des marchés publics n'ont été lus que dans les extraits d'un moteur de recherche. Le XSD de la facture n'est publié que dans la section Aide d'efactura.sfs.md, qui répond 403 hors session : ni `go generate` ni `conformance/fetch.sh` ne pourraient le télécharger, et aucun des dépôts publics trouvés (intégrations ERPNext, Odoo, passerelles REST) ne le reprend.
- La facture est signée dans la plateforme (signature mobile, carte MoldSign, signature automatisée pour les gros volumes), jusqu'à deux signatures côté fournisseur, ou envoyée déjà signée par l'API. Le guide semi-automatisé laisse la signature à l'interface web ; le guide d'intégration automatisé, que cite un avis du SFS sur monitorul.fisc.md, n'a été trouvé nulle part ailleurs. Aucun document public lisible ne donne le profil de signature.
- ZeRechnung ne prend pas en charge e-Factura ([#141](https://github.com/ritoon/zerechnung/issues/141), [PR #207](https://github.com/ritoon/zerechnung/pull/207)) : sans le XSD ni le profil de signature, lire, écrire ou valider le XML national reviendrait à interpréter un exemple du guide. Si le projet de loi est adopté, la facture B2G passera à EN 16931, que le jeu `EN16931` valide déjà. La transmission à SIA e-Factura reste hors périmètre.

## 11. Ce que cela implique pour ZeRechnung

ZeRechnung valide le CII (Factur-X, ZUGFeRD, XRechnung) et l'UBL 2.1, dont les CIUS néerlandaise, italienne, portugaise, roumaine, croate et serbe, la CIUS des collectivités locales irlandaises, les exigences slovaques de l'eFaktúra, les exigences albanaises et les règles grecques de Peppol BIS pour la facture B2B, lit, écrit et valide FatturaPA, Facturae, ebInterface, Finvoice, TEAPPSXML, e-arve, les données de facture d'Online Számla 3.0, e-SLOG 2.0, les factures FA(3) et FA_RR(1) du KSeF, dont il construit et contrôle aussi les codes QR, et les factures turques UBL-TR 1.2.1, dont il pose et vérifie aussi le cachet électronique financier, valide et lit OIOUBL 2.1, écrit, lit et contrôle les registres VERI\*FACTU et les fichiers TicketBAI, et, pour la réforme française, les rapports d'e-reporting et les statuts du cycle de vie (CDAR). Le tableau place les formats de cette page face aux jeux de règles de la branche `main`, détaillés sur [[Ce que valide ZeRechnung|Ce-que-valide-ZeRechnung]].

| Cas | Pays et formats | Dans ZeRechnung |
|---|---|---|
| Factur-X, ZUGFeRD, CII ou UBL avec les règles françaises ou allemandes | France ; Allemagne | jeux `FacturX`, `France`, `ChorusPro`, `Germany`, `GermanyProfile` |
| XRechnung 3.0.x | Allemagne ; Luxembourg (B2G) | jeu `Germany` (XRechnung 3.0.2, configuration du validateur KoSIT du 31/08/2026) |
| XRechnung 4.0 (EN 16931-1:2026) | Allemagne ; Luxembourg (B2G) | pas implémentée : seule la préversion du 15/09/2026 est publiée, sans schematron, XSD ni configuration du validateur. Une facture qui la déclare, avec l'identifiant BT-24 `urn:cen.eu:en16931:2026#compliant#urn:xeinkauf.de:kosit:xrechnung_4.0` de la préversion, reçoit `EN16931-EDITION-01` et aucune règle BR-DE ([#124](https://github.com/ritoon/zerechnung/issues/124), [PR #178](https://github.com/ritoon/zerechnung/pull/178)) |
| Peppol BIS Billing 3.0, avec les règles nationales que la spécification Peppol prévoit pour le Danemark, la Grèce, l'Islande, l'Italie, la Norvège, la Slovaquie et la Suède | Belgique, Danemark, Grèce (B2G, B2B), Irlande, Islande, Lettonie, Lituanie, Luxembourg, Norvège, Pays-Bas, Slovaquie, Suède ; UBL de l'Autriche et du Royaume-Uni (B2G) | jeu `Peppol` (release 3.1.0, appliquée avant sa date obligatoire du 22/02/2027) |
| Peppol BIS Self-Billing 3.0 : autofactures (389), notes de débit d'autofacturation (527) et avoirs d'autofacturation (261), que l'acheteur émet au nom du vendeur, en UBL | pays du réseau Peppol, dont la Slovaquie (eFaktúra, FAQ du 20/11/2026) | jeu `Peppol`, profil `PEPPOL-SELF-BILLING` reconnu au BT-24 (schematron Self-Billing 3.1.0 : 185 règles à la place de celles de Billing, sans règles nationales ni P0112) ; `ubl.Marshal` écrit l'identifiant et le processus de Self-Billing ; pas de syntaxe CII |
| NLCIUS (SI-UBL 2.0, NLCIUS-CII, G-rekening) | Pays-Bas | jeu `Netherlands` |
| CIUS-PT, en UBL | Portugal (B2G) | jeu `Portugal` (schematron CIUS-PT 2.1.1 de l'eSPap : règles BR-CIUS-PT et DT-CIUS-PT, et versions CIUS-PT des règles UBL et EN 16931, qui remplacent les artefacts CEN pour une facture CIUS-PT ; NIF contrôlé en avertissement) |
| ATCUD et QR code des factures | Portugal (toutes les factures) | paquet `atcud` : construction et lecture de l'ATCUD, contenu du QR code (champs A à S) construit depuis la facture, lu et contrôlé champ par champ ; paquet `qrcode` : symbole (niveau M, mode octet, version 9 au moins), rendu PNG et SVG ; l'apposition sur le document reste au logiciel de l'appelant ; un seul espace fiscal ; hors périmètre : PDF du serveur, signature des documents, certification, e-fatura, SAF-T (PT) ([PR #170](https://github.com/ritoon/zerechnung/pull/170)) |
| Swiss QR Code de la QR-facture | Suisse et Liechtenstein (section paiement des factures) | paquet `qrbill` : contenu construit depuis la facture (compte, créancier, montant, débiteur, référence QR ou Creditor Reference, informations de facturation S1), lu et contrôlé ligne par ligne selon les guides 2.4 et 2.3 de SIX ; symbole (niveau M, version 25 au plus) avec la croix suisse, rendu PNG et SVG ; la mise en page de la section paiement et du récépissé reste au logiciel de l'appelant ; hors périmètre : PDF du serveur, eBill, ordres de paiement ([PR #172](https://github.com/ritoon/zerechnung/pull/172)) |
| Registres VERI\*FACTU et QR code des factures | Espagne (logiciels de facturation, RD 1007/2023) | paquet `verifactu` : registres d'émission et d'annulation écrits, lus et contrôlés selon les schémas de l'AEAT 1.0 ; empreinte chaînée calculée et chaîne reçue vérifiée ; QR code construit, lu et contrôlé, avec les codes d'erreur de l'AEAT, symbole au niveau M ; hors périmètre : envoi à l'AEAT, signature XAdES des systèmes non VERI\*FACTU, registre d'événements, SII ([PR #180](https://github.com/ritoon/zerechnung/pull/180)) |
| Fichiers TicketBAI, code TicketBAI et QR code des factures | Espagne (Álava, Bizkaia, Gipuzkoa : logiciels de facturation) | paquet `ticketbai` : fichiers d'alta et d'anulación écrits, lus et contrôlés selon les schémas 1.2.2 ; chaînage au fichier précédent et chaîne vérifiée ; signature XAdES-EPES sous la politique du territoire, et vérification ; code TicketBAI (CRC-8) et QR code construits, lus et contrôlés, symbole au niveau M ; hors périmètre : envoi aux diputaciones (services web, LROE de Bizkaia), validations croisées des territoires, clé de contrôle du NIF ([PR #185](https://github.com/ritoon/zerechnung/pull/185)) |
| UBL de la solution publique de l'AEAT (annexe I de l'arrêté HAC/1028/2026) | Espagne (solution publique et copies fidèles) | `ubl.Parse` et `ubl.Marshal` : éléments BT-ES et BG-ES lus et écrits en UBL 2.1 quand BT-24 déclare l'extension de l'AEAT, QR VERI\*FACTU relié au paquet `verifactu` ; validation EN 16931 seulement (`EN16931-EDITION-01` pour l'édition 2026) ; hors périmètre : UBL 2.5 et ses cargos pour compte de tiers, règles métier de l'AEAT (brouillon), contrôle du NIF, envoi à l'AEAT ([PR #186](https://github.com/ritoon/zerechnung/pull/186)) |
| CIUS-RO, en UBL ou CII | Roumanie (B2G, B2B, B2C) | jeu `Romania` (schematron CIUS-RO 1.0.9 de l'ANAF : règles BR-RO et BR-DEC-RO, transposées en CII faute de schematron CII ; CIF contrôlé en avertissement) |
| eFaktúra : Peppol BIS Billing 3.0 en UBL, avec la transposition slovaque 1.13 | Slovaquie (B2B, B2G) | jeux `Peppol` et `Slovakia`, ajouté par `Auto` pour un vendeur établi en Slovaquie (SK-01 à SK-15 : adresses complètes, adresses électroniques 0245, IČ DPH, IČO, mentions légales BT-33, date du fait générateur, facture corrigée ; format du DIČ, de l'IČ DPH et de l'IČO), qui s'appliquent aussi aux autofactures et avoirs d'autofacturation de Peppol BIS Self-Billing ; TDD SK laissé aux points d'accès |
| Facture B2B grecque (décision A.1017/2020 : EN 16931 et règles métier de Peppol BIS Billing 3.0), en UBL | Grèce (B2B, émise par un prestataire certifié ou par timologio) | jeu `Peppol` quand BT-24 déclare Peppol BIS : règles grecques GR-R-001-1 à GR-R-010, GR-S-008-1 et GR-S-011 (numéro de facture en six segments, noms des parties, identifiants de TVA EL, adresse électronique 9933, MARK, URL de la facture) ; `ubl.Parse` et `ubl.Marshal` lisent et écrivent le MARK et l'URL (BG-24) ; une facture qui ne déclare qu'EN 16931 reçoit le jeu `EN16931` seul ; non couverts : champs marqués d'un astérisque par A.1017/2020, UID, chaîne d'authentification et QR code des prestataires (A.1112/2025), XML myDATA, transmission ([PR #188](https://github.com/ritoon/zerechnung/pull/188)) |
| CIUS des collectivités locales sur bon de commande (LGMA v1.5), en plus de Peppol BIS Billing 3.0, en UBL ou CII | Irlande (B2G, collectivités locales) | jeu `LGMA`, sur demande seulement, rien dans la facture ne désignant une collectivité locale (14 règles BR-IE : numéro de commande, adresses du vendeur et de l'acheteur irlandais, avoir de type 381 en erreur ; 10 éléments déconseillés en avertissement) ; non couverts : BR-IE-1, inapplicable tel que publié, CIUS sans bon de commande, CIUS du NSSO, réforme B2B de Revenue, dont les spécifications ne sont pas publiées ([PR #187](https://github.com/ritoon/zerechnung/pull/187)) |
| CIUS-HR et extension EXT-HR 2025, en UBL | Croatie (B2B, B2G) | jeu `Croatia` (schematron 1.0.0 de la Porezna uprava : règles HR-BR, listes HR-TB-2 et KPD ; extension HRFISK20Data contrôlée contre son XSD ; OIB des adresses électroniques en avertissement) |
| CIUS-RS et son extension, en UBL | Serbie (B2G, B2B, sur le SEF) | jeu `Serbia`, appliqué d'office quand BT-24 déclare la CIUS-RS (RS-01 à RS-38, écrites d'après la spécification du 22/08/2024, les listes des catégories de TVA et des codes d'exonération et les contrôles du SEF 3.14, faute de schematron : date d'exigibilité de la TVA, JBKJS, PIB, matični broj, adresses électroniques 9948, catégories, taux et codes d'exonération serbes, TVA en RSD d'une facture dans une autre devise) ; le jeu `EN16931` signale les exigences serbes qui contredisent EN 16931 ; les 17 exemples du SEF sont vérifiés sans être copiés ; hors périmètre : transmission au SEF, déclaration de TVA pré-remplie, bons de livraison électroniques ([PR #212](https://github.com/ritoon/zerechnung/pull/212)) |
| Exigences de l'instruction n° 20 du 01/06/2020 et de la spécification de base de la DPT, au-delà d'EN 16931, en UBL ou CII | Albanie (B2G, B2B) | jeu `Albania`, appliqué d'office quand BT-24 donne la spécification albanaise et ajouté par `Auto` pour un vendeur établi en Albanie (AL-01 à AL-11 : processus P1 à P12, numéro de facture de la fiscalisation, identifiants et adresses électroniques des parties, instructions de paiement, notes de facture, mention « Vetëfaturim » des autofactures, numéro de TVA `AL` suivi du NUIS) ; hors périmètre : fiscalisation, signature, échange par la plateforme centrale (CIS) ([PR #211](https://github.com/ritoon/zerechnung/pull/211)) |
| CIUS-IT, en UBL ou CII | Italie (B2G) | jeu `Italy` (*Regole tecniche* 2.7, appendices 2 et 3 : règles CIUS-IT et extensions EXT-IT de la facture domestique en UBL) |
| FatturaPA 1.2 (FPA12, FPR12) | Italie (B2G, B2B, B2C) | paquet `fatturapa` : lecture et écriture ; jeu `Schema` : XSD FatturaPA 1.2.4 ; contrôles du SDI sur le contenu qui ne demandent aucune de ses données (00300 à 00476) ; converti en UBL, le jeu `Italy` s'applique, règles des extensions EXT-IT comprises, et `ubl.Marshal` porte dans ces extensions les données FatturaPA que l'annexe 4.2 leur fait correspondre |
| Facturae 3.2, 3.2.1 et 3.2.2 | Espagne (B2G sur FACe, B2B) | paquet `facturae` : lecture des trois versions et écriture en 3.2.2, avec une correspondance EN 16931 propre au paquet ; jeu `Schema` : XSD de la version du document ; converti en UBL ou en CII, le jeu `EN16931` s'applique ; signature XAdES-EPES selon la politique de signature de Facturae v3.1 (`facturae.Sign`, `facturae.VerifySignature`, jeu `FACe`) ; pas de règles espagnoles, celles de l'AEAT n'étant qu'un brouillon |
| ebInterface 4.3, 5.0, 6.0 et 6.1 | Autriche (B2G fédéral sur e-Rechnung.gv.at ; B2B volontaire) | paquet `ebinterface` : lecture des quatre versions et écriture en 6.1, avec la correspondance EN 16931 d'AUSTRIAPRO ; jeu `Schema` : XSD de la version du document ; converti en UBL ou en CII, le jeu `EN16931` s'applique ; la 7.0, en préparation et alignée sur EN 16931-1:2026, n'est pas reconnue : sa prise en charge attend une spécification et un XSD publiés et versionnés, la correspondance avec EN 16931-1:2026 et des exemples utilisables ([PR #181](https://github.com/ritoon/zerechnung/pull/181), [PR #205](https://github.com/ritoon/zerechnung/pull/205)) |
| Finvoice 3.0 et 2.01 | Finlande (B2G, B2B, factures aux particuliers par les banques) | paquet `finvoice` : lecture des deux versions et écriture en 3.0, avec la correspondance EN 16931 de la liste de données de Finanssiala ; jeu `Schema` : XSD de la version du document ; converti en UBL ou en CII, le jeu `EN16931` s'applique ; Finvoice 1.3 et 2.0 ne sont pas reconnues ([PR #190](https://github.com/ritoon/zerechnung/pull/190)) |
| TEAPPSXML 3.0 | Finlande (B2G, B2B : format de l'opérateur Tieto) | paquet `teappsxml` : lecture et écriture, lots de plusieurs factures compris (`ParseAll`, `MarshalAll`), avec la correspondance EN 16931 de la table Finvoice 3.0 – TEAPPSXML 3.0 de Tieto ; jeu `Schema` : XSD 3.0 de Tieto et valeurs lisibles (TX-01) ; converti en UBL ou en CII, le jeu `EN16931` s'applique ; TEAPPSXML 2.x n'est pas reconnu ([PR #195](https://github.com/ritoon/zerechnung/pull/195)) |
| e-arve 1.2 et 1.2.EN (EVS 923) | Estonie (B2B, B2G) | paquet `earve` : lecture des deux versions et écriture en 1.2.EN, avec la correspondance EN 16931 de la liaison syntaxique de l'ITL ; jeu `Schema` : XSD 1.2.EN de l'ITL, qui admet la 1.2 ; converti en UBL ou en CII, le jeu `EN16931` s'applique ; hors périmètre : fichiers bancaires, opérateurs, déclaration de TVA XBRL GL ([PR #189](https://github.com/ritoon/zerechnung/pull/189)) |
| Online Számla 3.0 : données de facture déclarées à la NAV (`InvoiceData`) | Hongrie (déclaration en temps réel : B2B, B2C, livraisons intracommunautaires et exportations) | paquet `onlineszamla` : lecture et écriture, avec une correspondance EN 16931 propre au paquet (montants en forints, contenu de TVA et codes produits dans `invoice.Hungary`) ; jeu `Schema` : XSD 3.0 de la NAV et valeurs lisibles (OSZ-01) ; converti en UBL ou en CII, le jeu `EN16931` s'applique ; hors périmètre : API de la NAV, annulation technique, eÁFA ; validations métier de la NAV non reprises ([PR #191](https://github.com/ritoon/zerechnung/pull/191)) |
| e-SLOG 2.0 (INVOIC D01B de la GZS) | Slovénie (B2B, B2G) | paquet `eslog` : lecture et écriture, avec la correspondance EN 16931 de l'annexe A de la documentation d'août 2020 et les extensions nationales dans `invoice.Slovenia` ; jeu `Schema` : XSD `eSLOG20_INVOIC_v200` de la GZS et valeurs lisibles (ESLOG-01) ; converti en UBL ou en CII, le jeu `EN16931` s'applique ; hors périmètre : messages de réponse du règlement d'application du ZIERDED, transmission par l'UJP et les prestataires ([PR #194](https://github.com/ritoon/zerechnung/pull/194)) |
| KSeF : facture structurée FA(3) et facture VAT RR FA_RR(1) | Pologne (B2B, B2G ; B2C facultatif) | paquet `ksef` : lecture et écriture des deux structures, avec une correspondance EN 16931 propre au paquet (groupes de taux, codes GTU, annotations et tiers dans `invoice.Poland`) ; FA_RR(1) en autofacture dont la TVA est le remboursement forfaitaire, montant dû en toutes lettres écrit ; jeu `Schema` : XSD FA(3) et FA_RR(1) du ministère des Finances et valeurs lisibles (KSF-01) ; règles de la brochure FA(3), KSF-03 à KSF-20, quels que soient les jeux ; converti en UBL ou en CII, le jeu `EN16931` s'applique ; hors périmètre : API du KSeF, numéro KSeF, contrôles à la réception, règles de la brochure FA_RR(1), JPK ([PR #196](https://github.com/ritoon/zerechnung/pull/196), [PR #202](https://github.com/ritoon/zerechnung/pull/202)) |
| Codes QR du KSeF | Pologne (visualisation d'une facture du KSeF) | paquet `ksef` : code I construit depuis le fichier d'une facture FA(3) (NIP du vendeur, date, SHA-256) et comparé à un fichier ; code II d'une facture émise hors ligne, signé et vérifié en RSASSA-PSS ou ECDSA P-256 ; adresses lues et contrôlées champ par champ ; symbole au niveau M, rendu PNG et SVG ; l'apposition sur la visualisation reste au logiciel de l'appelant ; hors périmètre : ce que seul le KSeF sait (réception de la facture, validité du certificat, droits de l'émetteur) ([PR #197](https://github.com/ritoon/zerechnung/pull/197)) |
| OIOUBL 2.1 (factures et avoirs) | Danemark (B2G sur NemHandel ; B2B volontaire) | jeu `Denmark` (schematron OIOUBL 1.17.2 d'Erhvervsstyrelsen : 603 règles F-INV, F-CRN, F-LIB et W-*), appliqué quels que soient les jeux, avec le XSD UBL 2.1 et sans les règles d'EN 16931 ; lecture dans le modèle avec son sens danois (`ubl.Parse`), pas d'écriture ; Nemhandel Faktura (4), pas encore publiée, n'est pas couverte ([PR #182](https://github.com/ritoon/zerechnung/pull/182), [PR #184](https://github.com/ritoon/zerechnung/pull/184)) |
| UBL-TR 1.2.1 (e-Fatura, e-Arşiv) et cachet électronique financier (mali mühür) | Turquie (B2B entre utilisateurs inscrits ; factures e-Arşiv aux autres destinataires) | paquet `ubltr` : lecture et écriture, avec les données turques dans `invoice.Turkey` ; jeu `Schema` : XSD UBL-TR 1.2.1 de la GİB et valeurs lisibles (UBLTR-01) ; jeu `Turkey`, quels que soient les jeux : les 75 règles du schematron UBL-TR de la GİB (131 assertions, en erreur) et, pour une facture signée, la vérification du cachet (TR-SIG-02 à TR-SIG-08) ; cachet XAdES-BES posé et vérifié (`ubltr.Sign`, `ubltr.VerifySignature`) ; converti en UBL ou en CII, le jeu `EN16931` s'applique ; le serveur HTTP ne reconnaît pas encore UBL-TR (en revue dans la [PR #219](https://github.com/ritoon/zerechnung/pull/219)) ; hors périmètre : transmission à la GİB ou par un intégrateur privé, réponses applicatives, e-İrsaliye, e-Defter ([PR #213](https://github.com/ritoon/zerechnung/pull/213), [PR #214](https://github.com/ritoon/zerechnung/pull/214), [PR #215](https://github.com/ritoon/zerechnung/pull/215)) |
| Rapports d'e-reporting (flux 10) | France (transactions internationales et B2C, paiements des prestations de services) | paquet `ereporting`, lecture et écriture des rapports de transactions et de paiements ; jeu `Schema` : XSD du flux 10 de France_RFE 1.4.0.04 et valeurs lisibles (ER-01) ; les 150 règles du schematron `Flux10.sch` du PPF, quels que soient les jeux ([PR #171](https://github.com/ritoon/zerechnung/pull/171)) ; transmission par la plateforme agréée |
| Statuts du cycle de vie de la réforme française (CDAR D22B) | France (B2B) | paquet `cdar` : lecture, écriture, statuts 200 Déposée et 213 Rejetée construits ; jeu `Schema` : XSD CDAR D22B de France_RFE 1.4.0.04 ; règles BR-FR-CDV, quels que soient les jeux ; échange des statuts par les plateformes agréées ; mode plateforme agréée : `validate.Options.Platform`, et motifs du statut 213 tirés des constats par `cdar.RejectReason` ([PR #179](https://github.com/ritoon/zerechnung/pull/179)) |
| EN 16931 en UBL ou en CII, sans règles nationales | Espagne (B2B en UBL ou CII entre plateformes privées), Bulgarie (projet), Chypre, Malte, Liechtenstein ; B2G de l'Estonie, de la Hongrie et de la Tchéquie ; Moldavie (B2G, selon le projet de loi du 17/02/2026) | jeu `EN16931` (artefacts CEN 1.3.17) |
| ISDOC 6.0.2 | Tchéquie (B2B, B2G, facultatif) | pas pris en charge ([#137](https://github.com/ritoon/zerechnung/issues/137)) |
| e-Factura : XML national de SIA e-Factura | Moldavie (B2G, B2B pour les contribuables listés) | pas pris en charge : le XSD n'est servi qu'aux utilisateurs connectés et le profil de signature n'est pas publié ([#141](https://github.com/ritoon/zerechnung/issues/141), [PR #207](https://github.com/ritoon/zerechnung/pull/207)) |
| e-Faktura : document JSON de l'UJP, signé en JWS | Macédoine du Nord (en test ; projet de loi) | pas pris en charge : attend une loi adoptée et une spécification stable ([#140](https://github.com/ritoon/zerechnung/issues/140), [PR #210](https://github.com/ritoon/zerechnung/pull/210)) |
| Facture fiscale de TVA (податкова накладна), enregistrée dans le ЄРПН | Ukraine (B2B entre assujettis à la TVA) | hors périmètre : document fiscal, signé et chiffré selon des algorithmes que la bibliothèque standard de Go n'implémente pas ([#145](https://github.com/ritoon/zerechnung/issues/145), [PR #209](https://github.com/ritoon/zerechnung/pull/209)) |
| Messages de fiscalisation (`e-fiskalizacija`) | Monténégro (B2C, B2B) | pas pris en charge ; facture électronique structurée sans loi ([#143](https://github.com/ritoon/zerechnung/issues/143), [PR #208](https://github.com/ritoon/zerechnung/pull/208)) |

EN 16931-1:2026 et les liaisons CEN/TS 16931-3-2 et 3-3 de 2026 entraîneront de nouveaux artefacts de validation, dont dépendent aussi XRechnung 4.0, ebInterface 7.0, Nemhandel Faktura (4) et la prochaine version de Factur-X. La durée pendant laquelle l'édition 2017 restera admise n'est pas encore publiée.

## 12. Points ouverts

1. **Pologne** : le report des sanctions du KSeF au 01/01/2028 attend le Sénat et le Président ; d'ici là, la date légale reste le 01/01/2027.
2. **Slovaquie** : le projet de loi n° 1454 (déclaration côté acheteur supprimée, tolérance sur les sanctions jusqu'au 31/03/2027 ou au 30/06/2027) n'est pas encore adopté.
3. **Espagne** : le report de VERI\*FACTU à octobre 2028 est annoncé mais pas publié ; les dates légales restent le 01/01/2027 et le 01/07/2027.
4. **Portugal** : les reports au 31/12/2027 dépendent du vote du budget 2027, prévu le 24/11/2026.
5. **Grèce** : un nouveau report de la phase 2 est demandé. Le format B2B est celui de la décision A.1017/2020, qu'aucun texte de 2026 ne cite. La sérialisation de l'UID, de la chaîne d'authentification et du QR code des prestataires (A.1112/2025) est renvoyée aux spécifications de l'AADE, dont le site refuse les accès automatisés.
6. **Textes en cours d'adoption ou en consultation**, aux dates susceptibles de bouger : Belgique (e-reporting), Bulgarie, Luxembourg, Pays-Bas, Macédoine du Nord, Lettonie (loi TVA), Moldavie (projet de loi du 17/02/2026 sur la facturation électronique dans les marchés publics).
7. **EN 16931-1:2026** : la Commission n'a pas encore publié la référence au Journal officiel ni la durée de transition.
8. **Royaume-Uni** : la norme de contenu n'est pas choisie ; Peppol est seulement confirmé comme réseau.
9. **Danemark** : le calendrier de Nemhandel Faktura (4) dépend de la publication de Peppol BIS 4.
10. **Hongrie** : aucune date légale pour la facture B2B ; l'eÁFA obligatoire n'est qu'une proposition.
11. **Sources encore partielles** :
    - Moldavie : sfs.md, legis.md, monitorul.fisc.md et tender.gov.md refusent les accès automatisés, et le XSD d'e-Factura n'est servi qu'aux utilisateurs connectés. La section repose sur le guide semi-automatisé du SFS, le manuel de 2013, le projet de loi du ministère des Finances, des extraits de moteur de recherche et des sources secondaires. La date du 01/10/2026 pour une obligation B2B, reprise par plusieurs éditeurs, ne correspond à aucun texte publié.
    - Monténégro : la facture électronique structurée n'a ni loi ni source officielle. vatupdate.com, vatcalc.com, bankar.me et me.ekapija.com refusent les accès automatisés, et le texte adopté du programme 2027-2031 n'a pas été trouvé.
    - Albanie : les dates de 2021 viennent d'un cabinet. Depuis octobre 2026, les spécifications de la facture électronique répondent 404 sur le site de la DPT : elles n'ont été lues que dans une copie publique.
    - Macédoine du Nord : le wiki de la spécification, la plateforme de test et ENER ne répondaient pas le 05/12/2026. La page API n'a été lue que dans une copie publique, non vérifiée sur l'original.
    - Ukraine : tax.gov.ua refuse les téléchargements automatisés (403).

## 13. Méthode et sources

- **Recherche** : menée en novembre 2026, pays par pays, à partir des textes officiels (journaux officiels, administrations fiscales, plateformes publiques, organismes de normalisation, autorités Peppol). Chaque lien a été ouvert pour vérifier qu'il répond et qu'il dit ce que le tableau affirme, sauf les pages moldaves signalées comme telles. Quand un site officiel refusait les accès automatisés (AADE en Grèce, ministère des Finances lituanien, nra.bg, regjeringen.no, sites moldaves, entre autres), une source secondaire a été retenue et signalée comme telle. Une seconde passe, le 21/11/2026, a remplacé par des sources officielles les sources secondaires de Chypre, Malte, la Lituanie, l'Albanie, la Bosnie-Herzégovine et l'Ukraine.
- **Sources transversales** :
  - [Commission européenne, eInvoicing](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eInvoicing) et [fiches pays 2026](https://ec.europa.eu/digital-building-blocks/sites/spaces/einvoicingCFS/pages/956171270/2026+eInvoicing+Country+factsheets)
  - [Commission européenne, VAT in the Digital Age](https://taxation-customs.ec.europa.eu/taxation/vat/vat-digital-age-vida_en)
  - [EUR-Lex, directive 2014/55/UE](https://eur-lex.europa.eu/eli/dir/2014/55/oj) et [directive (UE) 2025/516](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=OJ:L_202500516)
  - [OpenPeppol, autorités Peppol nationales](https://peppol.org/members/peppol-authorities/) et [Peppol BIS Billing 3.0](https://docs.peppol.eu/poacc/billing/3.0/)
  - [ConnectingEurope/eInvoicing-EN16931](https://github.com/ConnectingEurope/eInvoicing-EN16931/releases) (artefacts de validation CEN)
- **Mise à jour** : les calendriers changent souvent. Avant de vous fier à une date, vérifiez la référence du pays concerné.
