# Linux: disk usage du and df

## What it is

Df reports free space per filesystem while du estimates space used by directories. Comparing them reveals deleted-but-open files or a full mount you were not looking at. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
df -h
du -sh /* 2>/dev/null | sort -h
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

If df shows full but du totals less, a process is likely holding a deleted large file open; restart that process to release it. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: disk usage du and df is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
