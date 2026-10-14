# 🧠 Cerebro v2: AI-Powered Personal Knowledge Base on Cloudflare Workers

A high-performance, multi-tenant "second brain" running entirely within the Cloudflare edge ecosystem on the Workers Paid plan ($5/month). Users save URLs, notes, files, PDFs, audio memos, and highlights from anywhere. Workers AI autonomously extracts, transcribes, chunks, vectorizes, and summarizes incoming content. A hybrid search engine (FTS5 + Vectorize + BGE Reranker) and streaming RAG conversational interface allow users to interact naturally with their synthesized knowledge. External AI agents (Cursor, Claude Desktop, ChatGPT) interface directly via an edge Model Context Protocol (MCP) server. Built-in cost safeguards, circuit breakers, and edge rate limiters keep infrastructure spend completely predictable under viral traffic.

---

## 1. Architectural Evolution: v1 vs. v2

| Component / Subsystem | v1 Architecture (Baseline) | v2 Architecture (Finalized Edge Stack) | Architectural Impact & Rationale |
|---|---|---|---|
| **Vector Storage & Search** | Stored as serialized JSON text arrays in D1 SQLite; in-memory cosine similarity loop | **Cloudflare Vectorize** index (`cerebro-chunks`) with native metadata filtering (`userId`) | Eliminates $O(N)$ row-scanning bottlenecks in D1; queries scale sub-linearly with strict tenant isolation. |
| **Lexical Search** | Generic `LIKE '%...%'` queries | **D1 SQLite FTS5** virtual table with Porter stemmer, BM25 scoring, and auto-sync triggers | Sub-millisecond keyword lookup for technical strings, code snippets, and exact terminology. |
| **Retrieval Architecture** | Pure vector distance | **Hybrid Search via Reciprocal Rank Fusion (RRF)** ($k=60$) + **BGE-Reranker-Base** | Solves dense vector hallucination on exact keyword hits while retaining conceptual semantic matching. |
| **Async Processing** | Monolithic Queue consumer executing 10 sequential, un-checkpointed tasks | **Cloudflare Workflows** (`IngestPipeline`) with deterministic step retries and checkpoints | Fault-tolerant execution: step failures (e.g., third-party network timeouts) do not restart the entire pipeline. |
| **Workers AI Models** | `llama-3-8b-instruct`, `bge-base-en-v1.5` | `@cf/meta/llama-3.1-8b-instruct-fp8-fast`, `@cf/baai/bge-m3`, `@cf/baai/bge-reranker-base` | **~6x lower neuron consumption**, multilingual vector embeddings (1024-d), and state-of-the-art cross-encoding. |
| **AI Budget Protection** | Global KV counter `ai:budget:YYYY-MM-DD` | **BudgetGuard Durable Object** with 2-phase reservation protocol (`reserve` $\rightarrow$ `commit` / `release`) | Eliminates distributed race conditions under viral load; guarantees deterministic platform-wide spending caps. |
| **Edge Rate Limiting** | Custom KV sliding window ($5/M writes overage) | Native Cloudflare **Rate Limiting Binding** | Zero KV operational write overhead; enforces hardware-level edge mitigation against brute-force attacks. |
| **Live Synchronization** | Active DO polling or unbounded DO WebSocket loops | Durable Object with **WebSocket Hibernation API** | Inactive WebSocket connections serialize to disk; zero DO compute wall-clock charges when clients are idle. |
| **AI Observability** | Uncached, unlogged direct Workers AI binding calls | **Cloudflare AI Gateway** | Automated semantic caching, per-model request telemetry, fallback routing, and upstream provider throttling. |
| **Metrics & Telemetry** | High-frequency write transactions to D1 `usage_tracking` | **Cloudflare Analytics Engine** | Non-blocking edge telemetry via streaming columnar storage; preserves D1 daily write quotas. |
| **Frontend Delivery** | Single-file Vanilla JS + runtime Tailwind CDN script | **Preact + Vite + Tailwind CSS** built into static assets, deployed via Workers Static Assets | Production-grade bundle (~35KB gzipped), no runtime CDN DOM parsing overhead, full offline PWA support. |
| **Ingress Channels** | Web UI form only | Web SPA, Chrome/Firefox Extension (MV3), PWA Share Target, Inbound Email Routing, File Importers, MCP | Effortless omnichannel capture from any application, operating system, or device. |

---

## 2. System Architecture

```mermaid
graph TB
    subgraph "Ingress & Edge Clients"
        UI[Preact PWA / Mobile Share Target]
        EXT[Browser Extension - MV3]
        MAIL[Inbound Email Routing]
        MCPC[AI Clients: Claude / Cursor / Agents]
    end

    subgraph "Edge API Gateway (Hono on Workers)"
        API[Main API Worker]
        MCP[MCP Server - Agents SDK]
        EMAIL[Email Ingestion Worker]
        RL[Cloudflare Rate Limiting Binding]
        AUTH[Auth, Session & CSRF Engine]
    end

    subgraph "Edge Storage Tier"
        D1[(Cloudflare D1 + SQLite FTS5)]
        VEC[(Cloudflare Vectorize)]
        R2[(Cloudflare R2 Object Storage)]
        KV[(Cloudflare KV - Sessions & Global Flags)]
    end

    subgraph "Stateful Coordination (Durable Objects)"
        SYNC[LiveSync DO - WebSocket Hibernation]
        BUDGET[BudgetGuard DO - Atomic Spending Governor]
    end

    subgraph "Asynchronous Pipeline (Workflows & Queues)"
        Q[Cloudflare Queue - cerebro-ingest]
        WF[Cloudflare Workflows - IngestPipeline]
        CRON[Cloudflare Scheduled Cron Handlers]
    end

    subgraph "Inference & AI Platform (Workers AI via AI Gateway)"
        GW[Cloudflare AI Gateway]
        LLM[Llama 3.1 8B FP8 Fast]
        EMB[BGE-M3 Multilingual Embeddings]
        RR[BGE Reranker Base]
        MD[Workers AI toMarkdown / Whisper V3 Turbo]
        BR[Cloudflare Browser Rendering Binding]
    end

    UI & EXT --> API
    MAIL --> EMAIL --> Q
    MCPC --> MCP --> API
    API --> RL & AUTH
    API --> D1 & VEC & R2 & KV
    API --> SYNC
    API --> Q --> WF
    WF --> BUDGET
    WF --> GW --> LLM & EMB & RR & MD
    WF --> BR
    WF --> D1 & VEC & R2
    WF --> SYNC
    CRON --> Q & D1
    SYNC -->|WebSocket Push| UI
```

---

## 3. Financial Engineering & Unit Economics

Cloudflare Workers AI bills compute in **Neurons** at **$0.011 per 1,000 Neurons**. Every account receives **10,000 free Neurons daily**, resetting strictly at **00:00 UTC**.

### 3.1 Model Unit Economics

| Model | Task Scope | Pricing per Million Tokens | Neurons per Million Tokens | Effective Cost per Unit |
|---|---|---|---|---|
| `@cf/meta/llama-3.1-8b-instruct-fp8-fast` | Summarization & Synthesis | $0.045 (input) / $0.384 (output) | 4,119 (input) / 34,868 (output) | ~$0.00021 / call |
| `@cf/baai/bge-m3` | 1024-d Dense Embeddings | $0.012 (input) | 1,075 (input) | ~$0.00003 / doc (3K tok) |
| `@cf/baai/bge-reranker-base` | Hybrid Retrieval Reranking | $0.003 (input) | 283 (input) | ~$0.00002 / 20 chunks |
| `@cf/openai/whisper-large-v3-turbo` | Audio Memo Transcription | $0.0005 / audio min | 46.63 / audio min | ~$0.0005 / minute |

### 3.2 Typical Workload Consumption

* **Document Ingestion (3,000 input tokens, 250 output tokens):**

  $$\text{Neurons} = (3{,}000 \times 0.004119) + (250 \times 0.034868) + (3{,}000 \times 0.001075) = 12.36 + 8.72 + 3.23 = \mathbf{24.31\text{ neurons}} \ (\approx \$0.00027)$$

* **Conversational Query (4,000 context tokens, 400 generation tokens, 20-chunk reranking):**

  $$\text{Neurons} = (4{,}000 \times 0.004119) + (400 \times 0.034868) + (6{,}000 \times 0.000283) = 16.48 + 13.95 + 1.70 = \mathbf{32.13\text{ neurons}} \ (\approx \$0.00035)$$

* **Daily Free Tier Capacity:**

  $$\text{Daily Throughput} = \frac{10{,}000\text{ Neurons}}{24.31\text{ Neurons/Document}} \approx \mathbf{411\text{ fully processed items / day (Free)}}$$

### 3.3 Scaled Cost Projections (30% DAU, 3 items + 2 queries / active user / day)

| Registered Accounts | Active Daily Users | Total Daily Neurons | Cloudflare AI Cost / Month | Infrastructure Cost (Workers, D1, R2, KV) | Total Operating Expense |
|---|---|---|---|---|---|
| **100** | 30 | ~4,114 | **$0.00** (Free Allowance) | $5.00 (Base Workers Plan) | **~$5.00 / mo** |
| **1,000** | 300 | ~41,142 | **~$10.28** | $5.00 – $8.00 | **~$15 – $18 / mo** |
| **10,000 (Viral)** | 3,000 | ~411,418 | **~$132.47** | $15.00 – $25.00 | **~$147 – $157 / mo** |

---

## 4. Cost Safeguards & Fair-Usage Architecture

```mermaid
sequenceDiagram
    autonumber
    participant Pipeline as Workflow (IngestPipeline)
    participant Budget as BudgetGuard DO (Global)
    participant D1 as D1 Database
    participant AI as Workers AI (via AI Gateway)

    Pipeline->>Budget: reserve(userId, estimatedNeurons)
    alt Cap Exceeded or User Quota Depleted
        Budget-->>Pipeline: { ok: false, reason: "budget_exhausted" }
        Pipeline->>D1: UPDATE items SET ai_status = 'budget_exhausted'
    else Reservation Approved
        Budget-->>Pipeline: { ok: true, reservationId: "res_abc123" }
        Pipeline->>AI: Execute Llama 3.1 Summarization
        AI-->>Pipeline: Return Generated JSON Summary
        Pipeline->>Budget: commit(reservationId, actualNeurons)
        Pipeline->>D1: UPDATE items SET ai_status = 'done', summary = ...
    end
```

### 4.1 BudgetGuard Durable Object

An atomic singleton Durable Object (`idFromName("global")`) controls platform spend:

* **Two-Phase Reservation Protocol:** Operations reserve estimated capacity before invoking models. Uncommitted reservations automatically release after 10 minutes via Durable Object alarms.
* **Platform Ceilings:**
  * Global Daily Soft Cap: `300,000` Neurons/day (~$3.30/day).
  * Global Monthly Hard Cap: `6,000,000` Neurons/month (~$66.00/month).
  * When hard caps trip, automated AI summarization pauses, while BYOK users and basic vector search continue unaffected.
* **Master Circuit Breaker:** KV key `ai:enabled = false` immediately halts edge inference calls while retaining full read, create, and search functionalities.
* **Automated Webhook Alerts:** Sends an outbound alert payload to Discord/Slack when spending reaches 80% and 100% of the daily ceiling.

### 4.2 Fair-Usage Allocations

| Capability | Platform Allocation | BYOK (User-Supplied Key) |
|---|---|---|
| **AI Summaries & Classification** | 15 items / day | Unlimited |
| **Conversational RAG Queries** | 15 inquiries / day | Unlimited |
| **Vector Embeddings (BGE-M3)** | Always Guaranteed | Always Guaranteed |
| **Object Storage (R2)** | 1 GB / user | 10 GB |
| **Max File Upload Size** | 25 MB | 100 MB |
| **Voice Note Transcription** | 10 mins / day | Unlimited (via Whisper/OpenAI) |
| **Cross-Encoder Reranking** | Enabled (BGE-Reranker) | Enabled |
| **Model Context Protocol (MCP)** | Read + Write | Read + Write |

### 4.3 Efficiency Optimizations

1. **Global Canonical URL Cache (`summary_cache`):** Keyed on `SHA-256(canonical_url)`. Duplicate URLs bookmarked across distinct users bypass model inference entirely.
2. **Context Window Truncation:** Raw extracted markdown is strictly clamped to 3,000 input tokens prior to LLM summarization.
3. **Short Document Bypass:** Text inputs under 200 characters bypass summarization, directly proceeding to embedding generation.
4. **Fair Queueing:** Backlog re-queuing prioritizes newest items, capped at 20 items per user per execution batch to prevent single-tenant queue monopolization.

### 4.4 Cloudflare Edge Rate Limiting Bindings

* Standard Authenticated API: `120 requests / 60 seconds` per `userId`.
* Authentication Routes (`/login`, `/register`): `10 requests / 60 seconds` per client IP.
* Binary File Uploads: `30 requests / 60 seconds` per `userId`.
* Model Context Protocol (MCP): `60 requests / 60 seconds` per `api_token`.

---

## 5. Security & Threat Mitigation

* **SSRF Defense (`safe-fetch.ts`):** Ingestion fetches reject loopback addresses (`127.0.0.0/8`, `::1`), private networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), and link-local ranges (`169.254.0.0/16`). Enforces strict `http`/`https` protocols on ports 80/443, sets a 5 MB buffer limit, executes within a 10-second abort window, and recursively re-validates DNS targets across a maximum of 3 redirects.
* **Prompt Injection Containment:** Ingested web content is encapsulated within `<document data-untrusted="true">` XML nodes. System prompts instruct the LLM to treat inner contents exclusively as non-executable data. LLM summarizer output is forced into strict, parseable JSON schemas.
* **Data Cleansing & Content Security Policy (CSP):** Extracted reader views and user markdown are sanitized with DOMPurify prior to frontend rendering. CSP headers disallow inline scripts (`script-src 'self'`).
* **Cryptographic Credentials & Storage:** Passwords hashed with PBKDF2-SHA256 (100,000 iterations via WebCrypto) with unique 16-byte cryptographically secure salts. Sessions use 32-byte cryptographically secure entropy, stored hashed in KV, and issued over `HttpOnly; Secure; SameSite=Lax` cookies.
* **Zero-Knowledge BYOK Encryption:** User-supplied OpenAI/Anthropic API keys are encrypted at rest using AES-GCM-256 with key material derived from Worker environment secrets.
* **Strict Tenant Isolation:** All D1 queries mandate parameterized `WHERE user_id = ?` constraints; Vectorize lookups enforce `{ userId: currentUserId }` metadata filters; R2 file storage enforces tenant paths `u/{userId}/{itemId}/{fileName}`.

---

## 6. Complete Database Schema (D1 SQL)

### `migrations/0001_core.sql`

```sql
-- Users and Identity
CREATE TABLE users (
  id TEXT PRIMARY KEY,
  email TEXT UNIQUE NOT NULL COLLATE NOCASE,
  password_hash TEXT NOT NULL,
  display_name TEXT,
  email_verified INTEGER DEFAULT 0,
  byok_provider TEXT CHECK(byok_provider IN ('openai', 'anthropic', NULL)),
  byok_key_enc TEXT,
  inbound_email_token TEXT UNIQUE,
  settings TEXT DEFAULT '{}',
  created_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE api_tokens (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  token_hash TEXT UNIQUE NOT NULL,
  scopes TEXT NOT NULL DEFAULT 'read' CHECK(scopes IN ('read', 'read,write')),
  last_used_at TEXT,
  created_at TEXT DEFAULT (datetime('now'))
);

-- Core Content Items
CREATE TABLE items (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  type TEXT NOT NULL CHECK(type IN ('note', 'bookmark', 'file', 'highlight', 'audio', 'email')),
  source TEXT DEFAULT 'web' CHECK(source IN ('web', 'extension', 'share', 'email', 'import', 'mcp')),
  title TEXT NOT NULL,
  content TEXT,
  url TEXT,
  url_hash TEXT,
  summary TEXT,
  key_points TEXT,
  ai_status TEXT DEFAULT 'pending' CHECK(ai_status IN (
    'pending', 'processing', 'done', 'failed', 'quota_exceeded', 'budget_exhausted', 'skipped'
  )),
  ai_category TEXT,
  workflow_id TEXT,
  r2_key TEXT,
  file_size INTEGER,
  file_type TEXT,
  word_count INTEGER,
  is_dead_link INTEGER DEFAULT 0,
  last_checked_at TEXT,
  last_opened_at TEXT,
  resurface_at TEXT,
  resurface_interval INTEGER DEFAULT 3,
  trashed_at TEXT,
  created_at TEXT DEFAULT (datetime('now')),
  updated_at TEXT DEFAULT (datetime('now'))
);

-- Chunk Index for Vector Citations
CREATE TABLE chunks (
  id TEXT PRIMARY KEY,
  item_id TEXT NOT NULL REFERENCES items(id) ON DELETE CASCADE,
  user_id TEXT NOT NULL,
  idx INTEGER NOT NULL,
  text TEXT NOT NULL,
  token_count INTEGER
);

-- Shared Deduplication Cache
CREATE TABLE summary_cache (
  url_hash TEXT PRIMARY KEY,
  title TEXT,
  content TEXT,
  summary TEXT,
  key_points TEXT,
  category TEXT,
  hits INTEGER DEFAULT 1,
  created_at TEXT DEFAULT (datetime('now'))
);

-- Bidirectional Graph Links
CREATE TABLE item_links (
  user_id TEXT NOT NULL,
  from_id TEXT NOT NULL REFERENCES items(id) ON DELETE CASCADE,
  to_id TEXT NOT NULL REFERENCES items(id) ON DELETE CASCADE,
  score REAL NOT NULL,
  PRIMARY KEY (from_id, to_id)
);

-- Taxonomy System
CREATE TABLE tags (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  color TEXT DEFAULT '#6B7280',
  is_ai INTEGER DEFAULT 0,
  UNIQUE(user_id, name)
);

CREATE TABLE item_tags (
  item_id TEXT NOT NULL REFERENCES items(id) ON DELETE CASCADE,
  tag_id TEXT NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
  PRIMARY KEY (item_id, tag_id)
);

-- Daily Telemetry & Quota Tracking
CREATE TABLE usage_daily (
  user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  date TEXT NOT NULL,
  ai_items INTEGER DEFAULT 0,
  chat_queries INTEGER DEFAULT 0,
  audio_minutes REAL DEFAULT 0,
  neurons INTEGER DEFAULT 0,
  PRIMARY KEY (user_id, date)
);

-- Query Optimization Indexes
CREATE INDEX idx_items_user_created ON items(user_id, created_at DESC) WHERE trashed_at IS NULL;
CREATE INDEX idx_items_user_type ON items(user_id, type);
CREATE INDEX idx_items_ai_status ON items(ai_status) WHERE ai_status IN ('budget_exhausted', 'failed');
CREATE INDEX idx_items_url_hash ON items(user_id, url_hash);
CREATE INDEX idx_items_resurface ON items(user_id, resurface_at);
CREATE INDEX idx_items_trashed ON items(trashed_at) WHERE trashed_at IS NOT NULL;
CREATE INDEX idx_chunks_item ON chunks(item_id);
CREATE INDEX idx_links_from ON item_links(user_id, from_id, score DESC);
CREATE INDEX idx_tokens_user ON api_tokens(user_id);
```

### `migrations/0002_fts.sql`

```sql
-- SQLite Full-Text Search (FTS5) Virtual Table
CREATE VIRTUAL TABLE items_fts USING fts5(
  title, content, summary,
  content='items', content_rowid='rowid',
  tokenize='porter unicode61'
);

-- Automatic FTS Synchronization Triggers
CREATE TRIGGER items_ai AFTER INSERT ON items BEGIN
  INSERT INTO items_fts(rowid, title, content, summary)
  VALUES (new.rowid, new.title, new.content, new.summary);
END;

CREATE TRIGGER items_ad AFTER DELETE ON items BEGIN
  INSERT INTO items_fts(items_fts, rowid, title, content, summary)
  VALUES ('delete', old.rowid, old.title, old.content, old.summary);
END;

CREATE TRIGGER items_au AFTER UPDATE ON items BEGIN
  INSERT INTO items_fts(items_fts, rowid, title, content, summary)
  VALUES ('delete', old.rowid, old.title, old.content, old.summary);
  INSERT INTO items_fts(rowid, title, content, summary)
  VALUES (new.rowid, new.title, new.content, new.summary);
END;
```

### `migrations/0003_chat.sql`

```sql
-- Conversational Sessions & Grounded Chat History
CREATE TABLE conversations (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title TEXT,
  created_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE messages (
  id TEXT PRIMARY KEY,
  conversation_id TEXT NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK(role IN ('user', 'assistant')),
  content TEXT NOT NULL,
  citations TEXT,
  created_at TEXT DEFAULT (datetime('now'))
);
```

---

## 7. Cloudflare Vectorize Configuration

Provision the vector index via Wrangler CLI:

```bash
wrangler vectorize create cerebro-chunks --dimensions=1024 --metric=cosine
wrangler vectorize create-metadata-index cerebro-chunks --property-name=userId --type=string
wrangler vectorize create-metadata-index cerebro-chunks --property-name=type   --type=string
```

* **Index Parameters:** 1024 dimensions, Cosine distance metric.
* **Vector ID Format:** `{itemId}:{chunkIndex}`.
* **Metadata Schema:** `{ userId: string, itemId: string, type: string, createdAt: string }`.
* **Chunking Configuration:** 400 tokens per chunk with 50-token overlaps; hard cap of 40 chunks per document to protect against large document runaway.
* **Isolated Multi-Tenant Retrieval Pattern:**

  ```typescript
  const vectorResults = await env.VECTORS.query(queryEmbedding, {
    topK: 30,
    filter: { userId: currentUserId },
    returnValues: false,
    returnMetadata: "all"
  });
  ```

---

## 8. Asynchronous Processing: `IngestPipeline` Workflow

Each queue payload `{ itemId, userId, priority }` triggers an isolated instance of `IngestPipeline`:

```
[Step 1: load-item]
  │ Fetch item from D1. Set ai_status = 'processing'. Emit LiveSync event to active websockets.
  ▼
[Step 2: extract]
  │ If Bookmark:
  │   - Check summary_cache by url_hash. If present, hydrate metadata and jump to Step 7.
  │   - Execute SSRF-safe fetch -> Readability parsing.
  │   - If extracted markdown < 500 characters, fallback to Browser Rendering binding.
  │ If Document (PDF/DOCX):
  │   - Read R2 stream -> Workers AI toMarkdown() conversion.
  │ If Audio:
  │   - Read R2 stream -> whisper-large-v3-turbo -> transcribe.
  │ If Note / Web Highlight / Email:
  │   - Extract directly from payload text fields.
  ▼
[Step 3: chunk]
  │ Partition sanitized markdown into ~400 token chunks (capped at 40 chunks max).
  ▼
[Step 4: embed]
  │ Batch-embed chunks via @cf/baai/bge-m3 (always executed, ~3 neurons / document).
  ▼
[Step 5: index]
  │ Batch upsert vector embeddings into Vectorize index.
  │ Insert chunk reference records into D1 `chunks` table.
  ▼
[Step 6: reserve-budget]
  │ RPC -> BudgetGuard.reserve(userId, estimatedNeurons) + daily quota check.
  │ IF REJECTED:
  │   Set ai_status = 'budget_exhausted' | 'quota_exceeded'; Jump to Step 9.
  ▼
[Step 7: summarize]
  │ If content length > 200 characters:
  │   Invoke @cf/meta/llama-3.1-8b-instruct-fp8-fast via AI Gateway.
  │   Force Structured JSON Schema -> { summary, key_points[], category, tags[] }.
  │   If public URL, populate global `summary_cache`.
  ▼
[Step 8: commit-budget]
  │ RPC -> BudgetGuard.commit(actualNeurons).
  │ Increment D1 `usage_daily` counters.
  ▼
[Step 9: link]
  │ Query Vectorize with average document vector for current user.
  │ Insert bidirectional graph entries into `item_links` where cosine similarity > 0.75.
  ▼
[Step 10: finalize]
  │ Update D1 items record (ai_status = 'done', updated_at = now).
  │ Emit Analytics Engine event.
  │ Dispatch WebSocket broadcast: { event: "item:ai_complete", itemId }.
```

---

## 9. Retrieval-Augmented Generation & Search Engine

### 9.1 Hybrid Search with Reciprocal Rank Fusion (RRF)

To ensure reliable retrieval across both exact syntax (code identifiers, technical terms) and high-level concepts, Cerebro v2 combines two parallel queries:

1. **BM25 Keyword Retrieval (D1 FTS5):**

   ```sql
   SELECT rowid, bm25(items_fts) AS rank
   FROM items_fts
   WHERE items_fts MATCH ?
   ORDER BY rank
   LIMIT 30;
   ```

2. **Dense Vector Retrieval (Vectorize):** Retrieves top 30 chunks matching the query embedding, filtered by `userId`.
3. **Rank Merging via RRF:** Results are scored and combined according to:

   $$\text{RRF\_Score}(d) = \sum_{m \in \{\text{FTS}, \text{Vector}\}} \frac{1}{k + \text{rank}_m(d)} \quad (k = 60)$$

4. **Cross-Encoder Reranking:** The merged top 20 documents are passed to `@cf/baai/bge-reranker-base`. The query and passage pairs are evaluated simultaneously to yield high-precision relevance scores.

### 9.2 Conversational RAG Architecture

* **Query Re-synthesis:** Rewrites multi-turn chat input into an independent retrieval query incorporating the last four conversational turns.
* **Context Assembly:** Selects top 8 reranked chunks (~3,000 token maximum), formatted with contextual XML tags:

  ```xml
  <context>
    <chunk id="1" title="...">...</chunk>
    <chunk id="2" title="...">...</chunk>
  </context>
  ```

* **Grounded Generation:** Executes `@cf/meta/llama-3.1-8b-instruct-fp8-fast` with strict system instructions to answer questions exclusively using cited facts (`[1]`, `[2]`). If the context is insufficient, it reports that the answer is not present in the user's library.
* **Streaming Protocol:** Streams response tokens over Server-Sent Events (SSE), followed by a final structured JSON event containing references: `[{ itemId, chunkId, title, url }]`.

---

## 10. Model Context Protocol (MCP) Server

Exposes the knowledge base to external AI environments via the Cloudflare Agents SDK mounted at `/mcp`:

| Tool Identifier | Scope | Parameters | Description |
|---|---|---|---|
| `search_knowledge` | `read` | `query` (str), `limit` (int) | Runs hybrid search and returns ranked document summaries, key points, and URLs. |
| `ask_knowledge` | `read` | `question` (str), `conversationId` (opt) | Executes grounded conversational RAG across user knowledge and returns cited answers. |
| `get_item` | `read` | `itemId` (str) | Fetches the complete markdown representation and metadata for a specific item. |
| `list_recent` | `read` | `type` (opt), `tag` (opt), `limit` (int) | Returns recently captured library items sorted chronologically. |
| `save_note` | `write` | `title` (str), `content` (str), `tags` (opt) | Saves a markdown note and enqueues background processing. |
| `save_url` | `write` | `url` (str), `tags` (opt) | Enqueues a URL for automated extraction, scraping, and vector indexing. |
| `tag_item` | `write` | `itemId` (str), `tags` (arr) | Updates the tags associated with an existing item. |

* **Authentication:** Handled via Bearer HTTP authorization headers verifying against SHA-256 hashed keys in `api_tokens`.
* **Standard Integration:** Full interoperability with Claude Desktop (`claude_desktop_config.json`) and Cursor via standard SSE/HTTP MCP bridges.

---

## 11. Complete `wrangler.toml`

```toml
name = "cerebro"
main = "src/index.ts"
compatibility_date = "2026-10-01"
compatibility_flags = ["nodejs_compat"]

[assets]
directory = "./frontend/dist"
binding = "ASSETS"
not_found_handling = "single-page-application"

[[d1_databases]]
binding = "DB"
database_name = "cerebro"
database_id = "<D1_DATABASE_ID>"
migrations_dir = "migrations"

[[r2_buckets]]
binding = "FILES"
bucket_name = "cerebro-files"

[[kv_namespaces]]
binding = "KV"
id = "<KV_NAMESPACE_ID>"

[[vectorize]]
binding = "VECTORS"
index_name = "cerebro-chunks"

[ai]
binding = "AI"

[browser]
binding = "BROWSER"

[[queues.producers]]
binding = "INGEST_QUEUE"
queue = "cerebro-ingest"

[[queues.consumers]]
queue = "cerebro-ingest"
max_batch_size = 10
max_batch_timeout = 5
max_retries = 3
dead_letter_queue = "cerebro-ingest-dlq"

[[workflows]]
name = "ingest-pipeline"
binding = "INGEST"
class_name = "IngestPipeline"

[[workflows]]
name = "account-deletion"
binding = "DELETE_ACCOUNT"
class_name = "AccountDeletion"

[[durable_objects.bindings]]
name = "LIVE_SYNC"
class_name = "LiveSync"

[[durable_objects.bindings]]
name = "BUDGET"
class_name = "BudgetGuard"

[[durable_objects.bindings]]
name = "MCP_OBJECT"
class_name = "CerebroMCP"

[[migrations]]
tag = "v1"
new_sqlite_classes = ["LiveSync", "BudgetGuard", "CerebroMCP"]

[[ratelimits]]
name = "RL_API"
namespace_id = "1001"
simple = { limit = 120, period = 60 }

[[ratelimits]]
name = "RL_AUTH"
namespace_id = "1002"
simple = { limit = 10, period = 60 }

[[ratelimits]]
name = "RL_UPLOAD"
namespace_id = "1003"
simple = { limit = 30, period = 60 }

[[analytics_engine_datasets]]
binding = "ANALYTICS"
dataset = "cerebro_events"

[[send_email]]
name = "MAILER"

[triggers]
crons = [
  "*/15 * * * *",  # Re-queue budget-exhausted items with available platform headroom
  "0 3 * * *",      # Daily dead-link inspection (HEAD checks) & failed item single retries
  "0 6 * * *",      # Spaced repetition resurfacing updates
  "0 0 * * 0",      # Weekly 30-day trash purging & summary cache eviction
  "0 14 * * 1"      # Opt-in weekly automated knowledge digest dispatch
]

[vars]
AI_GATEWAY_ID = "cerebro"
APP_URL = "https://cerebro.app"

# Production Secrets (Configure via `wrangler secret put <KEY>`):
# - SESSION_SECRET
# - BYOK_ENCRYPTION_KEY
# - ALERT_WEBHOOK_URL
```

---

## 12. Project Directory Structure

```
cerebro/
├── wrangler.toml
├── package.json
├── tsconfig.json
├── vitest.config.ts
├── migrations/
│   ├── 0001_core.sql                   # Users, items, chunks, tags, links, usage
│   ├── 0002_fts.sql                    # FTS5 virtual table and synchronization triggers
│   └── 0003_chat.sql                   # Conversations, messages, api_tokens
├── src/
│   ├── index.ts                        # Unified worker entrypoint: fetch, queue, cron, email
│   ├── env.ts                          # Env type bindings and interfaces
│   ├── middleware/
│   │   ├── auth.ts                     # PBKDF2 session verification and KV cache lookups
│   │   ├── csrf.ts                     # Cross-Site Request Forgery origin checks
│   │   ├── ratelimit.ts                # Edge rate limiting bindings integration
│   │   └── quota.ts                    # Fair-use quota inspection middleware
│   ├── routes/
│   │   ├── auth.ts                     # Registration, login, email verification, password resets
│   │   ├── items.ts                    # CRUD operations for notes, bookmarks, highlights
│   │   ├── search.ts                   # Hybrid RRF and reranked search endpoint
│   │   ├── chat.ts                     # Grounded SSE streaming conversational RAG
│   │   ├── tags.ts                     # Tag management
│   │   ├── files.ts                    # R2 upload presigning and direct streaming
│   │   ├── import.ts                   # Parsers: Pocket, Raindrop, HTML bookmarks, Notion, Readwise
│   │   ├── export.ts                   # GDPR archive export generator (ZIP)
│   │   ├── tokens.ts                   # API token management for Extension & MCP
│   │   ├── usage.ts                    # Quota telemetry and user consumption dashboard
│   │   └── ws.ts                       # WebSocket upgrade router to LiveSync DO
│   ├── workflows/
│   │   ├── ingest.ts                   # Step-driven IngestPipeline Workflow
│   │   └── account-deletion.ts         # Asynchronous cross-storage account purger
│   ├── durable-objects/
│   │   ├── live-sync.ts                # LiveSync DO using WebSocket Hibernation
│   │   └── budget-guard.ts             # Global atomic BudgetGuard DO
│   ├── mcp/
│   │   ├── server.ts                   # Model Context Protocol mounting via Agents SDK
│   │   └── tools.ts                    # MCP tool registration and execution handlers
│   ├── ai/
│   │   ├── gateway.ts                  # AI Gateway transport wrapper
│   │   ├── summarize.ts                # Structured JSON summarizer via Llama 3.1
│   │   ├── embed.ts                    # Batch embedding generator via BGE-M3
│   │   ├── rerank.ts                   # Cross-encoder ranker via BGE-Reranker
│   │   ├── chat.ts                     # Contextual query reformulation and synthesis
│   │   ├── prompts.ts                  # XML-delimited prompt templates
│   │   └── byok.ts                     # BYOK client transport for OpenAI / Anthropic
│   ├── search/
│   │   ├── fts.ts                      # Parameterized SQLite FTS5 query builder
│   │   ├── vector.ts                   # Vectorize client wrapper
│   │   └── hybrid.ts                   # Reciprocal Rank Fusion implementation
│   ├── ingest/
│   │   ├── safe-fetch.ts               # SSRF mitigation, IP parsing, redirect validator
│   │   ├── extract.ts                  # DOM Readability parser with Browser Rendering fallback
│   │   ├── chunk.ts                    # Sliding token chunker
│   │   └── importers/                  # Importers for Pocket, Raindrop, and HTML
│   ├── email/
│   │   ├── inbound.ts                  # Inbound email parsing handler
│   │   └── digest.ts                   # Weekly digest compiler
│   ├── cron/
│   │   ├── index.ts                    # Cron router
│   │   ├── requeue.ts                  # Budget-exhausted priority re-queuer
│   │   ├── deadlinks.ts                # Bookmark availability validator
│   │   ├── resurface.ts                # Spaced repetition scheduler
│   │   └── cleanup.ts                  # Trash purger and cache garbage collector
│   └── lib/
│       ├── crypto.ts                   # PBKDF2 hashing, AES-GCM encryption
│       ├── ids.ts                      # Prefixed nanoid / UUID generators
│       ├── url.ts                      # Canonical URL normalization and SHA-256 hashing
│       └── analytics.ts                # Analytics Engine streaming emitter
├── frontend/                           # Preact + Vite + Tailwind CSS SPA
│   ├── index.html
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   ├── manifest.json                   # Web App Manifest with share_target configuration
│   └── src/                            # SPA Views: Inbox, Graph, Chat, Reader, Settings
├── extension/                          # Browser Extension Manifest V3 (Chrome & Firefox)
│   ├── manifest.json
│   ├── background.ts
│   ├── popup/
│   └── content.ts
└── test/                               # Integration suite using @cloudflare/vitest-pool-workers
    ├── auth.test.ts
    ├── quota.test.ts
    ├── ssrf.test.ts
    ├── search.test.ts
    └── workflow.test.ts
```

---

## 13. Phased Execution Roadmap

```mermaid
gantt
    title Cerebro v2 Engineering Timeline
    dateFormat  YYYY-MM-DD
    section Phase 0: Foundation
    Edge Scaffolding, Migrations, CI/CD       :done, p0_1, 2026-11-01, 7d
    Auth, CSRF, Rate Limits, Items CRUD       :done, p0_2, after p0_1, 7d
    section Phase 1: Core AI Pipeline
    SafeFetch SSRF Guard & Ingest Workflows   :active, p1_1, after p0_2, 7d
    BGE-M3, Vectorize, Llama 3.1 & Budget DO  :p1_2, after p1_1, 7d
    section Phase 2: Launch MVP
    Hybrid RRF Search, Chat RAG & LiveSync    :p2_1, after p1_2, 7d
    Preact SPA & Bookmarks Importers          :p2_2, after p2_1, 7d
    Public Launch (Product Hunt / Twitter)    :milestone, launch, after p2_2, 0d
    section Phase 3: Omnichannel Capture
    Browser Extension, Email, Share & MCP     :p3_1, after launch, 14d
    section Phase 4: Media & Multi-Modal
    BYOK Provider Integration & Audio Whisper :p4_1, after p3_1, 14d
    section Phase 5: Retention & Discovery
    Spaced Repetition, Graph & Digest Cron    :p5_1, after p4_1, 14d
```

### Milestone Specifications

1. **Phase 0: Edge Foundation (Weeks 1–2)**
   * Set up TypeScript workspace, Wrangler bindings, and CI/CD pipelines via GitHub Actions.
   * Apply D1 migrations (`0001_core.sql`, `0002_fts.sql`, `0003_chat.sql`).
   * Implement PBKDF2 authentication, session cookie encryption in KV, anti-CSRF token handling, and edge rate-limiting middleware.
   * Establish items CRUD endpoints and signed R2 upload paths.

2. **Phase 1: Ingestion Pipeline & AI Governance (Weeks 3–4)**
   * Deploy `safe-fetch.ts` to defend against SSRF attacks.
   * Implement the `IngestPipeline` Workflow with step-level state checkpointing.
   * Set up BGE-M3 embedding generation and Vectorize index schemas.
   * Implement the `BudgetGuard` Durable Object with 2-phase reservations and daily spending limits.
   * Configure Cloudflare AI Gateway semantic caching.

3. **Phase 2: Launch MVP (Weeks 5–6)**
   * Build hybrid search combining D1 FTS5 (BM25) and Vectorize via Reciprocal Rank Fusion.
   * Implement streaming conversational RAG over Server-Sent Events with cited source chunks.
   * Deploy the `LiveSync` Durable Object with WebSocket hibernation.
   * Build the Preact SPA frontend (Inbox, Reader, Hybrid Search, Settings).
   * Integrate bookmark importers (Pocket, Raindrop, HTML).
   * **Public Launch.**

4. **Phase 3: Omnichannel Capture (Weeks 7–8)**
   * Release Manifest V3 Browser Extension (one-click bookmarking and highlight capture).
   * Implement PWA Web Share Target for native mobile sharing.
   * Configure Cloudflare Email Routing worker (`save+{token}@cerebro.app`).
   * Deploy Model Context Protocol (MCP) server for Claude Desktop and Cursor.

5. **Phase 4: Multi-Modal Processing & BYOK (Weeks 9–10)**
   * Implement user-managed BYOK credential encryption via AES-GCM-256 (OpenAI / Anthropic).
   * Integrate Whisper Large v3 Turbo audio transcription for uploaded voice memos.
   * Enable Cloudflare Browser Rendering fallback for JavaScript-rendered sites.

6. **Phase 5: Retention & Discovery Engine (Weeks 11–12)**
   * Implement Spaced Repetition resurfacing engine (`resurface_at` cron dispatcher).
   * Configure automated weekly knowledge digest emails via Workers Email.
   * Build interactive knowledge graph visualization using D3 Force.
   * Implement OAuth 2.0 provider integration for one-click MCP authentication.
