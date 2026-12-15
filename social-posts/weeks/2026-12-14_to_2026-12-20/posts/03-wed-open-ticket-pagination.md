---
post_id: LI-037
status: scheduled
intended_date: 2026-12-16
scheduled_at: 2026-12-16T16:00:00+05:30
instagram_scheduled_at: 2026-12-16T19:00:00+05:30
timezone: Asia/Kolkata
buffer_scheduling_status: scheduled_verified
buffer_verified_on: 2026-12-15
buffer_organization: My organization
buffer_linkedin_post_id: 6b21574bdf201ff5422d7a73
buffer_instagram_post_id: 6b21574b50540622365624f1
buffer_media_asset_id: 6b2157302663462a574ddaa3
media_host: Buffer
media_url: https://buffer-media-uploads.s3.amazonaws.com/6ae187bda9c35b2c815e7173/6b2157302663462a574ddaa3
media_expiry: The Buffer source URL has no expiry parameter.
media_commit: f853e41404b07a4329387247c4cfd3c351c19d2d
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

Buffer confirmed automatic publishing for Wednesday, 16 December at 4 PM IST on LinkedIn and 7 PM IST on Instagram. Both posts retained their approved caption, artwork, and alt text. Buffer also retained Instagram’s AI-generated disclosure.

The Buffer image and the commit-pinned GitHub image matched the reviewed PNG byte for byte. SHA-256 `56216780767FABD320A7E188CF2CC94EBB6B7E123DE465C4CBF566EBB067775C`. [GitHub artwork](https://raw.githubusercontent.com/madhankumar-chiluveri/ai-ml-course/f853e41404b07a4329387247c4cfd3c351c19d2d/social-posts/weeks/2026-12-14_to_2026-12-20/assets/LI-037-ticket-pagination/LI-037-ticket-pagination.png)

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
