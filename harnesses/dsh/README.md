# DSH adapter for `AGENTS.model.yaml`

Harness id: **`dsh`**
Status: **design complete, not yet implemented**

This document is the implementation-ready design for supporting
[`AGENTS.model.yaml`](../../spec/AGENTS.model.yaml.md) in the
[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH).
It was written against the installed `0.1.5-rc.2` package surface; verify
type names against the source tree when implementing.

---

## 1. Why the harness, not the gateway

DSH deployments route through provider adapters (`openbrouter`,
`opencode-go`, local providers, …). A gateway like openbrouter only ever sees
a fully-formed request whose `provider`/`model` are already fixed, and many
sessions bypass it entirely. The agent layer is the only place that sees both
workspace files and routing configuration, and it already owns the two seams
this feature needs:

- **Discovery** — `@deepseek-ai/dsh-agent-instructions` walks project-root →
  cwd for `AGENTS.md`/`CLAUDE.md`, dedups per directory, byte-budgets, tracks
  fs versions, and re-probes nested/changed files on fs tool touches
  (`probeScopeInstruction` / `readScopeInstruction`). Candidate filenames are
  configuration (`instructionFileCandidates`).
- **Selection** — `ModelSelection {provider, model, reasoningEffort?}`
  (`@deepseek-ai/dsh-agent`); `ModelSelectionRef` + `installModelSelection`
  applies a selection at next-step prompt assembly and appends a durable
  user-role notice on provider/model changes (effort-only changes apply
  silently). `dsh-api-session-controller` provides validated, session-scoped
  `selectModel()` and a `ModelCatalog` with `routableProviders`.

The adapter is therefore a new consumer of these two seams. No gateway
changes.

## 2. New package: `@deepseek-ai/dsh-agent-model-hints`

Suggested location: `packages/context/agent-model-hints`, mirroring the
structure of `dsh-agent-instructions`.

### 2.1 Discovery

Reuse the exported discovery machinery of `dsh-agent-instructions`
(`discoverBaselineInstructionFiles`, `loadBaselineInstructions`,
`findProjectRoot`, `ancestorChain`) with:

```ts
instructionFileCandidates: ["AGENTS.model.yaml"]
```

Output: ordered root → cwd list of `(scopeDir, content)`. Plug into the same
dynamic reconciliation path so mid-session edits and newly touched nested
directories re-probe the hint exactly like instruction files.

### 2.2 Parse & validate

- `js-yaml` (already a dsh dependency) → plain object.
- Schemastery schema for the v1 keys (`version`, `provider`, `model`,
  `model_reject`, `reasoning_effort`, `max_tokens`, `temperature`,
  `harness`). Unknown keys → warning surfaced to the session inbox, never an
  error.
- Pattern compilation: exact / glob (`*`, `?`) / `/regex/` per the spec;
  compile once per file version, cache by fs version token.

### 2.3 Merge

Per the spec's merge table, across the directory chain and then the
`harness.dsh` delta:

- `provider`, `model`, scalars, `reasoning_effort` maps → replace
- `model_reject` → union
- `harness` → per-id recursive merge (only `dsh` is read)

### 2.4 Resolution against the catalog

Service `agentModelHints` on the session/agent context:

1. Read the session `ModelCatalog` (`routableProviders`, per-provider model
   lists, per-model reasoning efforts).
2. Candidate providers: hint order ∩ routable (or all routable).
3. Candidate models: match `model` accepts, remove `model_reject` matches
   (patterns tested against both `model` and `provider/model` forms).
4. Pick first in provider order → accept-list order (exact before glob/regex
   at equal list position).
5. Resolve `reasoning_effort` (map: first matching pattern, else `default`);
   drop + warn if the picked model exposes no such effort.
6. Clamp `max_tokens` to the model's provider cap; clamp `temperature` to
   the adapter's accepted range.
7. Empty candidate set or unavailable catalog → keep current selection,
   warning notice naming file + key, retry on next reconciliation.

### 2.5 Application

- If the session's `ModelSelectionRef.current` has **not** been user-set this
  session → write the resolved provider/model/effort into `current`.
  `installModelSelection` then produces the existing durable notice on
  provider/model changes and applies effort-only changes silently.
- `max_tokens`/`temperature` feed `GenerateOptions` at the same
  prompt-assembly coupling point `installModelSelection` uses, so a
  concurrent switch can't split the surfaces.
- **User-override tracking**: a `selectModel` call after hint application
  marks provider/model as user-owned until session end/fork; params keep
  refreshing.

### 2.6 Precedence

session `selectModel` > workspace hint (merged) > agent-preset default >
`agent-default-model`. The hint never writes to the user's global
`agent-default-model` setting.

## 3. Companion changes

### `dsh-agent-instructions` (small)

When a hint file is present in the chain, render one informational line into
workspace context — e.g. *"This workspace declares model preferences in
AGENTS.model.yaml; the harness applies them automatically."* The YAML itself
is never rendered into the prompt.

### `dsh-api-session-controller` / GUI

- Extend the model-selection projection with
  `hinted?: { selection: ModelSelection; source: string }` (source = display
  path of the deepest contributing file).
- Model indicator shows e.g. `kimi-k3 · from AGENTS.model.yaml`; after a
  manual override, offer revert-to-hint.
- `selectModel` signature unchanged.

## 4. Configuration

Plugin config sketch:

```yaml
agent-model-hints:
  enabled: true
  fileCandidates: ["AGENTS.model.yaml"]   # overridable, like instructions
  applyParams: true                        # max_tokens/temperature from hints
```

## 5. Edge cases

- **Untrusted repo**: file never enters the prompt; selection validated
  against the live catalog; first application is a visible, recorded model
  change via the existing notice path.
- **Unavailable provider/model/effort** → fail-open + warning; no crash, no
  retry loop.
- **Mid-session edits / nested hints** → re-probe on fs touches; next-step
  application only; history never rewritten.
- **Fork/resume**: resolved selection inherits via the existing fork path;
  the hint re-resolves from current files on resume (drift surfaces as a
  normal model-change notice).
- **Worktrees/submodules**: existing project-root markers (`.git` file or
  dir) define the chain root.
- **Catalog unavailable at resolution time** → keep current selection, retry
  on next reconciliation.

## 6. Tests

- **Unit**: YAML parse/merge (replace-accepts, union-rejects, harness-delta
  merge); pattern matcher (exact/glob/regex, provider-scoped routes);
  resolution ordering; clamping; effort-map fallback; unknown-key warnings.
- **Integration**: session at repo root picks up root hint; nested dir gets
  merged hint; mid-session edit changes next step's selection; manual
  `selectModel` sticks for the session; invalid provider → warning +
  unchanged selection.
- **GUI**: `hinted` projection renders source + revert affordance.

## 7. Out of scope (v1)

- Model-invoked switch tool; gateway-side content routing.
- Local overlay files (`AGENTS.model.local.yaml`).
- `context_window` declaration (provider capability, not a request knob).
