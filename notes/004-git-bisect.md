# Git: bisect for regressions

## What it is

Bisect performs a binary search through history to find the commit that introduced a bug. You mark a known good and a known bad commit and Git checks out the midpoint each time. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git bisect start
git bisect bad HEAD
git bisect good v1.2
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Automate bisect with git bisect run and a test script so the search is repeatable and not based on manual judgement. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: bisect for regressions is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
