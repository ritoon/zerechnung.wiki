ZeRechnung's code is under the MIT license (see [LICENSE](https://github.com/ritoon/zerechnung/blob/main/LICENSE)).

## Official artefacts

The validation rules are rewritten in Go from the official artefacts, which are not included in the repository. The XSD schemas are compiled into Go tables. Rule identifiers and messages are kept as they are, so that reports match those of the reference validators.

| Artefact | Version | License |
|---|---|---|
| EN 16931 validation artefacts for CII and UBL (CEN TC 434, ConnectingEurope/eInvoicing-EN16931) | 1.3.17 | EUPL-1.2 |
| BR-FR schematron (FNFE-MPE, fnfempe/France_RFE) | 1.4.0.04 | EUPL-1.2 |
| EXTENDED-CTC-FR-CII and EXTENDED-CTC-FR-UBL schematrons (FNFE-MPE, fnfempe/France_RFE) | 1.4.0.04 | EUPL (derived from the EN 16931 schematron, notice at the top of the file); France_RFE repository under Apache-2.0 |
| XRechnung schematron (KoSIT) | 3.0.2 | Apache-2.0 |
| Factur-X XSD schemas (FNFE-MPE / FeRD): BASIC, EN 16931 and EXTENDED from ZUGFeRD 2.5.2, MINIMUM and BASIC WL from Factur-X 1.09 | 1.09.2 | Apache-2.0 |
| UN/CEFACT CII D16B XSD schemas (`resources/cii/16b/xsd` of the KoSIT validator configuration for XRechnung 3.0.2, release 2026-08-31) | D16B | Copyright UN/CEFACT, copying and distribution allowed (notice at the top of the files); KoSIT configuration under Apache-2.0 |
| UN/CEFACT CII D22B XSD schemas (`CII/1xsd-CII_D22B_uncoupled` of fnfempe/France_RFE), compiled for tests only | D22B | UN/CEFACT schemas, no notice in the files; France_RFE repository under Apache-2.0 |
| UBL 2.1 XSD schemas (OASIS, os-UBL-2.1, `xsdrt` schemas of Invoice and CreditNote) | 2.1 | Copyright OASIS Open, OASIS intellectual property rights policy |
| Factur-X MINIMUM and BASIC WL schematrons (FNFE-MPE / FeRD) | 1.09 | Apache-2.0 |
| Factur-X BASIC, EN 16931 and EXTENDED schematrons and their code lists (FeRD, ZUGFeRD 2.5.2), code list assertions | 1.09.2 | Apache-2.0 |
| EXTENDED validation XSLT (FeRD, ZUGFeRD 2.5.2) | 1.09.2 | Apache-2.0 |
| Peppol BIS Billing 3.0 schematrons, CII and UBL (OpenPEPPOL/peppol-bis-invoice-3) | 3.1.0 (commit `7f776f3`, branch `2026-Q4-QA2`) | no license published in the repository |
| Peppol BIS Self-Billing 3.0 schematron, UBL (`PEPPOL-EN16931-UBL-SB.sch`, the copy of docs.peppol.eu kept by phax/phive-rules) | 3.1.0 (2026-11) | no license published by OpenPEPPOL; phax/phive-rules under Apache-2.0 |
| NLCIUS-CII, SI-UBL 2.0 and G-account extension schematrons (Dutch Peppol authority, peppolautoriteit-nl/validation) | 1.0.3.13, 2.0.3.13 and 1.0.2.13 (release 2026-05-21) | MIT (repository); EUPL-1.2 according to the header of the CII schematron |
| CIUS-RO schematron of ANAF (validation artefacts `ro16931-ubl-1.0.9.zip` of the Romanian ministry of finance, as kept by phax/phive-rules), reproduced in `internal/rules/ro/rules_gen.go` | 1.0.9 (2024-06-05) | EUPL-1.2 according to the NOTICE of phax/phive-rules |
| CIUS-HR and EXT-HR 2025 schematron of the Porezna uprava (`HRUBLSchematron_13032026-2.zip`, document 197 of porezna.gov.hr), reproduced in `internal/rules/hr/rules_gen.go` | 1.0.0 (2026-03-13) | no license stated |
| XSD schema of the Croatian UBL extension `HRExtensionAggregateComponents-1` (package `UBL2.1 eRačun.zip` of the Porezna uprava, document 198), compiled into `internal/schema/ubl_tables_gen.go` | 2026-04-15 | no license stated |
| ebInterface XML schemas 4.3, 5.0, 6.0 and 6.1 (AUSTRIAPRO, [austriapro/ebinterface-standards](https://github.com/austriapro/ebinterface-standards)), compiled into `internal/schema/ebinterface_tables_gen.go`; the official examples are not copied | commit `f7e4e4e` (6.1 of 2022-06-25) | no license stated in the repository |
| Finvoice XML schemas 3.0 and 2.01 ([Finanssiala](https://www.finanssiala.fi/en/topics/finvoice-standard/), Finance Finland), compiled into `internal/schema/finvoice_tables_gen.go` and `finvoice201_tables_gen.go`; the official examples, of Finanssiala and of Energiateollisuus, are not copied | 3.0 modified 2020-12-17, 2.01 modified 2013-04-01 | "All materials on this page are freely usable" (Finanssiala); no licence stated for the examples of Energiateollisuus |
| TEAPPSXML 3.0 XML schema of the invoices ([Tieto](https://www.tieto.com/en/campaign/2026/teappsxml/), `teappsxmlv30_schema_invoices.xsd`), compiled into `internal/schema/teappsxml_tables_gen.go`; the schema itself is downloaded by `go generate` and `conformance/fetch.sh` at a verified SHA-256, not copied, and the test files of the `teappsxml` package are fictitious | of 2018-03-26, updated 2019-09-30 | "Copyright Tieto Finland Oy, Value Networks", no licence stated |
| e-arve XML schema 1.2.EN ([ITL](https://www.itl.ee/en/estonian-ict-cluster/real-time-economy/e-invoice-specification), Eesti Infotehnoloogia ja Telekommunikatsiooni Liit), compiled into `internal/schema/earve_tables_gen.go`; the official examples (`EE_einvoice_1.2.zip`) are not copied, and the test files of the `earve` package are fictitious | 1.2.EN of 2018-08-28 | no licence stated |
| Online Számla 3.0 XML schemas of the invoice data of the NAV (Nemzeti Adó- és Vámhivatal, Hungary): `invoiceData.xsd` and `invoiceBase.xsd` of [nav-gov-hu/Online-Invoice](https://github.com/nav-gov-hu/Online-Invoice), `common.xsd` of [nav-gov-hu/Common](https://github.com/nav-gov-hu/Common), compiled into `internal/schema/onlineszamla_tables_gen.go`; seven of the examples of invoice data of the NAV are copied into `onlineszamla/testdata`, with the licence (see its NOTICE) | 3.0 (Online-Invoice commit `cc7a775` of 2026-02-13, Common tag `Common-1.0.RC3`) | MIT |
| e-SLOG 2.0 XML schema of the invoice (GZS, Gospodarska zbornica Slovenije, published by [ePOS](https://www.epos.si/eslog), `eSLOG20_INVOIC_v200.xsd`), read from the archive of the English documentation of August 2020 (`e-SLOG-2.0-08-2020-EN.zip`) and compiled into `internal/schema/eslog_tables_gen.go`; neither the schema nor the two official examples of the archive are copied, and the test files of the `eslog` package are fictitious | 2.0 (documentation of August 2020) | free use for e-commerce; the content may not be modified (GZS) |
| XML schemas of the KSeF of the Polish Ministry of Finance: the logical structures FA(3) (`schemat_FA(3)_v1-0E.xsd`) and FA_RR(1) (`schemat_FA_RR(1)_v1-1E.xsd`) and the three schemas they import (`StrukturyDanych_v10-0E.xsd`, `ElementarneTypyDanych_v10-0E.xsd`, `KodyKrajow_v10-0E.xsd`), from the repository [CIRFMF/ksef-docs](https://github.com/CIRFMF/ksef-docs) at commit `dc1b4a2`, compiled into `internal/schema/ksef_tables_gen.go`; the schemas are not copied. The example invoice of the PDF generator of the ministry ([CIRFMF/ksef-pdf-generator](https://github.com/CIRFMF/ksef-pdf-generator), `assets/invoice.xml`) is copied unchanged into `ksef/testdata`, with its licence in `ksef/testdata/NOTICE`; the 26 examples of the ministry (`przyklady-fa3.zip` on gov.pl), whose terms of use are not stated, are not copied, and the other test files are fictitious | FA(3) of 25 June 2025, FA_RR(1) of 6 March 2026 | MIT (CIRF) |

## Test files

The files in `testdata/` at the root come from the ZUGFeRD corpus (Apache-2.0) and, for the UBL credit note, from the CEN artefacts (EUPL-1.2); see [testdata/NOTICE](https://github.com/ritoon/zerechnung/blob/main/testdata/NOTICE).

The test invoices for the French, German, Peppol and Dutch rules were written by hand, with fictitious parties. The Peppol UBL invoice is the Peppol CII invoice written back by `ubl.Marshal`.
