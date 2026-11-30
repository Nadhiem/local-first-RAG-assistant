# Local RAG Lab

**A local-first document question-answering service with hybrid retrieval, cited answers, and an evaluation harness.**

This project demonstrates an end-to-end GenAI delivery path: ingest customer-style documents, retrieve evidence, generate a structured answer, return traceable citations, expose the workflow through an API, and measure retrieval and abstention behavior. Models run through [Ollama](https://ollama.com/); no hosted inference API or API key is required.

## What it does

- Loads UTF-8 Markdown and plain-text files from a local folder.
- Splits Markdown at headings and keeps source file, section, and line locations.
- Supports BM25 keyword, embedding-based semantic, and hybrid retrieval.
- Caches local embeddings in SQLite so unchanged passages are not re-embedded.
- Uses JSON Schema constrained output and validates citations against retrieved source labels.
- Asks the model to abstain when the evidence is insufficient and treats document text as untrusted input.
- Offers both a command-line interface and a FastAPI HTTP API.
- Includes a small benchmark for source retrieval and answerability/abstention behavior.

## Architecture

```mermaid
flowchart LR
    A[Markdown / text files] --> B[Heading-aware chunker]
    B --> C[BM25 ranking]
    B --> D[Ollama embeddings]
    D --> E[SQLite embedding cache]
    C --> F[Hybrid rank fusion]
    E --> F
    F --> G[Top evidence passages]
    G --> H[Local chat model]
    H --> I[Schema and citation validation]
    I --> J[CLI / FastAPI response]
```

The BM25 baseline is intentionally retained so you can compare lexical matching with semantic search. Hybrid ranking uses reciprocal-rank fusion instead of adding unlike raw scores. The returned score is a ranking signal, **not** a probability of answer correctness.

For EmbeddingGemma, query and document inputs use the model card's retrieval prompt format, including the section title for each document passage. See the [EmbeddingGemma retrieval prompt guidance](https://gemma.ai/models/embeddinggemma/model-card-v1/).

## Requirements

- Python 3.10+
- [Ollama](https://ollama.com/download) running locally
- `qwen2.5:3b` for answer generation
- `embeddinggemma` for semantic or hybrid retrieval

Pull the models once:

```bash
ollama pull qwen2.5:3b
ollama pull embeddinggemma
```

The embedding model is about 300M parameters and is a separate local download. Keyword retrieval does not require it.

## Install and run

```bash
git clone <your-repository-url>
cd local-rag-lab
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Ask a question with the BM25 keyword baseline:

```bash
python ask_docs.py "How many working days before planned time off should I ask?"
```

For a plain model call without document retrieval:

```bash
python ask_model.py "Explain retrieval-augmented generation in two sentences."
```

Compare semantic and hybrid retrieval:

```bash
python ask_docs.py "What should I report when my work computer stops functioning?" --retrieval semantic
python ask_docs.py "What should I report when my work computer stops functioning?" --retrieval hybrid
```

Pass your own folder of `.md` and `.txt` files:

```bash
python ask_docs.py "What is the travel expense deadline?" --docs ./my-documents --retrieval hybrid
```

The output includes the generated answer, the abstention flag, cited labels, and the exact source passages with section and line locations. The included fictional handbook lives in `sample_documents/`; project documentation under `docs/` is kept out of the default search corpus.

Keep private or customer documents outside the repository, for example in `~/rag-documents`, and pass that folder with `--docs`. Do not commit confidential source material.

## HTTP API

The API binds to loopback by default in this command:

```bash
python -m uvicorn api:app --host 127.0.0.1 --port 8000
```

Interactive API documentation is available at `http://127.0.0.1:8000/docs`.

```bash
curl http://127.0.0.1:8000/health
curl http://127.0.0.1:8000/documents
curl -X POST http://127.0.0.1:8000/query \
  -H 'Content-Type: application/json' \
  -d '{"question":"What details go in a broken laptop ticket?","retrieval":"hybrid","top_k":3}'
```

The API intentionally has no authentication layer and is configured for local development. Keep it bound to `127.0.0.1`; do not expose it to a network as-is.

## Evaluate retrieval and abstention

The benchmark contains answerable questions, wording variations, and questions whose answers are absent from the sample documents.

```bash
python evaluate.py --retrieval keyword --top-k 2
python evaluate.py --retrieval hybrid --top-k 2 --output results/hybrid.json
```

The report includes:

- **Answerable retrieval recall@k:** whether an expected section appeared among the retrieved passages.
- **Answerability accuracy:** whether the generated `insufficient_evidence` flag matches the benchmark label.
- **Unsupported precision and recall:** how well the model abstains on questions without an answer in the corpus.
- Per-question answers, sources, and citations for manual inspection.

This small hand-written set is a development benchmark, not proof of general reliability. Its answerability scores depend on the selected model and prompts. Inspect failures, add cases based on real workflows, and keep the benchmark fixed when comparing retrieval changes.

The [sample benchmark run](evals/sample-benchmark.md) records one local comparison with the exact model names and corpus size. Treat it as a reproducible demo, not a general performance claim.

## Configuration

Configuration is set with environment variables:

| Variable | Default | Purpose |
|---|---|---|
| `OLLAMA_HOST` | `http://localhost:11434` | Ollama server base URL |
| `OLLAMA_CHAT_MODEL` | `qwen2.5:3b` | Answer generation model |
| `OLLAMA_EMBEDDING_MODEL` | `embeddinggemma` | Default embedding model |
| `RAG_CACHE_PATH` | `data/embeddings.sqlite3` | SQLite cache path |
| `RAG_DOCS_DIR` | `sample_documents/` | Document folder used by the HTTP API |

The cache stores vectors keyed by a SHA-256 hash of text and model name; it does not store the original passage text. Delete the cache file to clear cached embeddings.

## Design choices and limitations

- **Local inference:** documents and prompts go to the configured Ollama host. Keep it on localhost for local-only processing.
- **Hybrid search:** BM25 matches help with names and exact terms; embeddings help with paraphrases; rank fusion combines their orderings.
- **Evidence boundaries:** structured output and citation-label validation catch malformed references, but they cannot guarantee that a cited passage truly supports every claim.
- **Prompt injection:** document passages are framed as untrusted data. Prompt wording is not a security boundary; do not let retrieved text directly authorize consequential actions.
- **Corpus scale:** this educational implementation scores passages in process. Large corpora need a vector index, incremental ingestion, access-control filters, and load testing.
- **Evaluation coverage:** the included benchmark is intentionally small. Expand it with customer-approved examples and domain-specific answer criteria before relying on the system.

See [architecture notes](docs/architecture.md), [evaluation notes](docs/evaluation.md), and [security notes](docs/security.md).

## Development checks

Run the unit suite with Python's standard library test runner:

```bash
python -m unittest discover -s tests -v
```

## Resume-ready project summary

Use only claims you can explain and demonstrate. Suggested bullets:

- Built a local-first RAG service in Python with heading-aware document chunking, BM25 and embedding retrieval, hybrid rank fusion, cached vectors, and citation-linked answers.
- Exposed document Q&A through FastAPI and created an evaluation harness reporting section-level Recall@k and abstention precision/recall across answerable, paraphrased, and unsupported questions.

Before adding performance numbers to a résumé, run the benchmark on a representative corpus, inspect every failure, and report the model, dataset size, retrieval mode, and top-k setting alongside the metric.
