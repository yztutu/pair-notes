# Linux: apt and dnf

## What it is

Debian systems use apt on top of dpkg, while Fedora and RHEL use dnf on top of rpm. Both resolve dependencies from configured repositories and verify package signatures. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
apt update && apt upgrade
dnf check-update
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Mixing third-party repositories built for another release is a common way to break dependency resolution permanently. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: apt and dnf is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
