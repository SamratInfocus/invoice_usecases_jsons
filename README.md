# Invoice Use-case JSONs

This folder contains ready-to-submit External ERP invoice payloads for UAE PINT AE use cases.

## Folder layout

- `SET_1/` — original one-file-per-use-case JSON payloads.
- `SET_2/` — regenerated one-file-per-use-case payloads plus:
  - `all_invoice_variations_bulk_request.json`
  - `all_invoice_variations_bulk_response.json`

Payloads use the `StandardInvoiceDTO` JSON shape consumed by the External ERP intake flow. The company `SELF` seller profile is normally resolved by the backend, so the use-case JSONs focus on invoice header, buyer/customer, payment, tax totals, and line details.

## PINT AE transaction type codes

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

## Correct use-case examples

### Continuous supply

File examples:

- `SET_1/continuous_supply_tax_invoice.json`
- `SET_2/continuous_supplies.json`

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

File examples:

- `SET_1/summary_tax_invoice.json`
- `SET_2/summary_tax_invoice.json`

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

File examples:

- `SET_1/free_trade_zone_supply_tax_invoice.json`
- `SET_2/supply_involving_free_trade_zone.json`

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

File examples:

- `SET_1/disclosed_agent_billing_tax_invoice.json`
- `SET_2/disclosed_agent_billing.json`
- `SET_2/disclosed_agent_billing_tax_credit_note.json`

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

Submit a single use-case JSON:

```bash
curl -X POST "http://localhost:8080/api/v1/integration/sap/EXTERNAL_ERP_INVOICE" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -d @generated-external-erp-payloads/invoice_usecases_jsons/SET_1/continuous_supply_tax_invoice.json
```

Submit the bulk SET_2 payload:

```bash
curl -X POST "http://localhost:8080/api/v1/integration/sap/EXTERNAL_ERP_INVOICE" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <YOUR_API_KEY>" \
  -d @generated-external-erp-payloads/invoice_usecases_jsons/SET_2/all_invoice_variations_bulk_request.json
```

## Excel upload column mapping

The Excel upload template uses these conditional columns:

| Excel column key | JSON field | Required when |
|---|---|---|
| `beneficiary_id` | `beneficiaryId` | `profileExecutionID` bit 1 = `10000000` |
| `principal_id` | `principleId` | `profileExecutionID` bit 6 = `00000100` |
| `period_start` | `invoiceStartDate` | Summary / Continuous supply |
| `period_end` | `invoiceEndDate` | Summary / Continuous supply |

The mapper now carries these Excel values into the same DTO/XML fields used by the API JSON payloads.
