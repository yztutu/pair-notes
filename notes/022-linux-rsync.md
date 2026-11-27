# Linux: rsync basics

## What it is

Rsync copies files efficiently by transferring only changed blocks and can preserve permissions, times and symlinks with -a. The trailing slash on a source directory changes whether the directory itself is copied. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
rsync -av src/ dest/
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Always do a --dry-run first when the destination matters; a misplaced slash or path has deleted real data for many people. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: rsync basics is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
