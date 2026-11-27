# Git: stash workflow

## What it is

Stash shelves uncommitted changes so you can switch branches with a clean tree, then restores them later. Each stash entry is a stack item you can list, apply, or drop. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git stash push -m wip
git stash pop
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Use apply instead of pop when you want to keep the stash entry as a safety net until the restored work is verified. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: stash workflow is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
