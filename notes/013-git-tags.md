# Git: annotated tags

## What it is

Annotated tags store a message, tagger and date as a Git object, unlike lightweight tags which are just pointers. Releases should use annotated tags so the release note travels with the tag. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
git tag -a v1.3.0 -m 'Release 1.3.0'
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Push tags explicitly with git push origin v1.3.0 or --tags; a normal push does not send new tags by default. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Git: annotated tags is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
