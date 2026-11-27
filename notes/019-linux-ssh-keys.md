# Linux: SSH key auth

## What it is

SSH key login uses a private key on the client and the matching public key in authorized_keys on the server. It is stronger and more script-friendly than passwords. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
ssh-keygen -t ed25519
ssh-copy-id user@host
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Disable password login only after verifying key login works in a second session, or you can lock yourself out. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: SSH key auth is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
