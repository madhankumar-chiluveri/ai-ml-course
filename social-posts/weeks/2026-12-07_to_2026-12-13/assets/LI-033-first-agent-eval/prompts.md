# LI-033 ImageGen prompts

Visual treatment: Warm-paper editorial diagrams. The invoice, joined rows, and pass/fail check carry the story.

Shared prompt for all four pages

```text
Use case: scientific-educational. Create ONE finished full-bleed 4:5 portrait carousel page for LinkedIn and Instagram, ideally 2160 × 2700. This is an original editorial explainer for full-stack engineers. Use near-white warm paper #FEFDFA, generous 8% side margins, heavy normal-width black editorial sans-serif headlines, very legible black body text, thin ink strokes, and restrained plum annotations #7C3154. Use soft sky #DFF2FF for input, rose #FFE2E8 for a wrong result, mint #DDF6E9 for a verified result, and butter #FFF1B8 for the course box. Keep letterforms open, spacing comfortable, and all text comfortably readable on mobile. Use simple diagrams and small original line icons. Leave breathing room between the headline, explanation, and diagram. Keep substantial side and top/bottom safety margins even when the native canvas is taller than 4:5. Reproduce only the quoted text exactly, without quotation marks. No people, faces, photos, extra logos, dummy type, dates other than the course dates, title badges, mock terminal, devices, or frames around the composition. The quiet footer has exact brand credit “madvibe.ai” at left and the requested page count at right.
```

## Slide 01

```text
First slide, “1 / 4”. Set the large left-aligned headline “Would your eval catch the wrong total?” across 2–3 lines. Below the title put “A SQL query can run cleanly and still report the wrong amount.” In the middle use two aligned editorial receipt cards with big amounts. The expected sky card reads “Expected” and “1,000”. The rose card reads “Reported” and “3,000”. Add a small plum note below the comparison, “One-invoice example”. End with the single readable line “Turn that failure into a repeatable test.” Bottom left “madvibe.ai”; bottom right “1 / 4”. Both cards must use equal height and the numbers must be extremely crisp. No currency symbol.
```

## Slide 02

```text
Second slide, “2 / 4”. Use the headline “Where 3,000 came from”. Under it put “One invoice has three line items. A join repeats the invoice total once per line item.” Create one central simple arrow diagram from a sky source card labeled “Invoice total” and “1,000” into a larger table with two headers “Line item” and “Invoice total”, and exactly three rows with these respective values: “300” | “1,000”, “500” | “1,000”, “200” | “1,000”. The pipes in the prompt are separators, not characters to render. Make the invoice-total column rose, and label the relationship with a plain arrow. Below the table put “Sum the invoice column and you get 3,000.” Do not add extra rows, labels, or amounts. Bottom left “madvibe.ai”; bottom right “2 / 4”.
```

## Slide 03

```text
Third slide, “3 / 4”. Use the headline “Write one pass/fail check”. Under it put “Ask for total invoice spend. Compare the reported amount with the known total.” Then make a sky reference row “Expected” with “1,000” in a large numeric column. Below it show two roomy aligned rows, rose “Faulty query” | “3,000” | “FAIL”, and mint “Corrected query” | “1,000” | “PASS”. The pipes are layout separators, not characters to render. Keep FAIL and PASS on their own readable labels. Under the comparison, put “Group line items by invoice before joining.” Bottom left “madvibe.ai”; bottom right “3 / 4”. The row values and labels must be exact.
```

## Slide 04

```text
Fourth slide, “4 / 4”. Use the headline “Save the failure as a test”. Under it put “Keep the input data and expected amount. Run the check again after a query, prompt, or model change.” Add a simple three-stop diagram labeled only “Same input”, “Agent answer”, and “Check amount”. Beneath it put “For an end-to-end check, score the amount the agent reports.” Finally add a readable butter course panel with exactly three lines “Google + Kaggle”, “5-Day AI Evaluation Intensive”, and “Jan 25–29, 2027 · Free”. Bottom left “madvibe.ai”; bottom right “4 / 4”. Keep the course panel above the footer and show the whole panel with margins.
```

## Slide 03 refinement

```text
Edit the supplied finished slide. Remove both invented tables and all text, amounts, arrows, and database icons associated with them below “Group line items by invoice before joining.” Place that sentence in a simple quiet lilac callout and use the extra room to space out the three pass/fail rows. Leave generous margins. Preserve the exact heading, explanatory sentences, amounts (1,000 / 3,000 / 1,000), FAIL/PASS labels, colors of the existing three rows, and the “madvibe.ai” / “3 / 4” footer. Add no other text, values, illustrations, or labels. Keep the original 4:5 portrait composition.
```

## Slide 04 refinement

```text
Edit the supplied finished slide. Replace each of the two instance numbers “87.50” in the middle diagram with “1,000” (one comma, no currency symbol). Change the middle card background from pale rose to pale lilac because its example answer is correct. Preserve the text, arrows, all three icons, overall spacing, course panel, and “madvibe.ai” / “4 / 4” footer. Add no new words or values. Keep the original 4:5 portrait composition.
```
