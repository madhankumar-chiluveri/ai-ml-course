# LinkedIn Content Backlog

This is the durable idea queue. Course ideas can come from any curriculum phase (Phases 0–8); the separate AI Update series covers sourced trending AI topics. IDs remain stable when an idea is parked.

## Current scope

Course ideas from **all curriculum phases (Phases 0–8)** are active—there is no Phase 0 restriction. Connect course posts to a concrete AI-product consequence, and state clearly whether the backing evidence is a runnable proof, completed note, or source analysis. The [AI Update series](skills/ai-news-carousel/SKILL.md) covers any sourced trending AI topic; a product release or engineering consequence is not required.

## Status vocabulary

idea → brief → draft → review → scheduled → published → measured → archived

deferred means the topic is valid and parked for later (not blocked by course phase).

## Active course candidates

| ID | Working idea | Pillar | Audience problem | Source / evidence | Source | Priority | Status |
|---|---|---|---|---|---|---:|---|
| LI-002 | Why I am beginning AI engineering with Phase 0 foundations | Narrative | Learners jump to frameworks without the systems judgment underneath them | Specific Phase 0-to-AI-product connections | Phase 0 course notes | 1 | scheduled |
| LI-008 | One blocking function can freeze a streaming AI endpoint | Build proof | Agent latency is blamed only on the model | Concurrency proof and event-loop trace | Phase 0.3 / 0.9 | 2 | scheduled |
| LI-009 | Retrying the same invalid request is not resilience | Authority | Agent tools amplify bad retry policies | Offline simulation; Buffer shows both platforms published it on 27 October | Phase 0.7 / 0.8 | 3 | published |
| LI-011 | One AI product has at least three kinds of state | Authority | Postgres, pgvector, and Redis are treated as interchangeable | Storage-boundary architecture | Phase 0.15 | 3 | scheduled |
| LI-012 | NGINX can make token streaming arrive all at once | Authority | Proxy buffering is mistaken for model latency | Illustrative diagnostic story, supported by NGINX documentation; no measured trace | Phase 0.12 | 3 | scheduled |
| LI-013 | AI says Fixed; pytest asks for a word | Community | A confident completion message arrives before executable checks | Fictional comic grounded in the testing lesson | Phase 0.5 | 1 | scheduled |

| LI-015 | One small change and a very large rollback | Community | AI-assisted changes can exceed the requested scope | Fictional visual joke, grounded in version control | Phase 0.4 | 1 | scheduled |
| LI-017 | One prompt, then the AI roadmap | Community | Initial confidence meets an expanding learning scope | Fictional two-panel comic; user reported publication on 4 Nov | User-requested learning humour | 1 | published |
| LI-021 | The bug is serving its notice period | Community | A deployed fix can be hidden by an unchanged cached response | Fictional illustrated meme; Redis expiration documentation | Phase 0.15 | 1 | scheduled |
| LI-022 | The MCP tool call returned. Did the tool succeed? | Authority | A delivered tool result can contain a tool failure | MCP SDK error handling documentation | Phase 0.7 / 0.8 | 1 | scheduled |
| LI-024 | It’s just a staging test | Community | A staging email agent still has access to a real recipient list | Fictional comic grounded in test isolation and the Amazon SES mailbox simulator | Phase 0.5 | 1 | scheduled |
| LI-026 | The user hit Stop. The AI agent kept working. | Community | Ending chat updates can leave a background job running | Fictional comic grounded in an offline Python cancellation demo | Phase 0.3 | 1 | scheduled |
| LI-028 | The agent is deployed. Where are its documents? | Community | A remote agent cannot access documents left on a laptop | Fictional comic; Docker bind-mount documentation | Phase 0.11 | 1 | scheduled |
| LI-029 | It’s just an API wrapper. | Authority | Non-model HTTP, proxy, concurrency, cache, and SQL boundaries break AI endpoints | Phase 0 documented failure boundaries (NGINX, FastAPI, REST retries, SQL, Redis) | Phase 0.8 / 0.9 / 0.12 / 0.14 / 0.15 | 1 | scheduled |
| LI-030 | Same API key. Only one leaked to the log. | Build proof | API keys in URL query strings land in default HTTP access logs | Offline Python 3.14 stdlib demo (Demo 5: 1 of 2 entries leaked) | Phase 0.7 | 1 | scheduled |
| LI-032 | Why an AI SQL tool can double your total | Build proof | 1-to-many SQL JOIN fan-out doubles SUM aggregates without errors | Offline Python 3.14 + SQLite 3.50.4 run (Demo 6: 11,628 to 23,121 rows, 1.99x inflation, fixed by CTE) | Phase 0.14 | 1 | scheduled |
| LI-036 | How “false” became “In stock” | Build proof | Converting a string to a boolean can flip a shopping assistant's stock label | Offline Python and Pydantic demo comparing the JSON string and boolean | Phase 0.3 | 1 | scheduled |
| LI-037 | The AI found 3 tickets. There were 5. | Build proof | A ticket assistant can report a partial page count as the total | Offline Python demo with five mock tickets across two pages | Phase 0.8 | 1 | scheduled |
| LI-038 | The money left my account. Where’s my train ticket? | Community | A travel assistant can mistake a debit for a completed booking | IRCTC payment alert and Rail Connect failed-transaction guide | Phase 0.8 | 1 | scheduled |
| LI-039 | If developer tools could talk | Community | A success signal can hide a repeated charge, a slow step, or a flaky test | Fictional satire grounded in HTTP retry semantics and pytest guidance | Phase 0.5 / 0.7 / 0.8 | 1 | scheduled |
| LI-040 | We taught it a few tricks. Now it wants the dojo. | Community | AI coding helpers grew from small autocomplete assistants into tool-calling systems needing permissions, tests, and guardrails | Fictional anime two-panel meme; original characters inspired by Goodluck Tonison's reversal format | User-requested meme adaptation | 1 | scheduled |
| LI-042 | The AI found 0 orders today. | Build proof | An order assistant can miss an order when its tool filters by UTC calendar date | Offline Python run with one mock order and checks at both local-day boundaries | Phase 0.8 | 1 | scheduled |
| LI-043 | KV-cache vs. prompt caching: why one line at the top breaks your bill | Authority | Engineers mix up per-request VRAM KV-cache with cross-request prefix caching and bust prompt caches with line-1 dynamic fields | Anthropic & OpenAI prompt-caching docs (verified 29 Dec 2026) + 86.3s synced animated explainer video | Phase 4.9 | 1 | scheduled |

## AI Update candidates

| ID | Working idea | Pillar | Audience angle | Source | Status |
|---|---|---|---|---|---|
| LI-014 | Before you add another agent, check what it adds | Authority | Follow the testing comic with a sourced comparison of handoffs, shared context, and useful agent boundaries | Anthropic guide, 22 October 2026 | review |
| LI-016 | DeepSeek Super-agent: when can an agent act? | Authority | Explain proactive coding work and team-defined permission boundaries | DeepSeek prototype, 31 October 2026 | scheduled |
| LI-019 | Can AI help prove your messages stay private? | Authority | Explain encryption and AI-assisted verification through a beginner-friendly example | Google DeepMind research, 10 November 2026 | archived |
| LI-020 | How does AI help a robot pick up the right part? | Authority | Explain vision, instructions, and robot actions through one factory task | Google DeepMind research, 10 November 2026 | scheduled |
| LI-023 | The AI budget meeting | Authority | Use a meme to explain the gap between token rates and the cost per coding attempt | Cognition FrontierCode 2.0 and first-party API prices, checked 18 November 2026 | scheduled |
| LI-027 | Frostbite: how AI agents designed a CPU | Authority | Explain the shared specification and pre-silicon evidence limit | Architect Labs, 18 November 2026 | scheduled |
| LI-031 | Amazon Ergo: what "open weights" means at 1.1T parameters | Authority | Separate cluster-scale weight footprints (~626 GB+) and custom MaaS license terms from managed Bedrock claims | AboutAmazon & Hugging Face Amazon-FMR/Ergo, 1 December 2026 (direct primary-page verification pending) | brief |
| LI-033 | Turn a wrong SQL answer into your first agent eval | Authority | Use a SQL failure to explain how to check an agent’s final answer against a known total | Google and Kaggle course announcement, 7 December 2026, and replay of the saved LI-032 query outputs | scheduled |
| LI-041 | The AI wrote the code. Rattle asked for proof. | Authority | Show what a proof establishes when a function's contract is too loose | Anthropic's Rattle research preview and an illustrative checkout contract | scheduled |

## Approved standalone posts

| ID | Working idea | Pillar | Audience problem | Source / evidence | Status |
|---|---|---|---|---|---|
| LI-018 | The model fits. Why is it still slow? | Authority | Memory capacity is mistaken for inference speed | User-selected GPU explainer, NVIDIA memory hierarchy and inference guides; source analysis, no benchmark | scheduled |
| LI-025 | How AWS checked its AI-written emulator | Authority | How to verify code written by agents against an existing system | AWS SQS fidelity test and v1.0.322 release score | scheduled |
| LI-034 | Claude Code after lunch | Community | A resumed coding session can repeat work when earlier reasoning is dropped | Fictional meme based on Anthropic's April 2026 Claude Code postmortem | scheduled |
| LI-035 | Smoke, sanity, regression, and AI-first checks | Authority | Deterministic checks pass while probabilistic, retrieval, tool-contract, and injection failures slip into production | Phase 0.5 pytest baseline plus Anthropic agent evals guide (Jan 2026) and OWASP LLM Top 10 (2025) | scheduled |

## Active later-phase candidates (Phases 1–7)

| ID | Working idea | Source | Status |
|---|---|---|---|
| LI-001 | Dot product versus cosine can rank embeddings differently | Phase 1.4 | idea |
| LI-003 | A working LangGraph demo is not a production agent | Phases 6–7 | idea |
| LI-004 | Flutter should call an authenticated agent API, not tools directly | Current work + Phase 6 | idea |
| LI-005 | A prompt improved by 3.43 points but was not statistically better | Phase 1.10 | idea |
| LI-006 | Rank-8 LoRA is small, but rank 8 is not always enough | Phase 1.3 | idea |
| LI-007 | Naive softmax returns NaN while stable softmax works | Phase 1.12 | idea |
| LI-010 | Unit tests are not agent evaluations | Phase 0.5 / Phases 7.4–7.5 | idea |

## Intake rule

An idea enters a dated week when it is a course topic from any phase (Phases 0–8), a standalone technical explainer, or a sourced AI Update with a clear audience angle. Course posts need an AI-product consequence; AI Updates can explain, compare, tell a story, discuss, or curate. Select updates near publication; do not reserve a future headline.
