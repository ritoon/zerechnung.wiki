Deze handleiding is voor iedereen die in Nederland facturen maakt of ontvangt: softwareleveranciers, ontwikkelaars bij mkb-bedrijven, boekhouders en administratiekantoren. Je vindt er de begrippen terug die je kent van de overheid en de Belastingdienst, met voorbeelden uit de dagelijkse praktijk.

Nederland heeft al jaren ervaring met de e-factuur. Leveranciers van de Rijksoverheid factureren sinds 2017 elektronisch, en sinds 2019 kunnen alle overheden e-facturen ontvangen. Met NLCIUS en het Peppol-netwerk is er een gedeelde standaard die overheid en bedrijfsleven samen onderhouden. ZeRechnung bouwt daarop voort: het past de NLCIUS-regels toe zoals de Nederlandse Peppol Autoriteit (NPa) ze publiceert, en geeft op het testcorpus van de NPa dezelfde uitkomst als haar validators, op een paar gedocumenteerde verschillen na.

## Inhoud

- [In het kort](#in-het-kort)
- [Een e-factuur aan een gemeente](#een-e-factuur-aan-een-gemeente)
- [Wat de controle meldt](#wat-de-controle-meldt)
- [Onderaanneming: btw verlegd en G-rekening](#onderaanneming-btw-verlegd-en-g-rekening)
- [Facturen ontvangen en controleren](#facturen-ontvangen-en-controleren)
- [Peppol BIS Billing 3.0](#peppol-bis-billing-30)
- [Opdrachtregel](#opdrachtregel)
- [Begrippen](#begrippen)
- [Wat ZeRechnung niet doet](#wat-zerechnung-niet-doet)
- [Meer weten](#meer-weten)

## In het kort

| Wie | Sinds / vanaf | Wat |
|---|---|---|
| Leveranciers van de Rijksoverheid | 01-01-2017 | Factureren met een e-factuur |
| Alle overheidsorganisaties | 18-04-2019 | E-facturen kunnen ontvangen |
| Bedrijven onderling (B2B) | aangekondigd voor 01-07-2030 | E-factuur verplicht, met digitale rapportage; internetconsultatie tot 16-12-2026 |

De overheid ontvangt e-facturen volgens NLCIUS (SI-UBL 2.0) of Peppol BIS Billing 3.0. Voor de B2B-verplichting ligt nog niet vast welk formaat en welk netwerk gaan gelden; ondernemers in de kleineondernemersregeling (KOR) zouden worden vrijgesteld. Bronnen en data staan op [[Normes européennes par pays|Normes-européennes-par-pays#pays-bas-nl]] (in het Frans).

ZeRechnung maakt de factuur, leest en controleert ontvangen facturen. Het verzenden doe je via een Peppol Access Point of het kanaal dat je met je klant afspreekt.

## Een e-factuur aan een gemeente

Groen Installatietechniek B.V. uit Bunnik heeft in sporthal De Kikker twee warmtepompen geplaatst voor de Gemeente Voorbeeldstad. Projectleider Mohamed Amrani maakt de factuur op, met het inkoopordernummer dat de gemeente bij de opdracht heeft meegegeven:

```go
package main

import (
	"fmt"
	"log"
	"os"
	"time"

	"github.com/ritoon/zerechnung/invoice"
	"github.com/ritoon/zerechnung/ubl"
	"github.com/ritoon/zerechnung/validate"
)

func main() {
	d := invoice.MustDecimal
	inv := &invoice.Invoice{
		Profile:                invoice.ProfileNLCIUS,
		Number:                 "2026-0583",
		TypeCode:               invoice.TypeCommercialInvoice,
		IssueDate:              invoice.NewDate(2026, time.November, 20),
		Currency:               "EUR",
		PurchaseOrderReference: "4500123456", // inkoopordernummer van de gemeente
		Seller: invoice.Party{
			Name:              "Groen Installatietechniek B.V.",
			LegalRegistration: invoice.Identifier{ID: "12345678", Scheme: invoice.SchemeKvK}, // KVK-nummer
			VATID:             "NL123456782B01",
			Address:           invoice.Address{Line1: "Kosterijland 15", PostCode: "3981 AJ", City: "Bunnik", CountryCode: "NL"},
			ElectronicAddress: invoice.Identifier{ID: "12345678", Scheme: invoice.SchemeKvK},
			Contact:           &invoice.Contact{PersonName: "Mohamed Amrani", Email: "facturen@groen-installatie.example"},
		},
		Buyer: invoice.Party{
			Name:              "Gemeente Voorbeeldstad",
			LegalRegistration: invoice.Identifier{ID: "00000001234567890000", Scheme: invoice.SchemeOIN}, // OIN
			Address:           invoice.Address{Line1: "Stadhuisplein 1", PostCode: "1234 AB", City: "Voorbeeldstad", CountryCode: "NL"},
			ElectronicAddress: invoice.Identifier{ID: "00000001234567890000", Scheme: invoice.SchemeOIN},
		},
		DeliveryDate: invoice.NewDate(2026, time.November, 6),
		PaymentMeans: []invoice.PaymentMeans{{TypeCode: invoice.PaymentSEPACreditTransfer, PayeeIBAN: "NL91ABNA0417164300"}},
		PaymentTerms: []invoice.PaymentTerms{{Description: "Betaling binnen 30 dagen.", DueDate: invoice.NewDate(2026, time.December, 20)}},
		Lines: []invoice.Line{
			{
				ID:              "1",
				Item:            invoice.Item{Name: "Warmtepomp lucht-water 8 kW, sporthal De Kikker"},
				Quantity:        d("2"),
				UnitCode:        "C62", // stuk
				NetPrice:        d("5400.00"),
				VATCategoryCode: invoice.VATStandard,
				VATRate:         d("21"),
			},
			{
				ID:              "2",
				Item:            invoice.Item{Name: "Montage en inbedrijfstelling"},
				Quantity:        d("20"),
				UnitCode:        "HUR", // uur
				NetPrice:        d("62.50"),
				VATCategoryCode: invoice.VATStandard,
				VATRate:         d("21"),
			},
		},
	}

	inv.Calculate() // regelbedragen, totalen en btw-specificatie
	xml, err := ubl.Marshal(inv, nil) // SI-UBL 2.0
	if err != nil {
		log.Fatal(err)
	}
	report := validate.XML(xml, nil) // de NLCIUS-regels gelden vanzelf: de factuur is in BT-24 als NLCIUS aangeduid
	for _, f := range report.Findings {
		fmt.Println(f)
	}
	if !report.Valid() {
		os.Exit(1)
	}
	if err := os.WriteFile("2026-0583.xml", xml, 0o644); err != nil {
		log.Fatal(err)
	}
	fmt.Println(report.Profile, "| Excl. btw:", inv.Totals.TaxBasisTotal, "| Btw:", inv.Totals.TaxTotal, "| Te betalen:", inv.Totals.DuePayable)
}
```

```text
NLCIUS | Excl. btw: 12050.00 | Btw: 2530.50 | Te betalen: 14580.50
```

Wat NLCIUS vraagt en waar het in het voorbeeld staat:

- **KVK-nummer** van de leverancier (BT-30, schema 0106). Een overheidsorganisatie heeft een OIN (schema 0190), zoals hier de gemeente.
- **Inkoopordernummer of referentie** (BT-13 of BT-10): minstens één van de twee is verplicht (BR-NL-2). Zo komt de factuur meteen bij de juiste afdeling terecht.
- **Volledige adressen**, met de postcode zoals je die gewend bent: `3981 AJ`.
- **Elektronisch adres** van beide partijen (BT-34, BT-49): het adres waarop ze in het Peppol-netwerk bereikbaar zijn, meestal het KVK-nummer of het OIN.

`Calculate` rekent met exacte decimalen: twee warmtepompen van € 5.400,00 en 20 uur à € 62,50 geven € 12.050,00 exclusief btw, € 2.530,50 btw (21%) en € 14.580,50 te betalen. `ubl.Marshal` schrijft de factuur in SI-UBL 2.0; met `cii.Marshal` krijg je dezelfde factuur in NLCIUS-CII.

## Wat de controle meldt

Elke melding noemt de officiële regel, de tekst uit de artefacten van de NPa en de plek in het XML. Zonder inkoopordernummer en zonder referentie zou het voorbeeld dit geven:

```text
error [BR-NL] BR-NL-2: [BR-NL-2] For suppliers in the Netherlands, the invoice MUST contain either the buyer reference (cbc:BuyerReference) or the order reference (cac:OrderReference/cbc:ID) (/Invoice, line 1)
```

De meldingen zijn Engelstalig, net als in de artefacten van de NPa. Elke melding helpt: ze laat zien wat de ontvanger zou weigeren, op het moment dat verbeteren nog niets kost. NLCIUS waarschuwt ook voor gegevens die in Nederland overbodig zijn. Een vrijstellingscode bij btw verlegd geeft bijvoorbeeld:

```text
warning [BR-NL] BR-NL-35: [BR-NL-35] The use of a tax exemption reason code (cac:TaxTotal/cac:TaxSubtotal/cac:TaxCategory/cbc:TaxExemptionReasonCode) is not recommended (…/cbc:TaxExemptionReasonCode, line 1)
```

Op een factuur die in BT-24 als NLCIUS is aangeduid, zijn de BR-NL-regels altijd van toepassing. Op een andere factuur pas je ze toe met `Rules: validate.Default | validate.Netherlands`. `Auto: true` voegt ze niet toe: een Nederlandse leverancier is niet verplicht om NLCIUS te gebruiken. Alle regels staan op [[Validating invoices|Validating-invoices#nlcius-the-netherlands]] (in het Engels).

## Onderaanneming: btw verlegd en G-rekening

In de bouw factureert een onderaannemer vaak met btw verlegd, en betaalt de hoofdaannemer een deel van het bedrag op de G-rekening, vanwege de ketenaansprakelijkheid voor loonheffingen. Timmerwerken Fleur Jansen uit Zwolle, met drie timmerlieden in dienst, factureert zo de eerste helft van november aan Bouwbedrijf Visser B.V. Ten opzichte van het vorige voorbeeld verandert dit:

```go
inv := &invoice.Invoice{
	Profile:         invoice.ProfileNLCIUS,
	SpecificationID: invoice.URNNLCIUS + invoice.GAccountExtension, // NLCIUS met de G-rekeningextensie
	Number:          "F26-112",
	BuyerReference:  "Project Hoge Weide, fase 2",
	// …
	InvoicingPeriod: invoice.Period{Start: invoice.NewDate(2026, time.November, 1), End: invoice.NewDate(2026, time.November, 15)},
	PaymentMeans: []invoice.PaymentMeans{
		{ID: "BENEFICIARY", TypeCode: invoice.PaymentCreditTransfer, PayeeIBAN: "NL39RABO0312845790"},
		{ID: "GACCOUNT", TypeCode: invoice.PaymentCreditTransfer, PayeeIBAN: "NL20INGB0001234567"}, // G-rekening
	},
	PaymentTerms: []invoice.PaymentTerms{
		{PaymentMeansID: "BENEFICIARY", PartialAmount: d("4250.00"), DueDate: invoice.NewDate(2026, time.December, 20)},
		{PaymentMeansID: "GACCOUNT", PartialAmount: d("1000.00")}, // het G-deel
	},
	Lines: []invoice.Line{{
		ID:              "1",
		Item:            invoice.Item{Name: "Timmerwerk casco, 1e helft november"},
		Quantity:        d("84"),
		UnitCode:        "HUR",
		NetPrice:        d("62.50"),
		VATCategoryCode: invoice.VATReverseCharge,
		VATRate:         d("0"),
	}},
	VATBreakdown: []invoice.VATBreakdown{{
		CategoryCode:    invoice.VATReverseCharge,
		Rate:            d("0"),
		ExemptionReason: "Btw verlegd",
	}},
}
```

- **Btw verlegd** is btw-categorie `AE`, met de vermelding „Btw verlegd” als reden (BT-120). De factuur noemt dan het btw-identificatienummer van de leverancier en dat van de afnemer.
- **De G-rekening** staat als tweede betaalwijze met het kenmerk `GACCOUNT`. Elke betalingstermijn verwijst naar een betaalwijze en noemt zijn bedrag; samen moeten ze precies optellen tot het te betalen bedrag, hier € 4.250,00 plus € 1.000,00 is € 5.250,00 (BR-GA-3).
- De extensie bestaat alleen in UBL. `ubl.Marshal` schrijft deze gegevens, en de factuur voldoet aan NLCIUS en aan de regels BR-GA.

Meer over de G-rekeningextensie op [[Reading invoices|Reading-invoices#the-nlcius-g-account-extension]].

## Facturen ontvangen en controleren

```go
inv, err := ubl.Parse(xml) // SI-UBL 2.0 en Peppol BIS; cii.Parse voor NLCIUS-CII
if err != nil {
	log.Fatal(err)
}
fmt.Println(inv.Number, inv.Seller.Name, inv.Totals.DuePayable)

report := validate.XML(xml, nil) // kiest zelf de regels die bij de factuur horen
for _, f := range report.Findings {
	fmt.Println(f)
}
```

Een PDF met een Factur-X- of ZUGFeRD-factuur lees je met `zerechnung.Read` en controleer je met `zerechnung.Check`. Gegevens waarvoor het model geen veld heeft, gaan niet verloren: `inv.Unmodeled()` somt ze op, en bij het schrijven komen ze terug op hun plaats. Zie [[Reading invoices|Reading-invoices]].

## Peppol BIS Billing 3.0

Op een factuur die in BT-24 als Peppol BIS is aangeduid, zijn de Peppol-regels vanzelf van toepassing, met de nationale regels die Peppol voor Nederland voorschrijft (NL-R-*). Op een andere factuur pas je ze toe met `Rules: validate.Default | validate.Peppol`. Zie [[Validating invoices|Validating-invoices#peppol-bis-billing-30]].

## Opdrachtregel

```bash
go install github.com/ritoon/zerechnung/cmd/zerechnung@latest
zerechnung validate -nl 2026-0583.xml
zerechnung json 2026-0583.xml
```

`validate` leest een PDF of een XML-bestand en voegt met `-nl` de NLCIUS-regels toe, met `-peppol` de Peppol-regels. Bij fouten eindigt het met code 1, zodat je het zo in een CI-pipeline kunt opnemen.

## Begrippen

| Op je factuur | Term in EN 16931 | Veld in ZeRechnung |
|---|---|---|
| KVK-nummer | BT-30 (schema 0106) | `Party.LegalRegistration` |
| OIN | BT-30, BT-49 (schema 0190) | `Party.LegalRegistration`, `Party.ElectronicAddress` |
| Btw-identificatienummer | BT-31, BT-48 | `Party.VATID` |
| Inkoopordernummer | BT-13 | `Invoice.PurchaseOrderReference` |
| Referentie van de afnemer | BT-10 | `Invoice.BuyerReference` |
| Leverdatum | BT-72 | `Invoice.DeliveryDate` |
| Factuurperiode | BG-14 | `Invoice.InvoicingPeriod` |
| Btw verlegd | BT-151, BT-118 (categorie AE), BT-120 | `VATCategoryCode`, `VATBreakdown.ExemptionReason` |
| G-rekening | NL-GA-01 tot NL-GA-04 | `PaymentMeans.ID`, `PaymentTerms.PaymentMeansID`, `PaymentTerms.PartialAmount` |

## Wat ZeRechnung niet doet

- Het verstuurt geen facturen: daarvoor gebruik je een Peppol Access Point of het kanaal dat je met je klant afspreekt.
- De regels voor de B2B-verplichting van 2030 zijn nog niet gepubliceerd en dus nog niet opgenomen.
- De G-rekeningextensie bestaat alleen in UBL; NLCIUS-CII heeft er geen.
- Het leest alleen EN 16931-1:2017. De grenzen die voor alle landen gelden, staan op [[Coverage and accuracy|Coverage-and-accuracy#limitations]].

## Meer weten

- [Ondernemersplein, een e-factuur versturen naar de overheid](https://ondernemersplein.overheid.nl/wetten-en-regels/een-e-factuur-versturen-naar-de-overheid/)
- [Nederlandse Peppol Autoriteit, validatieartefacten](https://github.com/peppolautoriteit-nl/validation)
- [Rijksoverheid, e-facturatie voor bedrijven (11-09-2026)](https://www.rijksoverheid.nl/actueel/nieuws/2026/09/11/kabinet-kiest-voor-invoering-e-facturatie-en-rapportage-voor-bedrijven)
- In deze wiki: [[Validating invoices|Validating-invoices]] en [[Coverage and accuracy|Coverage-and-accuracy]] (in het Engels), de andere [[landenhandleidingen|Guides-par-pays]].
