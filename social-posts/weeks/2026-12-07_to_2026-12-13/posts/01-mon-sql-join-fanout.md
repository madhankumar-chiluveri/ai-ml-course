---
post_id: LI-032
status: scheduled
intended_date: 2026-12-07
scheduled_at: 2026-12-07T22:00:00+05:30
instagram_scheduled_at: 2026-12-07T19:00:00+05:30
timezone: Asia/Kolkata
buffer_scheduling_status: scheduled_verified
buffer_verified_on: 2026-12-07
buffer_organization: My organization
buffer_linkedin_post_id: 6b163cbd1a952c2c384ff143
buffer_instagram_post_id: 6b163cb7c54b0ff2c986fe5c
media_commit: ad5ee6a57668e2df1b9fe253878d4a16f5235047
pillar: build_proof
format: single_image
instagram_format: single_image
visual_treatment: image_generated_editorial_diagram
visual_rationale: A Mint-vs-Rose before/after query comparison card makes the silent row multiplication (11,628 to 23,121) and 1.99x aggregate inflation immediately scannable across LinkedIn and Instagram.
primary_goal: saves
instagram_primary_goal: saves
audience: Full-stack engineers building AI SQL tools and analytics agents
proof_type: demo
course_source: ../../../../course-path/phase-0-engineering-foundations/14_sql_fundamentals.py
public_credit: madvibe.ai
asset: ../assets/LI-032-sql-join-fanout/LI-032-sql-join-fanout.png
asset_source: ../assets/LI-032-sql-join-fanout/prompt.txt
published_url:
instagram_published_url:
---

# Why an AI SQL tool can double your total

- **Schedule:** Buffer read-back confirmed automatic publishing on 7 December 2026 at 7 PM IST on Instagram and 10 PM IST on LinkedIn. Both captions, image, and alt text match; Instagram AI-generated disclosure is enabled. The public image is pinned to the media commit above, has no configured expiry, and its downloaded SHA-256 matched the local file (`92F77DC27547827B1181B5E195C24C9A7FFED02E60706891C341A5754830675A`).
- [Shared 2160 × 2700 proof diagram](../assets/LI-032-sql-join-fanout/LI-032-sql-join-fanout.png) and [generation prompt](../assets/LI-032-sql-join-fanout/prompt.txt).
- **Image:** Generated natively at 896 × 1200 (3:4), cleanly patched over the draft `1 / 4` footer mark with adjacent paper pixels after follow-up slide generation hit `RESOURCE_EXHAUSTED` (HTTP 429, reset ~15:18 IST), padded symmetrically by 32 px on left and right margins to 960 × 1200 (4:5), and exported at 2160 × 2700 PNG; enlargement adds no image detail. Verified through `prepare-png-upload.ps1` with zero `caBX` chunk and identical decoded pixels (`SHA-256: FAC0BF953B0473443C0080DD62A4753E180A60A4E0094C230577A6151AABCE85`).
- **Alt text:** Editorial proof diagram on warm paper titled "Why an AI SQL tool can double your total" with subhead "The query returns zero errors. The number is 1.99× too high." A Sky pill reads "Local SQLite run · 50,000 invoices · 99,819 lines." A Mint card labeled "Direct query on invoices" shows "11,628 rows → SUM(amount) = 19,153,063.67." Below it, a Rose card labeled "After JOIN invoice_lines" shows "23,121 rows → SUM(i.amount) = 38,097,049.22." A curved Plum arrow points up to the Rose card with "+18,943,985.55 overstated (1.99×) · 0 SQL errors." A Butter pill reads "Plausible number. Silent SQL lie." Bottom left reads "madvibe.ai."

## Evidence

On 7 December 2026, Demo 6 of the linked Phase 0 script ran offline on Python 3.14.4 and SQLite 3.50.4 against a seeded synthetic ERP database (`RNG_SEED = 20240614`; `400` vendors, `50,000` invoices, `99,819` line items with `1` to `4` lines per invoice splitting `invoices.amount` cleanly):

- **Filter (`WHERE i.status = 'PAID' AND i.issued_on >= '2025-01-01'`):** `11,628` invoices, true `SUM(amount) = 19,153,063.67`.
- **Direct 1-to-many join (`JOIN invoice_lines l ON l.invoice_id = i.invoice_id`):** `23,121` rows (`1.99×`), `SUM(i.amount) = 38,097,049.22`, inflation `1.99×`, overstated by `18,943,985.55`, zero SQL errors.
- **CTE fix (`WITH per_invoice AS (SELECT invoice_id, SUM(line_amount) AS lines_total FROM invoice_lines GROUP BY invoice_id)`):** `11,628` rows, `SUM(i.amount) = 19,153,063.67`, `SUM(p.lines_total) = 19,153,063.67`, difference vs true total `0.00`.
- **Scope and limitation:** This was one offline run against a seeded local SQLite fixture, not a live production warehouse trace. In addition, parent-vs-child sum reconciliation applies only when child line values partition the parent amount cleanly; when they do not (for example, taxes or discounts tracked at the header level), pre-aggregating in a CTE and verifying `COUNT(*)` remain necessary.

## LinkedIn

### Final copy

𝐓𝐡𝐞 𝐒𝐐𝐋 𝐪𝐮𝐞𝐫𝐲 𝐫𝐞𝐭𝐮𝐫𝐧𝐞𝐝 𝐳𝐞𝐫𝐨 𝐞𝐫𝐫𝐨𝐫𝐬.
𝐈𝐭 𝐚𝐥𝐬𝐨 𝐝𝐨𝐮𝐛𝐥𝐞𝐝 𝐭𝐡𝐞 𝐭𝐨𝐭𝐚𝐥 𝐟𝐫𝐨𝐦 𝟏𝟗,𝟏𝟓𝟑,𝟎𝟔𝟑.𝟔𝟕 𝐭𝐨 𝟑𝟖,𝟎𝟗𝟕,𝟎𝟒𝟗.𝟐𝟐.

When an AI analytics agent or text-to-SQL tool executes a query and gets rows back, it assumes the database did the math right. A 1-to-many join breaks that assumption silently.

I ran Demo 6 of my Phase 0 SQL script offline on Python 3.14.4 and SQLite 3.50.4 against a seeded 50,000-invoice schema (99,819 line items, 1 to 4 lines per invoice):

• Direct query on invoices (PAID, 2025+): 11,628 rows → SUM(amount) = 19,153,063.67
• After JOIN invoice_lines ON l.invoice_id = i.invoice_id: 23,121 rows (1.99×) → SUM(i.amount) = 38,097,049.22
• Overstated by 18,943,985.55 (1.99×) with zero errors or warnings

Why does this happen?

SQL did not miscalculate. Joining a 1-to-many child table duplicates each parent row once per matching child row.

Take one invoice (401) with amount 1,000 and three line items (300, 500, 200). The join emits three rows, and each row still carries i.amount = 1,000. Summing i.amount returns 3,000 instead of 1,000.

An LLM summarizing that tool result writes a confident executive summary around a silent SQL lie.

𝐓𝐡𝐞 𝐟𝐢𝐱: 𝐚𝐠𝐠𝐫𝐞𝐠𝐚𝐭𝐞 𝐭𝐡𝐞 𝐦𝐚𝐧𝐲-𝐬𝐢𝐝𝐞 𝐢𝐧 𝐚 𝐂𝐓𝐄 𝐛𝐞𝐟𝐨𝐫𝐞 𝐭𝐡𝐞 𝐣𝐨𝐢𝐧:

WITH per_invoice AS (
  SELECT invoice_id, SUM(line_amount) AS lines_total
  FROM invoice_lines
  GROUP BY invoice_id
)
SELECT COUNT(*), SUM(i.amount), SUM(p.lines_total)
FROM invoices i
JOIN per_invoice p ON p.invoice_id = i.invoice_id
WHERE i.status = 'PAID' AND i.issued_on >= '2025-01-01';

Same run after the CTE fix:
• Rows: 11,628 (1-to-1)
• SUM(i.amount): 19,153,063.67
• SUM(p.lines_total): 19,153,063.67 (0.00 difference vs true total)

𝐓𝐡𝐫𝐞𝐞 𝐜𝐡𝐞𝐜𝐤𝐬 𝐛𝐞𝐟𝐨𝐫𝐞 𝐭𝐫𝐮𝐬𝐭𝐢𝐧𝐠 𝐚𝐧 𝐚𝐠𝐞𝐧𝐭’𝐬 𝐒𝐐𝐋 𝐬𝐮𝐦:

→ Compare COUNT(*) before and after every JOIN (11,628 in vs 23,121 out flags fan-out immediately)
→ Collapse 1-to-many tables in a CTE before summing parent columns
→ Reconcile parent vs child totals when line items partition the parent amount

Offline seeded SQLite run, not a live production warehouse trace.

How do you catch silent join inflation in a text-to-SQL or BI workflow?

#AIEngineering #SQL #BackendEngineering

## Instagram

### Caption

A valid SQL query doubled the spend report from 19,153,063.67 to 38,097,049.22 with zero errors.

When an AI SQL tool joins a parent table (invoices) to a 1-to-many child table (invoice_lines), each parent row duplicates once per line item.

Take one 1,000 invoice with 3 line items: the join outputs 3 rows, each still carrying amount = 1,000. SUM(i.amount) counts it as 3,000.

In an offline Python + SQLite run over 50,000 seeded invoices, 11,628 rows expanded to 23,121 rows (1.99× inflation).

Fix it before an agent summarizes the output:
• Aggregate the many-side in a WITH CTE (GROUP BY invoice_id) so the join stays 1-to-1 (11,628 rows, 0.00 diff)
• Compare COUNT(*) before and after every JOIN
• Cross-check parent and child sums when lines split the parent

Offline seeded SQLite run, not a live production warehouse capture.

Save this before wiring your next text-to-SQL or analytics tool.

#AIEngineering #SQL #BackendEngineering #Python #SystemDesign
