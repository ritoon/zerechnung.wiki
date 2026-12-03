Esta guía es para quien emite o recibe facturas en España: empresas de software, desarrolladores de programas de facturación y de ERP, despachos profesionales y departamentos de administración. Usa los términos que conoces de Facturae, de FACe y de la Agencia Tributaria, y parte de situaciones de todos los días, de la factura a un ayuntamiento a la minuta de una asesora fiscal.

Desde el 15 de enero de 2015, los proveedores de las administraciones públicas españolas presentan sus facturas electrónicas en Facturae, a través de FACe o del punto general de entrada de cada administración, y desde 2017 muchas empresas llevan sus libros registro del IVA en la sede de la Agencia Tributaria con el SII, en un plazo de cuatro días hábiles. Quien factura a las administraciones españolas trabaja por tanto desde hace años con la factura estructurada, la firma electrónica y los códigos DIR3, una experiencia que servirá para la factura electrónica entre empresas de la ley «Crea y Crece». ZeRechnung la tiene en cuenta: lee y escribe Facturae con sus datos propios, retenciones, centros administrativos y anticipos incluidos, lo comprueba con el esquema XSD de su versión y lo convierte a UBL y CII, otras dos de las sintaxis admitidas entre empresas.

## Índice

- [En resumen](#en-resumen)
- [Una factura a un ayuntamiento por FACe](#una-factura-a-un-ayuntamiento-por-face)
- [Firmar la factura](#firmar-la-factura)
- [Honorarios con retención de IRPF y anticipo](#honorarios-con-retención-de-irpf-y-anticipo)
- [Convertir entre Facturae, UBL y CII](#convertir-entre-facturae-ubl-y-cii)
- [Qué señalan los controles](#qué-señalan-los-controles)
- [Recibir una factura](#recibir-una-factura)
- [Línea de comandos](#línea-de-comandos)
- [UBL de la solución pública de la AEAT](#ubl-de-la-solución-pública-de-la-aeat)
- [Registros VERI\*FACTU y código QR](#registros-verifactu-y-código-qr)
- [TicketBAI en el País Vasco](#ticketbai-en-el-país-vasco)
- [Correspondencias](#correspondencias)
- [Lo que ZeRechnung no hace](#lo-que-zerechnung-no-hace)
- [Para saber más](#para-saber-más)

## En resumen

| Quién | Desde cuándo | Qué |
|---|---|---|
| Proveedores de las administraciones públicas | 15/01/2015 | Factura electrónica en Facturae, presentada en FACe; cada administración puede excluir las facturas de hasta 5.000 € |
| Empresas con una facturación anual superior a 8 millones de euros | 06/10/2027 | Factura electrónica entre empresas (B2B) y comunicación de los estados de la factura |
| Las demás empresas y los profesionales | 06/10/2028 | Factura electrónica entre empresas; los estados de la factura de las personas físicas, desde el 06/10/2029 |

Facturae 3.2.2 es la versión vigente, y las versiones 3.2 y 3.2.1 se siguen recibiendo. La factura entre empresas sigue el modelo EN 16931 en una de cuatro sintaxis, UBL, CII, EDIFACT o Facturae (Real Decreto 238/2026, art. 7.1); la solución pública y gratuita de la AEAT usa UBL. VERI\*FACTU, los sistemas informáticos de facturación (Real Decreto 1007/2023), es otro proyecto: sus fechas legales son hoy el 01/01/2027 para las sociedades y el 01/07/2027 para los demás, y el Gobierno anunció el 05/10/2026 un aplazamiento a octubre de 2028, todavía no publicado. Fuentes y fechas en [[Normes européennes par pays|Normes-européennes-par-pays#espagne-es]] (en francés).

ZeRechnung prepara la factura, la firma en XAdES-EPES según la política de firma de Facturae y comprueba las que recibes, firma incluida. También lee y escribe el UBL de la solución pública de la AEAT con sus términos españoles, los registros VERI\*FACTU y los ficheros TicketBAI de Álava, Bizkaia y Gipuzkoa. El envío a FACe, a tu plataforma, a la AEAT o a tu diputación foral corre de tu cuenta o de tu proveedor.

El paquete `facturae` llegó a la rama `main` después de la versión v0.1.0: mientras no se publique una versión nueva, instala ZeRechnung desde `main`.

```bash
go get github.com/ritoon/zerechnung@main
```

## Una factura a un ayuntamiento por FACe

Soluciones Informáticas del Centro S.L. (SoluCentro), de Madrid, mantiene el programa de gestión de expedientes del Ayuntamiento de Villa Ejemplo. En noviembre factura la licencia anual y una jornada de formación para el personal municipal. Iker Etxeberria, responsable de facturación, presenta la factura en FACe, que pide los tres códigos DIR3 del ayuntamiento: la oficina contable, el órgano gestor y la unidad tramitadora.

```go
package main

import (
	"fmt"
	"log"
	"os"
	"time"

	"github.com/ritoon/zerechnung/facturae"
	"github.com/ritoon/zerechnung/invoice"
)

func main() {
	d := invoice.MustDecimal
	ayuntamiento := invoice.Address{Line1: "Plaza Mayor 1", PostCode: "28999", City: "Villa Ejemplo", CountrySubdivision: "Madrid", CountryCode: "ES"}
	inv := &invoice.Invoice{
		Profile:   invoice.ProfileEN16931,
		Number:    "A0042", // serie A, número 0042
		TypeCode:  invoice.TypeCommercialInvoice,
		IssueDate: invoice.NewDate(2026, time.November, 20),
		Currency:  "EUR",
		Seller: invoice.Party{
			Name:        "Soluciones Informáticas del Centro S.L.",
			TradingName: "SoluCentro",
			VATID:       "ESB12345674", // NIF B12345674
			Address:     invoice.Address{Line1: "Calle de Alcalá 100", PostCode: "28009", City: "Madrid", CountrySubdivision: "Madrid", CountryCode: "ES"},
			Contact:     &invoice.Contact{PersonName: "Iker Etxeberria", Phone: "910000000", Email: "facturacion@solucentro.example"},
			Spain: &invoice.SpainParty{
				Registration: &invoice.Registration{Location: "Madrid", Volume: "23456", Folio: "120", Sheet: "M-123456", Section: "8", Book: "0"},
			},
		},
		Buyer: invoice.Party{
			Name:    "Ayuntamiento de Villa Ejemplo",
			VATID:   "ESP2899999C", // NIF P2899999C
			Address: ayuntamiento,
			Spain: &invoice.SpainParty{
				Centres: []invoice.AdministrativeCentre{ // códigos DIR3 del ayuntamiento
					{Code: "L01999991", Role: "01", Name: "Intervención", Description: "Oficina contable", Address: ayuntamiento},
					{Code: "L01999992", Role: "02", Name: "Alcaldía", Description: "Órgano gestor", Address: ayuntamiento},
					{Code: "L01999993", Role: "03", Name: "Servicios Informáticos", Description: "Unidad tramitadora", Address: ayuntamiento},
				},
			},
		},
		ContractReference:   "CON-2025-031",
		AdditionalDocuments: []invoice.AdditionalDocument{{ID: "EXP-2026-007", TypeCode: "50"}}, // número de expediente
		Lines: []invoice.Line{
			{
				ID:              "1",
				Item:            invoice.Item{Name: "Licencia anual del programa de gestión de expedientes"},
				Quantity:        d("1"),
				UnitCode:        "C62",
				NetPrice:        d("1200.00"),
				VATCategoryCode: invoice.VATStandard,
				VATRate:         d("21"),
			},
			{
				ID:              "2",
				Item:            invoice.Item{Name: "Formación del personal municipal"},
				Quantity:        d("6"),
				UnitCode:        "HUR",
				NetPrice:        d("60.00"),
				VATCategoryCode: invoice.VATStandard,
				VATRate:         d("21"),
			},
		},
		PaymentMeans: []invoice.PaymentMeans{{
			TypeCode:  invoice.PaymentSEPACreditTransfer, // transferencia
			PayeeIBAN: "ES9121000418450200051332",
		}},
		PaymentTerms:          []invoice.PaymentTerms{{DueDate: invoice.NewDate(2026, time.December, 20)}},
		RemittanceInformation: "A0042",
		Spain:                 &invoice.Spain{SeriesCode: "A"},
	}

	inv.Calculate() // importes de las líneas, totales y desglose del IVA
	xml, err := facturae.Marshal(inv, &facturae.MarshalOptions{Indent: true})
	if err != nil {
		log.Fatal(err)
	}
	if err := os.WriteFile("factura-A0042.xml", xml, 0o644); err != nil {
		log.Fatal(err)
	}
	fmt.Println("Base imponible:", inv.Totals.TaxBasisTotal, "| IVA:", inv.Totals.TaxTotal, "| Total factura:", inv.Totals.GrandTotal)
}
```

```text
Base imponible: 1560.00 | IVA: 327.60 | Total factura: 1887.60
```

En el fichero Facturae escrito por `facturae.Marshal` encuentras los bloques que conoces:

```xml
<BuyerParty>
  <TaxIdentification>
    <PersonTypeCode>J</PersonTypeCode>
    <ResidenceTypeCode>R</ResidenceTypeCode>
    <TaxIdentificationNumber>P2899999C</TaxIdentificationNumber>
  </TaxIdentification>
  <AdministrativeCentres>
    <AdministrativeCentre>
      <CentreCode>L01999991</CentreCode>
      <RoleTypeCode>01</RoleTypeCode>
      <Name>Intervención</Name>
      <AddressInSpain>
        <Address>Plaza Mayor 1</Address>
        <PostCode>28999</PostCode>
        <Town>Villa Ejemplo</Town>
        <Province>Madrid</Province>
        <CountryCode>ESP</CountryCode>
      </AddressInSpain>
      <CentreDescription>Oficina contable</CentreDescription>
    </AdministrativeCentre>
    <!-- … órgano gestor (02) y unidad tramitadora (03) -->
  </AdministrativeCentres>
<!-- … -->
<InvoiceHeader>
  <InvoiceNumber>0042</InvoiceNumber>
  <InvoiceSeriesCode>A</InvoiceSeriesCode>
  <InvoiceDocumentType>FC</InvoiceDocumentType>
  <InvoiceClass>OO</InvoiceClass>
</InvoiceHeader>
<InvoiceIssueData>
  <IssueDate>2026-11-20</IssueDate>
  <InvoiceCurrencyCode>EUR</InvoiceCurrencyCode>
  <TaxCurrencyCode>EUR</TaxCurrencyCode>
  <LanguageName>es</LanguageName>
  <FileReference>EXP-2026-007</FileReference>
  <ReceiverContractReference>CON-2025-031</ReceiverContractReference>
</InvoiceIssueData>
```

Qué contiene el ejemplo, y dónde:

- **Serie y número**: el número de la factura (BT-1) es la serie seguida del número. `Spain.SeriesCode` indica la serie, y ZeRechnung escribe `InvoiceSeriesCode` A e `InvoiceNumber` 0042.
- **NIF**: es el identificador de IVA (BT-31, BT-48) con el prefijo ES, que Facturae escribe sin prefijo en `TaxIdentificationNumber`. El tipo de persona (J, jurídica) y la residencia (R, residente en España) se deducen de la parte.
- **Datos registrales**: tomo, folio, hoja y sección del Registro Mercantil van en el bloque nacional del emisor (`Seller.Spain.Registration`), que se escribe como `RegistrationData`.
- **Códigos DIR3**: los centros administrativos del ayuntamiento (`Buyer.Spain.Centres`), cada uno con su papel: 01 la oficina contable, 02 el órgano gestor, 03 la unidad tramitadora. Los indica la administración destinataria, normalmente en el pedido o en el contrato.
- **Expediente y contrato**: el número de expediente es la referencia de la licitación (BT-17, documento de tipo 50) y se escribe en `FileReference`; la referencia del contrato (BT-12) en `ReceiverContractReference`. Los dos elementos existen desde Facturae 3.2.2.
- **Pago**: la transferencia (BT-81, código 58) se escribe con la forma de pago 04 de Facturae, junto con el IBAN y el vencimiento (BT-9). El importe del vencimiento es el importe a pagar (BT-115), y la referencia de la transferencia (BT-83) va en `PaymentReconciliationReference`.

`Calculate` hace las cuentas con decimales exactos, y `facturae.Marshal` deduce de ellas los totales de Facturae (`InvoiceTotal`, `TotalOutstandingAmount`, `TotalExecutableAmount`). Los datos que solo Facturae prevé, como los códigos DIR3, están en bloques nacionales tipados (`inv.Spain`, `Party.Spain`, `Line.Spain`…): nada se pierde, e `inv.NationalData()` los enumera. Antes de presentarla en FACe, la factura se firma: véase [Firmar la factura](#firmar-la-factura).

## Firmar la factura

FACe solo recibe facturas firmadas, y entre empresas la factura lleva una firma electrónica avanzada (Real Decreto 238/2026, art. 7.3). `facturae.Sign` firma el documento en XAdES-EPES según la política de firma de Facturae v3.1: una firma *enveloped*, último hijo de `fe:Facturae`, con la hora de la firma, el certificado del firmante, la política, el papel del firmante y `ds:KeyInfo` firmado.

```go
xml, err := facturae.Marshal(inv, nil)
if err != nil {
	log.Fatal(err)
}
signed, err := facturae.Sign(xml, &facturae.SignOptions{
	Signer: key,                                     // crypto.Signer: tarjeta, HSM o servicio remoto
	Chain:  []*x509.Certificate{cert, intermediate}, // el certificado del firmante primero
})
```

- **Papel del firmante**: el que indica `InvoiceIssuerType` (`EM` emisor, `RE` receptor, `TE` tercero), y `emisor` si no indica nada. `SignOptions.Role` lo fija.
- **Clave**: un `crypto.Signer`, RSA (PKCS#1 v1.5, o RSA-PSS con `PSS`) o ECDSA, siempre con SHA-256. La clave solo firma un resumen: puede quedarse en una tarjeta criptográfica, un HSM o un servicio de firma remota.
- **Certificado**: la política pide un certificado reconocido. `Sign` no lo comprueba; `VerifySignature` lo señala al recibir la factura (ES-SIG-13 si no es cualificado, ES-SIG-14 si es un sello de empresa).
- **Después de firmar**: la firma cubre todo el documento, y cualquier cambio la rompe, también volver a escribirlo con `facturae.Marshal`. Firma siempre el documento definitivo.

ZeRechnung escribe el formato básico de la política (XAdES-EPES). Su segundo formato, XAdES-X-L, con sello de tiempo y datos de validación, no está implementado: el sello pediría una llamada a una autoridad de sellado de tiempo, y el paquete no hace ninguna llamada de red.

## Honorarios con retención de IRPF y anticipo

Lucía Martínez Ruiz es asesora fiscal por cuenta propia en Valencia. Lleva la fiscalidad de Distribuciones Mediterráneo S.A., de Barcelona, que le pagó un anticipo de 100,00 € el 15 de octubre. Su minuta de octubre lleva el IVA al 21 % y la retención del IRPF del 15 %, que la empresa ingresa en Hacienda a cuenta del impuesto de Lucía:

```go
d := invoice.MustDecimal
inv := &invoice.Invoice{
	Profile:   invoice.ProfileEN16931,
	Number:    "2026-118",
	TypeCode:  invoice.TypeCommercialInvoice,
	IssueDate: invoice.NewDate(2026, time.November, 5),
	Currency:  "EUR",
	Seller: invoice.Party{
		Name:    invoice.SpanishName("Lucía", "Martínez", "Ruiz"),
		VATID:   "ES12345678Z", // NIF 12345678Z
		Address: invoice.Address{Line1: "Calle Mayor 5, 2º B", PostCode: "46001", City: "Valencia", CountrySubdivision: "Valencia", CountryCode: "ES"},
		Contact: &invoice.Contact{Phone: "600000000", Email: "lucia@asesoria.example"},
		Spain:   &invoice.SpainParty{GivenName: "Lucía", FirstSurname: "Martínez", SecondSurname: "Ruiz"}, // persona física
	},
	Buyer: invoice.Party{
		Name:    "Distribuciones Mediterráneo S.A.",
		VATID:   "ESA28000008", // NIF A28000008
		Address: invoice.Address{Line1: "Avenida Diagonal 200", PostCode: "08018", City: "Barcelona", CountrySubdivision: "Barcelona", CountryCode: "ES"},
	},
	Lines: []invoice.Line{{
		ID:              "1",
		Item:            invoice.Item{Name: "Honorarios por asesoramiento fiscal (octubre de 2026)"},
		Quantity:        d("1"),
		UnitCode:        "C62",
		NetPrice:        d("1000.00"),
		VATCategoryCode: invoice.VATStandard,
		VATRate:         d("21"),
	}},
	PaymentMeans: []invoice.PaymentMeans{{
		TypeCode:  invoice.PaymentSEPACreditTransfer,
		PayeeIBAN: "ES9121000418450200051332",
		Spain:     &invoice.SpainPayment{Amount: d("960.00")}, // importe del vencimiento: retención y anticipo deducidos
	}},
	PaymentTerms: []invoice.PaymentTerms{{DueDate: invoice.NewDate(2026, time.December, 5)}},
	Spain: &invoice.Spain{
		Withholdings: []invoice.SpainTax{{ // retención del IRPF, 15 %
			Type:        invoice.SpanishIRPF,
			Rate:        d("15.00"),
			TaxableBase: d("1000.00"),
			Amount:      d("150.00"),
		}},
		PaymentsOnAccount: []invoice.PaymentOnAccount{{Date: invoice.NewDate(2026, time.October, 15), Amount: d("100.00")}},
	},
}
inv.Totals.PaidAmount = d("100.00") // anticipo (BT-113)

inv.Calculate()
xml, err := facturae.Marshal(inv, &facturae.MarshalOptions{Indent: true, Strict: true})
if err != nil {
	log.Fatal(err)
}
if err := os.WriteFile("factura-2026-118.xml", xml, 0o644); err != nil {
	log.Fatal(err)
}
fmt.Println("Base imponible:", inv.Totals.TaxBasisTotal, "| IVA:", inv.Totals.TaxTotal, "| Total (BT-112):", inv.Totals.GrandTotal, "| A pagar (BT-115):", inv.Totals.DuePayable)
```

```text
Base imponible: 1000.00 | IVA: 210.00 | Total (BT-112): 1210.00 | A pagar (BT-115): 1110.00
```

En el fichero Facturae:

```xml
<TaxesWithheld>
  <Tax>
    <TaxTypeCode>04</TaxTypeCode>
    <TaxRate>15.00</TaxRate>
    <TaxableBase>
      <TotalAmount>1000.00</TotalAmount>
    </TaxableBase>
    <TaxAmount>
      <TotalAmount>150.00</TotalAmount>
    </TaxAmount>
  </Tax>
</TaxesWithheld>
<InvoiceTotals>
  <TotalGrossAmount>1000.00</TotalGrossAmount>
  <TotalGrossAmountBeforeTaxes>1000.00</TotalGrossAmountBeforeTaxes>
  <TotalTaxOutputs>210.00</TotalTaxOutputs>
  <TotalTaxesWithheld>150.00</TotalTaxesWithheld>
  <InvoiceTotal>1060.00</InvoiceTotal>
  <PaymentsOnAccount>
    <PaymentOnAccount>
      <PaymentOnAccountDate>2026-10-15</PaymentOnAccountDate>
      <PaymentOnAccountAmount>100.00</PaymentOnAccountAmount>
    </PaymentOnAccount>
  </PaymentsOnAccount>
  <TotalOutstandingAmount>960.00</TotalOutstandingAmount>
  <TotalPaymentsOnAccount>100.00</TotalPaymentsOnAccount>
  <TotalExecutableAmount>960.00</TotalExecutableAmount>
</InvoiceTotals>
<!-- … -->
<Installment>
  <InstallmentDueDate>2026-12-05</InstallmentDueDate>
  <InstallmentAmount>960.00</InstallmentAmount>
  <PaymentMeans>04</PaymentMeans>
  <AccountToBeCredited>
    <IBAN>ES9121000418450200051332</IBAN>
  </AccountToBeCredited>
</Installment>
```

- **Persona física**: `invoice.SpanishName` compone el nombre (BT-27), y el bloque nacional da el nombre y los dos apellidos por separado. ZeRechnung escribe entonces `Individual`, con `Name`, `FirstSurname` y `SecondSurname`, y el tipo de persona F.
- **Retención del IRPF**: el bloque nacional `Spain.Withholdings`, con el tipo de impuesto 04 (`invoice.SpanishIRPF`), escrito en `TaxesWithheld`. La retención puede figurar también en cada línea (`Line.Spain.Withholdings`).
- **Anticipo**: el importe ya pagado (BT-113, `Totals.PaidAmount`) y su detalle con la fecha (`Spain.PaymentsOnAccount`).
- **Totales de Facturae**: el total de la factura (`InvoiceTotal`) descuenta la retención, 1.000,00 € + 210,00 € − 150,00 € = 1.060,00 €, y el total a pagar (`TotalOutstandingAmount`) y el total a ejecutar (`TotalExecutableAmount`) descuentan además el anticipo: 960,00 €. ZeRechnung los deduce; no hace falta darlos.
- **Importe del vencimiento**: EN 16931 no descuenta retenciones del importe a pagar (BT-115), que es el total menos el anticipo, 1.110,00 €. Por eso el importe que Lucía cobra, 960,00 €, se da en `PaymentMeans.Spain.Amount`; sin él, ZeRechnung escribiría 1.110,00 € en `InstallmentAmount`.
- **Modo estricto**: con `Strict`, `facturae.Marshal` falla si la factura lleva datos que Facturae no puede llevar. Aquí no hay ninguno.

## Convertir entre Facturae, UBL y CII

Entre empresas se admiten cuatro sintaxis, y las plataformas convierten de una a otra (Real Decreto 238/2026, art. 7.2). No hay una correspondencia oficial entre Facturae y EN 16931: ZeRechnung sigue la suya, descrita en la documentación del paquete `facturae` (sección *Mapping*). Las conversiones pasan por el mismo modelo, `invoice.Invoice`.

### De Facturae a UBL o CII

La minuta de Lucía Martínez Ruiz, escrita en UBL:

```go
inv, err := facturae.Parse(xml) // factura-2026-118.xml
if err != nil {
	log.Fatal(err)
}
_, err = ubl.Marshal(inv, &ubl.MarshalOptions{Strict: true})
fmt.Println(err) // los datos que UBL no puede llevar

out, err := ubl.Marshal(inv, nil) // sin Strict, esos datos se omiten
if err != nil {
	log.Fatal(err)
}
fmt.Println(validate.XML(out, nil)) // reglas EN 16931 sobre la versión UBL
```

```text
ubl: UBL cannot carry 6 business terms: EXT Spain.Withholdings, EXT Spain.PaymentsOnAccount, EXT Seller.Spain.GivenName, EXT Seller.Spain.FirstSurname, EXT Seller.Spain.SecondSurname, EXT PaymentMeans[0].Spain.Amount
valid: no finding
```

Con `cii.Marshal`, las pérdidas señaladas son las mismas, y el CII también pasa las reglas EN 16931. Los datos señalados son los de los bloques nacionales, que EN 16931 no prevé: la retención, el detalle del anticipo (su importe sigue en BT-113), el nombre y los apellidos por separado (el nombre completo sigue en BT-27) y el importe del vencimiento. El UBL dice por tanto que el importe a pagar es 1.110,00 €. El UBL de la solución pública de la AEAT prevé las retenciones (BT-ES-17), pero ZeRechnung aún no lo escribe.

### De UBL a Facturae

El programa de facturación de SoluCentro escribe UBL según Peppol BIS Billing 3.0, el formato que usa con sus clientes privados. Para el ayuntamiento, Iker Etxeberria parte de la factura UBL que genera el programa, le añade los códigos DIR3 y la escribe en Facturae:

```go
inv, err := ubl.Parse(data) // factura-A0043.ubl.xml
if err != nil {
	log.Fatal(err)
}
ayuntamiento := inv.Buyer.Address
inv.Buyer.Spain = &invoice.SpainParty{Centres: []invoice.AdministrativeCentre{
	{Code: "L01999991", Role: "01", Name: "Intervención", Description: "Oficina contable", Address: ayuntamiento},
	{Code: "L01999992", Role: "02", Name: "Alcaldía", Description: "Órgano gestor", Address: ayuntamiento},
	{Code: "L01999993", Role: "03", Name: "Servicios Informáticos", Description: "Unidad tramitadora", Address: ayuntamiento},
}}
inv.Spain = &invoice.Spain{SeriesCode: "A"} // A0043: serie A, número 0043

_, err = facturae.Marshal(inv, &facturae.MarshalOptions{Strict: true})
fmt.Println(err) // los datos que Facturae no puede llevar

out, err := facturae.Marshal(inv, &facturae.MarshalOptions{Indent: true}) // sin Strict, esos datos se omiten
if err != nil {
	log.Fatal(err)
}
fmt.Println(validate.XML(out, nil).Valid())
```

```text
facturae: Facturae cannot carry 5 business terms: BT-34, BT-49, BT-20, BT-10, BT-23
true
```

- Facturae no tiene sitio para las direcciones electrónicas de Peppol (BT-34, BT-49), las condiciones de pago en texto libre (BT-20; el vencimiento, BT-9, sí pasa), la referencia del comprador (BT-10) ni el proceso de negocio (BT-23).
- Cuando los bloques nacionales están vacíos, `facturae.Marshal` deduce los valores de Facturae de los campos EN 16931: el tipo y la residencia de cada parte, el tipo de impuesto a partir de la categoría de IVA, la unidad de medida y la forma de pago.
- Una nota de crédito (BT-3 381) se escribe como factura rectificativa (clase OR) con los importes en negativo y un bloque `Corrective` deducido (motivo 16, base imponible; método 01 o 02). Se lee después como factura corregida (384).
- La conversión a FatturaPA funciona igual: con `Strict`, `fatturapa.Marshal` señala los datos españoles como pérdidas `EXT`.

## Qué señalan los controles

`validate.XML` reconoce un documento Facturae por el espacio de nombres de su raíz y lo comprueba con el esquema XSD de su versión (3.2, 3.2.1 o 3.2.2), publicado en facturae.gob.es. Cada incidencia indica la regla, un mensaje y su posición en el XML; los mensajes están en inglés. Para la factura de SoluCentro:

```go
r := validate.XML(xml, nil)
fmt.Print(r)
fmt.Println("válida:", r.Valid())
```

```text
warning [syntax] FE-02: Facturae 3.2.2 is not a syntax of EN 16931: only the XML schema of its version and the readability of its values are checked (FE-01), not the EN 16931 or national rules. Convert it to UBL or CII (package facturae) to check the EN 16931 rules on its data. (/fe:Facturae, line 2)
válida: true
```

- **FE-02** es un aviso, no un error: recuerda que Facturae no es una sintaxis de EN 16931. Sus reglas se aplican a la versión UBL o CII de la factura, como en [Convertir entre Facturae, UBL y CII](#convertir-entre-facturae-ubl-y-cii).
- **FE-01** señala un valor que ZeRechnung no puede leer (un importe, un tipo, una fecha, un código de país, una forma de pago) o un documento sin cabecera, sin partes o sin factura.
- Las reglas **XSD-…** son las del esquema: elementos obligatorios, valores admitidos, número de decimales.

Si falta el NIF del ayuntamiento (`Buyer.VATID` vacío), `facturae.Marshal` escribe igualmente el documento, con el elemento vacío, para que la validación lo señale en su sitio:

```text
error [syntax] XSD-TYPE: TaxIdentificationNumber: value "" has a length out of the bounds of xs:string (/fe:Facturae/Parties/BuyerParty/TaxIdentification/TaxIdentificationNumber, line 58)
warning [syntax] FE-02: Facturae 3.2.2 is not a syntax of EN 16931: only the XML schema of its version and the readability of its values are checked (FE-01), not the EN 16931 or national rules. Convert it to UBL or CII (package facturae) to check the EN 16931 rules on its data. (/fe:Facturae, line 2)
válida: false
```

Cada incidencia es una ayuda: indica lo que se rechazaría, cuando corregirlo todavía no cuesta nada. No hay un juego de reglas español: las reglas de negocio de la AEAT (versión 0.1 del 19/11/2026) son un borrador sin códigos de error ni schematron, y la comprobación del NIF no está publicada. ZeRechnung no comprueba por tanto la letra o el dígito de control del NIF.

Con el juego de reglas opcional `validate.FACe`, `validate.XML` exige además la firma y la comprueba como a la recepción en FACe, con las reglas ES-SIG-01 a ES-SIG-15: firma ausente o no válida, política de firma, hora de la firma, papel del firmante y su coherencia con `InvoiceIssuerType`, `ds:KeyInfo` no firmado, validez, cadena, revocación y cualificación del certificado. El certificado se comprueba contra las raíces de `Options.Trust`; sin raíces, la cadena no se comprueba.

```go
r := validate.XML(signed, &validate.Options{
	Rules: validate.Default | validate.FACe,
	Trust: validate.TrustOptions{Roots: raices}, // p. ej. la lista de confianza española
})
```

## Recibir una factura

```go
inv, err := facturae.Parse(xml)     // la primera factura del fichero
invs, err := facturae.ParseAll(xml) // todas las facturas de un lote
```

ZeRechnung lee las versiones 3.2, 3.2.1 y 3.2.2, que reconoce por el espacio de nombres de la raíz. La lectura es tolerante: cualquier prefijo de espacio de nombres, elementos desconocidos conservados y reescritos, valores mal formados señalados con su ruta y su línea. La firma no forma parte de la factura: `Parse` la ignora y no la conserva. En un lote, cada factura leída lleva la cabecera del fichero y las partes; `Parse` lee solo la primera y lo señala.

Los datos propios de Facturae están en los bloques nacionales. Para la factura de SoluCentro:

```go
for _, c := range inv.Buyer.Spain.Centres {
	fmt.Println(c.Role, c.Code, c.Description)
}
fmt.Println(inv.NationalData())
```

```text
01 L01999991 Oficina contable
02 L01999992 Órgano gestor
03 L01999993 Unidad tramitadora
[EXT Spain.SeriesCode EXT Seller.Spain.Registration EXT Buyer.Spain.Centres]
```

La firma se lee y se comprueba aparte:

```go
sig, err := facturae.ReadSignature(xml) // integridad, firmante, hora, política, papel
r := facturae.VerifySignature(xml, &facturae.VerifyOptions{Roots: raices, At: recibida})
```

`ReadSignature` acepta también las firmas de otras herramientas: XAdES 1.3.2 y 1.2.2, y las propiedades de EN 319 132-1. Una firma en SHA-1 se rechaza, salvo en los resúmenes de la política y del certificado.

Para comprobar las reglas EN 16931 sobre una factura recibida, conviértela a UBL o CII y pásala a `validate.XML`. Detalles en [[Reading invoices|Reading-invoices#facturae]] y [[Validating invoices|Validating-invoices#facturae-documents]] (en inglés).

## Línea de comandos

```bash
go install github.com/ritoon/zerechnung/cmd/zerechnung@main
zerechnung json factura-A0042.xml
zerechnung validate factura-A0042.xml
```

```text
Format: Facturae 3.2.2
warning [syntax] FE-02: Facturae 3.2.2 is not a syntax of EN 16931: only the XML schema of its version and the readability of its values are checked (FE-01), not the EN 16931 or national rules. Convert it to UBL or CII (package facturae) to check the EN 16931 rules on its data. (/fe:Facturae, line 2)
0 error(s), 1 warning(s)
```

`zerechnung json` lee Facturae, CII, UBL y FatturaPA y escribe el modelo en JSON, un array para un lote. `zerechnung validate` comprueba el esquema de los documentos Facturae y las reglas de las facturas CII y UBL; termina con el código 1 si hay errores, y se puede usar tal cual en una cadena de integración continua. Describe además la firma de un documento Facturae (línea `Signature:`), y con `-face` la exige y la comprueba, contra las raíces del fichero PEM de `-roots` si se indica.

El esquema exige las fechas en el formato AAAA-MM-DD. Una fecha escrita 20/11/2026, como en papel, se señala con el campo y la línea:

```text
error [syntax] XSD-TYPE: IssueDate: value "20/11/2026" is not a valid xs:date (/fe:Facturae/Invoices/Invoice/InvoiceIssueData/IssueDate, line 122)
error [syntax] FE-01: invalid date "20/11/2026": parsing time "20/11/2026" as "2006-01-02": cannot parse "20/11/2026" as "2006" (/fe:Facturae/Invoices/Invoice/InvoiceIssueData/IssueDate, line 122)
```

## UBL de la solución pública de la AEAT

La solución pública y gratuita de facturación electrónica de la AEAT recibe el UBL del anexo I de la Orden HAC/1028/2026: una extensión de EN 16931:2026 con términos españoles, BT-ES y BG-ES. Cuando el identificador de especificación (BT-24) contiene `#conformant#urn:aeat.es:spfe:1.0.0:extended` (`invoice.SPFEExtension`; el identificador del anexo es `invoice.URNSPFE`), `ubl.Parse` lee esos términos y `ubl.Marshal` los escribe, en los mismos bloques que Facturae cuando el sentido es el mismo:

| Término del anexo | En el UBL | Campo ZeRechnung |
|---|---|---|
| Indicador de copia (BT-ES-1) | `cbc:CopyIndicator`, siempre escrito | `CopyIndicator` |
| Fecha de pago (BT-ES-2) | `cac:PrepaidPayment/cbc:PaidDate` | `Spain.PaymentDate` |
| Facturación por tercero (BG-ES-1, BT-ES-3 a 5) | `cac:ServiceProviderParty` del vendedor | `Spain.ThirdParty`, el mismo campo que en Facturae |
| Impuesto de un descuento o cargo (BG-ES-2, BT-ES-6 a 9; BT-ES-22 en las líneas) | `cac:AllowanceCharge/cac:TaxTotal` | `AllowanceCharge.Spain` |
| Retenciones (BT-ES-17, BG-ES-4, BT-ES-18 a 21) | `cac:WithholdingTaxTotal` | `Spain.Withholdings`, con su concepto |
| Propiedad y claves de régimen de la línea (BT-ES-23, BT-ES-24) | `cac:AdditionalItemProperty` RCAT y REGI | `Line.Spain.Property`, `Line.Spain.Regimes` |
| QR de VERI\*FACTU (BT-ES-25) | `cac:AdditionalDocumentReference` QR | `Spain.QR`, `Spain.QRType` |
| Autorizaciones (BT-ES-26) | `cac:AdditionalDocumentReference` AUT | `Spain.Authorizations` |
| Rectificación (BT-ES-27 a 29) | `cac:AdditionalDocumentReference` RECT:TIPO, RECT:MODALIDAD, RECT:IMPORTES | `Spain.Rectification` |

```go
inv := &invoice.Invoice{
	SpecificationID: invoice.URNSPFE, // BT-23 vale invoice.ProcessSPFE por defecto
	Number:          "SPFE-1",
	Seller:          invoice.Party{Name: "Vendedor SL", TaxRegistrationID: "B00000034"},
	Lines: []invoice.Line{{ID: "1", Item: invoice.Item{Name: "Servicio"},
		Spain: &invoice.SpainLine{Regimes: []invoice.SpainRegime{{Tax: "IVA", Code: "01"}}}}},
	Spain: &invoice.Spain{QR: url, QRType: "VERIFACTU"}, // la URL de verifactu.QR
	// ...
}
out, err := ubl.Marshal(inv, &ubl.MarshalOptions{Strict: true})
```

- El NIF del vendedor, del comprador y del tercero se escribe en el esquema local del anexo (`cbc:CompanyID schemeID="FC"`, `cac:TaxScheme/cbc:ID` LOC) y se lee en `Party.TaxRegistrationID`.
- El QR (BT-ES-25) es la URL que construye `verifactu.QR` y que comprueba `verifactu.ParseQR` (ver [Registros VERI\*FACTU y código QR](#registros-verifactu-y-código-qr)).
- Escrita con otro identificador, o con `cii.Marshal`, la factura pierde estos términos, y `Strict` los señala. `facturae.Marshal` conserva el tercero y las retenciones y señala lo demás. Una nota de crédito no tiene `cac:PrepaidPayment` ni `cac:WithholdingTaxTotal` en el esquema UBL: ahí la fecha de pago y las retenciones se señalan como perdidas.
- El anexo toma UBL 2.5 como referencia, y las validaciones de la AEAT (versión 0.1.1 del 24/11/2026) admiten también UBL 2.1, que es lo que escribe `ubl.Marshal`. Los suplidos (BG-34, con BT-ES-10, 11, 15, 16 y BG-ES-3, `cac:CollectionInvoiceLine`), que solo existen en UBL 2.5, se conservan como extensiones al leer y no se escriben.
- Donde el anexo publicado en el BOE y la documentación de la AEAT difieren (el tipo de proceso BT-23, la ruta de BT-ES-5), ZeRechnung sigue a la AEAT y su factura de ejemplo, que lee.
- Estas facturas reciben `EN16931-EDITION-01` y ninguna otra regla: las reglas de negocio de la AEAT (versión 0.1 del 19/11/2026) son un borrador, y la AEAT no publica XSD, schematron ni la comprobación del NIF.

## Registros VERI\*FACTU y código QR

Los sistemas informáticos de facturación (Real Decreto 1007/2023) generan un registro por cada factura que emiten (`Alta`) o anulan (`Anulacion`), encadenan cada registro con el anterior por su huella SHA-256 e imprimen en la factura un código QR cuya URL permite al destinatario cotejarla con la AEAT (Orden HAC/1177/2024). El paquete `verifactu` escribe, lee y comprueba los registros según los diseños de la AEAT (`SuministroInformacion.xsd` y `SuministroLR.xsd`, versión 1.0), calcula y comprueba sus huellas, y construye y comprueba el código QR.

```go
a := &verifactu.Alta{ID: verifactu.InvoiceID{Issuer: "89890001K", Number: "12345678/G33", Date: invoice.NewDate(2024, 1, 1)},
	Type: "F1", TaxTotal: invoice.MustDecimal("12.35"), Total: invoice.MustDecimal("123.45") /* ... */}
err := verifactu.Seal(ultimo, a)     // encadena el registro con el último del sistema y calcula su huella
err = a.Check()                      // los valores que el esquema de la AEAT no admite
doc, err := verifactu.Marshal(a, nil) // o MarshalBatch, RegFactuSistemaFacturacion
sym, err := a.QR().Symbol()          // nivel M; entre 30 y 40 mm, bajo verifactu.Heading y sobre verifactu.Legend

// Al recibirlos: la huella de cada registro, los enlaces de la cadena, el orden de los registros.
lote, err := verifactu.ParseBatch(data)
err = verifactu.Verify(lote.Records...)
q, err := verifactu.ParseQR(url) // cada parámetro que incumple la especificación, con el código de error de la AEAT
```

La huella sigue la especificación de la AEAT del 27/08/2024 (versión 0.1.2) y el código QR la del 10/12/2025 (versión 0.5.0). `Verify` calcula la huella de un registro recibido sobre el texto de sus importes y de su fecha y hora tal como están escritos, y admite un minuto de desfase entre registros (art. 7 de la Orden). Colocar el símbolo en la factura, con los textos `Heading` y `Legend`, corre de cuenta del programa de facturación.

## TicketBAI en el País Vasco

En Álava, Bizkaia y Gipuzkoa, el programa de facturación genera un fichero por cada factura antes de expedirla (`Invoice`, el fichero de alta) o de anularla (`Cancellation`), lo encadena con el de la factura anterior, lo firma en XAdES-EPES según la política de firma del territorio e imprime en la factura el código TicketBAI y un código QR que llevan al servicio de la diputación foral. El paquete `ticketbai` escribe, lee y comprueba los ficheros según los esquemas 1.2.2, los mismos en los tres territorios, los encadena y los firma, verifica sus firmas, y construye y comprueba el código TicketBAI y el código QR. `Territory` (`ticketbai.Araba`, `ticketbai.Bizkaia`, `ticketbai.Gipuzkoa`) recoge lo que cambia de un territorio a otro.

```go
err := inv.Chain(anterior)             // serie, número, fecha y 100 primeros caracteres de la firma de la factura anterior
err = inv.Check()                      // los valores que los esquemas no admiten
doc, err := ticketbai.Marshal(inv, nil)
firmado, err := ticketbai.Sign(doc, &ticketbai.SignOptions{Territory: ticketbai.Gipuzkoa, Signer: clave, Chain: certs})
f, err := ticketbai.Parse(firmado)     // relee el valor de la firma
id, err := f.(*ticketbai.Invoice).Identifier() // TBAI-NIF-DDMMAA-firma-CRC, 39 caracteres
qr, err := f.(*ticketbai.Invoice).QR(ticketbai.Gipuzkoa)
sym, err := qr.Symbol()                // nivel M, entre 30 y 40 mm, bajo el código TicketBAI

// Al recibirlos: la firma, la política del territorio, la cadena, el código QR.
s, err := ticketbai.ReadSignature(firmado)
err = s.Check(ticketbai.Gipuzkoa)
err = ticketbai.VerifyChain(facturas...)
q, err := ticketbai.ParseQR(url)       // la URL del territorio, el código TicketBAI y el CRC-8
```

| | Álava | Bizkaia | Gipuzkoa |
|---|---|---|---|
| URL del QR | `ticketbai.araba.eus/tbai/qrtbai/` | `batuz.eus/QRTBAI/` | `tbai.egoitza.gipuzkoa.eus/qr/` |
| URL del QR en pruebas | `pruebas-ticketbai.araba.eus/tbai/qrtbai/` | ninguna | `tbai.prep.gipuzkoa.eus/qr/` |
| Claves de firma | solo RSA de más de 1024 bits | RSA o ECDSA | RSA o ECDSA |
| Envío (fuera de ZeRechnung) | servicios web | LROE de Batuz, que envuelve los ficheros | servicios web |

La firma sigue la política vigente del territorio: Álava, la de 2022, y también la huella anterior, que llevan sus ejemplos; Bizkaia, la versión 1.2 de sus especificaciones (Orden Foral 601/2025); Gipuzkoa, la versión 1.2 del 19/02/2026. El código TicketBAI y el QR siguen el anexo V de las órdenes forales (Orden Foral 802/2021 de Álava, 1482/2020 de Bizkaia, 521/2020 de Gipuzkoa), con su CRC-8. Los ejemplos oficiales de Álava y de Gipuzkoa se leen, se comprueban y se reescriben idénticos, salvo el valor de la firma; las firmas de los de Álava se verifican, las de Gipuzkoa no, porque esos ficheros se modificaron después de firmarlos.

## Correspondencias

| En tu factura | Término EN 16931 | Campo ZeRechnung |
|---|---|---|
| NIF del emisor y del destinatario | BT-31, BT-48 | `Party.VATID`, con el prefijo ES |
| Serie y número | BT-1 | `Number` (serie seguida del número), `Spain.SeriesCode` |
| Fecha de operación | BT-7 | `TaxPointDate` |
| Nombre y apellidos de una persona física | BT-27, BT-44 | `Party.Name`, `Party.Spain.GivenName`, `FirstSurname`, `SecondSurname` |
| Datos del Registro Mercantil | — | `Party.Spain.Registration` |
| Códigos DIR3 (oficina contable, órgano gestor, unidad tramitadora) | — | `Buyer.Spain.Centres`, papeles 01, 02 y 03 |
| Número de expediente | BT-17 | `AdditionalDocuments` (tipo 50) |
| Referencia del contrato / del pedido | BT-12 / BT-13 | `ContractReference` / `PurchaseOrderReference` |
| IVA, IGIC, IPSI | BG-23 (categorías S, Z, E, O; L para el IGIC, M para el IPSI) | `VATBreakdown` |
| Recargo de equivalencia | — | `VATBreakdown.Spain.SurchargeRate`, `SurchargeAmount` |
| Retención del IRPF | — (BG-ES-4 en el UBL de la AEAT) | `Spain.Withholdings` (tipo 04), `Line.Spain.Withholdings` |
| Facturación por tercero | — (BG-ES-1 en el UBL de la AEAT) | `Spain.ThirdParty` |
| Clave de régimen del IVA | — (BT-ES-24 en el UBL de la AEAT) | `Line.Spain.Regimes` |
| QR de VERI\*FACTU | — (BT-ES-25 en el UBL de la AEAT) | `Spain.QR` |
| Anticipos | BT-113 | `Totals.PaidAmount`, `Spain.PaymentsOnAccount` |
| Importe del vencimiento | — (BT-115 no descuenta las retenciones) | `PaymentMeans.Spain.Amount` |
| Forma de pago (04 transferencia, 02 domiciliación…) | BT-81 | `PaymentMeans.TypeCode` (30 o 58, 49…) |
| Suplidos | — | `Spain.ReimbursableExpenses` |
| Factura rectificativa | BT-3 (384), BG-3 | `TypeCode`, `PrecedingInvoices`, `Spain.Corrective` |

## Lo que ZeRechnung no hace

- No envía las facturas a FACe, a las plataformas privadas ni a la solución pública de la AEAT, ni los ficheros TicketBAI a las diputaciones forales, y no gestiona los estados de la factura.
- No escribe el formato XAdES-X-L de la política de firma (sello de tiempo y datos de validación), no incluye la lista de confianza española y no consulta @firma: la confianza y la revocación se comprueban con las raíces, las CRL y las respuestas OCSP que le das.
- No aplica reglas españolas: las de la AEAT son todavía un borrador sin códigos de error, y la comprobación del NIF no está publicada. Facturae se comprueba con su esquema XSD y con FE-01; las reglas EN 16931 se aplican a su versión UBL o CII. El contenido de los elementos `Extensions` no se comprueba, y el de `ds:Signature` solo con `facturae.VerifySignature` o el juego `FACe`.
- Del UBL de la solución pública de la AEAT, `ubl.Marshal` escribe UBL 2.1, no UBL 2.5: no escribe los suplidos (BG-34, BG-ES-3), que solo existen en UBL 2.5, y deja los términos EN 16931 en la vinculación de la edición de 2017. No aplica las reglas de negocio de la AEAT, todavía un borrador.
- No hay una correspondencia oficial entre Facturae y EN 16931: ZeRechnung sigue la suya, y otra herramienta puede hacer otras elecciones.
- No envía los registros VERI\*FACTU a la AEAT, no los firma en XAdES (sistemas que no son VERI\*FACTU, art. 14 de la Orden HAC/1177/2024), no lleva el registro de eventos ni rellena un registro a partir de una factura `invoice.Invoice`, y no aplica las validaciones de negocio de la AEAT.
- De TicketBAI, no comprueba las validaciones de los territorios entre valores (el total frente al desglose, la dirección del destinatario que exige Gipuzkoa) ni la letra del NIF, deja la confianza en el certificado y su revocación a tu cargo, y no rellena un fichero a partir de una factura `invoice.Invoice`.
- No trata EDIFACT ni el SII. `facturae.Marshal` escribe una factura por fichero.
- Las limitaciones comunes a todos los países están en [[Coverage and accuracy|Coverage-and-accuracy#limitations]] (en inglés).

## Para saber más

- [Facturae, versión 3.2.x del formato](https://www.facturae.gob.es/formato/Paginas/version-3-2.aspx)
- [Política de firma del formato Facturae, versión 3.1](https://www.facturae.gob.es/politica_de_firma_formato_facturae/politica_de_firma_formato_facturae_v3_1.pdf)
- [FACe, punto general de entrada de facturas electrónicas](https://proveedores.face.gob.es/es)
- [BOE, Ley 25/2013, de impulso de la factura electrónica](https://www.boe.es/buscar/act.php?id=BOE-A-2013-13722)
- [BOE, Real Decreto 238/2026](https://www.boe.es/eli/es/rd/2026/03/25/238) y [Orden HAC/1028/2026](https://www.boe.es/eli/es/o/2026/10/02/hac1028)
- [AEAT, solución pública de facturación electrónica](https://sede.agenciatributaria.gob.es/Sede/todas-noticias/2026/octubre/7/solucion-publica-facturacion-electronica.html) y [BOE, anexo I de la Orden HAC/1028/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-20587)
- TicketBAI: [Diputación Foral de Gipuzkoa](https://www.gipuzkoa.eus/es/web/ogasuna/ticketbai), [Diputación Foral de Álava](https://web.araba.eus/es/hacienda/ticketbai), [Batuz (Bizkaia)](https://www.batuz.eus/)
- En este wiki: [[Reading invoices|Reading-invoices]] y [[Validating invoices|Validating-invoices]] (en inglés), las otras [[guías por país|Guides-par-pays]].
