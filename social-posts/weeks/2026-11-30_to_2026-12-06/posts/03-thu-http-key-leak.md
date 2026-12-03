---
post_id: LI-030
status: scheduled
intended_date: 2026-12-03
scheduled_at: 2026-12-03T17:00:00+05:30
instagram_scheduled_at: 2026-12-03T19:00:00+05:30
timezone: Asia/Kolkata
pillar: build_proof
format: single_image
instagram_format: single_image
visual_treatment: image_generated_editorial_diagram
visual_rationale: Stacked request cards routed into an actual server access log make the default request-line leak immediately visible across both platforms.
primary_goal: comments
instagram_primary_goal: saves
audience: Full-stack engineers building AI APIs and tool integrations
proof_type: demo
course_source: ../../../../course-path/phase-0-engineering-foundations/07_http_fundamentals.py
public_credit: madvibe.ai
asset: ../assets/LI-030-http-key-leak/LI-030-http-key-leak.png
asset_source: ../assets/LI-030-http-key-leak/prompt.txt
published_url:
instagram_published_url:
buffer_linkedin_post_id: 6b10f8f05b599d9ceaad1e3c
buffer_instagram_post_id: 6b10f8f55b599d9ceaad209a
media_commit: 943786a1631181a6ad93b06fcc0c5ed9a145c65e
---

# Same API key. Only one leaked to the log.

- [Shared 2160 × 2700 diagram](../assets/LI-030-http-key-leak/LI-030-http-key-leak.png) and [generation prompt](../assets/LI-030-http-key-leak/prompt.txt).
- **Image:** Generated natively at 896 × 1200 (3:4), padded symmetrically across outer 8 px pure-paper margins to 960 × 1200 (4:5), and exported at 2160 × 2700 PNG; enlargement adds no image detail. Prepared through `prepare-png-upload.ps1` with zero `caBX` chunk and verified identical decoded pixels (`SHA-256: C07114FA36289E8BF1C105CD05880CC72433A56081779A23F14526EC42B81268`).
- **Asset note:** A denser multi-zone prompt (`LI-030-informative-prompt.txt` in session scratch) hit `generate_image` `RESOURCE_EXHAUSTED (HTTP 429)` with ~4h 57m cooldown (~15:16 IST). The generated 2160 × 2700 fallback diagram above is clean and ready; regenerate after quota reset if you prefer the multi-zone version before 5 PM IST.
- **Alt text:** Editorial diagram on warm paper titled "Same API key. Only one leaked to the log." Above, a Sky pill reads "Local Python HTTP server · 2 requests." Two stacked cards show "1. Key in URL query" (GET /echo?api_key=sk-live-DEMO...) and "2. Key in header" (POST /echo with x-api-key: sk-live-DEMO...). A curved plum arrow labeled "logs request line" connects Card 1 to Row 1 inside a "Server access log" box showing "GET /echo?api_key=sk-live-DEMO...&limit=10" 200 labeled "key logged (1 of 2)". A black arrow connects Card 2 to Row 2 showing "POST /echo" 200 labeled "no key logged". Footer reads "Local stdlib run · default request-line log" and "madvibe.ai".

## Evidence

On 3 December 2026, Demo 5 of the linked Phase 0 script ran offline on Python 3.14.4 using a single-process `ThreadingHTTPServer` bound to `127.0.0.1:49162` and `urllib.request`:

- **Query-string call (`GET /echo?api_key=sk-live-DEMO0000NOTAREALKEY0000&limit=10`):** `ACCESS_LOG` recorded `"GET /echo?api_key=sk-live-DEMO0000NOTAREALKEY0000&limit=10 HTTP/1.1" 200 -`.
- **Header call (`POST /echo` with `x-api-key` header and JSON body `{"limit": 10}`):** `ACCESS_LOG` recorded `"POST /echo HTTP/1.1" 200 -`.
- **Printed summary:** `entries containing the key: 1 of 2`.
- **Scope and caveat:** This was one local offline stdlib run using a synthetic key, not a production proxy or CDN capture. [HTTP Fundamentals](../../../../course-path/phase-0-engineering-foundations/07_http_fundamentals.md) explains that default HTTP access logs capture the request line (method, path, query string), while custom application logs that dump raw request headers still leak header keys.

## LinkedIn

### Final copy

𝐈 𝐬𝐞𝐧𝐭 𝐭𝐡𝐞 𝐬𝐚𝐦𝐞 𝐀𝐏𝐈 𝐤𝐞𝐲 𝐭𝐰𝐢𝐜𝐞 𝐭𝐨 𝐚 𝐥𝐨𝐜𝐚𝐥 𝐬𝐞𝐫𝐯𝐞𝐫.
𝐎𝐧𝐥𝐲 𝐨𝐧𝐞 𝐫𝐞𝐪𝐮𝐞𝐬𝐭 𝐥𝐞𝐚𝐤𝐞𝐝 𝐢𝐭 𝐢𝐧𝐭𝐨 𝐭𝐡𝐞 𝐚𝐜𝐜𝐞𝐬𝐬 𝐥𝐨𝐠.

When wiring an AI gateway, remote MCP tool, or webhook callback, passing ?api_key=... on a quick GET feels harmless.

Both calls sent the same synthetic key against Python 3.14’s stdlib HTTP server:

• Query string (GET /echo?api_key=sk-live-DEMO...&limit=10) → "GET /echo?api_key=sk-live-DEMO0000NOTAREALKEY0000&limit=10 HTTP/1.1" 200 -
• Header (POST /echo with x-api-key header) → "POST /echo HTTP/1.1" 200 -

Entries containing the key: 1 of 2.

Why this happens at the HTTP boundary:
An HTTP request splits into three parts: the request line, headers, and body. Standard HTTP access logs record the request line (method, path, query string) by default.

When a secret sits in the query string, web servers, reverse proxies, load balancers, and CDNs along the path can retain, ship, and index that full URL.

𝐓𝐡𝐞 𝐫𝐮𝐥𝐞 𝐚𝐧𝐝 𝐭𝐡𝐞 𝐜𝐚𝐯𝐞𝐚𝐭:
→ Send credentials in Authorization or x-api-key headers, never in URL query strings.
→ Do not dump raw request headers into custom application logs, or a header key leaks the same way.

One local offline run with a synthetic key, not a production proxy capture.

Where is the most unexpected place a credential showed up in your logs?

#AIEngineering #BackendEngineering #APISecurity

## Instagram

### Caption

I sent the same synthetic API key twice to a local Python server. Only the URL query request showed up in the access log.

Why? An HTTP request has three parts: the request line, headers, and body. Default access logs record the request line (method, path, and query string), not headers or bodies.

Putting ?api_key=... in a URL exposes that key to server, proxy, CDN, and browser history logs. Sending it in x-api-key or Authorization keeps it out of the default access log.

One caveat: avoid logging raw request headers in your own handler, or header keys leak too.

One local offline stdlib run, not a live proxy capture.

Save this before wiring your next AI API or webhook client.

#AIEngineering #BackendEngineering #Python #APISecurity #SystemDesign
