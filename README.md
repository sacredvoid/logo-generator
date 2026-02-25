# Logo Generator

[![MIT License](https://img.shields.io/github/license/sacredvoid/logo-generator)](LICENSE)
[![GitHub release](https://img.shields.io/github/v/release/sacredvoid/logo-generator)](https://github.com/sacredvoid/logo-generator/releases)
[![Live Demo](https://img.shields.io/badge/Live_Demo-blue?logo=github)](https://sacredvoid.github.io/logo-generator)

Generate custom SVG logos and full brand asset kits — from any AI coding tool.

Adaptive brainstorming, context-aware design, production SVGs, favicons, social images, PWA manifest — all generated through a guided interactive workflow.

**[View Live Demo](https://sacredvoid.github.io/logo-generator)**

## Interactive Workflow

Logo Generator doesn't just dump a logo on you. It scans your project, adapts its questions based on what it finds, and walks you through a guided flow so the output matches your brand.

```
Phase 1: Context Scan     → Reads package.json, README, CSS, existing assets
Phase 2: Adaptive Brainstorm → Asks only what it can't infer from your project
Phase 3: Concept Proposals   → Presents 2-3 distinct logo concepts with rationale
Phase 4: SVG Generation      → Produces light, dark, and mono SVG variants
Phase 5: Preview             → HTML preview with all variants and sizes
Phase 6: Export              → Full brand asset kit to your project directory
```

The brainstorming phase adapts based on how much context it finds — rich projects get instant concepts, bare projects get a full guided session.

## Installation

Logo Generator is a markdown-based skill/rule that works with any AI coding assistant. Pick your tool below.

<details open>
<summary><strong>Claude Code</strong></summary>

Add the marketplace and install the plugin:

```
/plugin marketplace add sacredvoid/logo-generator
/plugin install logo-generator@sacredvoid-logo-generator
```

Or manually copy `skills/logo-generator/SKILL.md` and `skills/logo-generator/scripts/` to `~/.claude/skills/logo-generator/`.

Then invoke with:
```
/logo-generator
```

</details>

<details>
<summary><strong>Cursor</strong></summary>

Copy `skills/logo-generator/SKILL.md` into your project:

```
.cursor/rules/logo-generator.mdc
```

Add this frontmatter at the top of the file:

```yaml
---
description: "Generate custom SVG logos and brand asset kits. Invoke when user asks to create a logo, favicon, or brand kit."
alwaysApply: false
---
```

Copy the `skills/logo-generator/scripts/` directory to your project or `~/.claude/skills/logo-generator/scripts/`.

</details>

<details>
<summary><strong>Windsurf</strong></summary>

Copy `skills/logo-generator/SKILL.md` to:

```
.windsurf/rules/logo-generator.md
```

Set activation mode to **Manual** or **Model Decision** in Windsurf settings.

</details>

<details>
<summary><strong>GitHub Copilot</strong></summary>

Copy `skills/logo-generator/SKILL.md` to:

```
.github/instructions/logo-generator.instructions.md
```

Add this frontmatter at the top:

```yaml
---
applyTo: ""
---
```

Then reference it in Copilot Chat when you want to generate a logo.

</details>

<details>
<summary><strong>Cline</strong></summary>

Copy `skills/logo-generator/SKILL.md` to:

```
.clinerules/logo-generator.md
```

Cline will automatically merge it into its rule set.

</details>

<details>
<summary><strong>Continue.dev</strong></summary>

Copy `skills/logo-generator/SKILL.md` to:

```
.continue/rules/logo-generator.md
```

Add this frontmatter at the top:

```yaml
---
name: Logo Generator
alwaysApply: false
description: "Generate custom SVG logos and brand asset kits"
---
```

</details>

<details>
<summary><strong>Aider</strong></summary>

Add the skill as a read-only context file in `.aider.conf.yml`:

```yaml
read: skills/logo-generator/SKILL.md
```

Or reference it directly when starting Aider:

```bash
aider --read skills/logo-generator/SKILL.md
```

</details>

<details>
<summary><strong>Zed AI</strong></summary>

Copy `skills/logo-generator/SKILL.md` to your project root as:

```
.rules
```

Or append it to an existing `.rules` file. Zed loads the first rules file it finds in the project root.

</details>

<details>
<summary><strong>Augment Code</strong></summary>

Copy `skills/logo-generator/SKILL.md` to:

```
.augment/rules/logo-generator.md
```

Set rule type to **Manual** in Augment settings.

</details>

<details>
<summary><strong>Amazon Q Developer</strong></summary>

Copy `skills/logo-generator/SKILL.md` to:

```
.amazonq/rules/logo-generator.md
```

Amazon Q will automatically load it as context for chat interactions.

</details>

<details>
<summary><strong>Any Other AI Tool</strong></summary>

The skill file at `skills/logo-generator/SKILL.md` is plain markdown with a complete logo generation workflow. You can use it with any AI assistant that accepts custom instructions or system prompts — just paste or reference the file contents.

Note: The `scripts/` directory contains a Node.js asset export script. Copy it alongside the skill file and run `npm install` in the scripts directory to enable Sharp-based image conversion.

</details>

## What Gets Generated

```
your-project/public/
├── logo.svg                    # Primary SVG (light background)
├── logo-dark.svg               # Dark background variant
├── logo-mono.svg               # Monochrome variant
├── favicon.ico                 # Multi-size ICO (16, 32, 48)
├── favicon-16x16.png
├── favicon-32x32.png
├── favicon-48x48.png
├── favicon-64x64.png
├── favicon-192x192.png
├── favicon-512x512.png
├── apple-touch-icon.png        # 180x180
├── og-image.png                # 1200x630 (OpenGraph)
├── twitter-card.png            # 1200x600
├── site.webmanifest            # PWA manifest
└── logo-preview.html           # Visual preview of everything
```

## Context-Aware Design

Logo Generator scans your project before asking a single question:

| Source | What it reads |
|--------|--------------|
| `package.json` / `Cargo.toml` / `pyproject.toml` | Project name, description, keywords |
| `README.md` | Tagline, description |
| `tailwind.config.*` / CSS files | Brand colors, fonts |
| `manifest.json` / `site.webmanifest` | App name, theme color |
| Existing `*.svg` / `favicon*` / `logo*` files | Current brand assets |

If it finds enough context, it skips questions and proposes concepts immediately. If not, it asks only what it can't infer.

## SVG Quality Standards

Every generated logo follows strict production rules:

- ViewBox `0 0 512 512` — scales cleanly from 16px to 512px
- No external fonts — all text converted to paths
- No external dependencies — self-contained SVG
- Minimum stroke width of 2px at native scale
- 3 variants: light, dark (thoughtfully adjusted, not just inverted), and monochrome

## Image Conversion

The export script supports two backends:

| Backend | Quality | Platforms | Setup |
|---------|---------|-----------|-------|
| **Sharp** (preferred) | High | All | `cd scripts && npm install` |
| **qlmanage + sips** (fallback) | Good | macOS only | Built-in, no setup |

If Sharp isn't installed, the script falls back to macOS native tools automatically.

## How It Works

Logo Generator is a **markdown-based AI skill** — a structured set of instructions that tells any AI coding assistant how to design logos through an interactive workflow. It includes context scanning logic, adaptive brainstorming prompts, SVG generation guidelines, and a Node.js export script for raster conversion.

No cloud API, no design tool subscription — just your AI assistant and a single skill file.

## License

[MIT](LICENSE)
