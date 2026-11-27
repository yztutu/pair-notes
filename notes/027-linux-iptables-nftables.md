# Linux: nftables firewall

## What it is

Nftables is the modern Linux packet filtering framework replacing iptables, with a single tool for IPv4, IPv6 and bridge traffic. Rules live in tables, chains, and sets. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
nft list ruleset
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Test new firewall rules with a scheduled rollback or a second session open, because a bad rule can cut your own access. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: nftables firewall is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
