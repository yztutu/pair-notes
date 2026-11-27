# Network: TCP three-way handshake

## What it is

TCP opens with SYN, SYN-ACK, ACK, establishing sequence numbers and state on both ends before data flows. Packet captures showing repeated SYNs with no reply point to a firewall or a dead listener. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
tcpdump -i any 'tcp[tcpflags] & tcp-syn != 0'
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Connection timeouts and connection refusals are different signals: timeout suggests filtering, refusal means the host answered but nothing listens. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: TCP three-way handshake is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
