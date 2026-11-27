# Network: IPv6 basics

## What it is

IPv6 uses 128-bit addresses, SLAAC for automatic configuration, and no NAT in the usual design. Dual-stack hosts prefer IPv6 when it works, which can make a broken v6 path look like a general outage. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
ping -6 host
curl -6 https://example.com
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

If a service is slow only for some users, test v6 separately; Happy Eyeballs fallbacks hide, but do not fix, broken IPv6. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: IPv6 basics is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
