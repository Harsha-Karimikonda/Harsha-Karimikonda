# 🧠 Cerebro — AI-Powered Personal Knowledge Base on Cloudflare Workers

Build a full-stack multi-user "second brain" application on Cloudflare Workers $5/month plan. Users save URLs, notes, and files — Workers AI automatically summarizes, categorizes, and enables semantic search. Built with cost safeguards to handle viral traffic safely.

## Architecture Overview

```mermaid
graph TB
    subgraph "Frontend (Workers Static Assets)"
        UI[SPA - Vanilla JS + Tailwind]
    end

    subgraph "API Layer (Hono on Workers)"
        API[Main API Worker]
        Auth[Auth Middleware]
        Quota[Quota Middleware]
        Rate[Rate Limiter]
    end

    subgraph "Storage"
        D1[(D1 - SQLite)]
        R2[(R2 - Files)]
        KV[(KV - Sessions/Cache)]
    end

    subgraph "Async Processing"
        Q[Queue - Content Pipeline]
        DO[Durable Object - Live Sync]
    end

    subgraph "AI (Budget-Capped)"
        AI[Workers AI]
        EMB["Embeddings (bge-base)"]
        SUM["Summarization (Llama 3)"]
    end

    subgraph "Scheduled Jobs"
        CRON[Cron Triggers]
    end

    UI --> API
    API --> Auth --> KV
    API --> Quota --> D1
    API --> Rate --> KV
    API --> D1
    API --> R2
    API --> DO
    API --> Q
    Q --> Quota
    Q --> AI
    AI --> EMB
    AI --> SUM
    Q --> D1
    CRON --> D1
    DO -->|WebSocket| UI
```

## Cloudflare $5/month Plan — What You Get

| Service | Free Allowance | Overage Cost |
|---|---|---|
| **Worker Requests** | 10M/month | $0.30 / million |
| **D1 Reads** | 25B rows/month | $0.001 / million rows |
| **D1 Writes** | 50M rows/month | $1.00 / million rows |
| **D1 Storage** | 5GB | $0.75/GB |
| **R2 Storage** | 10GB/month | $0.015/GB |
| **R2 Ops** | 10M read + 10M write | $0.36–$4.50 / million |
| **KV Reads** | 10M/month | $0.50 / million |
| **KV Writes** | 1M/month | $5.00 / million |
| **Durable Objects** | 1M requests | $0.15 / million |
| **Queues** | 1M ops/month | $0.40 / million |
| **Workers AI** | 10K neurons/day | Pay-per-use |

## Cost Projections

| Scenario | Workers + D1 + KV + R2 | AI | Total |
|---|---|---|---|
| **~100 users** | $5 (included) | Free | **$5/mo** ✅ |
| **~1,000 users** | $5–8 | $30–90 | **$35–100/mo** ⚠️ |
| **Viral (10K+)** | $10–20 | $300+ | **$300+/mo** 🔴 |

## Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Auth | Email/password + KV sessions | Simple, self-contained, no external deps |
| Frontend | Vanilla JS + Tailwind CDN | Single Worker deployment, no build step for frontend |
| Users | Multi-user | Public app for Twitter launch |
| AI Processing | Lazy + budget-capped | Cost protection for viral scenarios |

---

## Cost Safeguards

### 1. Per-User Daily AI Quota
- Each user gets **5 AI-processed items per day** (configurable in KV)
- Tracked in `usage_tracking` D1 table
- Once quota is hit, items are saved but marked `ai_status = 'quota_exceeded'`
- Users can still search, browse, and manually organize — AI summaries are a bonus

### 2. Global Daily AI Budget
- Global counter in KV: `ai:budget:YYYY-MM-DD` → neuron count
- Default cap: **8,000 neurons/day** (under the 10K free tier)
- When global budget is hit, queue consumer skips AI processing, marks items as `ai_status = 'budget_exhausted'`
- Next day, a cron job re-queues unprocessed items

### 3. Lazy AI Processing
- AI processing is triggered **only when an item is created**, not eagerly on page load
- Summarization is skipped for short content (< 200 chars)
- Embeddings are generated for all items (cheap: ~50 neurons each)
- Summarization only for bookmarks and long notes (expensive: ~1000 neurons each)

### 4. Rate Limiting
- KV-based sliding window: **60 requests/minute per user**
- Unauthenticated endpoints: **20 requests/minute per IP**
- File uploads: **10/hour per user**

---

## Proposed Implementation

### 1. Project Scaffolding

- `cerebro/wrangler.toml` — Wrangler config with all bindings (D1, R2, KV, Queues, Durable Objects, AI, Cron)
- `cerebro/package.json` — Dependencies: wrangler, hono, typescript, @cloudflare/workers-types
- `cerebro/tsconfig.json` — TypeScript config targeting ES2022

### 2. Database Schema (D1)

```sql
-- Users
CREATE TABLE users (
  id TEXT PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  display_name TEXT,
  created_at TEXT DEFAULT (datetime('now')),
  settings TEXT DEFAULT '{}'
);

-- Items (notes, bookmarks, files)
CREATE TABLE items (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id),
  type TEXT NOT NULL CHECK(type IN ('note', 'bookmark', 'file')),
  title TEXT NOT NULL,
  content TEXT,
  url TEXT,
  summary TEXT,
  ai_status TEXT DEFAULT 'pending' CHECK(ai_status IN ('pending', 'processing', 'done', 'failed', 'quota_exceeded', 'budget_exhausted', 'skipped')),
  ai_category TEXT,
  r2_key TEXT,
  file_size INTEGER,
  file_type TEXT,
  is_dead_link INTEGER DEFAULT 0,
  trashed_at TEXT,
  created_at TEXT DEFAULT (datetime('now')),
  updated_at TEXT DEFAULT (datetime('now'))
);

-- Embeddings (stored as JSON arrays for cosine similarity)
CREATE TABLE embeddings (
  item_id TEXT PRIMARY KEY REFERENCES items(id) ON DELETE CASCADE,
  vector TEXT NOT NULL,
  model TEXT DEFAULT 'bge-base-en-v1.5',
  created_at TEXT DEFAULT (datetime('now'))
);

-- Tags
CREATE TABLE tags (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id),
  name TEXT NOT NULL,
  color TEXT DEFAULT '#6B7280',
  UNIQUE(user_id, name)
);

-- Item-Tag junction
CREATE TABLE item_tags (
  item_id TEXT NOT NULL REFERENCES items(id) ON DELETE CASCADE,
  tag_id TEXT NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
  PRIMARY KEY (item_id, tag_id)
);

-- Usage tracking (cost safeguard)
CREATE TABLE usage_tracking (
  user_id TEXT NOT NULL REFERENCES users(id),
  date TEXT NOT NULL,
  ai_items_processed INTEGER DEFAULT 0,
  items_created INTEGER DEFAULT 0,
  files_uploaded INTEGER DEFAULT 0,
  PRIMARY KEY (user_id, date)
);

-- Processing jobs (queue tracking)
CREATE TABLE processing_jobs (
  id TEXT PRIMARY KEY,
  item_id TEXT NOT NULL REFERENCES items(id) ON DELETE CASCADE,
  status TEXT DEFAULT 'queued' CHECK(status IN ('queued', 'processing', 'done', 'failed', 'skipped')),
  error TEXT,
  neurons_used INTEGER DEFAULT 0,
  created_at TEXT DEFAULT (datetime('now')),
  completed_at TEXT
);

-- Indexes
CREATE INDEX idx_items_user ON items(user_id, created_at DESC);
CREATE INDEX idx_items_type ON items(user_id, type);
CREATE INDEX idx_items_ai_status ON items(ai_status);
CREATE INDEX idx_items_trashed ON items(trashed_at);
CREATE INDEX idx_tags_user ON tags(user_id);
CREATE INDEX idx_usage_date ON usage_tracking(date);
```

### 3. API Routes

```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout

GET    /api/items              (list, paginated, filterable)
POST   /api/items              (create note/bookmark/file)
GET    /api/items/:id
PUT    /api/items/:id
DELETE /api/items/:id
POST   /api/items/:id/reprocess

GET    /api/search?q=          (full-text)
POST   /api/search/semantic    (AI vector search)

GET    /api/tags
POST   /api/tags
PUT    /api/tags/:id
DELETE /api/tags/:id
POST   /api/items/:id/tags     (attach tags)
DELETE /api/items/:id/tags/:tagId

POST   /api/files/upload       (multipart → R2)
GET    /api/files/:key          (R2 download)

GET    /api/usage              (user's quota status)
GET    /api/ws                 (WebSocket upgrade → Durable Object)
```

### 4. Middleware
- **Auth** — Session cookie → KV lookup → attach user to context
- **Rate Limiting** — KV sliding window per user/IP
- **Quota** — Check usage_tracking for daily limits

### 5. Queue Consumer (Async AI Pipeline)
```
For each message:
  1. Check global AI budget (KV: ai:budget:YYYY-MM-DD)
  2. Check user's daily AI quota (D1: usage_tracking)
  3. If budget/quota exceeded → mark item, skip, ack message
  4. Fetch item content:
     - Bookmark: fetch(url) → extract text from HTML
     - Note: use content directly
     - File: read from R2 if text-based
  5. Generate embedding (bge-base, ~50 neurons)
  6. If content > 200 chars: generate summary (Llama 3, ~500-2000 neurons)
  7. Auto-categorize content type
  8. Store results in D1 (summary, embedding, category)
  9. Update usage counters (KV + D1)
  10. Broadcast update via Durable Object
```

### 6. AI Models
- **Embeddings**: `@cf/bge-base-en-v1.5` (~50 neurons/call)
- **Summarization**: `@cf/meta/llama-3-8b-instruct` (~500-2000 neurons/call)
- **Categorization**: Embedding similarity against exemplars (no extra AI call)

### 7. Durable Objects (Real-time Sync)
- One instance per user (keyed by user ID)
- WebSocket-based live updates across tabs
- Events: `item:created`, `item:updated`, `item:deleted`, `item:ai_complete`

### 8. Cron Jobs
- **Daily (3:00 AM UTC):** Dead link checker, re-queue budget-exhausted items
- **Weekly (Sunday midnight):** Trash cleanup (>30 days), orphaned R2 cleanup, weekly digest

### 9. Frontend
- Vanilla JS SPA + Tailwind CDN
- Views: Login/Register, Dashboard, Library, Item Detail, Search, Settings
- WebSocket for live updates, quota indicator, responsive design

---

## File Summary (~28 files)

| Category | Files | Description |
|---|---|---|
| Config | 3 | wrangler.toml, package.json, tsconfig.json |
| Database | 1 | Schema with all tables + indexes |
| Types | 1 | TypeScript interfaces + Env bindings |
| Entry Point | 1 | Main worker (fetch, queue, scheduled, DO) |
| Middleware | 3 | Auth, rate limiting, quota checking |
| API Routes | 6 | Auth, items, search, tags, files, usage |
| Queue | 2 | Producer + budget-aware consumer |
| AI | 3 | Summarize, embeddings, categorize |
| Durable Objects | 1 | LiveSync WebSocket handler |
| Cron | 1 | Scheduled job dispatcher |
| Utilities | 3 | Crypto, HTML parsing, vector math |
| Frontend | 3 | HTML, JS, CSS |

