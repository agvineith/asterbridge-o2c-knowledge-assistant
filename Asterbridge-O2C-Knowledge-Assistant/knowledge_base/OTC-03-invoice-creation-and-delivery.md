# OTC-03 | Invoice creation and delivery
Fictional training data | Owner: Billing | Version: 1.0 | Effective: 2026-12-01

OTC-03 | Billing creates invoices after dispatch confirmation. Mandatory invoice attributes for the fictional company are customer ID, legal entity, invoice number, invoice date, currency, purchase order reference, net amount, applicable tax amount and total amount. Standard payment terms appear on the invoice as agreed in the customer master.

OTC-03 | Electronic invoice delivery is attempted on the invoice creation date. A failed delivery creates a BILL-DELIVERY exception. Billing investigates within one business day and verifies the authorised billing contact before resending. Duplicate invoices must not be created solely because email delivery failed.

OTC-03 | An incorrect invoice must be evaluated by Billing. If correction is approved, use a documented credit-note and rebill process rather than editing a posted invoice. Invoice delivery and correction actions are logged with references to the original document.
