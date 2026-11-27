# Linux: users and groups

## What it is

Local accounts are defined in /etc/passwd and groups in /etc/group, with password hashes in /etc/shadow. Service accounts should have nologin shells and no password. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
id user
getent passwd user
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Grant sudo by group membership and keep the sudoers file edited only through visudo so a syntax error cannot lock out admin access. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: users and groups is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
