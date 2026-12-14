# LI-035 ImageGen prompts

Visual treatment: Warm-paper editorial diagrams (`style-ref-editorial`). Clear pastel comparison cards, matrices, trial dots, boundary grid, and layered verification stack carry the classical-to-AI-first testing story.

## Shared prompt for all five pages

```text
Use case: scientific-educational. Create ONE finished full-bleed 4:5 portrait carousel page for LinkedIn and Instagram, ideally 2160 × 2700. This is an original editorial explainer for full-stack engineers. Use near-white warm paper #FEFDFA, generous 8% side margins, heavy normal-width black editorial sans-serif headlines (#100F0F), crisp dark-ink (#100F0F) 2px outlines, very legible black body text, and restrained plum annotations (#7C3154). Use soft sky #DFF2FF for triggers/inputs/capability, mint #DDF6E9 for verified deterministic passes, rose #FFE2E8 for failure/blind-spot/security risk, lilac #ECE6FF for AI/probabilistic/contract layers, and butter #FFF1B8 for key decisions/sanity/takeaways. Keep letterforms open, spacing comfortable, and all text clearly readable on mobile at 360px width. Use clean flat 2D diagrams and simple open line icons only. Leave generous breathing room between headline, explanation, diagram, and footer. Keep substantial safety margins on all four sides. Reproduce only the quoted text exactly, without quotation marks. No people, faces, photos, robots, extra logos, dummy text, dates, browser frames, or mock terminals. Quiet bottom footer: exact brand credit “madvibe.ai” (#575653) at bottom left and the exact page number at bottom right.
```

## Slide 01

```text
First slide, “1 / 5”. Set a large left-aligned bold headline “Smoke, sanity, and regression are not enough for AI” across 3 lines. Below the headline put “Traditional checks confirm your code runs. AI-first apps also need checks for behavior that varies across runs.” In the middle draw two roomy aligned rounded comparison cards side by side with equal height and 2px #100F0F outlines. Left Mint (#DDF6E9) card titled “Deterministic checks” has three concise lines with small check icons: “App boots · /health 200”, “Schema valid · Unit tests”, and bold label “PASS”. Right Rose (#FFE2E8) card titled “AI-first blind spots” has three concise lines with small alert icons: “Wrong SQL total · Hallucination”, “Prompt injection · Tool loop”, and bold plum label “SILENT FAIL”. Below the cards add a short curved Plum (#7C3154) arrow pointing toward the Rose card with the annotation “200 OK can still return a broken answer”. Near the bottom above the footer add one centered readable line “Keep classical gates fast. Add an AI check layer above them.” Footer left “madvibe.ai”; footer right “1 / 5”.
```

## Slide 02

```text
Second slide, “2 / 5”. Set the bold left-aligned headline “Keep the 4 classical checks first” across 1-2 lines. Under it put “Fast, cheap, deterministic gates catch broken plumbing before spending a single LLM token.” In the middle create a clean 4-row horizontal comparison table/list of four rounded pastel strips with 2px #100F0F outlines and plenty of vertical spacing between rows. Each row has three crisp columns (separated cleanly by vertical ink dividers, do not draw literal pipe characters). Include quiet column headers above Row 1 in #575653: “Check”, “Trigger”, “What it proves”.
Row 1 (Sky #DFF2FF): “Smoke” | “Every deploy” | “App boots, routes & auth respond”
Row 2 (Butter #FFF1B8): “Sanity” | “After a fix” | “Targeted change works as intended”
Row 3 (Mint #DDF6E9): “Regression” | “Every PR” | “Past fixes & core paths stay green”
Row 4 (Lilac #ECE6FF): “Contract” | “On change” | “API schemas, SQL & mocks match”
Below the four strips add a quiet Plum (#7C3154) note “Run these offline with mocks and fixtures first.” Footer left “madvibe.ai”; footer right “2 / 5”.
```

## Slide 03

```text
Third slide, “3 / 5”. Set the bold left-aligned headline “Test behavior, not one lucky run” across 2 lines. Under it put “Prompts, chunks, and model versions shift outputs. Evaluate against baselines across repeated trials.” In the middle draw two vertically stacked clean rounded containers with 2px #100F0F outlines:
Top container titled “Capability vs. Regression Evals”: show a simple left-to-right flow between a Sky (#DFF2FF) box labeled “Capability evals” with subline “New tasks · lower pass rate”, a crisp arrow labeled “graduate once solved”, and a Mint (#DDF6E9) box labeled “Regression evals” with subline “Locked baselines · near 100% pass”.
Bottom container titled “Consistency over 3 trials (75% per-run rate)”: show two clean rows. Top row (Sky #DFF2FF): “pass@3 (at least 1 passes)” followed by 3 small circles (one filled, two empty) and bold “98.4%”. Bottom row (Rose #FFE2E8): “pass^3 (all 3 pass)” followed by 3 small filled circles and bold plum “42.2%”.
Below the containers put a quiet Plum (#7C3154) annotation “Users experience pass^k reliability, not best-of-3 retries.” Footer left “madvibe.ai”; footer right “3 / 5”.
```

## Slide 04

```text
Fourth slide, “4 / 5”. Set the bold left-aligned headline “4 AI-specific checks teams miss” across 1-2 lines. Under it put “Every boundary around the model needs its own pass/fail assertion.” In the middle draw a symmetric 2x2 grid of four roomy rounded pastel cards with 2px #100F0F outlines and simple clean open line icons:
Top-left card (Sky #DFF2FF): bold title “Retrieval & grounding” and body “Did RAG fetch right chunks, and do facts match context?”
Top-right card (Mint #DDF6E9): bold title “Tool & output contracts” and body “Did JSON, types, and actual tool side effects succeed?”
Bottom-left card (Rose #FFE2E8): bold title “Prompt injection” and body “Can untrusted text or docs hijack system rules?” plus tiny pill “OWASP LLM01”.
Bottom-right card (Butter #FFF1B8): bold title “Agency & run budgets” and body “Least-privilege tools, HITL gates, step & cost caps?” plus tiny pill “OWASP LLM06 / LLM10”.
Below the 2x2 grid add a quiet Plum (#7C3154) note “Audit raw traces too so agents cannot game weak graders.” Footer left “madvibe.ai”; footer right “4 / 5”.
```

## Slide 05

```text
Fifth slide, “5 / 5”. Set the bold left-aligned headline “Your AI-first verification stack” across 1-2 lines. Under it put “Layer deterministic gates beneath probabilistic evals so failures fail fast and cheap.” In the middle draw a clean 4-layer vertical stack of wide rounded pastel bars connected by crisp downward arrows showing trigger order:
1. Mint (#DDF6E9) bar: bold “1. Every commit” — “Unit, contract & schema tests (offline, zero tokens)”
2. Sky (#DFF2FF) bar: bold “2. Every deploy” — “Smoke + sanity checks (boot, routes, auth, timeouts)”
3. Lilac (#ECE6FF) bar: bold “3. Prompt or model change” — “Regression evals + pass^k consistency + grounding”
4. Rose (#FFE2E8) bar: bold “4. Before prod release” — “Injection checks, tool scopes, step & cost caps”
Below the stack add one centered Butter (#FFF1B8) takeaway pill with a 2px #100F0F outline: “Turn every prod bug into a permanent regression check.” Footer left “madvibe.ai”; footer right “5 / 5”.
```
