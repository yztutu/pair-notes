# Linux: redirection and pipes

## What it is

The shell connects programs with pipes and redirects stdout and stderr independently. Understanding 2>&1 ordering explains most confusing log-capture results. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
cmd > out.log 2>&1
cmd 2>/dev/null | less
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Redirect stderr before stdout in the wrong order and errors still go to the terminal; order on the command line matters. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: redirection and pipes is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
