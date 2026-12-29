# flowchart — maintainer notes

Design rules for architecture, request lifecycle, state machine and system diagrams. Mermaid is the default output; FigJam and Figma design files are optional render targets when the Figma MCP server is available.

## Dependencies

None for Mermaid output. For FigJam or Figma output, connect the Figma MCP server and load Figma's official skills:

```bash
npx skills add figma/mcp-server-guide --skill figma-use
```

Or, in Claude Code: `claude plugin install figma@claude-plugins-official` (MCP server + skills).

## Origin

Generalised from an internal diagram skill. Product-specific names, examples and constants were replaced with generic ones. The rules — read the source first, level the diagrams, one spine with perpendicular branches, the bare-value label test, a mandatory legend view, and the self-check — are unchanged.

## Files

| Path | Purpose |
| --- | --- |
| `SKILL.md` | Activation, levels, layout, semantics, self-check, rendering and delivery rules |
| `evals/*.md` | Manual behaviour evals |

## Validate

```bash
npx skills add . --list
```

## Review checklist

- Examples in `SKILL.md` stay generic and do not name a specific product's states, paths or constants.
- No Figma file keys, personal tokens or real client data.
- Any new tool instruction names the host skill it depends on instead of duplicating it.
