Dieser Leitfaden richtet sich an alle, die in Deutschland Rechnungen erstellen oder empfangen: Softwarehäuser, IT-Abteilungen im Mittelstand, Steuerkanzleien und Handwerksbetriebe mit eigener Software. Er verwendet die Begriffe, die Sie aus dem Umsatzsteuergesetz und aus dem Alltag mit der öffentlichen Hand kennen.

Deutschland hat die strukturierte Rechnung in Europa maßgeblich geprägt. ZUGFeRD, 2014 vom Forum elektronische Rechnung Deutschland (FeRD) veröffentlicht, hat das hybride Format aus PDF und XML in Europa etabliert. Factur-X ist die gemeinsame deutsch-französische Fassung: ZUGFeRD 2.5.2 entspricht Factur-X 1.09.2. XRechnung, von der KoSIT betreut, ist seit 2020 der Standard für Rechnungen an den Bund. ZeRechnung baut auf diesen Arbeiten auf: Es prüft XRechnung mit den Regeln der KoSIT und liefert auf deren offiziellem Testkorpus dieselben Fehler wie der KoSIT-Validator.

## Inhalt

- [Auf einen Blick](#auf-einen-blick)
- [XRechnung an eine Kommune](#xrechnung-an-eine-kommune)
- [Was die Prüfung meldet](#was-die-prüfung-meldet)
- [ZUGFeRD: die hybride Rechnung](#zugferd-die-hybride-rechnung)
- [Rechnungen empfangen und prüfen](#rechnungen-empfangen-und-prüfen)
- [Kommandozeile](#kommandozeile)
- [Begriffe](#begriffe)
- [Was ZeRechnung nicht übernimmt](#was-zerechnung-nicht-übernimmt)
- [Weiterführende Quellen](#weiterführende-quellen)

## Auf einen Blick

| Wer | Seit / ab | Was |
|---|---|---|
| Alle Unternehmen | 01.01.2025 | E-Rechnungen empfangen können |
| Unternehmen mit mehr als 800.000 € Vorjahresumsatz | 01.01.2027 | E-Rechnungen ausstellen (B2B im Inland) |
| Alle Unternehmen | 01.01.2028 | E-Rechnungen ausstellen (B2B im Inland) |
| Lieferanten des Bundes | 27.11.2020 | Rechnungen elektronisch einreichen (E-Rechnungsverordnung) |
| Lieferanten von Ländern und Kommunen | je nach Land | Rechnungen elektronisch einreichen (Landesrecht) |

Als E-Rechnung erkennt das BMF XRechnung an sowie ZUGFeRD ab Version 2.0.1, mit Ausnahme der Profile MINIMUM und BASIC WL. Bei einer hybriden Rechnung ist der XML-Teil maßgeblich. Ausgenommen von der Pflicht zur Ausstellung sind unter anderem Kleinbetragsrechnungen bis 250 € und Kleinunternehmer nach § 19 UStG (§ 34a UStDV). Auch sie müssen E-Rechnungen jedoch empfangen können. Die Rechtsgrundlagen und Termine mit Quellen stehen auf [[Normes européennes par pays|Normes-européennes-par-pays#allemagne-de]] (auf Französisch).

ZeRechnung erstellt die Rechnung, bettet sie bei Bedarf in Ihr PDF ein und prüft ein- und ausgehende Rechnungen. Den Versand übernimmt es nicht: Dafür gibt es die Portale der öffentlichen Hand, Peppol oder den Weg, den Sie mit Ihren Geschäftspartnern vereinbart haben.

## XRechnung an eine Kommune

Die Elektrotechnik Yılmaz GmbH aus Kassel hat in der Turnhalle einer Schule neue LED-Hallenleuchten montiert und geprüft. Auftraggeber ist das Schulverwaltungsamt der Stadt Musterstadt, das seine Rechnungen über seine Leitweg-ID empfängt. Geschäftsführerin Ayşe Yılmaz stellt die Rechnung als XRechnung aus, mit 2 % Skonto bei Zahlung innerhalb von zehn Tagen:

```go
package main

import (
	"fmt"
	"log"
	"os"
	"time"

	"github.com/ritoon/zerechnung/cii"
	"github.com/ritoon/zerechnung/invoice"
	"github.com/ritoon/zerechnung/validate"
)

func main() {
	d := invoice.MustDecimal
	inv := &invoice.Invoice{
		Profile:                invoice.ProfileXRechnung,
		Number:                 "RE-2026-1147",
		TypeCode:               invoice.TypeCommercialInvoice,
		IssueDate:              invoice.NewDate(2026, time.November, 20),
		Currency:               "EUR",
		BuyerReference:         "06999999-SCHULAMT-86", // Leitweg-ID des Auftraggebers
		PurchaseOrderReference: "BE-2026-0815",
		Seller: invoice.Party{
			Name:              "Elektrotechnik Yılmaz GmbH",
			VATID:             "DE123456788",
			Address:           invoice.Address{Line1: "Friedrich-Ebert-Straße 112", PostCode: "34119", City: "Kassel", CountryCode: "DE"},
			Contact:           &invoice.Contact{PersonName: "Ayşe Yılmaz", Phone: "0561 000000", Email: "rechnung@elektro-yilmaz.example"},
			ElectronicAddress: invoice.Identifier{ID: "rechnung@elektro-yilmaz.example", Scheme: invoice.SchemeEmail},
		},
		Buyer: invoice.Party{
			Name:              "Stadt Musterstadt, Schulverwaltungsamt",
			Address:           invoice.Address{Line1: "Rathausplatz 1", PostCode: "34999", City: "Musterstadt", CountryCode: "DE"},
			ElectronicAddress: invoice.Identifier{ID: "06999999-SCHULAMT-86", Scheme: invoice.SchemeLeitwegID},
		},
		DeliveryDate: invoice.NewDate(2026, time.November, 14), // Leistungsdatum
		PaymentMeans: []invoice.PaymentMeans{{
			TypeCode:         invoice.PaymentSEPACreditTransfer,
			PayeeIBAN:        "DE89370400440532013000",
			PayeeAccountName: "Elektrotechnik Yılmaz GmbH",
		}},
		PaymentTerms: []invoice.PaymentTerms{{
			Description: "Zahlbar innerhalb von 30 Tagen ohne Abzug.\n#SKONTO#TAGE=10#PROZENT=2.00#\n",
			DueDate:     invoice.NewDate(2026, time.December, 20),
		}},
		Lines: []invoice.Line{
			{
				ID:              "1",
				Item:            invoice.Item{Name: "LED-Hallenleuchte 150 W"},
				Quantity:        d("24"),
				UnitCode:        "C62", // Stück
				NetPrice:        d("129.00"),
				VATCategoryCode: invoice.VATStandard,
				VATRate:         d("19"),
			},
			{
				ID:              "2",
				Item:            invoice.Item{Name: "Montage und Prüfung nach DIN VDE 0100-600"},
				Quantity:        d("16"),
				UnitCode:        "HUR", // Stunde
				NetPrice:        d("68.00"),
				VATCategoryCode: invoice.VATStandard,
				VATRate:         d("19"),
			},
		},
	}

	inv.Calculate() // Zeilenbeträge, Summen und Umsatzsteuer-Aufschlüsselung
	xml, err := cii.Marshal(inv, nil) // XRechnung in CII; ubl.Marshal schreibt UBL
	if err != nil {
		log.Fatal(err)
	}
	report := validate.XML(xml, &validate.Options{Rules: validate.Default | validate.Germany})
	for _, f := range report.Findings {
		fmt.Println(f) // Regel, Meldung und Stelle im XML
	}
	if !report.Valid() {
		os.Exit(1)
	}
	if err := os.WriteFile("RE-2026-1147.xml", xml, 0o644); err != nil {
		log.Fatal(err)
	}
	fmt.Println(report.Profile, "| Netto:", inv.Totals.TaxBasisTotal, "| USt:", inv.Totals.TaxTotal, "| Zahlbetrag:", inv.Totals.DuePayable)
}
```

```text
XRECHNUNG | Netto: 4184.00 | USt: 794.96 | Zahlbetrag: 4978.96
```

Was XRechnung verlangt und wo es im Beispiel steht:

- **Leitweg-ID** (BT-10): Sie adressiert die Rechnung innerhalb der Verwaltung. Die Stadt nennt sie in ihrer Bestellung. Als elektronische Adresse des Empfängers (BT-49) steht sie mit dem Schema 0204.
- **Kontakt des Verkäufers** (BG-6): Name, Telefon und E-Mail sind Pflicht (BR-DE-2, BR-DE-5 bis BR-DE-7), damit die Verwaltung bei Rückfragen jemanden erreicht.
- **Leistungsdatum** (BT-72): eine Pflichtangabe nach § 14 Abs. 4 Satz 1 Nr. 6 UStG. Für eine Leistung über einen Zeitraum nehmen Sie den Leistungszeitraum (`InvoicingPeriod`, BG-14).
- **Skonto**: XRechnung sieht dafür eine maschinenlesbare Angabe in den Zahlungsbedingungen (BT-20) vor, in der Form `#SKONTO#TAGE=10#PROZENT=2.00#`, jede Angabe mit einem Zeilenumbruch abgeschlossen (BR-DE-18). So kann die Buchhaltung des Empfängers den Abzug automatisch berechnen.
- **Zahlungsangaben** (BG-16): bei einer SEPA-Überweisung die IBAN, hier die bekannte Beispiel-IBAN.

`Calculate` rechnet mit exakten Dezimalzahlen: 24 Leuchten zu 129,00 € und 16 Stunden zu 68,00 € ergeben 4.184,00 € netto, 794,96 € Umsatzsteuer und 4.978,96 € Zahlbetrag. `cii.Marshal` schreibt die XRechnung in der CII-Syntax, `ubl.Marshal` in UBL; beide sind gleichwertig.

## Was die Prüfung meldet

Jeder Befund nennt die offizielle Regel, ihre Meldung und die Stelle im XML. Die Regeln der KoSIT prüfen nur, ob BT-10 vorhanden ist. ZeRechnung prüft im Regelsatz `Germany` zusätzlich Aufbau und Prüfziffern der Leitweg-ID nach der Formatspezifikation 2.0.2 und nennt bei falschen Prüfziffern die erwarteten:

```text
warning [BR-DE] DE-LEITWEG-02: [DE-LEITWEG-02] The check digits of the Leitweg-ID in the Buyer reference (BT-10) should be 86, not 00 (ISO/IEC 7064 MOD 97-10); value: "06999999-SCHULAMT-00". (…/ram:BuyerReference, line 1)
```

Die Meldungen der XRechnung-Regeln sind auf Englisch, wie in den Artefakten der KoSIT. Jeder Befund hilft: Er zeigt, was die Rechnungseingangsplattform ablehnen würde, solange die Korrektur noch nichts kostet. Diese Prüfung ist eine Warnung. In einer B2B-Rechnung, die in BT-10 eine andere Referenz trägt, können Sie sie übergehen.

Für eine XRechnung gelten die Regeln BR-DE immer, weil sie sich in BT-24 als XRechnung ausweist. `Rules: validate.Default | validate.Germany` ergänzt die Prüfungen der Leitweg-ID und der GEBA, `Auto: true` die Regeln des Landes des Verkäufers. Alle Regeln stehen auf [[Validating invoices|Validating-invoices#germany-leitweg-id-and-geba]].

## ZUGFeRD: die hybride Rechnung

Zwischen Unternehmen ist ZUGFeRD verbreitet: ein PDF für das Auge, ein XML für die Buchhaltung. Ihre Software erzeugt das PDF wie bisher, und `zerechnung.Create` fügt das XML und die Metadaten hinzu.

Jonas Becker, Fotograf in Leipzig, ist Kleinunternehmer. Er muss keine E-Rechnungen ausstellen, bietet sie aber Kunden an, die damit arbeiten, etwa einer Steuerkanzlei:

```go
inv := &invoice.Invoice{
	Profile:   invoice.ProfileEN16931,
	Number:    "2026-031",
	TypeCode:  invoice.TypeCommercialInvoice,
	IssueDate: invoice.NewDate(2026, time.November, 20),
	Currency:  "EUR",
	Seller: invoice.Party{
		Name:              "Jonas Becker Fotografie",
		VATID:             "DE246813573",
		TaxRegistrationID: "26/123/45678", // Steuernummer
		Address:           invoice.Address{Line1: "Lindenstraße 7", PostCode: "04109", City: "Leipzig", CountryCode: "DE"},
	},
	Buyer: invoice.Party{
		Name:    "Weber & Partner Steuerberatung PartG mbB",
		VATID:   "DE987654328",
		Address: invoice.Address{Line1: "Karl-Liebknecht-Straße 21", PostCode: "04107", City: "Leipzig", CountryCode: "DE"},
	},
	DeliveryDate: invoice.NewDate(2026, time.November, 12),
	PaymentMeans: []invoice.PaymentMeans{{TypeCode: invoice.PaymentSEPACreditTransfer, PayeeIBAN: "DE89370400440532013000"}},
	PaymentTerms: []invoice.PaymentTerms{{Description: "Zahlbar innerhalb von 14 Tagen.", DueDate: invoice.NewDate(2026, time.December, 4)}},
	Lines: []invoice.Line{{
		ID:              "1",
		Item:            invoice.Item{Name: "Teamfotos für die Website, halber Tag"},
		Quantity:        d("1"),
		UnitCode:        "C62",
		NetPrice:        d("480.00"),
		VATCategoryCode: invoice.VATExempt,
		VATRate:         d("0"),
	}},
	VATBreakdown: []invoice.VATBreakdown{{
		CategoryCode:    invoice.VATExempt,
		Rate:            d("0"),
		ExemptionReason: "Steuerbefreiung nach § 19 UStG (Kleinunternehmerregelung)",
	}},
}

pdf, err := zerechnung.Create(host, inv, &zerechnung.CreateOptions{
	Calculate: true,
	Validate:  &validate.Options{Auto: true}, // mit den Profilen, die das BMF anerkennt
})
```

Der Hinweis auf die Steuerbefreiung nach § 19 UStG, den Sie schon heute auf Ihre Rechnungen schreiben, wird zum Befreiungsgrund (BT-120). Die Rechnung besteht die Regeln von EN 16931 und Factur-X. Hat ein Kleinunternehmer keine USt-IdNr., verlangt EN 16931 eine andere Kennung des Verkäufers (BT-29 oder BT-30, Regel BR-CO-26) und für die steuerbefreite Zeile eine Steuernummer (BT-32, Regel BR-E-02).

Was `Create` für Deutschland beachtet:

- Die Beziehung des XML zum PDF (`/AFRelationship`) ist ab dem Profil BASIC bei einem Verkäufer in Deutschland `Alternative`, wie es die Spezifikation verlangt. Einen anderen Wert lehnt `Create` ab.
- Mit `Auto: true` meldet die Prüfung MINIMUM und BASIC WL als Fehler (DE-PROFILE-01), da das BMF sie nicht als E-Rechnung anerkennt.
- Das PDF wird inkrementell ergänzt. Die ursprünglichen Bytes bleiben unverändert, eine vorhandene Signatur bleibt gültig.

Ihr PDF sollte PDF/A-3 sein, was die meisten PDF-Erzeuger als Option anbieten. Wie ZeRechnung andere PDFs umwandelt oder ablehnt, steht auf [[Creating invoices|Creating-invoices#pdfa-the-host-pdf]].

## Rechnungen empfangen und prüfen

```go
inv, att, err := zerechnung.Read(pdf) // ZUGFeRD aller Versionen und Factur-X
if err != nil {
	log.Fatal(err)
}
fmt.Println(inv.Number, inv.Seller.Name, inv.Totals.DuePayable, att.Metadata.ConformanceLevel)

report, _, err := zerechnung.Check(pdf, &validate.Options{Auto: true})
if err != nil {
	log.Fatal(err) // die Datei ist kein lesbares PDF
}
for _, f := range report.Findings {
	fmt.Println(f)
}
```

Eine XRechnung kommt als reines XML: `cii.Parse` oder `ubl.Parse` liest sie, `validate.XML` prüft sie. Auch ZUGFeRD-1.0-Rechnungen aus Ihrem Archiv bleiben lesbar. Sie werden nur auf ihre Grundstruktur geprüft und erhalten die Warnung ZF1-04, weil das BMF ZUGFeRD erst ab 2.0.1 als E-Rechnung anerkennt. Mehr dazu auf [[Reading invoices|Reading-invoices#zugferd-10]].

## Kommandozeile

```bash
go install github.com/ritoon/zerechnung/cmd/zerechnung@latest
zerechnung validate -de RE-2026-1147.xml
zerechnung info rechnung.pdf
```

`validate` liest ein PDF oder eine XML-Datei und ergänzt mit `-de` die deutschen Prüfungen, mit `-auto` die Regeln des Landes des Verkäufers. Bei Fehlern endet der Befehl mit dem Code 1 und eignet sich so unverändert für eine CI-Pipeline.

## Begriffe

| Auf Ihrer Rechnung | Begriff in EN 16931 | Feld in ZeRechnung |
|---|---|---|
| Leitweg-ID | BT-10, BT-49 (Schema 0204) | `Invoice.BuyerReference`, `Buyer.ElectronicAddress` |
| USt-IdNr. | BT-31, BT-48 | `Party.VATID` |
| Steuernummer | BT-32 | `Seller.TaxRegistrationID` |
| Handelsregisternummer | BT-30 | `Party.LegalRegistration` |
| GEBA (auf Basis der W-IdNr.) | BT-34, BT-49 (Schema 0246) | `Party.ElectronicAddress` |
| Bestellnummer | BT-13 | `Invoice.PurchaseOrderReference` |
| Leistungsdatum | BT-72 | `Invoice.DeliveryDate` |
| Leistungszeitraum | BG-14 | `Invoice.InvoicingPeriod` |
| Skonto | BT-20 | `PaymentTerms.Description` |
| Hinweis nach § 19 UStG | BT-120 | `VATBreakdown.ExemptionReason` |

## Was ZeRechnung nicht übernimmt

- Es versendet keine Rechnungen: weder über Peppol noch über die Plattformen von Bund und Ländern.
- Es prüft XRechnung 3.0.2 (Validator-Konfiguration der KoSIT vom 31.08.2026), die bis mindestens 31.07.2027 in Kraft bleibt. XRechnung 4.0, die der EN 16931-1:2026 folgt, ist nicht unterstützt: veröffentlicht ist nur das Spezifikationsdokument, als Vorabversion vom 15.09.2026, die nicht für den produktiven Einsatz bestimmt ist; Schematron, XSD und Validator-Konfiguration warten auf die CEN-Validierungsartefakte, die endgültige Version wird für das Frühjahr 2027 erwartet. Eine Rechnung, die sie angibt, mit der Spezifikationskennung `urn:cen.eu:en16931:2026#compliant#urn:xeinkauf.de:kosit:xrechnung_4.0` aus der Vorabversion (BT-24; die Kennungen der Extension und der CVD-Variante stehen noch nicht fest), erhält `EN16931-EDITION-01` und keine weitere Regel.
- Es liest nur EN 16931-1:2017. Die Grenzen, die für alle Länder gelten, stehen auf [[Coverage and accuracy|Coverage-and-accuracy#limitations]].

## Weiterführende Quellen

- [BMF, FAQ zur E-Rechnung](https://www.bundesfinanzministerium.de/Content/DE/FAQ/e-rechnung.html)
- [KoSIT, XRechnung: Versionen und Bundles](https://xeinkauf.de/xrechnung/versionen-und-bundles/)
- [FeRD, ZUGFeRD](https://www.ferd-net.de/)
- In diesem Wiki: [[Validating invoices|Validating-invoices]] und [[Coverage and accuracy|Coverage-and-accuracy]] (auf Englisch), die anderen [[Länderleitfäden|Guides-par-pays]].
