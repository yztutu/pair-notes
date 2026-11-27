# Network: MTU and fragmentation

## What it is

The MTU is the largest packet a link carries without fragmentation; tunnels add headers and shrink the effective MTU. Symptoms of MTU trouble are connections that load small pages but stall on large transfers. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
ping -M do -s 1472 host
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Path MTU discovery fails when ICMP is blocked, which is why overly strict firewalls cause this hard-to-see failure. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: MTU and fragmentation is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
