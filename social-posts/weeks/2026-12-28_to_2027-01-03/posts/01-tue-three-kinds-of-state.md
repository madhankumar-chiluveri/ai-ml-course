---
post_id: LI-011
status: scheduled
intended_date: 2026-12-29
scheduled_at: 2026-12-29T16:00:00+05:30
instagram_scheduled_at: 2026-12-29T19:00:00+05:30
timezone: Asia/Kolkata
buffer_scheduling_status: scheduled_verified
buffer_verified_on: 2026-12-29
buffer_organization: My organization
buffer_linkedin_post_id: 6b3335085a6ad1030a1e6ada
buffer_instagram_post_id: 6b33350813c76ae06219e87e
buffer_linkedin_media_asset_id: 6b3334b838c905d7d84a6f33
buffer_instagram_media_asset_id: 6b3334b838c905d7d84a6f33
media_host: Buffer
media_url: https://buffer-media-uploads.s3.amazonaws.com/6ae187bda9c35b2c815e7173/6b3334b838c905d7d84a6f33
media_expiry: The verified Buffer media URL has no expiry parameter.
local_media_commit: b777a161c3f71f48afc68ff2e6977a4119a85607
media_sha256: 0B52C5A4464E72BC234C1E73C64B86F59ECD574E615CFBC039BB3BB479A7550C
pillar: authority
format: single_image
instagram_format: single_image
visual_treatment: image_generated_editorial_diagram
visual_rationale: Three stacked horizontal pastel bands with a dashed "Same Postgres server" boundary show both the three durability guarantees and the fact that pgvector runs as an extension inside Postgres, keeping every label legible at 360 px mobile width without needing characters.
primary_goal: saves
instagram_primary_goal: saves
audience: Full-stack engineers building production AI agents and RAG features
proof_type: architecture
course_source: ../../../../course-path/phase-0-engineering-foundations/15_postgres_pgvector_redis.md
public_credit: madvibe.ai
asset: ../assets/LI-011-three-kinds-of-state/LI-011-three-kinds-of-state.png
asset_source: ../assets/LI-011-three-kinds-of-state/prompt.txt
---

# One AI product has at least three kinds of state

[Shared image](../assets/LI-011-three-kinds-of-state/LI-011-three-kinds-of-state.png) · [Generation prompt](../assets/LI-011-three-kinds-of-state/prompt.txt)

**Alt text**

An editorial architecture diagram on warm off-white paper titled "One AI product. Three kinds of state." with the subtitle "Pick the store by what you can afford to lose." A pill labeled "AI agent service" branches down into three horizontal pastel bands. The top two bands sit inside a dashed box labeled "Same Postgres server": a mint band for "PostgreSQL" asking "What is true?" ("Users, runs, checkpoints" — "Cannot lose a row"), and a lilac band for "pgvector (extension)" asking "What is similar?" ("Embeddings, distance search" — "Approximate by design"). Below the dashed box sits a sky-blue band for "Redis" asking "How many, right now?" ("Rate limits, TTL cache" — "Safe to lose on restart"). A butter-yellow takeaway bar reads "Match the store to what breaks if it disappears." Footer credit: madvibe.ai.

## Evidence and scope note

Grounded in [Phase 0.15 — PostgreSQL from Python, pgvector, Redis](../../../../course-path/phase-0-engineering-foundations/15_postgres_pgvector_redis.md). This post presents an architectural boundary, not a live database benchmark. The companion script models Postgres, pgvector, and Redis locally with SQLite, numpy, and in-memory Python dicts/threads, so the graphic and captions intentionally avoid live server latency claims.

## LinkedIn

### Final copy

One AI product usually has 𝐭𝐡𝐫𝐞𝐞 𝐝𝐢𝐟𝐟𝐞𝐫𝐞𝐧𝐭 𝐣𝐨𝐛𝐬 pretending to be one database.

When a team asks "should we put it in Postgres, pgvector, or Redis?", the question that actually settles the boundary is simpler: what breaks if this data is lost or approximate?

1. PostgreSQL — What is true?
Users, documents, run history, and agent checkpoints (one durable row per graph step). Losing a row is a bug report, so ACID transactions, constraints, and joins belong here.

2. pgvector (inside Postgres) — What is similar?
Chunk embeddings queried by distance operators for RAG retrieval. Approximate search is fine because you trade recall against work scanned—at the cost of memory and index tuning (HNSW or IVFFlat). Keeping it as an extension inside Postgres avoids running a separate server just to store vectors alongside your rows.

3. Redis — How many, right now?
Rate-limit counters (INCR plus EXPIRE) and cached responses with a TTL. You could keep counters in Postgres, but every request being counted would pay for a disk write, a WAL record, a row lock, and a cleanup job. Losing Redis state on a restart costs one lenient window, not customer data.

Scope note: this is the storage boundary pattern itself, not a live server benchmark. Even for smaller apps, you do not need three separate boxes on day one—you need to know which guarantee each piece of state requires.

Which job are you currently keeping in the wrong store: checkpoints, vectors, or rate limits?

## Instagram

### Caption

One AI product. Three kinds of state.

Before picking a database, ask one question: what breaks if this data disappears?

→ PostgreSQL — "What is true?"
Users, run history, agent checkpoints. Lose a row and you have a bug.

→ pgvector (inside Postgres) — "What is similar?"
Chunk embeddings and similarity search. Approximate answers are okay—and because it runs as an extension, you do not always need a second database server.

→ Redis — "How many, right now?"
Rate limits (INCR + EXPIRE) and TTL caches. Lose it on restart and you get one lenient window, not lost customer data.

Save this boundary before your next agent or RAG backend. Note: architectural pattern only—no fake benchmark numbers.

Which piece of AI state gave you the most trouble to place?

#AIEngineering #BackendArchitecture #RAG
