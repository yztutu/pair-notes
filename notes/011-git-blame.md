# Git: blame and annotate

## What it is

Blame shows, for each line, the last commit and author that changed it. It answers when and why a line appeared when combined with git log -p for that commit. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git blame -L 20,40 src/app.py
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Use blame to find context, not to assign fault; the author of the last edit may only have reformatted the file. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: blame and annotate is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
