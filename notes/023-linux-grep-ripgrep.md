# Linux: searching text with grep and ripgrep

## What it is

Grep searches file contents by pattern, while ripgrep is a faster modern alternative that respects .gitignore by default. Both support recursive search and context lines. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
rg -n 'TODO' src/
grep -R 'error' /var/log
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Quote patterns so the shell does not expand characters like * before the search tool sees them. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: searching text with grep and ripgrep is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
