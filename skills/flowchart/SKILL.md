---
name: flowchart
description: Architecture, request lifecycle, state machine, and system diagram design (Mermaid / FigJam / Figma). Use when asked to draw, map or explain a system, workflow, request lifecycle, state machine or data flow, or to create architecture diagrams.
---

# Flowchart design

A diagram is a *reading experience*, not a dump of the code. The goal is that
someone who has never seen the system can trace one path with their finger and
be right. Optimise for that, not for completeness in a single picture.

## 1 · Read the code first, then decide the levels

Never draw from memory or from docs. **Check `git log` and `git status` first** —
on an active branch the code can move between your read and your render, and
uncommitted work is invisible to a plain file read. A diagram built on a stale
read is worse than no diagram: it looks authoritative and is wrong. Re-verify
every constant and every UI surface immediately before drawing.

Extract, from the source:

- **Entry points** — every way the flow can start (each client, each admin action, each timer).
- **States** — the durable values a row/entity moves through (the DB enum is usually the spine).
- **Transitions** — what function writes each state, and what gates it.
- **Terminal states** — where a thing stops, and whether anything can revive it.
- **Background actors** — timers/sweeps that mutate state without a user.
- **Failure paths** — the part people always omit and always need.

Then split into **levels** (C4-style). Do not mix levels in one view.

| Level | Answers | Nodes |
|---|---|---|
| **L0 — Lifecycle** | "What happens to a thing, start to finish?" | 12–18 |
| **L1 — Subsystem** | "How does *this one box* actually work?" | 10–20 |
| **L2 — Detail** | Only if a single box is genuinely intricate | ≤15 |

**Hard rule: 15–20 shapes per view.** More than that and a reader stops
tracing and starts scanning — which is when diagrams get misread. If a view
exceeds it, that box becomes its own L1.

## 2 · Layout rules

- **One spine, one direction.** Pick `LR` (reads like a sentence, good for
  lifecycles) or `TD` (good for decision trees). The happy path runs straight
  along the spine with no bends.
- **Branch perpendicular.** Failures, retries and side effects leave the spine
  at 90°. This is what stops a chart being "all vertical" or "all horizontal"
  and is the single biggest readability win.
- **Happy path is visually obvious** — straightest line, most saturated colour.
- **Label every decision edge.** A branch with an unlabelled arrow is a bug in
  the diagram. Use the real predicate (`attempts >= 3`), not `yes`/`no`.

### Label length: short AND self-explanatory

These pull against each other and both matter. A label is right when a
newcomer understands it *without* the key, and can still read the whole box
at a glance. Roughly **3–9 words**.

**The bare-value test.** Any number, code name or jargon token alone fails —
it tells a newcomer nothing. Always pair the value with its purpose:

| Too terse (meaningless) | Too wordy (a paragraph) | Right |
|---|---|---|
| `every 6h` | `Runs every 6 hours to clear stale rows, retry parked jobs and expire anything past the give-up horizon` | `every 6h · slow housekeeping` |
| `15` | `The concurrency cap is 15 jobs processed simultaneously` | `up to 15 jobs at once` |
| `only 4 apply` | `The classifier collapses to only 4 of the 7 categories on this path` | `only 4 of the 7 can happen here` |
| `copy-failed` | `copy-failed — gives up after 3 failed copies, retry 6h growing to 7 days` | `copy-failed · 3 tries` |

Rule of thumb: **one fact per label.** The second fact belongs on the edge,
in the legend, or in the written key.

- **Minimise crossings.** If two edges must cross, re-order the nodes first;
  only then reach for a connector stub.
- **Group with subgraphs** by *actor or phase*, not by convenience — subgraphs
  are lightweight swimlanes and carry real meaning.
- **Terminal states get a distinct shape** so the eye finds the exits.

## 3 · Semantics (keep the palette tiny)

Four meanings, max. More colours = less signal.

| Meaning | Use |
|---|---|
| Happy path / success | primary/green |
| Failure / terminal-bad | red |
| Waiting / retry / backoff | amber |
| Automatic (no human) | blue or dashed edge |

Shapes: `([rounded])` start/end · `[box]` action · `{diamond}` decision ·
`[(cylinder)]` datastore · `[/parallelogram/]` external system.

**Colour must be coordinated across every view in a set.** Green means the same
thing on view 1 and view 5, or it means nothing. Pick the four classes once,
reuse the identical `classDef` block in every diagram, and never let a colour
drift meaning between views.

### A legend is mandatory, not optional

**Ship a legend as its own first view** in any set of two or more diagrams —
label it `0 · Legend` so it sorts first. Colour is meaningless to a first-time
reader until something states the mapping, and a legend buried in prose gets
lost the moment the board is shared without the chat around it.

The legend covers both axes:

```
flowchart LR
  subgraph C["Colour"]
    L1["Green = finished, worked"]
    L2["Red = failed or stopped"]
    L3["Amber = waiting, retrying, or switched OFF"]
    L4["Blue = automatic, no human"]
  end
  subgraph S["Shape"]
    L5(["Rounded = start or end"])
    L6["Box = an action"]
    L7{"Diamond = a decision"}
    L8[("Cylinder = a state stored in the database")]
  end
```

Style each colour node with the class it names, so the legend *is* the swatch.

## 4 · Annotate what a reader cannot infer

The difference between a diagram and a *good* diagram is the small print:
cadences (`every 60s`), caps (`max 3 copies`), timeouts (`5m lease TTL`),
and who acts (`admin` vs `system`). Put these on the edge label or in a note.
Never invent them — copy them from the constants in the code.

## 5 · Self-check before rendering

1. Can a newcomer trace the happy path start→end without backtracking?
2. Is every decision node's outcome set complete *and* mutually exclusive?
3. Does every failure path end somewhere — retried, parked, or visible to a human?
4. Are there any unlabelled edges?
5. **Does every label pass the bare-value test** — no naked numbers, codes or
   jargon that mean nothing without the key?
6. **Is there a legend view, and is colour used identically across all views?**
7. Is any single view over ~20 nodes?
8. Do all arrows in a view sit at the same abstraction level?
9. Would the owner of this system say "yes, that's what it does" — or spot a lie?

## 6 · Rendering

**Mermaid** is the default source of truth — diffable, reviewable, portable.
Write it first, sanity-read it, then render.

- **FigJam** (`generate_diagram`): best for flowcharts the team will comment on.
  Quote all labels: `A["Text"]`, `-->|"Edge"|`. Default `LR`. Use one call per
  view, passing the same `fileKey` after the first so all views land on one board.
  Needs a `planKey` — get it from `whoami`.
- **Figma design file** (`use_figma`): only when the diagram needs to be
  presentation-grade or match a design system. Load the `figma-use` guidance first.
- **Markdown/artifact**: a ```mermaid fence renders natively — cheapest option
  when no one needs to edit it.

FigJam and Figma outputs need the Figma MCP server and Figma's official
skills (`figma-use` for `use_figma`, and the diagram tooling for
`generate_diagram`). Mermaid output needs neither.

### Mermaid gotchas

- Quote every label; parentheses/colons inside unquoted labels break the parse.
- Never use `end` as a node id (reserved) — use `done`/`finish`.
- No emojis, no literal `\n` — use `<br/>`.
- Keep `classDef` styling to the 4 semantic classes above.

## 7 · Deliver

Ship the diagram **plus** a short written key: one line per lane/phase, and a
note of anything deliberately out of scope. A diagram nobody can caption is a
diagram nobody trusts.
