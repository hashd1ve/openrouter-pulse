# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-23` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 867 model-variants, 1117.63 T
tokens and 49.45 B requests over the trailing 30 days.


## 1. The market splits into four workloads, and share of tokens hides it

Two ratios, both derived from data OpenRouter already publishes:

```
pc_ratio           = prompt tokens / completion tokens   -- context consumed per token produced
tokens_per_request = total tokens / requests             -- size of one interaction
```

Together they separate regimes of use that a leaderboard flattens. Two models
with identical token volume can be doing entirely different jobs.

| Archetype | Model-variants | Tokens (30d) | Share | Median P:C | Median tok/req | What it means |
|---|---|---|---|---|---|---|
| **agentic** | 120 | 918.26 T | 82.2% | 58.1 | 46,850 | large contexts, terse output, very large interactions |
| **conversational** | 330 | 173.70 T | 15.5% | 9.9 | 4,225 | moderate context per output token, human-sized interactions |
| **extractive** | 51 | 17.56 T | 1.6% | 56.1 | 3,931 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 223 | 7.83 T | 0.7% | — | 27 | insufficient data to classify |
| **output_heavy** | 143 | 270.66 B | 0.0% | 0.3 | 3,800 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **82.2% of all tokens**
while being 120 of 867 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
15.5%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,125.4 | 11,040 | 26.53 B | extractive |
| `upstage/solar-decide-20260928` | 1,694.7 | 4,379 | 5.27 B | extractive |
| `nvidia/nemotron-3.5-decision-8b-20261208` | 1,473.6 | 4,341 | 9.97 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,305.9 | 4,625 | 122.72 B | extractive |
| `baseten/elephant-1-20261021` | 1,246.6 | 2,747 | 37.07 B | extractive |
| `baseten/joey-1-20261029` | 702.3 | 1,336 | 15.88 B | extractive |
| `scaledown/toolcall-20261201` | 650.3 | 117,699 | 1.81 T | agentic |
| `baseten/mammoth-1-20261021` | 589.5 | 1,808 | 22.61 B | extractive |
| `baseten/bison-1-20261120` | 540.2 | 1,403 | 26.29 B | extractive |
| `perplexity/guardian-1-decider-20261216` | 515.9 | 2,076 | 9.43 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,125.4 tokens of context per token written, but its interactions
average only 11,040 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 650.3 tokens of context per token
written, in interactions averaging 117,699 tokens, which
is 11× larger.
That shape belongs to a model sitting inside a loop, re-reading a large
accumulated state every turn, not to a classifier answering a short question.


## 3. Momentum, and why the age correction is not optional

There is no public time series: the rankings feed returns one aggregate row per
model over a trailing window, not a daily history. But because the 1-, 7- and
30-day windows are nested, a trend can be derived from a single capture:

```
effective_days = min(30, days since the model launched)
momentum       = tokens in the last day / (tokens in the last 30 days / effective_days)
```

Dividing by 30 for a model four days old inflates every recent launch by
arithmetic alone, and the analysis then "discovers" that new models grow.


Across 256 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.83** with a p25–p75 range of 0.58–1.03.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 15 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.50×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `z-ai/glm-5.3-20260816` | 6.91× | 136.08 B | 127 | conversational |
| `google/gemini-3.7-flash-20260813` | 4.75× | 1.64 B | 132 | conversational |
| `openai/gpt-4.1-nano-2025-04-14` | 3.20× | 81.59 B | 618 | conversational |
| `meta/muse-ember-1.1-20261208` | 2.58× | 5.59 T | 15 | agentic |
| `mistralai/voxtral-small-24b-2507` | 2.52× | 682.09 M | 419 | conversational |
| `ibm-granite/granite-4.2-8b-20260831` | 2.45× | 26.99 B | 114 | conversational |
| `meta/muse-glimmer-30b-20260810` | 2.42× | 55.37 B | 136 | conversational |
| `microsoft/phi-4` | 2.25× | 5.61 B | 712 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `deepseek/deepseek-v4-flash-20260731` | 0.02× | 95.03 B | 145 | agentic |
| `scaledown/extract-20260928` | 0.05× | 21.96 B | 71 | conversational |
| `scaledown/toolcall-fast-20261215` | 0.08× | 110.18 B | 8 | agentic |
| `nvidia/nemotron-3-nano-30b-a3b` | 0.09× | 23.10 B | 374 | conversational |
| `rekaai/reka-edge-2603` | 0.10× | 558.31 M | 278 | conversational |
| `nousresearch/hermes-4-405b` | 0.11× | 7.21 B | 484 | conversational |
| `thinkingmachines/inkling-20260715` | 0.16× | 42.62 B | 159 | agentic |
| `bytedance-seed/seed-2.0-lite-20260309` | 0.19× | 49.15 B | 288 | agentic |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$597.2 M per month** across
509 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.2% | 43.4% | 6.01x |
| `openai` | 7.3% | 17.2% | 2.36x |
| `google` | 4.2% | 14.7% | 3.48x |
| `deepseek` | 51.5% | 11.6% | 0.23x |
| `z-ai` | 7.1% | 3.2% | 0.45x |
| `moonshotai` | 2.6% | 2.0% | 0.76x |
| `nvidia` | 3.0% | 1.2% | 0.40x |
| `amazon` | 0.7% | 1.2% | 1.82x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,254**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **53.7%** of
the value against 17.2% of the tokens.

The Gini coefficient across models is **0.935** by tokens
and **0.940** by value. Both are extreme; a
national income distribution above 0.6 is considered severe.


### The sticker price is not the price

Traffic is overwhelmingly prompt-heavy, and prompt tokens cost less than
completions. Blended across each model's real token mix, the price actually paid
per token is a median **0.33x** the headline output price, so the
sticker overstates unit cost by about **3.0x**.

Anyone comparing models on `$/M output` is getting this wrong.


## 5. The context window arms race is mostly unused

Dividing mean tokens per request by the advertised context length asks how much
of the window the traffic actually touches. Token-weighted across the market:
**6.47%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.49% |
| **extractive** | 1.60% |
| **conversational** | 1.46% |
| **output_heavy** | 1.12% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,384 endpoints serving multi-provider models,
**981 are dominated** (70.9%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261214` | Alibaba | $1.20 | 119 tok/s | Relace | 47 |
| `~deepseek/deepseek-flash-latest` | Alibaba | $1.20 | 119 tok/s | Relace | 47 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 16 tok/s | Fireworks | 43 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 16 tok/s | Fireworks | 43 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 19 tok/s | Fireworks | 42 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 19 tok/s | Fireworks | 42 |
| `deepseek/deepseek-v4.1-flash-20261214` | Featherless | $0.60 | 114 tok/s | PrimaLabs | 42 |
| `~deepseek/deepseek-flash-latest` | Featherless | $0.60 | 114 tok/s | PrimaLabs | 42 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-22` and `2026-12-23`,
**1.40%** of 641 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.74 | -1.17 to -0.31 | 0.331 | 112 | yes |
| **all** | request weighted | -0.33 | -0.82 to +0.16 | 0.029 | 491 | no |
| **conversational** | request weighted | -0.21 | -0.51 to +0.09 | 0.016 | 302 | no |
| **extractive** | request weighted | -0.47 | -0.86 to -0.09 | 0.145 | 25 | yes |
| **output_heavy** | request weighted | -0.22 | -0.48 to +0.05 | 0.044 | 52 | no |
| **agentic** | unweighted | -0.30 | -0.62 to +0.01 | 0.033 | 112 | no |
| **all** | unweighted | -0.58 | -0.79 to -0.37 | 0.054 | 491 | yes |
| **conversational** | unweighted | -0.66 | -0.87 to -0.45 | 0.101 | 302 | yes |
| **extractive** | unweighted | -0.87 | -1.83 to +0.10 | 0.100 | 25 | no |
| **output_heavy** | unweighted | +0.09 | -0.93 to +1.12 | 0.001 | 52 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.30, interval
-0.62 to +0.01, straddling zero). Weighting by requests, the
elasticity is **-0.74** (-1.17 to -0.31) and
clears zero comfortably.

Agentic *models* are not price-sensitive. Agentic *volume* is. That is what a
small number of very large consumers optimising unit cost looks like, and it is
invisible to any analysis treating each model as one data point.


**Read this as association, not cause.** Nothing here observes one model at two
prices; it compares models that differ in price and in everything else, quality
included. Either story fits a steep slope: buyers hunting cheap tokens, or cheap
models being the ones built for bulk work. What survives that ambiguity is the
*contrast* between archetypes, which is why the table reports segments rather
than one number.


## 9. How long does a model live? (preliminary)

Kaplan-Meier with right-censoring. Most models are still running, so their
lifetime is known only to be *at least* their current age. Dropping them biases
the curve towards short lives; counting their age as a lifetime biases it the
other way. The implementation reproduces the published curve for the Freireich
leukemia trial, which is what `tests/test_analytics.py` asserts.

| Death defined as | Events | Censored | Alive at 180d | Alive at 365d |
|---|---|---|---|---|
| ≥2 days silent | 75 | 436 | 93.2% | 88.7% |
| ≥3 days silent | 73 | 438 | 93.2% | 88.7% |
| ≥7 days silent | 60 | 451 | 93.4% | 91.4% |
| ≥14 days silent | 50 | 461 | 94.4% | 92.4% |

**Why this is preliminary.** Death is inferred from the last day with traffic,
and two biases pull against each other. A model silent for more than about 30
days leaves the monthly window entirely, so long-dead models are absent and
survival is biased *up*. The tell is in the table: a 14-day threshold finds
almost no events, which is a property of the feed rather than the market.
Meanwhile a 2-day threshold books a model that had a quiet Tuesday as dead,
biasing *down*. Their relative magnitudes are unknown.

The fix costs only time. Once the archive holds several weeks of captures, death
is *observed*, present on day N and absent on day N+k, instead of inferred from a
truncated field. The estimator does not change; its input stops being biased.


## 10. What this cannot tell you

The limits are part of the result.

- **No daily history exists publicly.** The rankings feed returns trailing
  aggregates, and its `date` field is the model's last day with traffic, not a
  time index. Every time series in this repository begins the day the first
  snapshot was taken.
- **Four schema fields are dormant.** `total_native_tokens_cached`,
  `total_native_tokens_reasoning`, `total_tool_calls` and
  `requests_with_tool_call_errors` are present but zero for every model. They
  are ingested in case that changes; no conclusion rests on them.
- **Endpoint performance is a 30-minute sample**, not a daily aggregate.
- **Archetype cuts are declared, not discovered.** P:C at
  26.6 and 2.0, tokens per
  request at 18,607. They are chosen from the observed
  distribution and held fixed so labels stay comparable over time. Models near a
  boundary will flip; that is what section 5 measures.
- **Traffic is not users.** One agentic application can generate more tokens
  than a million chat sessions. Nothing here measures adoption.

---

*Pipeline: `orpulse ingest` → `orpulse build` → `orpulse report`.
Sources and methodology in [METHODOLOGY.md](METHODOLOGY.md).*

<!-- This file is a pure function of the marts: same data in, byte-identical
     file out. No wall-clock timestamp: CI asserts that the committed report
     matches what the committed data produces, and a clock would break that
     check. -->
