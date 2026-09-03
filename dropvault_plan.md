# 🛡️ DropVault — Distributed Zero-Knowledge Ephemeral File & Media Exchange
**Platform:** Cloudflare Workers ($5/month Paid Plan)  
**Status:** Architecture & Implementation Blueprint  
**Target:** High-Security, Self-Destructing File Sharing & Edge Media Delivery Engine  

---

## 1. Executive Overview

**DropVault** is an enterprise-grade, edge-native alternative to Mozilla Send, WeTransfer, and Cloudinary. It enables users to securely drop and transfer large files and media assets with:
- **Zero-Knowledge Client-Side Encryption** (AES-GCM-256 in the browser before upload; server never sees plaintext or keys).
- **Atomic Concurrency Guarantees** via **Durable Objects** (strictly prevents race conditions on "burn after 1 download" files).
- **Direct-to-R2 Streaming & Presigned Multipart Uploads** (bypasses Worker memory limits to handle 500MB+ transfers).
- **On-the-Fly Edge Media Processing** (dynamic resizing, WebP conversion, watermarking, video thumbnailing).
- **Real-Time Geolocation Audit Trails** (tracks download countries, cities, and timestamps via Cloudflare edge headers).

---

## 2. Distributed Architecture & Cloudflare Primitives

```
+-------------------------------------------------------------------------------+
|                             CLIENT BROWSER                                    |
|  1. Encrypts file locally (AES-256-GCM) via Web Crypto API                    |
|  2. Computes file hash & chunks                                               |
|  3. Puts decryption key in URL hash fragment (#key=...) - NEVER sent to server|
+---------------------------------------+---------------------------------------+
                                        |
                 Direct S3 Presigned    |    API Calls / Token Exchange
                 Multipart Upload       |
                                        v
+-----------------------+     +-----------------------------+
| R2 Object Storage     |<----+ Hono Edge Worker Gateway    |
| (Zero Egress Fees)    |     +--------------+--------------+
+-----------+-----------+                    |
            |                                v
            |                 +-----------------------------+
            |                 | Durable Object Coordinator  |
            |                 | - Single-threaded lock      |
            |                 | - Atomic download countdown |
            |                 | - Instant "burn" execution  |
            |                 +--------------+--------------+
            |                                |
            v                                v
+-----------------------+     +-----------------------------+
| Edge Media Engine     |     | D1 Database (Audit & Meta)  |
| - On-the-fly resizing |     | - Expiring tokens           |
| - WebP / AVIF conv    |     | - Geo-telemetry (Country,   |
| - HTTP Range Streams  |     |   City, ASN, Latency)       |
+-----------------------+     +-----------------------------+
            |
            v
+-----------------------+
| Cloudflare Cache API  |
| (Sub-millisecond CDN) |
+-----------------------+
```

### Core Cloudflare Primitives Used:
1. **Durable Objects (The Concurrency Anchor):** 
   - A major distributed systems problem with "burn after 1 view" is race conditions. If two users click a link at the exact same millisecond, standard KV or eventually consistent databases can permit a double-download.
   - Each vault link is routed to a dedicated, single-threaded **Durable Object instance**. The atomic decrement is guaranteed; as soon as byte transfer starts, the lock closes permanently with HTTP 410 Gone.
2. **R2 Object Storage:** S3-compatible storage with **$0 egress fees**, meaning high-bandwidth file downloads cost nothing in data transfer.
3. **D1 Database:** Stores vault metadata, access policies (PIN hashes, expiration timestamps), and download telemetry.
4. **Workers Cache API:** Caches public/shareable transformed media variants at edge CDN nodes worldwide.
5. **Cron Triggers:** Periodic sweeper (every 30 minutes) to scrub expired R2 objects and orphaned multipart upload chunks.
6. **Cloudflare Request Geolocation:** Inspects `cf.country`, `cf.city`, and `cf.asn` to provide real-time sender audit analytics.

---

## 3. Advanced Features ("Going Beyond Basic File Sharing")

### A. Zero-Knowledge Client-Side Encryption
* The encryption key is generated in the browser using the **Web Crypto API** (`crypto.subtle.generateKey('AES-GCM', 256)`).
* The key is appended to the generated share link as a **hash fragment** (e.g., `https://vault.dev/v/abc123#k=d8f92a...`).
* **Why this matters:** HTTP specifications forbid browsers from sending URL hash fragments to the server. Cloudflare Workers never see or store the decryption key—only the recipient's browser can decrypt the file.

### B. Direct-to-R2 Multipart Uploads
* Workers have a 128MB RAM limit. To upload files of 500MB or 1GB, the client requests presigned multipart upload tokens from the Worker and streams the encrypted bytes directly into **R2**, bypassing Worker memory bottlenecks entirely.

### C. On-the-Fly Dynamic Media Transformation
* For images and PDFs uploaded without client-side encryption (public share mode):
  * Dynamic URL parameters: `/view/:id?w=600&fmt=webp&blur=10`
  * Edge transformation automatically resizes, optimizes format, and serves with `Cache-Control: public, max-age=604800`.

### D. Edge-Generated QR Codes & Dead-Drops
* Instantly generate an SVG QR code directly inside the edge Worker (`GET /v/:id/qr`) for mobile air-drop transfer without third-party QR API dependencies.
* Optional "Dead-Drop Mode": Set a duress PIN that wipes the vault immediately if entered.

### E. Detailed Geolocation Audit Dashboard
* The file creator gets a live dashboard showing:
  * When the file was accessed
  * Exact city, country, and ISP of the downloader
  * Download duration and bandwidth consumed

---

## 4. "Viral-Safe" Cost Protection Blueprint (Locked to $5/mo)

| Resource | Free / Included in $5 Tier | Risk Under Viral Twitter Traffic | Guardrail Solution |
| :--- | :--- | :--- | :--- |
| **R2 Storage** | **10 GB-months** included | Users uploading giant ISO files fill the 10 GB limit | **TTL & Size Cap:** Maximum file size capped at **100MB** (or 250MB with login). Max expiration **24 hours**. Automatic purge ensures total storage never exceeds 5 GB. |
| **R2 Operations** | **1M Class A (writes)**<br/>**10M Class B (reads)** | Millions of download attempts | **Durable Object Token Cache:** Requests with invalid tokens are dropped before touching R2. Cache API absorbs repeat reads. |
| **Worker CPU / DO** | 10M requests included | Brute-force PIN cracking attempts | **Edge Rate-Limiting:** IP-based sliding window: max 5 failed PIN attempts per IP per 10 minutes. |
| **Egress Bandwidth** | **$0 / Unlimited** | Viral downloads draining bandwidth | **Zero egress fees on Cloudflare R2** makes high download volume safe by design! |

---

## 5. Database Schema (D1 SQL)

```sql
-- Vaults Table
CREATE TABLE vaults (
    id TEXT PRIMARY KEY,                       -- Unique 12-char slug
    name TEXT NOT NULL,                        -- Original file name (or encrypted string)
    content_type TEXT NOT NULL,                -- MIME type
    size_bytes INTEGER NOT NULL,               -- File size in bytes
    r2_storage_key TEXT NOT NULL,              -- Internal R2 bucket object path
    max_downloads INTEGER DEFAULT 1,           -- Burn count (1 = burn after 1 download)
    download_count INTEGER DEFAULT 0,          -- Current download count
    pin_hash TEXT,                             -- Optional SHA-256 hash of access PIN
    is_encrypted INTEGER DEFAULT 1,            -- 1 = client-side zero-knowledge encrypted
    expires_at INTEGER NOT NULL,               -- Unix epoch expiration timestamp
    created_at INTEGER DEFAULT (unixepoch())
);

-- Access & Audit Logs
CREATE TABLE audit_logs (
    id TEXT PRIMARY KEY,
    vault_id TEXT NOT NULL REFERENCES vaults(id) ON DELETE CASCADE,
    ip_hash TEXT,                              -- Anonymized SHA-256 of visitor IP
    country TEXT,                              -- Cloudflare cf.country header
    city TEXT,                                 -- Cloudflare cf.city header
    asn_org TEXT,                              -- Cloudflare cf.asOrganization
    user_agent TEXT,
    download_status TEXT CHECK(download_status IN ('completed', 'failed', 'blocked_pin', 'expired')),
    created_at INTEGER DEFAULT (unixepoch())
);
```

---

## 6. Project Directory Structure

```
dropvault/
├── wrangler.jsonc              # Bindings: R2 (STORAGE), D1 (DB), DO (VAULT_LOCK)
├── package.json
├── tsconfig.json
├── migrations/
│   └── 0001_dropvault_schema.sql
├── src/
│   ├── index.ts                # Hono HTTP router & entry point
│   ├── durable-objects/
│   │   └── VaultCoordinator.ts # Concurrency lock & atomic decrement engine
│   ├── services/
│   │   ├── r2.ts               # S3 presigned URLs & multipart chunk manager
│   │   ├── crypto.ts           # Server-side PIN verification & HMAC signing
│   │   ├── media.ts            # Edge image transformation & WebP converter
│   │   └── telemetry.ts        # Geo-auditing from Cloudflare headers
│   └── ui/
│       ├── index.html          # Drag-and-drop web portal
│       ├── crypto-client.js    # Browser Web Crypto AES-256-GCM encryption
│       └── audit.html          # Real-time sender analytics dashboard
```

---

## 7. Next Steps for Implementation

1. Scaffold project in `dropvault/` (with D1, R2, and Durable Object bindings).
2. Implement Web Crypto client library for zero-knowledge hashing.
3. Build the single-threaded Durable Object concurrency coordinator.
4. Deploy to Cloudflare edge via `npx wrangler deploy`.

