---
post_id: LI-042
status: scheduled
intended_date: 2026-12-23
scheduled_at: 2026-12-23T16:00:00+05:30
instagram_scheduled_at: 2026-12-23T19:00:00+05:30
timezone: Asia/Kolkata
buffer_scheduling_status: scheduled_verified
buffer_verified_on: 2026-12-23
buffer_organization: My organization
buffer_linkedin_post_id: 6b2b3fb6a30292cd83448b88
buffer_instagram_post_id: 6b2b3fb7a30292cd83448b89
buffer_media_asset_id: 6b2b3f7aa5ba76874b6a83a6
media_host: Buffer
media_url: https://buffer-media-uploads.s3.amazonaws.com/6ae187bda9c35b2c815e7173/6b2b3f7aa5ba76874b6a83a6
media_expiry: The verified Buffer media URL has no expiry parameter.
media_sha256: 0A7E966CA3916E9287E272E3E9D15904D665F616E90917BB2CC61C33C8EFFA8A
pillar: build_proof
format: single_image
instagram_format: single_image
visual_treatment: image_generated_editorial_diagram
visual_rationale: Two aligned digital clocks show how one order lands on different calendar dates and changes the count.
primary_goal: saves
instagram_primary_goal: saves
audience: Full-stack engineers building AI assistants with date filters
proof_type: demo
course_source: ../../../../course-path/phase-0-engineering-foundations/08_consuming_rest_apis.md
public_credit: madvibe.ai
asset: ../assets/LI-042-orders-today-time-zone/LI-042-orders-today-time-zone.png
asset_source: ../assets/LI-042-orders-today-time-zone/prompt.txt
---

# The AI found 0 orders today.

[Shared image](../assets/LI-042-orders-today-time-zone/LI-042-orders-today-time-zone.png) · [Generation prompt](../assets/LI-042-orders-today-time-zone/prompt.txt)

Buffer confirmed both posts were scheduled to publish automatically on Wednesday, December 23 at 4 PM IST on LinkedIn and 7 PM IST on Instagram. The captions, single PNG, alt text, and Instagram AI-generated disclosure matched. The public Buffer PNG matched the reviewed file byte for byte.

**Alt text**

One mock order has two clock readings for the same instant. The UTC clock reads 18:40 on December 23, and the customer's clock reads 00:10 IST on December 24. The UTC date filter finds zero orders for December 24. The filter based on the customer's local day finds one.

## Evidence

An offline run in Python 3.14.4 used one mock order at `2026-12-23T18:40:00+00:00`. Comparing its UTC date with December 24 returned `0`. The local-day filter used December 24 in India (UTC+05:30). It converted both midnights to UTC, included the start, excluded the end, and returned `1`. Assertions checked one second before the start, the start itself, and the end. The run exercised the filter in memory. [Python datetime reference](https://docs.python.org/3/library/datetime.html#datetime.datetime.astimezone)

## LinkedIn

### Final copy

The AI said 𝟎 𝐨𝐫𝐝𝐞𝐫𝐬 𝐭𝐨𝐝𝐚𝐲.
The customer placed one at 12:10 a.m.

In a Python demo with one mock order, the customer placed it at 00:10 IST on Dec 24. The same instant was 18:40 UTC on Dec 23.

The order tool filtered for Dec 24 by UTC date and returned 0. Using the customer's local day returned 1. If the assistant repeats the first count, the customer sees “0 orders today.”

Define “today” in the customer's time zone. Convert both local midnights to UTC. Include the first midnight and exclude the next.

Add one regression test at midnight. An order at the start belongs to the day. An order at the next midnight belongs to the following day.

Which time zone defines “today” in your reporting API?

## Instagram

### Caption

One order. Two clocks. Two different dates.

In this mock order lookup, 12:10 a.m. on Dec 24 in India is 6:40 p.m. UTC on Dec 23.

Filter for Dec 24 by UTC date → 0 orders.
Filter by the customer's local day → 1 order.

Building an AI assistant that looks up orders? Start at the customer's local midnight. Use the following midnight as the exclusive end. Convert both to UTC before querying.

Which time zone does your app use for “today”?
