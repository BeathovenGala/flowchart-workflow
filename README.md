# flowchart-workflow

[![skills.sh](https://skills.sh/b/BeathovenGala/flowchart-workflow)](https://skills.sh/BeathovenGala/flowchart-workflow)

A portable agent skill for designing architecture, request lifecycle, state machine and system diagrams.

It covers the rules that make a diagram readable:

- **Read the code first** — check `git log` and `git status`, extract entry points, states, transitions, background actors and failure paths from source.
- **Level the views** — lifecycle, subsystem and detail views stay separate, with a hard cap of 15–20 shapes per view.
- **Layout that reads** — one spine with perpendicular branches, a visually obvious happy path, and every decision edge labelled with its real predicate.
- **Short, self-explanatory labels** — the bare-value test pairs every number, code name or jargon token with its purpose.
- **Tiny palette and a mandatory legend** — four semantic classes shared across every view, and a `0 · Legend` first view.
- **Self-check and delivery** — verify the happy path, failure paths, labels, legend and abstraction levels before rendering; ship the diagram with a short written key.

Mermaid is the default source of truth. FigJam and Figma design files are optional render targets when the Figma MCP server is available.

## Install

Using the official [Vercel Labs `skills` CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add BeathovenGala/flowchart-workflow
```

## Requirements

None for Mermaid output in Markdown or artifacts. For FigJam or Figma output:

1. The Figma MCP server, connected and signed in to Figma.
2. Figma's official skills:

   ```bash
   npx skills add figma/mcp-server-guide --skill figma-use
   ```

   Claude Code users can install the Figma plugin instead, which bundles the MCP server and those skills:

   ```bash
   claude plugin install figma@claude-plugins-official
   ```

## Repository layout

```text
skills/flowchart/
  SKILL.md                  Levels, layout, semantics, self-check, rendering and delivery rules
  README.md                 Maintainer notes
  evals/                    Manual behaviour evals
```

## Origin

Adapted from an internal system-diagram skill and generalised for any project. Product-specific names, states and constants were replaced with generic examples; the diagram rules are unchanged.

## License

[MIT](LICENSE)
