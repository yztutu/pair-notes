# Git: cleaning untracked files

## What it is

Git clean removes untracked files and directories, which is useful for resetting build output. A dry run with -n lists exactly what would be deleted first. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git clean -nd
git clean -fd
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Clean is irreversible for untracked files, so never run it blindly in a directory that may contain uncommitted work. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: cleaning untracked files is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
