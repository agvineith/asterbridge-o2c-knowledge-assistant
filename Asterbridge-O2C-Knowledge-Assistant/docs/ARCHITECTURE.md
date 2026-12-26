# Architecture and design choices

## 1. Indexing branch
- Manual trigger runs on demand.
- Edit Fields node contains `knowledgeText` and corpus version 1.0.
- Default Data Loader reads the combined synthetic policy text.
- Recursive Character Text Splitter creates overlapping 750-character chunks with 150-character overlap. The observed run produced 24 chunks.
- Embeddings – Index converts each chunk into a vector. The Simple Vector Store stores chunks and associated embeddings in memory, replacing entries for the demo key.
- Metadata: corpus and version; individual document IDs are embedded in the policy text.

## 2. Retrieval and generation branch
- Private Chat Trigger receives the user's question.
- O2C Knowledge Assistant invokes Search O2C Policies for substantive policy questions.
- Embeddings – Search converts search queries into vectors using the same model as indexing.
- The retriever supplies up to five semantically similar chunks per tool invocation.
- OpenRouter GPT-4.1 Mini generates an answer using context. The system prompt requests source document IDs, uncertainty when no supporting evidence exists, and prohibits financial actions.
- Return Answer to Chat returns the generated output; intermediate steps are retained in the agent execution output for inspection.

## Why RAG?
The model is not retrained. Retrieval supplies specialised facts at question time. Using the same embeddings for indexing and search puts documents and queries into the same vector space. The initial project used in-memory storage because it required no additional paid database or service.

## Trust and verification
For each grounded answer, inspect the agent trace: search tool called, evidence returned, correct source ID and actual support for each claim. For out-of-scope questions, absence of fabricated details matters more than an arbitrary phrasing. Prompt instructions are not a security boundary. No actions are wired into the agent; only retrieval is provided.

## Future improvements
1. Persistent vector database with separate document IDs and chunk metadata.
2. Controlled document ingest, versioning, access checks and evaluation automation.
3. Deterministic policy calculators and validation for thresholds, if needed.
4. Prompt-injection testing, data privacy review, auditing and human approval for any future action.
5. Metrics: answer correctness, citation support, tool use, abstention accuracy, latency and per-query cost.

## Portable export changes
The author's saved export contained account-specific credential references and instance/workflow metadata. They are excluded from the shareable template. Model names were explicitly restored from the observed configuration; note text reflects the demonstrated Gateway credit configuration. The chat is explicitly kept private and its webhook identifier regenerated. The node graph, 12 synthetic documents and core settings are retained. No new execution of the final sanitised template was performed.
