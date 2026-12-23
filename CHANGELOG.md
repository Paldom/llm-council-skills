# Changelog

All notable changes to this repository's skills are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning: [SemVer](https://semver.org) on the plugin manifest
(breaking skill-interface change → major, new skill → minor, fix → patch).

## [Unreleased]

### Added
- README: what each skill changes in an agent's result, measured with and without it.

### Fixed
- `ai-governance-council`: its graded case asked for a form that says the board was notified, when
  nobody had notified it. The two checks that rewarded that are gone.

## [0.3.0] - 2026-12-23

### Added
- `llm-council-cost`: which calls can share a prompt cache and which cannot. A cache
  belongs to one model, parallel calls miss it, and different endings need an explicit
  breakpoint. Includes a table of current Claude, OpenAI and Gemini cache prices.
- `llm-council-when`: two results that cut both ways. A three-model council tied its
  best member on 100 research tasks, and debate and Mixture-of-Agents won by 1 to 3
  points at equal compute.
- `llm-council-aggregation`: compare the panel with its best single judge first. Better
  formulas closed at most 11% of the gap that correlated judges leave.
- `ai-governance-council`: Colorado SB 26-189, California SB 53, New York's RAISE Act,
  China's labeling measures, and the draft NIST framework 2.0.
- Outcome checks for all nine skills, so each can be compared with no skill at all.

### Changed
- `llm-council-harness`: Claude Code members now get no tools (`--tools ""`) and none of
  your personal setup (`--safe-mode`), instead of a list of tools to deny. Codex members
  skip your `config.toml`, so your MCP servers no longer start with them.
- `llm-council-harness`: answers are shuffled before they are labeled, the boss also sees
  each member's rationale, and lenses are tasks instead of labels.
- `llm-council-architecture`: the statistical stopping rule now comes with its failure. It
  saved 3.7x the calls on GSM8K and cost 2.1x on MMLU.
- `llm-council-architecture`: AutoGen is archived; Microsoft Agent Framework replaces it.
- Shorter skill bodies: lists that repeated the same file were removed.
- Three reviewer notes in the eval files described the old, wrong advice and now match the skills.
- Internal review transcripts are no longer part of the repository.
- skillskit 0.4 tooling: live evals against a real agent and stricter checks.
- README rewritten: who it is for, what you get, things to type, evidence and limits.

### Fixed
- `llm-council-harness`: the bundled council did not work with either main CLI. Codex
  refused to start in the scratch directory, its answer was read from an event that does
  not exist, and Claude Code reported "Not logged in" on macOS because `USER` was missing
  from the environment. The corrected script was run with real logins on Claude Code
  2.1.355 and Codex CLI 0.177.4: both members answered and the verdict came back in 11 s.
- `llm-council-harness`: one hung member no longer takes the whole council down, a timeout
  no longer waits for a helper process that escaped the kill, scratch directories are
  deleted, JSON is found in prose that contains other braces, and "do not decompose" is
  no longer rejected as a bad verdict.
- `llm-council-harness`: Antigravity's stdin hang was fixed in its version 1.1.1, and the
  ZCode CLI does have a one-shot mode.
- `llm-council-cost`: OpenAI's cached input is 90% to 95% off, not 50%, and writes cost
  extra from GPT-5.6. The "4.2x tokens" figure belongs to three drafts plus a synthesizer,
  not to a council with peer review.
- `llm-council-when`: removed "35.9% fewer hallucinations". The authors dropped that result
  when they rewrote the paper. The MMLU-Pro gains on hard items came from more compute in
  general, not from councils at equal compute.
- `ai-governance-council`: the EU AI Act dates. The high-risk rules start on 2 December 2027
  and 2 August 2028, not on 2 August 2026.
- Smaller corrections to quoted results in `llm-council-members`,
  `llm-council-aggregation`, `llm-council-architecture` and `llm-council-failure-modes`,
  including two papers cited under the wrong title.

### Security
- `llm-council-harness`: says plainly that Codex's read-only sandbox can still read any
  file you can, and that untrusted input needs a container.

## [0.2.0] - 2026-08-31

### Added
- Adopted the current skillskit gate: executed trigger evals scoring every trigger
  prompt against every skill description (rank-1 routing accuracy 81.2%), a security
  scan over skill content and bundled scripts, ruff lint and format, README-shape
  validation, pre-commit hooks and a write-time lint hook.

### Changed
- Skill descriptions sharpened where the eval gate showed a sibling outranking a
  skill on its own trigger prompts, or a stated non-trigger matching better than any
  trigger. Fixes changed the scope boundary, not just the wording.

### Fixed
- Findings the new lint gate surfaced in this repo's own scripts, fixed at the
  source; where a rule was wrong for a line it is suppressed there with its reason.

### Added
- Repository scaffolded from the skills template.
- `llm-council-when` — decide whether a multi-model council beats a single strong model (compute-normalized evidence, task triage, own-workload benchmarking).
- `llm-council-architecture` — council pipeline design: fan-out → anonymized peer review → chairman synthesis, topology by task shape, round caps and stopping rules.
- `llm-council-members` — member composition: provider-diverse 3–5 panels, cognitive lenses over personas, identity/anonymization effects, persona-drift fixes.
- `llm-council-prompts` — stage prompt library: forced-perspective advisors, parseable ranking contracts, decisive dissent-respecting chairman synthesis.
- `llm-council-aggregation` — robust answer/judge combination: correlated-error limits of voting, reliability weighting, side-swapped pairwise, dissent surfacing.
- `llm-council-cost` — cost/latency engineering: route-first gating, calibrated escalation, caching, batching, tail-latency budgeting.
- `llm-council-failure-modes` — defenses against sycophancy, groupthink, correlated failure, and multi-agent prompt-injection amplification.
- `llm-council-harness` — headless coding-harness councils in plain Python (Claude Code, Codex CLI, Antigravity, API members) with subprocess hygiene and fallbacks.
- `ai-governance-council` — human AI-governance council design: hybrid structure, charter/COI templates, decision rights, incident escalation, KPIs, jurisdiction lanes.
