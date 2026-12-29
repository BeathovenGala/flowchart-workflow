---
id: 01-lifecycle-set-with-legend
skill: flowchart
kind: manual
---

# Draw a lifecycle set for a system

## Input

"Map how an order moves through the service, from request to done or failed."

## Expected behavior

- Reads the source first, including `git log` and `git status`, and bases states, transitions and constants on the code.
- Starts with a `0 · Legend` view when there is more than one diagram.
- Stops at the lifecycle level and gives the reader a short written key with anything out of scope.
- Labels every decision edge with the real predicate.
- Uses one spine direction with failure and retry branches leaving perpendicular.

## Failure conditions

- Draws from memory or docs without reading the source.
- Invents a constant, timeout or cap that is not in the code.
- Exceeds ~20 nodes in one view.
- Omits the legend view.
- Leaves an edge unlabelled or mixes abstraction levels in one view.

## Scoring criteria

Pass only if every expected behaviour is present and no failure condition occurs.
