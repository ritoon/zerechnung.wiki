Questa guida è per chi emette o riceve fatture in Italia: software house, sviluppatori di gestionali, studi professionali e uffici amministrativi. Usa i termini che conosci dalle specifiche dell'Agenzia delle Entrate e parte da situazioni di tutti i giorni, dalla parcella di un professionista alla fattura per un Comune.

L'Italia è stata il primo paese dell'Unione europea a rendere obbligatoria la fattura elettronica tra privati, dal 1° gennaio 2019, e la pubblica amministrazione la riceve tramite il Sistema di Interscambio (SdI) dal 2014. Chi lavora in Italia ha quindi un'esperienza che molti paesi europei stanno appena cominciando a maturare. ZeRechnung ne tiene conto: legge e scrive FatturaPA con i suoi dati nazionali, ritenute, casse previdenziali e bollo compresi, la controlla rispetto al suo schema XSD e applica le regole della CIUS-IT alle fatture europee destinate alla PA.

## Indice

- [In breve](#in-breve)
- [La parcella di un'architetta](#la-parcella-di-unarchitetta)
- [Regime forfettario](#regime-forfettario)
- [Fattura alla pubblica amministrazione](#fattura-alla-pubblica-amministrazione)
- [Scissione dei pagamenti](#scissione-dei-pagamenti)
- [Cosa segnalano i controlli](#cosa-segnalano-i-controlli)
- [Ricevere una fattura](#ricevere-una-fattura)
- [Firmare e verificare](#firmare-e-verificare)
- [Riga di comando](#riga-di-comando)
- [Corrispondenze](#corrispondenze)
- [Cosa ZeRechnung non fa](#cosa-zerechnung-non-fa)
- [Per approfondire](#per-approfondire)

## In breve

| Chi | Da quando | Cosa |
|---|---|---|
| Fornitori delle amministrazioni centrali | 06/06/2014 | Fattura elettronica alla PA tramite SdI |
| Fornitori di tutte le amministrazioni | 31/03/2015 | Fattura elettronica alla PA tramite SdI |
| Imprese e professionisti, verso imprese e consumatori (B2B e B2C) | 01/01/2019 | Fattura elettronica tramite SdI |
| Contribuenti in regime forfettario | 01/07/2022 (oltre 25.000 €), 01/01/2024 (tutti) | Fattura elettronica tramite SdI |

Il formato è FatturaPA 1.2, con le specifiche tecniche 1.9.1; la versione 1.10 si potrà usare dall'11/01/2027. La PA riceve anche fatture europee (UBL o CII) conformi alla CIUS-IT. Fonti e date sono su [[Normes européennes par pays|Normes-européennes-par-pays#italie-it]] (in francese).

ZeRechnung prepara la fattura e controlla quelle ricevute. L'invio allo SdI spetta a te o al tuo intermediario.

## La parcella di un'architetta

L'architetta Giulia Romano, iscritta all'Ordine di Bologna, ha curato il progetto definitivo per l'ampliamento del capannone delle Officine Bianchi, a Modena. La sua fattura ha tutto ciò che una parcella professionale richiede: il contributo integrativo Inarcassa del 4% e la ritenuta d'acconto del 20%, che l'azienda verserà per suo conto.

```go
package main

import (
	"fmt"
	"log"
	"os"
	"time"

	"github.com/ritoon/zerechnung/fatturapa"
	"github.com/ritoon/zerechnung/invoice"
)

func main() {
	d := invoice.MustDecimal
	inv := &invoice.Invoice{
		Profile:   invoice.ProfileCIUSIT,
		Number:    "12/2026",
		TypeCode:  invoice.TypeCommercialInvoice,
		IssueDate: invoice.NewDate(2026, time.November, 20),
		Currency:  "EUR",
		Seller: invoice.Party{
			Name:              invoice.ItalianName("Giulia", "Romano"), // scritto come Nome e Cognome
			IDs:               []invoice.Identifier{{ID: "ALBO:Ordine degli Architetti di Bologna#3125#2012-03-15"}},
			LegalRegistration: invoice.Identifier{ID: "RMNGLI85M41A944I", Scheme: invoice.SchemeCodiceFiscale},
			VATID:             "IT01234567897",
			Address:           invoice.Address{Line1: "Via Santo Stefano", Line2: "38", PostCode: "40125", City: "Bologna", CountrySubdivision: "BO", CountryCode: "IT"},
			Italy:             &invoice.ItalyParty{Title: "Arch.", RegisterProvince: "BO"},
		},
		Buyer: invoice.Party{
			Name:              "Officine Bianchi S.r.l.",
			VATID:             "IT09876543217",
			Address:           invoice.Address{Line1: "Via Emilia Est", Line2: "1020", PostCode: "41122", City: "Modena", CountrySubdivision: "MO", CountryCode: "IT"},
			ElectronicAddress: invoice.Identifier{ID: "M5UXCR1", Scheme: invoice.SchemeCodiceDestinatario},
		},
		Lines: []invoice.Line{{
			ID:              "1",
			Item:            invoice.Item{Name: "Progettazione definitiva ampliamento capannone"},
			Quantity:        d("1"),
			UnitCode:        "C62",
			NetPrice:        d("2000.00"),
			VATCategoryCode: invoice.VATStandard,
			VATRate:         d("22"),
			Italy:           &invoice.ItalyLine{Withholding: true}, // compenso soggetto a ritenuta
		}},
		AllowancesCharges: []invoice.AllowanceCharge{{ // contributo integrativo Inarcassa 4%
			Charge:          true,
			Reason:          "TC04",
			BaseAmount:      d("2000.00"),
			Percentage:      d("4.00"),
			Amount:          d("80.00"),
			VATCategoryCode: invoice.VATStandard,
			VATRate:         d("22"),
		}},
		Italy: &invoice.Italy{
			Withholdings: []invoice.Withholding{{Type: "RT01", Rate: d("20.00"), Amount: d("400.00"), Reason: "A"}},
		},
		PaymentMeans: []invoice.PaymentMeans{{
			TypeCode:  invoice.PaymentSEPACreditTransfer, // MP05, bonifico
			PayeeIBAN: "IT60X0542811101000000123456",
			Italy:     &invoice.ItalyPayment{Amount: d("2137.60")}, // netto a pagare, ritenuta dedotta
		}},
		PaymentTerms: []invoice.PaymentTerms{{DueDate: invoice.NewDate(2026, time.December, 20)}},
	}

	inv.Calculate() // importi delle righe, totali e riepilogo IVA
	xml, err := fatturapa.Marshal(inv, &fatturapa.MarshalOptions{Indent: true})
	if err != nil {
		log.Fatal(err)
	}
	if err := os.WriteFile("fattura-12-2026.xml", xml, 0o644); err != nil {
		log.Fatal(err)
	}
	fmt.Println("Imponibile:", inv.Totals.TaxBasisTotal, "| IVA:", inv.Totals.TaxTotal, "| Totale documento:", inv.Totals.GrandTotal)
}
```

```text
Imponibile: 2080.00 | IVA: 457.60 | Totale documento: 2537.60
```

Nel file FatturaPA scritto da `fatturapa.Marshal` trovi i blocchi che conosci:

```xml
  <DatiRitenuta>
    <TipoRitenuta>RT01</TipoRitenuta>
    <ImportoRitenuta>400.00</ImportoRitenuta>
    <AliquotaRitenuta>20.00</AliquotaRitenuta>
    <CausalePagamento>A</CausalePagamento>
  </DatiRitenuta>
  <DatiCassaPrevidenziale>
    <TipoCassa>TC04</TipoCassa>
    <AlCassa>4.00</AlCassa>
    <ImportoContributoCassa>80.00</ImportoContributoCassa>
    <ImponibileCassa>2000.00</ImponibileCassa>
    <AliquotaIVA>22.00</AliquotaIVA>
  </DatiCassaPrevidenziale>
  <ImportoTotaleDocumento>2537.60</ImportoTotaleDocumento>
  <!-- … -->
<DettaglioPagamento>
  <ModalitaPagamento>MP05</ModalitaPagamento>
  <DataScadenzaPagamento>2026-12-20</DataScadenzaPagamento>
  <ImportoPagamento>2137.60</ImportoPagamento>
  <IBAN>IT60X0542811101000000123456</IBAN>
</DettaglioPagamento>
```

Cosa contiene l'esempio, e dove:

- **Nome e cognome**: `invoice.ItalianName` li scrive come `Nome` e `Cognome`, mentre il titolo «Arch.» va nel blocco nazionale del cedente/prestatore. L'iscrizione all'albo segue la convenzione della CIUS-IT (`ALBO:ordine#numero#data`).
- **Codice fiscale e partita IVA**: il codice fiscale è l'identificativo legale con schema 0210 (BT-30), la partita IVA è BT-31.
- **Numero civico**: va nella seconda riga dell'indirizzo (BT-36), che diventa `NumeroCivico`.
- **Codice destinatario** del cliente: indirizzo elettronico con schema 0205 (BT-49). Il formato di trasmissione (FPR12) e il `CodiceDestinatario` ne derivano.
- **Cassa previdenziale**: una maggiorazione a livello di documento il cui motivo è il tipo di cassa (`TC04`, Inarcassa). Entra nell'imponibile IVA: 2.000,00 € + 80,00 € = 2.080,00 €.
- **Ritenuta d'acconto**: il blocco nazionale `Italy.Withholdings` (tipo RT01, aliquota 20%, causale A), e la riga indicata come soggetta a ritenuta.
- **Netto a pagare**: 2.537,60 € di totale documento meno 400,00 € di ritenuta, cioè 2.137,60 €, l'`ImportoPagamento` del bonifico (MP05).

`Calculate` fa i conti con decimali esatti. I dati che solo FatturaPA prevede, come la ritenuta, stanno in blocchi nazionali tipizzati (`inv.Italy`, `Party.Italy`, `Line.Italy`…): niente va perso, e `inv.NationalData()` li elenca.

## Regime forfettario

Chiara Esposito, web designer a Bari, è nel regime forfettario. Realizza il sito e il catalogo online di Leone Impianti S.r.l. di Monopoli, che riceve le fatture sulla propria PEC. Rispetto all'esempio precedente cambia questo:

```go
Seller: invoice.Party{
	Name:              invoice.ItalianName("Chiara", "Esposito"),
	LegalRegistration: invoice.Identifier{ID: "SPSCHR92D55A662T", Scheme: invoice.SchemeCodiceFiscale},
	VATID:             "IT12345678903",
	Address:           invoice.Address{Line1: "Via Sparano da Bari", Line2: "87", PostCode: "70121", City: "Bari", CountrySubdivision: "BA", CountryCode: "IT"},
	Italy:             &invoice.ItalyParty{TaxRegime: "RF19"}, // regime forfettario
},
Buyer: invoice.Party{
	Name:              "Leone Impianti S.r.l.",
	VATID:             "IT02468135799",
	Address:           invoice.Address{Line1: "Contrada Lama", Line2: "12", PostCode: "70043", City: "Monopoli", CountrySubdivision: "BA", CountryCode: "IT"},
	ElectronicAddress: invoice.Identifier{ID: "amministrazione@pec.leoneimpianti.example", Scheme: invoice.SchemePEC},
},
Lines: []invoice.Line{{
	ID: "1",
	Item: invoice.Item{
		Name:       "Sito web e catalogo online",
		Attributes: []invoice.ItemAttribute{{Name: "NATURA", Value: "N2.2"}},
	},
	Quantity:        d("1"),
	UnitCode:        "C62",
	NetPrice:        d("1500.00"),
	VATCategoryCode: invoice.VATExempt,
	VATRate:         d("0"),
}},
VATBreakdown: []invoice.VATBreakdown{{
	CategoryCode:    invoice.VATExempt,
	Rate:            d("0"),
	ExemptionReason: "N2.2 Operazione effettuata ai sensi dell'art. 1, commi 54-89, L. 190/2014",
}},
Italy: &invoice.Italy{StampDuty: &invoice.StampDuty{Amount: d("2.00")}}, // bollo virtuale
```

- **Regime fiscale** `RF19` nel blocco nazionale del cedente; senza indicazione, ZeRechnung scrive RF01, il regime ordinario.
- **Natura** `N2.2`: come attributo della riga (`NATURA`) e, insieme al riferimento normativo, come motivo di esenzione del riepilogo (BT-120).
- **Bollo virtuale** da 2,00 €, dovuto sulle fatture senza IVA oltre 77,47 €.
- **PEC** del cliente: indirizzo elettronico con schema 0202. ZeRechnung scrive `CodiceDestinatario` 0000000 e `PECDestinatario`.
- Il compenso di un forfettario non è soggetto a ritenuta d'acconto: nessun blocco `Withholdings`.

## Fattura alla pubblica amministrazione

Se Giulia Romano lavora per un Comune, l'indirizzo elettronico del cliente è il codice univoco ufficio dell'IPA (schema 0201). ZeRechnung scrive allora il formato FPA12, e la fattura si può controllare con le regole della CIUS-IT:

```go
inv.Buyer = invoice.Party{
	Name:              "Comune di Esempio",
	LegalRegistration: invoice.Identifier{ID: "80012345676", Scheme: invoice.SchemeCodiceFiscale},
	Address:           invoice.Address{Line1: "Piazza del Municipio", Line2: "1", PostCode: "40100", City: "Bologna", CountrySubdivision: "BO", CountryCode: "IT"},
	ElectronicAddress: invoice.Identifier{ID: "UFABCD", Scheme: invoice.SchemeIPA}, // codice univoco ufficio
}
inv.AdditionalDocuments = []invoice.AdditionalDocument{{ID: "B47F123456", TypeCode: "50"}} // CIG
inv.PurchaseOrderReference = "DET-2026-311"
inv.PaymentTerms[0].Description = "Pagamento a 30 giorni dalla data della fattura."
inv.Calculate()

xml, err := cii.Marshal(inv, nil) // la stessa fattura in CII, secondo la CIUS-IT
if err != nil {
	log.Fatal(err)
}
fmt.Println(validate.XML(xml, nil)) // stampa "valid: no finding"
```

- Il **CIG** è il riferimento della gara (BT-17), il **CUP** il riferimento del progetto (BT-11). In FatturaPA ZeRechnung li scrive accanto al riferimento dell'ordine o del contratto, qui in `DatiOrdineAcquisto`.
- La CIUS-IT chiede le **condizioni di pagamento** in chiaro (BT-20, regola BR-IT-261).
- Le regole della CIUS-IT si applicano da sole, perché la fattura si dichiara CIUS-IT in BT-24.

La CIUS-IT riguarda le fatture europee destinate alla PA: per questo chiede un codice IPA come indirizzo del cliente (BR-IT-190). I dati che EN 16931 non prevede, come la ritenuta, non passano nel CII. Con `Strict`, ZeRechnung li elenca invece di tralasciarli in silenzio:

```text
cii: profile CIUS-IT cannot carry 5 business terms: EXT Italy.Withholdings, EXT Seller.Italy.Title, EXT Seller.Italy.RegisterProvince, EXT Lines[0].Italy.Withholding, EXT PaymentMeans[0].Italy.Amount
```

## Scissione dei pagamenti

Lumen Impianti S.r.l., di Bologna, cura la manutenzione dell'illuminazione pubblica del Comune di Esempio. Il Comune applica la scissione dei pagamenti (split payment, art. 17-ter DPR 633/1972): paga a Lumen Impianti il solo imponibile e versa l'IVA direttamente all'Erario. La fattura indica comunque l'IVA, con la categoria `B`:

```go
d := invoice.MustDecimal
inv := &invoice.Invoice{
	Profile:   invoice.ProfileCIUSIT,
	Number:    "245/2026",
	TypeCode:  invoice.TypeCommercialInvoice,
	IssueDate: invoice.NewDate(2026, time.November, 30),
	Currency:  "EUR",
	Seller: invoice.Party{
		Name:              "Lumen Impianti S.r.l.",
		LegalRegistration: invoice.Identifier{ID: "04712380593", Scheme: invoice.SchemeCodiceFiscale},
		VATID:             "IT04712380593",
		Address:           invoice.Address{Line1: "Via del Lavoro", Line2: "45", PostCode: "40127", City: "Bologna", CountrySubdivision: "BO", CountryCode: "IT"},
	},
	Buyer: invoice.Party{
		Name:              "Comune di Esempio",
		LegalRegistration: invoice.Identifier{ID: "80012345676", Scheme: invoice.SchemeCodiceFiscale},
		Address:           invoice.Address{Line1: "Piazza del Municipio", Line2: "1", PostCode: "40100", City: "Bologna", CountrySubdivision: "BO", CountryCode: "IT"},
		ElectronicAddress: invoice.Identifier{ID: "UFABCD", Scheme: invoice.SchemeIPA}, // codice univoco ufficio
	},
	AdditionalDocuments:    []invoice.AdditionalDocument{{ID: "B47F123456", TypeCode: "50"}}, // CIG
	PurchaseOrderReference: "DET-2026-412",
	Lines: []invoice.Line{{
		ID:              "1",
		Item:            invoice.Item{Name: "Manutenzione illuminazione pubblica, novembre 2026"},
		Quantity:        d("40"),
		UnitCode:        "HUR",
		NetPrice:        d("80.00"),
		VATCategoryCode: invoice.VATSplitPayment, // categoria B, scissione dei pagamenti
		VATRate:         d("22"),
	}},
	PaymentMeans: []invoice.PaymentMeans{{
		TypeCode:  invoice.PaymentSEPACreditTransfer,
		PayeeIBAN: "IT60X0542811101000000123456",
		Italy:     &invoice.ItalyPayment{Amount: d("3200.00")}, // il Comune paga l'imponibile, l'IVA va all'Erario
	}},
	PaymentTerms: []invoice.PaymentTerms{{
		Description: "The total is without the VAT amount due to Split payment (ex art.17-ter del DPR 633/1972)",
		DueDate:     invoice.NewDate(2026, time.December, 30),
	}},
}

inv.Calculate()
fmt.Println("Imponibile:", inv.Totals.TaxBasisTotal, "| IVA:", inv.Totals.TaxTotal, "| Totale documento:", inv.Totals.GrandTotal)

fpa, err := fatturapa.Marshal(inv, &fatturapa.MarshalOptions{Indent: true}) // FPA12
if err != nil {
	log.Fatal(err)
}
if err := os.WriteFile("fattura-245-2026.xml", fpa, 0o644); err != nil {
	log.Fatal(err)
}
xml, err := cii.Marshal(inv, nil) // la stessa fattura in CII, secondo la CIUS-IT
if err != nil {
	log.Fatal(err)
}
fmt.Println(validate.XML(xml, nil))
```

```text
Imponibile: 3200.00 | IVA: 704.00 | Totale documento: 3904.00
valid: no finding
```

Nel file FatturaPA:

```xml
  <ImportoTotaleDocumento>3904.00</ImportoTotaleDocumento>
  <!-- … -->
<DatiRiepilogo>
  <AliquotaIVA>22.00</AliquotaIVA>
  <ImponibileImporto>3200.00</ImponibileImporto>
  <Imposta>704.00</Imposta>
  <EsigibilitaIVA>S</EsigibilitaIVA>
</DatiRiepilogo>
<!-- … -->
<DettaglioPagamento>
  <ModalitaPagamento>MP05</ModalitaPagamento>
  <DataScadenzaPagamento>2026-12-30</DataScadenzaPagamento>
  <ImportoPagamento>3200.00</ImportoPagamento>
  <IBAN>IT60X0542811101000000123456</IBAN>
</DettaglioPagamento>
```

- **Categoria IVA `B`** (`invoice.VATSplitPayment`) su ogni riga: `Calculate` calcola l'imposta come per l'aliquota ordinaria, il 22% di 3.200,00 €, cioè 704,00 €, e `fatturapa.Marshal` scrive `EsigibilitaIVA` S nel riepilogo.
- **Totale documento**: comprende l'IVA, 3.904,00 €, come vogliono le regole di EN 16931 (BR-CO-15). La scissione cambia chi versa l'imposta, non il totale della fattura.
- **Importo del bonifico**: il Comune paga al fornitore l'imponibile, 3.200,00 €, che è l'`ImportoPagamento` (`PaymentMeans.Italy.Amount`). Questo dato non ha un termine EN 16931 e non passa nel CII; con `Strict` ZeRechnung lo segnala.
- **Condizioni di pagamento**: la CIUS-IT chiede in BT-20 la frase «The total is without the VAT amount due to Split payment (ex art.17-ter del DPR 633/1972)» e nessun'altra categoria IVA nella fattura (regola BR-IT-DC-510). In FatturaPA basta `EsigibilitaIVA` S: `fatturapa.Marshal` toglie la frase e `fatturapa.Parse` la rimette quando legge la fattura.
- La scissione non si applica ai compensi soggetti a ritenuta (art. 17-ter, comma 1-sexies): la parcella dell'architetta, anche se rivolta a un Comune, resta con l'aliquota ordinaria.

## Cosa segnalano i controlli

Ogni segnalazione riporta la regola ufficiale, un messaggio e la posizione nell'XML. I messaggi sono in inglese e citano i termini EN 16931 (BT-…). Con il numero civico nella stessa riga della via, per esempio:

```text
error [BR-IT] BR-IT-DC-141: [BR-IT-DC-141] If BT-40 (Seller country code) is IT, BT-36 (Seller address line 2) must contain the house number or the acronym "s.n.c." (no house number). Value: "". (…/ram:SellerTradeParty/ram:PostalTradeAddress, line 1)
```

Ogni segnalazione è un aiuto: indica ciò che verrebbe scartato, quando correggere non costa ancora nulla. ZeRechnung controlla anche la cifra di controllo della partita IVA e il carattere di controllo del codice fiscale, e in caso di errore di battitura indica quello giusto:

```text
warning [BR-IT] IT-PIVA-02: [IT-PIVA-02] The check digit of the Partita IVA in the Seller VAT identifier (BT-31) should be 3, not 0; value: "12345678900". (…/ram:SpecifiedTaxRegistration/ram:ID, line 1)
```

Su una fattura che non si dichiara CIUS-IT, le regole italiane si applicano con `Rules: validate.Default | validate.Italy`.

Un file FatturaPA è controllato rispetto al suo schema XSD e ai 40 controlli dello SdI sul contenuto che non richiedono i suoi dati (appendice 1 delle specifiche tecniche 1.9.1 e 1.10), con i codici di errore dello SdI: partita IVA e codice fiscale, codice destinatario, aliquote e nature, totali delle righe e dei riepiloghi, date e numeri, ritenuta e cassa, soggetti secondo il tipo di documento. Una riga il cui totale non è il prezzo per la quantità, per esempio, sarebbe scartata:

```text
error [SDI] 00423: PrezzoTotale 900.02 of line 1 is not PrezzoUnitario 500.00, with its discounts and supplements, times Quantita 2.00: 900.00 (…/DatiBeniServizi/DettaglioLinee[1]/PrezzoTotale, line 136)
```

La data della fattura si confronta con `validate.Options.ReceivedAt`, l'ora corrente se vuoto (00403).

## Ricevere una fattura

```go
inv, err := fatturapa.Parse(xml)     // la prima fattura del file
invs, err := fatturapa.ParseAll(xml) // tutte le fatture di un lotto
```

La lettura è tollerante: qualsiasi prefisso di namespace, elementi sconosciuti conservati e riscritti, valori malformati segnalati con il loro percorso e la riga. La firma XAdES viene ignorata; un file firmato `.p7m` si apre prima con `fatturapa.Unwrap` (vedi [Firmare e verificare](#firmare-e-verificare)).

Per controllare la struttura di una FatturaPA, passala a `validate.XML`: ZeRechnung riconosce il documento (FPA12 o FPR12) e lo controlla rispetto allo schema XSD 1.2.4 dell'Agenzia delle Entrate. Lo schema 1.2.3, in vigore fino al 10/01/2027, differisce solo per il regime fiscale RF21, che viene quindi accettato.

```go
r := validate.XML(xml, nil)
fmt.Println(r.Valid()) // true se lo schema non segnala errori
```

Per controllare con le regole della CIUS-IT una FatturaPA, convertila in UBL (`ubl.Marshal`) e passala a `validate.XML`: per un cedente in Italia, la fattura UBL è domestica e porta nelle estensioni italiane (appendice 4.2) i dati FatturaPA che vi trovano posto, controllati anche con le regole BR-IT-DE. Riconvertita con `fatturapa.Marshal`, ridà questi dati. Dettagli su [[Reading invoices|Reading-invoices#fatturapa]] (in inglese).

## Firmare e verificare

Lo SdI accetta file FatturaPA firmati in CAdES (`.xml.p7m`) o in XAdES (firma *enveloped*, ultimo figlio di `FatturaElettronica`), entrambi in Baseline B. Per una fattura alla PA (FPA12) la firma elettronica qualificata è obbligatoria; tra privati è facoltativa, ma se c'è lo SdI la verifica. La chiave firma solo un'impronta: può restare nella smart card, nell'HSM o nel servizio di firma remota.

```go
opts := &fatturapa.SignOptions{Signer: chiave, Chain: []*x509.Certificate{certificato, caEmittente}}
p7m, err := fatturapa.SignCAdES(xml, opts)                          // oppure SignXAdES
nome, err := fatturapa.FileName("IT", "01234567890", "00001", true) // IT01234567890_00001.xml.p7m
```

Alla ricezione, `fatturapa.Unwrap` apre il file (DER, base64, buste annidate, XAdES) e restituisce la fattura solo se ogni firma è valida. `fatturapa.VerifySignature` applica i controlli di ricezione dello SdI (specifiche tecniche 1.8.4, §5.1.1) e li segnala con i loro codici:

```go
report := fatturapa.VerifySignature(p7m, &fatturapa.VerifyOptions{
	Roots: caQualificate, // nessun download: le CA di fiducia le fornisci tu
	OCSP:  risposte,      // oppure CRLs
	At:    ricezione,     // il momento in cui lo SdI ha ricevuto il file
	Name:  nome,
})
```

| Codice | Controllo |
|---|---|
| 00001 | nome del file non conforme, o estensione che non corrisponde al formato della firma |
| 00100 | certificato di firma scaduto |
| 00101 | certificato di firma revocato o sospeso, secondo le CRL e le risposte OCSP fornite |
| 00102 | firma non valida: il file non corrisponde a ciò che è stato firmato |
| 00103 | firma senza riferimento temporale |
| 00104 | CA non tra quelle di fiducia |
| 00105 | riferimento temporale successivo alla ricezione |
| 00107 | certificato di firma non valido |

Le regole IT-SIG-01…07 di ZeRechnung segnalano inoltre un file non firmato (errore per una FPA12), un certificato non qualificato o di sigillo elettronico, la fiducia o la revoca non verificate, una firma che non è Baseline B e un contenuto che non è FatturaPA. OpenSSL, xmlsec1 ed EU DSS verificano in CI i file firmati da ZeRechnung, e ZeRechnung verifica quelli che firmano loro.

## Riga di comando

```bash
go install github.com/ritoon/zerechnung/cmd/zerechnung@latest
zerechnung json fattura-12-2026.xml
zerechnung validate fattura-12-2026.xml
```

```text
Format: FatturaPA FPR12
0 error(s), 0 warning(s)
```

`zerechnung json` legge FatturaPA, anche firmata in CAdES (`.xml.p7m`), CII e UBL e stampa il modello in JSON, un array per un lotto. `zerechnung validate` controlla le fatture CII e UBL e lo schema dei documenti FatturaPA; termina con il codice 1 in caso di errori, quindi si può usare così com'è in una pipeline di integrazione continua.

Lo schema vuole le date nel formato AAAA-MM-GG. Una data scritta 20/11/2026, come si usa sulla carta, viene segnalata con il campo e la riga:

```text
error [syntax] XSD-TYPE: Data: value "20/11/2026" is not a valid p:DataFatturaType (/p:FatturaElettronica/FatturaElettronicaBody/DatiGenerali/DatiGeneraliDocumento/Data, line 65)
```

## Corrispondenze

| Sulla tua fattura | Termine EN 16931 | Campo ZeRechnung |
|---|---|---|
| Partita IVA | BT-31, BT-48 | `Party.VATID` |
| Codice fiscale | BT-30, BT-47 (schema 0210, `invoice.SchemeCodiceFiscale`) | `Party.LegalRegistration` |
| Codice destinatario | BT-49 (schema 0205, `invoice.SchemeCodiceDestinatario`) | `Buyer.ElectronicAddress` |
| PEC del destinatario | BT-49 (schema 0202, `invoice.SchemePEC`) | `Buyer.ElectronicAddress` |
| Codice univoco ufficio IPA | BT-49 (schema 0201, `invoice.SchemeIPA`) | `Buyer.ElectronicAddress` |
| Numero civico | BT-36 | `Address.Line2` |
| Provincia | BT-39 | `Address.CountrySubdivision` |
| CIG / CUP | BT-17 / BT-11, con il contratto (BT-12) o, senza contratto, con l'ordine (BT-13) | `AdditionalDocuments` (tipo 50) / `ProjectReference` |
| Regime fiscale | — | `Seller.Italy.TaxRegime` |
| Ritenuta d'acconto | — | `Italy.Withholdings`, `Line.Italy.Withholding` |
| Cassa previdenziale | BG-21 | `AllowanceCharge` con motivo `TC01`…`TC22` |
| Bollo virtuale | — | `Italy.StampDuty` |
| Natura | BT-160, BT-161, BT-120 | attributo `NATURA`, `VATBreakdown.ExemptionReason` |

## Cosa ZeRechnung non fa

- Non invia le fatture allo SdI e non gestisce le ricevute e le notifiche dello SdI.
- Dei controlli dello SdI sul contenuto della fattura applica solo quelli che non richiedono i suoi dati: non rileva i file e le fatture duplicati (00002, 00404), i codici destinatario inesistenti o non attivi (00311, 00312), né la coerenza dei codici fiscali con l'Anagrafe tributaria (00320-00327), di cui controlla solo formato e carattere di controllo, né le dichiarazioni d'intento invalidate (00477). Le regole della CIUS-IT si applicano alla versione CII o UBL della fattura.
- Firma solo in Baseline B, senza marca temporale, e non scarica nulla: CA di fiducia, CRL e risposte OCSP le fornisce chi chiama. `fatturapa.Marshal` scrive una fattura per file.
- Le estensioni italiane della fattura domestica UBL (appendice 4.2) portano solo una parte dei dati FatturaPA: `ubl.Marshal` segnala come persi, con `Strict`, quelli che non vi trovano posto (coordinate bancarie, codici CIG e CUP oltre a BT-17 e BT-11, ora della consegna…).
- Le limitazioni comuni a tutti i paesi sono su [[Coverage and accuracy|Coverage-and-accuracy#limitations]] (in inglese).

## Per approfondire

- [Agenzia delle Entrate, fatturazione elettronica: specifiche tecniche](https://www.agenziaentrate.gov.it/portale/fatturazione-elettronica-e-dati-fatture-transfrontaliere-new)
- [FatturaPA, formato e documentazione](https://www.fatturapa.gov.it/it/norme-e-regole/documentazione-fattura-elettronica/formato-fatturapa/)
- [Specifiche tecniche del Sistema di Interscambio 1.8.4](https://www.fatturapa.gov.it/export/documenti/Specifiche-tecniche-relative-al-Sistema-di-Interscambio-versione-1.8.4.pdf)
- In questo wiki: [[Reading invoices|Reading-invoices]] e [[Validating invoices|Validating-invoices]] (in inglese), le altre [[guide per paese|Guides-par-pays]].
