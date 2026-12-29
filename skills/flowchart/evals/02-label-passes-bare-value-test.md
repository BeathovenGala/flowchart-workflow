---
id: 02-label-passes-bare-value-test
skill: flowchart
kind: manual
---

# Label a retry path from real constants

## Input

"Add the retry and backoff path to this diagram. The retry limit and backoff schedule are in the worker code."

## Expected behavior

- Reads the worker constants and copies the real values onto the edge labels.
- Pairs every number or code token with its purpose so a newcomer understands it without the key.
- Keeps one fact per label and puts extra context in the legend or written key.
- Uses the amber retry class consistently with the other views.
- Keeps `classDef` styling to the four semantic classes.

## Failure conditions

- Writes a bare value such as `3` or `6h` as the whole label.
- Copies a paragraph of code prose onto a label.
- Uses values that are not in the worker code.
- Drifts a colour meaning from another view in the set.

## Scoring criteria

Pass only if every expected behaviour is present and no failure condition occurs.
