# Kane · Personal AI Assistant

[简体中文](README.md) | **English**

A retrieval-augmented generation (RAG) assistant for candidate profiles. It retrieves evidence from Markdown documents, checks whether a question can be answered, generates a response, and validates its citations and factual support before publishing the answer. Email authentication, isolated conversations, administrator diagnostics, and feedback-driven regression testing complete the workflow.

The public version features Kane's cartoon avatar and personal assistant interface, with synthetic candidate profiles and project examples in its knowledge base.

## Screenshots

These screenshots were captured from the locally running public version using synthetic profiles, actual retrieval and reranking, and offline model responses.

### Assistant home

Start with a suggested question or type your own.

![Personal AI assistant home and suggested questions](docs/images/assistant-home.png)

### Multi-turn project Q&A

Follow up on a project. The assistant rewrites the retrieval query using the conversation history and answers using supporting evidence.

![Multi-turn Q&A about retrieval methods and hybrid retrieval](docs/images/multi-turn-chat.png)

### Insufficient evidence

The evidence gate identifies information missing from the knowledge base and returns a clear response.

![Response to a question about unrecorded competition awards](docs/images/evidence-refusal.png)

### RAG Inspector · Retrieval and evidence diagnostics

Inspect retrieval rankings, reranking scores, final context, and evidence decisions to trace the basis for an answer.

![Inspector showing hybrid retrieval results, source passages, and verification status](docs/images/retrieval-inspector.png)

## Architecture and code entry points

```text
Markdown → section/sliding-window chunks → BM25 + Embedding/FAISS
         → RRF → optional Cross-Encoder → bounded context expansion
         → Evidence Gate → generation → citation checks → factual verification
         → verified answer / standard refusal
History + current question → Query Rewrite → retrieval
```

- `backend/app/rag/pipeline.py` — Explicitly orchestrates retrieval, evidence selection, generation, and verification, making each stage easy to inspect and debug.
- `rag/bm25.py`, `dense.py`, `hybrid.py` — Combine keyword and semantic vector retrieval for technical terms and paraphrased questions.
- `rag/answerability.py`, `llm/client.py` — Evidence gating, structured output validation, citation checks, and post-generation factual verification.
- `api/chat.py`, `request_control.py` — Request admission, cooperative cancellation, and publication after verification.
- `auth.py` — One-time email sign-in links, session isolation, trusted-proxy IP resolution, and administrator permissions.
- `inspector.py`, `feedback_loop.py` — Retrieval diagnostics, user feedback, manual root-cause analysis, and regression case management.

The chat interface presents concise answers with citation IDs hidden. Final `/chat` and `/chat/stream` responses retain `sources`, while RAG Inspector exposes the original evidence and intermediate results.

## Run locally

Use Python 3.12.13. Install the dependencies, copy `.env.example`, configure your own `LLM_API_KEY` and `LLM_MODEL`, and start the service. The embedding and reranking models are downloaded on first use.

Windows PowerShell

```powershell
git clone https://github.com/Kane-952/candidate-rag-assistant-public.git
cd candidate-rag-assistant-public
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt
Copy-Item .env.example .env
# Set LLM_API_KEY and LLM_MODEL in a local editor
.\.venv\Scripts\python.exe scripts/start_local.py
```

macOS / Linux

```bash
git clone https://github.com/Kane-952/candidate-rag-assistant-public.git
cd candidate-rag-assistant-public
python3 -m venv .venv
.venv/bin/python -m pip install -r backend/requirements.txt
cp .env.example .env
# Set LLM_API_KEY and LLM_MODEL in a local editor
.venv/bin/python scripts/start_local.py
```

Open `http://127.0.0.1:8000/` and enter the example email address `reviewer@example.com`. The default `AUTH_DELIVERY=local` writes a sign-in link to a new `.txt` file under `.cache/auth-outbox/`. Copy the link into your browser to sign in. Set `INSPECTOR_ADMIN_EMAILS=["reviewer@example.com"]` and restart the service to enable administrator access for that email address.

<img src="docs/images/email-login.png" alt="Request a one-time email sign-in link" width="480">

`start_local.py` checks the knowledge base and index, rebuilds the index when documents change, and then starts the service on the loopback interface. To start it manually, run the following commands.

```bash
python scripts/build_index.py
python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000 --no-access-log
```

Stop the API before rebuilding the index, then restart it. Configuration, authentication databases, indexes, and logs are stored in local runtime directories excluded by `.gitignore`.

## Configuration and runtime behavior

`.env.example` provides the defaults. The model service uses `/chat/completions`, supports system and user messages, and returns JSON text. Set `LLM_BASE_URL` to the API base URL. Configure the DeepSeek thinking extension explicitly through `LLM_THINKING_MODE`.

The default embedding model is `BAAI/bge-small-zh-v1.5`, and the reranker is `cross-encoder/mmarco-mMiniLMv2-L12-H384-v1`. Both run on CPU. FastAPI serves the backend, and the frontend uses HTML, CSS, and JavaScript.

For the first question, model calls handle evidence assessment, answer generation, and factual verification. Follow-up questions add query rewriting. Questions and relevant evidence are sent to the configured model service, incurring API usage.

`MAX_PENDING_CHATS=4` caps the total number of active and queued chat requests. At capacity, requests receive HTTP 429 with `Retry-After`. A global lock serializes inference. Closing a streaming connection cancels queued work and subsequent stages, while an HTTP request already sent exits after its response or timeout. `LLM_TIMEOUT_SECONDS` sets the timeout for each HTTP request.

The streaming endpoint immediately emits `start`. Internal generation uses SSE. After citation checks and factual verification, the endpoint sends the answer as `delta` followed by `done`. Refusals emit `done`, and failures emit `error`. The client clears the current answer on failure. Successful answers are recorded in the conversation and feedback stores.

## Testing and evaluation

Offline regression results in Python 3.12.13 are **75 tests passed, with 2 dependency deprecation warnings**. Tests use model doubles, MockTransport, and temporary databases to cover chunking, retrieval fusion, evidence gating, citations, authentication, feedback, health checks, verified answer publication, proxy rate limiting, request admission, and cancellation.

```powershell
.\.venv\Scripts\python.exe -m pytest backend/tests -q
```

With the service running, execute `python scripts/evaluate_api.py` to assess project Q&A, follow-up questions, refusals, and citation consistency. The default local sign-in uses `reviewer@example.com`. Override the email address with `RAG_EVAL_EMAIL`. For SMTP mode, use `RAG_EVAL_SESSION_COOKIE` in the current terminal. Evaluation calls the configured model API and saves results to `data/processed/live_evaluation.json`.

See the [validation record](evaluation/VALIDATION.md) for detailed results and the [evaluation guide](evaluation/README.md) for test cases and procedures.

## Deployment

For production, use a single worker and HTTPS. Configure `APP_ENV=production`, `AUTH_DELIVERY=smtp`, administrator emails, SMTP, and LLM settings. Store the authentication and feedback SQLite databases in a protected persistent directory.

When using Nginx or Caddy on the same host, bind the backend to `127.0.0.1` and start it with `--no-proxy-headers`. Configure the proxy to overwrite `X-Forwarded-For` and `X-Real-IP` with the client address. The application resolves trusted forwarding information for loopback connections. Login request rate limiting and access logs use the same address-resolution logic.

`/health` checks the databases, index, and prewarmed models, returning `{"status":"ok"}` or `{"status":"unavailable"}`.

Render build command

```bash
pip install -r backend/requirements.txt && python scripts/build_index.py
```

Start command

```bash
uvicorn backend.app.main:app --host 0.0.0.0 --port $PORT --workers 1
```

After configuring persistent storage, set the health check path to `/health`.

## Limitations and future development

The current version reads Markdown and uses single-process serialized inference with in-memory conversations. Future improvements include PDF and Word ingestion, dependency locking, containerized deployment, persistent conversations, and concurrent request scheduling.

Offline engineering regression testing is complete. End-to-end evaluation will assess real-model answer quality, SMTP delivery, and deployment capacity. Evidence assessment and factual verification use model calls, with quality evaluation based on labeled questions and human review.

## Manual updates and licensing

The public repository has an independent Git history. To update it, export the selected source commit, replace the knowledge base and review identity assets, inspect changes, scan for sensitive information, and run tests before committing. See the [manual update guide](docs/PUBLIC_SYNC.md).

The repository currently has no project license. Dependencies and resources follow their respective licenses.
