# Expectation vs. Reality Path

Use this single-image composition when a post contrasts a naive straight-line expectation against the messy, looping sequence engineers or teams actually hit before reaching a reliable result.

Keep this guide grounded in [the design system](design-system.md) and [the LinkedIn content system](../../../../.agents/skills/linkedin-content-system/SKILL.md). Never imitate another creator's yellow-highlighter aesthetic, serif typography, handle, or unverified persona claims.

## When to choose this layout

- **Best fit:** `Production Blueprint`, `Engineering Field Notes`, `Production AI Failure File`, or `engineering-humour` posts where the core insight is *how many real detours sit between a simple request and a working system*.
- **Skip this layout when:** the topic needs a measured chart (`Result`), two balanced columns (`Comparison`), or multi-slide step-by-step code walkthroughs (`Carousel`).
- **Character rule:** omit Mad and supporting characters by default so the path geometry carries the entire 4:5 canvas; add a small reaction figure only if it directly sharpens the turning point.

## Spatial geometry (logical 1080 × 1350, export 2160 × 2700)

```text
+-------------------------------------------------------+
|  Margins: 64-76 px   Canvas: #FEFDFA   Normal sans    |
|                                                       |
|  TOP ZONE (~22-26%): Naive Expectation Rail           |
|  "How teams think <topic> works."                     |
|  [ Start state ] ------------------> [ Ideal outcome ]|
|                                                       |
|  -- quiet divider or generous whitespace --           |
|                                                       |
|  BOTTOM ZONE (~64-68%): Winding Reality Path          |
|  "How it actually goes."                              |
|                                                       |
|    (2) Optimism         (5) Rework       (9) Pivot    |
|     /        \          /        \       /       \    |
|   (1)       (3) -> (4)          (6) -> (7)-(8)   (10) |
|                                                   |   |
|                     (11) Turning point (Butter) <-+   |
|                            |                          |
|                            v                          |
|                     (12) Reliable outcome (Mint)      |
|                                                       |
|  Quiet footer: optional series cue          madvibe.ai|
+-------------------------------------------------------+
```

1. **Expectation rail (top 22–26%):** keep it short and visually flat. Show one straight `#100F0F` or `#575653` line between two nodes (`Start` → `Target`).
2. **Reality loop (bottom 64–68%):** use one continuous, readable path with **8 to 12 numbered nodes** (`1` to `N`). Never crowd more than 12 nodes onto a single mobile-width image.
3. **Zero collisions:** route the winding curve around text blocks so strokes never cross through labels, numbers, or icons.
4. **Short node copy:** limit each node label to **2 to 5 words** (1–2 short lines). Rely on clean normal-width sans-serif (`Bricolage Grotesque` for headings, `Work Sans` for node labels) with open counters so every label reads cleanly at ~360 px feed width.

## Semantic color mapping

Use color plus numbered badges and directional arrows so state never relies on color alone:

| Path role | Surface token | Hex | Use for |
|---|---|---|---|
| Paper canvas | Paper | `#FEFDFA` | Full background |
| Start / neutral step | Sky | `#DFF2FF` | Initial input or setup node |
| Early win / verified end | Mint | `#DDF6E9` | Initial "it works!" moment and reliable outcome |
| Detour / failure / loop | Rose | `#FFE2E8` | Setbacks, broken assumptions, rework loops |
| Complexity / model swap | Lilac | `#ECE6FF` | Prompt bloat, tool swaps, added layers |
| Turning-point insight | Butter | `#FFF1B8` | Diagnostic pause or key realization (can pair with clean lightbulb/checkpoint icon) |
| Short edge cues | Plum | `#7C3154` | At most 1–2 brief directional callouts |

Accent at most **one** key word in the top and bottom headings using a soft `#FFF1B8` butter or `#DFF2FF` sky pill highlight—never saturated highlighter yellow with italicized serifs.

## Copy alignment

Pair the graphic with the **Expectation-vs-Reality** copy movement documented in [post archetypes](../../../../.agents/skills/linkedin-content-system/references/post-archetypes.md):
- Open with a two-line dialogue/requirement hook (`"<Naive ask>."` / `"<Grounding question>?"`).
- Match the post's staccato detour lines to the winding path without repeating every node verbatim.
- Close on the concrete engineering shift and one practitioner question—avoid generic `"Repost to save..."` or `"Follow me"` engagement footers.

## Reusable image-generation prompt skeleton

```text
Create a 4:5 vertical editorial infographic on warm near-white paper (#FEFDFA) at high native detail (2160 x 2700 proportions), flat 2D vector-like diagram style with thin crisp dark-ink (#100F0F) strokes and generous outer margins. Use clean normal-width sans-serif typography with generous letter spacing, open counters, and clear word gaps (no serif italics, no condensed fonts, no touching letters, no yellow highlighter blocks).

Top section (~25% height):
- Bold centered headline in #100F0F: "<Top headline, with optional soft pastel pill behind 1-2 words>"
- Below it, one straight horizontal ink line from a small Sky (#DFF2FF) dot labeled "<Start>" on the left to a Mint (#DDF6E9) dot labeled "<Expected outcome>" on the right.

Bottom section (~65% height):
- Bold centered subhead in #100F0F: "<Bottom subhead>"
- One continuous smooth winding, looping dark-ink (#100F0F) path flowing left-to-right with gentle ups, downs, and two clear detours, ending with an upward arrow to the final outcome.
- Numbered circular badges (1 through <N>) along the path, with short crisp 2-line labels placed beside each badge in open whitespace so the path line NEVER crosses through any text:
  1. [Sky #DFF2FF] "<Step 1>"
  2. [Mint #DDF6E9] "<Step 2>"
  ...
  <K>. [Rose #FFE2E8] "<Failure / detour>"
  ...
  <N-1>. [Butter #FFF1B8, small clean lightbulb icon above] "<Turning point>"
  <N>. [Mint #DDF6E9] "<Final outcome>"
- Optional restrained plum (#7C3154) short annotation note near one loop: "<Cue>".

Footer: quiet small text "madvibe.ai" in bottom-right (#575653). No dates, no extra logos, no characters unless specified. Ensure every word is spelled exactly as written and legible at mobile feed width.
```
