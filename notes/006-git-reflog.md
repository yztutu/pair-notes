# Git: reflog recovery

## What it is

The reflog records every move of HEAD, including resets and rebases, for a limited time. It is the main way to recover commits that look lost after a bad reset. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git reflog
git reset --hard HEAD@{2}
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Reflog entries expire, usually after 90 days, and unreachable objects can be garbage collected, so recover sooner rather than later. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: reflog recovery is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
