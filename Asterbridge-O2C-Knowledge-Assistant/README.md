# Asterbridge O2C Knowledge Assistant

**Week 2 · Mastering Agentic AI · Enterprise Policy Q&A / RAG**  
**Project:** Vineith Ganesh | **Demonstrated:** 26 December 2026

An enterprise-style, read-only AI assistant for a fictional Order-to-Cash (O2C) finance team. It retrieves relevant procedural evidence before generating answers, includes document IDs, and is instructed to acknowledge missing evidence rather than guess.

> All company policies, controls, thresholds, examples and integration details are synthetic training data for the fictional Asterbridge Components Ltd. No real customer data, employer documentation, SAP data or production system access is included.

## Business problem

Finance operations teams need quick, consistent answers across credit control, billing, collections, disputes, cash application and reconciliation. A general-purpose model cannot be assumed to know a particular company's rules. This prototype uses retrieval-augmented generation (RAG) to ground responses in a defined knowledge base.

## Demonstrated workflow

| Component | Configuration |
|---|---|
| Orchestration | n8n Cloud (trial) |
| Corpus | 12 embedded fictional O2C policy documents, OTC-01 to OTC-12 |
| Document chunking | Recursive character splitter: 750 characters, 150-character overlap |
| Embeddings | OpenAI text-embedding-3-small via included n8n Cloud Gateway credits |
| Vector storage | n8n Simple Vector Store (in memory) |
| Retrieval | Top 5 matching chunks, exposed as an AI agent tool |
| Generation | OpenAI GPT-4.1 Mini via OpenRouter; temperature 0, maximum 650 tokens |
| Interface | Private n8n test chat; no public endpoint or finance actions |
| Run result | 24 chunks indexed successfully; two answer checks independently observed |

### Architecture

```mermaid
flowchart TD
  A[Manual indexing trigger] --> B[12 synthetic O2C policies]
  B --> C[Split into overlapping text chunks]
  C --> D[Embedding model]
  D --> E[(In-memory vector store)]
  F[Private user chat] --> G[O2C knowledge assistant]
  G <-->|Search tool| H[Embed question and retrieve top 5 chunks]
  H <--> E
  G <-->|Model calls| I[GPT-4.1 Mini via OpenRouter]
  G --> J[Grounded answer, next steps, source IDs or uncertainty]
```

The workflow uses two branches: an indexing branch that populates the knowledge store and a chat branch that uses the retrieval tool. See [architecture and design decisions](docs/ARCHITECTURE.md).

## Repository structure

```text
README.md
workflow/
  asterbridge-o2c-rag.json
knowledge_base/
  OTC-01 ... OTC-12 (Markdown documents)
evaluation/
  test_cases.csv
  RESULTS.md
docs/
  ARCHITECTURE.md
  DEMO_SCRIPT.md
.gitignore
```

The JSON is a credential-free adaptation of the author's tested n8n export. The corpus is already embedded in the workflow, so the Markdown documents are for inspection and maintenance; uploading them again is unnecessary. The shareable JSON has not been re-imported or executed after sanitisation.

## Reproduce the demo

1. Open n8n Cloud or a compatible self-hosted instance. In a new workflow, use the editor's three-dot menu and choose **Import JSON** (also called **Import from File** on older versions). Select `workflow/asterbridge-o2c-rag.json`.
2. Configure **OpenRouter Chat Model** with your own OpenRouter API key and select `openai/gpt-4.1-mini`. Create the key at [OpenRouter](https://openrouter.ai/keys); keep it in n8n credentials, not in the JSON. Set a small credit limit and check available credits before running.
3. Configure **Embeddings – Index** and **Embeddings – Search**. Select the same credential and `text-embedding-3-small` in both nodes. The demonstrated Cloud trial used included Gateway credits; if unavailable, use your own compatible OpenAI embedding credential. Do not paste an OpenRouter key into the default OpenAI endpoint or assume Gateway credits are available on self-hosted installations. Check your available credit balance; usage and provider availability vary.
4. Save as a draft. Keep the Chat Trigger private. Confirm the indexing and search vector nodes use the same memory key.
5. Run **Run this first – Index policies** using the editor's Execute control. Check that indexing completes successfully. The original demo returned 24 text chunks.
6. Open the private test chat. Ask: **When should an overdue invoice be escalated to the Collections Manager?** Expected answer: 30 days overdue, citing OTC-04.
7. Ask: **What is the annual leave entitlement for employees at Asterbridge?** Expected: acknowledge no evidence in the knowledge base.
8. Inspect agent execution logs and Search O2C Policies tool results. Compare the retrieved passages, answer and stated sources using [the evaluation checklist](evaluation/test_cases.csv). Record actual outputs and failures.

If the vector store is empty after restart, re-run the indexing branch. The Clear Store setting replaces existing entries for that demo memory key. If importing multiple copies into one instance, give each copy its own memory key (the index and search nodes must have the same key). Do not run indexing against a shared or real-data store.

## Evaluation

The indexing run and two examples were captured in screenshots during the project. The remaining individual answers and retrieval traces were not supplied; 15/15 success is not claimed. The [evaluation report](evaluation/RESULTS.md) distinguishes directly observed results, user-reported testing and proposed regression cases. It does not establish production readiness.

## Security and limitations

- Read-only prototype. The assistant does not connect to ERP, send customer communications, post cash, approve credit, or write off balances.
- An LLM can still make mistakes or fabricate citations despite the prompt. Validate retrieved evidence rather than trusting document IDs alone.
- The in-memory vector index can disappear on restart; this is not a durable production database. Do not use this as a multi-tenant service.
- Policies are embedded in one workflow field. Source IDs are repeated in text, but chunks can cross document boundaries. A production system should ingest documents individually with document-level metadata, access controls and versioning.
- Test with fictional documents only. API providers process the text sent to them. Keep secrets in credentials and minimise access.
- This is a learning project; no public webhook, real financial advice, production accuracy or formal security approval is claimed.

## Documentation

- [Architecture and limitations](docs/ARCHITECTURE.md)
- [Evaluation results](evaluation/RESULTS.md)
- [Demo walkthrough](docs/DEMO_SCRIPT.md)
- [n8n workflow import documentation](https://docs.n8n.io/workflows/export-import/)
- [OpenRouter API authentication](https://openrouter.ai/docs/api_reference/authentication)

No software licence has been selected for this repository. Choose an appropriate licence if you intend others to reuse your project.
