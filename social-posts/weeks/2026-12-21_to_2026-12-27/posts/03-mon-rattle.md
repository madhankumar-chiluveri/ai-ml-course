---
post_id: LI-041
status: scheduled
intended_date: 2026-12-21
scheduled_at: 2026-12-21T22:00:00+05:30
instagram_scheduled_at: 2026-12-21T19:00:00+05:30
timezone: Asia/Kolkata
buffer_scheduling_status: scheduled_verified
buffer_verified_on: 2026-12-21
buffer_organization: My organization
buffer_linkedin_post_id: 6b2821f1c7a6e541bd57a315
buffer_instagram_post_id: 6b2821f2544619e1602d331c
buffer_linkedin_media_asset_id: 6b2821b3be1551a467d45f22
buffer_instagram_media_asset_ids: [6b2821b27d05501a253c991e, 6b2821b43bc763acbf489b93, 6b2821b415ed6f0fc06d2272, 6b2821b57d05501a253c9921, 6b2821b3437a3cfb8ff92968]
media_host: Buffer
media_expiry: The verified Buffer media URLs have no expiry parameter.
content_series: ai_update
pillar: authority
format: document
instagram_format: carousel
visual_treatment: illustrated tech satire explainer
visual_rationale: The same price tag carries the reader from a loose contract through the surprising result and the corrected rule.
primary_goal: saves
instagram_primary_goal: shares
audience: Full-stack engineers reviewing code written by AI agents
proof_type: source_analysis
source_verified_on: 2026-12-21
primary_source: https://github.com/anthropics/rattle#overview
public_credit: madvibe.ai
asset: ../assets/LI-041-rattle/LI-041-rattle.pdf
asset_source: ../assets/LI-041-rattle/prompts.md
---

# The AI wrote the code. Rattle asked for proof.

[LinkedIn document](../assets/LI-041-rattle/LI-041-rattle.pdf) · [Generation prompts](../assets/LI-041-rattle/prompts.md)

Buffer confirmed automatic publishing for Monday, 21 December at 10 PM IST on LinkedIn and 7 PM IST on Instagram. The saved captions, document title, cover, five Instagram slides, their alt text, and the AI-generated disclosure all matched.

All six Buffer downloads matched the local SHA-256 hashes. Buffer's upload record reports five PDF pages. The scheduled LinkedIn record reports zero in its page-count field and references the same verified PDF. Buffer hosts the files directly because GitHub requires sign-in.

## Instagram slides and alt text

1. [Cover](../assets/LI-041-rattle/slide-01.png) — A purple robot holds a $100 price tag under a magnifying glass. The title reads “The AI wrote the code. Rattle asked for proof.” The subtitle introduces Anthropic’s Rust-like research preview.
2. [What does the code promise?](../assets/LI-041-rattle/slide-02.png) — An illustrated contract shows `requires`, what must hold before the function runs, and `ensures`, what it guarantees when it returns. A proof checks the code against that contract.
3. [The proof passed](../assets/LI-041-rattle/slide-03.png) — An illustrative task calls for 20% off a $100 item. The written rule allows any price from $0 to $100. A robot holds a $0 tag stamped “Rule satisfied.”
4. [Write the rule you meant](../assets/LI-041-rattle/slide-04.png) — A $100 price tag points to an $80 tag with “20% off” above the arrow. The tighter contract requires the proof to establish that discount.
5. [How far does the proof go?](../assets/LI-041-rattle/slide-05.png) — The diagram runs from Rattle source through a trusted front end to intermediate code, then through a verified back end to x86-64 machine code. The proof relies on a model of x86 and Linux. Rattle is a research preview.

## Evidence

- Rattle expresses function contracts as `requires` and `ensures` clauses. Its compiler lifts these clauses into proof obligations over its intermediate representation. The frontend translation is trusted. Verified backends preserve the program semantics down to the executable under the stated machine and OS model. [Anthropic’s Rattle overview](https://github.com/anthropics/rattle#overview)
- Anthropic labels Rattle a research preview and advises against production use. The discount story illustrates an underspecified contract. The prices are worked-example inputs and outputs. [Anthropic’s security considerations](https://github.com/anthropics/rattle#security-considerations)

## LinkedIn

### Final copy

𝐀 𝐩𝐫𝐨𝐨𝐟 𝐜𝐚𝐧 𝐩𝐚𝐬𝐬 𝐰𝐡𝐢𝐥𝐞 𝐭𝐡𝐞 𝐜𝐨𝐝𝐞 𝐝𝐨𝐞𝐬 𝐭𝐡𝐞 𝐰𝐫𝐨𝐧𝐠 𝐭𝐡𝐢𝐧𝐠.

Ask an AI agent to take 20% off a $100 item. Then give it a written rule that allows any final price from $0 to $100. Returning $0 satisfies that rule. The store expected $80.

That gap is what makes Anthropic’s Rattle interesting. In this Rust-like research preview, a function can carry a contract that describes what must be true before it runs and what it guarantees when it returns. A computer checks a proof against that contract.

Try this in your next review of AI-written code. Ask which wrong outputs your rule still allows. For a real checkout, include how to round cents and which prices are eligible for a discount. Those choices belong in the rule before you check the implementation.

Source: Anthropic’s Rattle repository. The checkout example is illustrative.

## Instagram

### Caption

The agent was supposed to take 20% off. It made the item free. 🏷️

The rule allowed any price from $0 to $100. Zero fits, so the proof can pass even though the store expected $80.

Swipe through the checkout example to see what Anthropic’s Rattle checks and how a tighter rule changes the result.

Rattle is a research preview. The checkout story is illustrative.
