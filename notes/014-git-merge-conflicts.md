# Git: resolving merge conflicts

## What it is

A conflict means both sides changed the same region and Git cannot decide. The file contains markers showing HEAD and incoming versions; you edit, stage, and continue the merge. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git status
git add fixed-file
git merge --continue
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Tools like git mergetool help, but reading the surrounding code and running tests after resolving matters more than the tool. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: resolving merge conflicts is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
