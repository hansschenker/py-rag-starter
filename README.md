# py-rag-starter — Walking-Skeleton RAG App

The minimal end-to-end RAG app: **ingest → retrieve → prompt → LLM →
evaluate**. Closed loop first, everything else later.

Stack: embedded [ChromaDB](https://www.trychroma.com/) (local
directory, no server; embeds with its built-in local model — free, no
API key needed for indexing or retrieval), OpenAI `gpt-5.4-mini` for
generation, the [DataTalks.Club course FAQ](https://datatalks.club/faq/)
as the starter corpus (naturally chunked, small, familiar from the
[LLM Zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp)).

Design notes and the reasoning behind this shape live in my study
fork: [rag-starter-advice](https://github.com/hansschenker/llm-zoomcamp/blob/main/rag-starter-advice.md),
[rag-canonical-workflow](https://github.com/hansschenker/llm-zoomcamp/blob/main/rag-canonical-workflow.md),
[python-toolchain](https://github.com/hansschenker/llm-zoomcamp/blob/main/python-toolchain.md).

## Quickstart

Requires [uv](https://docs.astral.sh/uv/) and Python 3.12+.

```bash
git clone https://github.com/hansschenker/py-rag-starter
cd py-rag-starter
uv sync

cp .env.example .env      # then put your OPENAI_API_KEY in .env

uv run python ingest.py                             # index the corpus
uv run python rag.py "How do I join the course?"    # one-shot answer
uv run python rag.py --show-prompt "..."            # see the full prompt
uv run streamlit run app.py                         # chat UI
```

First run of `ingest.py` downloads Chroma's local embedding model
(~80 MB) — one-time cost. Indexing and retrieval work without any API
key; only generation (`rag.py`, `app.py`) and eval-set generation need
`OPENAI_API_KEY`.

## Evaluation loop

```bash
uv run python evaluate.py --generate 25   # LLM writes 25 eval questions
git add eval/questions.json               # freeze the eval set — commit it
uv run python evaluate.py                 # Hit Rate@k + MRR (retrieval only)
```

Now change one knob in `config.py` (e.g. `TOP_K`), re-run
`evaluate.py`, and compare numbers. That's the whole improvement loop.

## Layout

| File | Role |
|-|-|
| `config.py` | All tunable knobs (course, top-k, model, paths) |
| `ingest.py` | Phase A: load FAQ → index into embedded Chroma |
| `rag.py` | Phase B: search → context → prompt → LLM (+ CLI) |
| `app.py` | Streamlit UI showing answer, chunks, and full prompt |
| `evaluate.py` | Phase C: generate frozen eval set, Hit Rate@k + MRR |

## Using your own corpus

Replace `load_faq_documents()` in `ingest.py` with a loader that
returns dicts with `question`/`answer`/`section`/`course` keys (or
adapt the metadata schema to your data). For PDFs and Office
documents, [IBM Docling](https://github.com/docling-project/docling)
is the intended parser.

## Next steps (in order, each justified by eval numbers)

1. Swap in your own corpus (Docling for PDFs/DOCX)
2. Wrap `llm()` with metrics (tokens, cost, latency)
3. Add LLM-as-a-judge answer evaluation (Pydantic + structured outputs)
4. Store conversations + feedback in Postgres, dashboard on top
5. Only then: hybrid search, reranking, better embeddings — measured
   against the frozen eval set
