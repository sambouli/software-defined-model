# `AGENTS.model.yaml` — Software-Defined Model, Format Specification v1

A repository (or any directory) declares **which model an agent should use when
working there** the same way it already declares *how the agent should behave*:
in a committed file discovered exactly like `AGENTS.md`.

`AGENTS.md` steers behavior. `AGENTS.model.yaml` steers the model itself:
provider, model, reasoning effort, and generation parameters.

This document is the harness-neutral format reference. Harness-specific
integration notes live in [`../harnesses/`](../harnesses/).

---

## 1. Discovery

Supporting harnesses discover `AGENTS.model.yaml` with the same rules they use
for `AGENTS.md`:

1. Find the **project root** by walking upward from the session working
   directory to the first directory containing a project-root marker
   (`.git`, or the harness's own markers). If none exists, the session
   directory is the root.
2. Collect `AGENTS.model.yaml` from **every directory on the root → cwd
   chain**, ordered broadest → most specific.
3. **Merge** the chain (rules in §5). The result is the *workspace hint* for
   the session.
4. Harnesses that re-read `AGENTS.md` when files change mid-session SHOULD
   re-resolve the hint the same way; changes apply to the *next* model
   request only. Session history is never rewritten.

A directory without the file simply contributes nothing. The file is never
required.

## 2. File format

UTF-8 YAML. Every key is optional. Unknown keys MUST be ignored with a
warning, never an error — this is the forward-compatibility contract.

```yaml
version: 1

# --- selection ---
provider: [openbrouter, opencode-go]   # scalar or ordered list; omitted = any routable provider
model:                                 # accept list, in preference order
  - deepseek-v4-pro                    #   exact string
  - deepseek-v4-*                      #   glob: * (any run), ? (one char)
  - /^(kimi-k3|glm-5\.3)$/             #   /regex/ literal
model_reject:                          # reject list — ALWAYS wins over accepts
  - "*-vision-*"
  - "openbrouter/kimi-k3"              # patterns also match full provider/model routes

# --- parameters ---
reasoning_effort: high                 # scalar, or map keyed by model patterns
# reasoning_effort:
#   default: medium
#   deepseek-v4-*: high
max_tokens: 32000                      # per-request output cap; harness clamps to model limits
temperature: 0.2

# --- per-harness deltas ---
harness:
  dsh:
    reasoning_effort: high
  claude-code:
    model: [claude-opus-*, claude-sonnet-*]
```

### 2.1 Keys

| Key | Type | Meaning |
|---|---|---|
| `version` | integer | Format version. `1` for this document. Reserved; harnesses warn on unknown versions but still parse. |
| `provider` | string or list of strings | Harness-registered provider routes, in preference order. Omitted = all providers the harness can currently route to. |
| `model` | string or list of patterns | Accept list for model ids, in preference order. Omitted = all models of the candidate providers. |
| `model_reject` | string or list of patterns | Reject list. Matches **always** remove a candidate, regardless of `model`. |
| `reasoning_effort` | string, or map of pattern → string | Reasoning effort id. Scalar applies to any picked model; map form matches patterns against the picked model (first match wins, `default` as fallback). Unsupported effort on the picked model: drop + warn, never block. |
| `max_tokens` | integer | Per-request output token cap. Harness clamps to the picked model's provider limit. |
| `temperature` | number | Sampling temperature. Harness clamps to the provider's accepted range. |
| `harness` | map of harness-id → delta | Per-harness overrides merged on top of the base for that harness only. Unknown harness ids are ignored. |

### 2.2 Patterns

Three forms, detected syntactically:

- **Exact** — any string without glob metacharacters (`*`, `?`) and not
  wrapped in `/…/`. Case-sensitive equality.
- **Glob** — contains `*` (any run of characters, including none) or `?`
  (exactly one character). No character classes, no `**` semantics.
- **Regex** — a string starting and ending with `/`; the inner text is a
  regular expression, anchored to the full candidate string. Harnesses use
  their platform's regex engine; repositories SHOULD stick to common syntax
  (`^ $ . * + ? [] () | \d \w`) for portability.

Patterns in `model` and `model_reject` are matched against **both** the bare
model id (`kimi-k3`) and the full route (`openbrouter/kimi-k3`). This allows
provider-scoped rules, e.g. rejecting a model on one provider only:

```yaml
model: [kimi-k3]
model_reject: ["openbrouter/kimi-k3"]   # any provider EXCEPT openbrouter
```

### 2.3 Harness ids

`harness:` keys are the harness's lowercase CLI/project name: `dsh`,
`claude-code`, `codex`, `aider`, `cursor`, … A harness reads
`base + harness.<its-own-id>` and ignores every other id, so repositories can
carry configuration for harnesses they don't use. New harnesses register
their id by adding a row to the support matrix in the top-level README.

## 3. Resolution

Given the merged hint and the harness's **live model catalog** (providers it
can currently route to, with their models):

1. **Candidate providers** — `provider` list order, restricted to routable
   providers; or all routable providers when `provider` is absent.
2. **Candidate models** — for each candidate provider, every catalog model
   matching **at least one** `model` pattern (or all models when `model` is
   absent) and matching **no** `model_reject` pattern.
3. **Pick** the first model in provider order, then `model` list order.
   (Exact matches SHOULD sort before glob/regex matches within the same list
   position; harnesses that can't distinguish MAY use catalog order.)
4. **Parameters** — resolve `reasoning_effort` (map form: first pattern
   matching the picked model, else `default`, else absent), clamp
   `max_tokens`/`temperature` to the picked model's limits.
5. **Empty result** (no candidate survives, catalog unavailable, listed
   providers unroutable) → **fail open**: keep the session's current
   selection, surface a warning naming the file and the failing key. Never
   error, never retry in a loop.

Resolution happens per session, at session start and whenever the hint files
change. It is deterministic given the same catalog.

## 4. Precedence

Highest wins:

1. **Explicit per-session user selection** (the harness's own model picker)
2. **Workspace hint** (this file, merged root → cwd)
3. **Harness/agent-preset default**
4. **Harness global default**

Consequences:

- The hint applies only while the user has not explicitly chosen a model for
  the session. After a manual pick, provider/model from the hint stop
  re-applying for that session; parameters (`max_tokens`, `temperature`,
  effort) MAY still refresh.
- The hint MUST NOT be persisted into the harness's global/user-level default
  model setting. It is resolved per session, at apply time.
- Harnesses SHOULD surface the applied hint (and its source file) in their
  UI, and offer a way back to the hinted selection after a manual override.

## 5. Merge rules

Two merge layers compose, in order: the **directory chain** (root → cwd),
then the **harness delta** (`harness.<id>` on top of the base). Both use the
same per-key rules; deeper/closer scopes win:

| Key | Rule | Rationale |
|---|---|---|
| `provider`, `model` | **replace** | A specific scope narrowing the model set must not inherit ten broad parent entries. |
| `model_reject` | **union** | Rejects only ever tighten. A subdirectory (or a harness delta) can never silently undo a parent scope's blacklist. |
| `reasoning_effort` (scalar) | replace | — |
| `reasoning_effort` (map) | replace wholesale | Map form is a coherent policy; merging pattern maps is unintelligible. |
| `max_tokens`, `temperature` | replace | — |
| `harness` | per-id recursive merge | Each harness id merges independently. |

## 6. Security model

- **The file is machine-parsed, never rendered into the model prompt.**
  Prompt content is untrusted; model routing must not be steerable by prompt
  injection. (A harness MAY add a one-line informational note to its
  workspace context stating that a hint file is present.)
- **No credentials, no endpoints.** The format has no `api_key`, `base_url`,
  or header fields, and none will be added: a repository must never be able
  to redirect an agent's traffic. Provider routes are referenced by the
  harness's own registered ids only.
- **Validation against the live catalog.** A hint can only select from what
  the harness could already route to; it cannot conjure providers or models.
- **Visible application.** A hint-driven provider/model change SHOULD be
  surfaced like a user-driven one (indicator, notice, or log).
- **Union-reject invariant.** Because reject lists only grow down the
  directory chain, a top-level policy ("never route this monorepo's code to
  `*-experimental-*`") holds everywhere below it.

## 7. Scope exclusions (v1)

- `context_window` — a provider-owned capability, not a request knob. A repo
  cannot enlarge a model's context by declaration; overflow handling stays
  with the harness.
- API keys, endpoints, headers — see §6.
- Local/personal overlay files (e.g. `AGENTS.model.local.yaml`) — out of v1.
  Personal overrides are served by per-session selection and global defaults.
  A future version may add overlay candidates without breaking this format.
- Model-invoked switching (a tool the model calls to change its own model)
  and gateway-side content routing — possible harness extensions, not part of
  this format.

## 8. Examples

Cheapest acceptable DeepSeek, never anything experimental:

```yaml
version: 1
model: [deepseek-v4-*]
model_reject: ["*-exp*", "/preview/"]
reasoning_effort: medium
```

Monorepo root pins a strong model; `docs/` relaxes to anything fast:

```yaml
# AGENTS.model.yaml (repo root)
version: 1
provider: [openbrouter, opencode-go]
model: [deepseek-v4-pro, kimi-k3]
model_reject: ["*-vision-*"]
```

```yaml
# docs/AGENTS.model.yaml
version: 1
model: ["*-flash*", "*-lite*"]     # replaces root accept list
max_tokens: 8000
# root's model_reject still applies (union)
```

Same repo, different harnesses:

```yaml
version: 1
model: [deepseek-v4-pro, deepseek-v4-*]
harness:
  claude-code:
    model: [claude-opus-*, claude-sonnet-*]
  aider:
    max_tokens: 16000
```
