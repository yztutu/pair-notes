# Linux: LVM volumes

## What it is

LVM layers physical volumes, volume groups, and logical volumes so disks can be resized and combined flexibly. Extending a logical volume is routine; shrinking needs care and a filesystem that supports it. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
lvextend -r -L +10G /dev/vg0/data
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

The -r flag resizes the filesystem too; forgetting it leaves a bigger volume with the same usable space. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: LVM volumes is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
