# Git: fetch vs pull

## What it is

Fetch downloads new objects and updates remote-tracking branches without touching your working tree. Pull is fetch plus merge or rebase, so fetch is the safe inspection step. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git fetch origin
git diff HEAD origin/main
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

When a pull surprises you, it is usually the merge step, not the fetch; fetch first when you want to review before integrating. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: fetch vs pull is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
