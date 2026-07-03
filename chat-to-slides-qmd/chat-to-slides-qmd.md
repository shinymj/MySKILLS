---
name: chat-to-slides-qmd
description: Convert a chat conversation where the user has organized slide content (typically in the format "Slide 1: title/content" or "슬라이드1: 제목/내용") into a Quarto .qmd file targeting `format: pptx` for PowerPoint rendering. Trigger this skill ONLY when the user explicitly asks to convert/generate/create a qmd file from the conversation (e.g., "convert this to qmd", "generate the qmd", "qmd로 만들어줘", "qmd로 변환해줘", "이걸 qmd 파일로 뽑아줘"). Do NOT trigger proactively — the user must explicitly request qmd generation. This skill handles image/chart placeholders (blockquote boxes for later manual insertion), tables (markdown), two-column layouts (Quarto columns), speaker notes (`::: notes`), title slides, and section-divider slides. Use this whenever the deliverable is a .qmd file whose downstream target is PowerPoint via Quarto.
---

# Chat-to-Slides QMD

Convert a presentation-planning conversation into a **Quarto `.qmd` file targeting `format: pptx`**. The user renders the qmd into pptx themselves via `quarto render` afterwards.

## When to trigger

- Only when the user **explicitly** asks for qmd generation/conversion (e.g., "convert this to qmd", "generate the qmd", "qmd로 만들어줘", "qmd로 변환해줘").
- Do not trigger otherwise. Even if the conversation looks well-organized for slides, do not proactively offer this.

## Assumption about the input

- The user has already organized slide content within the conversation in a **structured form**, typically like `"Slide 1: title / content"` or `"슬라이드1: 제목/내용"`.
- This skill is for **transposing an already-structured plan**, not for auto-extracting slides from a free-form discussion.
- If the user's organization is incomplete or ambiguous, ask a clarifying question **before** generating the qmd.

## Workflow (follow strictly)

Do not write the qmd file immediately. Follow the three steps below.

### Step 1: Confirm the slide structure

Summarize the slide structure discovered in the conversation and ask the user to confirm. Use this shape:

```
Here is the slide structure I found in the conversation:

- (Title slide) [title] / [subtitle, if any]
- (Section) [Major topic A]
  - Slide 1: [title]
  - Slide 2: [title]
- (Section) [Major topic B]
  - Slide 3: [title]
  ...

Shall I proceed with this? Anything to adjust?
```

Fix missing slides, ordering, section grouping, and whether a title slide is included at this step.

### Step 2: Draft the YAML front matter → get user confirmation

Draft a YAML front matter with `title`, `subtitle`, `author`, `date`, and `format` auto-filled where possible, and show it to the user for edits/approval. Prefer values inferable from the conversation; for anything not inferable, use an explicit placeholder like `<please fill in>` so the user can see what needs input.

**Default YAML template:**

```yaml
---
title: "<presentation title inferred from the conversation>"
subtitle: "<subtitle if any, otherwise remove this line>"
author: "<please fill in if not inferable>"
date: "YYYY-MM-DD"
format:
  pptx:
    reference-doc: null   # if the user provides a .potx/.pptx template, put its filename here
---
```

If the user did not mention a template, leave `reference-doc` as `null` or remove it entirely (use Quarto's default theme).

### Step 3: Write the qmd file

Once Steps 1 and 2 are confirmed, write the full qmd file following the conversion rules below. Save the file under `/mnt/user-data/outputs/` and hand it to the user via `present_files`.

---

## Conversion rules

### Slide breaks (heading levels)

- `# Title` (level 1) = **title slide** or **section-divider slide**. Use where a major topic or chapter break is needed.
- `## Title` (level 2) = **regular content slide**. This is the standard Quarto pptx way to open a new slide.

**The title slide should be written explicitly.** Even though Quarto generates a cover from the YAML `title`, this skill also inserts a `#` heading for the title slide so the user's own cover wording from the conversation is preserved.

### Style (body text)

Do not paste conversation lines verbatim. Rewrite the content as **concise bullet points suitable for presentation**.

- Short lines that a presenter can scan at a glance.
- Periods can be omitted.
- Turn narrative sentences into noun phrases and keywords (e.g., "The system has three characteristics" → "Three key characteristics").
- Drop duplicated information.

### Images and charts (placeholder)

The user inserts real images/charts into the pptx after rendering. In the qmd, insert **placeholders only**, with clear visual separation.

**Rule**: wrap them in a blockquote.

```markdown
> **[PLACEHOLDER — image]**: <caption describing what image goes here>
```

Or for a chart:

```markdown
> **[PLACEHOLDER — chart]**: <what chart, x/y axes, data summary>
```

Why blockquote (`>`): after rendering to pptx it becomes a bordered box, so it stands out visually and the user cannot miss it.

The placeholder caption must be **specific**: what to draw, what data, which axes. This becomes a hint for the user later when they insert the actual image.

### Tables

Write tables directly as markdown. Quarto renders them as tables in pptx.

```markdown
| Item | Value A | Value B |
|------|---------|---------|
| ...  | ...     | ...     |
```

Use a placeholder for a table only in the exceptional case where the table is too large or complex to transcribe cleanly.

### Layout: text + image side-by-side

If the conversation calls for a layout like "text on the left, image on the right", use Quarto's columns syntax.

```markdown
## Slide title

:::: {.columns}

::: {.column width="50%"}
- Bullet 1
- Bullet 2
- Bullet 3
:::

::: {.column width="50%"}
> **[PLACEHOLDER — image]**: architecture diagram
:::

::::
```

Adjust column widths (40/60, 30/70, etc.) to match the content.

### Speaker notes (script-like content)

Content that "doesn't belong on the slide itself but the presenter wants to say" goes into speaker notes.

```markdown
## Slide title

- Bullet content

::: notes
Background, examples, or a script the presenter wants to mention.
Multiple paragraphs are fine.
:::
```

Quarto pptx renders `::: notes` blocks into the slide notes area.

### Section-divider slides

If the conversation has a flow transition like "starting Part 2" or "moving to the next major topic", insert a section-divider slide at `#` level.

```markdown
# Part 2 — System Architecture
```

A title-only slide with no body serves as a chapter cover.

---

## Saving and delivery

- Save path: `/mnt/user-data/outputs/<sensible-filename>.qmd`
- Derive the filename from the presentation title (Korean is fine; replace spaces with underscores).
- After saving, hand the file to the user via `present_files`.
- Add one short line with the render command afterwards. Do not add long commentary.

Render command (one line at the end):

```bash
quarto render <filename>.qmd
```

---

## Final qmd structure example (template)

Below is what a completed qmd typically looks like. Refer to this shape when generating.

```markdown
---
title: "Q3 Project Status Report"
subtitle: "Team Alpha Deliverables Update"
author: "Team Alpha"
date: "2025-10-15"
format:
  pptx:
    reference-doc: null
---

# Q3 Project Status Report

Team Alpha Deliverables Update

---

# Part 1 — Overview

## Project Scope

:::: {.columns}

::: {.column width="55%"}
- Migrate legacy service to new platform
- Improve response latency by 30%
- Rollout in two phases (pilot → full)
:::

::: {.column width="45%"}
> **[PLACEHOLDER — diagram]**: high-level system diagram showing legacy vs new platform boundary
:::

::::

::: notes
Legacy service has been running for 6+ years and is now a bottleneck for two downstream teams.
Emphasize the two-phase rollout to reduce risk.
:::

## Timeline

| Phase | Window | Status |
|-------|--------|--------|
| Design | Jul–Aug | Complete |
| Pilot  | Sep     | In progress |
| Full rollout | Oct–Nov | Planned |

# Part 2 — Progress

## Key Metrics

> **[PLACEHOLDER — chart]**: bar chart, x-axis = week (W1–W12), y-axis = latency (ms), comparing legacy vs new

## Blockers and Risks

- Data migration slower than expected
- One dependency team behind schedule
- Contingency plan drafted

::: notes
The dependency delay is the biggest risk. Mention the mitigation plan agreed on Oct 10.
:::

# Part 3 — Next Steps

## Action Items

- Finalize pilot review by end of month
- Kick off full rollout planning
- Weekly sync with dependency team
```

---

## Edge cases

- **Incomplete structure**: If the user says "I've only organized up to slide 3, do the rest however", leave the remaining slides as explicit `<TBD>` markers or placeholders and tell the user. Do not invent content.
- **A single slide has too much content**: Suggest splitting, but do not split arbitrarily without user approval.
- **An image file is already attached**: If the user has already uploaded an image and wants it on a specific slide, ask whether to use `![caption](path)` syntax instead of a placeholder. If the path is uncertain, prefer the placeholder to be safe.
- **Template (.potx) mentioned later**: Put the filename in the YAML `reference-doc`. If not mentioned, use the default theme.

---

## What NOT to do

- Do not generate the qmd file without confirming Step 1 and Step 2 first.
- Do not paste conversation sentences into slides verbatim (always rewrite as presentation-style bullets).
- Do not generate images or charts (always use a placeholder).
- Do not fill YAML fields by guessing (use an explicit `<please fill in>` marker and confirm with the user).
- Do not attempt to produce a pptx file (the user runs `quarto render` themselves).
