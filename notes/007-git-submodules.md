# Git: submodules

## What it is

Submodules pin another repository at a specific commit inside your project. Cloning with --recurse-submodules fetches them, and updates are explicit commits in the parent repo. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git submodule update --init --recursive
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Submodules are a common source of detached HEAD confusion; always commit the updated submodule pointer in the parent repo. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: submodules is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
