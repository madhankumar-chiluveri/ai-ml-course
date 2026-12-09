---
post_id: LI-033
status: scheduled
intended_date: 2026-12-09
scheduled_at: 2026-12-09T16:00:00+05:30
instagram_scheduled_at: 2026-12-09T18:00:00+05:30
timezone: Asia/Kolkata
buffer_scheduling_status: scheduled_verified
buffer_verified_on: 2026-12-09
buffer_organization: My organization
buffer_linkedin_post_id: 6b18e83603621d50716fc460
buffer_instagram_post_id: 6b18e83694ff62185644bcbf
media_commit: 56fe689da3ddd8339fddff38d495797d995e1cd7
media_expiry: no expiry configured for the GitHub source URLs
pillar: authority
content_series: ai_update
format: document
instagram_format: carousel
visual_treatment: image_generated_editorial_diagram
visual_rationale: The joined rows explain the wrong total. The pass/fail rows show how to catch it with one check.
primary_goal: saves
instagram_primary_goal: saves
audience: Full-stack engineers building or evaluating tool-using AI agents
proof_type: source_analysis
public_credit: madvibe.ai
asset: ../assets/LI-033-first-agent-eval/LI-033-first-agent-eval.pdf
asset_source: ../assets/LI-033-first-agent-eval/prompts.md
---

# Turn a wrong SQL answer into your first agent eval

[LinkedIn PDF](../assets/LI-033-first-agent-eval/LI-033-first-agent-eval.pdf) · [ImageGen prompts](../assets/LI-033-first-agent-eval/prompts.md)

Buffer read-back confirmed automatic publishing on December 9, 2026 at 4 PM IST on LinkedIn and 6 PM IST on Instagram. Both captions matched. Instagram retained all four images in order, their alt text, and the AI-generated disclosure. LinkedIn retained the document title and cover.

The five anonymous GitHub downloads and their Buffer-hosted copies matched the local SHA-256 hashes. Buffer's uploaded document reported four pages and generated a cover that matches slide 1. The scheduled post response reported zero in its page-count field and pointed to the same verified four-page PDF.

The four ImageGen originals are 1122 × 1402. The Instagram exports are 2160 × 2700 and retain the original composition.

## Instagram images and alt text

1. [Slide 1](../assets/LI-033-first-agent-eval/slide-01.png) — A one-invoice example shows an expected total of 1,000 and a reported total of 3,000. A query can run cleanly and still report the wrong amount.
2. [Slide 2](../assets/LI-033-first-agent-eval/slide-02.png) — A join produces one row for each line item. The line amounts are 300, 500, and 200, but each joined row also carries the invoice total of 1,000. Summing the invoice column yields 3,000.
3. [Slide 3](../assets/LI-033-first-agent-eval/slide-03.png) — Compare the reported amount with the known total of 1,000. The faulty query returns 3,000 and fails. Grouping line items by invoice before joining produces 1,000 and passes.
4. [Slide 4](../assets/LI-033-first-agent-eval/slide-04.png) — Keep the same input and expected amount to check the agent again after a change. The free Google and Kaggle AI Evaluation Intensive runs January 25–29, 2027.

## Sources and evidence

- Google announced the free 5-Day AI Evaluation Intensive on December 7, 2026. Google and Kaggle say it runs January 25–29, 2027, and teaches repeatable agent evaluation. Rechecked December 9, 2026, IST. [Google announcement](https://blog.google/innovation-and-ai/technology/developers-tools/kaggle-ai-evaluation-intensive-course-january-2027/) · [Kaggle registration](https://www.kaggle.com/competitions/5-day-ai-evaluation-intensive-course-with-google/overview)
- The original offline SQLite demo recorded 38,097,049.22 for the faulty join and 19,153,063.67 after the fix. A Python decimal comparison rejected the saved faulty total and accepted the saved corrected total on December 9. A separate Python replay reproduced the one-invoice illustration. The replay checks known amounts from the example and the recorded query outputs. An end-to-end agent eval would also run the agent and score its final reported amount. [Original SQL demo](01-mon-sql-join-fanout.md)

## LinkedIn

### Final copy

𝐓𝐡𝐞 𝐒𝐐𝐋 𝐫𝐚𝐧 𝐰𝐢𝐭𝐡𝐨𝐮𝐭 𝐞𝐫𝐫𝐨𝐫𝐬. 𝐓𝐡𝐞 𝐭𝐨𝐭𝐚𝐥 𝐰𝐚𝐬 𝐧𝐞𝐚𝐫𝐥𝐲 𝐝𝐨𝐮𝐛𝐥𝐞.

In Monday’s offline SQLite demo, a join counted the same invoice more than once. I replayed the saved outputs through an amount check. It rejected the inflated total and accepted the corrected total.

Here’s a version small enough to use as your first test.

• Give your agent one invoice worth 1,000 with three line items.
• Ask it for total invoice spend.
• Compare the amount it reports with 1,000. If it reports 3,000, the test fails.

Keep the same input and expected result. Run the check again when you change the query, prompt, or model.

Google and Kaggle are running a free AI Evaluation Intensive on January 25–29, 2027. The carousel shows one check you can build before the course starts.

https://blog.google/innovation-and-ai/technology/developers-tools/kaggle-ai-evaluation-intensive-course-january-2027/

What’s one wrong-but-plausible answer you’d add to your agent’s test suite?

#AIEngineering #AgentEvals

## Instagram

### Caption

One invoice. Three line items. A total of 3,000 for an invoice worth 1,000.

A join can repeat the invoice total on every line. Turn that mistake into an AI agent eval. Give the agent the same test data, ask for total spend, and check that the amount it reports is 1,000.

Google and Kaggle’s free AI Evaluation Intensive runs January 25–29, 2027.

Save this for the next time your agent gives you a number that looks right.

#AIAgents #AgentEvals #SQL
