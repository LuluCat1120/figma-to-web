# figma-to-web

A Claude Code skill for pixel-perfect Figma design to web code restoration.

This skill orchestrates **Playwright MCP**, **Figma MCP**, and **Chrome DevTools MCP** into a systematic compare-and-iterate workflow, ensuring your implementation matches the design down to the pixel.

## What it does

When you give Claude a Figma URL and ask it to build the page, this skill automatically:

1. **Fetches design data** from Figma — node tree, style tokens, colors, spacing, typography
2. **Exports design screenshots** for visual reference
3. **Implements the code** using exact values from the design spec
4. **Takes a browser screenshot** of your implementation
5. **Compares both screenshots** across 8 dimensions (layout, typography, colors, spacing, borders, icons, buttons, responsive)
6. **Diagnoses differences** using Chrome DevTools inspection
7. **Fixes and iterates** until pixel-perfect match is achieved

## Installation

### Option A: Using `npx skills` (recommended)

```bash
npx skills add LuluCat1120/figma-to-web
```

### Option B: Manual installation

Clone into your Claude Code skills directory:

```bash
# Project-level (current project only)
git clone https://github.com/LuluCat1120/figma-to-web.git .claude/skills/figma-to-web

# User-level (all projects)
git clone https://github.com/LuluCat1120/figma-to-web.git ~/.claude/skills/figma-to-web
```

### Option C: Copy the files

```bash
# Create the skill directory
mkdir -p ~/.claude/skills/figma-to-web/references

# Download the files
curl -o ~/.claude/skills/figma-to-web/SKILL.md \
  https://raw.githubusercontent.com/LuluCat1120/figma-to-web/main/SKILL.md

curl -o ~/.claude/skills/figma-to-web/references/style-mapping.md \
  https://raw.githubusercontent.com/LuluCat1120/figma-to-web/main/references/style-mapping.md
```

## Prerequisites

This skill requires the following MCP servers configured in your Claude Code environment:

| MCP Server | Purpose | Setup |
|---|---|---|
| **Playwright MCP** | Browser screenshots | `npx @anthropic-ai/mcp-playwright` |
| **Figma MCP** | Design data & image export | `npx figma-ai-bridge` |
| **Chrome DevTools MCP** | Runtime style inspection | `npx @anthropic-ai/mcp-chrome-devtools` |

## Usage

The skill triggers automatically when you:

- Share a Figma URL and ask to implement it
- Ask to "match the design" or do "UI restoration"
- Request pixel-perfect implementation
- Ask to compare your page with a Figma mockup

### Example prompts

```
Implement this Figma design: https://www.figma.com/design/abc123/MyProject?node-id=34-4675

Compare my page at localhost:3000/dashboard with the Figma design

Fix the visual differences between my implementation and the design spec
```

## Skill structure

```
figma-to-web/
├── SKILL.md                    # Core workflow instructions
├── README.md                   # This file
└── references/
    └── style-mapping.md        # Figma style → Tailwind/CSS conversion table
```

## Workflow phases

```
┌─────────────────┐
│ 1. Gather Data  │  Parse Figma URL → fetch node tree → export screenshots
└────────┬────────┘
         ▼
┌─────────────────┐
│ 2. Implement    │  Map design tokens → write component code
└────────┬────────┘
         ▼
┌─────────────────┐
│ 3. Compare      │  Playwright screenshot vs Figma export → list differences
└────────┬────────┘
         ▼
┌─────────────────┐
│ 4. Diagnose     │  DevTools inspect → identify root causes
└────────┬────────┘
         ▼
┌─────────────────┐
│ 5. Fix & Iterate│  Apply fixes → re-screenshot → re-compare → repeat
└────────┬────────┘
         │
         └──→ Loop back to step 3 until pixel-perfect
```

## License

MIT
