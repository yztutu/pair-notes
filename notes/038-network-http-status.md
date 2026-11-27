# Network: HTTP status codes

## What it is

Status classes carry meaning: 2xx success, 3xx redirect, 4xx client fault, 5xx server fault. Reading the exact code, especially 401 vs 403 and 502 vs 504, narrows debugging fast. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
curl -I https://example.com
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

A 502 means the proxy got a bad response from upstream; a 504 means it timed out waiting, which points at a slow or hung backend. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: HTTP status codes is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
