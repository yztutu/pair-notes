# Linux: cron scheduling

## What it is

Cron runs commands on a five-field schedule of minute, hour, day of month, month, and weekday. Each user has a crontab, and system jobs live in /etc/cron.d. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
crontab -e
# 30 3 * * * /usr/local/bin/backup.sh
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Cron has a minimal environment and a different PATH than your shell, so use absolute paths in scheduled scripts. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: cron scheduling is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
