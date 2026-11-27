# Linux: journalctl

## What it is

Journalctl queries the systemd journal, the central log store on most modern distributions. You can filter by unit, boot, time range, or priority. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
journalctl --since '1 hour ago' -p err
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Disk use is capped by configuration; on small servers check journal size with journalctl --disk-usage before blaming logs for a full disk. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: journalctl is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
