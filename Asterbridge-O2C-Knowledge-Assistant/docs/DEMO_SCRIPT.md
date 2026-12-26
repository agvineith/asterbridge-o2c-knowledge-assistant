# Suggested demo script (2–3 minutes)

**0:00–0:25 — Business context**

“I built a no-code Order-to-Cash knowledge assistant for a fictional company, Asterbridge Components. Finance teams need consistent answers about credit, invoicing, collections, cash application and disputes. Instead of relying on generic model knowledge, the assistant retrieves approved policy text and uses it as evidence.”

**0:25–0:55 — Architecture**

Show the n8n canvas. Explain the two branches: indexing the 12 synthetic policies into 24 overlapping chunks in the observed run, then searching and generating answers via the OpenRouter model. Explain the shared embedding model.

**0:55–1:25 — Grounded answer**

Open the private chat; ask: “When should an overdue invoice be escalated to the Collections Manager?”
Show the 30-day answer and OTC-04 citation. If practical, show the retrieval log and confirm the policy evidence (do not claim this check if not performed).

**1:25–1:45 — Abstention**

Ask: “What is the annual leave entitlement for employees at Asterbridge?” Show that the assistant says this is outside the knowledge base.

**1:45–2:15 — Evaluation and limitations**

“I tested the workflow and observed a correct answer and an appropriate refusal. I've prepared a 15-case evaluation checklist; individual additional outputs and retrieval traces still need to be documented for a verified pass rate. The in-memory store is temporary and the policies are fictional.”

**2:15–2:30 — Close**

“Next I would add persistent storage, document-level permissions and automated evaluation before considering an enterprise deployment.”

Record the live workflow and answer views if your course requires a demo. Hide account email addresses, API keys, credential screens and private URLs. Do not show actual employer data. The script is supplied; a video has not been recorded.
