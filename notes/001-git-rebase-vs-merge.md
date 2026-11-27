# Git: rebase vs merge

## What it is

Rebase replays your commits on top of another branch, giving a linear history, while merge creates a merge commit that preserves the true branching history. Teams often rebase local work before pushing and merge shared branches. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git rebase main
git merge feature/login
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Never rebase commits that other people have already pulled, because rewriting shared history forces everyone else to recover their local copies. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: rebase vs merge is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
