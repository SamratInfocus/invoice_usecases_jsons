# Emteja Invoice Use-case JSONs

[![EMteja — UAE E-Invoicing](https://emteja.com/emteja-logo-v3.png)](https://emteja.com/)

This folder contains ready-to-submit External ERP invoice payloads for **Emteja** UAE PINT AE use cases.

Website: [https://emteja.com/](https://emteja.com/)

## Quick Links

- [Folder Layout](#folder-layout)
- [PINT AE Transaction Type Codes](#pint-ae-transaction-type-codes)
- [Official PINT AE Codelist Links](#official-pint-ae-codelist-links)
- [PINT AE Rules Matrix](#pint-ae-rules-matrix)
- [Correct Use-case Examples](#correct-use-case-examples)
- [External ERP Submission](#external-erp-submission)
- [Excel Upload Column Mapping](#excel-upload-column-mapping)

## Folder Layout

- `SET_1/` — original one-file-per-use-case JSON payloads.
- `SET_2/` — regenerated one-file-per-use-case JSON payloads plus:
  - `all_invoice_variations_bulk_request.json`
  - `all_invoice_variations_bulk_response.json`

Payloads use the `StandardInvoiceDTO` JSON shape consumed by the External ERP intake flow. The company `SELF` seller profile is normally resolved by the backend, so the use-case JSONs focus on invoice header, buyer/customer, payment, tax totals, and line details.

## PINT AE Transaction Type Codes

`profileExecutionID` is the 8-bit PINT AE `BTAE-02` transaction flag.

| `profileExecutionID` | Use case | Conditional fields in JSON | XML generated |
|---|---|---|---|
| `10000000` | Free Trade Zone supply | `beneficiaryId` | `cac:BuyerCustomerParty/cac:Party/cac:PartyIdentification/cbc:ID` |
| `01000000` | Deemed supply | buyer endpoint should be `9900000097` | normal buyer endpoint |
| `00100000` | Margin scheme | none extra | profile flag only |
| `00010000` | Summary invoice | `invoiceStartDate`, `invoiceEndDate` | `cac:InvoicePeriod/cbc:StartDate`, `cbc:EndDate` |
| `00001000` | Continuous supply | `contractReference`, `invoiceStartDate`, `invoiceEndDate`, `frequencyOfBilling` | `cac:ContractDocumentReference`, `cac:InvoicePeriod/cbc:StartDate`, `cbc:EndDate`, `cbc:DescriptionCode` |
| `00000100` | Disclosed agent billing | `principleId` | `cac:SellerSupplierParty/cac:Party/cac:PartyIdentification/cbc:ID` |
| `00000010` | E-commerce supply | delivery object | `cac:Delivery` |
| `00000001` | Export supply | export buyer/delivery/tax fields | export-specific buyer/delivery/tax XML |

> Note: the backend field is currently named `principleId` for the PINT AE Principal ID (`BTAE-14`). Keep this spelling in JSON payloads until the API model is renamed.

## Official PINT AE Codelist Links

Use the official Peppol PINT AE 1.0.5 codelists when preparing Emteja JSON payloads, Excel upload values, or validating generated XML.

Main index:

- [PINT AE 1.0.5 Invoice Transaction codelists](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/)

| Identifier | Codelist | Link |
|---|---|---|
| `ICD` | ISO 6523 ICD list | [Open ICD codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/ICD/) |
| `EAS` | Electronic Address Scheme | [Open EAS codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/eas/) |
| `UNCL1001` | Invoice type / document name codes | [Open invoice type codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL1001-inv/) |
| `AE-TransType` | UAE transaction type flags | [Open transaction type codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/transactiontype/) |
| `AE-FreqBill` | Billing frequency codes | [Open frequency codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/FreqBilling/) |
| `AETaxCat` | AE VAT category codes | [Open VAT category codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/Aligned-TaxCategoryCodes/) |
| `AE-Exempt` | VAT exemption reason codes | [Open exemption reason codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/Aligned-TaxExemptionCodes/) |
| `AE-GoodsType` | Type of goods/services subject to RCM | [Open goods type codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/GoodsType/) |
| `AE-ItemType` | Item type | [Open item type codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/ItemType/) |
| `UNCL7143` | Item type identification code | [Open item ID codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL7143/) |
| `UNCL5189` | Allowance reason code | [Open allowance codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL5189/) |
| `UNCL7161` | Charge reason code | [Open charge codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL7161/) |
| `UNCL4461` | Payment means codes | [Open payment means codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL4461/) |
| `UNCL1153` | Invoiced object identifier scheme | [Open object identifier codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL1153/) |
| `UNECERec20` | Unit of measure codes | [Open unit codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNECERec20/) |
| `ISO4217` | Currency codes | [Open currency codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/ISO4217/) |
| `ISO3166-1:Alpha2` | Country codes | [Open country codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/ISO3166/) |
| `IANAMT` | Media / MIME type codes | [Open media type codelist](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/MimeCode/) |

### ICD usage notes

- Use the [ISO 6523 ICD list](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/ICD/) for identifier `schemeID` values on party identifiers, legal registration identifiers, delivery location identifiers, and item standard identifiers where PINT AE requires an ICD scheme.
- For UAE Peppol electronic addresses, use `0235` where the party is identified by UAE Tax Identification Number / TRN.
- Predefined UAE endpoint values used by Emteja examples:
  - `9900000097` — deemed supply buyer endpoint
  - `9900000098` — domestic non-Peppol buyer endpoint
  - `9900000099` — export non-Peppol buyer endpoint

## PINT AE Rules Matrix

Use this matrix to choose the correct JSON fields for each Emteja invoice use case.

### Document type rules

| `invoiceTypeCode` | Document | Notes |
|---|---|---|
| `380` | Tax invoice / commercial invoice | Standard invoice root. |
| `381` | Credit note | Requires credit note reason when applicable. |
| `383` | Debit note | Use only when supported by the target environment. |
| `386` | Prepayment invoice | Use only when supported by the target environment. |
| `389` | Self-billed invoice | Uses self-billing customization/profile. |
| `261` | Self-billed credit note | Uses self-billing customization/profile. |

### Transaction flag rules

| Bit | `profileExecutionID` | Use case | Required JSON fields | Main validation rule | XML target |
|---|---|---|---|---|---|
| 1 | `10000000` | Free Trade Zone supply | `beneficiaryId` | Beneficiary ID is mandatory. | `cac:BuyerCustomerParty/cac:Party/cac:PartyIdentification/cbc:ID` |
| 2 | `01000000` | Deemed supply | Buyer endpoint `9900000097` | Buyer endpoint must be the predefined deemed-supply endpoint. Payment due date is optional. | `cac:AccountingCustomerParty/cac:Party/cbc:EndpointID` |
| 3 | `00100000` | Margin scheme | None extra | Must not be combined with Summary invoice. | `cbc:ProfileExecutionID` |
| 4 | `00010000` | Summary invoice | `invoiceStartDate`, `invoiceEndDate` | Invoicing period is mandatory. Must not be combined with Deemed Supply or Margin Scheme. | `cac:InvoicePeriod/cbc:StartDate`, `cbc:EndDate` |
| 5 | `00001000` | Continuous supply | `contractReference`, `invoiceStartDate`, `invoiceEndDate`, `frequencyOfBilling` | Contract, invoicing period, and billing frequency are mandatory. | `cac:ContractDocumentReference`, `cac:InvoicePeriod/cbc:DescriptionCode` |
| 6 | `00000100` | Disclosed agent billing | `principleId` | Principal ID is mandatory and must differ from seller identifier/TRN. | `cac:SellerSupplierParty/cac:Party/cac:PartyIdentification/cbc:ID` |
| 7 | `00000010` | E-commerce supply | Delivery details | Delivery details are mandatory. UAE delivery region must be a valid emirate code. | `cac:Delivery` |
| 8 | `00000001` | Export supply | Export buyer/delivery/tax details | Delivery country must not be `AE`; export tax/category rules apply. | Buyer/delivery/tax XML |

### Period and billing frequency rules

| Use case | Required fields | Notes |
|---|---|---|
| Summary invoice | `invoiceStartDate`, `invoiceEndDate` | `frequencyOfBilling` is not required. |
| Continuous supply | `contractReference`, `invoiceStartDate`, `invoiceEndDate`, `frequencyOfBilling` | `frequencyOfBilling` is emitted as `cbc:DescriptionCode`. |

Allowed billing frequency examples:

| Code | Meaning |
|---|---|
| `DLY` | Daily |
| `WKY` | Weekly |
| `Q15` | Every 15 days |
| `MTH` | Monthly |
| `Q45` | Every 45 days |
| `Q60` | Every 60 days |
| `QTR` | Quarterly |
| `HYR` | Half yearly |
| `YRL` | Yearly |
| `OTH` | Other |

If `frequencyOfBilling` is `OTH`, add a clear explanatory note where the target workflow requires it.

### Credit note rules

| Field | Required when | Notes |
|---|---|---|
| `creditNoteReasonCode` | Credit note use cases except pure volume discount handling where configured otherwise | Emitted in `cac:DiscrepancyResponse/cbc:ResponseCode`. |
| `precedingInvoiceReferences` | Credit note references an earlier invoice | Emitted as `cac:BillingReference`. |
| `principleId` | Disclosed agent billing credit note (`00000100`) | Same rule as invoice: Principal ID is mandatory. |

### Excel upload rules

| Excel column key | JSON field | Required when |
|---|---|---|
| `beneficiary_id` | `beneficiaryId` | Free Trade Zone supply (`10000000`) |
| `principal_id` | `principleId` | Disclosed agent billing (`00000100`) |
| `period_start` | `invoiceStartDate` | Summary / Continuous supply |
| `period_end` | `invoiceEndDate` | Summary / Continuous supply |
| `contract_reference` | `contractReference` | Continuous supply |

The Excel mapper carries these columns into the same DTO/XML fields used by direct JSON API payloads.

## Correct Use-case Examples

### Continuous supply

Files:

- `continuous_supply_tax_invoice.json`
- `continuous_supplies.json`

Required JSON header fields:

```json
{
  "profileExecutionID": "00001000",
  "invoiceTypeCode": "380",
  "contractReference": "CT-CONT-2026-01",
  "invoiceStartDate": "2026-11-01",
  "invoiceEndDate": "2026-11-30",
  "frequencyOfBilling": "MTH"
}
```

Generated XML:

```xml
<cac:ContractDocumentReference>
  <cbc:ID>CT-CONT-2026-01</cbc:ID>
</cac:ContractDocumentReference>
<cac:InvoicePeriod>
  <cbc:StartDate>2026-11-01</cbc:StartDate>
  <cbc:EndDate>2026-11-30</cbc:EndDate>
  <cbc:DescriptionCode>MTH</cbc:DescriptionCode>
</cac:InvoicePeriod>
```

### Summary invoice

Files:

- `summary_tax_invoice.json`

Required JSON header fields:

```json
{
  "profileExecutionID": "00010000",
  "invoiceTypeCode": "380",
  "invoiceStartDate": "2026-11-01",
  "invoiceEndDate": "2026-11-30"
}
```

Generated XML:

```xml
<cac:InvoicePeriod>
  <cbc:StartDate>2026-11-01</cbc:StartDate>
  <cbc:EndDate>2026-11-30</cbc:EndDate>
</cac:InvoicePeriod>
```

### Free Trade Zone supply

Files:

- `free_trade_zone_supply_tax_invoice.json`
- `supply_involving_free_trade_zone.json`

Required JSON header fields:

```json
{
  "profileExecutionID": "10000000",
  "invoiceTypeCode": "380",
  "beneficiaryId": "189098765401003"
}
```

Generated XML:

```xml
<cac:BuyerCustomerParty>
  <cac:Party>
    <cac:PartyIdentification>
      <cbc:ID>189098765401003</cbc:ID>
    </cac:PartyIdentification>
  </cac:Party>
</cac:BuyerCustomerParty>
```

### Disclosed agent billing

Files:

- `disclosed_agent_billing_tax_invoice.json`
- `disclosed_agent_billing.json`
- `disclosed_agent_billing_tax_credit_note.json`

Required JSON header fields:

```json
{
  "profileExecutionID": "00000100",
  "invoiceTypeCode": "380",
  "principleId": "100998877600003"
}
```

Generated XML:

```xml
<cac:SellerSupplierParty>
  <cac:Party>
    <cac:PartyIdentification>
      <cbc:ID>100998877600003</cbc:ID>
    </cac:PartyIdentification>
  </cac:Party>
</cac:SellerSupplierParty>
```

## External ERP submission

Use the dev API host:

```text
http://dev-api.emteja.com/
```

Endpoint:

```text
POST /api/v1/integration/sap/EXTERNAL_ERP_INVOICE
```

### Submit one JSON file

Run the command from the folder that contains the JSON file.

```bash
curl -X POST "http://dev-api.emteja.com/api/v1/integration/sap/EXTERNAL_ERP_INVOICE" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -d @continuous_supply_tax_invoice.json
```

### Submit a bulk JSON file

Run the command from the folder that contains the bulk request file.

```bash
curl -X POST "http://dev-api.emteja.com/api/v1/integration/sap/EXTERNAL_ERP_INVOICE" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -d @all_invoice_variations_bulk_request.json
```

## Excel Upload Column Mapping

The Excel upload template uses these conditional columns:

| Excel column key | JSON field | Required when |
|---|---|---|
| `beneficiary_id` | `beneficiaryId` | `profileExecutionID` bit 1 = `10000000` |
| `principal_id` | `principleId` | `profileExecutionID` bit 6 = `00000100` |
| `period_start` | `invoiceStartDate` | Summary / Continuous supply |
| `period_end` | `invoiceEndDate` | Summary / Continuous supply |

The mapper now carries these Excel values into the same DTO/XML fields used by the API JSON payloads.
