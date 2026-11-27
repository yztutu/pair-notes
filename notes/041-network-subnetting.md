# Network: subnetting and CIDR

## What it is

CIDR notation like /24 describes how many bits are network versus host. A /24 leaves 256 addresses, minus network and broadcast in classic IPv4 use. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
ip addr
ip route
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Overlapping subnets on a VPN and a local LAN cause mysterious routing; renumber one side rather than adding fragile route hacks. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: subnetting and CIDR is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
