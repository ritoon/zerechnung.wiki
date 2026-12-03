What ZeRechnung supports, how it compares with the reference validators, and what it does not do yet. A longer analysis in French, criterion by criterion, is on [[Grille de la norme|Grille-de-la-norme]] and [[Ce que valide ZeRechnung|Ce-que-valide-ZeRechnung]].

## Contents

- [Profiles](#profiles)
- [Rule sets](#rule-sets)
- [Measured accuracy](#measured-accuracy)
- [PDF and XML readers](#pdf-and-xml-readers)
- [Limitations](#limitations)

## Profiles

| Profile | Read | Write | Schema | Profile rules |
|---|---|---|---|---|
| MINIMUM | yes | yes | yes | yes |
| BASIC WL | yes | yes | yes | yes |
| BASIC | yes | yes | yes | yes |
| EN 16931 | yes | yes | yes | yes |
| EXTENDED | yes | yes | yes | yes |
| XRECHNUNG (CII) | yes | yes | full CII D16B schema, like the KoSIT validator | yes; BR-DE applied automatically |
| EXTENDED-CTC-FR | yes | yes | EXTENDED schema, included in the CII D22B schema of the FNFE-MPE package | yes; the FNFE-MPE EXTENDED-CTC-FR schematrons in CII and UBL, business rules (BR-FREXT) included; BR-FR on request (`France` or `Auto`) |
| PEPPOL (CII) | yes | yes | EN 16931 schema | yes; Peppol rules applied automatically |
| PEPPOL-SELF-BILLING (UBL only) | yes | yes, with the Self-Billing BT-24 and BT-23 by default | UBL 2.1 schema | n/a; the Peppol rules of Self-Billing 3.1.0 applied automatically, instead of those of Billing; a CII invoice that declares it gets the CII rules of Billing |
| NLCIUS (CII) | yes | yes | EN 16931 schema | yes; BR-NL applied automatically |
| CIUS-IT (CII) | yes | yes | EN 16931 schema | yes; CIUS-IT rules (BR-IT) applied automatically |
| CIUS-PT (UBL only) | yes | yes | UBL 2.1 schema | n/a; CIUS-PT rules (BR-CIUS-PT, DT-CIUS-PT) applied automatically, and the UBL and EN 16931 rules of its schematron instead of the CEN artefacts; a CII invoice that declares it gets PT-SYNTAX-01 |
| CIUS-RO (UBL and CII) | yes | yes | UBL 2.1 or EN 16931 CII schema | n/a; CIUS-RO rules (BR-RO, BR-DEC-RO) applied automatically, on the UBL document as the ANAF schematron says, transposed to CII |
| CIUS-HR (UBL only) | yes | yes | UBL 2.1 schema, and the Croatian extension `HRFISK20Data` against its schema | n/a; CIUS-HR rules (HR-BR) applied automatically, on the UBL document as the schematron of the Porezna uprava says; a CII invoice that declares it gets HR-SYNTAX-01 |
| FatturaPA 1.2 (FPA12, FPR12) | yes (as CIUS-IT) | yes | FatturaPA 1.2.4 schema, except the content of the XML signature, with the same verdicts as xmllint; the 40 SDI controls on the content that need none of the SDI data (00300 to 00476) | through UBL or CII: CIUS-IT rules once written with `ubl.Marshal` or `cii.Marshal`, and those of the Italian extensions (BR-IT-DE) in UBL |
| Facturae 3.2, 3.2.1, 3.2.2 | yes | yes (3.2.2) | schema of its version, except the content of the XML signature and of the extensions; values readable (FE-01); the signature under the FACe set | through UBL or CII: EN 16931 rules once written with `ubl.Marshal` or `cii.Marshal` (warning FE-02) |
| ZUGFeRD 1.0 (BASIC, COMFORT, EXTENDED) | yes (as BASIC, EN 16931, EXTENDED) | no: written back as Factur-X | minimal structural check (ZF1-01 to ZF1-03) | n/a: predates EN 16931 (warning ZF1-04) |
| E-reporting report (flux 10, France) | yes | yes | the five XSD of the flux 10 of France_RFE 1.4.0.04, with the same verdicts as xmllint; values readable (ER-01) | n/a: a report is not an invoice; the 150 rules of the PPF on its content (schematron `Flux10.sch`) apply whatever the sets |
| CDAR D22B statuses of the life cycle, France (CDV) | yes | yes, and builds the statuses 200 Déposée and 213 Rejetée | CDAR D22B "uncoupled" schema of France_RFE 1.4.0.04 | n/a; the BR-FR-CDV rules apply whatever the sets |
| ATCUD and QR code (Portugal) | yes (`atcud.ParseCode`, `atcud.Parse`) | yes (`atcud.New`, `atcud.Build`, the symbol in PNG, SVG or an image) | n/a: not an XML document | n/a: not an invoice; `atcud.Check` reports one `*FieldError` per field of the QR code (A to S), against the AT specifications 1.1 |
| Swiss QR Code of the QR-bill (Switzerland, Liechtenstein) | yes (`qrbill.Parse`, `qrbill.ParseS1`) | yes (`qrbill.Build`, the symbol with the Swiss cross in PNG or SVG) | n/a: not an XML document | n/a: not an invoice; `qrbill.Parse` and `Bill.Check` report one `*FieldError` per faulty line (1 to 34), against the Implementation Guidelines 2.4 or 2.3 of SIX |
| UBL 2.1 (EN 16931, XRECHNUNG, PEPPOL, NLCIUS, CIUS-IT) | yes | yes | UBL 2.1 schema (Invoice, CreditNote), except the content of extensions | n/a; BR-DE (UBL schematron) applied automatically for XRECHNUNG, Peppol (UBL schematron) for PEPPOL, BR-NL (SI-UBL 2.0 schematron) for NLCIUS, BR-IT with the rules of the Italian extensions (BR-IT-DE) for CIUS-IT, BR-FR (UBL schematron) on request |

### XRECHNUNG in CII

A CII XRECHNUNG invoice is checked, as in the KoSIT validator, against the full UN/CEFACT CII D16B schema of its configuration (XRechnung 3.0.2). D16B elements outside the EN 16931 set are accepted there, and the CII-SR rules report them. Only one reference to a preceding invoice (BG-3) is allowed, so `cii.Marshal` writes only one for XRECHNUNG.

### EXTENDED-CTC-FR

An EXTENDED-CTC-FR invoice gets, instead of the CEN rules, those of the FNFE-MPE schematron of its syntax (France_RFE 1.4.0.04), with its identifiers, severities and messages. In CII, `EXTENDED-CTC-FR-CII.sch`: 763 rules, that is 228 business rules (35 BR-FREXT among them), 434 CII-SR (38 blocking), 92 CII-DT and 9 rules of its own (CII-FREXT-SR, CII-EXT-DT-018, CII-FREXT-DT-024, CII-FREXTDT-027). In UBL, `EXTENDED-CTC-FR-UBL.sch`: 953 rules, that is 242 business rules (61 BR-FREXT), 636 UBL-CR, 47 UBL-SR, 24 UBL-DT and 4 rules of its own. On top of the CEN rules it keeps, the schematron checks DETAIL, GROUP and INFORMATION sub-lines, totals and VAT breakdowns with a tolerance of 0.01 per amount, the presence of VAT categories and a blocking BR-CO-25; it replaces the code lists, and in UBL renames the L and M categories (BR-AF, BR-AG) and drops 112 CEN rules. Data that EXTENDED-CTC-FR allows is not reported: line notes with a subject, type and measure of an item characteristic, order reference and Incoterm at line level, exemption reason on an allowance or charge, credit transfer without an account, several payment cards or mandates, an attachment without MIME type or file name, contract reference type...

It is still checked against the EXTENDED schema, which is included in the CII D22B schema the FNFE-MPE package uses to validate CII invoices (the tests verify this), and not against D22B, which the FNFE completes with its whole schematron.

The EXTENDED schema is stricter than the FNFE, whose package knows EXTENDED-CTC-FR only in CII and UBL, not in Factur-X. Out of 2,931 variants of the 5 EXTENDED-CTC-FR examples of France_RFE (each element removed or duplicated, targeted mutations on the syntax rules), 125 are accepted by the FNFE (valid against D22B, no blocking rule) but rejected by the EXTENDED schema. They have two contents in a note, two item descriptions or payment terms descriptions, a second `BusinessProcessSpecifiedDocumentContextParameter`, a description in the delivery terms, and even no document totals (BG-22), which the FNFE schematron does not block.

## Rule sets

| Set | Rules | Reference |
|---|---|---|
| Schema | 11 checks (elements, order, cardinalities, attributes, namespaces, types, closed lists, fixed values) | Factur-X 1.09.2 XSD (ZUGFeRD 2.5.2), UN/CEFACT CII D16B XSD from the KoSIT XRechnung 3.0.2 configuration (XRECHNUNG) OASIS UBL 2.1 XSD (Invoice, CreditNote), with the Croatian extension `HRExtensionAggregateComponents-1`, and UN/CEFACT CDAR D22B XSD of France_RFE 1.4.0.04 (statuses of the life cycle), compiled into Go tables |
| EN 16931 | 793 assertions (328 errors, 465 warnings): BR, BR-CO, BR-CL, BR-DEC, rules per VAT category (BR-S, BR-Z, BR-E, BR-AE, BR-IC, BR-IG, BR-IP, BR-G, BR-O, BR-AF, BR-AG, BR-B), CII-SR, CII-DT. For EXTENDED-CTC-FR, the 763 rules of the FNFE-MPE CII schematron (317 errors, 446 warnings) replace the CEN's: business rules (228, BR-FREXT included), CII-SR (434), CII-DT (92), CII-FREXT and CII-EXT (9) | CEN TC 434 artefacts v1.3.17 (CII); FNFE-MPE EXTENDED-CTC-FR-CII schematron v1.4.0.04 |
| EN 16931 (UBL) | Same business rules, with the contexts and tests of the UBL artefacts (categories L and M, tolerances, BR-DEC on text, UBL-specific code lists); 759 syntax rules (62 errors, 697 warnings): UBL-CR (678), UBL-SR (57), UBL-DT (24). For EXTENDED-CTC-FR, the 953 rules of the FNFE-MPE UBL schematron (276 errors, 677 warnings): business rules (242, BR-FREXT included), UBL-CR (636), UBL-SR (47), UBL-DT (24), UBL-FREXT and CII-FREXT (4) | CEN TC 434 artefacts v1.3.17 (UBL); FNFE-MPE EXTENDED-CTC-FR-UBL schematron v1.4.0.04 |
| Factur-X | 544 rules (523 errors, 21 warnings): profile identification (BT-24), assertions of the MINIMUM and BASIC WL schematrons, unused elements per profile; code lists of the BASIC (48), EN 16931 (58) and EXTENDED (209) schematrons; BR-FXEXT rules of EXTENDED (line sub-types and groupings, totals with tolerance, logistics charges and third-party charges, VAT breakdown per category, rate and exemption reason) | Factur-X 1.09 schematrons (MINIMUM, BASIC WL); Factur-X 1.09.2 schematrons and code lists (BASIC, EN 16931, EXTENDED); Factur-X 1.09.2 EXTENDED XSLT (ZUGFeRD 2.5.2) |
| France (BR-FR) | 59 rules, 170 assertions in CII, 173 in UBL: SIREN/SIRET, electronic addresses, mandatory mentions, billing frames, multi-seller; 3 checks of admitted profiles (FR-PROFILE) | FNFE-MPE schematrons v1.4.0.04 (CII and UBL) |
| Germany (BR-DE) | 52 assertions in CII, 57 in UBL (BR-DE, BR-DE-CVD, BR-DEX, BR-TMP; PEPPOL-EN16931-R043 in UBL); BMF profile check (DE-PROFILE-01); Leitweg-ID and GEBA format and check digits (DE-LEITWEG-01, DE-LEITWEG-02, DE-GEBA-01, DE-GEBA-02) | KoSIT XRechnung 3.0.2 schematrons (CII and UBL); BMF; Leitweg-ID Formatspezifikation 2.0.2; GEBA Formatspezifikation 1.0.1 |
| Peppol BIS Billing 3.0 and Self-Billing 3.0 | CII: 94 rules (80 errors, 14 warnings); UBL: 294 assertions (264 errors, 30 warnings), 201 of them UBL-only, among which the 120 cardinality rules PEPPOL-EN16931-R141 to R276. PEPPOL-EN16931-R, PEPPOL-COMMON-R (identifiers by ICD scheme; Belgian, Dutch and Luxembourgish VAT identifiers), restricted code lists, national rules NO, DK, IT, SE and NL, and in UBL GR, IS, DE and SK. Self-Billing (UBL): 185 assertions (178 errors, 7 warnings), all with identifiers of Billing, applied to a PEPPOL-SELF-BILLING invoice instead of those of Billing: R004 and R007 on the Self-Billing identifier and process, P0100 and P0101 on type codes 389, 527 and 261, no national rules nor P0112 | Peppol BIS Billing 3.1.0 schematrons (`PEPPOL-EN16931-CII.sch` and `PEPPOL-EN16931-UBL.sch`, commit `7f776f3` of branch `2026-Q4-QA2`), applied before their mandatory date of 22/02/2027; Peppol BIS Self-Billing 3.1.0 schematron (`PEPPOL-EN16931-UBL-SB.sch` of 23/11/2026) |
| Netherlands (BR-NL) | CII: 32 assertions (10 errors, 22 warnings); UBL: 43 assertions (22 errors, 21 warnings), including the SI-UBL 2.0 version check (BII2-T10-R001, SI-V20-INV-R000) and the 8 G-account rules (BR-GA-0 to BR-GA-7). KVK and OIN identifiers, buyer and order references, addresses, document types, payment means, G-account, discouraged data, empty elements | NPa artefacts of 2026-05-21: NLCIUS-CII 1.0.3.13 (`NLCIUS-CII-validation.sch`), SI-UBL 2.0.3.13 (`si-ubl-2.0.sch`, `si-ubl-2.0-nlcius.sch`), G-account extension 1.0.2.13 (`si-ubl-2.0-ext-gaccount.sch`) |
| Italy (BR-IT, SDI) | 149 rules (141 errors, 8 warnings): 59 of the 61 CIUS-IT rules of appendix 2 (lengths and character sets, addresses and provinces, identifiers, payment means, VAT categories, split payment); the 45 rules of the Italian extensions of appendix 3 (BR-IT-DE), on the UBL extensions and elements of the domestic invoice of a seller in Italy (BR-IT-DE-052 in CII too); the specification identifier check (IT-PROFILE-01); Partita IVA and Codice Fiscale formats and check characters (IT-PIVA-01/02, IT-CF-01/02); the 40 SDI controls on the content of a FatturaPA document that need none of the SDI data, under their codes (00300 to 00476) | Italian technical rules 2.7 (*Regole tecniche*, art. 3 d.lgs. 148/2018), appendices 2 and 3, written from their tables (no official schematron); code lists of the FatturaPA 1.2.4 schema; extension URIs of the AgID documentation; FatturaPA technical specifications 1.9.1 and 1.10, appendix 1 |
| Portugal (CIUS-PT) | 372 rules (367 errors, 5 warnings): the 355 rules of the CIUS-PT itself, all errors (65 BR-CIUS-PT on mandatory data, 290 DT-CIUS-PT on lengths, formats, Portuguese codes and structured notes); 14 EN 16931 rules the schematron adds to the CEN's; PT-SYNTAX-01; NIF format and check digit as warnings (PT-NIF-01/02). For a CIUS-PT invoice, the 799 UBL and EN 16931 rules of the schematron, in their CIUS-PT versions (Portuguese codes, ±1.00 tolerance on the totals), replace the CEN artefacts in the EN 16931 set | eSPap CIUS-PT 2.1.1 schematron (`urn_feap.gov.pt_CIUS-PT_2.1.1.sch`, 1,155 assertions), reproduced by `go generate` and evaluated by a pure Go XPath 2.0 interpreter |
| Romania (CIUS-RO) | 123 rules (121 errors, 2 warnings): the 121 rules of the ROmodel pattern, all errors (100 BR-RO on the specification identifier, document types, VAT currency, party identifiers, addresses, county codes and Bucharest sectors, dates, maximum lengths and repetitions; 21 BR-DEC-RO on decimals); CIF format and check digit as warnings (RO-CIF-01/02) | ANAF CIUS-RO 1.0.9 schematron (`EN16931-CIUS_RO-UBL-validation.sch`, ROmodel pattern), reproduced by `go generate` and evaluated by the XPath 2.0 interpreter of the CIUS-PT; own transposition to CII, as ANAF publishes no CII schematron |
| Slovakia (eFaktúra) | 15 rules (SK-01 to SK-15), all errors in the catalogue; 5 of them (SK-07, SK-08, SK-10, SK-11, SK-13) are warnings when the invoice does not show their condition: complete addresses, electronic addresses of scheme 0245 (DIČ), IČ DPH by VAT category, IČO of companies, legal information of the seller (BT-33), VAT point date, reference to the corrected invoice; formats of the DIČ, IČ DPH and IČO | Transposition of Peppol BIS to the Slovak legislation 1.13 of the Finančná správa (29/10/2026) and its FAQ of 20/11/2026; identifiers specific to ZeRechnung, as the transposition has none |
| Croatia (CIUS-HR) | 64 rules (63 errors, 1 warning): the 62 rules of the schematron, all errors (HR-BR on the issue time and the operator, the specification identifier, the business process, the KPD code of the items, the Croatian VAT categories and breakdown, dates, lengths, decimals and OIB; HR-BR-CL-1 and CL-2 on the code lists HR-TB-2 and KPD); HR-SYNTAX-01; OIB check digit of the electronic addresses of scheme 9934 as a warning (HR-OIB-01) | Porezna uprava CIUS-HR and EXT-HR 2025 schematron 1.0.0 (`HRUBLSchematron_13032026-2.zip`, for the specification 1.8), reproduced by `go generate` and evaluated by the XPath 2.0 interpreter of the CIUS-PT |
| ZUGFeRD 1.0 | 4 checks (ZF1-01 to ZF1-04): ZUGFeRD 1.0 profile identifier, readable values, data that identifies an invoice; a warning that no EN 16931, Factur-X or national rule applies | ZUGFeRD 1.0 specification (FeRD, 2014) |
| E-reporting (France) | 1 check on top of the XSD-* rules, in the `Schema` set: values readable (ER-01), since [PR #163](https://github.com/ritoon/zerechnung/pull/163). 150 assertions of the PPF (all errors, 96 patterns) on a report, whatever the sets, listed by `France`, since [PR #171](https://github.com/ritoon/zerechnung/pull/171): the transmission (identifier, date and time, type, sender, declarant), the transactions report (periods, invoice types and business processes, identifiers and dates, preceding invoices, identifiers of the seller and of the buyer by scheme, countries, VAT categories, rates and exemptions, amounts and totals, currencies, aggregated transactions) and the payments report (period, dates, rates, amounts, currency); identifiers `F10-<pattern>`, with `-2`, `-3`… for the following assertions of a pattern | XSD of the flux 10 of France_RFE 1.4.0.04 (FNFE-MPE); FNFE-MPE schematron Flux10, France_RFE 1.4.0.04 (`Flux10.sch`, from annex 7 v1.8 of the external specifications of the DGFiP), reproduced by `go generate` and evaluated by the XPath 2.0 interpreter of the CIUS-PT |
| French statuses (BR-FR-CDV) | 43 assertions (40 errors, 3 warnings) on a CDAR status, whatever the sets, listed by `France`: BR-FR-CDV-01 to 16 (profile, identifiers, dates, roles and recipients, phase, status code, and the reasons and collected amounts each status requires), the code lists BR-FR-CDV-CL-01 to 11 (status, reason and action codes, roles, schemes) and BR-FR-04 on the invoice type | FNFE-MPE schematron BR-FR-CDV, France_RFE 1.4.0.04 (`BR-FR-CDV-Schematron-CDAR.xslt`, ERROR version), reproduced by `go generate` and evaluated by the XPath 2.0 interpreter of the CIUS-PT |
| FACe (Facturae signature) | 13 rules (10 errors, 2 warnings, 1 info): ES-SIG-01 to ES-SIG-15 but 11 and 12, on the XAdES-EPES signature of a Facturae document: presence, integrity, policy, signing time, role of the signer, signed `ds:KeyInfo`, certificate (validity, chain, revocation, qualification, seal) | Signature policy of Facturae v3.1; ETSI TS 101 903 (XAdES 1.2.2 and 1.3.2), EN 319 132-1 |
| Chorus Pro (B2G) | 8 checks (CPRO-01 to CPRO-08): SIRET of the public body, service code, engagement number, document type, invoice number | Chorus Pro external specifications (EDI annex V4.23) |
| PDF container | 72 checks (PDF-01 to PDF-72), listed below | Factur-X 1.08 and 1.09 specification (§ 6.2.2), ISO 19005-2, 19005-3 and 19005-4, numbered like the veraPDF validation profiles for PDF/A-2b and PDF/A-3b; rules 6.1.3-4 and 6.1.3-5 of the veraPDF PDF/A-4 profile |

Messages are those of the official artefacts. Code lists (countries, currencies, units, identifier schemes, exemption reasons...) are embedded.

### What the PDF checks cover

- PDF/A-3 or PDF/A-4f declared, consistent with the PDF version.
- XMP `fx` metadata consistent with the XML; the attachment, `/AF`, `/AFRelationship` by profile and country, MIME type, encryption.
- PDF/A prerequisites that can be checked without rendering: embedded fonts, forbidden JavaScript and actions (`/OpenAction`, links, bookmarks, `/AA`), consistency between `/Info` and the XMP (warning), `/Info` of a PDF/A-4 document (absent, or reduced to ModDate with `PieceInfo` in the catalog), supporting attachments (`/AFRelationship`, MIME type, presence in an `/AF`), filters (`LZWDecode`, `Crypt`, non-standard filters).
- PDF/A-2 and PDF/A-3 requirements, checked without rendering (PDF-41 to PDF-69, PDF-71 and PDF-72, clause by clause, not applied to a PDF/A-4 document): file syntax (header, end of file, xref tables, hex strings, streams, objects, implementation limits), output intents and ICC profiles, colour spaces, graphics states, images, XObjects, font dictionaries and encodings, annotations, forms, XMP (packets, properties of predefined schemas and their value types, extension schemas), optional content, presentations.
- Page content, with the form XObjects, patterns, soft masks, Type 3 glyphs and annotation appearances it uses: operators and the resources they take (PDF-71), syntax and nesting of `q`, inline images, colour spaces set by the operators, overprinting, `ri`, transparency. Also the JP2 header of JPEG 2000 images, the CIDs of embedded CMaps and the `/ID` of the newest trailer of a linearized file.
- Font programs (TrueType, CFF and OpenType) and Type 3 glyphs, read the way veraPDF reads them: every glyph the text shows exists in the program, with the width of the font dictionary to one unit, and none is `.notdef`; the `CharSet` of a subset Type 1 font and the `CIDSet` of a subset CIDFont list exactly the glyphs of the program (PDF-72); the glyph names of the `Differences` of a non-symbolic TrueType font are in the Adobe Glyph List, and its program has a (3,1) cmap (PDF-60).

## Measured accuracy

The [Conformance](https://github.com/ritoon/zerechnung/blob/main/.github/workflows/conformance.yml) workflow runs on every pull request. It runs the reference validators on 282 invoices from the ZUGFeRD corpus and the KoSIT test suite, and compares the rules raised as errors, invoice by invoice. For NLCIUS, it runs the NPa schematron XSLTs on 290 files and compares the rules raised as errors and warnings. Method and details: [conformance/README.md](https://github.com/ritoon/zerechnung/blob/main/conformance/README.md) (in French).

| Reference | Invoices compared | Same rules | Justified differences |
|---|---|---|---|
| KoSIT validator 1.6.3, XRechnung 3.0.2 configuration of 2026-08-31 | 128 | 128 | 0 |
| Mustang 2.26.0 | 282 | 241 | 41 |
| NPa XSLTs (Saxon-HE 12.10): NLCIUS-CII 1.0.3.13, SI-UBL 2.0.3.13, G-account 1.0.2.13 | 290 | 283 | 7 |

### KoSIT and Mustang

With KoSIT, every invoice compared has the same errors. With Mustang, each difference is justified in [conformance/parity/known.txt](https://github.com/ritoon/zerechnung/blob/main/conformance/parity/known.txt), and any new difference fails the job. The differences come from the references themselves: Mustang applies neither Peppol BIS 3.0 nor the KoSIT configuration to XRechnung invoices (rule severities, CII D16B XSD), and embeds the XRechnung 2.4.0 schematron (2.6.0 for KoSIT and ZeRechnung).

The 26 deliberately invalid invoices of the corpus (`ZUGFeRDv2/fail`, `not_validating` examples) are checked one by one by `TestOfficialNegativeCases` against the errors of the references.

### Corpus coverage

- All 104 hybrid PDFs of the corpus (`ZUGFeRDv2/correct`, `XML-Rechnung/FX`) are extracted, and all 26 of their XML files are read.
- The 73 UBL invoices of the corpus (`XML-Rechnung/UBL`, 28) and of the KoSIT test suite (45) are read, written back, read again into the same model, and validated with no errors other than the 3 expected ones: BR-CL-25 on the two examples using scheme 9958 (as in CII) and the `not_validating...` example, invalid on purpose. All respect the UBL 2.1 schema. On 11,000 randomly modified variants of these invoices (order, cardinalities, types, attributes, namespaces, extensions), the schema check gives the same verdict as xmllint (libxml2) with the OASIS XSDs.
- The 41 CII invoices of the KoSIT test suite respect the CII D16B schema, as in the KoSIT validator. The 28 CII and Factur-X invoices of the FNFE-MPE examples (France_RFE 1.4.0.04, `Z.example/TEST`) respect the schema of their profile and the CII D22B schema. On 9,000 randomly modified variants (3,000 KoSIT invoices against D16B, 3,000 EXTENDED invoices against D22B, and the same against the EXTENDED XSD), the schema check gives the same verdict as xmllint with the original XSDs. The tests also verify, on the compiled tables, that each Factur-X schema is included in the reference schema of its profile: EN 16931 in D16B (apart from the number of BG-3), and EXTENDED in D22B.

### EXTENDED-CTC-FR rules

Since [PR #116](https://github.com/ritoon/zerechnung/pull/116), the parity job runs the `EXTENDED-CTC-FR-CII.xslt` and `EXTENDED-CTC-FR-UBL.xslt` of France_RFE 1.4.0.04 with Saxon on 227 files: the 10 EXTENDED-CTC-FR examples, which raise nothing, the 4 EXTENDED-CTC-FR invoices of the repository and 213 variants written by the mutation tests (106 CII, 107 UBL), each of which breaks or grazes one rule. Errors and warnings are compared: the same rules on 226 files; the one justified difference is the CII XSLT stopping on an XPath type error in BR-FREXT-CO-10, on a variant that repeats `ram:LineTotalAmount`, where ZeRechnung raises CII-SR-477, the rule the variant tests. The job also checks that the XSLT raises the rules each variant expects.

Before that, the CII syntax rules alone gave the same CII findings (same count per rule and severity) as the `EXTENDED-CTC-FR-CII.xslt` of France_RFE 1.4.0.04 run by Saxon. This holds on the 28 CII and Factur-X XML examples, which have none, and on 10,000 variants of the 5 EXTENDED-CTC-FR examples, each modified to break a syntax rule: identical findings on the 8,716 the XSLT processes, while it stops on a type error for the other 1,284 (repeated amounts in particular). 525 of the 535 rules are triggered; unit tests cover CII-SR-038 and CII-SR-339, and the total-counting rules (CII-SR-477 to 487) on which the XSLT stops.

### Peppol

The Peppol rules give the expected result on the 360 CII unit tests of the Peppol BIS Billing 3.0 repository (90 test sets, folders `rules/unit-CII-*`, release 3.1.0). The four rules they do not test (PEPPOL-COMMON-R040, R041, R058, R059) are covered by ZeRechnung's own tests.

The UBL schematron rules give the expected result on the 715 UBL unit tests (160 test sets, 766 assertions, folders `rules/unit-UBL-*`, release 3.1.0). The 120 cardinality rules, which have few official tests, are also checked on documents reduced to their context, as the schematron reads them, and `TestCardinality` makes each of them fail, with its message, in Billing and in Self-Billing; the assertions that no unit test makes fail are covered by ZeRechnung's mutation tests. The 26 official examples (`rules/examples`, `rules/snippets`) pass the default validation (UBL schema, EN 16931 and Peppol) with no errors.

The Self-Billing rules are those of the official schematron `PEPPOL-EN16931-UBL-SB.sch` 3.1.0: the tests check its 185 assertions against the catalogue, in the same order, with the same flags and messages. The 9 official examples (`BIS-SelfBilling-Examples.zip`) are read as `PEPPOL-SELF-BILLING` and pass the default validation with no errors.

### NLCIUS

The BR-NL catalogue repeats, identifier by identifier, the severity and message of each assertion of the NPa schematrons, which a test checks.

On the 107 SimplerInvoicing test files for SI-UBL 2.0.3.2, NLCIUS-CII 1.0.3 and the G-account extension 1.0 (taken from phive-rules), whose names give the broken rule and its severity, ZeRechnung raises that rule with that severity, and nothing else. Only 4 names do not tell the whole rule raised: code 381 on an `Invoice`, which BR-NL-8 reports since SI-UBL 2.0.3; code 532 on a credit note, which also breaks BR-NL-7; and the two files with the message of BR-NL-34, whose assertions carry the identifier BR-NL-32-1. The 9 error files of the extension name the tested case rather than the rule, and each raises the BR-GA rule of that case. The 38 files that break no rule pass the full validation (schema, EN 16931, BR-NL) with no errors, and the valid extension example with no warnings.

The parity job also compares these rules with the NPa XSLTs run by Saxon, file by file, errors and warnings included, along with the EN 16931 rules these XSLTs include. On these 107 files, the 3 NLCIUS invoices of the repository and the 180 variants the mutation tests derive from them, ZeRechnung raises the same NLCIUS rules as the XSLTs (BR-NL, BR-GA, version and empty-element checks), at the same severity, and gives the same verdict. The 7 differences, each justified, concern EN 16931 rules: UBL-SR-57, added by CEN 1.3.17 while the XSLTs include 1.3.16, and 5 XSLT stops on an XPath type error (an element repeated where the schema allows it once), which ZeRechnung reports with the syntax rule or the schema. The 8 NLCIUS assertions no file triggers are those excluded by rule order. Any new difference, or any assertion that stops firing, fails the job.

### CIUS-PT

The CIUS-PT rules are compared with the eSPap schematron compiled by SchXslt 1.10.1 and run by Saxon-HE 12.10, rules and elements raised file by file:

| Files | Compared | Same rules, on the same elements | Saxon stops |
|---|---|---|---|
| eSPap examples | 15 | 15 (no rule raised) | 0 |
| Test invoices of the repository | 3 | 3 (no rule raised) | 0 |
| Variants of these invoices | 5,765 | 5,462 | 303 |

The 303 stops are XPath type errors in a test, on a repeated element: Saxon stops, ZeRechnung counts the assertion as failed. An error in the context of a rule does not stop Saxon (the element does not match, as XSLT 3.0 says), and ZeRechnung does the same. 1,077 of the variants, with the rules Saxon raises for them, are test cases run on every push: they cover 1,105 of the 1,154 rule identifiers, and the 49 others are listed with the reason. Since [PR #107](https://github.com/ritoon/zerechnung/pull/107), the parity job runs this comparison on every push and fails on any difference.

### CIUS-RO

Since [PR #153](https://github.com/ritoon/zerechnung/pull/153), the parity job compiles the `romodel_phase` of the ANAF schematron with SchXslt 1.10.1, runs it with Saxon-HE 12.10 and compares the BR-RO and BR-DEC-RO rules raised file by file, with their level and the element they are raised on:

| Files | Compared | Same rules, on the same elements | Saxon stops |
|---|---|---|---|
| ANAF UBL examples | 13 | 13 | 0 |
| UBL test invoices of the repository | 2 | 2 (no rule raised) | 0 |
| Variants of these invoices | 2,892 | 2,703 | 189 |

The ANAF examples declare CIUS-RO 1.0.0 and all raise BR-RO-001; some also raise BR-RO-030, BR-RO-110, BR-RO-111 or BR-RO-170. Of the 189 stops, 168 are XPath type errors (a repeated element) in the test of 87 Romanian rules, which ZeRechnung counts as failed and raises every time, and 21 are in the test of BR-27, an EN 16931 rule left out of the comparison. 114 cases generated from the variants run on every push and cover 114 of the 121 rules; the 7 others can never fail. The transposition to CII has no reference: it is checked by hand-written cases and the 10 ANAF CII examples.

### CIUS-HR

The parity job compiles the schematron of the Porezna uprava with SchXslt 1.10.1, runs it with Saxon-HE 12.10 and compares the HR-BR rules raised file by file, with their level and the element they are raised on:

| Files | Compared | Same rules, on the same elements | Saxon stops |
|---|---|---|---|
| Porezna uprava examples | 20 | 20 | 0 |
| Test invoices of the repository | 3 | 3 | 0 |
| Variants of these invoices | 5,662 | 5,128 | 534 |

No difference. The examples of the Porezna uprava are dated 2025 and all raise HR-BR-40 (issue date before 01/01/2026) and HR-BR-9 (OIB of the operator); 19 raise HR-BR-53 (VAT identifier of a party in Croatia that is not a valid OIB), and the leasing invoice also raises HR-BR-25 (an item without a KPD code). The 534 stops are XPath type errors in a test, on which ZeRechnung raises the assertion concerned every time. When Saxon locates the error elsewhere than on an assertion (in the function `u:ctrlOIB` or in a variable evaluated late), the parity tool finds the assertion in the call stack, which `CiusPtBatch` now writes. 62 cases generated from the variants run on every push and cover the 62 rules.

### French statuses (CDAR)

Since [PR #162](https://github.com/ritoon/zerechnung/pull/162), the parity job runs the XSLT `BR-FR-CDV-Schematron-CDAR.xslt` of France_RFE 1.4.0.04 with Saxon-HE 12.10 and compares the BR-FR-CDV rules raised file by file, errors and warnings:

| Files | Compared | Same rules, at the same levels | Saxon stops |
|---|---|---|---|
| France_RFE examples of statuses (`Z.example/TEST/CDAR`) | 59 | 59 (no rule raised) | 0 |
| Variants of the mutation cases of `internal/rules/cdv` | 2,090 | 2,090 | 0 |

No difference. 37 of the variants, with the rules Saxon raises for them, are test cases run on every push. Six assertions can never fail: five test `.`, the context element itself, and BR-FR-CDV-07_MDT-38_no tests `count(...) ge 0`; they are listed in [testdata/rule-coverage.txt](https://github.com/ritoon/zerechnung/blob/main/testdata/rule-coverage.txt).

### French e-reporting reports

France_RFE publishes no example report. The tests change the two fictitious reports of `ereporting/testdata`, one of transactions and one of payments, into 153 variants: each of the 150 rules of the schematron Flux10 is raised by at least one variant, and none by the valid reports. The XSLT `Flux10.xslt` of France_RFE 1.4.0.04, run by Saxon-HE 12.10, was compared with ZeRechnung on all of them, assertion by assertion, with their messages and the values they show ([PR #171](https://github.com/ritoon/zerechnung/pull/171)):

| Files | Compared | Same assertions, messages and values | Saxon stops |
|---|---|---|---|
| Fictitious test reports (`ereporting/testdata`) | 2 | 2 (no rule raised) | 0 |
| Variants of the mutation cases of `internal/rules/flux10` | 153 | 153 | 0 |

No difference. The comparison is not in the parity job yet: on request, `TestVariants` writes the 155 documents and `TestReference` compares the findings with the SVRL reports of Saxon.

### FatturaPA signatures

The *FatturaPA signature interoperability* job of the Conformance workflow crosses the `fatturapa` package with three reference implementations, both ways, on a test PKI generated at run time. OpenSSL 3.5 (`cms -verify -cades`), xmlsec1 1.3 and EU DSS 6.5.1 verify the files `SignCAdES` and `SignXAdES` write with RSA, RSA-PSS and ECDSA keys: DSS classes them CAdES-BASELINE-B and XAdES-BASELINE-B, with the format, integrity and signing certificate checks of ETSI EN 319 102-1 passed. The package verifies the 13 files those tools sign: OpenSSL with and without `-cades`, in BER or PEM, RSA-PSS with the longest salt; xmlsec1 with exclusive C14N, C14N 1.1 and the XPath transform; DSS in XAdES (XPath Filter 2.0) and in CAdES.

### Facturae signatures

The same job crosses the `facturae` package with xmlsec1 and EU DSS 6.5.1, both ways. Both verify the files `facturae.Sign` writes with RSA, RSA-PSS and ECDSA keys: DSS classes them XAdES-BASELINE-B under the signature policy of Facturae v3.1 (identifier and SHA-1 digest), with the role `emisor` and `ds:KeyInfo` signed, and the format, signing certificate, cryptographic and signature acceptance checks of ETSI EN 319 102-1 passed. The package verifies the 6 files those tools sign: DSS under the policy, in EN 319 132-1 (`SigningCertificateV2`, `SignerRoleV2`) and in XAdES 1.3.2 (`SigningCertificate`, `SignerRole`), with RSA, RSA-PSS and ECDSA, without any rule raised but the missing revocation data; xmlsec1 with the XAdES-EPES properties of the policy (ES-SIG-07: xmlsec1 does not sign `ds:KeyInfo`) and as a plain XML signature (ES-SIG-03, 04 and 07).

### Round trips

Of the 147 CII XML files read from the ZUGFeRD corpus and the XML extracted from its PDFs, 145 are written back as EXTENDED with their whole tree. The other 2 carry data no Factur-X profile allows (the German bank code of ZUGFeRD 2.0, since removed from the schema, and a reference type on a supporting document other than 130), and `Marshal` reports it. A document that contains every element of the EXTENDED XSD with all its attributes is read and written back identically, except for that same element forbidden by the rules.

All 21 ZUGFeRD 1.0 XML files extracted from the PDFs of `ZUGFeRDv1/correct` are read, one with an unreadable date (`20139102`, an error in the document). Written back as Factur-X, 8 keep their whole tree in EXTENDED. The other 12 readable ones lose only data no Factur-X profile allows (bank name, German bank code, insurance tax, empty tax registration...), and `Marshal` reports it. The 3 PDFs of `ZUGFeRDv1/fail` each have at least one ZF1-01 to ZF1-03 error.

### PDF/A checks

The container's PDF/A checks are run against the 998 PDF/A-2b and PDF/A-3b test files of the [veraPDF corpus](https://github.com/veraPDF/veraPDF-corpus), whose names give the ISO 19005 clause tested and the expected verdict. None of the 384 valid files raises a PDF/A error; the one whose `/Info` differs from the XMP (clause 6.1.5) raises PDF-35 as a warning. 609 of the 614 invalid files raise a rule of their clause. The other 5 are listed in the test with their reason: a value type of an XMP extension schema without `pdfaType:field`, and 4 files of the PDF/A-2 identification, which PDF-04 already reports since it expects PDF/A-3 or PDF/A-4 for an invoice. A file that changes verdict fails the test.

The files `ConvertPDFA` writes are checked with veraPDF 1.30.3: of the same 998 files, 836 are converted and 835 of them pass; the last one is the XMP value type above. The 162 others are refused, all invalid files but one signed document. The non-conforming PDFs the tests generate pass too once converted.

## PDF and XML readers

The PDF reader is written for this package: classic xref tables and xref streams, object streams, incremental updates, reconstruction when the xref table is damaged, Flate (with predictors), ASCIIHex and ASCII85 filters. Decompression is capped (256 MiB per stream) and nesting depth is limited, so a hostile file can neither exhaust memory nor overflow the stack. The decompressor is tested by differential fuzzing against `compress/flate`.

The XML reader is written for this package too: a single pass over the bytes, resolved namespaces, nesting limited to 256 levels, DOCTYPE declarations ignored and no entity expanded apart from the five predefined ones. It is tested by differential fuzzing against `encoding/xml`: same documents accepted, same tree. The fast BT-24 lookup (the profile of the attachment, read by `Embed` and `CheckContainer` without building a tree) is in turn compared with this reader by fuzzing: same root element, same identifier.

## Limitations

### Partial PDF/A conversion

`Embed` declares PDF/A-3 (or PDF/A-4f for a PDF 2.0) in the XMP, but touches neither fonts, colour spaces nor output intents. With `EmbedOptions.ConvertPDFA`, a host that does not declare PDF/A is first rewritten as PDF/A-3 by `ConvertPDFA`, in pure Go and without rendering: output intent, XMP, removal of JavaScript and forbidden entries, LZW re-encoded, graphics states, images and annotations cleaned. What would need a PDF engine is refused with its reasons (`ConversionError`, wrapping `ErrNotConvertible`): a font that shows visible text without being embedded, a glyph its program lacks or whose width differs, DeviceCMYK without a CMYK profile, JPEG 2000 data PDF/A does not allow, a hidden annotation or one without an appearance, a signed document, PDF 2.0 (PDF/A-4 is not written). `EmbedOptions.RequirePDFA` instead refuses a host that does not declare PDF/A-2, PDF/A-3 or PDF/A-4 in its XMP.

### PDF/A validation

`Check` reports what is missing among the PDF/A-2 and PDF/A-3 requirements, page content and font programs included, but it does not replace a PDF/A validator such as veraPDF. It does not check:

- Type 1 font programs (`FontFile`), and the glyphs of Type 0 fonts whose CMap is predefined but not Identity;
- the glyphs and widths of invisible text (rendering mode 3), as veraPDF does not either;
- the value types of XMP extension schemas;
- the requirements of levels A and U (logical structure, Unicode mapping): Factur-X and ZUGFeRD only need level B, which `ConvertPDFA` declares unless the PDF already declares A or U, and a PDF that declares level A or U is checked as level B.

A document that declares PDF/A-4 gets only part of these rules, which were written for PDF/A-2 and PDF/A-3. A font present in a page's resources without being embedded is a warning (PDF-31): whether the content draws visible text with it is not analysed. An `/Info` entry that differs from its XMP equivalent is a warning too (PDF-35): PDF/A-1 required equivalence (6.7.3), PDF/A-2 and PDF/A-3 no longer do (6.1.5), but a reader may show either value. The `/Info` of a PDF/A-4 document is not compared with the XMP: PDF-70 checks that it is absent, or contains only ModDate when the catalog has a `PieceInfo` entry (19005-4, 6.1.3).

Content streams and font programs are always read: on a 149 KB invoice, this adds about 0.2 ms to `Check`.

### UBL: extensions not checked, BR-FR not compared with the official schematrons

The UBL 2.1 schema declares the content of extensions (`ext:ExtensionContent`) as lax `xsd:any`, and the signature schemas it imports for them (xmldsig, XAdES) are not compiled. Only the namespace and the number of elements of an extension are checked, not their content. The exception is the Italian domestic invoice: for a seller in Italy, the `Italy` set checks the content of its extensions (EXT-IT) with the rules of appendix 3 of the technical rules (BR-IT-DE). The Croatian extension `hrextac:HRFISK20Data` is checked against its schema.

The BR-FR rules follow the UBL schematron of their set, but have not been compared with a run of the official schematron; mutation tests check them. The BR-DE rules are compared with KoSIT by the parity job, on the UBL XRechnung invoices of the corpus and the KoSIT suite.

The Germany set does not write the Peppol rules that the XRechnung schematrons include, except PEPPOL-EN16931-R043 in UBL: they belong to the Peppol set, and a UBL invoice checked with both sets sees R043 reported by each. The Chorus Pro rules run on a CII view of the document; their findings are located in the UBL.

### Other limits

- Encrypted PDFs are reported (PDF-01), not decrypted.
- FatturaPA is checked against its XSD 1.2.4, which also accepts the tax regime RF21 that the XSD 1.2.3, in force until 10/01/2027, lacks. Of the SDI controls on the content, those that need the SDI data are not applied: duplicates (00002, 00404), recipient codes (00311, 00312), consistency with the Anagrafe tributaria (00320 to 00327) and declarations of intent (00477); tax codes are checked by format and check character only (see [[Validating invoices|Validating-invoices#fatturapa-documents]]). Signatures are Baseline B only, without timestamps, and `VerifySignature` downloads nothing: the caller gives the trusted roots, CRLs and OCSP responses (see [[Reading invoices|Reading-invoices#signed-files]]).
- Facturae has no official mapping to EN 16931: the `facturae` package follows its own. The XAdES-EPES signature (`facturae.Sign`, `facturae.VerifySignature`, `FACe` set) is written in the basic format of the signature policy only, without the time-stamp and validation data of its XAdES-X-L format, and neither the Spanish trusted list nor @firma is embedded or queried. There is no Spanish rule set: the business rules of the Spanish tax agency (AEAT) are a draft with no error codes nor schematron, written for UBL 2.5 on EN 16931-1:2026, and the NIF check is not published. `ubl.Marshal` does not write the UBL of the AEAT public solution (2026 identifier, Spanish BT-ES elements).
- The CIUS-IT rules and those of its extensions are written from the tables of the Italian technical rules, which publish no schematron: no parity can be measured. The extensions of the domestic invoice are checked, and read into and written from the Italian blocks of the model (`invoice.Italy`...) by `ubl.Parse` and `ubl.Marshal`; the FatturaPA data that they cannot carry (bank details, CIG and CUP codes beyond BT-17 and BT-11, delivery time...) is reported as lost by `Strict`.
- CIUS-PT: UBL only, as the CIUS-PT has no CII binding. The NIF check is a warning, since the eSPap examples themselves carry NIFs with a wrong check digit. The CIUS-PT does not require the ATCUD, the hash or the certificate number of the invoicing software in the XML; only the format of the structured notes that carry them is checked. The `atcud` and `qrcode` packages build and check the ATCUD and the content of the QR code (Portaria 195/2020, AT specifications 1.1) and draw its symbol, but `Build` fills one fiscal space and reads VAT category S as the standard rate, and putting the symbol on the document is left to the invoicing software of the caller. Signing the documents, software certification, SAF-T (PT), e-fatura and transmission are out of scope. The AT examples 6 and 7 carry a space after the colon of fields G and H, which the specification forbids: `atcud.Parse` rejects them. ZeRechnung does not create the qualified signature that Portuguese PDF invoices will need, but a PDF written by `Create` takes a PAdES signature with no new PDF/A error (tested with RSA, RSA-PSS and ECDSA).
- CIUS-RO: the schematron is applied as ANAF publishes it, slips included (seven assertions never fail, and the rules on the tax representative, the delivery address and the document level allowances and charges do not apply to a credit note). The CII transposition has no official reference. The CIF check is a warning, as the CIUS-RO does not require it. Sending to ANAF (SPV), RO e-Transport and SAF-T (D406) are out of scope.
- CIUS-HR: UBL only, as the CIUS-HR has no CII binding. The OIB of the electronic addresses is a warning, as the official examples carry invented OIBs. The elements that the CIUS-HR adds to the syntax binding raise the UBL-CR warnings of EN 16931. Neither the examples nor the schemas of the Porezna uprava state a license: none is copied into the repository. Fiscalisation and eIzvještavanje, the access points (AMS, MPS), the signature, MIKROeRAČUN and invoices to consumers are out of scope.
- Slovakia: the Finančná správa publishes no schematron, so the SK-* rules are ZeRechnung's own reading of the transposition and no parity can be measured. Only the formats of the DIČ, the IČ DPH and the IČO are checked, as no official check digit exists. A conditional requirement often depends on facts the invoice may not show (VAT registration, entry in the commercial register): it is an error when the VAT categories or the legal form in the name show its condition, a warning otherwise. The TDD SK is neither written nor checked. Self-billed invoices and credit notes (Peppol BIS Self-Billing) of a seller in Slovakia get the Slovak rules too with `Auto`, as the FAQ asks.
- Peppol BIS: invoices are checked against release 3.1.0 of Billing and of Self-Billing, published on 23/11/2026 and mandatory from 22/02/2027, applied from now on, before that date; releases 3.0.22 and 3.0.2 are no longer applied ([PR #177](https://github.com/ritoon/zerechnung/pull/177)). The rules of the SBDH envelope (BR-SBDH-*) are not applied, as the package does not read the envelope. Self-Billing has no CII syntax: a CII invoice that declares it gets the Peppol rules of Billing for CII, whose PEPPOL-EN16931-R004 refuses its identifier. The self-billing agreement between the buyer and the seller, which Self-Billing requires, is not carried by the invoice, so it is not checked.
- Swiss QR-bill: the `qrbill` package builds, reads and checks the content of the Swiss QR Code and draws its symbol with the Swiss cross, under the Implementation Guidelines 2.4 and 2.3 of SIX. The layout of the payment part and the receipt (210 × 105 mm, headings, perforation) is left to the caller, and the PDF of the HTTP server does not draw it; eBill and the payment orders to the banks are out of scope. `Build` puts the address line of EN 16931 in the street and leaves the building number empty, which the guidelines tolerate. Example 4 of Annex A prints a Creditor Reference with wrong check digits (RF72… for RF24…), which `Parse` refuses.
- XRechnung: the rules and the CII schema are those of XRechnung 3.0.2 (KoSIT validator configuration of 31 August 2026), the version in force since 1 February 2024 and, as the summer of 2026 brought no normative release, until 31 July 2027 at least. XRechnung 4.0, which follows EN 16931-1:2026 and its 2026 syntax bindings, is not supported: only its specification document is published, as a pre-version of 15 September 2026 that is not meant for productive use, and its schematrons, XSD and KoSIT configuration wait for the CEN validation artefacts (the final version is expected in the spring of 2027). An invoice that declares it, with the identifier `urn:cen.eu:en16931:2026#compliant#urn:xeinkauf.de:kosit:xrechnung_4.0` that the pre-version gives in BT-24 (those of the Extension and of the CVD variant are not set yet), gets `EN16931-EDITION-01` and no other rule, as any EN 16931-1:2026 invoice does ([#124](https://github.com/ritoon/zerechnung/issues/124), [PR #178](https://github.com/ritoon/zerechnung/pull/178)).
- ZUGFeRD 1.0 is read only, with a minimal check. The XML is read and can be written back as Factur-X, but not as ZUGFeRD 1.0. It is checked neither against the ZUGFeRD 1.0 XSD nor against business rules (see [[Reading invoices|Reading-invoices#zugferd-10]]).
- French e-reporting reports (flux 10) are checked against their XSD and the 150 rules of the schematron `Flux10.sch` of France_RFE, as published. The checks that need the directories of the PPF (whether a SIREN, a country or a currency code exists, the registration number of the platform) are outside the schematron and not made. France_RFE publishes no example report, so the tests use fictitious ones. The correspondence schematrons BR-FR-MAP are not published, so no report is built from invoices. Sending a report is the job of the approved platform (see [[Reading invoices|Reading-invoices#e-reporting-reports-france]]).
- CDAR statuses: the BR-FR-CDV schematron is applied as published, in its ERROR version; its WARNING version is not reproduced. `cdar.Deposited` and `cdar.Rejected` build the statuses 200 and 213; the others are written by filling the model. The exchange of the statuses between the platforms and with the PPF is out of the package. The platform mode (`validate.Options.Platform`, [PR #179](https://github.com/ritoon/zerechnung/pull/179)) applies what an approved platform checks on the invoice itself; the duplicates, the directory and the routing need a state or the network and stay with the platform, as do the reasons of the status 213 that the report cannot tell (`REJ_COH`, `REJ_REF_PJ`, `REJ_ASS_PJ`).
- The schematron rules are rewritten in Go, not interpreted. A new version of the official artefacts requires a code update. The EN 16931 catalogues for CII and UBL and the EXTENDED-CTC-FR catalogues for CII and UBL are regenerated by `go generate`, and the tests check they stay aligned. The exception, since [PR #104](https://github.com/ritoon/zerechnung/pull/104), is the CIUS-PT schematron: it is reproduced as eSPap publishes it and evaluated by a pure Go interpreter of the subset of XPath 2.0 it uses. The CIUS-RO schematron of ANAF is evaluated the same way since [PR #153](https://github.com/ritoon/zerechnung/pull/153), and so are the CIUS-HR schematron of the Porezna uprava ([PR #157](https://github.com/ritoon/zerechnung/pull/157)), the BR-FR-CDV schematron of the CDAR statuses ([PR #162](https://github.com/ritoon/zerechnung/pull/162)) and the Flux10 schematron of the e-reporting reports ([PR #171](https://github.com/ritoon/zerechnung/pull/171)).
