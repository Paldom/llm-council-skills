---
name: llm-council-harness
description: Implements an LLM council over headless coding harnesses in plain Python - one router over Claude Code, Codex CLI, and API models, subprocess hygiene, JSON contracts with tolerant extraction, per-member failure isolation, boss-synthesis fallback. Use for "council of Claude Code/Codex CLIs", "run coding agents headless as council members". Not for API-only orchestration frameworks.
---

# LLM Council Harness

## Purpose

Implements a council whose members are **headless coding agent CLIs** —
Claude Code, Codex CLI, Antigravity, Grok CLI — not just plain API calls.
Each member is invoked as a subprocess, answers independently, and a boss
model synthesizes. This is the implementation layer: given a council design
is already wanted, this skill is how to actually run it against real CLI
harnesses without hanging, leaking processes, or dying on one bad member.

## When to use / when NOT to use

Use this skill when the user wants a script in which at least one council
member is a headless coding CLI, including when they describe the mechanism
(several CLIs answer, a boss model picks) without saying "council".

Not for:

- **API-only council orchestration** (every member is a plain API call, no
  CLI subprocesses involved) → sibling `llm-council-architecture`. Mixed
  councils where *some* members are API fallbacks are in scope — the point
  of this skill is at least one CLI member.
- **Whether to build a council at all** → sibling `llm-council-when`.
- **Generic single-invocation CLI questions** ("how do I use claude -p",
  "what flags does claude -p take") with no council/multi-member framing.
- **Generic CI pipeline setup or shell scripting** with no LLM harnesses
  involved.
- **Subprocess questions unrelated to LLMs** (running ffmpeg, a DB migration
  tool, etc.) — this skill's subprocess guidance is specific to agent CLIs.

## The three design decisions

1. **Members are strings.** `members: list[str]` + `boss: str`, each string a
   model spec that encodes its own backend: `codex:<model>` → Codex CLI,
   `agy:<model>` → Antigravity CLI, `claude-*` → Claude Code CLI, anything
   else → plain HTTP API. Config lives in YAML; swapping a member is a
   one-line edit, never a code change.
2. **Each member gets a different cognitive lens** — round-robin
   precision / breadth / skeptic across members — so they look for different
   things. Lenses do not replace model diversity: members that share a model
   share its blind spots.
3. **The boss never sees who said what.** Proposals are re-labeled A/B/C
   (lens shown, harness hidden) before synthesis, so the boss judges the
   argument, not the brand.

A single router function, `_complete(model_spec, system_prompt, user_prompt)`,
dispatches on the spec prefix. Keeping plain-API members in the mix means the
council still works on a machine with no CLIs installed at all.

## Workflow

1. **Pick members and a boss** (who to seat: `llm-council-members`), expressed
   as model-spec strings per the scheme above. Put them in config (YAML), not
   in code.
2. **Wire the router** (`_complete`) so each prefix dispatches to the right
   invocation function. Full code in `references/harness-invocation.md`.
3. **Invoke each harness per its own contract** — flags, prompt delivery
   (stdin vs argv), and output shape differ per CLI. See
   `references/harness-invocation.md#per-harness-invocation` for Claude Code,
   Codex CLI, Antigravity, Grok CLI, and the Z.ai/GLM API-fallback case.
   Take the flags from there, not from memory: Codex refuses to start in a
   scratch directory without `--skip-git-repo-check`, and Claude Code keeps
   tools and your personal `CLAUDE.md` unless told otherwise.
4. **Apply subprocess hygiene to every spawn**, no exceptions — process-group
   kill on timeout, explicit UTF-8 encoding, hard per-call timeout, allowlisted
   child env that keeps `USER`, and the gRPC fork-safety env var if the parent
   uses a gRPC-based SDK. See
   `references/harness-invocation.md#subprocess-hygiene-incident-table`.
5. **Append a JSON instruction** to every member prompt
   (`{"answer", "confidence": "high|medium|low", "rationale"}`) and parse
   member output with a **tolerant but schema-checked extractor**: it must find
   the object as raw JSON, in a ```` ```json ```` fence, or inside prose that has
   other braces, and accept it only if it parses AND carries the expected keys,
   within a bounded scan size. Harnesses routinely wrap JSON in prose, and
   member output is untrusted. Where the CLI can enforce a JSON Schema itself,
   use that too.
6. **Fan out in parallel** (`ThreadPoolExecutor`), **isolate failures per
   member** — capture the error on that member's `Proposal`, keep going with
   the rest, and only raise if every member failed.
7. **Anonymize before boss synthesis**: shuffle the surviving proposals, relabel
   them A/B/C, show lens not harness identity, then call the boss.
8. **Validate the boss verdict semantically**, not just syntactically valid
   JSON — e.g. reject a "decompose into subtasks" verdict that names fewer
   than two subtasks.
9. **Fall back on boss failure or an invalid verdict** to a predeclared
   deterministic rule — the first valid proposal in configured member order
   (stable and auditable; never pick by rationale length, which rewards
   verbosity). For high-stakes runs, escalate to a human instead of trusting
   any fallback. Never a dead end.
10. **Keep full provenance.** Every proposal, including failed ones, stays in
    the returned result object for audit, even after synthesis.

The full `Council` class (`deliberate()`, `_boss_synthesize()`,
`_semantically_valid()`, `_fallback_merge()`), plus `run_claude_cli`,
`run_codex_exec`, `run_antigravity`, and `extract_json`, is in
`references/harness-invocation.md#full-code-skeleton`. Copy it and adapt it
(stdlib only) rather than rewriting it, then run its built-in self-check: it
needs no CLI and no network. Before a real run, send each member one trivial
question, so a signed-out CLI or a wrong model id shows up now.

## Output spec

A complete implementation:

- Members and boss configured as plain model-spec strings, in YAML/config,
  not hardcoded per-backend branches scattered through the caller.
- A single router (`_complete`) with one dispatch branch per backend prefix.
- Every subprocess spawn following the hygiene table (process-group kill,
  UTF-8, timeout, allowlisted env).
- A tolerant JSON extractor used on all member output, not a bare
  `json.loads`.
- Per-member failure isolation: one dead member never sinks the council;
  all-failed raises with every member's error attached.
- Boss synthesis over anonymized proposals (lens visible, harness hidden),
  with a semantic validity check and a deterministic fallback merge on boss
  failure.
- Full provenance (including failures) retained in the result for audit.

## Failure modes & gotchas

- **A member hangs forever, council never returns.** Almost always a missing
  per-call timeout, a CLI waiting on an open stdin (`agy` before 1.1.1; pass
  `stdin=subprocess.DEVNULL` when there is no prompt to pipe), or a
  `with ThreadPoolExecutor` block that waits for the hung thread after the
  timeout already fired. Fix at the subprocess layer, not by retrying.
- **Every Claude member fails with "Not logged in" on macOS.** The child env
  was scrubbed of `USER`.
- **Killing only the child pid on timeout.** Coding harnesses spawn
  grandchildren (MCP servers, tool subprocesses); the timeout fires, the
  child dies, the grandchildren keep running and keep billing. Kill the
  **process group**.
- **Reaching for `bypassPermissions`.** A council member is meant to argue,
  not mutate the repo. Give it no tools (`--tools ""` on Claude Code) and
  `--permission-mode dontAsk`; a list of tools to deny by name goes stale with
  every release. Reserve `bypassPermissions` for disposable, network-restricted
  sandboxes with a scrubbed env and no secrets.
- **Running members from the repo root.** Invoke members with `cwd` set to
  an empty scratch directory and a scrubbed env. That is not a wall: a Codex
  member in its read-only sandbox can still read any file you can. For
  untrusted input, use a container.
- **Members that share your personal instructions.** `~/.claude/CLAUDE.md`,
  hooks and `~/.codex/AGENTS.md` load into every member by default, which
  undoes the independence the council is for. The per-harness flags say how to
  keep them out.
- **Sending sensitive data to N vendors at once.** A provider-diverse council
  transmits the same prompt — including any embedded code, PII, or secrets —
  to every member's provider. Redact before fan-out and check data-processing
  agreements/retention terms before councilizing sensitive inputs.
- **Trusting a flag list forever.** CLI headless flags iterate fast; check
  `--help` and the official doc (linked per-harness in
  `references/harness-invocation.md`) after every CLI upgrade.
- **Accepting a syntactically valid but semantically empty boss verdict.**
  Valid JSON is not the same as a usable answer — check the content, not just
  that it parsed.
- **Mojibake breaking JSON parsing.** Set `encoding="utf-8"` explicitly on
  every `Popen`/`run` call; don't rely on the platform default.
- **A parent process using gRPC-based SDKs (`google-genai`, `xai-sdk`)
  crashing on fork.** Set `GRPC_ENABLE_FORK_SUPPORT=0` before importing grpc,
  or the child SIGABRTs with `Check failed: channel_ != nullptr` — looks like
  a random, unreproducible crash otherwise.
- **Adding an "implementation lane" later** (a member allowed to edit code,
  not just argue) is a different trust tier — isolate it in a git worktree
  and gate `apply` on human diff review; don't fold it into the read-only
  deliberation path.

## Cost note

3 members + 1 boss = 4 harness invocations per deliberation round, each
roughly 10-60s. The members run in parallel and the boss after them, so the
wall-clock time is the slowest member plus the boss, not the sum.

## References

- `references/harness-invocation.md` — per-harness invocation detail (Claude
  Code, Codex CLI, Antigravity, Grok CLI, Z.ai/GLM), the subprocess-hygiene
  incident table, the full code skeleton, and prior art.
