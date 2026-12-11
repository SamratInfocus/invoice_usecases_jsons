# Emteja Invoice Use-case JSONs

[![EMteja — UAE E-Invoicing](https://emteja.com/emteja-logo-v3.png)](https://emteja.com/)

This folder contains ready-to-submit External ERP invoice payloads for **Emteja** UAE PINT AE use cases.

Website: [https://emteja.com/](https://emteja.com/)

## Quick Links

- [Folder Layout](#folder-layout)
- [PINT AE Transaction Type Codes](#pint-ae-transaction-type-codes)
- [Official PINT AE Codelist Links](#official-pint-ae-codelist-links)
- [Emteja Platform Codelists](#emteja-platform-codelists)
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

<table>
  <thead>
    <tr>
      <th>Identifier</th>
      <th>Codelist</th>
      <th>Used in Emteja key / field</th>
      <th>Link</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>ICD</code></td>
      <td>ISO 6523 ICD list</td>
      <td><code>legalSchemeAgencyID</code>, <code>itemStandardSchemeCode</code>, <code>locationSchemeID</code>, party identifier <code>schemeID</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/ICD/" target="_blank" rel="noopener noreferrer">Open ICD codelist</a></td>
    </tr>
    <tr>
      <td><code>EAS</code></td>
      <td>Electronic Address Scheme</td>
      <td><code>customer.endpointSchemeID</code>, <code>supplier.endpointSchemeID</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/eas/" target="_blank" rel="noopener noreferrer">Open EAS codelist</a></td>
    </tr>
    <tr>
      <td><code>UNCL1001</code></td>
      <td>Invoice type / document name codes</td>
      <td><code>invoiceTypeCode</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL1001-inv/" target="_blank" rel="noopener noreferrer">Open invoice type codelist</a></td>
    </tr>
    <tr>
      <td><code>AE-TransType</code></td>
      <td>UAE transaction type flags</td>
      <td><code>profileExecutionID</code>, API <code>invoiceTransactionTypeCode</code>, Excel <code>transaction_type</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/transactiontype/" target="_blank" rel="noopener noreferrer">Open transaction type codelist</a></td>
    </tr>
    <tr>
      <td><code>AE-FreqBill</code></td>
      <td>Billing frequency codes</td>
      <td><code>frequencyOfBilling</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/FreqBilling/" target="_blank" rel="noopener noreferrer">Open frequency codelist</a></td>
    </tr>
    <tr>
      <td><code>AETaxCat</code></td>
      <td>AE VAT category codes</td>
      <td><code>taxCategory.id</code>, line VAT category, document allowance/charge VAT category</td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/Aligned-TaxCategoryCodes/" target="_blank" rel="noopener noreferrer">Open VAT category codelist</a></td>
    </tr>
    <tr>
      <td><code>AE-Exempt</code></td>
      <td>VAT exemption reason codes</td>
      <td><code>taxExemptionReasonCode</code>, line/document exemption reason</td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/Aligned-TaxExemptionCodes/" target="_blank" rel="noopener noreferrer">Open exemption reason codelist</a></td>
    </tr>
    <tr>
      <td><code>AE-GoodsType</code></td>
      <td>Type of goods/services subject to RCM</td>
      <td><code>natureCode</code>, goods/service nature for reverse-charge lines</td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/GoodsType/" target="_blank" rel="noopener noreferrer">Open goods type codelist</a></td>
    </tr>
    <tr>
      <td><code>AE-ItemType</code></td>
      <td>Item type</td>
      <td><code>item.commodityCode</code>, Excel item type / goods-services-both selection</td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/ItemType/" target="_blank" rel="noopener noreferrer">Open item type codelist</a></td>
    </tr>
    <tr>
      <td><code>UNCL7143</code></td>
      <td>Item type identification code</td>
      <td><code>item.itemStandardSchemeCode</code>, <code>itemStandardIdentifier</code> scheme</td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL7143/" target="_blank" rel="noopener noreferrer">Open item ID codelist</a></td>
    </tr>
    <tr>
      <td><code>UNCL5189</code></td>
      <td>Allowance reason code</td>
      <td><code>allowanceCharges[].reasonCode</code> when <code>chargeIndicator=false</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL5189/" target="_blank" rel="noopener noreferrer">Open allowance codelist</a></td>
    </tr>
    <tr>
      <td><code>UNCL7161</code></td>
      <td>Charge reason code</td>
      <td><code>allowanceCharges[].reasonCode</code> when <code>chargeIndicator=true</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL7161/" target="_blank" rel="noopener noreferrer">Open charge codelist</a></td>
    </tr>
    <tr>
      <td><code>UNCL4461</code></td>
      <td>Payment means codes</td>
      <td><code>paymentMeans.paymentMeansCode</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL4461/" target="_blank" rel="noopener noreferrer">Open payment means codelist</a></td>
    </tr>
    <tr>
      <td><code>UNCL1153</code></td>
      <td>Invoiced object identifier scheme</td>
      <td><code>invoicedObjectIdentifierScheme</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL1153/" target="_blank" rel="noopener noreferrer">Open object identifier codelist</a></td>
    </tr>
    <tr>
      <td><code>UNECERec20</code></td>
      <td>Unit of measure codes</td>
      <td><code>invoiceLines[].unitCode</code>, API <code>invoicedQuantityUnitOfMeasureCode</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNECERec20/" target="_blank" rel="noopener noreferrer">Open unit codelist</a></td>
    </tr>
    <tr>
      <td><code>ISO4217</code></td>
      <td>Currency codes</td>
      <td><code>documentCurrencyCode</code>, <code>taxCurrencyCode</code>, <code>currencyID</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/ISO4217/" target="_blank" rel="noopener noreferrer">Open currency codelist</a></td>
    </tr>
    <tr>
      <td><code>ISO3166-1:Alpha2</code></td>
      <td>Country codes</td>
      <td><code>customer.countryCode</code>, <code>supplier.countryCode</code>, delivery/tax representative country</td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/ISO3166/" target="_blank" rel="noopener noreferrer">Open country codelist</a></td>
    </tr>
    <tr>
      <td><code>IANAMT</code></td>
      <td>Media / MIME type codes</td>
      <td>Additional supporting document MIME type / attachment media type</td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/MimeCode/" target="_blank" rel="noopener noreferrer">Open media type codelist</a></td>
    </tr>
  </tbody>
</table>

### ICD usage notes

- Use the [ISO 6523 ICD list](https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/ICD/) for identifier `schemeID` values on party identifiers, legal registration identifiers, delivery location identifiers, and item standard identifiers where PINT AE requires an ICD scheme.
- For UAE Peppol electronic addresses, use `0235` where the party is identified by UAE Tax Identification Number / TRN.
- Predefined UAE endpoint values used by Emteja examples:
  - `9900000097` — deemed supply buyer endpoint
  - `9900000098` — domestic non-Peppol buyer endpoint
  - `9900000099` — export non-Peppol buyer endpoint

## Emteja Platform Codelists

These codelists are used by the Emteja API, UI dropdowns, Excel upload templates, validation rules, and XML generation. Some are official PINT AE codelists; others are Emteja platform master data that support PINT AE field capture.

<table>
  <thead>
    <tr>
      <th>Codelist</th>
      <th>Platform key / table</th>
      <th>Used in Emteja key / field</th>
      <th>Source / reference</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Legal Registration Authorities</td>
      <td><code>cl_authority</code> / legal-registration authority API alias</td>
      <td><code>legalSchemeAgencyName</code>, seller/buyer <code>authorityName</code></td>
      <td>Emteja platform master data</td>
      <td>Used mainly when legal registration identifier type is <code>TL</code> trade license.</td>
    </tr>
    <tr>
      <td>Legal Registration Identifier Types</td>
      <td><code>cl_legal_registration_identifier_type</code></td>
      <td><code>legalSchemeAgencyID</code>, seller/buyer legal registration type</td>
      <td>Emteja platform master data aligned to PINT AE BTAE-15/BTAE-16</td>
      <td>Common values: <code>TL</code>, <code>EID</code>, <code>PAS</code>, <code>CD</code>.</td>
    </tr>
    <tr>
      <td>Tax Scheme Code</td>
      <td><code>cl_tax_scheme_code</code></td>
      <td><code>taxSchemeID</code>, <code>supplier.taxSchemeID</code>, <code>customer.taxSchemeID</code></td>
      <td>Emteja platform master data / PINT AE rule requirement</td>
      <td>PINT AE commonly requires <code>VAT</code>.</td>
    </tr>
    <tr>
      <td>Global Exchange Rate</td>
      <td><code>global_exchange_rate</code> / exchange-rate master</td>
      <td><code>currencyExchangeRate</code>, <code>taxCurrencyCode</code>, API exchange-rate defaults</td>
      <td>Emteja platform master data</td>
      <td>Non-AED invoices require AED tax currency and a valid exchange rate.</td>
    </tr>
    <tr>
      <td>PhoneCode</td>
      <td><code>cl_phone_code</code></td>
      <td>seller/buyer contact phone, party contact phone formatting</td>
      <td>Emteja platform master data</td>
      <td>Supports contact data capture; not emitted as a standalone PINT code.</td>
    </tr>
    <tr>
      <td>State</td>
      <td><code>cl_state</code></td>
      <td><code>countrySubentity</code>, delivery region, UAE emirate validation</td>
      <td>Emteja platform master data</td>
      <td>UAE values include <code>AUH</code>, <code>DXB</code>, <code>SHJ</code>, <code>UAQ</code>, <code>FUJ</code>, <code>AJM</code>, <code>RAK</code>.</td>
    </tr>
    <tr>
      <td>Transaction Type</td>
      <td><code>cl_transaction_type</code></td>
      <td><code>profileExecutionID</code>, API <code>invoiceTransactionTypeCode</code>, Excel <code>transaction_type</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/transactiontype/" target="_blank" rel="noopener noreferrer">Official AE-TransType codelist</a></td>
      <td>Stores one-bit flags used to validate combined 8-bit transaction strings.</td>
    </tr>
    <tr>
      <td>Credit Note Type Code</td>
      <td><code>cl_creditnote_type_code</code></td>
      <td>credit note document type categorization, <code>invoiceTypeCode</code> when value is <code>381</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL1001-inv/" target="_blank" rel="noopener noreferrer">Official UNCL1001 invoice type codelist</a></td>
      <td>Credit note document type is usually <code>381</code>.</td>
    </tr>
    <tr>
      <td>Credit Note Reason Code</td>
      <td><code>cl_creditnote_reason_code</code></td>
      <td><code>creditNoteReasonCode</code></td>
      <td>Emteja platform master data aligned to UAE PINT AE BTAE-03 rules</td>
      <td>Examples: <code>DL8.61.1.A</code>, <code>DL8.61.1.B</code>, <code>DL8.61.1.C</code>, <code>DL8.61.1.D</code>, <code>DL8.61.1.E</code>, <code>VD</code>. Reason <code>VD</code> is volume discount.</td>
    </tr>
    <tr>
      <td>Invoice Type Code Categories</td>
      <td><code>invoice_type</code> / invoice type category master</td>
      <td><code>invoiceTypeCategoryCode</code></td>
      <td>Emteja platform master data</td>
      <td>Business category values: <code>PRODUCT</code>, <code>SERVICE</code>, <code>MIXED</code>. This is not the same as <code>invoiceTypeCode</code>.</td>
    </tr>
    <tr>
      <td>Item Type</td>
      <td><code>cl_item_type</code></td>
      <td><code>item.commodityCode</code>, Excel item type / goods-services-both selection</td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/ItemType/" target="_blank" rel="noopener noreferrer">Official AE-ItemType codelist</a></td>
      <td>Used to distinguish goods, services, or both.</td>
    </tr>
    <tr>
      <td>Item Type ID Codes</td>
      <td><code>cl_item_type_id_code</code></td>
      <td><code>item.itemStandardSchemeCode</code>, <code>itemStandardIdentifier</code></td>
      <td><a href="https://docs.peppol.eu/poac/ae/v1.0.5/pint-ae/trn-invoice/codelist/UNCL7143/" target="_blank" rel="noopener noreferrer">Official UNCL7143 codelist</a></td>
      <td>Used when an item has a standard identifier such as GTIN or another recognized item identifier scheme.</td>
    </tr>
  </tbody>
</table>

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
