# File-wise README Guide

This README explains each JSON payload in this folder for both developers and functional consultants.

## How to read these files

Each JSON file is an External ERP invoice payload using the Emteja `StandardInvoiceDTO` shape. The payloads are examples for UAE PINT AE invoice, credit note, tax category, identifier, and special transaction scenarios.

## Common keys and why they are used

| Key | Why it is used |
|---|---|
| `customizationID` | Identifies the UAE PINT AE customization, normally `urn:peppol:pint:billing-1@ae-1`. |
| `profileID` | Identifies the Peppol billing profile. |
| `profileExecutionID` | UAE transaction type flag. It controls special cases such as export, free trade zone, summary invoice, continuous supply, e-commerce, and disclosed agent billing. |
| `id` | Invoice or credit note number shown to business users and sent in XML. |
| `uuid` | Unique technical document identifier. |
| `issueDate`, `issueTime` | Document issue date/time. |
| `dueDate` | Payment due date where applicable. |
| `invoiceTypeCode` | Document type code. Examples: `380` invoice, `381` credit note, `389` self-billed invoice, `261` self-billed credit note, `480` commercial invoice. |
| `documentCurrencyCode` | Invoice currency, usually `AED`. |
| `customer` | Buyer/customer party information. |
| `supplier` | Explicit seller/supplier information, mainly used in self-billed examples. |
| `paymentMeans` | Payment method and bank/account details. |
| `allowanceCharges` | Header or line discounts/charges. `chargeIndicator=false` means allowance; `true` means charge. |
| `taxTotals` | VAT total and VAT category breakdown. Must reconcile with line and monetary totals. |
| `legalMonetaryTotal` | Final financial totals: taxable amount, tax inclusive amount, payable amount, allowance total, charge total. |
| `invoiceLines` | Invoice/credit note line items, quantity, price, tax category, and item classification. |
| `creditNoteReasonCode` | Business reason for a credit note. |
| `precedingInvoiceReferences` | Original invoice reference for credit notes. |
| `beneficiaryId` | Required for Free Trade Zone supply. |
| `principleId` | Required for disclosed agent billing. Keep this spelling because the current API field is named `principleId`. |
| `invoiceStartDate`, `invoiceEndDate` | Required for summary and continuous supply periods. |
| `frequencyOfBilling` | Required for continuous supplies. |
| `delivery` | Required for e-commerce/export delivery scenarios. |
| `taxRepresentative` | Used where tax representative details are required. |

## Transaction flag quick reference

| `profileExecutionID` | Meaning | Main extra fields |
|---|---|---|
| `00000000` | Normal invoice/credit note; no special transaction flag | None by flag |
| `10000000` | Free Trade Zone supply | `beneficiaryId` |
| `01000000` | Deemed supply | Predefined deemed-supply buyer endpoint |
| `00100000` | Margin scheme | Tax/category treatment only |
| `00010000` | Summary invoice | `invoiceStartDate`, `invoiceEndDate` |
| `00001000` | Continuous supply | `contractReference`, `invoiceStartDate`, `invoiceEndDate`, `frequencyOfBilling` |
| `00000100` | Disclosed agent billing | `principleId` |
| `00000010` | E-commerce supply | `delivery` |
| `00000001` | Export supply | Export buyer/delivery/tax fields |
| `10001010` | Combined example | Free zone + continuous/e-commerce style extensive example fields |

## VAT category quick reference

| Code | Meaning | Rule reminder |
|---|---|---|
| `S` | Standard-rated VAT | Usually 5% VAT in UAE examples. |
| `Z` | Zero-rated VAT | Used for zero-rated/export examples. |
| `E` | Exempt VAT | Requires correct exemption treatment/reason where applicable. |
| `O` | Out of scope | Used for out-of-scope/commercial examples. |
| `AE` | Reverse charge | Used for reverse charge supplies. |
| `N` | Not subject / margin scheme style example | Used by margin scheme examples. |

## Developer validation checklist

- Confirm the JSON is valid before submission.
- Confirm `invoiceTypeCode` matches the business document type.
- Confirm `profileExecutionID` matches the business use case.
- Confirm `taxTotals` reconcile with `invoiceLines` and `legalMonetaryTotal`.
- Confirm `allowanceCharges.reasonCode` is from the correct allowance/charge codelist.
- Confirm VAT category is consistent between line, document-level allowance/charge, and tax subtotal.
- For credit notes, confirm `creditNoteReasonCode` and original invoice reference where applicable.
- For special transaction flags, confirm all mandatory special fields are present.

## Functional consultant checklist

- Select the file that matches the business transaction.
- Confirm buyer/seller identifier type: TRN, TIN, PAS, TL, etc.
- Confirm VAT treatment: standard, zero-rated, exempt, out-of-scope, reverse charge, or margin scheme.
- Confirm payment method, currency, due date, and commercial references.
- For credit notes, confirm credit note reason and linked original invoice.
- For export/e-commerce/free zone/continuous supplies, confirm required extra business fields are present.

## SET_2 file-wise guide

| File | Functional purpose | Main rule / important keys | Why these keys are used |
|---|---|---|---|
| `standard_tax_invoice.json` | Standard UAE tax invoice. | `invoiceTypeCode=380`, `profileExecutionID=00000000`, VAT `S`. | Baseline regenerated invoice example for normal taxable domestic supply. |
| `standard_invoice_mandatory_fields.json` | Minimal standard invoice. | `invoiceTypeCode=380`, VAT `S`, only mandatory/common fields. | Helps developers start with a compact valid payload. |
| `standard_invoice_extensive.json` | Extensive mixed scenario invoice. | `profileExecutionID=10001010`, `beneficiaryId`, period fields, `frequencyOfBilling`, `taxRepresentative`, `delivery`, mixed VAT categories. | Used for broad mapping/regression tests covering many optional fields. |
| `standard_tax_invoice_predefined_endpoint.json` | Standard invoice with predefined endpoint. | `invoiceTypeCode=380`, predefined endpoint. | Used when buyer endpoint is resolved through platform/default endpoint rules. |
| `standard_tax_credit_note.json` | Standard tax credit note. | `invoiceTypeCode=381`, `creditNoteReasonCode`, `precedingInvoiceReferences`, VAT `S`. | Credit notes require reason and original invoice reference where applicable. |
| `volume_discount_credit_note.json` | Credit note for volume discount. | `invoiceTypeCode=381`, `creditNoteReasonCode=VD`. | Used when credit note is issued for volume discount. |
| `disclosed_agent_billing_tax_credit_note.json` | Disclosed agent billing credit note. | `profileExecutionID=00000100`, `principleId`, credit note fields. | Applies principal/agent billing rule plus credit note rule. |
| `commercial_invoice.json` | Commercial invoice. | `invoiceTypeCode=480`, VAT categories include `O` and `S`. | Shows commercial invoice document type and mixed tax treatment. |
| `supply_under_reverse_charge_mechanism.json` | Reverse charge mechanism supply. | VAT category `AE`. | Reverse charge means buyer accounts for VAT; tax category must be `AE`. |
| `zero_rated_supplies.json` | Zero-rated supplies. | VAT category `Z`. | Used for taxable supplies at 0% VAT. |
| `exports.json` | Export supply. | `profileExecutionID=00000001`, `delivery`, VAT `Z`. | Export flag and delivery data are required for export scenario. |
| `exports_predefined_endpoint.json` | Export with predefined endpoint. | `profileExecutionID=00000001`, predefined export endpoint, `delivery`, VAT `Z`. | Used when export buyer is represented by predefined endpoint. |
| `supply_involving_free_trade_zone.json` | Free Trade Zone supply. | `profileExecutionID=10000000`, `beneficiaryId`. | Free zone transaction requires beneficiary ID. |
| `deemed_supply_predefined_endpoint.json` | Deemed supply. | `profileExecutionID=01000000`, predefined deemed-supply endpoint. | Deemed supply uses special endpoint and transaction flag. |
| `margin_scheme.json` | Margin scheme invoice. | `profileExecutionID=00100000`, VAT category `N`. | Margin scheme has special tax treatment and should not be treated as normal standard VAT. |
| `summary_tax_invoice.json` | Summary invoice. | `profileExecutionID=00010000`, `invoiceStartDate`, `invoiceEndDate`. | Summary invoices require period covered by the invoice. |
| `continuous_supplies.json` | Continuous supply invoice. | `profileExecutionID=00001000`, `contractReference`, `invoiceStartDate`, `invoiceEndDate`, `frequencyOfBilling`. | Continuous supply requires contract, period, and billing frequency. |
| `disclosed_agent_billing.json` | Disclosed agent billing invoice. | `profileExecutionID=00000100`, `principleId`. | Principal ID identifies the party represented by the agent. |
| `supply_through_e_commerce.json` | E-commerce supply. | `profileExecutionID=00000010`, `delivery`. | E-commerce supply requires delivery details. |
| `buyer_pas_identifier.json` | Buyer passport identifier. | Buyer `legalSchemeAgencyID=PAS`. | Used when buyer legal ID is passport rather than normal business/tax identifier. |
| `seller_pas_identifier.json` | Seller passport identifier. | Seller/passport-related identifier fields. | Tests seller legal identifier mapping with passport. |
| `seller_tin_identifier.json` | Seller TIN identifier. | Seller TIN fields. | Tests seller tax identifier handling. |
| `seller_trn_and_tin_identifiers.json` | Seller TRN and TIN identifiers. | Seller identifier combination fields. | Demonstrates handling of multiple seller identifiers. |
| `doc_level_allowance_ae_category.json` | Header allowance with reverse charge category. | `allowanceCharges`, `chargeIndicator=false`, VAT `AE`. | Shows document-level allowance under reverse-charge treatment. |
| `doc_level_allowance_e_category.json` | Header allowance with exempt category. | `allowanceCharges`, `chargeIndicator=false`, VAT `E`. | Shows exempt VAT treatment for document-level allowance. |
| `doc_level_allowance_o_category.json` | Header allowance out of scope. | `allowanceCharges`, `chargeIndicator=false`, VAT `O`. | Shows out-of-scope allowance treatment. |
| `doc_level_allowance_z_category.json` | Header allowance zero-rated. | `allowanceCharges`, `chargeIndicator=false`, VAT `Z`. | Shows zero-rated allowance treatment. |
| `doc_level_charge_ae_category.json` | Header charge with reverse charge category. | `allowanceCharges`, `chargeIndicator=true`, VAT `AE`. | Shows document-level charge under reverse-charge treatment. |
| `doc_level_charge_e_category.json` | Header charge exempt. | `allowanceCharges`, `chargeIndicator=true`, VAT `E`. | Shows exempt VAT treatment for document-level charge. |
| `doc_level_charge_o_category.json` | Header charge out of scope. | `allowanceCharges`, `chargeIndicator=true`, VAT `O`. | Shows out-of-scope charge treatment. |
| `doc_level_charge_z_category.json` | Header charge zero-rated. | `allowanceCharges`, `chargeIndicator=true`, VAT `Z`. | Shows zero-rated charge treatment. |
| `all_invoice_variations_bulk_request.json` | Bulk request containing many invoice variations in one array. | Top-level JSON array of invoice payloads. | Used to test/submit multiple use-case payloads together. Each object follows the same DTO rules. |
| `all_invoice_variations_bulk_response.json` | Example bulk response. | `batchId`, `totalRecordsReceived`, `acceptedRecords`, `rejectedRecords`, `successInvoiceNumbers`, `failedInvoiceNumbers`, `failedInvoiceReasons`, `errors`. | Helps developers understand response parsing, success/failure counts, and failed-record diagnostics. |
