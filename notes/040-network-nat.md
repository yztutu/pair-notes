# Network: NAT explained

## What it is

Network Address Translation rewrites private addresses to a public one so many devices share a single public IP. Port forwarding is the inbound counterpart, mapping a public port to an internal host. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
# router: forward 8443 -> 192.168.1.10:443
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Double NAT, common with ISP plus home routers, breaks port forwarding until one layer is put in bridge or AP mode. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: NAT explained is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
