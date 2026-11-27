# Linux: systemd units

## What it is

A systemd unit file describes how a service starts, restarts, and orders itself against other units. systemctl enable creates the symlink that makes it start at boot. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
systemctl status nginx
journalctl -u nginx -f
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

After editing a unit file you must run systemctl daemon-reload before restarting, or systemd keeps using the old definition. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: systemd units is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
