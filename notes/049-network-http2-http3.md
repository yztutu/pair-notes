# Network: HTTP/2 and HTTP/3 basics

## What it is

HTTP/2 multiplexes many streams over a single TCP connection with header compression, replacing HTTP/1.1's one-request-at-a-time behaviour. HTTP/3 moves the same model onto QUIC over UDP, removing TCP head-of-line blocking and folding the TLS 1.3 handshake into the transport handshake. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
# check which protocol version a site negotiates
curl -sI -w '%{http_version}\n' -o /dev/null https://example.com
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Assuming HTTP/3 is broken when the network is really blocking UDP: many office and hotel networks drop or throttle UDP/443, and clients silently fall back to TCP. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Network: HTTP/2 and HTTP/3 basics is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
