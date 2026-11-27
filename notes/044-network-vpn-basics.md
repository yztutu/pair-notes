# Network: VPN tunnels

## What it is

A VPN encrypts traffic between endpoints and routes selected subnets through the tunnel. Split tunneling sends only some traffic through, which is faster but changes what is protected. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
wg show
ip route get 8.8.8.8
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Always verify the actual exit IP and DNS path after connecting; a tunnel can be up while DNS still leaks to the local resolver. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: VPN tunnels is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
