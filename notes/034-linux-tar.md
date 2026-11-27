# Linux: tar archives

## What it is

Tar bundles files into an archive and is usually paired with gzip or zstd compression. Flags -c create, -x extract, -t list, -f file are the core vocabulary. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
tar -czf backup.tar.gz /srv/data
tar -tzf backup.tar.gz
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Always list an archive before extracting it in a sensitive directory; tarballs can contain absolute paths or ../ entries in malicious cases. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: tar archives is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
