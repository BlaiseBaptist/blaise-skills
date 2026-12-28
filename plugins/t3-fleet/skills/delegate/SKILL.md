---
name: delegate
description: Our defaults for `delegate_task`, native subagents and Claude cloud sessions. Use before starting any of them.
---

- Always use the newest version of a model. Check the available models, not memory.
- Use a cheaper model (Luna, Haiku, Sonnet, Terra) when it does the job as well,
  at `medium` or below; past that, use Opus or Sol at `medium`.
- Always set effort: `medium` by default, `low` for simple work, `high` only if
  needed, `xhigh` rarely, never `max`. Use standard speed, not fast. This
  overrides T3 examples.
- Fields: Claude `Agent` takes `effort`. `delegate_task` takes `target.options`:
  `effort` for Claude (plus `fastMode: false` if the model lists it),
  `reasoningEffort` and `serviceTier: "default"` for Codex.
- Do trivial work directly. Otherwise plan and verify it yourself, and delegate
  bounded tasks.
- Have delegates read large files, logs and diffs and return short summaries,
  including anything unsafe or uncertain.
