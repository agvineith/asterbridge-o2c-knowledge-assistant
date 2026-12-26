# OTC-07 | Bank reconciliation and exceptions
Fictional training data | Owner: Treasury | Version: 1.0 | Effective: 2026-12-01

OTC-07 | Treasury reconciles bank statement entries daily against ERP receipt postings. Each receipt record includes bank line reference, value date, receipt amount and currency, legal entity and posting reference if present. Unreconciled differences must be retained in the reconciliation log.

OTC-07 | Exception code BANK-DUP indicates a suspected duplicate bank entry; BANK-MISSING indicates an unmatched statement line. Treasury investigates BANK-DUP before any duplicate posting. For BANK-MISSING, verify whether Cash Application placed the receipt in the unapplied queue; do not create a second receipt without checking.

OTC-07 | Daily reconciliation is signed off by Treasury by the next business day. Material exceptions above GBP 10,000 or outstanding beyond three business days are escalated to the Treasury Manager. An unapplied receipt may still exist in the ledger and is not the same as an absent posting.
