# LLM Council: Cost — Routing, Calibration, Caching, Latency

**Contents:** [Routing ladder](#routing-ladder) · [Learned routers](#learned-routers) ·
[Pre-inference screening for MoA](#pre-inference-screening-for-moa) ·
[Calibration over raw confidence](#calibration-over-raw-confidence) ·
[Multiplier table](#multiplier-table) · [Caching and batching](#caching-and-batching) ·
[Session-aware routing](#session-aware-routing) · [Tail latency](#tail-latency) ·
[Cheap wins, in detail](#cheap-wins-in-detail) ·
[Discarded/unverified claims](#discarded-unverified-claims)

Attribution style: peer-reviewed or vendor-documented figures are stated as
fact with a source; author-reported/single-paper results are labeled
explicitly; vendor prices were checked on 2026-12-23 and change without
notice. Re-measure everything on your own workload before it goes into a
budget — every number here is a planning anchor, not a guarantee.

## Routing ladder

Route first, council second: the expensive multi-model path should fire only
on the hard tail of traffic, not on every request.

1. **Semantic router** — embed the incoming query, compare to embeddings of
   known intents/example queries, escalate to the expensive path below a
   similarity threshold. Cheapest to build and operate; works well when the
   intent distribution is closed or slowly changing.
2. **Learned router** — a small trained classifier/regressor predicting
   whether a query needs the strong path. See below.
3. **Pre-inference screening for Mixture-of-Agents** — a cheap filter ahead
   of a large proposer/aggregator pool. See below.

Real-world routed traffic commonly skews cheap — an anecdotal shape of
roughly 80% cheap tier / 15-20% mid tier / 5% premium tier shows up across
several production routing write-ups, but this is a directional shape, not a
measured law; the actual split depends entirely on the traffic mix.

## Learned routers

RouteLLM reports up to 85% cost reduction while retaining 95% of GPT-4
quality on MT-Bench
([github.com/lm-sys/RouteLLM](https://github.com/lm-sys/RouteLLM),
[arxiv.org/abs/2406.18665](https://arxiv.org/abs/2406.18665)). That is the best
case: on MMLU and GSM8K routers trained only on chat-arena data did about as
well as random routing, until the authors added training data from the same kind
of task.

Two real operational costs that don't show up in the headline number:

- **Out-of-distribution degradation.** A router trained on one traffic
  distribution degrades when the traffic shifts (new use case, new user
  segment, seasonal change) — it needs ongoing monitoring, not a one-time
  fit.
- **Model-pool changes.** Re-test the router after every swap, addition or
  retirement, and retrain when it slips. It does not always: RouteLLM's routers
  kept working on two other strong/weak pairs without retraining, so measure
  before you pay for it.

## Pre-inference screening for MoA

RouteMoA reports 89.8% cost reduction and 63.6% latency reduction in
large-pool Mixture-of-Agents settings by screening which proposers/layers
actually need to run before paying for the full fan-out (author-reported:
[arxiv.org/abs/2601.18130](https://arxiv.org/abs/2601.18130)). This is a
single-paper result in a large-pool setting specifically — the savings shape
is different (and likely smaller) with only 2-4 members.

## Calibration over raw confidence

Never trigger escalation on a model's raw self-reported confidence score.
Self-reported confidence is unreliable in general, and on hard tasks it can
be *inversely* correlated with actual correctness — the model is often most
confident exactly where it's wrong, which is the opposite of what an
escalation gate needs.

Fit the escalation threshold on your own traffic's calibration curve
(Expected Calibration Error / Brier score against ground truth), not on a
borrowed default threshold.

**Verified anchor:** isotonic-regression calibration of token-margin
uncertainty (a lightweight, cheap-to-compute signal derived from token
logprobs, not a self-report) cut inference cost 31% (95% CI 27-35%) while
improving ECE from 0.12 to 0.03, measured on a 75k-query production NER
workload (UCCI, [arxiv.org/abs/2605.18796](https://arxiv.org/abs/2605.18796)).
This is one production workload in one domain (NER) — treat the exact
numbers as an anchor for what's achievable, not a guarantee for a different
task type.

For multi-member setups specifically, peer disagreement between cheap models
is a stronger escalation trigger than any single member's self-report: run
the cheap members first, escalate to a stronger member/full council only
when they disagree (a 2-then-3-judge pattern), rather than paying for every
member on every query regardless of agreement.

## Multiplier table

Order-of-magnitude planning numbers. Re-measure on your own workload —
orchestration overhead, retries, and multi-turn context re-ingestion can push
real-world overhead well past any of these naive per-call estimates.

| Pattern | Cost multiplier | Latency multiplier | Source |
| --- | --- | --- | --- |
| Self-consistency | ~Nx tokens | ~1x (parallelizable) | directional |
| Mixture-of-Agents | ~3-6x | ~2-3x | directional |
| Debate | ~4-8x | ~4-8x | directional |
| N drafts + synthesizer (N+1 calls), N=3 | ~4.2x tokens | slowest draft + synthesis | [arXiv 2604.02923](https://arxiv.org/abs/2604.02923) v3-v4; the current version no longer reports it |
| Full council with peer review (2N+1 calls) | see below | three stages | arithmetic |
| Agents (single) | ~4x chat tokens | n/a | Anthropic, vendor-reported, 2025: anthropic.com/research/multi-agent-research-system |
| Multi-agent systems | ~15x chat tokens | n/a | same page |

For a full council with question length `q`, answer length `a` and review length
`r`, the input tokens are `N*q` for the drafts, `N*(q + N*a)` for the reviews and
`q + N*a + N*r` for the chairman. The `N*N*a` term is why adding members gets
expensive faster than the call count suggests.

**Measure cost-per-resolved-outcome, not cost-per-query.** A multiplier that
looks expensive per call can be net cheaper once it's divided by a much lower
downstream error/escalation/rework rate — and a "cheap" multiplier can be a
net loss if it doesn't move that downstream rate at all.

## Caching and batching

Put the static shared portion (rubric, shared instructions, documents, question)
first and any per-member or per-turn variation last. A hit needs the same model and
the same prefix from the first token, so a council of three different models, one call
each, has nothing to share between members. The hits come from the same member across
stages, the same rubric across requests, and several calls to one model.

| | Claude API | OpenAI API | Gemini API |
| --- | --- | --- | --- |
| How it starts | one top-level `cache_control` field, or explicit breakpoints | automatic; explicit breakpoints from GPT-5.6 | automatic |
| Write price | 1.25x input (5 min), 2x (1 h) | 1.25x input (30 min) from GPT-5.6; no surcharge before | none until 2027-01-12, then 1.25x on Gemini 4 |
| Read price | 0.1x input, 0.05x or 0.025x on some newer models | 0.1x or 0.05x, by model | 0.05x on Gemini 4, 0.1x on 3 and 2.5 |
| Shortest prefix | 512 to 4,096 tokens by model; shorter prompts are not cached and no error says so | 1,024 tokens from GPT-5.6 | 4,096 tokens on Gemini 4 |

Sources, checked 2026-12-23:
[Claude](https://platform.claude.com/docs/en/build-with-claude/prompt-caching),
[OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching) and its
[pricing](https://developers.openai.com/api/docs/pricing),
[Gemini](https://ai.google.dev/gemini-api/docs/caching).

- **Parallel fan-out misses.** Claude's docs say an entry is available only after the
  first response starts, so send one call, wait for its first token, then the rest.
- **Different endings need an explicit breakpoint.** With implicit caching on GPT-5.6
  and later, caching one full request does not make a shorter shared prefix reusable;
  mark the end of the shared part. On Claude, put `cache_control` on the last shared
  block.
- **Check that it works.** Read `cache_read_input_tokens` (Claude) or
  `usage.input_tokens_details.cached_tokens` (OpenAI) in real responses.
- **Batch APIs** cost half at Anthropic and OpenAI and fit offline and eval workloads
  where latency doesn't matter. An interactive call saves nothing useful and waits
  longer.

## Session-aware routing

Inside an active agentic tool-call loop, don't re-route to a different model
per turn to chase marginal savings. Two concrete failure modes:

- **Cache locality breaks.** Prompt caching keys off the exact shared
  prefix; switching models mid-session forces a fresh cache write (or loses
  the cache entirely if the new model's tokenizer/cache scope differs).
- **Tool-call sequences can be invalidated.** Some tool-call formats and
  conventions are model-specific; swapping mid-loop can break an in-flight
  multi-step tool interaction.

Lock the model for the duration of an active loop; re-route only at session
or task boundaries, where a fresh cache write and fresh context are already
expected.

## Tail latency

Fan-out wall-clock time in a parallel-dispatch council is bounded by its
slowest member — the tail-latency member dominates the whole response time,
regardless of how fast the rest finish. Practical guidance:

- Budget **P95/P99**, not the mean — the mean hides exactly the tail that
  determines user-perceived latency.
- Use **TTFT-based (time-to-first-token) hedging triggers** rather than
  static fixed timeouts, since TTFT reacts to real-time load conditions a
  static timeout can't see.
- **Cap hedge load** (roughly a 10% token-bucket) so hedging — which
  duplicates work to beat a slow response — doesn't become its own cost
  problem.
- Parallel dispatch is a **latency lever only**: it does not reduce the
  number of tokens paid for across members, only the wall-clock time to get
  all of them back.

## Cheap wins, in detail

- **Statistical stopping for debate rounds.** On GSM8K the rule stopped after 1.01
  rounds on average versus a fixed 5, a 3.7x reduction in model calls for 2 points of
  accuracy ([arxiv.org/abs/2605.19193](https://arxiv.org/abs/2605.19193)). On MMLU its
  consensus score did not separate good from bad convergence, so it ran to the cap on
  99.5% of items at 2.1x the cost. Fit it on a labeled sample of your task and drop it
  if the score does not separate.
- **Dynamic seat selection.** Drop specialist roles/seats irrelevant to a
  given task's category instead of always dispatching a fixed roster sized
  for the hardest case.
- **Sample pruning.** On MMLU-Pro, self-consistency flattened at around 10 samples and
  debate at around 4 agents
  ([arxiv.org/abs/2605.01566](https://arxiv.org/abs/2605.01566)). Plot accuracy against
  sample count on your own task and stop where it goes flat.
- **Self-MoA.** Repeatedly sampling the single strongest model can outperform
  mixing it with weaker models, +6.6pp reported on AlpacaEval
  ([arxiv.org/abs/2502.00674](https://arxiv.org/abs/2502.00674)). Beyond the
  quality number, this also removes the multi-vendor operational burden
  (multiple API keys, rate limits, SDKs, failure modes) entirely — worth
  weighing even where the quality delta is marginal.
- **Distillation / internalized-debate.** Several single-paper approaches
  report matching explicit multi-round debate's quality at a fraction of the
  token cost by training a single model on debate-derived signal. Directional
  evidence only — pilot before migrating a production pipeline onto it.

## Discarded/unverified claims

- A commonly repeated claim that "councils always cost the same regardless
  of topology" was not corroborated — the multiplier table above shows
  topology materially changes both cost and latency multipliers; discarded
  as a router-level claim.
- Dollar prices are left out on purpose: they change more often than the
  multipliers. Check the vendor's pricing page.
