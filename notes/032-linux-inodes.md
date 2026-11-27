# Linux: inodes

## What it is

Every file uses an inode, and a filesystem can run out of inodes while still having free bytes, usually from millions of tiny files. Df -i shows inode use. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
df -i
find /var -xdev -type d | head
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Log and cache directories are typical inode hogs; deleting files, not resizing the disk, is the fix. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: inodes is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
