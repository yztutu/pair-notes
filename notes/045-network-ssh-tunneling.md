# Network: SSH tunneling

## What it is

SSH can forward local ports, remote ports, or act as a SOCKS proxy with -D. It is a quick encrypted path to internal services without exposing them publicly. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
ssh -L 8080:localhost:80 server
ssh -D 1080 server
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Bind local forwards to 127.0.0.1 unless you intend to share them; a forward bound to 0.0.0.0 is open to your whole network. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: SSH tunneling is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
