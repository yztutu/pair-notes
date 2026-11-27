# Network: debugging with curl

## What it is

Curl shows exactly what an HTTP client receives, with -v for headers and timing flags for DNS, connect, TLS, and total time. It separates network problems from browser problems. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
curl -v https://example.com
curl -w '%{time_total}\n' -o /dev/null -s https://example.com
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Use --resolve to test a specific backend IP with the correct Host and SNI before DNS changes propagate. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: debugging with curl is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
