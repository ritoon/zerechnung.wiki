How to run ZeRechnung's tests, from the quick local run to the full conformance suite against the official artefacts.

## Quick run

```bash
go test ./...
```

The base tests need nothing but the repository. CI ([ci.yml](https://github.com/ritoon/zerechnung/blob/main/.github/workflows/ci.yml)) runs them with `-race` on Go 1.24 and on the latest Go release, after `gofmt` and `go vet`.

## Cost budgets

Times vary from one run to the next; allocations do not. Two kinds of tests fail when a change makes the package costlier:

- `TestAllocs` bounds the allocations of `Extract`, `Check` (full and `PDFABasic`), `Checker.Check` and `ReadAndCheck` on `testdata/EN16931_Einfach.pdf`, of `cii.Parse`, and of `validate.XML` and `validate.Parse` on the CII and UBL invoices of `testdata`, with `testing.AllocsPerRun`. The budgets leave about 15 % above the most measured with the two versions of Go of the CI. The race detector allocates on its own: these tests skip under `-race`, and CI runs them in a step of their own, `go test -run Allocs ./...`.
- `internal/initcost` builds a small program per package (`cii`, `ubl`, `validate`, `zerechnung`), runs it with `GODEBUG=inittrace=1`, and fails when importing the package allocates more than its budget: 100 KiB for `cii` and `ubl`, 300 KiB for `validate` and `zerechnung`, counting the packages of the module only. The tables of the schemas and rule sets are built at their first use, not at import.

A change that goes beyond a budget is measured, and the budget raised only when the cost is justified.

## Fuzzing

The fuzz targets (PDF reader, Flate codec, XML reader, BT-24 lookup in the attachment) run in CI on their seed corpus only, like any test. Fuzzing itself takes too long for CI and is started by hand:

```bash
go test -run '^$' -fuzz '^FuzzOpen$' -fuzztime 30s ./internal/pdf
```

The same goes for `FuzzInflate` and `FuzzDeflate` in `internal/pdf`, `FuzzParse` in `internal/xmltree`, and `FuzzSpecificationID` at the root.

## Tests against the official artefacts

More tests turn on when the official artefacts are available. CI already runs those for the Dutch rules (`FX_NL`, `FX_NL_TESTS`), whose artefacts `conformance/fetch-nl.sh` downloads in a few seconds.

The [Conformance](https://github.com/ritoon/zerechnung/blob/main/.github/workflows/conformance.yml) workflow fetches all of them at pinned versions (a commit for repositories, a SHA-256 for files) and runs them on every pull request. It fails if any of them is skipped.

Locally, this command fetches the same artefacts and sets the variables (see [conformance/README.md](https://github.com/ritoon/zerechnung/blob/main/conformance/README.md), in French):

```bash
eval "$(conformance/fetch.sh)"
```

| Variable | Content | Tests |
|---|---|---|
| `FX_CORPUS` | Clone of [ZUGFeRD/corpus](https://github.com/ZUGFeRD/corpus) | Extraction and check of the corpus PDFs; reading, round trip, UBL 2.1 schema and validation of the UBL invoices in `XML-Rechnung/UBL` |
| `FX_CORPUS_XML` | XML extracted from the corpus | Reading, validation and read-then-write round trip: with no loss reported, the whole tree of the original document must be found in the rewritten XML, in its profile and in EXTENDED. A ZUGFeRD 1.0 XML (extracted from a PDF of `ZUGFeRDv1`) is compared with its CII D16B view |
| `FX_XSD` | Factur-X 1.09.2 XSD, one folder per profile (`MINIMUM`, `BASICWL`, `BASIC`, `EN16931`, `EXTENDED`) | The XML written by `cii.Marshal` is checked against the original XSDs |
| `FX_XSD_DIR` | Factur-X 1.09.2 XSD: FeRD ZUGFeRD 2.5.2 package (BASIC, EN 16931, EXTENDED) and FNFE-MPE 1.09 package (MINIMUM, BASIC WL, unchanged by corrigendum 1.09.2) | The regenerated schema tables are identical to those in the repository |
| `FX_KOSIT` | Clone of [itplr-kosit/xrechnung-testsuite](https://github.com/itplr-kosit/xrechnung-testsuite) | Every CII and UBL invoice of the KoSIT test suite passes the BR-DE rules; its CII invoices respect the CII D16B schema; its UBL invoices are also read, written back, checked against the UBL 2.1 schema and validated with no errors |
| `FX_KOSIT_CONF` | Archive of the [KoSIT validator configuration](https://github.com/itplr-kosit/validator-configuration-xrechnung/releases/tag/v2026-08-31) for XRechnung 3.0.2, release 2026-08-31 | The regenerated CII D16B schema tables are identical to those in the repository (`go generate -run D16B` in `internal/schema` downloads the archive and checks its SHA-256 and that of each XSD) |
| `FX_FNFE` | Clone of [fnfempe/France_RFE](https://github.com/fnfempe/France_RFE), tag v1.4.0.04 | The CII and Factur-X examples (`Z.example/TEST`) respect the schema of their profile and the CII D22B schema; checked as EXTENDED-CTC-FR, they break no syntax rule of its schematron; the 10 EXTENDED-CTC-FR examples (5 CII, 5 UBL) raise no error and no warning; the D22B tables (compiled for tests only) and the two `ctcfr_gen.go` catalogues (`go generate` in `internal/rules/en16931` and `internal/rules/ubl` downloads the schematron and checks its SHA-256) are identical to those in the repository. The 59 CDAR statuses (`Z.example/TEST/CDAR`) respect the CDAR D22B schema, raise no BR-FR-CDV rule and read back identical once written by `cdar.Marshal`; the CDAR tables (`cdar_tables_gen.go`) and the BR-FR-CDV catalogue (`internal/rules/cdv/rules_gen.go`) are identical to those in the repository. The rules regenerated from `Flux10.sch` are identical to `internal/rules/flux10/rules_gen.go` |
| `FX_PEPPOL` | Clone of [OpenPEPPOL/peppol-bis-invoice-3](https://github.com/OpenPEPPOL/peppol-bis-invoice-3), release 3.1.0 (commit `7f776f3` of branch `2026-Q4-QA2`, not tagged yet) | The 360 CII unit tests (`rules/unit-CII-*`) and the 715 UBL unit tests (`rules/unit-UBL-*`) give the result the schematron expects, and each cardinality rule fails on a document reduced to its context; the official examples (`rules/examples`, `rules/snippets`) pass validation with no errors |
| `FX_PEPPOL_SB` | Folder with the Peppol BIS Self-Billing 3.1.0 schematron of 23/11/2026 (`PEPPOL-EN16931-UBL-SB.sch`) and its 9 official examples (`BIS-SelfBilling-Examples.zip`), the copies of docs.peppol.eu kept by [phax/phive-rules](https://github.com/phax/phive-rules) at commit `c1d9510` (files 2026-11), byte for byte those of branch `selfbilling-2026-Q4-QA2` of OpenPEPPOL, since docs.peppol.eu publishes them under unversioned names | The assertions of the schematron are those of the Self-Billing catalogue, in the same order, with the same flags and messages (`TestOfficialSelfBilling` in `internal/rules/peppol`); the examples are read as `PEPPOL-SELF-BILLING` and pass the default validation with no errors (`TestPeppolSelfBillingExamples` in `validate`) |
| `FX_NL` | Clone of [peppolautoriteit-nl/validation](https://github.com/peppolautoriteit-nl/validation), release 2026-05-21 | Each assertion of the NLCIUS (CII), SI-UBL 2.0 and G-account (UBL) patterns appears in the catalogue of its syntax with its severity and message, except those that never fire |
| `FX_NL_TESTS` | `simplerinvoicing` folder of the test files of [phax/phive-rules](https://github.com/phax/phive-rules) | The SI-UBL 2.0.3.2, NLCIUS-CII 1.0.3 and G-account 1.0 files raise the BR-NL or BR-GA rule their name gives, with its severity; those that break none pass the full validation with no errors |
| `FX_UBL_ZIP` | OASIS package [UBL-2.1.zip](https://docs.oasis-open.org/ubl/os-UBL-2.1/UBL-2.1.zip) | The regenerated UBL schema tables are identical to those in the repository (`go generate -run -ubl` in `internal/schema` downloads the package and checks its SHA-256) |
| `FX_VERAPDF` | `PDF_A-2b` and `PDF_A-3b` folders of [veraPDF/veraPDF-corpus](https://github.com/veraPDF/veraPDF-corpus) | No valid file raises a PDF/A error, each invalid file raises a rule of its clause, except the files listed with their reason |
| `FX_FACTURX_SCH` | Factur-X 1.09.2 schematrons of BASIC, EN 16931 and EXTENDED and their code lists (`FACTUR-X_<profile>.sch` and `FACTUR-X_<profile>_codedb.xml`) | The regenerated code list assertions (`codedb_gen.go`) are identical to those in the repository (`go generate` in `internal/rules/facturx` downloads the files and checks their SHA-256) |
| `FX_FATTURAPA` | The six FatturaPA 1.2 examples of [fatturapa.gov.it](https://www.fatturapa.gov.it/it/norme-e-regole/documentazione-fattura-elettronica/formato-fatturapa/) (`IT01234567890_FPA01.xml` to `FPA03`, `FPR01` to `FPR03`), whose terms of use forbid copying them into the repository | Each invoice is read with no issue nor extension, written back with no loss, and read again as the same invoice; FPR02 breaks the FatturaPA schema (misplaced `ContattiTrasmittente`), the others respect it |
| `FX_FATTURAPA_XSD` | The FatturaPA XML schemas 1.2.4 and 1.2.3 of [fatturapa.gov.it](https://www.fatturapa.gov.it/it/norme-e-regole/documentazione-fattura-elettronica/formato-fatturapa/) and the W3C [xmldsig schema](https://www.w3.org/TR/2002/REC-xmldsig-core-20020212/xmldsig-core-schema.xsd) they import; needs `xmllint` (libxml2-utils) | The regenerated FatturaPA schema tables are identical to those in the repository (`go generate -run -fatturapa` in `internal/schema` downloads the XSD and checks its SHA-256); the XSD 1.2.3 gives the same tables but for the tax regime RF21; xmllint accepts and rejects the same documents as the package: the test documents, 24 mutations and the official examples |
| `FX_FACTURAE_XSD` | The Facturae XML schemas 3.2, 3.2.1 and 3.2.2 of [facturae.gob.es](https://www.facturae.gob.es/) (`Facturaev3_2.xml`, `Facturaev3_2_1.xml`, `Facturaev3_2_2.xml`) | The regenerated Facturae schema tables are identical to those in the repository (`go generate -run -facturae` in `internal/schema` downloads the schemas and checks their SHA-256) |
| `FX_EBINTERFACE` | The `schemas` folder of [austriapro/ebinterface-standards](https://github.com/austriapro/ebinterface-standards) at commit `f7e4e4e`: the ebInterface XML schemas 4.3, 5.0, 6.0 and 6.1 and their 12 official examples, not copied into the repository as it states no licence | The regenerated ebInterface schema tables are identical to those in the repository (`TestUpToDateEbInterface` in `internal/schema/gen`, which checks the SHA-256 of each schema); every example reads without issue, the two marked invalid break the schema and only them, and `Marshal` writes a valid 6.1 document that reads back to the same document (`TestOfficialSamples` in `ebinterface`) |
| `FX_FINVOICE` | Folder of the Finvoice XML schemas 3.0 and 2.01 of [Finanssiala](https://www.finanssiala.fi/en/topics/finvoice-standard/) and of two archives of official examples: the seven 2.01 invoices of Finanssiala (`Mallilaskut.zip`) and the seven 3.0 electricity invoices of the application guide of Energiateollisuus, whose licence is not stated, so they are not copied into the repository | The regenerated Finvoice schema tables are identical to those in the repository (`TestUpToDateFinvoice` in `internal/schema/gen`, which checks the SHA-256 of each schema); each of the 14 examples is valid with only the FV-02 warning, reads with no loss but what the model does not carry, and `Marshal` writes a valid 3.0 document that a second `Marshal` writes again identically (`TestOfficialSamples` in `finvoice`) |
| `FX_TEAPPSXML` | Folder of the TEAPPSXML 3.0 XML schema of the invoices of [Tieto](https://www.tieto.com/en/campaign/2026/teappsxml/) (`teappsxmlv30_schema_invoices.xsd`, of 26 March 2018, updated 30 September 2019), at a verified SHA-256; it bears the copyright of Tieto without a licence, so it is not copied into the repository | The regenerated TEAPPSXML schema tables are identical to those in the repository (`TestUpToDateTEAPPSXML` in `internal/schema/gen`, which checks the SHA-256 of the schema) |
| `FX_EARVE` | Folder of the e-arve XML schema 1.2.EN of [ITL](https://www.itl.ee/en/estonian-ict-cluster/real-time-economy/e-invoice-specification) (`e-invoice_ver1.2.EN.xsd`, 28 August 2018) and of the archive of its official examples of version 1.2 (`EE_einvoice_1.2.zip`: all fields, mandatory fields), not copied into the repository as ITL states no licence | The regenerated e-arve schema tables are identical to those in the repository (`TestUpToDateEArve` in `internal/schema/gen`, which checks the SHA-256 of the schema); both examples are valid against the schema 1.2.EN (`TestEArveOfficialSamples` in `internal/schema`), read without issue nor unexpected loss, and `Marshal` writes a 1.2.EN file that is valid, but for their e-mail addresses `@`, and that reads back to the same file (`TestOfficialSamples` in `earve`) |
| `FX_ONLINESZAMLA_XSD` | Folder of the XML schemas of the invoice data of Online Számla 3.0 of the NAV, at verified SHA-256: `invoiceData.xsd` and `invoiceBase.xsd` of [nav-gov-hu/Online-Invoice](https://github.com/nav-gov-hu/Online-Invoice) at commit `cc7a775`, `common.xsd` of [nav-gov-hu/Common](https://github.com/nav-gov-hu/Common), tag `Common-1.0.RC3` (MIT licence) | The regenerated Online Számla schema tables are identical to those in the repository (`TestUpToDateOnlineSzamla` in `internal/schema/gen`); the schema check gives the verdicts of xmllint, which must then be installed, on the examples of `onlineszamla/testdata` and their mutations (`TestOnlineSzamlaXmllint` in `internal/schema`) |
| `FX_ONLINESZAMLA` | The folder `sample/Data sample` of [nav-gov-hu/Online-Invoice](https://github.com/nav-gov-hu/Online-Invoice) at commit `cc7a775` (MIT licence): 30 documents of invoice data, invoices, modifications and a document that modifies several invoices, 7 of which are copied into `onlineszamla/testdata` | Every example is valid, reads without issue and is written back without loss into valid invoice data that read back to the same invoices (`TestOfficialSamples` in `onlineszamla`) |
| `FX_PT` | The archive of the CIUS-PT 2.1.1 examples of [eSPap](https://www.espap.gov.pt/spfin/normas/Paginas/normas.aspx) (document 254), whose terms of use are not stated, so they are not copied into the repository | The 15 examples are read with the CIUS-PT profile and validated with no finding but the PT-NIF-02 warnings on their invented NIFs (`TestCIUSPTExamples` in `validate`) |
| `FX_PT_SCH` | The archive of the CIUS-PT 2.1.1 schematron of [eSPap](https://www.espap.gov.pt/spfin/normas/Paginas/normas.aspx) (document 267) | The regenerated `rules_gen.go` of `internal/rules/pt` is identical to the one in the repository (`TestUpToDate` in `internal/rules/pt/gen`) |
| `FX_RO` | The three archives of CIUS-RO examples of ANAF (UBL, CII, invoice and credit note), as kept by [phax/phive-rules](https://github.com/phax/phive-rules/tree/master/phive-rules-cius-ro), since mfinante.gov.ro refuses automated downloads | Each of the 13 UBL and 10 CII examples raises exactly the expected CIUS-RO rules (BR-RO-001 for their version 1.0.0, and BR-RO-030, 110, 111, 120, 170 or 211 where their data break them) (`TestCIUSROExamples` in `validate`) |
| `FX_RO_SCH` | The archive of the CIUS-RO 1.0.9 validation artefacts of ANAF (`ro16931-ubl-1.0.9.zip`), from the same copy | The regenerated `rules_gen.go` of `internal/rules/ro` is identical to the one in the repository (`TestUpToDate` in `internal/rules/ro/gen`) |
| `FX_HR` | The archive of the CIUS-HR examples of the [Porezna uprava](https://porezna.gov.hr/fiskalizacija/bezgotovinski-racuni/eracun) (document 158, `Primjeri eRacuna.zip`: 18 invoices and 2 credit notes), whose terms of use are not stated, so they are not copied into the repository | The 20 examples are read with the CIUS-HR profile and raise exactly the expected Croatian rules: HR-BR-40 and HR-BR-9, HR-BR-53 for 19 of them, HR-BR-25 for the leasing invoice, and the HR-OIB-01 warning (`TestCIUSHRExamples` in `validate`) |
| `FX_HR_SCH` | The archive of the CIUS-HR schematron 1.0.0 of the Porezna uprava (document 197, `HRUBLSchematron_13032026-2.zip`) | The regenerated `rules_gen.go` of `internal/rules/hr` is identical to the one in the repository (`TestUpToDate` in `internal/rules/hr/gen`) |
| `FX_HR_XSD` | The archive of the UBL 2.1 schemas of the Porezna uprava with the Croatian extension (document 198, `UBL2.1 eRačun.zip`) | With `FX_UBL_ZIP`, the regenerated UBL schema tables, which include the schema of the extension `HRExtensionAggregateComponents-1`, are identical to those in the repository (`TestUpToDateUBL` in `internal/schema/gen`) |
| `FX_DK` | The archive of the OIOUBL 2.1 schematron 1.17.2 of Erhvervsstyrelsen (`OIOUBL_Schematron_2026-05-01_v1.17.2.ec0bcd89.zip`, repository [openebusiness/common](https://git.erst.dk/openebusiness/common/-/tree/master/released/oioubl) of git.erst.dk at commit `43bc563`), with its compiled XSLT stylesheets and its examples (`Eksempelfiler`), whose terms of use are not stated, so they are not copied into the repository | The regenerated `rules_gen.go` of `internal/rules/dk` is identical to the one in the repository (`TestUpToDate` in `internal/rules/dk/gen`); the 5 examples of invoices and credit notes raise no rule of the schematron (`TestExamples` in `internal/rules/dk`) nor of the UBL 2.1 schema (`TestOIOUBLExamples` in `validate`), and are read by `ubl.Parse` without unexpected loss, with a VAT amount (BT-110) that is the sum of the VAT breakdown (`TestOIOUBLExamples` in `ubl`) |
| `FX_TBAI` | Folder of three archives of the TicketBAI schemas 1.2.2, whose terms of use are not stated, so they are not copied into the repository: the schemas and examples of Gipuzkoa (an invoice, the next one and a cancellation), the examples of Álava (signed files of an invoice, a corrective invoice and a cancellation, under the policy of January 2022) and the schemas of Álava. The schemas of Bizkaia, the same, are on batuz.eus, which refuses automated downloads | The six examples are read without issue, checked and written back as they read, the value of the signature excepted (`TestOfficialExamples` in `ticketbai`); the signatures of Álava verify and identify its policy, and those of Gipuzkoa, edited after signing, identify the policy of Gipuzkoa (`TestOfficialSignatures`); the code lists of the package are those of the enumerations of the four schemas of Álava and Gipuzkoa (`TestSchemaLists`) |

The results of these tests on the official corpora are summarised on [[Coverage and accuracy|Coverage-and-accuracy#measured-accuracy]].

## FatturaPA signature interoperability

The *FatturaPA signature interoperability* job of the Conformance workflow runs [conformance/signature.sh](https://github.com/ritoon/zerechnung/blob/main/conformance/signature.sh), which crosses the signatures of the `fatturapa` package with OpenSSL, xmlsec1 and EU DSS 6.5.1, both ways. It needs `openssl`, `xmlsec1`, Java 21 and Maven, which only this script uses: the package stays pure Go. Two variables drive the Go side:

| Variable | Tests |
|---|---|
| `FX_SIG_OUT` | `TestWriteInteropFiles` writes a test PKI generated at run time and the files `SignCAdES` and `SignXAdES` produce with RSA, RSA-PSS and ECDSA keys, for the other tools to verify; in package `facturae`, the same for the files `facturae.Sign` produces |
| `FX_SIG_FOREIGN` | `TestForeignSignatures` opens the files the other tools signed with `Unwrap`, and checks that `VerifySignature` raises only the rules expected of each tool; in package `facturae`, `facturae.VerifySignature` on the Facturae files xmlsec1 and DSS signed |

```bash
conformance/signature.sh
```

## Benchmarks

The benchmarks of the root package (`go test -run '^$' -bench .`) only need `testdata`, except `BenchmarkEmbed` and `BenchmarkEmbedClassic`: they read the host PDFs of [invoice-bench](https://github.com/ritoon/invoice-bench) from the folder `FX_BENCH_HOSTS` (`ecosystem/` in a clone of invoice-bench, after `./run.sh setup`), and are skipped without it. `BenchmarkEmbedSmall` embeds in `testdata/host.pdf` instead.

Some benchmarks follow one cost in particular:

| Benchmark | Package | What it measures |
|---|---|---|
| `BenchmarkChecker`, `BenchmarkCheckerAlternate` | root | `Checker.Check` on the same PDF, and on two PDFs in turn |
| `BenchmarkReadAndCheck`, `BenchmarkReadAndCheckBasic` | root | `Read` followed by `Check`, against `ReadAndCheck` |
| `BenchmarkReadAndValidate` | `validate` | `cii.Parse` followed by `validate.XML`, against `validate.Parse` |
| `BenchmarkXMLCII`, `BenchmarkXMLUBL`, `BenchmarkXMLXRechnung`, `BenchmarkXMLFacturae` | `validate` | `validate.XML` per syntax |
| `BenchmarkInflateData` | `internal/pdf` | the Flate decoder in MB/s per kind of data: font programs, invoice XML, content streams, object streams, and with `FX_VERAPDF` the font programs of the veraPDF corpus |
| `BenchmarkCommands` | `cmd/zerechnung` | the work of `validate`, `json` and `embed` on `testdata`, and with `FX_CORPUS` on the corpus: its CPU profile is `cmd/zerechnung/default.pgo` |

The `zerechnung` command is built with that profile (profile-guided optimization): `go build` and `go install` use it on their own. [CONTRIBUTING.md](https://github.com/ritoon/zerechnung/blob/main/CONTRIBUTING.md#profil-pgo-de-la-commande) explains how to regenerate it when the code changes a lot. The comparison with the other libraries lives in invoice-bench: see [[Benchmarks]] and [[Benchmarks autres langages|Benchmarks-autres-langages]].
