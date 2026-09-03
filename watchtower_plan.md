# 🗼 Watchtower — Architecture & Implementation Blueprint
**Platform:** Cloudflare Workers ($5/month Paid Plan)  
**Status:** Saved Proposal (Ready for Future Implementation)  
**Target:** Autonomous Edge Web-Scraping & Visual/Semantic Change Intelligence Engine  

---

## 1. Executive Overview

**Watchtower** is an edge-native web monitoring, visual diffing, and change-intelligence engine built on Cloudflare Workers. It periodically inspects target websites, captures DOM states and screenshots, runs two-phase diffing (low-cost perceptual/structural hashing followed by edge AI analysis), and alerts users via webhooks/notifications with side-by-side visual diffs.

---

## 2. Distributed Architecture & Cloudflare Primitives

```
                      +-----------------------------+
                      |   Client Web Dashboard      |
                      |  (Interactive Element Pick) |
                      +--------------+--------------+
                                     |
                                     v
                       +-------------+-------------+
                       | Hono Worker API / Gateway |
                       +-------------+-------------+
                                     |
       +-----------------------------+-----------------------------+
       |                             |                             |
       v                             v                             v
+---------------+             +---------------+             +---------------+
| Cron Trigger  |             | Cloudflare    |             | Durable       |
| (Scheduler)   |             | Queue         |             | Objects       |
| Every 15 mins |             | (Job Queue)   |             | (Live WS Hub) |
+-------+-------+             +-------+-------+             +-------+-------+
        |                             |                             |
        v                             v                             v
+---------------+             +---------------+             +---------------+
| D1 (SQLite)   |             | Scraper Engine|             | Browser       |
| DB: Monitors, |             | (Worker)      |             | Rendering API |
| Runs, Alerts  |             +-------+-------+             | (Puppeteer)   |
+---------------+                     |                     +---------------+
                                      |
       +------------------------------+-----------------------------+
       |                              |                             |
       v                              v                             v
+---------------+              +---------------+             +---------------+
| R2 Storage    |              | Fast Hash     |             | Workers AI    |
| (Screenshots, |              | Diff Engine   |             | (Llama 3.1 8B |
| DOM Snaps)    |              | (SHA256/pHash)|             | Semantic Diff)|
+---------------+              +-------+-------+             +-------+-------+
                                       |                             |
                                       +--------------+--------------+
                                                      |
                                                      v
                                        +-------------+-------------+
                                        | Multi-Channel Dispatcher  |
                                        | (Discord, Telegram, Hooks)|
                                        +---------------------------+
```

### Core Cloudflare Primitives Used:
1. **D1 Database:** Edge relational SQL storing monitors, check history, selector targets, and diff metadata.
2. **Cloudflare Queues:** Asynchronous queue handling backpressure, batching, and per-domain rate limiting.
3. **Cron Triggers:** 15-minute scheduled dispatcher waking up to enqueue due checks.
4. **Browser Rendering (`@cloudflare/puppeteer`):** Headless Chromium running on Cloudflare's edge network for SPAs.
5. **R2 Object Storage:** S3-compatible snapshot storage for before/after screenshots and HTML diffs with **$0 egress bandwidth fees**.
6. **Workers AI (`@cf/meta/llama-3.1-8b-instruct`):** Edge LLM generating concise, structured change summaries.
7. **Durable Objects & WebSockets:** Powers the real-time interactive visual selector in the UI.

---

## 3. "Viral-Safe" Cost Protection Blueprint (Locked to $5/mo)

To allow public sharing on Twitter/X without risking unexpected bills, the following backend guardrails are enforced:

| Risk Factor | Cloudflare Cost Risk | Guardrail Solution |
| :--- | :--- | :--- |
| **Headless Browser Concurrency** | $2.00 / concurrent browser over limit | **Global Semaphore:** Hard-capped at **2 concurrent browser instances** max. All other jobs queue gracefully. |
| **Browser Hours** | $0.09 / browser-hour | **Dual-Mode Engine:** Fast HTTP fetch + HTML parse runs by default (<15ms, $0 extra). Headless Chrome is opt-in only. |
| **Workers AI Neurons** | ~$0.011 / 1k neurons over free tier | **Token Truncation:** Diffs are pre-filtered and capped to 1,500 tokens before prompting Llama 3.1. |
| **Traffic Spike / Scraping Abuse** | High request volume | **Quota Limits:** Max 2-3 monitors per user/IP; minimum check interval enforced at 1 hour. |

---

## 4. Database Schema (D1 SQL)

```sql
-- Monitors Table
CREATE TABLE monitors (
    id TEXT PRIMARY KEY,
    url TEXT NOT NULL,
    name TEXT,
    selector TEXT DEFAULT 'body',
    render_mode TEXT CHECK(render_mode IN ('http', 'browser')) DEFAULT 'http',
    interval_minutes INTEGER DEFAULT 60,
    last_checked_at INTEGER,
    last_content_hash TEXT,
    webhook_url TEXT,
    is_active INTEGER DEFAULT 1,
    created_at INTEGER DEFAULT (unixepoch())
);

-- Check Runs History
CREATE TABLE check_runs (
    id TEXT PRIMARY KEY,
    monitor_id TEXT NOT NULL REFERENCES monitors(id) ON DELETE CASCADE,
    status TEXT CHECK(status IN ('success', 'error', 'no_change', 'change_detected')),
    http_status INTEGER,
    duration_ms INTEGER,
    content_hash TEXT,
    screenshot_key TEXT,
    error_message TEXT,
    created_at INTEGER DEFAULT (unixepoch())
);

-- Semantic Change Events
CREATE TABLE change_events (
    id TEXT PRIMARY KEY,
    monitor_id TEXT NOT NULL REFERENCES monitors(id) ON DELETE CASCADE,
    check_run_id TEXT NOT NULL REFERENCES check_runs(id) ON DELETE CASCADE,
    ai_summary TEXT,
    category TEXT,
    raw_diff TEXT,
    created_at INTEGER DEFAULT (unixepoch())
);
```

---

## 5. Directory Structure for Future Implementation

```
watchtower/
├── wrangler.jsonc              # Cloudflare bindings (D1, R2, Queues, AI, Browser)
├── package.json
├── tsconfig.json
├── migrations/
│   └── 0001_initial_schema.sql # D1 migration scripts
├── src/
│   ├── index.ts                # Hono routing & entry point
│   ├── types.ts                # Cloudflare Env & Data models
│   ├── queue/
│   │   ├── dispatcher.ts       # Cron job to queue due checks
│   │   └── consumer.ts         # Queue consumer with concurrency control
│   ├── services/
│   │   ├── scraper.ts          # Dual-mode engine (Fast HTTP & Edge Puppeteer)
│   │   ├── diff.ts             # Structural diff & hashing
│   │   ├── ai.ts               # Workers AI Llama 3.1 prompt engine
│   │   ├── storage.ts          # R2 image & DOM snapshot manager
│   │   └── notifier.ts         # Multi-channel webhook alerts
│   └── ui/
│       ├── index.html          # Sleek user-friendly single-page dashboard
│       └── components/         # Visual diff slider, element picker
```

---

## 6. How to Deploy (When Ready)

1. Navigate to project: `cd watchtower`
2. Create Cloudflare resources:
   ```bash
   npx wrangler d1 create watchtower-db
   npx wrangler r2 bucket create watchtower-snapshots
   npx wrangler queues create watchtower-queue
   ```
3. Run local simulation:
   ```bash
   npx wrangler dev
   ```
4. Deploy globally to Cloudflare:
   ```bash
   npx wrangler deploy
   ```

