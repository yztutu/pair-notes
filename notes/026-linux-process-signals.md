# Linux: process signals

## What it is

Signals are asynchronous notifications to processes; SIGTERM asks politely, SIGKILL forces termination and cannot be caught. Init systems escalate from TERM to KILL after a timeout. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
kill -TERM 1234
ps aux | grep app
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Never start debugging with kill -9; you lose the chance for the process to flush data and write a useful log line. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: process signals is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
