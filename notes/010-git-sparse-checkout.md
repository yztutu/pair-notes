# Git: sparse checkout

## What it is

Sparse checkout limits the working tree to selected directories of a large repository. Combined with partial clone it makes monorepos practical on smaller machines. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git sparse-checkout set apps/web libs/ui
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Keep the sparse pattern list in version control or onboarding docs so new contributors get the same layout. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: sparse checkout is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
