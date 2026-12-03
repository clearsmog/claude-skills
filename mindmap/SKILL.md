---
name: mindmap
description: Generate mind map images using mind-elixir. Produces PNG or SVG files from plaintext input. Use when the user needs a mind map, concept map, or topic overview drawn as a radial tree. 中文说法 — "画思维导图", "梳理结构", "做个脑图". Not for flowcharts, sequence, causal, relationship or state diagrams (diagram).
allowed-tools: Bash, Write, Read
argument-hint: <topic or "plaintext content"> [-o path] [--format png|svg] [--theme academic|latte|dark] [--direction side|right|left] [--typst] [--caption "..."]
---

Generate a mind map image from a topic or plaintext mind map content.

## Setup (first run only)

If `${CLAUDE_SKILL_DIR}/scripts/node_modules` does not exist, install from the committed
`package-lock.json` (npm is the lockfile owner here, so not `bun install`):

```bash
cd ${CLAUDE_SKILL_DIR}/scripts && npm ci
```

## Workflow

1. **Generate plaintext mind map content** from `$ARGUMENTS`. If the user provides a short topic, expand it into a full mind map tree (3-4 branches, 3-5 leaves each). If the user provides plaintext content, use it directly.

2. **Write the plaintext** to `mindmap-input.txt` in the session scratchpad directory (`<scratchpad>` below). A fixed `/tmp` path gets overwritten by parallel sessions.

3. **Run the script** to render the mind map:

```bash
node ${CLAUDE_SKILL_DIR}/scripts/generate_mindmap.mjs -i "<scratchpad>/mindmap-input.txt" -o "<output-path>" [flags...]
```

4. **Print the script's stdout** to the user, then Read the PNG to check it: every node label legible, no branch clipped at the edge.

**Done when:** the output file exists and you have read the rendered image.

## Plaintext format

Use mind-elixir plaintext: a markdown-style indented list. Two-space indentation per level.

```
- Root Topic
  - Branch 1
    - Leaf 1a
    - Leaf 1b
    - Leaf 1c
  - Branch 2
    - Leaf 2a
    - Leaf 2b
  - Branch 3
    - Leaf 3a
    - Leaf 3b
    - Leaf 3c
```

Keep topics **short** (2-5 words per node). Aim for 3-5 branches, 3-5 leaves per branch, max 3 levels deep.

For node colors, arrows, and summaries, see [references/advanced-syntax.md](references/advanced-syntax.md).

## Flags

`-i` input, `-o` output (`.png` or `.svg`; the format follows the extension), `-f png|svg`, `-t academic|latte|dark`, `-d side|right|left`, `-s` scale (default 3), `--typst`, `--caption "..."`, `--typst-width 90%`

The `.svg` output is the PNG render inside an SVG container (mind-elixir draws DOM, not SVG): it is raster, so prefer `.png` with a higher `-s` unless a file must end in `.svg`. `--typst` prints the path exactly as passed to `-o`, so pass it relative to the `.typ` file.

`-o` is required (the script has no `--dir` and no auto-naming): unless the user gives a path, use `mindmaps/<topic-slug>.png`.

## Example invocation

For `/mindmap "Portfolio Theory"`:

```bash
node ${CLAUDE_SKILL_DIR}/scripts/generate_mindmap.mjs \
  -i "<scratchpad>/mindmap-input.txt" \
  -o "mindmaps/portfolio-theory.png"
```
