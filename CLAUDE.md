# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

DocuMind — a RAG chatbot that answers questions about documents. Built as a course project (AI System Design) where each git branch adds one feature on top of the previous. The current branch (`01-basic-rag`) has the base RAG pipeline: ingestion, vector search, LangGraph flow, CLI, Streamlit UI, and offline tests.

## Commands

```bash
uv sync                                        # install/update deps
uv run pytest -q                               # all tests (offline, no API key)
uv run pytest tests/test_rag.py                # just the RAG tests
uv run pytest tests/test_rag.py::test_ingest_twice_does_not_duplicate  # single test
uv run ruff check .                            # lint
uv run python scripts/check_setup.py           # verify .env + API connectivity
uv run python -m app.cli ingest                # ingest data/sample → vector store
uv run python -m app.cli ask "question"        # one-shot question
uv run python -m app.cli chat                  # interactive REPL
uv run python -m app.cli reset                 # wipe the vector store
uv run streamlit run ui/streamlit_app.py       # browser UI
```

## Architecture

### Provider factories (the only place external services are configured)

- `app/providers/llm.py` → `get_llm(settings)` returns `ChatOpenAI` using `OPENAI_API_KEY` directly (standard OpenAI endpoint)
- `app/providers/embeddings.py` → `get_embeddings(settings)` returns `OpenAIEmbeddings`
- `app/providers/vectorstore.py` → `get_vector_store(settings, embeddings)` returns `Chroma` (persisted to `storage/chroma/`)
- `app/retrieval/retriever.py` → `get_retriever(vector_store, top_k)` wraps the store as a retriever

Factories take `Settings` explicitly (they don't call `get_settings()` themselves), which is what lets tests inject dummy settings.

Everything else codes against LangChain's abstract interfaces (`BaseChatModel`, `BaseRetriever`, `VectorStore`), so swapping a provider touches one file.

### LangGraph flow (`app/graph/`)

The question-answering pipeline is a `StateGraph` over `ChatState` (a TypedDict: question, history, route, documents, answer). Nodes are small functions built by `make_*` factories that accept dependencies and return `state → updates`:

```
START → route ─┬─ "chat" ─────► chat ─────────────────► END
               └─ "documents" ─► retrieve → generate ──► END
```

`app/graph/builder.py` wires nodes and edges; `build_graph(llm, retriever)` takes abstract interfaces so tests can pass fakes. `create_graph(settings)` is the production entry point that builds real providers. `app/graph/nodes.py` holds the `make_*` node factories. Later branches add nodes and edges without restructuring.

### Ingestion pipeline (`app/ingestion/`)

`load_path()` → `split_documents()` → `vector_store.add_documents()`. Chunk IDs are content-hashes (`sha256` of source + page + start_index + content), so re-ingesting the same file overwrites rather than duplicates.

### Generation (`app/generation/`)

All LLM calls are small chains (`prompt | llm | StrOutputParser`). Three prompts (router, chat, RAG) are defined in `prompts.py`. `generator.py` exports `classify_question`, `chat_reply`, `generate_answer`. History is trimmed to the last 10 messages (`HISTORY_LIMIT`) before reaching any prompt.

### Configuration (`app/config.py`)

One `Settings` class (pydantic-settings) reads `.env`. No other module reads `os.environ` directly — everything uses `get_settings()` (cached with `lru_cache`). `Settings` uses `SecretStr` for API keys so they don't leak in logs or repr. Env vars: `OPENAI_API_KEY`, `LLM_MODEL` (default `gpt-4o-mini`), `TEMPERATURE` (default unset = model default; some models reject other values, so set it only if yours allows), `EMBEDDING_MODEL`, `CHROMA_PATH`, `COLLECTION_NAME`, `CHUNK_SIZE` (800), `CHUNK_OVERLAP` (150), `TOP_K` (4). Because `.env` is read from the project root, tests must build `Settings(_env_file=None, ...)` to stay hermetic.

### UI (`ui/streamlit_app.py`)

Thin layer: collects input, calls the same graph the CLI uses, displays output. `ui/architecture.py` renders the architecture diagram view. The UI has two views toggled by a radio: Chat and Architecture.

## Testing conventions

Tests run fully offline with no API key using `FakeListChatModel`, `DeterministicFakeEmbedding`, and `InMemoryVectorStore`. The `conftest.py` fixture creates `Settings(_env_file=None, ...)` with dummy keys. UI tests use Streamlit's `AppTest` harness with a monkeypatched `build_graph`. To add a new test: pass fakes into `build_graph()` (not `create_graph()`) and assert on the returned state dict.

## Other directories

- `sections/01-basic-rag/` holds the course walkthrough (`README.md`) and `naive_rag.py`, a standalone one-file RAG script. It is teaching material, not part of the `app/` package.
- `syllabus.md` and the top-level `README.md` describe the full branch roadmap (01 → 18+).

## Dependencies

`pyproject.toml` lists `anthropic[vertex]` and `openai` as direct dependencies, but nothing in `app/` imports `anthropic`. The app only uses OpenAI via `langchain-openai`.

## CI

GitHub Actions (`.github/workflows/ci.yml`): `uv sync` → `ruff check .` → `pytest -q`.

## Key constraints

- **LLM and embeddings**: Both use OpenAI directly via `OPENAI_API_KEY`. The model is set by `LLM_MODEL`. `scripts/check_setup.py` verifies the key and model with a live call.
- **Branch-per-section**: Code grows across numbered branches (`01-basic-rag`, `02-ingestion`, ...). `main` holds only the syllabus. Each branch builds on the previous one. Don't merge features from later branches into earlier ones.
- **Python 3.11+**, managed by `uv`. Ruff for linting (line-length 100, rules: E, F, I, B, UP, SIM).
- **Dependencies**: New node functions must be pure `state → dict` (no side effects, no direct provider construction). They receive dependencies via the `make_*` factory pattern so they remain testable with fakes.
