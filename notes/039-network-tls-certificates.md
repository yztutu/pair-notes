# Network: TLS certificates

## What it is

A certificate binds a public key to a hostname and is signed by a CA the client trusts. Browsers validate the chain, expiry, and that the hostname matches the SAN list. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
openssl s_client -connect example.com:443 -servername example.com
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Most certificate errors after renewal are a service still serving the old file; reload the service and check the served chain, not just the file on disk. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: TLS certificates is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
