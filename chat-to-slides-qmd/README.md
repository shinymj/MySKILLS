# chat-to-slides-qmd

A [Claude Skill](https://www.anthropic.com/news/skills) that turns a presentation-planning conversation into a Quarto `.qmd` file ready to render as PowerPoint.

## What this skill does

You brainstorm a deck with Claude — outlining each slide as `Slide 1: title / content`, `Slide 2: ...`, and so on — and when you're done, you ask Claude to save the whole thing as a `.qmd` file. This skill takes over that step: it confirms the structure with you, drafts the YAML front matter, and writes a clean Quarto file that renders to `.pptx`.

Concretely, it handles:

- **Slide breaks** via headings (`#` for title/section, `##` for content slides)
- **Two-column layouts** using Quarto's `:::: {.columns}` syntax
- **Speaker notes** using `::: notes` blocks
- **Tables** as markdown tables
- **Image and chart placeholders** as bordered blockquote boxes you can spot at a glance in the rendered pptx and replace with real assets later
- **Section-divider slides** for chapter breaks

It **does not** try to render the pptx for you — that's a `quarto render` command you run locally with your own template and fonts.

## Why it exists

The friction with using Claude to plan a deck used to be the last mile: you'd have a great slide-by-slide plan in the conversation, and then you'd copy-paste it slide by slide into PowerPoint. This skill removes that step by producing a Quarto file that goes straight to `.pptx` via one CLI command.

## When it triggers

**Only when you explicitly ask for a qmd file.** For example:

- "convert this to qmd"
- "generate the qmd file"
- "qmd로 만들어줘"
- "qmd로 변환해줘"

It will not proactively suggest converting your conversation. That's intentional — brainstorming and file generation are separate steps.

## Workflow

Once triggered, the skill runs three steps in order:

1. **Confirm the slide structure** — Claude echoes back the slide list it found in the conversation and asks you to approve or adjust it.
2. **Draft the YAML front matter** — title, subtitle, author, date, format. You approve or edit before anything is written to disk.
3. **Write the `.qmd` file** — saved to the outputs directory and handed back to you, with the render command as the last line.

## Rendering the output

Once you have the `.qmd`:

```bash
quarto render your-file.qmd
```

To use your own PowerPoint template (`.potx` or `.pptx`), reference it in the YAML front matter:

```yaml
format:
  pptx:
    reference-doc: my-template.potx
```

Quarto docs on pptx output: <https://quarto.org/docs/presentations/powerpoint.html>

## Installation

Claude Skills are folders containing a `SKILL.md` file. To use this skill:

1. Clone or download this repository.
2. Place the `chat-to-slides-qmd/` folder in the skill directory your Claude environment reads from.
3. In a Claude conversation, plan your slides, then ask for a qmd — the skill will trigger.

Refer to the [Claude Skills documentation](https://docs.claude.com) for how skills are loaded in your specific Claude setup (Claude Code, Claude.ai, or API integrations).

## Repository contents

```
chat-to-slides-qmd/
├── SKILL.md      # The skill definition (this is what Claude reads)
└── README.md     # This file (for humans browsing the repo)
```

## Design notes

A few decisions worth flagging for anyone who wants to fork this:

- **Images and charts are placeholders, never generated.** The skill inserts a bordered box (`> **[PLACEHOLDER — image]**: caption`) so you can drop in the real asset in PowerPoint later. Claude does not attempt to create visuals via code chunks.
- **Bullets, not prose.** Body text is rewritten into short presentation-style bullets, not copy-pasted from the conversation.
- **YAML is drafted, then confirmed.** Fields the skill can't infer (like author) are marked `<please fill in>` explicitly rather than guessed.
- **The user runs the render.** Producing the actual `.pptx` is deliberately out of scope, because rendering usually depends on local templates, fonts, and Quarto installation.

## License

MIT — see [LICENSE](LICENSE) if included, or use the standard MIT text.

## Contributions

Issues and PRs welcome. If you extend this to cover additional Quarto features (e.g., custom layouts, incremental reveals, cross-references), a note in the SKILL.md describing when to use them would help other users.
