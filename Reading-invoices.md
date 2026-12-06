How to read the invoices you receive with ZeRechnung: hybrid PDFs, CII XML, UBL XML (the Danish OIOUBL and the UBL of the public solution of the Spanish AEAT included), FatturaPA XML, Facturae XML, ebInterface XML, Finvoice XML, TEAPPSXML XML, Estonian e-arve XML, Hungarian Online Számla invoice data, Slovenian e-SLOG XML, the Polish KSeF invoices FA(3) and FA_RR(1), Turkish UBL-TR XML and old ZUGFeRD 1.0 files, and the Spanish billing records, Basque TicketBAI files and the QR codes of the KSeF.

## Contents

- [From a PDF](#from-a-pdf)
- [From XML](#from-xml)
- [Reading and validating at once](#reading-and-validating-at-once)
- [Tolerant reading](#tolerant-reading)
- [Nothing is dropped silently](#nothing-is-dropped-silently)
- [UBL](#ubl)
- [FatturaPA](#fatturapa)
- [Facturae](#facturae)
- [ebInterface](#ebinterface)
- [Finvoice](#finvoice)
- [TEAPPSXML](#teappsxml)
- [e-arve](#e-arve)
- [Online Számla (Hungary)](#online-számla-hungary)
- [e-SLOG (Slovenia)](#e-slog-slovenia)
- [KSeF FA(3) and FA_RR(1) (Poland)](#ksef-fa3-and-fa_rr1-poland)
- [UBL-TR (Turkey)](#ubl-tr-turkey)
- [ZUGFeRD 1.0](#zugferd-10)
- [E-reporting reports (France)](#e-reporting-reports-france)
- [CDAR statuses (France)](#cdar-statuses-france)
- [ATCUD and QR code (Portugal)](#atcud-and-qr-code-portugal)
- [Swiss QR Code (Switzerland)](#swiss-qr-code-switzerland)
- [VERI\*FACTU billing records and QR code (Spain)](#verifactu-billing-records-and-qr-code-spain)
- [TicketBAI files, identifier and QR code (Basque Country)](#ticketbai-files-identifier-and-qr-code-basque-country)
- [QR codes of the KSeF (Poland)](#qr-codes-of-the-ksef-poland)

## From a PDF

```go
inv, att, err := zerechnung.Read(pdf)
if err != nil {
	log.Fatal(err)
}
fmt.Println(inv.Number, inv.Seller.Name, inv.Totals.DuePayable, inv.Currency)
fmt.Println(att.Filename, att.Relationship, att.Metadata.ConformanceLevel)
```

`inv` is the EN 16931 model (`inv.Number`, `inv.Seller`, `inv.Lines`, `inv.Totals`...). `att` describes the attachment: file name, `/AFRelationship`, whether it is listed in the catalog's `/AF`, MIME type, PDF version and the XMP metadata.

If you only need the XML bytes, `zerechnung.Extract(pdf)` returns the attachment without parsing it. `zerechnung.ExtractAll` returns every embedded file of the PDF, invoice or not, which is how you get the supporting documents (purchase order, timesheet...).

From the command line:

```bash
zerechnung extract -o invoice.xml invoice.pdf   # the XML
zerechnung info invoice.pdf                     # a summary of the PDF and the invoice
zerechnung json invoice.pdf                     # the parsed model as JSON
```

## From XML

```go
inv, err := cii.Parse(xml) // CII, ZUGFeRD 1.0 included
inv, err := ubl.Parse(xml) // UBL 2.1 Invoice or CreditNote
inv, err := fatturapa.Parse(xml) // FatturaPA 1.2 (Italy)
inv, err := facturae.Parse(xml)  // Facturae 3.2, 3.2.1 or 3.2.2 (Spain)
inv, err := ebinterface.Parse(xml) // ebInterface 4.3, 5.0, 6.0 or 6.1 (Austria)
inv, err := finvoice.Parse(xml)    // Finvoice 3.0 or 2.01 (Finland)
inv, err := teappsxml.Parse(xml)   // TEAPPSXML 3.0 (Finland); teappsxml.ParseAll for a batch of several invoices
inv, err := earve.Parse(xml)       // e-arve 1.2 or 1.2.EN (Estonia); earve.ParseAll for a file of several invoices
inv, err := onlineszamla.Parse(xml) // Online Számla 3.0 invoice data (Hungary); onlineszamla.ParseAll for data that modify several invoices
inv, err := eslog.Parse(xml)       // e-SLOG 2.0 (Slovenia)
inv, err := ksef.Parse(xml)        // KSeF FA(3) or FA_RR(1) (Poland)
inv, err := ubltr.Parse(xml)       // UBL-TR 1.2.1 (Turkey, e-Fatura and e-Arşiv)
```

`zerechnung.DetectProfile(xml)` returns the profile a CII invoice declares in BT-24, without building the model.

### Large PDFs

The package never writes to its input, and the streams it reads point into it: a large PDF can be a file mapped in memory with `syscall.Mmap` (Unix only; on Windows, use `os.ReadFile`) instead of a copy on the heap. The attachment `Extract` returns holds copies, valid once the file is unmapped. See [`Example_mmap`](https://github.com/ritoon/zerechnung/blob/main/example_mmap_test.go); a test calls every public function on a file mapped read-only.

## Reading and validating at once

To get both the invoice and the validation report, `ReadAndCheck` reads the PDF and parses the XML once, where `Read` followed by `Check` does both twice:

```go
inv, report, att, err := zerechnung.ReadAndCheck(pdf, &validate.Options{Auto: true})
```

The invoice and the error are those of `Read`, the report and the attachment those of `Check`. A PDF without an invoice, encrypted, or whose XML cannot be read gives the error of `Read` and the report that says why; only a PDF that cannot be read at all gives no report. `Checker.ReadAndCheck` does the same with the font cache of a `Checker` (see [[Validating invoices|Validating-invoices#checking-many-pdfs]]).

For an XML file, `validate.Parse(xml, opts)` gives the report of `validate.XML` and the invoice and error of the `Parse` function of its syntax (`cii`, `ubl`, `ubltr`, `fatturapa`, `facturae`, `ebinterface`, `finvoice`, `teappsxml`, `earve`, `onlineszamla`, `eslog` or `ksef`; the first document of a FatturaPA or Facturae batch, the first invoice of a TEAPPSXML batch or of an e-arve file or of invoice data that modify several invoices), or `validate.ErrNotInvoice` for another root element:

```go
inv, report, err := validate.Parse(xml, &validate.Options{Auto: true})
```

On the 13 KB example invoice, reading and validating the XML takes 30 µs instead of 40 µs; with `PDFA: validate.PDFABasic`, reading and checking the 149 KB PDF takes 87 µs instead of 131 µs.

## Tolerant reading

Invoices found in the wild are not always clean, so reading is lenient:

- ZUGFeRD 2.0 and 2.1 are read like Factur-X, and ZUGFeRD 1.0 too (see below).
- Any namespace prefix is accepted.
- Misspelled profile identifiers seen in real invoices are recognised.
- An unreadable value (a bad date, a malformed amount) is reported as an issue, and the rest of the document is still read.

## Nothing is dropped silently

The model carries the business data of the EXTENDED profile: extra parties (end user, ultimate ship-to, ship-from), delivery terms, the end customer's orders, the despatch advice, exchange rates, logistics charges, detailed allowances and charges on the price, products included in an item... The EXT-FR-FE-* fields of EXTENDED-CTC-FR map to elements of the EXTENDED XSD and are covered the same way.

What the model has no field for (a fax number, a product brand, discount terms, a `listID`, an element no schema knows...) is kept as is in the `Extensions` field of the enclosing value: the invoice, a line, a party, a payment means... `inv.Unmodeled()` lists them:

```go
inv, _ := cii.Parse(xml)
for _, u := range inv.Unmodeled() {
	fmt.Println(u) // "Seller: DefinedTradeContact/FaxUniversalCommunication", "Lines[0]: SpecifiedTradeProduct/BrandName"...
}
```

`cii.Marshal` puts each extension back in its place, in schema order, and recreates the enclosing elements if needed, as long as the target profile allows it. Otherwise it reports the extension as lost (with `Strict`).

So an EXTENDED invoice read and written back as EXTENDED gives back its whole tree, apart from normalised forms:

- a `currencyID` equal to BT-5 or BT-6 is left implicit;
- attributes from other namespaces (`xsi:schemaLocation`) are not kept;
- a party's tax registrations are written VA, then FC;
- a party's global identifier is written as `ram:GlobalID`;
- BT-7 and BT-8 are repeated in every VAT breakdown.

The list of EXTENDED XSD elements and attributes that have no field in the model is kept in [cii/testdata/extended-unmodeled.txt](https://github.com/ritoon/zerechnung/blob/main/cii/testdata/extended-unmodeled.txt).

## UBL

```go
inv, err := ubl.Parse(xml)        // UBL 2.1 Invoice or CreditNote, same model as cii.Parse
out, err := ubl.Marshal(inv, nil) // CreditNote if BT-3 is a credit note code, Invoice otherwise

// UBL to CII
xmlCII, err := cii.Marshal(inv, &cii.MarshalOptions{Profile: invoice.ProfileEN16931})
```

Both syntaxes share one model, so an invoice read in one can be written in the other.

- Reading follows the EN 16931 UBL binding (CEN/TS 16931-3-2) and accepts any namespace prefix. An unreadable value is reported (`ubl.Issue`) and reading goes on.
- `ubl.Marshal` writes the EN 16931 data set in UBL 2.1 schema order. What the binding cannot carry (the EXTENDED fields of the model, the extensions) is not written; `Strict` reports it (`*ubl.LossError`), as with `cii.Marshal`.

### Peppol BIS Self-Billing

In Peppol BIS Self-Billing 3.0, the buyer issues the invoice on behalf of the seller. `ubl.Parse` reads such a document like any UBL invoice: its BT-24 (`invoice.URNPeppolSB`, `urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:selfbilling:3.0`) gives the profile `invoice.ProfilePeppolSelfBilling` (`PEPPOL-SELF-BILLING`), and the seller and the buyer stay in their usual elements, as Self-Billing does not swap their roles.

To write one, set the profile and leave BT-24 and BT-23 empty:

```go
inv.Profile = invoice.ProfilePeppolSelfBilling
inv.TypeCode = "389" // self-billed invoice; 527 a self-billed debit note, 261 a self-billed credit note
out, err := ubl.Marshal(inv, nil)
```

`ubl.Marshal` then writes the Self-Billing identifier in BT-24 and its business process, `invoice.ProcessPeppolSelfBilling` (`urn:fdc:peppol.eu:2017:poacc:selfbilling:01:1.0`), in BT-23. Type code 261 is written as a `CreditNote`, 389 and 527 as an `Invoice`. Self-Billing has a UBL syntax only: `cii.Marshal` writes the same BT-24 and BT-23, but a CII invoice that declares Self-Billing gets the Peppol rules of Billing for CII (see [[Validating invoices|Validating-invoices#peppol-bis-billing-30]]).

### The NLCIUS G-account extension

The G-rekening (G-account) extension of NLCIUS is read and written in UBL.

When the `cbc:CustomizationID` that is read declares the extension (`invoice.GAccountExtension`), `ubl.Parse` puts:

- the identifier of each payment means (NL-GA-04) in `PaymentMeans.ID`;
- each `cac:PaymentTerms` in an entry of `inv.PaymentTerms`, with its reference to a payment means (NL-GA-02) in `PaymentMeansID` and its amount (NL-GA-03) in `PartialAmount`.

In any other invoice, these elements stay extensions.

`ubl.Marshal` writes these fields when the `cbc:CustomizationID` it writes declares the extension, and reports them as lost otherwise. A G-account invoice read and written back still passes the BR-GA rules, with no loss reported by `Strict`.

CII has no G-account extension. `cii.Marshal` removes its identifier from BT-24 and reports the loss of the identifiers and references in every profile. The amounts and the second payment term are only written in EXTENDED.

### The Italian extensions (EXT-IT)

The domestic CIUS-IT invoice carries part of the FatturaPA data in UBL: seven UBL extensions and UBL elements outside EN 16931, listed in appendix 4.2 of the Italian technical rules. When the `cbc:CustomizationID` that is read declares the extension (`invoice.ItalianExtension`), `ubl.Parse` puts them in the Italian blocks of the model, as `fatturapa.Parse` does:

- the extensions `SistemaEmittente`, `SoggettoEmittente`, `TipoDocumento`, `TipoRitenuta`, `Art73`, `RiepilogoIVA:Arrotondamento` and `ScontoMaggiorazione` (with their index `::n`) in `inv.Italy` and `VATBreakdown.Italy`;
- the tax regime (`cbc:TaxLevelCode`) and the permanent establishment (`cac:AgentParty`) of the seller in `Seller.Italy`, the intermediary (`cac:ServiceProviderParty`) in `inv.Italy.Intermediary`;
- the carrier, the despatch, the shipment and the delivery terms in `inv.Italy.Transport`;
- the withholdings (`cac:WithholdingTaxTotal`) in `inv.Italy.Withholdings`;
- the dates of the orders and of the transport documents, in the header and on the lines, in `inv.Italy.PurchaseOrders` and `TransportDocuments`, and the main invoice in `inv.Italy.MainInvoice`;
- the early payment discount and the late payment penalty in `PaymentMeans.Italy`.

An extension that does not have exactly the form of appendix 4.2 stays an extension, at its place. In any other invoice, all these elements stay extensions.

`ubl.Marshal` writes them when the `cbc:CustomizationID` it writes declares the extension, which it does for a seller in Italy. With `Strict`, it reports what they cannot carry (bank details, CIG and CUP codes beyond BT-17 and BT-11, delivery time, the withholdings of a credit note...). A FatturaPA invoice converted to UBL and back keeps the rest; the UBL written is checked against the BR-IT-DE rules like any domestic invoice.

### The Croatian extension (EXT-HR)

The Croatian invoice (CIUS-HR and EXT-HR 2025) carries data that EN 16931 does not have: UBL elements outside the syntax binding and the UBL extension `hrextac:HRFISK20Data`, which the Croatian specification 1.8 defines. When the `cbc:CustomizationID` that is read declares the CIUS-HR, with or without the extension (`invoice.URNCIUSHR`, profile `invoice.ProfileCIUSHR`), `ubl.Parse` puts:

- the issue time (HR-BT-2, `cbc:IssueTime`), the operator label and OIB (HR-BT-4 and HR-BT-5, `cac:SellerContact`), the indicator of cash accounting (HR-BT-15), and the Croatian VAT breakdown and totals of the extension (HR-BG-2, HR-BT-23 to HR-BT-25) in `inv.Croatia`;
- the description of a preceding invoice (HR-BT-3) in `DocumentReference.Croatia`;
- the HR VAT category label and the exemption reason of a document level allowance or charge (HR-BT-6 to HR-BT-8) in `AllowanceCharge.Croatia`;
- those of an item (HR-BT-12 to HR-BT-14) and the despatch and receiving advices referenced by a line (HR-BT-10, HR-BT-11) in `Line.Croatia`;
- the copy indicator (HR-BT-1) in `inv.CopyIndicator` and the purchase order of a line (HR-BT-9) in `Line.OrderReference`, fields that the other syntaxes share.

In any other invoice, these elements stay extensions.

`ubl.Marshal` writes them back, in the order of the UBL schema, when the `cbc:CustomizationID` it writes declares the CIUS-HR: the three test invoices of `internal/rules/hr` are written back identical. Written under another specification identifier, or by `cii.Marshal`, the Croatian data is reported as lost by `Strict` (`EXT Croatia.IssueTime`...), as `inv.NationalData()` lists it. The `Schema` set checks the extension against its schema (see [[Validating invoices|Validating-invoices#cius-hr-croatia]]).

### The Spanish terms of the public solution of the AEAT (BT-ES, BG-ES)

The public solution of electronic invoicing of the AEAT (Spain) receives the UBL of annex I of Orden HAC/1028/2026, an extension of EN 16931:2026 with Spanish terms, BT-ES and BG-ES. When the `cbc:CustomizationID` that is read contains `#conformant#urn:aeat.es:spfe:1.0.0:extended` (`invoice.SPFEExtension`; the identifier of the annex is `invoice.URNSPFE`), `ubl.Parse` puts them in the Spanish blocks of the model, those that `facturae.Parse` fills when the meaning is the same ([PR #186](https://github.com/ritoon/zerechnung/pull/186)):

- the copy indicator (BT-ES-1, `cbc:CopyIndicator`) in `inv.CopyIndicator`, and the payment date (BT-ES-2, `cac:PrepaidPayment/cbc:PaidDate`) in `inv.Spain.PaymentDate`;
- the third party that issues the invoice (BG-ES-1, BT-ES-3 to BT-ES-5, `cac:ServiceProviderParty` of the seller) in `inv.Spain.ThirdParty`;
- the tax of a document level allowance or charge (BG-ES-2, BT-ES-6 to BT-ES-9, `cac:AllowanceCharge/cac:TaxTotal`) and the tax type of a line allowance or charge (BT-ES-22) in `AllowanceCharge.Spain`;
- the withholdings (BT-ES-17, BG-ES-4, BT-ES-18 to BT-ES-21, `cac:WithholdingTaxTotal`) in `inv.Spain.Withholdings`;
- the property and the VAT regime keys of a line (BT-ES-23 and BT-ES-24, `cac:AdditionalItemProperty` RCAT and REGI) in `Line.Spain`;
- the QR code of a VERI\*FACTU invoice (BT-ES-25), the authorizations (BT-ES-26) and the references of a corrective invoice (BT-ES-27 to BT-ES-29), given as `cac:AdditionalDocumentReference` QR, AUT and RECT:*, in `inv.Spain.QR`, `inv.Spain.Authorizations` and `inv.Spain.Rectification`.

The NIF of the seller, of the buyer and of the third party is written in the local scheme of the annex (`cbc:CompanyID schemeID="FC"`, `cac:TaxScheme/cbc:ID` LOC) and read into `Party.TaxRegistrationID`, and BT-23 is `invoice.ProcessSPFE` by default. The QR code (BT-ES-25) is the URL that `verifactu.QR` builds and `verifactu.ParseQR` checks (see [VERI\*FACTU](#verifactu-billing-records-and-qr-code-spain)). The amounts that the annex writes twice (the tax of a charge, the total of the withholdings) are implicit when they agree, and kept as extensions otherwise.

`ubl.Marshal` writes them back, in UBL 2.1, when the `cbc:CustomizationID` it writes declares the extension: the example invoice of the AEAT is read, and a fictitious corrective invoice that carries every term is written back identical in strict mode. Written under another specification identifier, or by `cii.Marshal`, the Spanish terms are reported as lost by `Strict`; `facturae.Marshal` carries the third party and the withholdings and reports the rest. A credit note has neither `cac:PrepaidPayment` nor `cac:WithholdingTaxTotal` in the UBL schema: there the payment date and the withholdings are reported as lost.

- The annex takes UBL 2.5 as its reference, and the validations of the AEAT (version 0.1.1 of 24 November 2026) also admit UBL 2.1, which `Marshal` writes. The charges collected on behalf of a third party (suplidos, BG-34, with BT-ES-10, BT-ES-11, BT-ES-15, BT-ES-16 and BG-ES-3, `cac:CollectionInvoiceLine`), which only UBL 2.5 has, are kept as extensions by `Parse` and not written. The EN 16931 terms stay in the binding of the 2017 edition, so the elements that the 2026 binding moves or adds (the notes in `cac:Annotation`, for example) are kept as extensions too.
- Where the annex published in the BOE and the documentation of the AEAT differ (the business process type, the path of BT-ES-5), the package follows the AEAT and its example invoice.
- These invoices get `EN16931-EDITION-01` and no other rule: the business rules of the AEAT (version 0.1 of 19 November 2026) are a draft, and the AEAT publishes neither XSD, nor schematron, nor the check of the NIF. The transmission to the AEAT is out of scope.

### OIOUBL (Denmark)

OIOUBL 2.1, the Danish format of the invoices and credit notes of NemHandel, is a customization of UBL 2.1 that predates EN 16931 and is not a CIUS of it: its `cbc:TaxExclusiveAmount` holds the total of the taxes, not the amount without VAT, and its VAT categories are Danish. When the `cbc:CustomizationID` starts with `OIOUBL-` (`invoice.IsOIOUBL`), `ubl.Parse`, and through it `validate.Parse` and `zerechnung json`, read the document with the meaning that the guidelines of Erhvervsstyrelsen give its elements ([PR #184](https://github.com/ritoon/zerechnung/pull/184)):

- `cbc:TaxExclusiveAmount`, the total of the taxes (guideline *OIOUBL Totaler*, section 3.9), is the VAT amount (BT-110) plus the other taxes, and the amount without VAT (BT-109), which OIOUBL does not give, is the sum of the line net amounts minus the allowances plus the charges;
- the VAT breakdown (BG-23) and BT-110 come from the `cac:TaxTotal` of the VAT scheme (63, Moms), and BT-111 from the tax amount in the VAT currency;
- the VAT categories StandardRated, ZeroRated and ReverseCharge are read as S, Z and AE of UNTDID 5305 (`invoice.VATCategoryFromOIOUBL`), and B, M, L, K, O and G, which version 1.4 of the code list takes from it, as themselves; a category without UNTDID 5305 code is read as written;
- the VAT of a line gives its category and rate (BT-151, BT-152), and a credit note without type code is of type 381;
- the card type and the payment identification of an inpayment form (FIK, 93) or of a giro payment (50) are the remittance information (BT-83), written `71#000000002026418` as the Danish rules of Peppol BIS Billing 3.0 require it.

What EN 16931 has no term for goes to the national blocks of the model: the taxes other than VAT (excise duties) in `inv.Denmark`, the tax totals of a line in `Line.Denmark`, the payment channel in `PaymentMeans.Denmark`. `inv.NationalData()` lists them, and `Strict` reports them as lost when the invoice is written in UBL or CII, as for the Austrian blocks. The identifier schemes of OIOUBL (DK:CVR, DK:SE, GLN, GTIN…) are read as written, not translated to the schemes of ISO 6523 that EN 16931 expects, and the exchange rates, the address format, the UUID and the other elements without EN 16931 term are kept as extensions (`Invoice.Unmodeled`).

`ubl.Marshal` does not write OIOUBL: it refuses an OIOUBL customization identifier, and writes an invoice read from OIOUBL in the EN 16931 binding with `urn:cen.eu:en16931:2017`, which NemHandel accepts as Peppol BIS Billing 3.0. OIOUBL requires what the model does not hold, such as the taxes of each line, its code lists and the address format. The six test documents of `internal/rules/dk` and the five official examples (`FX_DK`) are read without unexpected loss, and the fuzz target `ubl.FuzzParse` checks that what `Parse` reads, `Marshal` writes and `Parse` reads again. `validate.XML` checks an OIOUBL document against the UBL 2.1 schema and the OIOUBL schematron (see [[Validating invoices|Validating-invoices#oioubl-documents-denmark]]). Nemhandel Faktura (4), the Danish CIUS of EN 16931 announced for NemHandel, is not published yet.

## FatturaPA

`fatturapa.Parse` reads FatturaPA 1.2, the national format of the Italian SDI, for public administrations (FPA12) and between private parties (FPR12), into the same model:

```go
inv, err := fatturapa.Parse(xml)     // the first invoice, with an issue if the file holds several
invs, err := fatturapa.ParseAll(xml) // every invoice of a batch (lotto)
out, err := fatturapa.Marshal(inv, &fatturapa.MarshalOptions{Strict: true})
```

- What appendix 4 of the Italian technical rules maps to EN 16931 goes to the EN 16931 fields. The rest (withholding tax, pension fund, tax regime, REA registration, transport, several orders or contracts...) goes to typed national blocks: `inv.Italy`, `Party.Italy`, `Line.Italy`, `VATBreakdown.Italy`, `PaymentMeans.Italy`, `AllowanceCharge.Italy`.
- An invoice read from FatturaPA has the CIUS-IT profile: written with `cii.Marshal` or `ubl.Marshal`, it is checked against the CIUS-IT rules. With `Strict`, `cii.Marshal` reports the national blocks as lost (`EXT Italy.Withholdings`...), as `inv.NationalData()` lists them; `ubl.Marshal` writes part of them in the Italian extensions of a domestic invoice (see [The Italian extensions](#the-italian-extensions-ext-it)) and reports the rest.
- `fatturapa.Marshal` writes any invoice. When the national blocks are empty, it derives the FatturaPA values from EN 16931 (document type from BT-3, nature from the VAT category, payment method from BT-81, transmitter and sequence number from the seller and BT-1). With `Strict`, it lists the EN 16931 terms FatturaPA cannot carry.
- The CUP (BT-11) and the CIG (BT-17) go with the contract reference (BT-12) in `DatiContratto`, or with the order reference (BT-13) in `DatiOrdineAcquisto` when there is no contract; without either, FatturaPA has no place for them. The payment terms (BT-20) carry the payment conditions and the number of days, `TP02` or `TP01 30`: other payment terms are lost and written as `TP02`, which `fatturapa.Parse` reads back as BT-20 (followed by the split payment mention when the invoice is in split payment).
- On reading, the values that `fatturapa.Marshal` derives from EN 16931 are not kept in the national block: `inv.Italy.Format` stays empty when the buyer implies the format, and `fatturapa.FormatOf(inv)` gives the format in every case. Rates keep the two decimals of the document: 22 % reads as `22.00`.
- Reading is as tolerant as for CII: any namespace prefix, unknown elements kept as extensions and written back, malformed values reported with their path and line. The XAdES signature is skipped; a signed `.p7m` file is opened with `fatturapa.Unwrap` first (see [Signed files](#signed-files)).
- `zerechnung json` reads FatturaPA too, and prints an array for a batch.

`validate.XML` and `zerechnung validate` check a FatturaPA document against its XSD 1.2.4 and the SDI controls on the content that need none of the SDI data, under their codes (see [[Validating invoices|Validating-invoices#fatturapa-documents]]): convert it to UBL to apply the CIUS-IT rules and those of the Italian extensions.

### Signed files

The SDI accepts FatturaPA files signed in CAdES (`.xml.p7m`, a CMS envelope in DER, or in base64 as such files are often received) or in XAdES (an enveloped signature, the last child of `FatturaElettronica`), both in Baseline B. `fatturapa.Unwrap` opens both, nested envelopes included, and returns the document only once every signature verifies against it. `zerechnung json` reads `.xml.p7m` files the same way.

```go
doc, sig, err := fatturapa.Unwrap(file) // err when the file does not match its signature; sig lists the signers
inv, err := fatturapa.Parse(doc)

report := fatturapa.VerifySignature(file, &fatturapa.VerifyOptions{
	Roots: qualifiedCAs, // nothing is downloaded
	OCSP:  responses,    // or CRLs
	At:    receivedAt,   // when the SDI received the file
	Name:  "IT01234567890_00001.xml.p7m",
})
```

`VerifySignature` applies the reception checks of the SDI technical specifications 1.8.4 (§5.1.1) and reports them under the codes of the SDI: 00001 (file name), 00003 (file larger than 5 MB, counted as 5 MiB), 00100 (certificate expired), 00101 (revoked or suspended, according to the CRLs and OCSP responses given), 00102 (signature not valid: the file does not match what was signed), 00103 (no signing time, the *riferimento temporale*), 00104 (untrusted CA), 00105 (signing time after the reception) and 00107 (certificate not valid). Its own rules IT-SIG-01 to IT-SIG-07 report an unsigned file (an error for FPA12), a certificate that is not qualified or that is issued for seals, trust or revocation left unchecked, a signature that is not Baseline B, and signed content that is not FatturaPA.

`SignCAdES` and `SignXAdES` sign with a `crypto.Signer`, so the key can stay in a smart card, an HSM or a remote signing service, and `FileName` names the file (see the [README](https://github.com/ritoon/zerechnung#sign-and-verify-a-fatturapa-file)).

## Facturae

`facturae.Parse` reads Facturae 3.2, 3.2.1 and 3.2.2, the Spanish format of the invoices sent to public administrations through FACe and one of the four syntaxes allowed for the B2B invoice (Real Decreto 238/2026, article 7.1), into the same model. The version is given by the namespace of the root element. `facturae.Marshal` writes Facturae 3.2.2:

```go
inv, err := facturae.Parse(xml)     // the first invoice, with an issue if the file holds several
invs, err := facturae.ParseAll(xml) // every invoice of a batch, each with the file header and the parties
out, err := facturae.Marshal(inv, &facturae.MarshalOptions{Strict: true})
```

- No official mapping between Facturae and EN 16931 is published: the package follows its own, described in the package documentation (section *Mapping*). BT-1 is the series followed by the number; a corrective invoice (OR) reads as 384, a self-billed invoice (AF) as 389, a corrective self-billed invoice as 471.
- What has no EN 16931 term goes to typed national blocks: `inv.Spain`, `Party.Spain`, `Line.Spain`, `VATBreakdown.Spain`, `PaymentMeans.Spain`, `AdditionalDocument.Spain`. They hold the taxes withheld (IRPF), the equivalence surcharge, the DIR3 administrative centres that FACe requires, the commercial registry data, the payments on account and the executable totals. With `Strict`, `cii.Marshal`, `ubl.Marshal` and `fatturapa.Marshal` report them as lost (`EXT Spain.SeriesCode`...), as `inv.NationalData()` lists them; `ubl.Marshal` writes the third party and the withholdings of an invoice of the public solution of the AEAT (see [The Spanish terms of the public solution of the AEAT](#the-spanish-terms-of-the-public-solution-of-the-aeat-bt-es-bg-es)).
- `facturae.Marshal` writes any invoice. When the national blocks are empty, it derives the Facturae values from EN 16931 (person type and residence from the parties, tax type from the VAT category, payment means from BT-81). A credit note is written as a corrective invoice with its amounts negated and a derived `Corrective` block (reason 16, method 01 or 02, tax period). With `Strict`, it lists the EN 16931 terms Facturae cannot carry.
- Reading is as tolerant as for CII: any namespace prefix, unknown elements kept as extensions and written back, malformed values reported with their path and line. The XAdES signature is skipped (see [Signed Facturae files](#signed-facturae-files)), and `Marshal` writes an unsigned document.
- `zerechnung json` reads Facturae too, and prints an array for a batch.

### Signed Facturae files

FACe only receives signed invoices, and between companies the invoice carries an advanced electronic signature (Real Decreto 238/2026, article 7.3): an enveloped XAdES-EPES signature, the last child of `fe:Facturae`, under the signature policy of Facturae v3.1. The signature is not part of the invoice: `facturae.Parse` reads a signed document as an unsigned one.

```go
sig, err := facturae.ReadSignature(xml) // facturae.ErrNotSigned, or an error when the signature does not verify
fmt.Println(sig.Certificate.Subject, sig.SigningTime, sig.Role, sig.Policy.IsFacturae(), sig.Qualified)

report := facturae.VerifySignature(xml, &facturae.VerifyOptions{Roots: qualifiedCAs, At: receivedAt})

signed, err := facturae.Sign(xml, &facturae.SignOptions{Signer: key, Chain: []*x509.Certificate{cert, issuingCA}})
```

`ReadSignature` checks the integrity of the signature and describes it: signer, signing time, policy, role of the signer (`emisor`, `receptor` or `tercero`), qualified certificate or seal. `VerifySignature` applies the policy and checks the certificate at reception, under the rules ES-SIG-01 to ES-SIG-15 (missing or broken signature, policy, signing time, role and its consistency with `InvoiceIssuerType`, unsigned `ds:KeyInfo`, validity, chain, revocation and qualification of the certificate). Nothing is fetched: trust and revocation are checked against the roots, CRLs and OCSP responses you give. Both read the signatures of other tools: XAdES 1.3.2 and 1.2.2, the EN 319 132-1 properties (`SigningCertificateV2`, `SignerRoleV2`); a signature in SHA-1 is refused, but for the digests of the policy and of the certificate.

`Sign` writes the basic format of the policy: signing time, signing certificate, policy, role (from `InvoiceIssuerType`, `emisor` by default) and a signed `ds:KeyInfo`, with RSA, RSA-PSS or ECDSA and SHA-256. The key is a `crypto.Signer`, so it can stay in a smart card, an HSM or a remote signing service. The second format of the policy, XAdES-X-L (time-stamp and validation data), is not written. Any change to a signed document breaks its signature, writing it again with `facturae.Marshal` included: sign the final document. `zerechnung validate` describes the signature of a Facturae document (`Signature:` line, `signature` field with `-json`).

`validate.XML` and `zerechnung validate` check a Facturae document against the XSD of its version and the readability of its values (see [[Validating invoices|Validating-invoices#facturae-documents]]). The EN 16931 rules apply once the invoice is written in UBL or CII.

## ebInterface

`ebinterface.Parse` reads ebInterface 4.3, 5.0, 6.0 and 6.1, the Austrian format of AUSTRIAPRO that the federal administration receives through e-Rechnung.gv.at, into the same `invoice.Invoice` model, and `ebinterface.Marshal` writes version 6.1 ([PR #181](https://github.com/ritoon/zerechnung/pull/181)):

```go
inv, err := ebinterface.Parse(xml)  // the version comes from the namespace of the root (ebinterface.Version)
ciiXML, err := cii.Marshal(inv, nil) // the EN 16931 rules apply to the CII or UBL written from it
out, err := ebinterface.Marshal(inv, &ebinterface.MarshalOptions{Strict: true}) // *LossError for what ebInterface cannot carry
```

- The mapping to EN 16931 follows the one AUSTRIAPRO publishes (*Business Terms - Mapping ebInterface5p0*, version 1.1), listed in the package documentation (section *Mapping*): `DocumentType` gives BT-3 (Invoice and FinalSettlement 380, CreditMemo and SubsequentCredit 381, InvoiceForAdvancePayment 386, SelfBilling 389...), the order reference of the recipient gives BT-10, the payment methods give SEPA credit transfer, SEPA direct debit or payment card, and `BelowTheLineItem` (6.1) gives BG-34.
- What has no EN 16931 term goes to the national blocks `inv.Austria`, `Party.Austria` and `DocumentReference.Austria`: discounts for early payment (Skonto), taxes other than VAT (`OtherTax`), descriptions before and after the lines, `NoPayment`, the direct debit type, the further identifiers and the accounting area of the parties. `cii.Marshal` and `ubl.Marshal` report them as lost in strict mode.
- An invoice read from version 6.1 is written back as it was read; one read from an older version is written in 6.1. Reading is as tolerant as for CII: any namespace prefix, unknown elements kept as extensions, malformed values reported with their path and line; the qualified attributes of version 4.3 are read with or without their prefix.
- The taxes other than VAT are part of the total of ebInterface, not of EN 16931: an invoice that has some breaks the EN 16931 rules on the totals once written in UBL or CII.
- ebInterface 7.0 is not supported: `Parse` returns `ebinterface.ErrNotEbInterface` for a document of its namespace. The XML signature of version 4.3 is not read, and the transmission to e-Rechnung.gv.at is out of scope.
- `validate.XML` and `zerechnung validate` check an ebInterface document against the XSD of its version (see [[Validating invoices|Validating-invoices#ebinterface-documents]]), and `zerechnung json` and `/v1/extract?format=json` of the server read it ([PR #193](https://github.com/ritoon/zerechnung/pull/193)).

## Finvoice

`finvoice.Parse` reads Finvoice 3.0 and 2.01, the Finnish format of Finanssiala (Finance Finland) that banks and operators exchange, for companies and for consumers, into the same `invoice.Invoice` model, and `finvoice.Marshal` writes version 3.0, encoded in ISO-8859-15 as the guidelines of Finanssiala require ([PR #190](https://github.com/ritoon/zerechnung/pull/190)):

```go
inv, err := finvoice.Parse(xml)      // the version comes from the attribute Version of the root (finvoice.Version)
ublXML, err := ubl.Marshal(inv, nil) // the EN 16931 rules apply to the UBL or CII written from it
out, err := finvoice.Marshal(inv, &finvoice.MarshalOptions{Strict: true}) // *LossError for what Finvoice cannot carry
```

- The mapping to EN 16931 follows the column EN16931 of the Finvoice 3.0 data list of Finanssiala (*Finvoice_def_3_0.xls*, 17 December 2020). The package documentation lists it (section *Mapping*), with the choices the package makes where the list says nothing: BT-150 from the attribute `QuantityUnitCodeUN` of the price, BT-3 from INV01 or INV02 when `InvoiceTypeCodeUN` is absent (version 2.01), BT-82 on the first payment means only, BT-123 from `InvoiceUrlNameText`, a GTIN (scheme 0160) for an `EanCode` without scheme.
- What has no EN 16931 term goes to the national block `inv.Finland`: the type of the document, the transmission details of the message (`MessageTransmissionDetails`), and the payment instruction (`EpiDetails`) when it differs from what the package derives from the due date, the invoice number and the first account of the seller. `cii.Marshal` and `ubl.Marshal` report it as lost in strict mode.
- An invoice read from version 3.0 is written back as it was read; one read from version 2.01 is written in 3.0. Reading is tolerant: elements in any order, unknown elements and attributes kept as extensions, a decimal point or an ISO date accepted, malformed values reported with their path and line. `Marshal` cuts the free texts to the lengths of the schema and reports the ones it cuts.
- Finvoice lacks some data that EN 16931 requires. The rows made only of `SubInvoiceRow` (summaries of electricity invoices) are kept as extensions, which `Marshal` loses; a row that gives only amounts with VAT, as on consumer invoices, has no line net amount (BT-131); the codes of `DefinitionCode` are business sectors, not UNTDID 4451 subject codes (BR-CL-08). Without an account of the seller (BT-84), `Marshal` writes a payment instruction that the schema rejects.
- Finvoice 1.3 and 2.0 are not supported: `Parse` returns `finvoice.ErrNotFinvoice`. TEAPPSXML 3.0 is read by its own package (see [TEAPPSXML](#teappsxml)). The SOAP and ebXML envelopes of the transmission and the rendering by the XSL style sheets are out of scope.
- `validate.XML` and `zerechnung validate` check a Finvoice document against the XSD of its version (see [[Validating invoices|Validating-invoices#finvoice-documents]]), and `zerechnung json` and `/v1/extract?format=json` of the server read it ([PR #193](https://github.com/ritoon/zerechnung/pull/193)).

## TEAPPSXML

`teappsxml.ParseAll` reads the invoices of a TEAPPSXML 3.0 document, the format of the Finnish operator Tieto (root `INVOICE_CENTER`, no namespace), into the same `invoice.Invoice` model; `teappsxml.Parse` reads a document that holds a single invoice. `teappsxml.Marshal` and `teappsxml.MarshalAll` write version 3.0, encoded in ISO-8859-1, with character references for the characters outside Latin-1 ([PR #195](https://github.com/ritoon/zerechnung/pull/195)):

```go
invs, err := teappsxml.ParseAll(xml)     // the invoices of every batch (CONTENT_FRAME) of the document
ublXML, err := ubl.Marshal(invs[0], nil) // the EN 16931 rules apply to the UBL or CII written from it
out, err := teappsxml.MarshalAll(invs, &teappsxml.MarshalOptions{Strict: true}) // *LossError for what TEAPPSXML cannot carry
```

- The mapping to EN 16931 follows the correlation table Finvoice 3.0 – TEAPPSXML 3.0 of Tieto (7 June 2021) and its column « EU Norm », listed in the package documentation (section *Mapping*), with the choices the package makes where the table says nothing: BT-3 from `INVOICE_TYPE` when its attribute `UNTDID_CODE` is absent, BT-8 converted between the UNTDID 2005 codes of TEAPPSXML (3, 35, 432) and the UNTDID 2475 codes of EN 16931 (5, 29, 72), amounts signed by their attribute `SIGN`, the lines from the rows of type `SPECIFICATION`, the net price derived from the gross price and the discount, an RF reference written as `IPI_REFERENCE`, the payee (BG-10) and the tax representative (BG-11) as `OTHER_PARTNER`.
- The data that TEAPPSXML shares with Finvoice go to the national block `inv.Finland`, as the table maps them: the subject of the document (`InvoiceTypeText`), the operators of the seller and of the buyer (`Message`) and the identifier of the payment instruction (`Epi.InstructionID`). The data of the batch (type of the document, sender, identifier, time) go to `inv.Finland.TEAPPSXML`, only when they differ from what `Marshal` derives from the EN 16931 fields. `cii.Marshal`, `ubl.Marshal` and `finvoice.Marshal` report that block as lost in strict mode.
- The two fictitious test invoices of the package (an invoice and a credit note) are written back byte for byte. Reading is tolerant: unknown elements are kept as extensions and malformed values reported with their path and line. A `MAIN` row with specification rows, and the `SUBTOTAL` and `INFO` rows, are kept as extensions; so are the amounts with VAT of the lines and of the prices, the attachments and links (BT-124 has no counterpart in the table) and the transport frames of the operators (`TRANSPORT_FRAME`), which `Marshal` reports as lost.
- TEAPPSXML 2.x is not supported: `Parse` returns `teappsxml.ErrNotTEAPPSXML` for a document whose `FORMAT_VERSION` is not 3.0. The other messages of TEAPPSXML and the SOAP and ebXML envelopes are out of scope.
- `validate.XML` and `zerechnung validate` check a TEAPPSXML document against the schema of Tieto (see [[Validating invoices|Validating-invoices#teappsxml-documents]]); `validate.Parse` reads its first invoice, and `zerechnung json` and `/v1/extract?format=json` of the server all of them, as an array when there are several.

## e-arve

`earve.ParseAll` reads the invoices of an e-arve file, the Estonian national format of the standard EVS 923, in versions 1.2 and 1.2.EN of the description of ITL (Eesti Infotehnoloogia ja Telekommunikatsiooni Liit), into the same `invoice.Invoice` model; `earve.Parse` reads a file that holds a single invoice. `earve.Marshal` and `earve.MarshalAll` write version 1.2.EN, version 1.2 with the extension that carries the EN 16931 data ([PR #189](https://github.com/ritoon/zerechnung/pull/189)):

```go
invs, err := earve.ParseAll(xml)        // a header, one or more invoices and a footer (earve.Version gives the version)
ublXML, err := ubl.Marshal(invs[0], nil) // the EN 16931 rules apply to the UBL or CII written from it
out, err := earve.MarshalAll(invs, &earve.MarshalOptions{Strict: true}) // *LossError for what e-arve cannot carry
```

- The mapping to EN 16931 follows the syntax binding of ITL (*Electronic invoicing: Syntax binding for EE e-invoice v1.2.EN and EN*, August 2018), listed in the package documentation (section *Mapping*). The EN 16931 data that version 1.2 has no element for is in extension records (`Extension`, `Reference`, `ItemReserve`, `AdditionalInformation`) whose attribute `extensionId` names the block they hold in `CustomContent` (`InvoiceInformationEN`, `PartyEN`, `MailAddressEN`, `VATEN`, `AdditionEN`, `ItemEntryEN`...).
- Where the binding says nothing, or gives a mapping the model cannot follow, the package decides and documents it (section *Choices*): `TaricCode` is read as an item classification (BT-158, list HS) and `EAN` as a GTIN (BT-157, scheme 0160); a remittance information (BT-83) of digits only is written as `PaymentRefId`, another as `PaymentDescription`; the bank accounts of a party (`AccountInfo`) are not payment instructions.
- e-arve repeats several values: the invoice number, the registration codes, the name of the payer, the totals, the currency, the due date. `Marshal` writes them from the EN 16931 value, and reading keeps a repeated value that differs, in the national block or as an extension, so that nothing is lost.
- What has no EN 16931 term goes to the national blocks `inv.Estonia` and `Party.Estonia`: the header of the file, the attributes of the invoice outside EN 16931, the factoring contract, the penalty rate, the attached file, the codes of a party in the systems of the parties, its department, its legal address and its bank accounts. `cii.Marshal` and `ubl.Marshal` report them as lost in strict mode.
- A file of version 1.2.EN is written back as it was read, in the layout of `Marshal`; one of version 1.2 is written in 1.2.EN. Reading is tolerant: elements in any order, unknown elements and attributes kept as extensions, malformed values reported with their path and line.
- A file of version 1.2 has no payment means code (BT-81), which the EN 16931 rules report once the invoice is written in UBL or CII.
- The bank files of e-arve (the transport file of the banks and its responses), the operators and the XBRL GL VAT declaration planned for 2027 are out of scope.
- `validate.XML` and `zerechnung validate` check an e-arve file against the schema 1.2.EN (see [[Validating invoices|Validating-invoices#e-arve-files-estonia]]); `validate.Parse` reads its first invoice, and `zerechnung json` and `/v1/extract?format=json` of the server all of them, as an array when there are several ([PR #200](https://github.com/ritoon/zerechnung/pull/200)).

## Online Számla (Hungary)

`onlineszamla.ParseAll` reads the invoice data of Online Számla 3.0 (the `InvoiceData` document of the schema `invoiceData.xsd`), the data that Hungarian sellers report to the NAV (Nemzeti Adó- és Vámhivatal, the tax and customs administration) for every invoice they issue, into the same `invoice.Invoice` model; `onlineszamla.Parse` reads the first invoice. `onlineszamla.Marshal` writes invoice data from an invoice, so that an invoice read from UBL or CII can be reported ([PR #191](https://github.com/ritoon/zerechnung/pull/191)):

```go
invs, err := onlineszamla.ParseAll(xml)  // one invoice, or one per modified invoice (batchInvoice)
ublXML, err := ubl.Marshal(invs[0], nil) // the EN 16931 rules apply to the UBL or CII written from it
out, err := onlineszamla.Marshal(invs[0], &onlineszamla.MarshalOptions{Strict: true}) // *LossError for what the invoice data cannot carry
```

- Online Számla is not a syntax of EN 16931: it is the data that a seller reports, not the invoice exchanged with the buyer. The mapping to EN 16931 is that of the package, from chapter 2 of the interface specification of the NAV (version 3.0 of 12 February 2026), listed in the package documentation (section *Mapping*).
- Online Számla has no invoice type code: a modification of an earlier invoice (`invoiceReference`) is read as a corrected invoice (384), a self-billed invoice as 389, an invoice whose lines are all advance payments as 386, any other as 380. `Marshal` writes a credit note as a modification with negative quantities and amounts, as Online Számla reports a reduction.
- The VAT rate comes from `vatPercentage`, a fraction (0.27 gives 27 %), or, on a simplified invoice whose amounts include VAT, from the VAT content `vatContent` (0.2126 gives 27 %); the net amounts are then derived.
- What has no EN 16931 term goes to the national blocks `inv.Hungary`, `Party.Hungary` and those of the addresses, the lines and the VAT breakdown: the amounts in forints, the category (NORMAL, SIMPLIFIED, AGGREGATE) and form of the invoice, the completeness indicator, the modification data, the product codes (VTSZ, SZJ, KN...), the VAT status of the buyer, the exemption cases. The product fee data stay as extensions. `cii.Marshal` and `ubl.Marshal` report the national blocks as lost in strict mode.
- As the specification requires, `Marshal` writes neither the name nor the address of a buyer who is a private person. It writes a single invoice, in `invoiceMain/invoice`, or in a `batchInvoice` when the national block gives its index; it does not write a document that modifies several invoices.
- Written in UBL or CII, an invoice whose seller has no community VAT number breaks BR-CO-26, as Online Számla gives the Hungarian tax number of the seller (BT-32), and a line without unit price or quantity, which Online Számla admits, breaks BR-22, BR-23 or BR-26.
- Nothing is sent to the NAV: its API (`manageInvoice`, authentication, signature), the technical annulment (`InvoiceAnnulment`) and the eÁFA are out of scope.
- `validate.XML` and `zerechnung validate` check the invoice data against the schema 3.0 of the NAV (see [[Validating invoices|Validating-invoices#online-számla-invoice-data-hungary]]); `validate.Parse` reads the first invoice, and `zerechnung json` and `/v1/extract?format=json` of the server all of them, as an array when there are several ([PR #200](https://github.com/ritoon/zerechnung/pull/200)).

## e-SLOG (Slovenia)

`eslog.Parse` reads a Slovenian e-SLOG 2.0 invoice, the national standard of GZS (Gospodarska zbornica Slovenije, the Chamber of Commerce and Industry of Slovenia) and of its e-commerce section ePOS: the XML form of the EDIFACT message INVOIC D01B, root `Invoice` in the namespace `urn:eslog:2.00`, into the same `invoice.Invoice` model. `eslog.Marshal` writes an invoice as e-SLOG 2.0, so that an invoice read from UBL or CII can be sent in the Slovenian format ([PR #194](https://github.com/ritoon/zerechnung/pull/194)):

```go
inv, err := eslog.Parse(xml)          // *eslog.IssuesError lists the values that cannot be read
ublXML, err := ubl.Marshal(inv, nil)  // the EN 16931 rules apply to the UBL or CII written from it
out, err := eslog.Marshal(inv, &eslog.MarshalOptions{Strict: true}) // *LossError for what e-SLOG cannot carry
```

- e-SLOG names its elements after EDIFACT (segments `S_`, groups `G_SG`, composites `C_`, data elements `D_`), whose meaning is given by a qualifier. The mapping to EN 16931 follows annex A of part 2 of the documentation of August 2020, listed segment by segment in the package documentation (section *Mapping*); where the annex says nothing, or gives a mapping the model cannot follow, the package decides and says so (section *Choices*): free texts of five lines of 512 characters, the subjects that e-SLOG reserves (`AAB`, `REG`, `DOC`, `AGM`...) written as `GEN` for a note, the remittance information (BT-83) in `RFF PQ` or, longer than 70 characters, in `FTX PMD`, the exemption reasons (`FTX AGM`) given to the VAT breakdowns outside category S.
- The national extensions of chapter 7 of part 1 go to the national blocks `inv.Slovenia` and `Line.Slovenia`: the receiving account of the buyer, its Slovenian tax number, the data of the fiscal verification of the invoice, the payment method and purpose, the line amounts with VAT and the reverse charge of article 76a of ZDDV-1. `cii.Marshal` and `ubl.Marshal` report them as lost in strict mode. The other segments and elements that the model does not carry are kept as extensions, and the signature `ds:Signature` is kept but not verified.
- The business process (BT-23) is a code of at most 17 characters in e-SLOG: `Marshal` does not write a longer one, such as that of Peppol BIS, and reports it as lost. e-SLOG requires the specification identifier (BT-24), which `Marshal` derives from the profile of the invoice when it has none.
- An invoice that `Marshal` wrote reads back and is written again identically. The two official examples of the documentation, written in UBL, break BR-CO-03 and BR-51: they give both the VAT point date and its code, and a full card number.
- The response messages (delivery and content) that the implementing regulation of ZIERDED provides, still a draft, the other messages of e-SLOG, the code lists and the transmission through UJP, the providers of e-routes or Peppol are out of scope.
- `validate.XML` and `zerechnung validate` check an e-SLOG invoice against the schema of GZS (see [[Validating invoices|Validating-invoices#e-slog-invoices-slovenia]]); `validate.Parse` and `zerechnung json` read it, and the server reads it with `/v1/extract?format=json`.

## KSeF FA(3) and FA_RR(1) (Poland)

`ksef.Parse` reads an invoice of the KSeF (Krajowy System e-Faktur), the Polish national system of e-invoices of the Ministry of Finance, into the same `invoice.Invoice` model: the structured invoice of the logical structure FA(3), the only one the KSeF accepts since 1 February 2026, and the VAT RR invoice of the logical structure FA_RR(1), which a VAT taxpayer issues for the agricultural products it buys from a flat-rate farmer. Both have the root `Faktura`, in the namespace of their structure; `ksef.Version` tells them apart. `ksef.Marshal` writes an invoice as FA(3), or as FA_RR(1) when its kind is `VAT_RR` or `KOR_VAT_RR`, so that an invoice read from UBL or CII can be issued in the KSeF ([PR #196](https://github.com/ritoon/zerechnung/pull/196), [PR #202](https://github.com/ritoon/zerechnung/pull/202)):

```go
inv, err := ksef.Parse(xml)          // *ksef.IssuesError lists the values that cannot be read
fmt.Println(inv.Poland.Kind)         // VAT, KOR, ZAL, ROZ, UPR, KOR_ZAL, KOR_ROZ, VAT_RR or KOR_VAT_RR
ublXML, err := ubl.Marshal(inv, nil) // the EN 16931 rules apply to the UBL or CII written from it
out, err := ksef.Marshal(inv, &ksef.MarshalOptions{Strict: true}) // *LossError for what FA(3) or FA_RR(1) cannot carry
```

- The Ministry of Finance publishes no mapping between FA(3) and EN 16931: the package follows the information brochure on FA(3) for the meaning of each element and documents its mapping (section *Mapping*). VAT, ROZ (settlement of advances) and UPR (simplified) are 380, or 389 with the self-billing annotation (`P_17`); ZAL (advance) is 386; the corrections are 384, and `Marshal` writes a credit note as a correction (KOR) with negative quantities and amounts.
- The Polish data go to the national blocks `inv.Poland` and `Line.Poland` and to the extensions, which `Marshal` writes back where the schema places them: the VAT groups of the totals, the GTU codes and procedures, the annotations `P_16` to `P_PMarzy`, the amounts in zlotys of an invoice in another currency, the KSeF number of a corrected invoice, the third parties and their roles. The examples of the ministry, read, written and read again, give the same invoice. `cii.Marshal` and `ubl.Marshal` report the national data as lost in strict mode.
- A VAT RR invoice is read as a self-billed invoice (389, its correction `KOR_VAT_RR` 384) whose seller is the farmer (`Podmiot1`) and whose VAT is the flat-rate refund of 6.5 or 7 %, of category S. `Marshal` derives what the schema requires, among which the amount due in Polish words (`P_12_2`, such as « trzy tysiące czterdzieści dziewięć złotych 50/100 ») when the invoice does not carry it.
- Written in UBL or CII, an invoice FA(3) whose seller has no VAT prefix breaks BR-CO-26, as FA(3) gives the VAT identifier of the seller only with its optional prefix, and an intra-Community supply breaks BR-IC-12, as FA(3) gives no country of delivery; a VAT RR invoice without the number of the farmer at the buyer (`NrKontrahenta`) breaks BR-CO-26, as the farmer has no VAT identifier.
- The API of the KSeF (sessions, tokens, encryption, sending), the KSeF number that it assigns and the JPK files are out of scope.
- `validate.XML` and `zerechnung validate` check an invoice of the KSeF against the schema of its structure, and an invoice FA(3) against the content rules of its brochure (see [[Validating invoices|Validating-invoices#ksef-invoices-poland]]); `validate.Parse` and `zerechnung json` read it, and so does `/v1/extract?format=json` of the HTTP server, which answers a JSON object, with the national block `Poland` ([PR #206](https://github.com/ritoon/zerechnung/pull/206)). `/v1/xml` writes them with the format `ksef`: an invoice FA(3), or FA_RR(1) for an invoice of kind `VAT_RR` or `KOR_VAT_RR`, validated as the other formats ([PR #222](https://github.com/ritoon/zerechnung/pull/222)). The server does not build the QR codes of the KSeF.

## UBL-TR (Turkey)

`ubltr.Parse` reads a Turkish invoice in UBL-TR 1.2.1, the customization of UBL 2.1 of the Turkish Revenue Administration (Gelir İdaresi Başkanlığı, GİB) for the e-Fatura, the invoice exchanged between taxpayers registered with the GİB, and the e-Arşiv, the invoice to the other buyers, into the same `invoice.Invoice` model, with the EN 16931 profile. A UBL-TR invoice is a UBL 2.1 `Invoice` whose `cbc:CustomizationID` is `TR1.2`: `ubl.Parse` reads it too, as any UBL invoice, but `ubltr.Parse` reads it as UBL-TR understands it, and `validate.Parse`, `zerechnung json` and `zerechnung validate` recognise it and use it. `ubltr.Marshal` writes an invoice as UBL-TR, in the order of the schema, so that an invoice read from UBL or CII can be issued in Turkey once sealed ([PR #213](https://github.com/ritoon/zerechnung/pull/213)):

```go
inv, err := ubltr.Parse(xml)         // *ubltr.IssuesError lists the values that cannot be read
ciiXML, err := cii.Marshal(inv, nil) // the EN 16931 rules apply to the UBL or CII written from it
out, err := ubltr.Marshal(inv, &ubltr.MarshalOptions{Strict: true}) // *LossError for what UBL-TR cannot carry
```

- Where UBL-TR keeps the elements of UBL 2.1, the mapping follows the syntax binding of EN 16931 to UBL; the package documentation lists it (sections *Scenarios and types*, *Amounts* and *Mapping*), with what is lost each way. UBL-TR has no credit note: a return of goods is an invoice of type IADE, read as 381 (as are TEVKIFATIADE, YTBIADE and YTBTEVKIFATIADE), and the other types as 380. BT-32 is the identifier of scheme VKN (tax number) or TCKN (identity number), which every party has; the other identifiers (MERSISNO, TICARETSICILNO…) are the party identifiers (BT-29, BT-46), with their scheme. The VAT category, which UBL-TR does not give, is S for a subtotal with a rate or a tax, E otherwise.
- The Turkish data go to the national blocks `inv.Turkey`, `Party.Turkey`, `Line.Turkey`, `VATBreakdown.Turkey`, `PaymentMeans.Turkey` and `AdditionalDocument.Turkey`: the scenario (`cbc:ProfileID`: TEMELFATURA, TICARIFATURA, EARSIVFATURA, IHRACAT…) and the type of invoice (SATIS, IADE, TEVKIFAT, ISTISNA…), the UUID (ETTN), the time of issue, the tax offices, the district and the building of the addresses, the taxes other than VAT (ÖTV, ÖİV…), the VAT withholdings, the exemption codes of the UBL-TR list (301, 351…, not VATEX codes) and the export delivery of the lines. The blocks keep only what `Marshal` cannot derive from the EN 16931 fields (the UUID, the type, the dates of the referenced documents…), so that an invoice is written back as it was read, in the layout of `Marshal`. `cii.Marshal` and `ubl.Marshal` report them as lost in strict mode, as `inv.NationalData()` lists them.
- UBL-TR counts the other taxes in the total with taxes (BT-112) and deducts the withholdings from the amount due (BT-115), which EN 16931 does not foresee. Written in UBL or CII, an invoice with VAT withholding (TEVKIFAT) breaks BR-CO-16, a seller identified by its VKN or TCKN alone BR-CO-26, the schemes of the Turkish identifiers (MERSISNO…) BR-CL-10, and the XSLT style sheet that UBL-TR invoices attach BR-CL-24.
- UBL-TR has no element for some EN 16931 terms, among which the VAT point date (BT-7, BT-8), the buyer reference (BT-10), the business process (BT-23), whose place the scenario takes, the payee (BG-10), the remittance information (BT-83), the payment cards (BG-18), the VATEX code (BT-121), the charges collected on behalf of a third party (BG-34) and the period of a line (BG-26): `ubltr.Marshal` drops them, or reports them in strict mode.
- Reading is tolerant: values trimmed, elements in any order, a value that cannot be read reported with its path and line, the elements and attributes that the model does not carry kept as extensions, which `Invoice.Unmodeled` lists, those of the parties of the Turkish block included ([PR #214](https://github.com/ritoon/zerechnung/pull/214)). `ubltr.Marshal` drops, as `Unmodeled` reports, the identity document and the bank account of the traveller of a tax-free sale, the times of the invoice period and the serial numbers of an item (`cac:ItemInstance`): an invoice written back from one that carries them breaks the rules of the schematron that require them (`PassportIDCheck`, `EnerjiInvoicePeriodCheck`, `EnerjiItemInstanceSerialIDCheck`, `YatirimTesvikItemInstanceCheck`). [PR #217](https://github.com/ritoon/zerechnung/pull/217), in review, carries these data in the national block.
- `cac:Signature`, which UBL-TR requires, is derived from the seller. `Marshal` writes the UBL extension that receives the signature empty, which the schema reports (XSD-MISSING) until the invoice is sealed (see below).
- The 28 examples of invoices of the UBL-TR package of the GİB read without issue; `Marshal` writes them back into a document that is valid against the schema but for the signature and reads back to the same document, losing only the data that the model does not carry. The examples are not copied into the repository, as the GİB states no licence for them: the tests read them from `conformance/fetch.sh` (see [[Testing]]), and the three test invoices of the package are fictitious.
- The transmission to the GİB or to the private integrators, the application responses, the e-İrsaliye (despatch advice) and the e-Defter are out of scope.
- `validate.XML` and `zerechnung validate` check a UBL-TR invoice against the schema of the GİB, its schematron and its seal (see [[Validating invoices|Validating-invoices#ubl-tr-invoices-turkey]]). The HTTP server does not recognise UBL-TR yet: its `/v1/extract?format=json` reads the invoice as a UBL invoice, without its Turkish data ([PR #219](https://github.com/ritoon/zerechnung/pull/219), in review, adds it).

### Sealed UBL-TR invoices

An e-Fatura or e-Arşiv invoice carries the financial electronic seal (mali mühür) of the taxpayer, whose certificate Kamu SM issues with the tax number (VKN) of the taxpayer as the serial number of its subject, or of the private integrator that issues the invoice for it; a sole proprietor may sign it with its qualified electronic signature, whose certificate gives its identity number (TCKN). The seal is an enveloped XAdES-BES signature in the first UBL extension, which `cac:Signature` refers to by its Id ([PR #215](https://github.com/ritoon/zerechnung/pull/215)):

```go
sealed, err := ubltr.Sign(xml, &ubltr.SignOptions{Signer: key, Chain: []*x509.Certificate{sealCert, kamuSM}})

sig, err := ubltr.ReadSignature(sealed) // ubltr.ErrNotSigned, or an error when the signature does not verify
fmt.Println(sig.Certificate.Subject, sig.SigningTime, sig.SerialNumber) // the VKN of a seal, the TCKN of a signature

report := ubltr.VerifySignature(sealed, &ubltr.VerifyOptions{Roots: kamuSMRoots, CRLs: crls, At: receivedAt})
```

`Sign` seals the invoice as the signed examples of the e-Fatura package show it and as the UBL-TR schematron requires: the `ds:Signature` in the first UBL extension, which must be empty, with the Id that `cac:Signature` refers to (`#Signature` in the invoices that `Marshal` writes), one reference to the whole document with the enveloped-signature transform as its only transform, a signed signing time and a signed reference to the signing certificate (`xades:SigningCertificate` of XAdES 1.3.2), the certificate chain in `ds:KeyInfo`, SHA-256 and RSA (PKCS#1 v1.5 or PSS) or ECDSA, never RSA-SHA1. No signature policy, timestamp or validation data is written, as the GİB requires none. The key is a `crypto.Signer`, so it can stay in a smart card, an HSM or a remote signing service. Any change to the sealed document breaks the seal, writing it again with `Marshal` included: seal the final document.

`ReadSignature` checks the integrity of the signature and describes it: Id, signing certificate and the other certificates of `ds:KeyInfo`, signing time, signed property that names the certificate (`SigningCertificate` or `SigningCertificateV2`), serial number of the subject. `VerifySignature` checks the signed properties of XAdES-BES, the reference and the signer of `cac:Signature` and the certificate at reception, under the rules TR-SIG-01 to TR-SIG-11 (unsigned invoice, broken signature, signed properties and signing time, reference of `cac:Signature`, signer other than the VKN or TCKN of the certificate, validity, chain and revocation of the certificate, trust or revocation left unchecked, signed document that is not UBL-TR); TR-SIG-04, TR-SIG-05 and TR-SIG-09 are warnings (TR-SIG-05 because a private integrator may seal the invoices of its customers with its own seal), and TR-SIG-10 is an info. Nothing is fetched: trust and revocation are checked against the roots, CRLs and OCSP responses you give, and the certificate policies of Kamu SM, which tell a seal from a qualified electronic signature, are not checked. Both read the signatures of other tools: the canonicalizations of XML Signature, the enveloped-signature transform or its XPath forms, XAdES 1.3.2 or 1.2.2; SHA-1 is refused, but for the digest of the certificate.

The canonicalization of `ds:SignedInfo` in its place in the document, with the namespaces it inherits, is that of the signing tool of the GİB: the signature values and the signed properties of the six signed invoices of the e-Fatura package verify, not their document digest, as the examples were edited after they were signed. `zerechnung validate` describes the seal of a UBL-TR invoice (`Signature:` line, `signature` field with `-json`), and `validate.XML` checks it as `VerifySignature` does (see [[Validating invoices|Validating-invoices#seal-mali-mühür]]).

## ZUGFeRD 1.0

`cii.Parse` and `zerechnung.Read` also read the XML of ZUGFeRD 1.0 PDFs: `rsm:CrossIndustryDocument` (the 2013 CII syntax, older than D16B) and `rsm:Invoice` from the 2014 release candidate.

The document is read through a CII D16B view built in memory, without changing it:

- elements are renamed and put back in schema order;
- dates are written in format 102 (ZUGFeRD 1.0 also allows 610 and 616);
- the SEPA mandate reference and the creditor identifier, which ZUGFeRD 1.0 puts on the payment means, move to BT-89 and BT-90.

An unreadable value is located in the original ZUGFeRD 1.0 document.

| ZUGFeRD 1.0 identifier | Profile in the model |
|---|---|
| `urn:ferd:CrossIndustryDocument:invoice:1p0:basic` | BASIC |
| `urn:ferd:CrossIndustryDocument:invoice:1p0:comfort` | EN 16931 |
| `urn:ferd:CrossIndustryDocument:invoice:1p0:extended` | EXTENDED |

The release candidate identifiers (`urn:ferd:invoice:rc:basic`, `comfort`, `extended`) are mapped the same way, and `inv.SpecificationID` keeps the identifier that was read.

ZUGFeRD 1.0 is read only. `cii.Marshal` writes the invoice as Factur-X, with the identifier of the target profile. What CII D16B cannot carry (the bank name, the German bank code, a tax type other than `VAT`...) stays in the extensions and is reported as lost (with `Strict`).

### Validation of ZUGFeRD 1.0

ZUGFeRD 1.0 predates EN 16931 and CII D16B. The EN 16931, Factur-X and national rules were written for invoices that follow them, and would raise false findings on a valid ZUGFeRD 1.0 invoice. `validate` therefore applies only a minimal structural check, in the `Schema` set:

- ZF1-01: a known ZUGFeRD 1.0 identifier;
- ZF1-02: readable values;
- ZF1-03: the data that identifies an invoice (number, type, date, seller, buyer, currency and total amount).

Warning ZF1-04, raised whatever the rule sets, says that a ZUGFeRD 1.0 invoice is not an EN 16931 invoice. The German BMF accepts ZUGFeRD as an e-invoice only from version 2.0.1, and the French reform requires a format that conforms to EN 16931.

## E-reporting reports (France)

The French reform asks the companies to report to the tax administration, through their approved platform, the transactions that are not e-invoiced in France and the payments of services whose VAT is due on payment: the flux 10 of the external specifications. Package `ereporting` reads and writes these reports, in the model `ereporting.Report`, which follows the XSD of the flux 10 of France_RFE 1.4.0.04 field by field (business terms TT-* and TG-* in its comments):

```go
rep, err := ereporting.Parse(xml)                  // an *ereporting.IssuesError lists what could not be read
rep, issues := ereporting.ParseTree(root)          // from an already parsed tree
out, err := ereporting.Marshal(rep, &ereporting.MarshalOptions{Indent: true})
```

- A report (root `Report`, TB-0, in no namespace) holds the header of the transmission (`Document`, TB-1) and a report of the transactions (`Transactions`, TB-2: the invoices of the international sales and purchases, flux 10.1, and the daily totals of the other transactions, such as the sales to consumers, flux 10.3) or of the payments (`Payments`, TB-3: flux 10.2 and 10.4).
- Dates are read in the format AAAAMMJJ into `invoice.Date`, the time of the transmission (TT-3) in the format AAAAMMJJHHMMSS, in UTC, amounts, rates and quantities as `invoice.Decimal`, which keeps their decimals.
- A value that cannot be read, or an element or attribute that the schemas do not define, is an `Issue` with its path and line; the rest of the report is still read. `Marshal` writes the report in the order of the schemas, the required elements always (empty when the model has no value), so a report read and written again keeps all its content.
- The package builds no report from invoices: the correspondence schematrons BR-FR-MAP, which define the data of the flux 10.1 drawn from an invoice, are not published yet. Sending the report is the job of the approved platform.
- `zerechnung json` prints a report as JSON, with what could not be read on standard error.

`validate.XML` and `zerechnung validate` check a report against the XSD of the flux 10 and the 150 rules of the PPF of the schematron `Flux10.sch` (see [[Validating invoices|Validating-invoices#e-reporting-reports-france]]).

## CDAR statuses (France)

In the French reform, the approved platforms exchange the statuses of the life cycle of each invoice (Déposée, Reçue, Rejetée, Refusée, Encaissée…) and send them to the PPF, as UN/CEFACT CDAR D22B messages that France_RFE 1.4.0.04 specifies. The `cdar` package reads and writes them, and builds the first status that the platform of the seller emits:

```go
msg, err := cdar.Parse(xml) // *cdar.IssuesError when a value cannot be read: the rest is read
st := msg.Acknowledgements[0].Invoices[0]
fmt.Println(st.InvoiceID, st.Code, cdar.Label(st.Code)) // F202500005 210 Refusée
for _, d := range st.Details {
	fmt.Println(d.ReasonCode, d.Reason) // TX_TVA_ERR ...
}

status, err := cdar.Deposited(inv, &cdar.BuildOptions{Platform: platform}) // 200 Déposée
report := validate.XML(invoiceXML, &validate.Options{Platform: true})      // as an approved platform
status, err = cdar.Rejected(inv, report, &cdar.BuildOptions{PPF: true})    // 213 Rejetée, for the PPF alone
out, err := cdar.Marshal(status, &cdar.MarshalOptions{Indent: true})
```

- A `cdar.Message` holds the context (business process MDT-2, profile MDT-3), the identification and date of the message, its sender, issuer and recipients, and the statuses: the phase (305 transmission, 23 processing), and for each referenced invoice its number, type and date, the status code and label, the seller, and the details (reason, requested action, notes, and the collected amounts that the status 212 Encaissée carries). The fields name the data of the specifications (MDT-*).
- Reading is as tolerant as for invoices: any namespace prefix, elements in any order, values trimmed; a value that cannot be read, or an element the model does not hold, is an issue with its path and line, and the rest is read. `cdar.Parse` fails only on XML that is not well-formed or a root that is not a CDAR message (`cdar.ErrNotCDAR`). `cdar.Marshal` writes in the order of the schema, and `Parse` reads back what it writes.
- `cdar.Deposited` (200 Déposée) and `cdar.Rejected` (213 Rejetée, one detail per error of the validation report, with the rule and its message, whose reason `cdar.RejectReason` finds: `MONTANTTOTAL_ERR` for the totals, `CALCUL_ERR` for the VAT breakdown, `ADR_ERR` for the electronic addresses, `REJ_CONT_B2G` for Chorus Pro, `REJ_SEMAN` otherwise) build the status from the invoice, sent to the seller and the PPF, or to the PPF alone with `BuildOptions.PPF` (profile `einvoicingF2`); `ToBuyer` adds the buyer to the recipients. The messages built pass the CDAR D22B schema and the BR-FR-CDV rules.
- `zerechnung json` reads a CDAR status too, and prints the message.

The transmission of the statuses (the network of the platforms, the directory, the flows to the PPF) is outside the package. An approved platform validates the invoice with `validate.Options.Platform` before it builds the status 213 (see [[Validating invoices|Validating-invoices#france-approved-platform-mode]]). See [[Validating invoices|Validating-invoices#cdar-statuses-france]] for the checks of the statuses.

## ATCUD and QR code (Portugal)

Every Portuguese invoice carries an ATCUD (the validation code of the series, a hyphen and the sequential number) and a QR code, set by Portaria 195/2020 and the technical specifications of the AT (version 1.1). The `atcud` package reads and builds both, and the `qrcode` package draws the symbol.

```go
code, err := atcud.ParseCode("CSDF7T5H-0035")   // atcud.Code{ValidationCode, Number}
qr, err := atcud.Build(inv, &atcud.Data{ /* series code, signature, certificate number, SAF-T type and status, fiscal space */ })
fmt.Println(qr.String())                         // fields A to S, separated by *
qr, err = atcud.Parse(content)                   // read a QR code content
err = qr.Check()                                 // one *atcud.FieldError per faulty field
sym, err := qr.Symbol()                          // level M, byte mode, version 9 at least
png, err := sym.PNG(400, nil)
```

- Without `Hash` or `Certificate` in `Data`, `Build` reads the structured notes of the CIUS-PT (`#HASHCODE@ATCERTIFIEDPROGRAM#`, `#NUMBER@ATCERTIFIEDPROGRAM#`); field P comes from the notes `#WITHHOLDINGTAXAMOUNT@…#`. `atcud.HashChars` extracts characters 1, 11, 21 and 31 of the signature.
- `Build` fills one fiscal space and reads VAT category S as the standard rate, like the CIUS-PT. The stamp duty (M) and the other fiscal spaces are set by hand.
- `qrcode.Encode` is reusable: `Symbol` gives `Version`, `Size`, `Level` and `Module(x, y)`, and `Render{Scale, QuietZone, Overlay}` draws rectangles over the symbol.
- `Parse` rejects the AT examples 6 and 7 as published, which put a space after the colon of fields G and H, forbidden by the specification.
- Putting the symbol on the document (30 × 30 mm at least, ATCUD just above it) is left to the invoicing software of the caller; the PDF of the HTTP server does not do it. Signing the documents, software certification, e-fatura and SAF-T (PT) are out of scope.

## Swiss QR Code (Switzerland)

The QR-bill is the payment part of the invoices of Switzerland and Liechtenstein. Its Swiss QR Code holds, line by line, the account, the creditor, the amount, the ultimate debtor, the reference and the billing information, as the Swiss Implementation Guidelines QR-bill of SIX define them: version 2.4, in force from 14 November 2026, and version 2.3, valid until November 2027. The `qrbill` package reads, checks and builds the content, and draws the symbol with its Swiss cross.

```go
bill, err := qrbill.Parse(content, qrbill.Guidelines24) // or qrbill.Guidelines23
var fe *qrbill.FieldError
if errors.As(err, &fe) {
	fmt.Println(fe.Line, fe.Element) // the line (1 to 34) and its element in table 8: 28 Tp
}
info, err := qrbill.ParseS1(bill.BillInformation) // invoice number and date, UID, VAT rates, conditions

ref, err := qrbill.NewQRReference("2026123")                 // 26 digits and their check digit, for a QR-IBAN
bill, err = qrbill.Build(inv, &qrbill.Data{Reference: ref}) // or a Creditor Reference (RF…) with an IBAN
fmt.Println(bill.String())                                  // the content, lines separated by LF
sym, err := bill.Symbol()                                   // level M, byte mode, version 25 at most
err = sym.SVG(w, qrbill.Render(sym, 4))                     // with the Swiss cross; 46 × 46 mm on the page
```

- `Parse` reports every line that breaks the guidelines, joined in its error. The errors in the billing information and the alternative procedures (lines 32 to 34), for which a bank must not refuse a QR-bill, are told apart by `FieldError.Additional`. A content that `Parse` accepts is the one that `String` writes back, CR + LF turned into LF.
- `Build` takes the account from the payment instructions (BT-84: a QR-IBAN with a QR reference, another IBAN otherwise), the creditor from the payee or the seller, the amount due (BT-115) and the currency (CHF or EUR), the buyer as ultimate debtor when its address is complete, the reference and the message from the remittance information (BT-83) or `Data`, and the billing information S1 from the invoice. An invoice with nothing to pay makes a notification ("DO NOT USE FOR PAYMENT", amount 0.00). `Build` does not invent the reference: a QR-IBAN needs one.
- The address line of EN 16931 goes into the street, with the building number left empty, which the guidelines tolerate; set `BuildingNumber` in the result to split them.
- `Parse` rejects example 4 of Annex A as printed: its Creditor Reference `RF720191230100405JSH0438` has wrong check digits, ISO 11649 gives `RF24…`.
- The layout of the payment part and the receipt (210 × 105 mm, headings in the language of the invoice, perforation: Style Guide QR-bill 1.1) is left to the software of the caller; the PDF of the HTTP server does not draw it. eBill and the payment orders to the banks are out of scope.

## VERI\*FACTU billing records and QR code (Spain)

From 2027, the invoicing software of Spanish companies (Real Decreto 1007/2023) writes a billing record for every invoice it issues (`Alta`) or cancels (`Anulacion`), chains each record to the previous one by its SHA-256 hash and prints a QR code on the invoice, whose URL lets the buyer check it with the AEAT (Orden HAC/1177/2024). The `verifactu` package writes, reads and checks the records of the designs of the AEAT (`SuministroInformacion.xsd` and `SuministroLR.xsd`, version 1.0), computes and checks their hashes, and builds and checks the QR code ([PR #180](https://github.com/ritoon/zerechnung/pull/180)).

```go
a := &verifactu.Alta{ID: verifactu.InvoiceID{Issuer: "89890001K", Number: "12345678/G33", Date: invoice.NewDate(2024, 1, 1)},
	Type: "F1", TaxTotal: invoice.MustDecimal("12.35"), Total: invoice.MustDecimal("123.45") /* ... */}
err := verifactu.Seal(last, a)        // links the record to the last one of the system and computes its hash
err = a.Check()                       // the values the schema of the AEAT refuses
doc, err := verifactu.Marshal(a, nil) // or MarshalBatch, RegFactuSistemaFacturacion
sym, err := a.QR().Symbol()           // level M; 30 to 40 mm wide, under verifactu.Heading and above verifactu.Legend

// On reception: the hash of each record, the links of the chain, the order of the records.
batch, err := verifactu.ParseBatch(data)
err = verifactu.Verify(batch.Records...)
q, err := verifactu.ParseQR(url) // each parameter that breaks the specification, with the error code of the AEAT
```

- The hash follows the specification of the AEAT of 27 August 2024 (version 0.1.2), whose three examples are reproduced by the tests; the QR code follows that of 10 December 2025 (version 0.5.0): URLs of the test and production environments, services `ValidarQR` and `ValidarQRNoVerifactu` (`QR.NoVeriFactu`), parameters encoded as `java.net.URLEncoder` does.
- `ParseRecord` and `ParseBatch` keep the text of the amounts and of the time of generation as written, so that `Verify` computes the hash of a received record on what its system hashed.
- Placing the symbol on the invoice, with the texts `Heading` and `Legend` (or `ShortLegend`), is left to the invoicing software. The package does not fill a record from an `invoice.Invoice`, does not send the records to the AEAT, does not sign them (the XAdES signature of the systems that are not VERI\*FACTU, article 14 of the Orden) and does not keep the register of events. TicketBAI is the `ticketbai` package ([below](#ticketbai-files-identifier-and-qr-code-basque-country)), and the UBL invoices of the public solution of the AEAT are read and written by `ubl` ([above](#the-spanish-terms-of-the-public-solution-of-the-aeat-bt-es-bg-es)), their QR code being the one of `verifactu.QR`; the SII is out of scope.

## TicketBAI files, identifier and QR code (Basque Country)

In the three historical territories of the Basque Country (Álava, Bizkaia and Gipuzkoa), the invoicing software generates a file for every invoice before issuing it (`Invoice`, the alta file) or cancelling it (`Cancellation`), chains it to the file of the previous invoice, signs it in XAdES-EPES under the policy of the territory, and prints on the invoice the TicketBAI identifier and a QR code that lead to the service of the provincial council. The `ticketbai` package writes, reads and checks the files of the schemas 1.2.2, the same in the three territories, chains and signs them, verifies their signatures, and builds and checks the identifier and the QR code; `Territory` (`ticketbai.Araba`, `Bizkaia`, `Gipuzkoa`) holds what differs between them ([PR #185](https://github.com/ritoon/zerechnung/pull/185)).

```go
err := inv.Chain(prev)                // links the file to the previous invoice: series, number, date, first 100 characters of its signature
err = inv.Check()                     // the values the schemas refuse
doc, err := ticketbai.Marshal(inv, nil)
signed, err := ticketbai.Sign(doc, &ticketbai.SignOptions{Territory: ticketbai.Gipuzkoa, Signer: key, Chain: certs})
f, err := ticketbai.Parse(signed)     // *ticketbai.Invoice or *ticketbai.Cancellation, with the value of its signature
id, err := f.(*ticketbai.Invoice).Identifier()      // TBAI-<NIF>-<date>-<13 characters of the signature>-<CRC-8>
qr, err := f.(*ticketbai.Invoice).QR(ticketbai.Gipuzkoa)
sym, err := qr.Symbol()               // level M, 30 to 40 mm wide, under the identifier

// On reception: the signature, the policy of the territory, the chain, the identifier and the QR code.
s, err := ticketbai.ReadSignature(signed)
err = s.Check(ticketbai.Gipuzkoa)
err = ticketbai.VerifyChain(invoices...)
id, err = ticketbai.ParseIdentifier(text)
q, err := ticketbai.ParseQR(url)      // the URL of the territory, the identifier and the CRC-8
```

- `Parse` reports the unreadable values and the elements and attributes the schemas do not define, and `Marshal` writes both branches of a choice when both are filled, so that nothing is lost silently. `Check` applies the code lists, lengths, amounts, forms of the NIF, dates and times and numbers of occurrences of the schemas by hand: neither the validations of the territories between the values (the total against the breakdown, the address of the recipient that Gipuzkoa requires) nor the control character of the NIF are checked.
- `Sign` writes an enveloped XAdES-EPES signature with RSA, RSA-PSS or ECDSA, under the current policy of the territory (Álava, its policy of 2022, whose earlier digest it also accepts; Bizkaia, version 1.2 of its specifications, Orden Foral 601/2025; Gipuzkoa, version 1.2 of 19 February 2026). Álava only admits RSA keys of more than 1,024 bits. `ReadSignature` verifies a signature and describes it, territory included; trust in its certificate and revocation are left to the caller.
- `CRC8` computes the check digits of the identifier and of the QR code (annex V of the orders of the territories: polynomial 0x07). The QR code is the URL of the territory, in production or test (`Territory.URL`), and `QR.Symbol` encodes it at level M; the decoders gozxing and piglig read it back (`conformance/qr`).
- The six official examples of Álava and Gipuzkoa (`FX_TBAI`) are read, checked and written back identical, the value of the signature excepted. The signatures of the examples of Álava verify; those of the examples of Gipuzkoa, indented and edited after signing, do not, and are read and checked only. The schemas of Bizkaia, identical, are on batuz.eus, which refuses automated downloads.
- The package does not send the files to the provincial councils (the web services of Álava and Gipuzkoa, the LROE of Bizkaia, which wraps the files) and does not fill a file from an `invoice.Invoice`.

## QR codes of the KSeF (Poland)

The visualization of an invoice of the KSeF, a PDF or a print, carries QR codes whose addresses lead to the verification service of the KSeF, as the documentation of the ministry describes them (`kody-qr.md` of CIRFMF/ksef-docs). The code I lets anyone check that the invoice is in the KSeF and unchanged, and download it; an invoice issued offline also carries the code II, which lets anyone check that the issuer holds a KSeF certificate. The `ksef` package builds, reads and checks both ([PR #197](https://github.com/ritoon/zerechnung/pull/197)):

```go
q, err := ksef.NewInvoiceQR(xml)  // code I: NIP of the seller, issue date P_1, SHA-256 of the file as sent
fmt.Println(q.String())           // https://qr.ksef.mf.gov.pl/invoice/{NIP}/{DD-MM-YYYY}/{hash}
err = q.Verify(xml)               // same hash, NIP and date as the file
sym, err := q.Symbol()            // level M; print the KSeF number, or ksef.LabelOffline, under it
err = sym.SVG(w, nil)             // or sym.PNG

c := q.CertificateQR(ksef.ContextNIP, nip, cert) // code II of an invoice issued offline
err = c.Sign(key)                 // RSASSA-PSS or ECDSA P-256, by the key of the KSeF certificate
err = c.Verify(cert)

q, err = ksef.ParseInvoiceQR(address)     // *ksef.QRError names each field that is wrong
c2, err := ksef.ParseCertificateQR(address)
```

- Set `Env` on a code for the demo or test environment of the KSeF; a parsed address keeps its environment.
- `NewInvoiceQR` refuses a VAT RR invoice FA_RR(1): the documentation describes the code I with the issue date `P_1` of FA(3) only, which FA_RR(1) does not have.
- What only the KSeF knows is not checked: that the invoice was received, that the certificate is a valid KSeF certificate and that its holder may issue in the context. Placing the symbols on the visualization is left to the software of the caller.
