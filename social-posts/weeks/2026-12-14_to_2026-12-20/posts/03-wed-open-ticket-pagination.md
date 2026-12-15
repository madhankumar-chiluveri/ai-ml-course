---
post_id: LI-037
status: review
intended_date: 2026-12-16
timezone: Asia/Kolkata
pillar: build_proof
format: single_image
instagram_format: single_image
visual_treatment: image_generated_editorial_diagram
visual_rationale: Aligned traces show which page the tool reads and why its count is partial or complete.
primary_goal: comments
instagram_primary_goal: comments
audience: Full-stack engineers building AI assistants that read from paginated APIs
proof_type: demo
course_source: ../../../../course-path/phase-0-engineering-foundations/08_consuming_rest_apis.md
public_credit: madvibe.ai
asset: ../assets/LI-037-ticket-pagination/LI-037-ticket-pagination.png
asset_source: ../assets/LI-037-ticket-pagination/prompt.txt
---

# The AI found 3 tickets. There were 5.

[Shared image](../assets/LI-037-ticket-pagination/LI-037-ticket-pagination.png) · [Generation prompt](../assets/LI-037-ticket-pagination/prompt.txt)

The generated card was resampled from 1122 × 1402 to 2160 × 2700. The labels and arrows were checked at a 360 px feed width.

**Alt text**

Two paths through an offline Python demo with five mock tickets. The first page contains three tickets and a token for the next page. Stopping there returns three found so far. Following the token adds two more, for five open tickets. If more pages remain, show a partial count.

## Evidence

An offline Python 3.14.4 run used five synthetic tickets split across two fixed pages. A one-page limit returned `{"count": 3, "complete": false}`. Following the token to the last page returned `{"count": 5, "complete": true}`. The run exercised the counting logic with in-memory data. [Google API Improvement Proposal 158](https://google.aip.dev/158)

## LinkedIn

### Final copy

The AI found 3 open tickets.
There were 5.

A mock ticket tool returned three open tickets on its first page in a local Python demo. The response included a token for the next page. Following it found two more.

If the tool reaches its page limit early, it can return a count with complete=false. The assistant can then say “I found 3 so far” and tell the user more pages remain.

𝐓𝐞𝐬𝐭 𝐛𝐨𝐭𝐡 𝐩𝐚𝐭𝐡𝐬 with the same data. Stop after one page and expect a partial count of 3. Read both pages and expect a complete count of 5.

What does your assistant tell users when it reaches its page limit?

#AIEngineering #APIDesign

## Instagram

### Caption

“How many tickets are open?”

In this Python demo with mock data, page 1 had 3 tickets. Its next-page token led to page 2, where there were 2 more.

If the tool stops after page 1, show “3 found so far.” After both pages, it can report “5 open tickets.”

What does your assistant show when there’s another page it can’t fetch?

#AIEngineering #APIDesign
