# Forks and provenance

This bundle mixes four kinds of packages: **canonical dependencies** (external products pinned by exact source commit), **verbatim vendored** upstream code (pinned by registry integrity hash), **patched forks** (vendored, then locally changed — never byte-identical), and **original work**. Every package carries an `UPSTREAM.md` ledger beside its code; this document summarizes the deltas that matter.

The rule behind the ledger: if we run code we didn't write, we record exactly what it is, what integrity hash it was imported from, and every line we changed. If we write code ourselves, we say so.

## Vendored verbatim (zero modifications)

These were imported from public registries, verified file-by-file against the registry tarball by SHA-256, and ship unmodified:

- **pi-condense** — from `jjuraszek/pi-condense` (GitHub, MIT), imported at tag v2.10.3, commit `76c2c09b`.
- **pi-subagents** — from the `pi-subagents` npm package v0.36.0. Integrity: `sha512-sW42zSqlMZvvgrbKj0MIksyKkBnsFnzN9Bnibipt0SyCngjx7BQj2GKGjD0wIggRu050u7wxrrzbKvLaikSA5Q==`.
- **pi-plan-mode** — from `@narumitw/pi-plan-mode` v0.31.0. Integrity: `sha512-si1m+6A+afX70q0Iq0xFV7AeGtfgu5hhdwAViVVxGDlP2sSIOnSr83T/xnJPBfOMfNqFKpgtacV8fk4DEpaS9g==`.
- **pi-tool-repair** — from the `pi-tool-repair` npm package v0.1.8. All 7 shipped files identical. Integrity: `sha512-AiV8jtSGZnlqRTPUsSfljMNDa5C0veXDhxAg6lrlTddfAEuc3GsuLjOeJ79p/4rgjlPgwdqCDtZZGLbkl77iww==`.
- **pi-permission-system** — from `@gotgenes/pi-permission-system` v23.0.1. Integrity: `sha512-4QOOyLv3xQjM61sJCTKceHsO7+WwTnhqUr4pGaqgf9dRAAatBBpWVf0LdPds6KVMWILzUI4G3txSKkJ9PtXFUw==`.

Verbatim vendoring is deliberate: updates to these packages are explicit diffs we review, not silent registry floats.

## Patched fork: pi-hermes-memory

**Upstream:** `@schovest/pi-hermes-memory@0.2.2` (MIT), imported via npm tarball with integrity pin `sha512-GJSeu3mPiCKJhYRUKjPPMS9xICUZdxlERY2ch7yVTI4yd6v14Sh23fHDcHfiQOuN++YhVpl5JrFttLvfX6QEpA==` — then **locally patched; not byte-identical to upstream**.

**Divergence (all upstreamed to the fork's own repo first, then vendored):**

- **A — consolidation round-trip fidelity:** auto-consolidation passes raw entries through duck-typed `entriesForTarget`, so metadata survives consolidation round-trips instead of being stripped.
- **B — short-query search:** 1–2 character queries get a scoped `LIKE` fallback; FTS5 trigram indexes cannot serve sequences shorter than 3 characters.
- **C — FTS churn elimination:** metadata-only updates skip the row `UPDATE`; the `memories_au` trigger gained a `WHEN old.content IS NOT new.content` guard, upgraded in place under `BEGIN IMMEDIATE`.
- **Echo-strip:** `encodeEntry` and `normalizeMemoryLookupText` strip trailing metadata comments echoed back from raw entries.
- **Test infrastructure:** the vitest suite was migrated and kept green (47 files).

**Known upstream findings, tracked but not yet fixed here:** `memory-store getAllFailureEntries` (consolidation-prompt metadata gap), error notifies ignored by RPC consumers, `touchMemory` never wired, negative-limit bypass, and a constraint migration in `db.ts:1082` that drops FTS triggers.

## Original work

- **pi-insights** — original, designed as a deterministic activity ledger with a persistent widget (observational only; no provider calls).
- **pi-commentary** — original; the idle-commentary widget with silence-on-quiet/failure semantics and supersession restore.
- **pi-asd-ste** — original; converted from the ASD-STE100 Issue 9 (2025-01-15) PDF (53 rules + 1828-word dictionary). Not a plugin port: the standard text is the upstream, `src/dict.ts` word-check engine and `/asd-ste` extension command are NEW. See `packages/pi-asd-ste/UPSTREAM.md`.
- **pi-sandbox-config** — original; fail-closed run-config editing cross-checked against the platform validator.
- **pi-voice-clone** — original bridge to a privately-owned style plugin; the repo ships the bridge, not the private corpus.
- **pi-capability-upgrade** — original receipt, documentation guard, and MCP-policy code, plus concise adapted workflow material from the public Fakoli plugin repository. Its `UPSTREAM.md` records the exact source revision and external package integrities.
- **pi-observations** — original Pi extension and package documentation. It imports the neutral `@anvil-serving/observations` owner only through its public owner/PNG exports; its `UPSTREAM.md` and the root lock record the exact merged Serving commit and dependency integrity. Image normalization reuses unmodified `sharp@0.35.5`, already present in the bundle, through dynamic import under Node (a bounded decoder child for embedded Pi); GIF coverage is explicitly first-frame only. Its original media guard accepts shared non-cyclic Pi tool schemas without modifying upstream tools; media, cycles, and traversal limits remain enforced.
- **pi-browser** — original Pi integration and package documentation. Its own package manifest pins the reviewed `@anvil-serving/observations/browser` adapter and Playwright. Serving owns page capture, browser ownership, receipt validation, freshness, coverage, and fixed Jev policy; the Node 24 worker owns the Playwright launch handoff, framed process protocol, deadlines, and lifecycle. The integration preserves that closed boundary: Pi receives bounded text receipts, never a page object, screenshot, pixel buffer, raw media, or arbitrary action channel.
- **pi-ship-loop** — original; a default-discovered skill that codifies this repository's own release completion gate (from `AGENTS.md`/`CONTRIBUTING.md`) as an agent-executable procedure. Pure prompt text: no code, no tools, no dependencies, no changed trust boundary. Operator-specific host details are deliberately kept out of the tracked text. [The ledger](../packages/pi-ship-loop/UPSTREAM.md) records the derivation and the deliberate omissions.

## Adapted port: pi-nano-banana

Ported from the `nano-banana-pro` plugin in the public `fakoli/fakoli-plugins` repository (v1.4.0, same author, MIT) into a native pi extension — a TypeScript rewrite, not a wrapper around the Python original. What the adaptation changed and why:

- **Tools instead of a shell skill.** The plugin exposed a CLI invoked through instructions; the extension registers four typed tools with streaming progress and signal-based cancellation. The model gets a schema, not a README to interpret.
- **Native image rendering.** Results render in the TUI by path; an opt-in `attach` feeds the image back into context for multimodal critique (default off, to keep context lean).
- **Shared configuration.** The extension reads the same config file the plugin used, so defaults stay consistent across tooling.
- **Same non-negotiables, reimplemented:** one billable call per request; no automatic retries; atomic no-clobber publication; key-hygiene (credentials never echoed, never stored in config); 12 MiB / 20 MB / 64 MiB caps; remix page data treated strictly as untrusted reference.
- **A sharp lesson worth its own note:** pi's embedded Bun runtime resolves CJS by-name requires only for packages whose `main` points at the package root; any subdirectory main (sharp's `lib/index.js`) fails from *any* anchor. Native dependencies in pi extensions must load through dynamic `import()` — this cost a debugging session and a few probes to pin down, so it is documented here for the next person.

## Adapted port: pi-brag

Ported from [latent-spaces/brag](https://github.com/latent-spaces/brag) v0.2.2 (MIT) — a Claude Code plugin whose substance is an agent skill — into a pi extension package. The creative workflow (four steps, tones, audio guidance) is upstream's, carried over nearly verbatim; the host glue is new:

- **Commands + tools instead of a plugin command.** `/brag` parses flags and hands the agent a structured kickoff prompt; `/brag-doctor` gives an instant environment check; `brag_doctor`/`brag_render`/`brag_poster`/`brag_fetch_assets` cover the fiddly parts (long renders with streamed progress and timeouts, poster extract + frame-0 bake, one-time asset download).
- **Assets not vendored.** Upstream bundles ~16.5 MB of music/SFX inside the skill; the port ships an empty assets dir plus a fetch tool, and the skill degrades gracefully to a silent video. The cue-analysis Python script (184 KB) is vendored, since the skill's audio path references it directly.
- **Paths generalized.** Upstream hardcodes `~/.claude/skills/brag/assets/`; the port resolves the asset root from the package location at runtime.

## Why vendoring at all

Three reasons: hosts must be able to install without trusting a registry at load time; we patch what we need without waiting on upstream release cycles; and the git history of every vendored change is reviewable. The cost — re-syncing upstream improvements manually — is accepted and tracked in each `UPSTREAM.md`.

## Canonical dependency: Repo Graph

Repo Graph 0.6.0 is installed from the canonical MIT product repository under
an exact Git release pin; the lock records its resolved commit. npm does not
verify tarball integrity for this Git dependency. The separately verified release
asset digest is recorded in its ledger, independently of npm packaging.
The former copied runtime, viewer, skill and product tests are removed.
`pi-repo-graph` retains two compatibility scripts and native Pi integration
checks. The root manifest selects the canonical dependency's skill explicitly.
Product changes and evaluations are maintained upstream once, for Pi, Codex
and Claude. [The ledger](../packages/pi-repo-graph/UPSTREAM.md) records the prior
port, exact dependency binding, retained license and local integration.

## Adapted ports: pi-anvil-pulse, pi-handoff, pi-session-retro

Native TypeScript ports of three plugins from the public
`fakoli/fakoli-plugins` repository (same author, MIT) — the same
category as the pi-nano-banana port: a native rewrite around the
original's logic, not a wrapper. Each ships an `UPSTREAM.md` ledger with
the per-file delta table.

- **pi-anvil-pulse** — the anvil-project observability dashboard
  (bash scripts + CJS server) becomes `src/process.ts` (start/check/stop
  with PID-identity verification), `src/server.mjs` (ESM port of the
dashboard server), and four native `anvil_pulse_start` / `anvil_pulse_check` /
`anvil_pulse_stop` / `anvil_pulse_read` tools + a `/pulse` command +
optional TUI widget. The `dashboard.html` is copied verbatim. Behavior
guards carried over: the PID-identity check (never signal a foreign PID),
stale-PID cleanup, and read-only anvil polling.
- **pi-handoff** — the identity-keyed cross-checkout handoff (three bash
  scripts + a Python SessionStart hook) becomes `src/path.ts` (key
  resolution; the original's `git hash-object` key hash is replicated with
`node:crypto`), `src/meta.ts` (state capture), `src/freshness.ts`
(staleness flags), and a once-per-session resume banner on
`before_agent_start`. Storage moves from `~/.claude/handoff` to
`~/.pi/agent/handoff` (deliberate; `HANDOFF_DATA_DIR` still overrides).
- **pi-session-retro** — the 966-line stdlib-only Python CLI becomes
`src/parse.ts` (faithful Claude/Codex parsers + a NEW native Pi parser —
the capability the original lacked), `src/aggregate.ts` (faithful, incl.
Codex fork exclusion and integrity guards), `src/report.ts` (markdown +
the verbatim HTML template), and `src/discover.ts`/`src/expand.ts`
(list/find + Codex rollout expansion). One typed `session_retro` tool
replaces the five CLI modes; the "narrative is the model's job" design is
preserved via the `/session-retro` prompt.
