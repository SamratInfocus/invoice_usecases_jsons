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

## SET_1 file-wise guide

| File | Functional purpose | Main rule / important keys | Why these keys are used |
|---|---|---|---|
| `standard_tax_invoice.json` | Full standard UAE tax invoice. | `invoiceTypeCode=380`, `profileExecutionID=00000000`, VAT `S`, document/line allowances and charges. | Baseline full invoice example showing common header, payment, tax, monetary total, line, discount, and charge structure. |
| `standard_tax_invoice_mandatory_fields.json` | Minimal standard tax invoice. | `invoiceTypeCode=380`, VAT `S`, only mandatory/common fields. | Helps developers identify the smallest valid payload before adding optional references or charges. |
| `standard_tax_invoice_extensive.json` | Extensive mixed scenario invoice. | `profileExecutionID=10001010`, multiple VAT categories, `beneficiaryId`, period fields, `frequencyOfBilling`, `taxRepresentative`, `delivery`. | Demonstrates a large payload with many optional/special structures for end-to-end mapping tests. |
| `standard_tax_invoice_predefined_endpoint.json` | Standard invoice using predefined endpoint. | `invoiceTypeCode=380`, predefined endpoint value. | Used when buyer endpoint is a platform-defined non-Peppol/default endpoint. |
| `standard_tax_credit_note.json` | Standard tax credit note. | `invoiceTypeCode=381`, `creditNoteReasonCode`, `precedingInvoiceReferences`, VAT `S`. | Credit notes need a business reason and should normally reference the original invoice. |
| `commercial_credit_note.json` | Commercial/out-of-scope credit note. | `invoiceTypeCode=381`, VAT categories include `O`, credit note fields. | Shows credit note adjustment where some amounts are outside VAT scope. |
| `volume_discount_tax_credit_note.json` | Credit note for volume discount. | `invoiceTypeCode=381`, `creditNoteReasonCode=VD`. | Used when the credit is issued because of volume discount after original invoicing. |
| `commercial_invoice.json` | Commercial invoice example. | `invoiceTypeCode=380`, VAT categories include `O` and `S`. | Shows commercial/non-standard VAT treatment together with normal invoice structure. |
| `debit_note.json` | Debit note style example. | Invoice-like payload with extra debit adjustment purpose. | Helps test debit adjustment flows if supported by target environment. |
| `prepayment_invoice.json` | Prepayment invoice example. | Prepayment business purpose with standard VAT fields. | Used when payment is requested/recorded before final supply invoice. |
| `self_billed_tax_invoice.json` | Self-billed tax invoice. | `invoiceTypeCode=389`, explicit `supplier`. | Self-billed documents require supplier details because buyer issues the document on behalf of supplier. |
| `self_billed_tax_credit_note.json` | Self-billed credit note. | `invoiceTypeCode=261`, `supplier`, `creditNoteReasonCode`, `precedingInvoiceReferences`. | Combines self-billing and credit note rules. |
| `reverse_charge_tax_invoice.json` | Reverse charge supply. | VAT category `AE`. | Reverse charge moves VAT accounting responsibility to buyer; tax category must reflect this. |
| `zero_rated_supply_tax_invoice.json` | Zero-rated supply. | VAT category `Z`. | Used where VAT rate is zero but supply remains taxable/declared. |
| `export_tax_invoice.json` | Export tax invoice. | `profileExecutionID=00000001`, `delivery`, VAT `Z`. | Export requires export flag and foreign delivery/buyer details. |
| `export_tax_invoice_predefined_endpoint.json` | Export invoice with predefined endpoint. | `profileExecutionID=00000001`, predefined export endpoint, `delivery`, VAT `Z`. | Used when export buyer endpoint is a predefined non-Peppol endpoint. |
| `free_trade_zone_supply_tax_invoice.json` | Free Trade Zone supply. | `profileExecutionID=10000000`, `beneficiaryId`. | Free zone rule requires beneficiary identification. |
| `deemed_supply_tax_invoice.json` | Deemed supply. | `profileExecutionID=01000000`, deemed-supply buyer endpoint. | Deemed supply uses a special transaction flag and endpoint rule. |
| `margin_scheme_tax_invoice.json` | Margin scheme invoice. | `profileExecutionID=00100000`, VAT category `N`. | Margin scheme uses special tax treatment and cannot be treated like a normal standard VAT invoice. |
| `summary_tax_invoice.json` | Summary invoice for a period. | `profileExecutionID=00010000`, `invoiceStartDate`, `invoiceEndDate`. | Summary invoices must state the covered period. |
| `continuous_supply_tax_invoice.json` | Continuous supply invoice. | `profileExecutionID=00001000`, `contractReference`, `invoiceStartDate`, `invoiceEndDate`, `frequencyOfBilling`. | Continuous supply requires contract, period, and billing frequency. |
| `disclosed_agent_billing_tax_invoice.json` | Disclosed agent billing invoice. | `profileExecutionID=00000100`, `principleId`. | Principal ID identifies the party for whom the agent is billing. |
| `disclosed_agent_billing_tax_credit_note.json` | Disclosed agent billing credit note. | `profileExecutionID=00000100`, `principleId`, `creditNoteReasonCode`, `precedingInvoiceReferences`. | Applies both disclosed-agent and credit-note rules. |
| `ecommerce_supply_tax_invoice.json` | E-commerce supply. | `profileExecutionID=00000010`, `delivery`. | E-commerce supplies require delivery details for the transaction. |
| `buyer_passport_identifier_tax_invoice.json` | Buyer identified by passport. | Buyer `legalSchemeAgencyID=PAS`. | Used when buyer does not use normal TRN/TL identifier and passport is the legal identifier. |
| `seller_passport_identifier_tax_invoice.json` | Seller passport identifier example. | Seller/passport-related legal identifier fields. | Tests seller legal identifier mapping where passport is used. |
| `seller_tin_identifier_tax_invoice.json` | Seller TIN identifier example. | Seller TIN/TRN identifier fields. | Tests tax identifier mapping for seller master data. |
| `seller_trn_and_tin_identifiers_tax_invoice.json` | Seller has both TRN and TIN style identifiers. | Seller identifier combinations. | Demonstrates party identifier handling when more than one seller tax/legal identifier is relevant. |
| `doc_level_allowance_exempt_invoice.json` | Header allowance with exempt VAT category. | `allowanceCharges`, `chargeIndicator=false`, VAT `E`. | Shows document-level discount/allowance under exempt VAT treatment. |
| `doc_level_allowance_out_of_scope_invoice.json` | Header allowance out of scope. | `allowanceCharges`, `chargeIndicator=false`, VAT `O`. | Shows allowance where amount is outside VAT scope. |
| `doc_level_allowance_reverse_charge_invoice.json` | Header allowance reverse charge. | `allowanceCharges`, `chargeIndicator=false`, VAT `AE`. | Shows reverse-charge VAT treatment at document allowance level. |
| `doc_level_allowance_zero_rated_invoice.json` | Header allowance zero-rated. | `allowanceCharges`, `chargeIndicator=false`, VAT `Z`. | Shows zero-rated treatment at document allowance level. |
| `doc_level_charge_exempt_invoice.json` | Header charge exempt. | `allowanceCharges`, `chargeIndicator=true`, VAT `E`. | Shows document-level additional charge with exempt VAT treatment. |
| `doc_level_charge_out_of_scope_invoice.json` | Header charge out of scope. | `allowanceCharges`, `chargeIndicator=true`, VAT `O`. | Shows charge where amount is outside VAT scope. |
| `doc_level_charge_reverse_charge_invoice.json` | Header charge reverse charge. | `allowanceCharges`, `chargeIndicator=true`, VAT `AE`. | Shows reverse-charge VAT treatment for a document-level charge. |
| `doc_level_charge_zero_rated_invoice.json` | Header charge zero-rated. | `allowanceCharges`, `chargeIndicator=true`, VAT `Z`. | Shows zero-rated treatment for a document-level charge. |
