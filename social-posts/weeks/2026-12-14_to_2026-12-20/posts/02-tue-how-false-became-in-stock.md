---
post_id: LI-036
status: scheduled
intended_date: 2026-12-15
scheduled_at: 2026-12-15T16:00:00+05:30
instagram_scheduled_at: 2026-12-15T19:00:00+05:30
timezone: Asia/Kolkata
buffer_scheduling_status: scheduled_verified
buffer_verified_on: 2026-12-15
buffer_organization: My organization
buffer_linkedin_post_id: 6b20b1538f61f5c2da4c0036
buffer_instagram_post_id: 6b20b171de170f7913c77bd8
buffer_media_asset_id: 6b20b0a15d25bee84e65234c
media_host: Buffer
media_url: https://buffer-media-uploads.s3.amazonaws.com/6ae187bda9c35b2c815e7173/6b20b0a15d25bee84e65234c
media_expiry: No expiry parameter in the Buffer source URL
media_commit: f1ebffe2c119f8e89fb60716eadf0b1e3efd13d0
pillar: build_proof
format: single_image
instagram_format: single_image
visual_treatment: image_generated_editorial_diagram
visual_rationale: Two aligned traces show how a pair of quotes changes Python's stock label. A short Pydantic note shows which input the tool contract accepts.
primary_goal: saves
instagram_primary_goal: saves
audience: Full-stack engineers building AI products that consume tool results
proof_type: demo
course_source: ../../../../course-path/phase-0-engineering-foundations/03_async_typehints_pydantic.py
public_credit: madvibe.ai
asset: ../assets/LI-036-stock-boolean/LI-036-stock-boolean.png
asset_source: ../assets/LI-036-stock-boolean/prompt.txt
---

# How “false” became “In stock”

[Shared image](../assets/LI-036-stock-boolean/LI-036-stock-boolean.png) · [Generation prompt](../assets/LI-036-stock-boolean/prompt.txt)

Buffer read-back confirmed automatic publishing on December 15 at 4 PM IST on LinkedIn and 7 PM IST on Instagram. Both posts retained their caption, image and alt text. Instagram retained its AI-generated disclosure.

The public Buffer image and the commit-pinned GitHub copy matched the approved local PNG byte for byte. SHA-256 `C5857F3ADF9A9C4B1BF8A698172D200FCC3CB1EC1A5722C9182CFA98D357CD9B`. [GitHub artwork](https://raw.githubusercontent.com/madhankumar-chiluveri/ai-ml-course/f1ebffe2c119f8e89fb60716eadf0b1e3efd13d0/social-posts/weeks/2026-12-14_to_2026-12-20/assets/LI-036-stock-boolean/LI-036-stock-boolean.png)

The AI-generated card was rendered at 1122 × 1402 and resampled to a 2160 × 2700 PNG. The layout and labels were checked at 360 px feed width.

**Alt text**

An offline Python demo compares two values for the inventory field in_stock. The JSON string "false" becomes True under bool() and displays “In stock.” The JSON boolean false becomes False and displays “Out of stock.” Pydantic StrictBool rejects the string and accepts the boolean.

## Evidence

An offline test with Python 3.14.4 and Pydantic 2.13.3 fed two synthetic inventory payloads into a standalone display rule.

| JSON field value | `bool()` after JSON decoding | Naive display | `StrictBool` |
|---|---|---|---|
| `"false"` | `True` | In stock | Rejected with `bool_type` |
| `false` | `False` | Out of stock | Accepted as `False` |

Pydantic's default `bool` field converted the string to `False` during the same run. With `StrictBool`, the demo's error handler displayed “Stock status unavailable.” Use strict validation when the contract requires a JSON boolean and a string signals a producer error. [Python truth-value testing](https://docs.python.org/3/library/stdtypes.html#truth-value-testing) · [Pydantic conversion table](https://pydantic.dev/docs/validation/latest/concepts/conversion_table/)

## LinkedIn

### Final copy

The inventory tool sent "false".
One bool() call turned it into True.

A local Python demo used two synthetic inventory responses to set the stock label.

• {"in_stock":"false"} → True → In stock
• {"in_stock":false} → False → Out of stock

JSON decoding preserves the difference. With quotes, "false" is a non-empty string. Python's bool() checks whether the string is empty, so it returns True.

If the tool contract requires a JSON boolean, validate in_stock with Pydantic's StrictBool before passing it to the assistant. The boolean false passes. The string "false" raises a validation error, which the app can surface as “Stock status unavailable.”

𝐀𝐝𝐝 𝐛𝐨𝐭𝐡 𝐩𝐚𝐲𝐥𝐨𝐚𝐝𝐬 to your next tool contract test.

#AIEngineering #Python

## Instagram

### Caption

Two quotes flipped the stock label in this offline Python demo.

"false" → In stock
false → Out of stock

Python treats a non-empty string as true. If your inventory tool promises a JSON boolean, Pydantic's StrictBool accepts false and rejects "false". Handle the error before your assistant reports availability.

Save both inputs for your next tool contract test.

#AIEngineering #Python #Pydantic
