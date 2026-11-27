# Git: worktrees

## What it is

A worktree lets one repository have several working directories checked out at different branches at once. This avoids stashing when you need to review or hotfix another branch. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git worktree add ../hotfix fix/urgent
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Each worktree shares the same object store, so disk use stays low, but the same branch cannot be checked out in two worktrees at once. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: worktrees is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
