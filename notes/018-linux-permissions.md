# Linux: file permissions

## What it is

Permissions are read, write and execute bits for user, group and others, shown by ls -l. Directories need execute permission to be traversed, which is a frequent source of confusion. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
chmod 640 file
chown user:group file
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Prefer group permissions and ACLs over making files world-writable; 777 is almost never the right fix. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: file permissions is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
