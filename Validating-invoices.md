How ZeRechnung validates invoices, which rules apply when, and how to pick them. For the number of rules in each set and the official artefacts they come from, see [[Coverage and accuracy|Coverage-and-accuracy]].

## Contents

- [Validating a PDF or an XML file](#validating-a-pdf-or-an-xml-file)
- [Checking many PDFs](#checking-many-pdfs)
- [Options](#options)
- [UBL invoices](#ubl-invoices)
- [FatturaPA documents](#fatturapa-documents)
- [Facturae documents](#facturae-documents)
- [ebInterface documents](#ebinterface-documents)
- [Finvoice documents](#finvoice-documents)
- [TEAPPSXML documents](#teappsxml-documents)
- [e-arve files (Estonia)](#e-arve-files-estonia)
- [Online Számla invoice data (Hungary)](#online-számla-invoice-data-hungary)
- [e-SLOG invoices (Slovenia)](#e-slog-invoices-slovenia)
- [KSeF invoices (Poland)](#ksef-invoices-poland)
- [OIOUBL documents (Denmark)](#oioubl-documents-denmark)
- [UBL-TR invoices (Turkey)](#ubl-tr-invoices-turkey)
- [E-reporting reports (France)](#e-reporting-reports-france)
- [CDAR statuses (France)](#cdar-statuses-france)
- [Factur-X or CEN rules](#factur-x-or-cen-rules)
- [Profiles admitted by country](#profiles-admitted-by-country)
- [Germany: Leitweg-ID and GEBA](#germany-leitweg-id-and-geba)
- [France: B2G invoices for Chorus Pro](#france-b2g-invoices-for-chorus-pro)
- [France: approved platform mode](#france-approved-platform-mode)
- [Peppol BIS Billing 3.0](#peppol-bis-billing-30)
- [NLCIUS (the Netherlands)](#nlcius-the-netherlands)
- [CIUS-IT (Italy)](#cius-it-italy)
- [CIUS-PT (Portugal)](#cius-pt-portugal)
- [CIUS-RO (Romania)](#cius-ro-romania)
- [eFaktúra (Slovakia)](#efaktúra-slovakia)
- [CIUS-HR (Croatia)](#cius-hr-croatia)
- [Irish local authorities (LGMA)](#irish-local-authorities-lgma)
- [Albania](#albania)
- [CIUS-RS (Serbia)](#cius-rs-serbia)
- [Swiss QR Code (Switzerland)](#swiss-qr-code-switzerland)
- [VERI\*FACTU billing records (Spain)](#verifactu-billing-records-spain)
- [TicketBAI files (Basque Country)](#ticketbai-files-basque-country)
- [Command line](#command-line)

## Validating a PDF or an XML file

```go
report, att, err := zerechnung.Check(pdf, &validate.Options{Auto: true})
if err != nil {
	log.Fatal(err) // the PDF cannot be read at all
}
for _, f := range report.Findings {
	fmt.Println(f.Severity, f.Rule, f.Message, f.Path, f.Line)
}
if !report.Valid() {
	// at least one error
}
```

`Check` checks the PDF container first, then the XML. For an XML file on its own, use `validate.XML(xml, opts)`. It detects the syntax (CII, UBL or ZUGFeRD 1.0) by itself.

The report never stops at the first error. Each finding carries the official rule identifier, its severity, its source (rule set), an XPath to the element and the line in the XML. Messages are those of the official artefacts. `report.Errors()`, `report.Warnings()`, `report.Has("BR-CO-10")` and `report.Rules()` help to filter it.

`validate.Catalog(set)` lists the rules a set implements.

To get the invoice too, `zerechnung.ReadAndCheck(pdf, opts)` and `validate.Parse(xml, opts)` parse the XML once for both (see [[Reading invoices|Reading-invoices#reading-and-validating-at-once]]).

When the PDF/A conformance is checked elsewhere, or only the invoice and its attachment matter, `validate.Options{PDFA: validate.PDFABasic}` skips the checks that read the pages, the fonts and the file structure: about 85 µs instead of 560 µs on the 149 KB example.

## Checking many PDFs

The invoices of one issuer come from the same software and usually embed the same fonts, byte for byte. Decompressing the font programs takes about half the time of the full PDF/A check. A `Checker` keeps the font programs it reads, so that the next PDF that embeds them skips their decompression:

```go
var checker = zerechnung.NewChecker(&zerechnung.CheckerOptions{FontCache: 32 << 20}) // 32 MiB of decoded fonts

func handle(pdf []byte) (*validate.Report, error) {
	report, _, err := checker.Check(pdf, &validate.Options{Auto: true})
	return report, err
}
```

- A `Checker` is safe for concurrent use: create one and share it between requests. The HTTP server shares one of 32 MiB. `zerechnung.Check` stays without a cache.
- A font program is found by the SHA-256 of its encoded stream, of its filters and their parameters, and of its font file key: two different programs never share an entry, so the findings are those of `Check`. What depends on the document (encoding, widths, glyphs shown) is not cached.
- The cache keeps the most recently used programs within `FontCache` bytes of decoded data, plus 512 bytes per program; a program larger than an eighth of the cache is not kept.

From the second PDF with the same fonts, the full check of the 149 KB example takes about 330 µs instead of 560 µs.

## Options

| Option | Effect |
|---|---|
| `nil` or `&validate.Options{}` | Schema (of the profile, CII D16B for XRECHNUNG, or UBL 2.1), EN 16931 rules and Factur-X profile rules. Also BR-DE for an XRECHNUNG invoice, Peppol for a Peppol BIS Billing 3.0 or Self-Billing 3.0 invoice, BR-NL for an NLCIUS invoice, BR-IT for a CIUS-IT invoice (CII or UBL), the CIUS-PT rules for a CIUS-PT invoice (UBL) and the CIUS-RO rules for a CIUS-RO invoice (UBL or CII); the CIUS-HR rules for a CIUS-HR invoice (UBL), the CIUS-RS rules for a CIUS-RS invoice (UBL) and the Albanian rules for an invoice that gives the Albanian specification in BT-24 (UBL or CII). An OIOUBL invoice or credit note gets the UBL 2.1 schema and the OIOUBL schematron, and nothing else (see [OIOUBL documents](#oioubl-documents-denmark)); a UBL-TR invoice gets the UBL-TR 1.2.1 schema, the UBL-TR schematron of the GİB and the check of its seal, and nothing else (see [UBL-TR invoices](#ubl-tr-invoices-turkey)). |
| `Auto: true` | Adds the rules of the seller's country (BT-40): BR-FR and the profiles admitted in France for a seller in France, the profiles the BMF accepts for a seller in Germany, the Slovak requirements of the eFaktúra for a seller in Slovakia, the Albanian requirements for a seller in Albania. `Check` also applies the `/AFRelationship` admitted in that country. |
| `Rules: validate.Default \| validate.France` | Picks the rule sets explicitly (`France`, `Germany`, `GermanyProfile`, `ChorusPro`, `Peppol`, `Netherlands`, `Italy`, `Portugal`, `Romania`, `Slovakia`, `Croatia`, `LGMA`, `Albania`, `Serbia`). BR-DE for XRECHNUNG, Peppol for a Peppol invoice, BR-NL for an NLCIUS invoice, BR-IT for a CIUS-IT invoice, the CIUS-PT rules for a CIUS-PT invoice, the CIUS-RO rules for a CIUS-RO invoice, the CIUS-HR rules for a CIUS-HR invoice, the CIUS-RS rules for a CIUS-RS invoice and the Albanian rules for an invoice that gives the Albanian specification are always added. |
| `RejectBasicWL: true` | With the French rules, reports BASIC WL as an error (FR-PROFILE-03). |
| `Platform: true` | Validates as an approved platform of the French reform does before it accepts an invoice or rejects it: adds `France` whatever the other options, refuses MINIMUM and BASIC, and `Check` reports the checks of the Factur-X attachment and of its XMP description as errors (see [France: approved platform mode](#france-approved-platform-mode)). |
| `Rules: ... \| validate.ChorusPro` | Adds the Chorus Pro B2G checks (see below). |
| `Rules: ... \| validate.Peppol` | Adds the Peppol BIS Billing 3.0 rules to an invoice that does not declare itself Peppol. |
| `Rules: ... \| validate.Netherlands` | Adds the Dutch NLCIUS rules to an invoice that does not declare itself NLCIUS. |
| `Rules: ... \| validate.Italy` | Adds the Italian CIUS-IT rules to an invoice that does not declare itself CIUS-IT. |
| `Rules: ... \| validate.Portugal` | Adds the Portuguese CIUS-PT rules to an invoice that does not declare itself CIUS-PT. |
| `Rules: ... \| validate.Romania` | Adds the Romanian CIUS-RO rules and the CIF check to an invoice that does not declare itself CIUS-RO. |
| `Rules: ... \| validate.Slovakia` | Adds the Slovak requirements of the eFaktúra beyond Peppol BIS (SK-*) without `Auto`, or to an invoice whose seller is not in Slovakia. |
| `Rules: ... \| validate.Croatia` | Adds the Croatian CIUS-HR rules and the OIB check of the electronic addresses to an invoice that does not declare itself CIUS-HR. |
| `Rules: ... \| validate.LGMA` | Adds the rules of the CIUS of the Irish local government (BR-IE) to an invoice to an Irish local authority; only on request, as nothing in the invoice tells that the buyer is one. |
| `Rules: ... \| validate.Albania` | Adds the Albanian requirements of the e-invoice beyond EN 16931 (AL-*) without `Auto`, to an invoice that does not give the Albanian specification in BT-24. |
| `Rules: ... \| validate.Serbia` | Adds the Serbian CIUS-RS rules (RS-*) to an invoice that does not declare itself CIUS-RS. |
| `Rules: ... \| validate.FACe` | Requires and checks the signature of a Facturae document (see [Signature (FACe)](#signature-face)). |
| `Rules: ... \| validate.Denmark` | Lists the OIOUBL rules in `validate.Catalog`. The OIOUBL schematron applies to an OIOUBL document whatever the sets, and to no other document. |
| `Rules: ... \| validate.Turkey` | Lists the rules of the UBL-TR schematron and of the seal in `validate.Catalog`. They apply to a UBL-TR invoice whatever the sets, and to no other document. |
| `Profile: invoice.ProfileBasic` | Validates against this profile instead of the one declared in BT-24. |
| `Hybrid: true` | The XML comes from a Factur-X PDF: an EN 16931 invoice gets the Factur-X schematron of its profile instead of the CEN rules (see below). `zerechnung.Check` and `zerechnung.Create` set it, and so does `zerechnung validate -hybrid`. |

The rule sets are bit flags:

| Set | What it checks |
|---|---|
| `Schema` | Structure against the XML schema: of the profile (CII) or UBL 2.1, with the Croatian extension `HRFISK20Data`; minimal structural check of ZUGFeRD 1.0; lists the content rules of the brochure FA(3) of the KSeF (KSF-03 to KSF-20), which apply to an invoice FA(3) whatever the sets |
| `EN16931` | CEN business rules and code lists, and the UBL syntax rules for UBL |
| `FacturX` | Factur-X / ZUGFeRD profile rules (CII only) |
| `France` | French rules BR-FR (2026 reform) and the profiles the reform admits (FR-PROFILE-*) |
| `Germany` | German rules BR-DE (XRechnung), Leitweg-ID and GEBA formats (DE-LEITWEG-*, DE-GEBA-*) |
| `GermanyProfile` | Profiles the BMF accepts as e-invoices (DE-PROFILE-01) |
| `ChorusPro` | French B2G checks for Chorus Pro (CPRO-*) |
| `Peppol` | Peppol BIS Billing 3.0 rules and their national rules; for a PEPPOL-SELF-BILLING invoice in UBL, the rules of Peppol BIS Self-Billing 3.0, without national rules |
| `Netherlands` | Dutch NLCIUS rules (BR-NL), and for UBL the SI-UBL 2.0 version check and the G-account rules (BR-GA) |
| `Italy` | Italian CIUS-IT rules (BR-IT) and the rules of its extensions (BR-IT-DE), the specification identifier check (IT-PROFILE-01), Partita IVA and Codice Fiscale (IT-PIVA-*, IT-CF-*) |
| `Portugal` | Portuguese CIUS-PT rules of the eSPap schematron (BR-CIUS-PT, DT-CIUS-PT), the UBL syntax of a CIUS-PT invoice (PT-SYNTAX-01) and the NIF (PT-NIF-*) |
| `Romania` | Romanian CIUS-RO rules of the ANAF schematron (BR-RO, BR-DEC-RO), transposed to CII for a CII invoice, and the CIF (RO-CIF-*) |
| `Slovakia` | Slovak requirements of the eFaktúra beyond Peppol BIS (SK-*): addresses, electronic addresses of scheme 0245, IČ DPH, IČO, legal information, VAT point date, corrected invoice; formats of the DIČ, the IČ DPH and the IČO |
| `Croatia` | Croatian CIUS-HR and EXT-HR rules of the schematron of the Porezna uprava (HR-BR), the UBL syntax of a CIUS-HR invoice (HR-SYNTAX-01) and the OIB of the electronic addresses (HR-OIB-01) |
| `LGMA` | Irish B2G rules of the CIUS of the local government (LGMA) for purchase order based invoices, beyond Peppol BIS Billing 3.0 (BR-IE): purchase order number, postal addresses, credit note type, discouraged elements; opt-in |
| `Albania` | Albanian requirements of the e-invoice beyond EN 16931 (AL-*): business process, invoice number of the fiscalisation, identifiers and electronic addresses of the parties, payment instructions, notes of the fiscalisation data, self-billing text, Albanian VAT identifiers |
| `Serbia` | Serbian rules of the CIUS-RS and its extension (RS-*): specification identifier, type codes, VAT point date code, dates of the VAT obligation, JBKJS, matični broj, PIB, electronic addresses of scheme 9948, Serbian VAT categories and exemption codes, VAT breakdown in RSD, advance payments of the extension |
| `FACe` | Signature of a Facturae document under the signature policy of Facturae v3.1 (ES-SIG-*), opt-in |
| `Denmark` | Danish rules of the OIOUBL 2.1 schematron of Erhvervsstyrelsen (F-INV, F-CRN, F-LIB, OIOUBL-Common-GP and their warnings W-*), applied to an OIOUBL invoice or credit note whatever the sets |
| `Turkey` | Turkish rules of the UBL-TR schematron of the GİB, named after its abstract rules (`ProfileIDCheck`, `InvoiceTypeCodeCheck`…), and the checks of the seal of a signed UBL-TR invoice (TR-SIG-02 to TR-SIG-08), applied to a UBL-TR invoice whatever the sets |
| `Default` | `Schema \| EN16931 \| FacturX`, used when `Rules` is zero |

## UBL invoices

`validate.XML` checks a UBL 2.1 `Invoice` or `CreditNote` against the OASIS UBL 2.1 XSD of its document, with the same XSD-* rules as CII. It then applies the EN 16931 artefacts for UBL: business rules and code lists in their UBL contexts, and the syntax rules UBL-CR (elements and attributes EN 16931 does not use, as warnings), UBL-SR (cardinalities) and UBL-DT (data types).

The Factur-X profile rules are specific to CII and do not apply. BR-FR, BR-DE, Peppol and BR-NL follow the UBL schematrons of their sets, with their identifiers, contexts and messages, and run on the UBL document itself. The Chorus Pro, CIUS-IT, Slovak, Irish (BR-IE) and Albanian (AL) rules run on a CII view of the document, except the rules of the Italian extensions (BR-IT-DE), which read the UBL document itself. The CIUS-RS rules (RS) run on the UBL document itself (see [CIUS-RS](#cius-rs-serbia)). The CIUS-PT rules are those of its own schematron, which also replaces the EN 16931 artefacts for a CIUS-PT invoice (see [CIUS-PT](#cius-pt-portugal)). The CIUS-RO rules are those of the ANAF schematron, run on the UBL document itself (see [CIUS-RO](#cius-ro-romania)). The CIUS-HR rules are those of the schematron of the Porezna uprava, run on the UBL document itself (see [CIUS-HR](#cius-hr-croatia)). Every finding is located in the UBL.

A Factur-X PDF that embeds a UBL invoice is refused: Factur-X requires CII.

An OIOUBL document (`cbc:CustomizationID` starting with `OIOUBL-`) and a Turkish UBL-TR invoice (`cbc:CustomizationID` starting with `TR1.2`) are UBL 2.1 documents too, but they are recognised before the generic UBL case and get their own rules only (see [OIOUBL documents](#oioubl-documents-denmark) and [UBL-TR invoices](#ubl-tr-invoices-turkey)).

An invoice of the public solution of the Spanish AEAT (BT-24 `urn:cen.eu:en16931:2026#conformant#urn:aeat.es:spfe:1.0.0:extended`, `invoice.URNSPFE`) names EN 16931-1:2026, so it gets the error `EN16931-EDITION-01` and no other rule, as any invoice of that edition. The business rules of the AEAT are a draft (version 0.1 of 19 November 2026, without error codes), and the AEAT publishes neither XSD, nor schematron, nor the check of the NIF. `ubl.Parse` and `ubl.Marshal` read and write its Spanish terms (see [[Reading invoices|Reading-invoices#the-spanish-terms-of-the-public-solution-of-the-aeat-bt-es-bg-es]]).

## FatturaPA documents

`validate.XML` recognises a FatturaPA 1.2 document (`p:FatturaElettronica`, FPA12 or FPR12) and checks it against the FatturaPA schema 1.2.4 of the Agenzia delle Entrate, with the same XSD-* rules as CII and UBL (the `Schema` set). The schema 1.2.3, in force until 10/01/2027, differs only by the tax regime RF21, which is therefore accepted. The tables cover the choice between `Denominazione` and `Nome` + `Cognome`, the bounds, the Latin-only patterns and the default value of `Nazione`; the content of the XML signature (`ds:Signature`) is not checked. xmllint gives the same verdicts on the test documents, the mutations and the official examples.

The document is also checked against the 40 SDI controls on the content that need none of the SDI data, whatever the sets: they are listed in appendix 1 of the FatturaPA technical specifications (1.9.1 and 1.10) and reported under their codes, with the source `SDI`:

- identifiers (00300 to 00306): format and check character of the partita IVA and the codice fiscale, which catches a code the SDI would not find; whether the code exists in the Anagrafe tributaria is not checked;
- transmission: `CodiceDestinatario` against the format, `XXXXXXX` reserved to buyers abroad, `FormatoTrasmissione` against the `versione` attribute, PEC addresses of the SDI (00313, 00330, 00427, 00428);
- VAT rates and natures of the lines, pension fund contributions and summaries, with the TD16 exception, and the generic natures N2, N3 and N6 refused (00400, 00401, 00413, 00414, 00424, 00429, 00430, 00445);
- amounts: the total of a line within a cent, discounts and supplements applied in turn (00423), the tax of each summary (00421), the taxable amount of each rate within one euro, lines, contributions and roundings included (00422), rates and natures without a summary (00443, which also stands for 00419, and 00444);
- document and lot: a date after the reception (00403: `Options.ReceivedAt`, the current time by default, compared in Italian time), a number without a digit (00425) or repeated in a lot, credit notes aside (00409), withholding (00411, 00415), a linked invoice dated later (00418), discounts without percentage or amount (00437, 00438), reverse charge with split payment (00420);
- parties against the document type (00417, 00471 to 00476).

The controls that need the SDI data are not made: duplicate file or invoice (00002, 00404), recipient code not valid or not active (00311, 00312), tax codes not consistent with the Anagrafe tributaria or VAT groups (00320 to 00327), invalidated declaration of intent (00477). The other sets are written for EN 16931 invoices and do not apply; a signed file is checked by `fatturapa.VerifySignature` (see [[Reading invoices|Reading-invoices#signed-files]]). To apply the CIUS-IT rules, read the document with `fatturapa.Parse` and validate the UBL that `ubl.Marshal` writes: for a seller in Italy, it is a domestic invoice whose Italian extensions carry part of the FatturaPA data, so the rules of the extensions (BR-IT-DE) apply too. The CII that `cii.Marshal` writes gets the CIUS-IT rules, and of the rules of the extensions only BR-IT-DE-052. `zerechnung validate` prints `Format: FatturaPA FPR12` instead of a profile, and `-json` adds a `format` field.

## Facturae documents

`validate.XML` recognises a Facturae document (root element `Facturae` in the namespace of version 3.2, 3.2.1 or 3.2.2) and checks it against the schema of its version, published by facturae.gob.es, with the same XSD-* rules as CII and UBL (the `Schema` set). The three schemas are compiled into one set of tables; they cover the choices between `LegalEntity` and `Individual`, between `AddressInSpain` and `OverseasAddress`, between `IBAN` and `AccountNumber`, the decimal patterns of the amounts and rates (`xs:double` with two to eight decimals) and the default value of `SchemaVersion`. The content of the `Extensions` elements is not checked, and the XML signature (`ds:Signature`) only by the `FACe` set (below). FE-01 reports a value the `facturae` package cannot read (amount, rate, date, country code, payment means) or a document without file header, parties or invoice.

Facturae is not a syntax of EN 16931, and no official mapping is published: the other sets do not apply, which the warning FE-02 says whatever the sets. To apply the EN 16931 rules, read the document with `facturae.Parse` and validate the UBL or CII that `ubl.Marshal` or `cii.Marshal` writes. There is no Spanish rule set: the AEAT business rules are a draft with no error codes, and the NIF check is not published. `zerechnung validate` prints `Format: Facturae 3.2.2` instead of a profile.

### Signature (FACe)

FACe only receives Facturae invoices signed in XAdES-EPES under the signature policy of Facturae v3.1. The opt-in set `validate.FACe` requires the signature of a Facturae document (ES-SIG-01) and checks it as on reception: integrity (ES-SIG-02), policy (03), signing time (04), role of the signer and its consistency with `InvoiceIssuerType` (05, 06), signed `ds:KeyInfo` (07), and the certificate: validity, chain, revocation, qualification, seal (08 to 10, 13, 14). The certificate is checked against `Options.Trust` (roots, intermediates, CRLs, OCSP responses), at `ReceivedAt`, or `Trust.At` when it is zero. ES-SIG-11 (chain not checked, without roots) and ES-SIG-12 (revocation unknown) are reported by `facturae.VerifySignature` only.

```go
report := validate.XML(signed, &validate.Options{
	Rules:      validate.Default | validate.FACe,
	Trust:      validate.TrustOptions{Roots: qualifiedCAs},
	ReceivedAt: receivedAt,
})
```

`validate.Tree` does not keep what the signature covers: it only reports a missing signature. `zerechnung validate -face` applies the set, with `-roots` for the trusted roots; the server takes `rules=face`. See [[Reading invoices|Reading-invoices#signed-facturae-files]] for `facturae.ReadSignature` and `facturae.VerifySignature`.

## ebInterface documents

`validate.XML` recognises an ebInterface invoice (root element `Invoice` in the namespace of version 4.3, 5.0, 6.0 or 6.1) and checks it against the schema of its version, published by AUSTRIAPRO, with the same XSD-* rules as CII and UBL (the `Schema` set): the four schemas are compiled into Go tables, with their `fractionDigits` and `totalDigits` facets and the qualified attributes of version 4.3 ([PR #181](https://github.com/ritoon/zerechnung/pull/181)). The XML signature of version 4.3, the extensions and the content of the `Custom` elements are not checked. EB-01 reports a value the `ebinterface` package cannot read (amount, rate, quantity, date) or amounts in accounting currency given in several currencies.

ebInterface is not a syntax of EN 16931: the other sets do not apply, which the warning EB-02 says whatever the sets. To apply the EN 16931 rules, read the document with `ebinterface.Parse` and validate the UBL or CII that `ubl.Marshal` or `cii.Marshal` writes, following the mapping of AUSTRIAPRO. The taxes other than VAT (`OtherTax`) are part of the total of ebInterface, not of EN 16931, so an invoice that has some breaks the EN 16931 rules on the totals once converted. ebInterface 7.0 is not recognised yet. `zerechnung validate` prints `Format: ebInterface 6.1` instead of a profile, and `/v1/validate` of the server names the format with its version, `ebInterface 6.1` ([PR #192](https://github.com/ritoon/zerechnung/pull/192)).

## Finvoice documents

`validate.XML` recognises a Finvoice invoice (root element `Finvoice` in no namespace, whose attribute `Version` is 3.0 or 2.01) and checks it against the schema of its version, published by Finanssiala, with the same XSD-* rules as CII and UBL (the `Schema` set): both schemas are compiled into Go tables ([PR #190](https://github.com/ritoon/zerechnung/pull/190)). A document encoded in ISO-8859-15, the encoding of Finvoice, is read. The content of `ExternalSpecificationDetails`, which the schemas leave to other schemas, is not checked. FV-01 reports a value the `finvoice` package cannot read (amount, percentage, quantity, date).

Finvoice is not a syntax of EN 16931: the other sets do not apply, which the warning FV-02 says whatever the sets. To apply the EN 16931 rules, read the document with `finvoice.Parse` and validate the UBL or CII that `ubl.Marshal` or `cii.Marshal` writes, following the column EN16931 of the data list of Finanssiala. Finvoice 1.3 and 2.0 are not recognised; TEAPPSXML 3.0 has its own section below. `zerechnung validate` prints `Format: Finvoice 3.0` instead of a profile, and `/v1/validate` of the server names the format with its version, `Finvoice 3.0` ([PR #192](https://github.com/ritoon/zerechnung/pull/192)).

## TEAPPSXML documents

`validate.XML` recognises a TEAPPSXML 3.0 document, the format of the Finnish operator Tieto (root element `INVOICE_CENTER` in no namespace, whose batches give no version or version 3.0 in `FORMAT_VERSION`), and checks it against the schema of the invoices of Tieto (26 March 2018, updated 30 September 2019), with the same XSD-* rules as CII and UBL (the `Schema` set): the schema is compiled into Go tables ([PR #195](https://github.com/ritoon/zerechnung/pull/195)). A document encoded in ISO-8859-1, the encoding of TEAPPSXML, is read. The content of `PAYMENT_CONTROL`, which the schema declares without a type, is not checked. TX-01 reports a value the `teappsxml` package cannot read (amount, percentage, quantity, date), or a document that holds no invoice.

TEAPPSXML is not a syntax of EN 16931: the other sets do not apply, which the warning TX-02 says whatever the sets. To apply the EN 16931 rules, read the document with `teappsxml.ParseAll` and validate the UBL or CII that `ubl.Marshal` or `cii.Marshal` writes, following the correlation table Finvoice 3.0 – TEAPPSXML 3.0 of Tieto. TEAPPSXML 2.x is not recognised. `zerechnung validate` prints `Format: TEAPPSXML 3.0` instead of a profile, as `/v1/validate` of the server does; `validate.Parse` reads the first invoice of a batch and reports the others.

## e-arve files (Estonia)

`validate.XML` recognises an Estonian e-invoice file (root element `E_Invoice` in no namespace) and checks it against the schema of version 1.2.EN of ITL, which accepts version 1.2, with the same XSD-* rules as CII and UBL (the `Schema` set): the schema is compiled into Go tables ([PR #189](https://github.com/ritoon/zerechnung/pull/189)). The content of `CustomContent`, where the EN extension puts the EN 16931 data that version 1.2 has no element for, is not checked: the schema leaves it free (`xs:any`, `processContents="skip"`). EA-01 reports a value the `earve` package cannot read (amount, rate, quantity, date, attached file in base64) or an allowance or charge whose `addCode` is neither DSC nor CHR.

e-arve is not a syntax of EN 16931: the other sets do not apply, which the warning EA-02 says whatever the sets. To apply the EN 16931 rules, read the file with `earve.ParseAll` and validate the UBL or CII that `ubl.Marshal` or `cii.Marshal` writes, following the syntax binding of ITL; a file of version 1.2 has no payment means code (BT-81), which these rules then report. The bank files of e-arve are out of scope. `zerechnung validate` prints `Format: e-arve 1.2.EN` instead of a profile, and `/v1/validate` of the server names the format with its version, `e-arve 1.2.EN` ([PR #200](https://github.com/ritoon/zerechnung/pull/200)).

## Online Számla invoice data (Hungary)

`validate.XML` recognises the invoice data of Online Számla 3.0 (root element `InvoiceData` in the namespace `http://schemas.nav.gov.hu/OSA/3.0/data`), the data that Hungarian sellers report to the NAV, and checks them against the schema 3.0 of the NAV (`invoiceData.xsd`, `invoiceBase.xsd` and `common.xsd`, MIT licence) with the same XSD-* rules as CII and UBL (the `Schema` set): the schema is compiled into Go tables, and gives the verdicts of xmllint on the examples of the NAV and their mutations ([PR #191](https://github.com/ritoon/zerechnung/pull/191)). OSZ-01 reports a value the `onlineszamla` package cannot read (amount, rate, quantity, index, indicator, date).

The invoice data are not a syntax of EN 16931: the other sets do not apply, which the warning OSZ-02 says whatever the sets. To apply the EN 16931 rules, read them with `onlineszamla.ParseAll` and validate the UBL or CII that `ubl.Marshal` or `cii.Marshal` writes; a seller without community VAT number then breaks BR-CO-26, as Online Számla gives its Hungarian tax number. The business validations that the NAV runs on reception (its ERROR and WARN messages) are not checked, and nothing is sent to the NAV. `zerechnung validate` prints `Format: Online Számla 3.0` instead of a profile, and `/v1/validate` of the server names the format with its version, `Online Számla 3.0` ([PR #200](https://github.com/ritoon/zerechnung/pull/200)).

## e-SLOG invoices (Slovenia)

`validate.XML` recognises a Slovenian e-SLOG 2.0 invoice (root element `Invoice` in the namespace `urn:eslog:2.00`) and checks it against the schema `eSLOG20_INVOIC_v200.xsd` of GZS with the same XSD-* rules as CII and UBL (the `Schema` set): the schema is read from the archive of the documentation of August 2020 published by ePOS, at a verified SHA-256, and compiled into Go tables, its numbers other than the amounts being unions of token restrictions ([PR #194](https://github.com/ritoon/zerechnung/pull/194)). The signature `ds:Signature`, which the schema allows after `M_INVOIC`, is not verified. ESLOG-01 reports a value the `eslog` package cannot read (amount, rate, quantity, date).

e-SLOG is not a syntax of the EN 16931 artefacts: the other sets do not apply, which the warning ESLOG-02 says whatever the sets. To apply the EN 16931 rules, read the invoice with `eslog.Parse` and validate the UBL or CII that `ubl.Marshal` or `cii.Marshal` writes. The code lists and the business rules of e-SLOG are not checked. `zerechnung validate` prints `Format: e-SLOG 2.0` instead of a profile, and the report of the server's `/v1/validate` names the same format.

## KSeF invoices (Poland)

`validate.XML` recognises an invoice of the Polish KSeF (root element `Faktura` in the namespace of its logical structure: `http://crd.gov.pl/wzor/2025/06/25/13775/` for the structured invoice FA(3), `http://crd.gov.pl/wzor/2026/03/06/14189/` for the VAT RR invoice FA_RR(1)) and checks it against the schema of its structure of the Ministry of Finance, `schemat_FA(3)_v1-0E.xsd` or `schemat_FA_RR(1)_v1-1E.xsd`, with the three schemas they import, with the same XSD-* rules as CII and UBL (the `Schema` set). The schemas come from the repository CIRFMF/ksef-docs of the ministry (MIT licence) at verified SHA-256 and are compiled together into Go tables, the two roots sharing the domain types ([PR #196](https://github.com/ritoon/zerechnung/pull/196), [PR #202](https://github.com/ritoon/zerechnung/pull/202)). KSF-01 reports a value the `ksef` package cannot read (amount, rate, quantity, flag, date).

An invoice FA(3) also gets, whatever the sets, the 18 content rules of the brochure of the ministry on FA(3) (September 2025) that the data of the invoice decide, KSF-03 to KSF-20 (source `KSeF`, [PR #198](https://github.com/ritoon/zerechnung/pull/198)): the third parties (share of an additional buyer, employee, issuer of a self-billed invoice), the Polish NIP of the buyer outside `NrVatUE`, the prefix PL of the seller of an intra-Community supply, the total of each VAT rate of the lines, the flags of the exemption, of the reverse charge and of the margin procedure, the data of a corrected invoice, the sums of the settlement, the partial payments and the value of the order of an advance invoice. The JST and GV flags of the buyer and the lines of an invoice that must have some are warnings, as the KSeF accepts an invoice without them. The rules that need an interpretation of the brochure or data outside the invoice, the content rules of the brochure on FA_RR(1) and the checks of the KSeF on reception are not run: a VAT RR invoice gets its schema and KSF-01 only.

FA(3) and FA_RR(1) are not syntaxes of EN 16931: the other sets do not apply, which the warning KSF-02 says whatever the sets, naming the structure. To apply the EN 16931 rules, read the invoice with `ksef.Parse` and validate the UBL or CII that `ubl.Marshal` or `cii.Marshal` writes. `zerechnung validate` prints `Format: KSeF FA(3)` or `Format: KSeF FA_RR(1)` instead of a profile, and the report of the server's `/v1/validate` names the same format, `KSeF FA(3)` or `KSeF FA_RR(1)` ([PR #206](https://github.com/ritoon/zerechnung/pull/206)).

## OIOUBL documents (Denmark)

OIOUBL 2.1 is the Danish format of the invoices and credit notes exchanged on NemHandel, the infrastructure of Erhvervsstyrelsen, the Danish Business Authority: a UBL 2.1 `Invoice` or `CreditNote`, valid against the OASIS schema, whose `cbc:CustomizationID` starts with `OIOUBL-` (`OIOUBL-2.1`; the schematron also accepts `OIOUBL-2.01` and `OIOUBL-2.02`). It predates EN 16931 and is not a CIUS of it: its `cbc:TaxExclusiveAmount` holds the VAT amount, the addresses and the endpoint identifiers of the parties are required, and its VAT categories are Danish (StandardRated, ZeroRated, ReverseCharge...). `validate.XML` recognises such a document before the generic UBL case and checks it as NemHandel does ([PR #182](https://github.com/ritoon/zerechnung/pull/182)):

- against the UBL 2.1 schema of its document, with the XSD-* rules (the `Schema` set);
- against the 603 assertions of the OIOUBL schematron 1.17.2 of 1 May 2026, whatever the sets, as the SDI controls apply to a FatturaPA document: F-INV and W-INV for an invoice, F-CRN and W-CRN for a credit note, F-LIB and W-LIB for the parts the documents share (parties, addresses, payment means, allowances and charges, taxes, items, code lists), OIOUBL-Common-GP for the item properties of greenhouse gas emissions. A rule whose identifier starts with W- is a warning, any other an error, as the validator of NemHandel reports them (575 errors and 28 warnings in the catalogue), with the source `OIOUBL` and the messages of the schematron, in English.

The rules of EN 16931 and the national rule sets, written for EN 16931 invoices, do not apply. As for the CIUS-PT, the CIUS-RO and the CIUS-HR, ZeRechnung does not rewrite the assertions by hand: `internal/rules/dk/rules_gen.go` reproduces the schematron, generated from the official archive of git.erst.dk (verified by its SHA-256) by `go generate`, and the pure Go XPath 2.0 interpreter evaluates it with the semantics of Saxon. The four XSLT instructions of the schematron are replaced by the variable or the report that tests the same. The schematron is applied as published, with its slips: the abstract rule `CardAccountCheck`, which the rule of the payment means extends, is not defined, and the rule that the schematron of the invoice declares outside any pattern is never applied, as by the official stylesheet. Run by Saxon, the stylesheet raises the same rules on the 5 official examples, the 6 test documents and the variants of them that Saxon completes; see [[Coverage and accuracy|Coverage-and-accuracy]].

`zerechnung validate` prints `Format: OIOUBL-2.1 Invoice` (or `CreditNote`) instead of a profile, the server reports the format `OIOUBL`, and `zerechnung rules -dk` lists the catalogue. `ubl.Parse` reads an OIOUBL document into the model with its Danish meaning (see [[Reading invoices|Reading-invoices#oioubl-denmark]]); `ubl.Marshal` does not write OIOUBL. The other documents of OIOUBL (order, reminder, statement, application response...), the transport on NemHandel and Nemhandel Faktura (4), whose specification is not published, are out of scope.

## UBL-TR invoices (Turkey)

UBL-TR 1.2.1 is the customization of UBL 2.1 of the Turkish Revenue Administration (Gelir İdaresi Başkanlığı, GİB) for the e-Fatura, the invoice exchanged between taxpayers registered with the GİB, and the e-Arşiv, the invoice to the other buyers: a UBL 2.1 `Invoice`, under the same namespaces and restricted in place, whose `cbc:CustomizationID` is `TR1.2`. It is not a CIUS of EN 16931: its amounts and its taxes (KDV, the other taxes, the VAT withholdings) follow the rules of the GİB. `validate.XML` recognises such an invoice before the generic UBL case, as it does an OIOUBL document, and checks it ([PR #213](https://github.com/ritoon/zerechnung/pull/213), [PR #214](https://github.com/ritoon/zerechnung/pull/214)):

- against the schema of the Invoice document of the UBL-TR 1.2.1 package of the GİB (`UBL-TR1.2.1_Paketi.zip`, at a verified SHA-256), compiled into Go tables, with the same XSD-* rules as CII and UBL (the `Schema` set). The content of the UBL extensions, where the signature goes, is not checked by the schema. UBLTR-01 reports a value the `ubltr` package cannot read (amount, rate, quantity, indicator, date);
- whatever the sets, against the 75 rules (131 assertions) of the UBL-TR schematron of the GİB (`e-FaturaPaketi (29).zip`, files of 21 August 2026, history ending on 1 July 2026) that apply to an invoice: the pattern of the invoice, the code lists and abstract rules it extends, and the nine rules that the schematron declares outside any pattern (dates of issue, country, currency, unit, channel and MIME codes), which the skeleton of ISO Schematron applies with its first pattern. Its assertions have no identifier: each is reported under the identifier of its abstract rule (`ProfileIDCheck`, `InvoiceTypeCodeCheck`…), with its Turkish message, all as errors, with the source `UBL-TR`. `validate.Catalog(validate.Turkey)` lists them.

The schematron declares no query binding, so the stylesheet that the skeleton of ISO Schematron compiles from it is of version 1.0, which an XSLT 2.0 processor runs in XPath 1.0 compatibility mode; the package evaluates it the same way. An e-Arşiv invoice (scenario `EARSIVFATURA`) gets the schematron with the parameter `type` set to `earchive`, as the e-Arşiv applications set it. The rules of the envelope (StandardBusinessDocument) and of the other documents of the e-Fatura system are out of scope; the rules that compare the parties of the invoice with the sender and the receiver of the envelope pass. The rule of the dates of issue (`TimeCheck`) compares them with the current date, in UTC. As for the OIOUBL schematron, ZeRechnung does not rewrite the assertions by hand: `internal/rules/tr/rules_gen.go` reproduces the schematron, generated from the official archive (verified by its SHA-256) by `go generate`, and the pure Go XPath interpreter evaluates it. Run by Saxon-HE 12.10, the compiled stylesheet raises the same rules, on the same elements and with the same messages, on the 28 examples of the GİB and the 3 test invoices, and the same rules on the 13,017 of 13,194 variants that Saxon completes; see [[Coverage and accuracy|Coverage-and-accuracy#ubl-tr]].

UBL-TR is not a CIUS of EN 16931: the EN 16931 rules and the national rule sets do not apply, which the warning UBLTR-02 says whatever the sets. To apply the EN 16931 rules to its data, read the invoice with `ubltr.Parse` and validate the UBL or CII that `ubl.Marshal` or `cii.Marshal` writes. It then breaks BR-CO-26 when the seller is identified by its tax number alone (VKN or TCKN, which is BT-32), BR-CL-10 with the schemes of the Turkish identifiers (MERSISNO…), BR-CL-24 with the XSLT style sheet that UBL-TR invoices attach, and BR-CO-16 with a VAT withholding (TEVKIFAT), as UBL-TR deducts the VAT withheld from the amount due. Here the commercial test invoice of the `ubltr` package, written by `ubltr.Marshal` and not sealed:

```text
$ zerechnung validate ticari.xml
Format: UBL-TR TR1.2 (TICARIFATURA)
error [syntax] XSD-MISSING: an element in a namespace other than "urn:oasis:names:specification:ubl:schema:xsd:CommonExtensionComponents-2" is missing in ext:ExtensionContent (/Invoice/ext:UBLExtensions/ext:UBLExtension/ext:ExtensionContent, line 5)
warning [syntax] UBLTR-02: UBL-TR TR1.2 (TICARIFATURA) is not a CIUS of EN 16931: the UBL-TR 1.2.1 schema and the UBL-TR schematron of the GİB and the readability of the values (UBLTR-01) are checked, not the EN 16931 or other national rules. Convert it to UBL or CII (package ubltr) to check the EN 16931 rules on its data. (/Invoice, line 2)
1 error(s), 1 warning(s)
```

`zerechnung validate` prints the customization identifier and the scenario instead of a profile, `-json` adds a `format` field, and `zerechnung rules -tr` lists the catalogue. The HTTP server does not recognise UBL-TR yet: its `/v1/validate` names the format UBL ([PR #219](https://github.com/ritoon/zerechnung/pull/219), in review, adds it). The `ubltr` package reads and writes the invoice (see [[Reading invoices|Reading-invoices#ubl-tr-turkey]]). The transmission to the GİB or to the private integrators, the application responses, the e-İrsaliye (despatch advice) and the e-Defter are out of scope.

### Seal (mali mühür)

An e-Fatura or e-Arşiv invoice carries the financial electronic seal (mali mühür) of the taxpayer or of its private integrator, or the qualified electronic signature of a sole proprietor: an enveloped XAdES-BES signature in the first UBL extension, which `cac:Signature` refers to by its Id. Whatever the sets, `validate.XML` checks the signature of a signed UBL-TR invoice as `ubltr.VerifySignature` does ([PR #215](https://github.com/ritoon/zerechnung/pull/215)): integrity (TR-SIG-02), signed signing time and signing certificate of XAdES-BES, and a signing time not later than the reception (03), the reference of `cac:Signature` to the signature (04, a warning) and the signer that it names, the VKN or TCKN in the serial number of the subject of the certificate (05, a warning, as a private integrator may seal the invoices of its customers with its own seal), and the certificate: validity, chain, revocation (06 to 08). These seven rules, with the source `UBL-TR seal`, belong to the `Turkey` set. The certificate is checked against `Options.Trust` (roots, intermediates, CRLs, OCSP responses), at `ReceivedAt`, or `Trust.At` when it is zero. TR-SIG-09 (chain not checked, without roots) and TR-SIG-10 (revocation unknown) are reported by `ubltr.VerifySignature` only, as ES-SIG-11 and ES-SIG-12 for FACe; so is TR-SIG-01: an unsigned invoice is left to the schema, which requires an element in the UBL extension (XSD-MISSING).

```go
report := validate.XML(sealed, &validate.Options{
	Trust:      validate.TrustOptions{Roots: kamuSMRoots, CRLs: crls},
	ReceivedAt: receivedAt,
})
```

The UBL-TR schematron checks the form of the signature too (`XadesSignatureCheckForInvoice`, `SignatureMethodCheck`, `TransformCountCheck`, `SignatureCheck`): it admits one transform per reference and requires `xades:SigningCertificate` of XAdES 1.3.2, where XML Signature and XAdES admit more, which `ubltr.VerifySignature` accepts. Nothing is fetched, and neither the root of Kamu SM nor those of the providers of qualified certificates are embedded; the certificate policies of Kamu SM, which tell a seal from a qualified electronic signature, are not checked.

`validate.Tree` does not keep what the signature covers, and does not check it. `zerechnung validate` describes the seal of a UBL-TR invoice (`Signature:` line: signer, signing time, VKN or TCKN; `signature` field with `-json`), and `-roots` checks its chain against trusted roots. See [[Reading invoices|Reading-invoices#sealed-ubl-tr-invoices]] for `ubltr.Sign`, `ubltr.ReadSignature` and `ubltr.VerifySignature`, and [[Coverage and accuracy|Coverage-and-accuracy#ubl-tr-seal]] for the cross-checks with xmlsec1 and EU DSS.

## E-reporting reports (France)

`validate.XML` recognises a report of the French e-reporting (root element `Report` in no namespace, see [[Reading invoices|Reading-invoices#e-reporting-reports-france]]) and checks it against the five XSD of the flux 10 of France_RFE 1.4.0.04, compiled into the package, with the same XSD-* rules as the invoices (the `Schema` set); xmllint accepts and rejects the same reports. The schemas type the dates as strings: ER-01 (error, `Schema` set) reports the values that `ereporting.Parse` cannot read, such as a date that is not AAAAMMJJ or a time of transmission that is not AAAAMMJJHHMMSS.

The report is then checked against the rules of the PPF on its content, whatever the sets ([PR #171](https://github.com/ritoon/zerechnung/pull/171)): the 150 assertions of the schematron `Flux10.sch` of France_RFE 1.4.0.04, drawn from annex 7 v1.8 of the external specifications of the DGFiP. They check the transmission (identifier, date and time, type, sender, declarant), the transactions report (periods, invoice types and business processes, identifiers and dates, identifiers of the seller and of the buyer by scheme, countries, VAT categories, rates and exemptions, amounts and totals, currencies) and the payments report (period, dates, rates, amounts). All are errors, with the source `Flux10`, and are evaluated by the XPath 2.0 interpreter of the CIUS-PT, CIUS-RO, CIUS-HR and BR-FR-CDV rules; `validate.Catalog(validate.France)` lists them.

The assertions of the schematron have no identifier, and a code of annex 7 recurs within a pattern and across patterns. A rule takes the identifier of its pattern, and the second and following assertions of a pattern a suffix `-2`, `-3`…, in schematron order: `F10-TRANSMISSION-G1.104`, `F10-TRANSMISSION-G1.104-2`. The messages are the French ones of the schematron, with the code of annex 7 and its source; here the test report of the `ereporting` package, with the total without VAT of an invoice changed to 950.5:

```text
$ zerechnung validate report.xml
Format: e-reporting (flux 10)
error [Flux10] F10-TOTAL-G1.53: [G1.53] Le montant total hors taxe (950.5) doit être égal à la somme des bases d'imposition TVA (950), avec une tolérance de 0,01 EUR par montant HT additionné. | Source : Annexe 7 v1.8 G1.53 (/Report/TransactionsReport/Invoice[1], line 29)
1 error(s), 0 warning(s)
```

A report is not an invoice: the other sets do not apply. The checks that need the directories of the PPF (whether a SIREN, a country or a currency code exists) are not made.

```go
report := validate.XML(xml, nil) // XSD-*, ER-01 and the 150 rules of the PPF (F10-*)
```

The XSLT `Flux10.xslt` of France_RFE, run by Saxon-HE 12.10, raises the same assertions with the same messages and values on the 155 test reports (see [[Coverage and accuracy|Coverage-and-accuracy#french-e-reporting-reports]]).

## CDAR statuses (France)

`validate.XML` recognises a status of the life cycle of a French invoice: a CDAR D22B message (`rsm:CrossDomainAcknowledgementAndResponse`), which the approved platforms exchange with each other and send to the PPF (see [[Reading invoices|Reading-invoices#cdar-statuses-france]] for the `cdar` package). It checks the message against the CDAR D22B "uncoupled" schema of France_RFE 1.4.0.04, with the same XSD-* rules as CII and UBL (the `Schema` set), then against the 43 assertions of the BR-FR-CDV schematron of the FNFE-MPE: BR-FR-CDV-01 to 16, the code lists BR-FR-CDV-CL-01 to 11 (status, reason and action codes, roles, schemes) and BR-FR-04 on the invoice type. They keep the identifiers, levels and messages of the schematron, with the source `BR-FR-CDV`, and are evaluated by the XPath 2.0 interpreter of the CIUS-PT, CIUS-RO and CIUS-HR rules.

The BR-FR-CDV rules apply whatever the sets, as the SDI controls do for a FatturaPA document: a status is French. `validate.Catalog(validate.France)` lists them. The rules of the invoices do not apply to a status. The parity job runs the XSLT `BR-FR-CDV-Schematron-CDAR.xslt` of France_RFE with Saxon-HE 12.10 on the 59 examples of statuses and 2,090 variants of the mutation cases: same rules at the same levels on all 2,149 ([PR #162](https://github.com/ritoon/zerechnung/pull/162)). The WARNING version of the schematron is not reproduced.

```text
$ zerechnung validate UC3_F202500005_04-CDV-210_Refusee.xml
Format: CDAR D22B, status 210 Refusée
0 error(s), 0 warning(s)
```

`-json` adds a `format` field, and `/v1/validate` of the server names the format `CDAR D22B`.

## Factur-X or CEN rules

A BASIC or EXTENDED invoice gets the Factur-X 1.09.2 schematron of its profile (FNFE-MPE / FeRD). It is the official reference for these profiles, and Mustang applies it too. It repeats the CEN business rules, with some differences:

- it checks code lists against its own lists (rules FX-SCH-A, instead of the CEN's BR-CL);
- it keeps only part of the CII syntax rules;
- it raises CII-SR-465 and CII-SR-466 (contact with a person name and a department) as errors;
- it refuses a BT-24 with an obsolete spelling (FX-PROFILE-03 as an error).

The two sets of code lists differ on a few codes: electronic address scheme 9958, allowance reasons ABK, ADZ and CAO, packaging units (`PackageQuantity`) in EXTENDED...

An EN 16931 invoice gets this schematron when it is the XML of a Factur-X PDF. `zerechnung.Check` and `zerechnung.Create` set `validate.Options.Hybrid`, and `zerechnung validate -hybrid` sets it for an XML file.

Without `Hybrid`, an EN 16931 invoice gets the CEN 1.3.17 rules, as in the KoSIT validator. Its identifier, `urn:cen.eu:en16931:2017`, is that of any CII invoice that conforms to EN 16931 without a CIUS, and nothing in the XML says it is meant for a Factur-X PDF. The verdicts then differ only on code lists, on the `currencyID` attribute of an amount other than the VAT total (CII-DT-031: an error for the CEN, allowed by Factur-X), and on the severity of CII-SR-465 and CII-SR-466.

## Profiles admitted by country

The official schematrons do not check the profile. These checks have identifiers of their own:

| Rule | Severity | Set | Finding |
|---|---|---|---|
| FR-PROFILE-01 | error | `France` | MINIMUM, excluded from the French reform |
| FR-PROFILE-02 | warning, error with `Platform` | `France` | BASIC, which the reform does not list (absent from the FNFE-MPE package and from the directory capabilities) |
| FR-PROFILE-03 | error | `France` with `RejectBasicWL` | BASIC WL, admitted today with no published end date. The option lets you refuse it now, or once it is no longer admitted. |
| DE-PROFILE-01 | error | `GermanyProfile` | MINIMUM and BASIC WL, which the BMF does not accept as e-invoices (BMF letter of 15/10/2024: ZUGFeRD from 2.0.1, except these two profiles) |

In France, EN 16931 and EXTENDED-CTC-FR are the base and EXTENDED is admitted. In Germany, BASIC, EN 16931, EXTENDED and XRECHNUNG are accepted. `Auto` does not apply BR-DE to a ZUGFeRD invoice: those rules concern XRECHNUNG only, and apply to it whatever the rule sets.

## Germany: Leitweg-ID and GEBA

The XRechnung schematron requires BT-10 (BR-DE-15) and accepts the electronic address schemes 0204 (Leitweg-ID) and 0246 (GEBA) without checking their form. The `Germany` set also checks their format and check digits, as warnings and with identifiers of its own. A malformed value is not checked for its check digits.

| Rule | Severity | Values | Finding |
|---|---|---|---|
| DE-LEITWEG-01 | warning | BT-10; BT-34 and BT-49 with scheme 0204 | Format of the Leitweg-ID Formatspezifikation 2.0.2: a Grobadressierung of 2, 3, 5, 8, 9 or 12 digits starting with the code of a Land (01 to 16) or of the Bund (99), an optional Feinadressierung of 1 to 30 letters or digits, two check digits, separated by "-" |
| DE-LEITWEG-02 | warning | same | Check digits, ISO/IEC 7064 MOD 97-10. The message gives the expected digits. |
| DE-GEBA-01 | warning | BT-34 and BT-49 with scheme 0246 | Format of the GEBA Formatspezifikation 1.0.1: `DE` and the 9 digits of the W-IdNr, then optionally "-" and a 5-digit Unterscheidungsmerkmal, then optionally "." and a sub-address of 1 to 8 letters or digits |
| DE-GEBA-02 | warning | same | Check digit of the W-IdNr (ISO 7064 MOD 11,10, as for the USt-IdNr) |

In an XRECHNUNG invoice, BT-10 carries the Leitweg-ID of the public buyer. A B2B invoice that puts another reference there gets DE-LEITWEG-01, which it can ignore.

## France: B2G invoices for Chorus Pro

The `ChorusPro` set checks an invoice sent to a public body, to catch Chorus Pro rejections early. It is never applied automatically, because nothing in the XML says that the buyer is public. The requirements that depend on how the public body is set up in the Chorus Pro directory go in `PublicBuyer`:

```go
report := validate.XML(xml, &validate.Options{
	Rules:       validate.Default | validate.France | validate.ChorusPro,
	PublicBuyer: validate.PublicBuyer{ServiceCodeRequired: true, EngagementRequired: true},
})
```

| Rule | Check | Chorus Pro rejection avoided |
|---|---|---|
| CPRO-01 | The public body is identified by its SIRET: BT-46 with scheme 0009 (reform), or a 14-character BT-47 with scheme 0002 or no scheme (historical Chorus Pro format) | COD-021 |
| CPRO-02 | This SIRET has 14 digits and a valid Luhn key (for La Poste, the sum of the digits is a multiple of 5) | n/a |
| CPRO-03 | The service code (BT-10) is present, if `ServiceCodeRequired` | COD-022 |
| CPRO-04 | The service code has at most 100 characters: letters, digits, space, `_` and `-` | FOR-009, FOR-047 |
| CPRO-05 | The engagement number (BT-13), or failing that the contract reference (BT-12), is present, if `EngagementRequired` | COH-053 |
| CPRO-06 | BT-13 and BT-12 have at most 50 characters | FOR-013 |
| CPRO-07 | The document type (BT-3) is not 751 | COD-001 |
| CPRO-08 | The invoice number (BT-1) and the preceding invoice number (BT-25) have at most 20 characters: ASCII letters and digits, space, `-`, `+`, `_` and `/` | FOR-049 |

Sources: EDI annex of the Chorus Pro external specifications V4.23 (rules G1.05, G2.06, G2.07, G2.16 to G2.19, G2.29, G3.01, G3.03, G3.04, S2.04, S2.13), error message annex V3.02, Chorus Pro file of the DGFiP external specifications v3.1 (invoice number limited to 20 characters in B2G after the reform). No official schematron covers these checks, so the identifiers are specific to ZeRechnung. What Chorus Pro checks in its directory (that the SIRET and service code exist, that the body is active) cannot be checked offline.

## France: approved platform mode

An approved platform (plateforme agréée) checks an invoice of the flux 2 before it accepts it, and rejects it with a status 213 Rejetée when it fails. `Platform: true`, and `zerechnung validate -platform`, validate as it does ([PR #179](https://github.com/ritoon/zerechnung/pull/179)):

- the French rules apply whatever `Rules` and `Auto`, in their standard version, whose assertions are all fatal;
- MINIMUM (FR-PROFILE-01) and BASIC (FR-PROFILE-02, a warning outside this mode) are refused; BASIC WL follows `RejectBasicWL`;
- `zerechnung.Check` reports as errors what the Factur-X specification requires of the attachment and of its XMP description: PDF-11 (file name `factur-x.xml`), PDF-17 (MIME type `text/xml`), PDF-26 and PDF-27 (XMP schema version and namespace);
- the findings come in the order of the explanatory note of the FNFE-MPE v1.4.0: schema, rules of EN 16931 and of the profile (EXTENDED-CTC-FR, Factur-X), rules BR-FR, then Chorus Pro;
- CDAR statuses and e-reporting reports are unchanged: their rules already apply in their fatal version.

`cdar.Rejected` then builds the status 213 from the report, with one detail per error, whose reason is the one `cdar.RejectReason` finds for it:

| Errors | Reason |
|---|---|
| Totals (BG-22): BR-CO-10 to BR-CO-16, and their BR-FREXT and BR-FXEXT versions | `MONTANTTOTAL_ERR` |
| VAT breakdown (BG-23): BR-CO-17, BR-xx-08, BR-xx-09, and their BR-FREXT and BR-FXEXT versions | `CALCUL_ERR` |
| Electronic addresses BT-34 and BT-49: BR-62, BR-63, BR-CL-25, and the BR-FR rules on them | `ADR_ERR` |
| Chorus Pro (CPRO-*) | `REJ_CONT_B2G` |
| Any other error | `REJ_SEMAN` |

These are codes of the list of the status 213 (BR-FR-CDV-CL-09_MDT-113_213). `NON_CONFORME`, `TX_TVA_ERR` and `SIRET_ERR` are not: the buyer gives them, with the statuses 206 to 208 and 210. What needs a state or the network stays with the platform: the duplicates (`DOUBLON`, `REJ_UNI`), the directory and the routing (`DEST_INC`, `REJ_ADR`, status 221), the transmission to the PPF, the archiving, and the reasons the report cannot tell (`REJ_COH`, `REJ_REF_PJ`, `REJ_ASS_PJ`). The HTTP server takes the option as `platform` ([PR #183](https://github.com/ritoon/zerechnung/pull/183)).

## Peppol BIS Billing 3.0

The `Peppol` set applies the Peppol BIS Billing 3.0 schematron of the invoice's syntax, release 3.1.0 (23 November 2026, mandatory from 22 February 2027), which ZeRechnung applies from now on, before that date, in place of release 3.0.22 ([PR #177](https://github.com/ritoon/zerechnung/pull/177)): the 94 rules of `PEPPOL-EN16931-CII.sch` to a CII invoice, and the 294 assertions of `PEPPOL-EN16931-UBL.sch` to a UBL invoice, checked on the UBL document itself and not on its CII view.

Both share:

- the PEPPOL-EN16931-R rules: business process BT-23, specification identifier BT-24, buyer or order reference, electronic addresses of seller and buyer, a single note, VAT totals, allowances and charges, line net amount, line periods;
- identifier formats by ICD scheme (PEPPOL-COMMON-R: GLN, Norwegian, Swedish, Danish, Belgian, Dutch and Luxembourgish organisation numbers, Italian codes, Australian ABN...), and the Belgian, Dutch and Luxembourgish VAT identifiers;
- restricted code lists;
- Norwegian, Danish, Italian, Swedish and Dutch national rules, applied by the seller's country.

The UBL schematron also has rules of its own: no empty element (PEPPOL-EN16931-R008), one currency for all amounts (R051), allowances on the price (R044, R046), invoice and credit note type codes (P0100, P0101, P0112), VAT exemption reasons (P0104 to P0111), Greek (GR-*), Icelandic (IS-R-*), German (DE-R-*) and Slovak (SK-R-*) national rules, and the 120 cardinality rules PEPPOL-EN16931-R141 to R276: an element of the semantic model that is present has each of its mandatory children exactly once.

What passed release 3.0.22 and fails 3.1.0 becomes an error: an element present without one of its mandatory children, or with two (R141 to R276, UBL only), a GLN that is not 13 digits (PEPPOL-COMMON-R040), a Belgian enterprise number that does not start with 0 or 1 (R043), a malformed Dutch identifier (R054 to R057, warnings before), an external attachment of a German invoice without an absolute URL (DE-R-T02), a Danish classification version (DK-R-003, in CII too) and, for a Danish buyer, a legal identifier without scheme 0184 (DK-R-017, now in CII). Release 3.1.0 also adds warnings on the Belgian and Luxembourgish VAT identifiers (R062, R058), the Luxembourgish national identifier (R059) and the domestic Slovak invoice (SK-R-001 to SK-R-007), limits SE-R-006 to a Swedish buyer and drops GR-R-001-5. The rules of the SBDH envelope (BR-SBDH-*) are not applied: the package reads the invoice, not its envelope.

### When it applies

It applies automatically when BT-24 is the Peppol identifier (`urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:billing:3.0`, profile `invoice.ProfilePeppol`) or the Self-Billing one (profile `invoice.ProfilePeppolSelfBilling`, see [Self-Billing](#self-billing)), whatever the sets in `Rules`. Otherwise only on request (`Rules: validate.Default | validate.Peppol`, `zerechnung validate -peppol`).

`Auto` never adds it. Most valid Factur-X and ZUGFeRD invoices do not meet these rules (no Peppol BT-23, no electronic address, no buyer reference), and applying them unconditionally would flag them wrongly. In UBL, BT-24 is `cbc:CustomizationID`. `cii.Marshal` and `ubl.Marshal` write the Peppol BT-23 (`invoice.ProcessPeppolBilling`) for a Peppol invoice that has none.

### Self-Billing

In Peppol BIS Self-Billing 3.0, the buyer issues the document on behalf of the seller: a self-billed invoice (type code 389), a self-billed debit note (527) or a self-billed credit note (261). Its BT-24 is `urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:selfbilling:3.0` (profile `invoice.ProfilePeppolSelfBilling`, `PEPPOL-SELF-BILLING`) and its BT-23 `urn:fdc:peppol.eu:2017:poacc:selfbilling:01:1.0`, which `ubl.Marshal` writes by default for that profile (see [[Reading invoices|Reading-invoices#peppol-bis-self-billing]]).

For such a UBL document, the `Peppol` set applies the 185 assertions of the Self-Billing schematron `PEPPOL-EN16931-UBL-SB.sch`, release 3.1.0, instead of those of Billing: 178 errors and 7 warnings, with the same identifiers as Billing 3.1.0, cardinality rules included. Only four rules differ: PEPPOL-EN16931-R004 requires the Self-Billing identifier, R007 the Self-Billing process (or one of the two French Peppol processes, as for Billing), and P0100 and P0101 admit 389 and 527 for an invoice and 261 for a credit note. The schemes 0096 and 0198 (PEPPOL-COMMON-R052, R053) are checked after the Belgian VAT identifier (R062), as in its schematron. Self-Billing has none of the national rules of Billing, nor PEPPOL-EN16931-P0112. The other rule sets apply as to any invoice: the `Slovakia` set, for one, is added by `Auto` for a seller in Slovakia, as the eFaktúra carries self-billed invoices and credit notes with the requirements of the invoice 380.

Self-Billing has no CII syntax. A CII invoice that declares it gets the Peppol rules of Billing for CII, whose PEPPOL-EN16931-R004 refuses its identifier.

`Profile: invoice.ProfilePeppolSelfBilling` (`zerechnung validate -profile peppol-self-billing`) checks an invoice as a self-billed one, and `Profile: invoice.ProfilePeppol` a self-billed invoice as a Billing one: each then breaks the identifier and process rules (R004, R007) of the profile it is checked against, and a self-billed invoice between two Slovak parties also P0112 of Billing for its type code 389.

The self-billing agreement between the buyer and the seller, which Self-Billing requires, is not carried by the invoice, so it is not checked.

### Quirks reproduced from the schematrons

The rules reproduce each schematron as written. The CII schematron sometimes targets UBL more than CII:

- PEPPOL-EN16931-P0100 looks at `ram:ExchangedDocument/ram:TypeCode`, which a CII invoice does not have (the document is `rsm:ExchangedDocument`), so the rule never fires;
- DK-R-007 looks for the direct debit mandate under the payment means, while CII puts it in the payment terms;
- PEPPOL-EN16931-R002 also fails for a single note with a subject code.

Since release 3.1.0, the CII schematron looks up the VAT identifier under the CII `schemeID` `VA`, so the Norwegian, Swedish and Italian rules apply to a seller whose VAT identifier has that country, and it no longer checks the `ram:GlobalID` of the delivery location and of the item. Where the reference validator would stop on an XPath type error, the first value is used, and an assertion that needs a value that cannot be cast is skipped.

In UBL, the seller's country for the Norwegian, Italian and Greek rules, and for SK-R-001, is the prefix of its first VAT identifier (or that of its tax representative), and its address only when there is none. The Danish, Icelandic, Dutch and German rules, and the Slovak rules on the addresses (SK-R-002 to SK-R-007), look at addresses. The SK-R rules partly overlap the `Slovakia` set (SK-01 to SK-03, SK-15): each raises its own identifiers.

Greek invoices between businesses follow decision A.1017/2020 (ΦΕΚ Β' 457/2020): EN 16931 and the business rules of Peppol BIS. When such an invoice declares Peppol BIS Billing 3.0 in BT-24, the Greek rules check the invoice number in six segments (issuer's TIN, date, branch, myDATA document type, series, number), the names of the parties, the EL VAT identifiers, the electronic address scheme 9933, one MARK number and at most one invoice URL (GR-R-001-1 to GR-R-010, GR-S-008-1, GR-S-011). `ubl.Parse` and `ubl.Marshal` read and write the MARK and the URL as additional supporting documents (BG-24). GR-R-009 and GR-R-010 require the scheme 9933, which the decision does not. An invoice that declares only EN 16931 gets the EN 16931 rules alone. The data that decision A.1112/2025 adds to the invoices of the certified providers (the identifier UID, the authentication string, the QR code) is not checked ([PR #188](https://github.com/ritoon/zerechnung/pull/188)).

The UBL schematron has its own oddities: PEPPOL-EN16931-R080 applies only to a credit note, DK-R-005 to DK-R-011 only to an invoice, NL-R-001 only to a `cbc:CreditNoteTypeCode`. IS-R-009 and IS-R-010 look for the due date at document level, where a credit note does not carry it. DE-R-022 compares file names case-sensitively.

## NLCIUS (the Netherlands)

The `Netherlands` set applies the rules of NLCIUS, the Dutch CIUS of EN 16931, as the Dutch Peppol authority (NPa) publishes them in its validation artefacts (release of 2026-05-21, in force on 17 August 2026).

- To a CII invoice, it applies the 32 assertions of the `nlcius` pattern of `NLCIUS-CII-validation.sch` (NLCIUS-CII 1.0.3.13).
- To a UBL invoice (SI-UBL 2.0), it applies the 35 assertions of the `nlcius` pattern of `si-ubl-2.0-nlcius.sch` and of the `SI-UBL-VERSION` pattern of `si-ubl-2.0.sch` (SI-UBL 2.0.3.13), checked on the UBL document itself.
- To a UBL invoice that declares the G-account extension, it applies the 9 assertions of the `g-account-extension` pattern of `si-ubl-2.0-ext-gaccount.sch` (version 1.0.2.13) instead of `SI-UBL-VERSION`.

The EN 16931 rules these validators include are those of the `EN16931` set.

The BR-NL rules cover the KVK or OIN identifier of a Dutch seller and buyer (BR-NL-1, BR-NL-10), the buyer or order reference (BR-NL-2, BR-NL-13), complete addresses (BR-NL-3 to BR-NL-5), document type codes (BR-NL-7, and in UBL BR-NL-8 and BR-NL-9) and the payment means (BR-NL-11, BR-NL-12). About twenty warnings discourage data that is pointless in the Netherlands (BR-NL-19 to BR-NL-35) and empty elements.

### When it applies

It applies automatically when BT-24 is the NLCIUS identifier (`urn:cen.eu:en16931:2017#compliant#urn:fdc:nen.nl:nlcius:v1.0`, profile `invoice.ProfileNLCIUS`), alone or followed by the G-account extension (`#conformant#urn:fdc:nen.nl:gaccount:v1.0`), whatever the sets in `Rules`. Otherwise only on request (`Rules: validate.Default | validate.Netherlands`, `zerechnung validate -nl`).

As with Peppol, `Auto` never adds it: a seller established in the Netherlands is not required to issue NLCIUS invoices.

The schematrons choose which invoices they target, and ZeRechnung does the same. Most rules apply only to a supplier established in the Netherlands (BT-40); BR-NL-13 (and BR-NL-7 in CII) apply to every NLCIUS invoice. On a UBL invoice that does not declare itself NLCIUS, the requested set reports SI-V20-INV-R000, like the SI-UBL validator.

### Quirks reproduced from the schematrons

The rules reproduce each schematron as written, rule order included: an element is checked only by the first rule whose context matches it. A few assertions of the artefacts can therefore never fire and are not written: BR-NL-9 and BR-NL-31 in CII; BR-NL-32-2, BR-NL-32-3 and the assertions with the message of BR-NL-34 in UBL (an allowance or charge reason code, at document or line level, gives BR-NL-32-1).

The two schematrons also differ from each other. In CII, BR-NL-1 applies only if the seller has a `ram:SpecifiedLegalOrganization`, BR-NL-10 requires a legal identifier for the buyer whatever its country, and type codes are compared as numbers (`0380` equals 380). In UBL, BR-NL-11 targets only an invoice, not a credit note.

### The G-account extension

The G-rekening extension (G-account, `#conformant#urn:fdc:nen.nl:gaccount:v1.0` in BT-24) has part of the amount due paid into the supplier's blocked account. A validator picks its artefacts from BT-24, and ZeRechnung does the same for a UBL invoice whose `cbc:CustomizationID` contains the extension identifier: the `g-account-extension` pattern then replaces `SI-UBL-VERSION`, which these artefacts do not include, and its rules apply with no other condition.

- BR-GA-0 and its own version check (SI-V20-INV-R000) look at every `cbc:CustomizationID`.
- On an `Invoice`, BR-GA-1 and BR-GA-2 require two payment terms (NL-GA-01) and two payment means (BG-16).
- BR-GA-3 requires the sum of the payment term amounts (NL-GA-03) to equal the amount due (BT-115), compared in exact decimals.
- BR-GA-4 and BR-GA-5 require a reference (NL-GA-02) in each payment term and an identifier (NL-GA-04) in each payment means.
- BR-GA-6 requires each reference to point to an identifier, and BR-GA-7 exactly one payment means with the identifier `GACCOUNT`.

The `nlcius` pattern applies as to any SI-UBL 2.0 invoice. These artefacts also change the CEN syntax rules: an invoice that declares the extension does not get UBL-CR-411, UBL-CR-453 and UBL-CR-459 (payment means identifier, payment terms reference and amount), which the extension uses.

The NPa publishes no G-account extension for NLCIUS-CII, so a CII invoice that declares it gets the NLCIUS rules only. Reading and writing the extension data is described in [[Reading invoices|Reading-invoices#the-nlcius-g-account-extension]].

## CIUS-IT (Italy)

The `Italy` set applies the Italian technical rules (*Regole tecniche* of art. 3 of d.lgs. 148/2018, version 2.7, whose rules have not changed since 2.5 but for one legal reference). They publish no schematron: the rules are written from their tables, with their identifiers, and the Italian text prevails where the English translation differs.

- The CIUS-IT rules of appendix 2 (BR-IT, BR-IT-DC): 59 of the 61 rules, on lengths and character sets, addresses and provinces, identifiers, payment means, VAT categories and split payment. BR-IT-DC-291 and BR-IT-DC-480 depend on facts the invoice does not carry. Three rules that only decide how the SDI maps a value are warnings (BR-IT-DC-150, BR-IT-220, BR-IT-250).
- The rules of the Italian extensions of appendix 3 (BR-IT-DE-001 to 042, 050 to 052), see below.
- Checks specific to ZeRechnung, as warnings: the specification identifier against the countries of the parties (IT-PROFILE-01), the format and check character of the Partita IVA (IT-PIVA-01/02) and of the Codice Fiscale (IT-CF-01/02).

The rules marked IT in the tables (BR-IT-DC, BR-IT-DE) apply only to a seller in Italy (BT-40). On a UBL invoice, the rules of appendix 2 run on a CII view of the document; every finding is located in the UBL.

### When it applies

It applies automatically when BT-24 is a CIUS-IT identifier (`urn:cen.eu:en16931:2017#compliant#urn:fatturapa.gov.it:CIUS-IT:2.0.0`, profile `invoice.ProfileCIUSIT`), alone (cross-border invoice) or followed by the Italian extension (`#conformant#urn:fatturapa.gov.it:EXT-IT:1.0.0`, domestic invoice), whatever the sets in `Rules`. Otherwise only on request (`Rules: validate.Default | validate.Italy`, `zerechnung validate -it`). `Auto` never adds it.

### The Italian extensions (EXT-IT)

The domestic invoice of an Italian seller carries FatturaPA data that no business term holds. Appendix 4.2 gives its UBL layout: UBL extensions (`ext:UBLExtension`) and UBL elements outside EN 16931. The 45 rules of appendix 3 check them, as errors ([PR #82](https://github.com/ritoon/zerechnung/pull/82)):

- the extensions, recognised by their URI: `urn:fdc:agid.gov.it:fatturapa:` followed by `SoggettoEmittente` (BR-IT-DE-001), `TipoDocumento` (002), `TipoRitenuta` (003), `Art73` (004), `RiepilogoIVA:Arrotondamento` (005) or `ScontoMaggiorazione` (006 to 008), possibly followed by `::` and an index (`TipoRitenuta::2` for the second withholding). The technical rules do not give these URIs: they come from the AgID documentation of the domestic invoice;
- the withholdings, `cac:WithholdingTaxTotal` (009 to 013): one or two, each with its type, amount, category S, rate, scheme SWT and reason for payment;
- the main invoice (`cac:BillingReference/cac:AdditionalDocumentReference`) and the transport documents, with their dates (014 to 016, 040 to 042);
- the tax regime, the permanent establishment (`cac:AgentParty`) and the third-party intermediary (`cac:ServiceProviderParty`) of the seller (017 to 023, 050, 051);
- the identifiers of the tax representative (024, 025), the carrier, pickup and shipment of the delivery (026 to 035), the delivery terms (036), the early payment discount and late payment penalty (037, 038) and the order number of a line (039).

The code lists (document types, withholding types, tax regimes, issuers) are those of the FatturaPA 1.2.4 schema. BR-IT-DE-052, written with business terms, applies to both syntaxes: an invoice line that references a purchase order line (BT-132) needs a purchase order reference, in the header (BT-13) or in the line. The other rules apply to UBL only, the only syntax appendix 4.2 extends. The EN 16931 syntax rules report these extensions and elements as UBL-CR warnings.

Two points of appendix 3 contradict other texts. The extension `ScontoMaggiorazione` holds one or more `cac:AllowanceCharge`, but the UBL 2.1 schema admits a single element in an `ext:ExtensionContent`: an extension with two discounts gets XSD-COUNT. BR-IT-DE-040 requires `NA` as the transport document line reference, where the table of appendix 4.2 says `0`: ZeRechnung follows the rule. The AgID documentation adds rules that appendix 3 does not have (BR-IT-DE-043 to 049 among them): they are not checked.

## CIUS-PT (Portugal)

The `Portugal` set applies CIUS-PT 2.1.1, the Portuguese CIUS of EN 16931 for B2G invoices, as eSPap publishes it in its schematron (`urn_feap.gov.pt_CIUS-PT_2.1.1.sch`, 26/02/2021), with its identifiers, severities and messages:

- the rules of the CIUS-PT itself: 65 BR-CIUS-PT rules (mandatory data, such as the seller's street, BR-CIUS-PT-05) and 290 DT-CIUS-PT rules (lengths, formats, Portuguese codes, structured notes), all errors;
- checks specific to ZeRechnung, as warnings: the Portuguese VAT identifiers of the seller, the buyer and the tax representative (BT-31, BT-48, BT-63) are `PT` followed by nine digits (PT-NIF-01) and their check digit modulo 11 is right (PT-NIF-02). The CIUS-PT asks for the country code but does not check the NIF, and the examples of eSPap carry NIFs with a wrong check digit, hence warnings.

The CIUS-PT has no CII binding: a CII invoice that declares it gets PT-SYNTAX-01, and no other CIUS-PT rule.

The schematron also restates the UBL syntax rules and the EN 16931 rules in their CIUS-PT versions: Portuguese document types (`FT`, `NC`, `ND`…) and VAT categories (`NOR`, `INT`, `RED`, `ISE`), a tolerance of ±1.00 on the totals. The CEN artefacts would refuse these codes, so for a CIUS-PT invoice these 799 rules replace them in the `EN16931` set, as on the validator of the Portuguese public administration. Their findings keep the source `EN16931`.

ZeRechnung does not rewrite these 1,155 assertions by hand: it reproduces the schematron (generated from the official archive by `go generate`) and evaluates it with a pure Go interpreter of the subset of XPath 2.0 it uses, with the semantics of Saxon. Run by Saxon, the schematron raises the same rules on the same elements for the 15 official examples, the test invoices and the variants of them that Saxon completes; see [[Coverage and accuracy|Coverage-and-accuracy]].

The CIUS-PT does not require the ATCUD, the hash or the certificate number of the invoicing software in the XML. It allows them in structured notes (`#NUMBER@ATCERTIFIEDPROGRAM#…#`, `#HASHCODE@ATCERTIFIEDPROGRAM#…#`), whose format its rules check (DT-CIUS-PT-020_6 to 020_8). SAF-T (PT) and e-fatura are out of scope. The ATCUD and the QR code are not part of the `Portugal` set: `atcud.Check` checks the content of a QR code field by field (see [[Reading invoices|Reading-invoices#atcud-and-qr-code-portugal]]).

### When it applies

It applies automatically when BT-24 is the CIUS-PT identifier (`urn:cen.eu:en16931:2017#compliant#urn:feap.gov.pt:CIUS-PT:2.1.1`, profile `invoice.ProfileCIUSPT`), whatever the sets in `Rules`. Otherwise only on request (`Rules: validate.Default | validate.Portugal`, `zerechnung validate -pt`); the EN 16931 rules then stay those of the CEN artefacts. `Auto` never adds it: the CIUS-PT is required for B2G invoices only.

## CIUS-RO (Romania)

Every domestic Romanian invoice goes through RO e-Factura, the platform of ANAF. The `Romania` set applies CIUS-RO 1.0.1, the Romanian CIUS of EN 16931, as ANAF checks it with the schematron of its validation artefacts 1.0.9 (05/06/2024), with its identifiers, severities and messages:

- the 121 rules of the ROmodel pattern, all errors: 100 BR-RO rules (the specification identifier BR-RO-001, the document types 380, 384, 389, 751 and 381, an invoice number with a digit, VAT in RON for an invoice in another currency, the identifiers of the seller and of the buyer, the address line and the city of each party, the ISO 3166-2:RO county code and the Bucharest sector `SECTOR1` to `SECTOR6`, the dates written YYYY-MM-DD, about seventy maximum lengths and four maximum repetitions) and 21 BR-DEC-RO rules (two decimals at most in the amounts). BR-27, which the pattern restates, stays in the `EN16931` set;
- checks specific to ZeRechnung, as warnings: the Romanian VAT identifiers of the seller, the buyer and the tax representative (BT-31, BT-48, BT-63, `RO` followed by the CIF) and the tax registration identifier of a seller in Romania (BT-32) are 2 to 10 digits (RO-CIF-01) whose last one is the check digit (RO-CIF-02). The CIUS-RO requires an identifier of the seller but does not check it, hence warnings.

The schematron binds the rules to UBL only. The Romanian order OMF 4092/2022 admits CII D16B too, and ANAF publishes no schematron for it: for a CII invoice, ZeRechnung applies its own transposition of the same rules, under the same identifiers.

As for the CIUS-PT, ZeRechnung does not rewrite these assertions by hand: it reproduces the ROmodel pattern (generated from the official archive by `go generate`) and evaluates it with the same pure Go XPath 2.0 interpreter, with the semantics of Saxon. The schematron is applied as published, slips included: the identifier a message writes sometimes differs from the `id` of its assertion (ZeRechnung reports the `id`, as the SVRL report does), seven assertions can never fail, and the rules on the tax representative, the delivery address and the document level allowances and charges do not apply to a credit note, as their context names a root that does not exist. Run by Saxon, the schematron raises the same rules on the same elements for the ANAF examples, the test invoices and the variants of them that Saxon completes; see [[Coverage and accuracy|Coverage-and-accuracy]].

`ubl.Marshal` and `cii.Marshal` write an invoice that meets the CIUS-RO when the model carries its data: BT-24, the county code in BT-39, BT-6 in RON. Sending the invoice to ANAF (SPV), the signature of the ministry, the conversion to PDF, RO e-Transport and SAF-T (D406) are out of scope.

### When it applies

It applies automatically when BT-24 is a CIUS-RO identifier (`urn:cen.eu:en16931:2017#compliant#urn:efactura.mfinante.ro:CIUS-RO:1.0.1`, profile `invoice.ProfileCIUSRO`; another version raises BR-RO-001), whatever the sets in `Rules`. Otherwise only on request (`Rules: validate.Default | validate.Romania`, `zerechnung validate -ro`). `Auto` never adds it: most invoices of other countries do not meet it (no Romanian county code).

## eFaktúra (Slovakia)

From 01/01/2027, VAT payers established in Slovakia exchange their domestic invoices as eFaktúra (act 385/2025 Z.z.): Peppol BIS Billing 3.0 in UBL 2.1, whose BT-24 is the Peppol identifier, so the `Peppol` set applies to them automatically. What the Slovak legislation requires beyond Peppol BIS comes from the transposition of Peppol BIS published by the Finančná správa (version 1.13 of 29/10/2026) and its FAQ of 20/11/2026. The transposition is a workbook that marks each BT "required" or "conditionally required", with no schematron and no rule identifiers, so the `Slovakia` set has identifiers of its own, SK-01 to SK-15, with English messages:

- complete addresses (street, city, post code) of the seller (SK-01), the buyer (SK-02) and the tax representative (SK-03);
- an electronic address of scheme 0245, the DIČ, for a seller (SK-04) or a buyer (SK-05) established in Slovakia, and ten digits for any identifier of scheme 0245 of the seller or the buyer (SK-06: BT-29, BT-30, BT-34, BT-46, BT-47, BT-49);
- the IČ DPH of the seller (SK-07, BT-31 or BT-63) and of the buyer (SK-08, BT-48), and `SK` followed by ten digits for a VAT identifier that starts with `SK` (SK-09);
- the IČO of a Slovak seller (SK-10, BT-30) or buyer (SK-11, BT-47), and eight digits for an IČO without scheme (SK-12);
- the legal form and the entry in the commercial register of a Slovak seller (SK-13, BT-33);
- the VAT point date (SK-14, BT-7 or BT-8) when the delivery date (BT-72) differs from the issue date (BT-2);
- the reference to the corrected invoice (SK-15, BT-25) of a corrective invoice (384).

An unconditional requirement is an error. A conditional one is an error when the invoice shows its condition, a warning otherwise:

- SK-07 is an error when a VAT category of a VAT payer is used (S, Z, AE, K, G, L, M), a warning with category E only; SK-08 is an error with AE, a warning otherwise, and nothing with category O only;
- SK-10, SK-11 and SK-13 are errors for a company of the commercial register, recognised by the legal form that its name has to give (s.r.o., a.s., j.s.a., k.s., v.o.s., družstvo, in short or in full), warnings otherwise.

Only the formats of the DIČ, the IČ DPH and the IČO are checked: no official source publishes a check digit. The Slovak IČO has no ISO 6523 scheme (0154 and 0158 are the Czech IČO), so it is expected without one. `ubl.Marshal` writes an invoice that meets these requirements when the model carries their data (see `Example_slovakia`).

The tax data document (TDD SK, `urn:peppol:taxdata:sk-1`) is left to the Peppol access points, which produce it and send it to the Finančná správa. Peppol transmission (AS4, SMP) and IS EFA are out of scope.

The eFaktúra also carries the self-billed invoices (389) and credit notes (261) of Peppol BIS Self-Billing 3.0, with the requirements of the invoice 380 (FAQ of 20/11/2026). They get the Peppol rules of Self-Billing (see [Self-Billing](#self-billing)) and, with `Auto`, the `Slovakia` set, as any invoice of a seller in Slovakia.

### When it applies

`Auto` adds it when the seller is established in Slovakia (BT-40 = `SK`), whatever the profile. Otherwise only on request (`Rules: validate.Default | validate.Slovakia`, `zerechnung validate -sk`, `rules=sk` on the server).

## CIUS-HR (Croatia)

Since 01/01/2026, VAT payers established in Croatia exchange their domestic invoices as eRačun (Fiskalizacija 2.0, law NN 89/25): UBL 2.1 under the CIUS-HR, the Croatian CIUS of EN 16931, and its extension EXT-HR 2025 (specification 1.8 of 12/03/2026). The `Croatia` set applies them as the Porezna uprava, the Croatian tax administration, checks them with its schematron 1.0.0 (13/03/2026), with its identifiers, severities and messages:

- the 62 rules of the schematron, all errors: HR-BR-1 to HR-BR-56 (the issue time HR-BR-2 and the operator HR-BR-37 that the law on fiscalisation requires, the specification identifier HR-BR-5, the business process P1 to P12 or `P99:` and a label HR-BR-34, the code of the Croatian classification of products KPD of each item HR-BR-25, the Croatian VAT breakdown and totals of the extension, an issue date on or after 01/01/2026 HR-BR-40, other dates, lengths and decimals, the OIB of the operator HR-BR-9 and of the VAT identifiers of the parties established in Croatia HR-BR-53), HR-BR-S, Z, E and AE-1, 2, 3 and 10 (the buyer's VAT identifier, the rates of the Croatian VAT breakdown), HR-BR-CL-1 (the Croatian VAT labels of table HR-TB-2) and HR-BR-CL-2 (the KPD codes of list `CG`);
- checks specific to ZeRechnung: the OIB of an electronic address of scheme 9934 of the seller or the buyer (BT-34, BT-49) has a right ISO 7064 MOD 11,10 check digit (HR-OIB-01, a warning, as the official examples carry invented OIBs), and a CII invoice that declares the CIUS-HR gets HR-SYNTAX-01, as the CIUS-HR has no CII binding.

As for the CIUS-PT and the CIUS-RO, ZeRechnung does not rewrite these assertions by hand: it reproduces the schematron (generated from the official archive by `go generate`) and evaluates it with the same pure Go XPath 2.0 interpreter, with the semantics of Saxon. Run by Saxon, the schematron raises the same rules on the same elements for the 20 examples of the Porezna uprava, the test invoices and the variants of them that Saxon completes; see [[Coverage and accuracy|Coverage-and-accuracy]].

The `Schema` set checks the content of the extension `hrextac:HRFISK20Data` against its schema (`HRExtensionAggregateComponents-1.xsd`, from the package "UBL2.1 eRačun" of the Porezna uprava). The elements that the CIUS-HR adds to the syntax binding (the extension, the issue time, the operator...) raise the warnings UBL-CR of EN 16931, and no error. `ubl.Parse` and `ubl.Marshal` read and write the Croatian data (see [[Reading invoices|Reading-invoices#the-croatian-extension-ext-hr]]). Fiscalisation and eIzvještavanje, the access points (AMS, MPS), the signature of the invoice, MIKROeRAČUN and invoices to consumers are out of scope.

### When it applies

It applies automatically when BT-24 declares the CIUS-HR (`urn:cen.eu:en16931:2017#compliant#urn:mfin.gov.hr:cius-2025:1.0#conformant#urn:mfin.gov.hr:ext-2025:1.0`, profile `invoice.ProfileCIUSHR`; the identifier of the CIUS without the extension is recognised too, and raises HR-BR-5), whatever the sets in `Rules`. Otherwise only on request (`Rules: validate.Default | validate.Croatia`, `zerechnung validate -hr`, `rules=hr` on the server). `Auto` never adds it.

## Irish local authorities (LGMA)

Since S.I. 258/2019, Irish public bodies must receive electronic invoices that comply with EN 16931, which they receive over Peppol as Peppol BIS Billing 3.0 invoices. The local authorities add the Core Invoice Usage Specification of the Irish local government for purchase order based invoices, version 1.5 (August 2019), written by the eInvoice project of the Local Government Management Agency (LGMA) and listed in the Registry of CIUS of the European Commission. It applies "as an additional restriction on top of the PEPPOL restrictions": the invoice declares Peppol BIS in BT-24 and gets the Peppol rules, and the local authority checks the additional requirements after receiving it. The CIUS has no schematron: the `LGMA` set restates its rules by hand (`internal/rules/ie`, source `BR-IE`), with its identifiers, levels and text ([PR #187](https://github.com/ritoon/zerechnung/pull/187)):

- errors, its business rules: the purchase order number (BT-13, BR-IE-2); the address line 1, post code and city of the seller (BT-35, BT-38, BT-37, BR-IE-3), and of the buyer (BT-50, BT-53, BT-52, BR-IE-4) when both parties are in Ireland; a credit note of type 381 only (BR-IE-8: a UBL `CreditNote`, or in CII a type code of the credit notes of EN 16931);
- warnings, its recommendations, once per discouraged element of the original document: BT-6 (BR-IE-19), BT-7 (BR-IE-20), BT-8 (BR-IE-21), BT-26 (BR-IE-24), BT-32 (BR-IE-25), the country subdivisions BT-39, BT-54, BT-68 and BT-79 (BR-IE-28), the allowance and charge reason codes on the document and the lines (BR-IE-32, BR-IE-34), BT-111 (BR-IE-33) and BT-121 (BR-IE-35).

The rules run on a CII view of a UBL invoice and locate their findings in the UBL document. BR-IE-1 is not checked: it asks for the number at the Companies Registration Office of a registered company in BT-30 "with Scheme id = 190", but 0190 is the ISO 6523 scheme of the Dutch OIN, taken from the Dutch NLCIUS that the Irish CIUS translates, and the invoice does not tell whether the supplier is a registered company. Neither are the VAT categories and units of its section 6.3, which have no rule identifier, nor the CIUS for invoices without purchase order (utility bills, version 1.3), which repeats Dutch identifiers and contradicts its own lists. The CIUS of the National Shared Services Office (central government) is not published, and Revenue has not published the technical specifications of the B2B mandate that starts on 1 November 2028.

### When it applies

Only on request (`Rules: validate.Default | validate.LGMA`, `zerechnung validate -lgma`, `rules=lgma` on the server). Neither BT-24, which is that of Peppol BIS, nor BT-40 tells that the buyer is a local authority, so neither the profile nor `Auto` adds it: applied to every Peppol invoice, BR-IE-2 would reject the invoices that give a buyer reference instead of a purchase order number. `zerechnung rules -lgma` lists its rules.

## Albania

Under law 87/2019, the Albanian electronic invoice is exchanged through the central invoice platform (CIS) of the General Directorate of Taxes (Drejtoria e Përgjithshme e Tatimeve, DPT), after its fiscalisation. It is an EN 16931 invoice, in UBL 2.1 or CII D16B, which the rules of EN 16931 check as any other. Instruction no. 20 of 1 June 2020 requires terms that EN 16931 leaves optional (article 4), and the specifications of the DPT add the specification identifier `urn:cen.eu:en16931:2017#compliant#urn:akshi.al:2019:1.0`, the business processes P1 to P12 and the formats of the NUIS and of the invoice number set by the fiscalisation service. The DPT publishes no schematron, and its base specification, a translation of the Croatian one, states the rules of EN 16931 only, without identifiers of its own. So the `Albania` set (`internal/rules/al`, source `AL`) has identifiers of its own, AL-01 to AL-11, with English messages ([PR #211](https://github.com/ritoon/zerechnung/pull/211)):

- the business process type (BT-23, AL-01), one of P1 to P12 (AL-02, a warning);
- the invoice number of the fiscalisation (BT-1): its ordinal number, a slash and the year of issue of BT-2, such as `27/2026` (AL-03);
- the identifier (BT-29) and the electronic address (BT-34) of the seller (AL-04, AL-05), the identifier (BT-46) and the electronic address (BT-49) of the buyer (AL-06, AL-07);
- the payment instructions (BG-16, AL-08);
- invoice notes (BG-1), which carry the time of issue, the operator and business unit codes, the NIVF and the NSLF (AL-09);
- the text "Vetëfaturim" in a note of a self-billed invoice (389, 261 or 527, AL-10);
- an Albanian VAT identifier (BT-31, BT-48, BT-63) is `AL` followed by the NUIS: one letter, eight digits, one letter (AL-11).

AL-06 is an error when the invoice gives the buyer's VAT identifier (BT-48) or legal registration identifier (BT-47), a warning otherwise, as the instruction requires the identifier of a buyer that is a taxpayer or a legal person only. The other rules are errors, but AL-02 (10 errors and 1 warning in the catalogue). They run on a CII view of a UBL invoice and locate their findings in the UBL document.

Not checked: the content of the notes (time of issue, operator and business unit codes, NIVF and NSLF), as the base specification gives them as free notes, with examples only, nor the exchange rate of an invoice in another currency than ALL; the format of BT-29, BT-46 and of the electronic addresses, which its examples, taken from the Croatian specification, give as Croatian tax numbers; the texts of article 4(2) of the instruction that depend on the regime of the supply. Since the redesign of tatime.gov.al in October 2026, the specifications of the e-invoice answer 404: the rules follow the base specification of 29 June 2020 and version 3 of the technical specification of the e-invoice service, read from a public copy, and not version 4, which the DPT lists but does not serve. The fiscalisation of the invoice, its signature and its exchange through the CIS are out of scope.

A CII invoice that gives the Albanian specification gets `FX-PROFILE-02` from the Factur-X rules, whose profiles do not include it: validate it with `Rules: validate.Schema | validate.EN16931`.

### When it applies

It applies automatically when BT-24 gives the Albanian specification (the invoice then gets the EN 16931 profile), whatever the sets in `Rules`, and with `Auto` for a seller in Albania (BT-40 = `AL`), whose invoice may declare EN 16931 alone (`urn:cen.eu:en16931:2017`), which the specification admits too. Otherwise only on request (`Rules: validate.Default | validate.Albania`, `zerechnung validate -al`, `rules=al` or `albania` on the server). `zerechnung rules -al` lists its rules.

## CIUS-RS (Serbia)

The SEF (Sistem elektronskih faktura), the electronic invoicing system of the Serbian Ministry of Finance, carries the invoices between Serbian taxable persons, in the public sector since 1 May 2022 and between businesses since 1 January 2023. It requires the Serbian CIUS of SRPS EN 16931-1 (CIUS-RS) and, for some invoices, its extension (`sbt:SrbDtExt`), in UBL 2.1. The ministry publishes neither a schematron, nor a validator, nor the XSD of its extension, nor rule identifiers: its page on validation points to the generic UBL 2.1 validator of ecosio, which checks the schema only. So the `Serbia` set (`internal/rules/rs`, source `RS`) has identifiers of its own, RS-01 to RS-38, written from the specification of the CIUS and of its extension of 22 August 2024, the lists of VAT categories (2022) and of exemption codes (2024), and the checks that version 3.14 of the SEF added (API documentation of 31 July 2026); each rule cites the business term or the error code of the SEF that it applies ([PR #212](https://github.com/ritoon/zerechnung/pull/212)):

- the syntax, UBL only (RS-01), the specification identifier (RS-02) and the type codes 380, 381, 383 and 386 (RS-03);
- the VAT point date code (BT-8) instead of BT-7 (RS-04 to RS-06), the payment date of an advance invoice (RS-07), the delivery date (RS-08, RS-09), and the delivery and payment dates that may not follow the issue date (RS-10);
- the references: the public procurement `JN-JBKJS:` (RS-11), the dates of the preceding invoices (RS-12), the invoices or the period that a credit or debit note corrects (RS-13);
- the identifiers: JBKJS of a user of public funds (RS-14, RS-15), matični broj or JMBG (RS-16, RS-17), PIB (RS-18, RS-19), VAT status of the seller under the scheme `RS-VAT-STATUS` (RS-20, RS-21), electronic addresses of scheme 9948 (RS-22 to RS-24);
- the cities and post codes of the seller, of the buyer and of the tax representative, and the VAT identifier of the latter (RS-25 to RS-28);
- the Serbian VAT categories (S, AE, Z, E, R, O, OE, SS, N), the rates S10, S20, AE10 and AE20, and the exemption codes `PDV-RS-*` by category (RS-29 to RS-32);
- the VAT in RSD and its breakdown (BG-E7 of the extension) for an invoice in another currency (RS-33, RS-34);
- the classification `PDV-RS-OBJ` of the first transfer of a new building (RS-35) and the format `(modNN)` of the remittance information (RS-36);
- the advance invoices and the reduced total with VAT of the extension (RS-37, RS-38).

Two requirements, which the official examples of the SEF do not meet, are warnings: the seller VAT status (RS-20) and the buyer post code (RS-27); the others are errors (36 errors and 2 warnings). The rules run on the UBL document itself. The check digits of the PIB and of the JMBG are not checked, as no published document gives their algorithm, nor is what the SEF checks against its registers (accounts of the parties, JBKJS of the users of public funds, invoices issued through the SEF). There is no reference validator to compare with: the tests check the 17 official examples of the SEF (`FX_RS`, see [[Testing]]).

Some requirements of the CIUS-RS contradict EN 16931, and the `EN16931` set reports them as the CEN artefacts do: the Serbian VAT categories R, OE, SS and N and the rates of category AE (BR-CL-17, BR-CL-18), the exemption codes `PDV-RS-*` (BR-CL-22), the VAT breakdown in RSD of an invoice in another currency (BR-S-08 and the like), the VAT identifiers on an invoice of category O (BR-O-02 and the like). The SEF does not apply these rules.

`ubl.Parse` keeps the extension of the CIUS-RS (advance payments and reduced totals) and the seller VAT status as extensions of the model; `ubl.Marshal` does not write them, and its strict mode reports them, so an invoice written in another currency than RSD lacks its VAT breakdown in RSD (RS-34). The transmission to the SEF, the pre-filled VAT return and the electronic delivery notes are out of scope.

### When it applies

It applies automatically when BT-24 declares the CIUS-RS (`urn:cen.eu:en16931:2017#compliant#urn:mfin.gov.rs:srbdt:2022`, followed by `#conformant#urn:mfin.gov.rs:srbdtext:2022` when the invoice declares the extension; profile `invoice.ProfileCIUSRS`; another spelling of it, such as a misspelled one, is recognised too and raises RS-02), whatever the sets in `Rules`. Otherwise only on request (`Rules: validate.Default | validate.Serbia`, `zerechnung validate -rs`, `rules=rs` or `serbia` on the server). `Auto` never adds it. A CII invoice that declares it gets RS-01, as the CIUS-RS is defined for UBL only. `zerechnung rules -rs` lists its rules.

## Swiss QR Code (Switzerland)

The Swiss QR Code of the QR-bill is not an invoice, and no rule set applies to it: `qrbill.Parse` checks a content line by line against the Swiss Implementation Guidelines QR-bill of SIX, version 2.4 or 2.3, and reports each faulty line as a `*qrbill.FieldError` named by its number and its element (see [[Reading invoices|Reading-invoices#swiss-qr-code-switzerland]]). The checks cover the line breaks and the number of lines, the lengths and the character set, the structured addresses, the amount and the currency, the IBAN or QR-IBAN of Switzerland or Liechtenstein, and the reference that goes with it: a QR reference (modulo 10 recursive) with a QR-IBAN, a Creditor Reference (ISO 11649) or none with an IBAN. Since version 2.4, the QR-IBAN and the QR reference are for invoices in CHF only; `qrbill.Guidelines23` still admits them in EUR, until November 2027.

## VERI\*FACTU billing records (Spain)

The billing records of the Spanish invoicing systems (Real Decreto 1007/2023) are not invoices, and no rule set applies to them: the `verifactu` package checks them itself ([PR #180](https://github.com/ritoon/zerechnung/pull/180), see [[Reading invoices|Reading-invoices#verifactu-billing-records-and-qr-code-spain]]).

- `Alta.Check` and `Anulacion.Check` report what the record designs of the AEAT (`SuministroInformacion.xsd`, version 1.0) refuse: missing elements, lengths, codes, amounts. The schema is applied by hand, not compiled into the `validate` package.
- `verifactu.Verify` checks a chain of records given in the order of their generation: the hash of each record (SHA-256, specification of the AEAT 0.1.2), the link of each record to the previous one, and the order of their times of generation, with the one-minute tolerance of article 7 of Orden HAC/1177/2024. Each fault is a `*verifactu.ChainError` that names the record. The hash of a received record is computed on its amounts and its time as written (`12.3`, a time in UTC), so a record is checked as its system hashed it.
- `verifactu.ParseQR` and `QR.Check` check each parameter of the URL of the QR code against the specification of the AEAT 0.5.0, with the error code that the service of the AEAT returns for it (1001 to 2006).

Neither the business rules of the AEAT (its error codes on reception) nor the control character of the NIF are checked.

## TicketBAI files (Basque Country)

The TicketBAI files of the Basque invoicing software (Álava, Bizkaia and Gipuzkoa) are not invoices, and no rule set applies to them: the `ticketbai` package checks them itself ([PR #185](https://github.com/ritoon/zerechnung/pull/185), see [[Reading invoices|Reading-invoices#ticketbai-files-identifier-and-qr-code-basque-country]]).

- `Invoice.Check` and `Cancellation.Check` report what the schemas 1.2.2 refuse, the same in the three territories: code lists, lengths, amounts, forms of the NIF, dates and times, numbers of occurrences. The schemas are applied by hand, not compiled into the `validate` package; the code lists are compared with the enumerations of the schemas of Álava and Gipuzkoa by the tests.
- `ticketbai.VerifyChain` checks a chain of invoice files: each file must point to the previous one by its series, number, date and the first 100 characters of its signature. Each fault is a `*ticketbai.ChainError`.
- `ticketbai.ReadSignature` verifies the enveloped XAdES-EPES signature of a file and describes it, territory included, and `Signature.Check` checks it against the policy of a territory (identifier and digest of the policy, keys admitted: RSA of more than 1,024 bits only in Álava).
- `ticketbai.ParseIdentifier`, `ticketbai.ParseQR` and `QR.Check` check the identifier (39 characters, CRC-8) and the URL of the QR code of the territory, in production or test.

Neither the validations of the territories between the values (the total against the breakdown, the address of the recipient that Gipuzkoa requires), nor the control character of the NIF, nor trust in the certificate and its revocation are checked.

## Command line

```text
zerechnung validate [-fr] [-de] [-peppol] [-nl] [-it] [-pt] [-ro] [-sk] [-hr] [-lgma] [-al] [-rs] [-face] [-auto] [-platform] [-reject-basicwl]
                    [-choruspro [-service-required] [-engagement-required]]
                    [-profile p] [-hybrid] [-pdfa full|basic] [-roots roots.pem] [-json] invoice.pdf|invoice.xml
zerechnung rules [-fr] [-de] [-choruspro] [-peppol] [-nl] [-it] [-pt] [-ro] [-sk] [-hr] [-lgma] [-al] [-rs] [-dk] [-tr] [-face]
```

`validate` accepts a PDF, a CII, UBL, OIOUBL, FatturaPA, Facturae, ebInterface, Finvoice, TEAPPSXML, e-arve or e-SLOG XML file, a KSeF invoice FA(3) or FA_RR(1), a Turkish UBL-TR invoice, the invoice data of Online Számla 3.0, a French e-reporting report or a French CDAR status. It exits with code 1 when the invoice has errors, so you can use it in CI. The rule options (`-fr`, `-de`, `-choruspro`, `-peppol`, `-nl`, `-it`, `-pt`, `-ro`, `-sk`, `-hr`, `-lgma`, `-al`, `-rs`) add to the default rules. They never remove BR-DE from an XRECHNUNG invoice, Peppol from a Peppol or Peppol Self-Billing invoice, BR-NL from an NLCIUS invoice, BR-IT from a CIUS-IT invoice, the CIUS-PT rules from a CIUS-PT invoice, the CIUS-RO rules from a CIUS-RO invoice, the CIUS-HR rules from a CIUS-HR invoice, the CIUS-RS rules from a CIUS-RS invoice or the Albanian rules from an invoice that gives the Albanian specification, and an OIOUBL document gets the OIOUBL schematron, a UBL-TR invoice the UBL-TR schematron and the check of its seal, whatever they are. `-profile` validates against a profile instead of the one declared in BT-24: `minimum`, `basicwl`, `basic`, `en16931`, `extended`, `xrechnung`, `extended-ctc-fr`, `peppol`, `peppol-self-billing`, `nlcius`, `cius-it`, `cius-pt`, `cius-ro`, `cius-hr` or `cius-rs`. `-platform` validates as an approved platform of the French reform (see [France: approved platform mode](#france-approved-platform-mode)). `-json` prints the report as JSON. `rules` lists the rules of the selected sets, `-dk` those of the OIOUBL schematron, `-tr` those of the UBL-TR schematron and of the seal. `-face` requires and checks the signature of a Facturae document, and `validate` describes that signature in any case (`Signature:` line), as it describes the seal of a UBL-TR invoice. `-roots` gives the trusted roots against which the signatures of a PDF, of a Facturae document with `-face` and the seal of a UBL-TR invoice are checked.
