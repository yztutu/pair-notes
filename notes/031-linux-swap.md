# Linux: swap space

## What it is

Swap is disk space used as overflow memory when RAM is exhausted. It prevents the OOM killer on spikes but is far slower than RAM, so constant swapping means the machine is undersized. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
free -h
swapon --show
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Tune vm.swappiness down on latency-sensitive servers, but do not remove swap entirely unless you understand the OOM trade-off. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: swap space is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
