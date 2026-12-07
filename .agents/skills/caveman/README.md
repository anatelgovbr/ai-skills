# caveman

> Local adaptation by Anatel: commands describe the bundled skill, and plugin setup refers to the upstream project.

Talk like smart caveman. Same brain, fewer tokens.

## What it does

Makes the model answer first and cut the ceremony: no greeting, hedging,
filler, recap, or closer. Articles drop when the sentence still reads in one
pass. Code, commands, paths, numbers, and exact error strings never change.
Mode persists until stopped.

Caveman drops to normal prose for security warnings,
irreversible-action confirmations, step sequences a fragment could scramble,
and a user who repeats a question. Resumes after the clear part.

## How to invoke

```
/caveman              # activate concise replies
/caveman status       # show current mode without changing it
stop caveman          # back to normal prose
```

The upstream Claude Code and OpenCode plugins read stored mode state. Without
a mode hook, use the conversation state and mark it `(not tracked by this host)`.

With the upstream Claude Code plugin, start sessions with normal prose by setting
`{"defaultMode":"manual"}` in `.caveman.json` for one project or
`~/.config/caveman/config.json` for your user. You can also set
`CAVEMAN_DEFAULT_MODE=manual`. Then `/caveman` activates the voice. Stop persists across compaction and resume. A fresh session starts off again. This startup policy is Claude Code-only:
OpenCode keeps its caveman default because the installer also supplies static
activation rules.

## Example output

Question: "Why does my React component re-render?"

Normal prose:
> Your component re-renders because you create a new object reference each render. Wrapping it in `useMemo` will fix the issue.

caveman:
> New object ref each render, so React re-renders. Wrap the prop in `useMemo`.

## See also

- [`SKILL.md`](./SKILL.md): full LLM-facing instructions
- [Upstream Caveman project](https://github.com/JuliusBrussee/caveman/tree/c1b12c1771c2314a7f2ea0ec7d503f50e323f6c4): installation and benchmarks
