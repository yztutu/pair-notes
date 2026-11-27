# Git: cherry-pick

## What it is

Cherry-pick applies a single commit from one branch onto another without merging the whole branch. It is handy for backporting a bug fix to a release branch. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git cherry-pick a1b2c3d
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Cherry-picking the same change repeatedly can create duplicate commits that confuse later merges, so record why each pick was made. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: cherry-pick is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
