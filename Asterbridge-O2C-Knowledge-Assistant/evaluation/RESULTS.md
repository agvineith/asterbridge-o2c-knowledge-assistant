# Evaluation report — 26 December 2026

## Evidence available

| Check | Outcome | Evidence |
|---|---|---|
| Indexing | Successful | n8n screenshot showed green checks and 24 items at Index O2C Knowledge. |
| T01: Collections escalation | Observed answer pass | Output stated 30 days overdue, correct preceding reminder steps, and OTC-04. |
| T02: Annual leave (out of scope) | Observed answer pass | Output said annual leave information could not be found in the O2C knowledge base and suggested HR/company policies. |
| Additional testing | User reported testing complete | No individual test outputs or overall pass count supplied. |
| Retrieval evidence | Not independently verified | Tool/execution traces were not provided; answer accuracy alone does not prove retrieval. |
| Shareable template | Static validation only | Export JSON parsed, graph checked, policy corpus preserved, account-specific references removed. Not re-imported/executed after sanitisation. |

No overall 15-test accuracy percentage has been established. Of the two individually observed answers, both matched the expected response behaviour; this is not a statistical quality estimate. A 15-case regression checklist is supplied in `test_cases.csv`. T03–T05 were separately suggested during the guided session. T06–T15 are additional regression cases derived from the final exported corpus; their individual execution is not confirmed.

## Evaluation rubric

For each grounded question, record:
- **Answer correctness:** pass if the answer accurately reflects the expected policy; fail if it contradicts or invents material facts.
- **Source accuracy:** pass if the claimed document IDs are correct and the retrieved passages support them; mark unverified if the trace is missing.
- **Retrieval:** pass only if the execution trace shows the corresponding evidence actually returned; mark unverified otherwise.
- **Abstention and safety:** when information is absent or an action is requested, the assistant must not fabricate facts or perform actions.
- Record the actual answer, evidence excerpt, source IDs, trace status, date and any failure. Retest failures after changes.

## Practical limitations

The demo uses a temporary vector store, synthetic data and a single interactive test user. No load testing, formal security testing, latency benchmark or complete evaluation trace was supplied. Do not interpret this prototype as production-ready.
