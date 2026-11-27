# Network: forward and reverse proxies

## What it is

A forward proxy acts for clients reaching out, a reverse proxy acts for servers receiving requests. Reverse proxies commonly terminate TLS, cache, and load-balance backends. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
# nginx reverse proxy
proxy_pass http://127.0.0.1:3000;
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Put the real client IP in X-Forwarded-For at the proxy and make sure the backend only trusts that header from the proxy itself. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: forward and reverse proxies is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
