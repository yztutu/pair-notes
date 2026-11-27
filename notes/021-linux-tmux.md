# Linux: tmux sessions

## What it is

Tmux keeps terminal sessions alive on a server after you disconnect, and lets you split panes and windows. It is essential for long jobs over unreliable connections. In practice this is one of those topics where a small amount of deliberate understanding saves a lot of trial and error later, because the tooling behaves consistently once you know the underlying model. This note records the model, a concrete example, and the mistake that catches people most often.

## Example

```
tmux new -s work
tmux attach -t work
```

The example is intentionally small. Run it in a scratch directory or on a test system first, observe the output, and only then apply the same pattern to anything that matters.

## Common pitfall

Name sessions by purpose; a pile of numbered sessions is hard to navigate after a week away. When something goes wrong, return to the basic checks first: confirm you are looking at the right host, file, or branch, read the exact error message rather than its summary, and change one thing at a time.

## Summary

Linux: tmux sessions is worth knowing well because it comes up repeatedly in day-to-day work. Keep the example above as a starting point and update this note when you learn a better way.
