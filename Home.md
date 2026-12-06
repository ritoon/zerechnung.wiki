Welcome to the wiki of ZeRechnung, a Go package that creates, reads and validates Factur-X, ZUGFeRD and XRechnung e-invoices. The [README](https://github.com/ritoon/zerechnung#readme) gets you started; these pages hold the details.

## Guides

- [[Creating invoices|Creating-invoices]]: `Create` and `Embed` step by step, PDF/A requirements, supporting documents, `/AFRelationship` by country, French VAT on debits.
- [[Reading invoices|Reading-invoices]]: reading PDFs, CII and UBL, how unknown data is kept, converting between CII and UBL, FatturaPA, Facturae, ZUGFeRD 1.0.
- [[Validating invoices|Validating-invoices]]: options and rule sets, Factur-X or CEN rules, profiles by country, Leitweg-ID, Chorus Pro, Peppol, NLCIUS, command line.
- [[Coverage and accuracy|Coverage-and-accuracy]]: supported profiles, every rule set with its source, results against KoSIT, Mustang and the Dutch validators, limitations.
- [[Testing]]: running the tests, fuzzing, and the conformance suite against the official artefacts.
- [[License and provenance|License-and-provenance]]: the official artefacts the rules come from, with their versions and licenses.

## By country

Usage guides written in each country's language, with invoices typical of that country:

- **France** : [[Facturer en France|Facturer-en-France]], la facture Factur-X selon la réforme, la micro-entreprise en franchise en base et Chorus Pro.
- **Deutschland**: [[E-Rechnungen in Deutschland|E-Rechnungen-in-Deutschland]], XRechnung mit Leitweg-ID und Skonto, ZUGFeRD zwischen Unternehmen, auch für Kleinunternehmer.
- **Nederland**: [[E-facturen in Nederland|E-facturen-in-Nederland]], NLCIUS voor de overheid, btw verlegd en de G-rekening.
- **Italia**: [[Fatturazione elettronica in Italia|Fatturazione-elettronica-in-Italia]], FatturaPA con ritenuta e cassa previdenziale, regime forfettario, fatture alla PA.
- **España**: [[Facturación electrónica en España|Facturación-electrónica-en-España]], Facturae para FACe con los códigos DIR3, retención de IRPF y anticipos, conversión a UBL y CII.

[[Guides par pays|Guides-par-pays]] lists them and sets out how they are written.

## En français

Bienvenue sur le wiki de **ZeRechnung**, un package Go pour lire, valider et produire des factures électroniques Factur-X (et ZUGFeRD, XRechnung) à partir d'un PDF existant.

- **[[Pourquoi ce projet|Pourquoi-ce-projet]]** : le contexte réglementaire (France, Allemagne, Royaume-Uni), ce qui manque dans l'écosystème Go, le périmètre et les objectifs du package.
- **[[Ce que valide ZeRechnung|Ce-que-valide-ZeRechnung]]** : les normes et jeux de règles appliqués aujourd'hui par la branche `main`, en CII et en UBL 2.1 (schémas Factur-X 1.09.2 et UBL 2.1, EN 16931 1.3.17, Factur-X, BR-FR, BR-DE, Peppol, Chorus Pro, conteneur PDF/A), avec la version de chaque artefact, le nombre de règles, les profils, les limites et les tests sur le corpus officiel.
- **Comparaison avec les autres librairies** : temps de réponse, allocations par appel, exactitude sur le corpus officiel et normes appliquées, face aux librairies Go et à celles de huit autres langages, sont dans le dépôt [ritoon/invoice-bench](https://github.com/ritoon/invoice-bench) depuis le 6 décembre 2026, et sa dernière campagne sur son site, [ritoon.github.io/invoice-bench](https://ritoon.github.io/invoice-bench/) ; les pages [[Benchmarks]] et [[Benchmarks : autres langages|Benchmarks-autres-langages]] y renvoient.
- **[[Grille de la norme|Grille-de-la-norme]]** : les 151 critères tirés des textes officiels (Factur-X 1.09.2, EN 16931, réforme française, XRechnung, Peppol, NLCIUS, CIUS-IT, Facturae, VERI\*FACTU, TicketBAI, CIUS-PT, CIUS-RO, eFaktúra, CIUS-HR, QR-facture suisse, ebInterface, OIOUBL, CIUS des collectivités locales irlandaises, Finvoice, TEAPPSXML, facture B2B grecque, e-arve, Online Számla, e-SLOG, KSeF FA(3) et FA_RR(1), codes QR du KSeF, règles albanaises, CIUS-RS, UBL-TR et son cachet, e-Faktura, e-Factura), ce que ZeRechnung en couvre et ce qui lui reste à faire.
- **[[Normes européennes par pays|Normes-européennes-par-pays]]** : pour chaque pays d'Europe (UE, EEE, Suisse, Royaume-Uni, Balkans occidentaux, Turquie, Ukraine, Moldavie), les normes et obligations de facturation électronique obsolètes, en vigueur et en cours de mise en place (B2G, B2B, e-reporting), avec leurs dates, un calendrier des prochaines échéances et les liens vers les textes officiels.

Recherche menée en novembre 2026 ; les versions de référence sont indiquées sur chaque page.
