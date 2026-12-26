# OTC-06 | Cash application matching rules
Fictional training data | Owner: Cash Application | Version: 1.0 | Effective: 2026-12-01

OTC-06 | Match incoming bank receipts using remittance invoice references, customer ID, legal entity, amount and currency. For automatic matching in this fictional prototype, require an unambiguous invoice reference, currency match, and exact amount match within a GBP 0.50 tolerance for GBP payments. Non-GBP or uncertain matches go to manual review unless an approved separate rule exists.

OTC-06 | Multiple invoice payments may be split when remittance lists exact invoice amounts and the total reconciles to the receipt amount. Partial payments are posted against the identified invoice after authorised review, leaving the remaining balance open. Never assume an overpayment is a discount or write-off.

OTC-06 | Receipts without reliable customer or invoice identification go to the unapplied cash queue as UNAPPLIED-01. Cash Application investigates within one business day using bank narrative and authorised remittance channels. Do not allocate to a guessed customer. Escalate unresolved items aged five business days to the Cash Application lead.
