# Network: how DNS resolution works

## What it is

A resolver asks root, TLD, then authoritative servers, caching answers for the TTL. Most 'site down' reports that affect one user are local DNS cache or resolver issues. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
dig example.com
dig @1.1.1.1 example.com
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Lower a record's TTL a day before a planned migration so the old answer expires quickly when you switch. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: how DNS resolution works is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
