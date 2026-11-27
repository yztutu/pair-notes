# Network: latency vs bandwidth

## What it is

Bandwidth is how much data per second a link can carry; latency is how long one packet takes. A high-bandwidth satellite link can still feel slow because every request waits on latency. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
ping -c 5 host
mtr host
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

For interactive use such as SSH and gaming, latency and jitter matter more than headline download speed. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: latency vs bandwidth is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
