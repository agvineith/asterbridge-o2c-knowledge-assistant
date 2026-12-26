# OTC-08 | Illustrative SAP integration design
Fictional training data | Owner: Finance Systems | Version: 1.0 | Effective: 2026-12-01

OTC-08 | This is a fictional interface specification, not an official SAP manual or a real customer integration. The invoice feed provides company code, document number, fiscal year, customer identifier, posting date, due date, original amount, open amount and currency. The composite document key is company code + fiscal year + document number.

OTC-08 | An SAP environment may use accounting document data such as BKPF header and BSEG line item information, or suitable released interfaces/views depending on its deployment. The precise mapping and access method must be verified with the customer's SAP team. The demo does not connect to SAP or promise support for any particular SAP version.

OTC-08 | Example feed cadence: a daily full extract at 02:00 UTC and deltas every 60 minutes. Imports are idempotent using the composite key plus line identifier where applicable. A failed file enters the integration exception queue. Finance Systems checks the error and retries only after validating duplicate protection.
