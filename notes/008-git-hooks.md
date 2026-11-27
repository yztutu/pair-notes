# Git: client hooks

## What it is

Hooks are scripts Git runs at points such as pre-commit and commit-msg. They can lint code or enforce message formats locally before anything reaches the server. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
# .git/hooks/pre-commit
npm run lint
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Hooks in .git/hooks are not versioned; share them by keeping scripts in the repo and pointing core.hooksPath at that directory. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: client hooks is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
