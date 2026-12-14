---
post_id: LI-035
status: scheduled
intended_date: 2026-12-14
scheduled_at: 2026-12-14T22:00:00+05:30
instagram_scheduled_at: 2026-12-14T19:00:00+05:30
timezone: Asia/Kolkata
buffer_scheduling_status: scheduled_verified
buffer_verified_on: 2026-12-14
buffer_organization: My organization
buffer_linkedin_post_id: 6b1f707b4e5641fbcc02ab91
buffer_instagram_post_id: 6b1f707b4e5641fbcc02ab93
media_commit: 59de6d5d554467bd1d42a118e2eea1f38a198313
media_expiry: no expiry configured for the GitHub source URLs
pillar: authority
format: document
instagram_format: carousel
visual_treatment: image_generated_editorial_diagram
visual_rationale: A 5-page editorial sequence separates classical deterministic checks (smoke, sanity, regression, contract) from AI-first verification layers (graduated regression evals, pass^k consistency, grounding/contracts, and OWASP security/budget gates) without overcrowding one card.
primary_goal: saves
instagram_primary_goal: saves
audience: Full-stack engineers building or shipping AI-first products and agents
proof_type: source_analysis
course_source: ../../../../course-path/phase-0-engineering-foundations/05_testing_with_pytest.md
public_credit: madvibe.ai
asset: ../assets/LI-035-ai-first-checks/LI-035-ai-first-checks.pdf
asset_source: ../assets/LI-035-ai-first-checks/prompts.md
---

# Smoke, sanity, regression, and AI-first checks

[LinkedIn PDF](../assets/LI-035-ai-first-checks/LI-035-ai-first-checks.pdf) · [Generation prompts](../assets/LI-035-ai-first-checks/prompts.md)

Buffer confirmed automatic publishing on 14 December 2026 at 7 PM IST on Instagram and 10 PM IST on LinkedIn. Both captions matched. Instagram retained all five slides in order, their alt text, and the AI-generated disclosure. LinkedIn retained the document title and cover.

All six GitHub and Buffer downloads matched the local SHA-256 hashes. The Buffer upload reported five PDF pages, and its cover matched slide 1. The scheduled post reports zero in its page-count field and references the same verified PDF.

The five native images were generated via Antigravity `image-generator` (`generate_image`, powered by Nano Banana; the tool does not expose a model-version selector to confirm Nano Banana 3 explicitly) at 864 × 1152 (`3:4`), seamlessly padded with sampled warm-paper border pixels to 924 × 1155 (`4:5`), and exported as 2160 × 2700 lossless PNGs (`slide-01.png` through `slide-05.png`) with zero `caBX` metadata chunks, plus a 5-page `540 × 675` pt LinkedIn PDF.

## Instagram images and alt text

1. [Slide 1](../assets/LI-035-ai-first-checks/slide-01.png) — Side-by-side Mint and Rose cards contrast passing deterministic checks (`App boots · /health 200`, `Schema valid · Unit tests`, `PASS`) against AI-first blind spots (`Wrong SQL total · Hallucination`, `Prompt injection · Tool loop`, `SILENT FAIL`), with a plum arrow noting `200 OK can still return a broken answer`.
2. [Slide 2](../assets/LI-035-ai-first-checks/slide-02.png) — Four horizontal pastel rows summarize classical deterministic gates by Check, Trigger, and What it proves: Smoke (every deploy), Sanity (after a fix), Regression (every PR), and Contract (on change), with a note to run them offline with mocks and fixtures first.
3. [Slide 3](../assets/LI-035-ai-first-checks/slide-03.png) — Two stacked diagrams show capability evals graduating into locked near-100% regression evals once solved, and contrast `pass@3` (`98.4%`, at least one trial passes) with `pass^3` (`42.2%`, all three trials pass) at a 75% per-run success rate.
4. [Slide 4](../assets/LI-035-ai-first-checks/slide-04.png) — A 2×2 grid covers four AI-specific boundary checks: Retrieval & grounding, Tool & output contracts, Prompt injection (`OWASP LLM01`), and Agency & run budgets (`OWASP LLM06 / LLM10`), with a reminder to audit raw traces so agents cannot game weak graders.
5. [Slide 5](../assets/LI-035-ai-first-checks/slide-05.png) — A four-tier vertical stack orders verification by trigger from commit (unit, contract, schema tests with zero tokens) to deploy (smoke and sanity), prompt or model change (regression evals, `pass^k`, grounding), and pre-release (injection, tool scopes, step and cost caps), ending with the rule: turn every prod bug into a permanent regression check.

## Evidence

- **Classical test foundations:** Grounded in [Phase 0.5 — Testing with pytest](../../../../course-path/phase-0-engineering-foundations/05_testing_with_pytest.md) (`pytest` fixtures, `monkeypatch` offline API mocking, parametrized baselines, and deterministic CI exit codes).
- **AI agent evaluation & non-determinism:** [Anthropic — Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) (published January 9, 2026): distinguishes capability evals from locked ~100% regression evals, defines `pass@k` vs. `pass^k` (`1 - (1 - 0.75)^3 = 98.4%` vs. `0.75^3 = 42.2%` across `k = 3` trials at `75%` single-trial success), and highlights transcript inspection alongside code, model, and human graders.
- **LLM security & budget risks:** [OWASP Top 10 for Large Language Model Applications 2025](https://genai.owasp.org/llm-top-10/): `LLM01:2025` (Prompt Injection), `LLM06:2025` (Excessive Agency — least-privilege tool permissions and HITL gates), and `LLM10:2025` (Unbounded Consumption — step, token, and cost caps).
- **Scope note:** Source-grounded architectural synthesis (`source_analysis`), not a report of internal production incident metrics or completed Phase 7 curriculum exercises.

## LinkedIn

### Final copy

𝐘𝐨𝐮𝐫 𝐬𝐦𝐨𝐤𝐞, 𝐬𝐚𝐧𝐢𝐭𝐲, 𝐚𝐧𝐝 𝐫𝐞𝐠𝐫𝐞𝐬𝐬𝐢𝐨𝐧 𝐜𝐡𝐞𝐜𝐤𝐬 𝐚𝐥𝐥 𝐩𝐚𝐬𝐬𝐞𝐝.
𝐓𝐡𝐞 𝐀𝐈 𝐟𝐞𝐚𝐭𝐮𝐫𝐞 𝐬𝐭𝐢𝐥𝐥 𝐛𝐫𝐨𝐤𝐞 𝐢𝐧 𝐩𝐫𝐨𝐝𝐮𝐜𝐭𝐢𝐨𝐧.

That happens when deterministic checks confirm the code runs, while nobody checks the probabilistic layer above it.

Keep the 4 classical gates first—offline and cheap:
• Smoke (every deploy): Does the app boot, connect, and authenticate?
• Sanity (after a fix): Did the specific bug fix work as intended?
• Regression (every PR): Did past fixes and core paths stay green?
• Contract (on change): Do API schemas, SQL results, and mocked tool boundaries still match?

In Phase 0.5, pytest + monkeypatch cover those deterministic floors with zero LLM tokens spent.

𝐓𝐡𝐞𝐧 𝐚𝐝𝐝 𝐭𝐡𝐞 𝐜𝐡𝐞𝐜𝐤𝐬 𝐀𝐈-𝐟𝐢𝐫𝐬𝐭 𝐝𝐞𝐯𝐞𝐥𝐨𝐩𝐦𝐞𝐧𝐭 𝐫𝐞𝐪𝐮𝐢𝐫𝐞𝐬:

1. Graduate capability evals into regression evals
New prompt or agent tasks start as capability evals with lower pass rates. Once solved, lock them into a regression suite that stays near 100% on every prompt, chunking, or model change.

2. Measure pass^k, not just pass@k
At a 75% per-run success rate over 3 trials, pass@3 (at least one passes) looks like 98.4%. pass^3 (all three pass) drops to 42.2%. Users experience pass^k consistency, not best-of-3 retries.

3. Check retrieval, grounding, and tool side effects
Verify RAG fetches the right context, claims trace back to retrieved chunks, and tool calls actually succeeded instead of only returning valid JSON.

4. Test boundaries against abuse and runaway loops
Check direct and indirect prompt injection (OWASP LLM01), least-privilege tool scopes and human approvals (LLM06), and hard step, token, and cost caps (LLM10).

5. Audit raw traces alongside grader scores
Aggregate scores hide cases where an agent games a weak check or fails in an ungraded step.

Layer deterministic gates beneath AI evals so wiring breaks fail before you burn a single evaluation token.

Sources: Anthropic ("Demystifying evals for AI agents", Jan 2026) and OWASP Top 10 for LLM Applications 2025.

Which AI-specific check caught the sneakiest failure in your stack?

#AIEngineering #SoftwareTesting #AgentEvals

## Instagram

### Caption

Smoke, sanity, and regression checks still catch broken routes, bad deploys, and schema bugs.

They do not catch a valid 200 OK response that contains a hallucinated number, an injected instruction from a retrieved PDF, or an agent stuck in a tool loop.

Swipe through the 5-slide verification stack:
1. Why 200 OK can still fail silently in AI apps
2. The 4 classical checks to keep fast and offline (Smoke, Sanity, Regression, Contract)
3. Graduating solved capability evals into regression suites—and why pass^3 (42.2%) matters more than pass@3 (98.4%) at a 75% per-run rate
4. The 4 AI-specific boundaries teams miss (RAG grounding, tool side effects, OWASP LLM01 prompt injection, LLM06/LLM10 agency and budget caps)
5. The 4-tier release order from commit to production

Save this checklist before your next prompt, model, or retrieval change.

#AIEngineering #SoftwareTesting #AgentEvals #LLM #SystemDesign
