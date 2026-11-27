# Linux: sed and awk

## What it is

Sed edits text streams line by line, while awk processes structured fields and is better for columns and reports. Both shine in one-off log and CSV tasks. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
awk '{print $1}' access.log | sort | uniq -c | sort -nr
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

For anything you will run twice, a small Python script is usually clearer and safer than a long sed expression. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: sed and awk is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
