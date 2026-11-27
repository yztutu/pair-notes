# Git: Large File Storage

## What it is

Git LFS replaces large binaries with small pointer files in the repo and stores the real content on a separate server. This keeps clones fast for code while still versioning assets. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git lfs track '*.psd'
git add .gitattributes
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Everyone on the team needs LFS installed before cloning, otherwise they will commit pointer files or huge binaries by mistake. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: Large File Storage is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
