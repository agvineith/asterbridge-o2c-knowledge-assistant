# OTC-09 | Integration incident runbook
Fictional training data | Owner: Finance Systems | Version: 1.0 | Effective: 2026-12-01

OTC-09 | INT-401 means authentication failed in the fictional connector: verify credential validity and approved service-account permissions, then escalate to the integration owner if unresolved. Never ask users to paste credentials into a chatbot.

OTC-09 | INT-409 indicates a duplicate document key: compare company code, fiscal year, document number and line identifier before rerunning; quarantine the duplicate if it would cause a second posting. INT-422 means schema validation failure: compare the payload against the approved interface specification and correct the source mapping.

OTC-09 | INT-503 signals temporary endpoint unavailability: retry with the approved backoff configuration (three attempts at 2, 5 and 15 minutes), then open a support ticket including the correlation ID, affected feed and timestamp. No automatic financial posting is authorised by this runbook.
