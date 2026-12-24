<p align="center">
  <img src="assets/icon.svg" alt="llm-council-skills icon" width="128"/>
</p>

# LLM Council Skills

**Find out whether several models beat your best one. If they do, build the council: who sits on it, what they are told, how their answers become one, and what it costs.**

[Quick start](#quick-start) · [Skills](#skills) · [The evidence](#the-evidence) · [What is measured](#what-is-measured) · [Limits](#limits) · [Changelog](CHANGELOG.md)

[![CI](https://github.com/Paldom/llm-council-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/Paldom/llm-council-skills/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![skills.sh](https://skills.sh/b/Paldom/llm-council-skills)](https://skills.sh/Paldom/llm-council-skills)

❓ **one hard question** → 🧠 **independent answers from different models** → 🙈 **review without names** → ⚖️ **one answer that keeps the dissent**

Nine [Agent Skills](https://agentskills.io) for developers who let several LLMs answer, review or judge the same thing. The usual advice is to add more models. These skills start from published tests, including the ones where the council lost, so the first thing you may hear is "use one model". The ninth skill covers a different kind of council: the people who approve AI launches.

## What you get

- 🧭 **A straight answer before you build.** Four conditions a task must meet, and a test on your own data against your best single model.
- 🪑 **Panels that disagree for real.** Different model families at similar strength, given tasks instead of personas.
- 🗳️ **Verdicts that survive bad votes.** Both-order comparisons, weights from measured accuracy, and dissent reported instead of averaged away.
- 💸 **A smaller bill.** Easy requests go to one model, and prompt caching goes where it can work: a cache is never shared between different models.
- 🛡️ **Members that cannot do damage.** No tools for the models that argue, and no trust in what one model tells another.
- ⌨️ **A council of coding CLIs that runs.** One Python file, standard library only, that seats Claude Code, Codex and Antigravity and survives a member that hangs.

## Quick start

You need Node.js for `npx` and an agent that reads Agent Skills (Claude Code, Codex, Cursor and others).

```bash
npx skills add Paldom/llm-council-skills
```

Then ask in plain words, or call a skill by name:

```text
we have three models voting on support tickets, is that better than one?
/llm-council-harness Claude Code and Codex answer, Opus writes the verdict
our judges agree with each other but not with our users, what now?
/ai-governance-council draft launch approval rules for a 40-person company
```

The first one asks what a wrong answer costs you and how hard the tickets are, then recommends one model, a council, or one model with a council for the hard cases, and gives you the comparison to run.

| Other ways to install | Command |
| --- | --- |
| Specific agents | `npx skills add Paldom/llm-council-skills -a claude-code -a codex` |
| GitHub CLI 2.90 or newer | `gh skill install Paldom/llm-council-skills` |
| Claude Code plugin | `/plugin marketplace add Paldom/llm-council-skills`, then `/plugin install llm-council-skills@llm-council-skills` |

## Skills

Start with `llm-council-when`. The others are independent: take the one that matches your question.

| Skill | Use it when | What you get | Try |
| --- | --- | --- | --- |
| [`llm-council-when`](skills/llm-council-when/) | You wonder whether several models are worth it | A recommendation with the condition that decides it, and a test plan for your own data | `/llm-council-when for contract review` |
| [`llm-council-architecture`](skills/llm-council-architecture/) | You are designing the pipeline | Stages with inputs and outputs, a stopping rule, and a plan for a dead member or chairman | `/llm-council-architecture 3 drafts, 1 editor` |
| [`llm-council-members`](skills/llm-council-members/) | You are choosing models or roles | A seat list with the reason for each seat, and a different task per seat | `/llm-council-members for medical questions` |
| [`llm-council-prompts`](skills/llm-council-prompts/) | The advisors sound alike or the verdict is mushy | Ready-to-paste advisor, reviewer and chairman prompts with an output a script can read | `/llm-council-prompts fix chair.md` |
| [`llm-council-aggregation`](skills/llm-council-aggregation/) | You have several answers or scores and need one | A method that fits your data, the bias checks it needs, and what goes to a person | `/llm-council-aggregation verdicts.csv` |
| [`llm-council-cost`](skills/llm-council-cost/) | The pipeline is too slow or too expensive | A cheap gate in front, prompts reordered for caching, a limit on slow members | `/llm-council-cost judge.py` |
| [`llm-council-failure-modes`](skills/llm-council-failure-modes/) | The models agree too easily, or one was prompt-injected | The failure named, the fix for it, and the signals to watch | `/llm-council-failure-modes pipeline.yaml` |
| [`llm-council-harness`](skills/llm-council-harness/) | The members are coding CLIs, not API calls | A Python script with the right flags per CLI, timeouts, isolation and a fallback verdict | `/llm-council-harness claude + codex` |
| [`ai-governance-council`](skills/ai-governance-council/) | People need to approve, delay or stop AI launches | A charter, decision rights by risk level, conflict-of-interest rules, an incident path, and US, EU, UK and China notes | `/ai-governance-council review our charter` |

## The evidence

Some of the results the skills work from. The papers and their limits are cited in each skill's `references/`.

| Finding | Source |
| --- | --- |
| Nine judge models from seven families carried about two independent votes, and the best single judge matched or beat the panel | [arXiv 2605.29800](https://arxiv.org/abs/2605.29800) |
| On 100 research tasks a three-model council beat two of its members by 6 and 8 points and tied the best one | [arXiv 2604.02923](https://arxiv.org/abs/2604.02923) |
| With equal thinking budgets, one agent matched or beat multi-agent setups on multi-hop reasoning | [arXiv 2604.02460](https://arxiv.org/abs/2604.02460) |
| With equal compute on MMLU-Pro, debate beat sampling one model repeatedly by 1.3 points and Mixture-of-Agents beat it by 2.7 | [arXiv 2605.01566](https://arxiv.org/abs/2605.01566) |
| Letting an agent ask for clarification raised prompt-injection success from 1.8% to 34.0% on o3 | [arXiv 2605.17324](https://arxiv.org/abs/2605.17324) |

## What is measured

Each skill was tried on one or two short tasks, five runs with it and five without, graded by a script (Claude Sonnet 5.6, 23 December 2026):

| Skill | With | Without |
| --- | --- | --- |
| `llm-council-prompts` | 10 of 10 | 2 of 10 |
| `llm-council-failure-modes` | 5 of 5 | 0 of 5 |
| `llm-council-harness` | 10 of 10 | 5 of 10 |
| `llm-council-aggregation` | 3 of 5 | 1 of 5, too few runs to be sure |
| `llm-council-when`, `-architecture`, `-members`, `-cost` | 5 of 5 | 5 of 5, the agent manages these tasks alone |
| `ai-governance-council` | no result, its test was faulty | |

The records are in each skill's `evals/evidence.jsonl`, the method in [docs/evals.md](docs/evals.md).

## Limits

- Most of these papers are recent, and several are preprints by one team. The skills say which, and they tell you to measure on your own data.
- The measurements above are small: one or two tasks per skill, five runs each, one model.
- CLI flags, prices and laws change. Those parts were checked on 23 December 2026 and carry their source.
- The CLI council runs on macOS and Linux. A Codex member cannot write, but it can read any file you can, so put it in a container if the question contains untrusted text.
- A council sends your prompt to every vendor on it. Remove personal data and secrets first.
- `ai-governance-council` is not legal advice.

## Repository structure

```
skills/           # the nine skills: SKILL.md, references/, evals/
docs/             # authoring guide, eval method, README standard, deployment
scripts/          # validator and eval tooling
skills.sh.json    # groupings for the skills.sh page
.claude/          # hooks and the bundled add-skill / publish-repo skills
.claude-plugin/   # plugin and marketplace manifests
.local/           # gitignored working area
```

Agent instructions are in [AGENTS.md](AGENTS.md). `make check` runs the full gate, and CI runs it on every PR.

## Contributing and support

Contributions are welcome: [CONTRIBUTING.md](CONTRIBUTING.md) has the skill-proposal process and the PR checklist, and the [Code of Conduct](CODE_OF_CONDUCT.md) applies. Questions go to [SUPPORT.md](SUPPORT.md), bugs and proposals to the [issue templates](../../issues/new/choose), security problems privately as [SECURITY.md](SECURITY.md) describes.

## License

[MIT](LICENSE) © 2026 Paldom

<!-- attribution:start -->
---

[![Built with skillskit](https://img.shields.io/badge/built%20with-skillskit-F5A623)](https://github.com/Paldom/skillskit)

Scaffolded with [skillskit](https://github.com/Paldom/skillskit) — eval-first Agent
Skills tooling. This line is yours to delete; nothing checks for it.
<!-- attribution:end -->
