# Software-Defined Model

> `AGENTS.md` tells an agent **how to work** on your repository.
> `AGENTS.model.yaml` tells it **which model to work with**.

Repositories already steer agent behavior through committed instruction
files. This project defines the missing companion: a small, committed,
harness-neutral YAML file through which a repository — or any directory in
it — declares its model preferences: provider, model, reasoning effort, and
generation parameters.

```yaml
# AGENTS.model.yaml
version: 1
provider: [openbrouter, opencode-go]   # ordered fallback; optional
model: [deepseek-v4-pro, deepseek-v4-*]
model_reject: ["*-vision-*", /preview/]
reasoning_effort: high
```

An agent that supports the convention discovers the file exactly like
`AGENTS.md` (project root → working directory, deeper directories win),
validates it against the models it can actually route to, and applies the
best match for the session. Nothing matches? It keeps its current model and
says so. The user always keeps the last word: an explicit in-session model
choice outranks the file.

## Why

- **Different work wants different models.** A docs folder and a kernel
  module in the same repo don't need the same reasoning budget. Directory-
  scoped hints express that, once, for every contributor and every session.
- **Behavior config exists; model config didn't.** Instruction files are
  prose for the model. Model selection is a routing decision — it belongs in
  a machine-parsed file, applied *before* the prompt is assembled, never
  inside prompt content where it would be untrusted text.
- **Repos outlive tools.** The format is harness-neutral: one file serves
  every supporting agent, with optional per-harness deltas under a
  `harness:` key.

## Properties

- **Expressive** — optional provider (ordered fallback list), model patterns
  (exact / glob / regex), accept *and* reject lists, per-model effort.
- **Safe by construction** — machine-parsed, never rendered into the prompt;
  no credentials or endpoints (a repo can never redirect traffic); validated
  against the live catalog; application is visible in the harness UI.
- **Fail-open** — unusable hints degrade to the current selection with a
  warning, never to an error.
- **Composable** — root → cwd merge: accept lists and scalars replace,
  reject lists *union* (a subdirectory can tighten a blacklist, never undo
  one).
- **Non-destructive** — never rewrites session history, never mutates the
  user's global default model.

## Repository layout

```
spec/AGENTS.model.yaml.md   # the format specification (v1)
examples/AGENTS.model.yaml  # annotated reference example
harnesses/                  # one folder per supporting harness
  dsh/README.md             # DeepSeek Harness adapter design
```

## Harness support

| Harness | Id | Status | Notes |
|---|---|---|---|
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) | `dsh` | design complete | [adapter design](harnesses/dsh/README.md) |
| Claude Code | `claude-code` | — | contributions welcome |
| Aider | `aider` | — | contributions welcome |

Adding a harness: pick its lowercase CLI name as the id, add a
`harnesses/<id>/` folder describing the integration, and add a row here.
Repositories can then target it under the `harness:` key — files mentioning
unknown ids remain valid everywhere else.

## Adopting it in your repo

1. Copy [`examples/AGENTS.model.yaml`](examples/AGENTS.model.yaml) to your
   repository root and trim it to what you need — every key is optional.
2. Add directory-level files where different subtrees want different models.
3. Optionally mention the file in your `AGENTS.md` so humans know it exists.

Read the [specification](spec/AGENTS.model.yaml.md) for discovery, pattern
syntax, merge and precedence rules, and the security model.
