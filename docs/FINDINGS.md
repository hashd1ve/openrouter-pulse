# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-19` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 850 model-variants, 1090.42 T
tokens and 49.11 B requests over the trailing 30 days.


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
| **agentic** | 118 | 895.29 T | 82.1% | 57.5 | 44,825 | large contexts, terse output, very large interactions |
| **conversational** | 316 | 174.47 T | 16.0% | 9.5 | 4,097 | moderate context per output token, human-sized interactions |
| **extractive** | 51 | 12.52 T | 1.1% | 63.1 | 4,474 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 218 | 7.83 T | 0.7% | — | 27 | insufficient data to classify |
| **output_heavy** | 147 | 307.03 B | 0.0% | 0.3 | 4,209 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **82.1% of all tokens**
while being 118 of 850 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
16.0%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,071.5 | 11,255 | 27.51 B | extractive |
| `nvidia/nemotron-3.5-decision-8b-20261208` | 1,690.1 | 5,502 | 7.38 B | extractive |
| `upstage/solar-decide-20260928` | 1,590.4 | 3,951 | 5.57 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,199.8 | 4,611 | 123.14 B | extractive |
| `baseten/elephant-1-20261021` | 1,176.0 | 2,630 | 36.54 B | extractive |
| `baseten/joey-1-20261029` | 705.5 | 1,346 | 15.79 B | extractive |
| `scaledown/toolcall-20261201` | 655.2 | 115,958 | 1.39 T | agentic |
| `baseten/mammoth-1-20261021` | 587.4 | 1,818 | 27.19 B | extractive |
| `baseten/bison-1-20261120` | 521.3 | 1,431 | 23.82 B | extractive |
| `perplexity/guardian-1-decider-20261216` | 511.0 | 2,399 | 5.77 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,071.5 tokens of context per token written, but its interactions
average only 11,255 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 655.2 tokens of context per token
written, in interactions averaging 115,958 tokens, which
is 10× larger.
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


Across 252 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.79** with a p25–p75 range of 0.58–0.98.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 13 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.76×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `z-ai/glm-5.3-20260816` | 9.36× | 54.76 B | 123 | conversational |
| `meta/muse-ember-1.1-20261208` | 4.57× | 2.02 T | 11 | agentic |
| `minimax/minimax-m4-20261203` | 4.17× | 1.73 T | 16 | agentic |
| `deepseek/deepseek-v4-flash-20260731` | 2.71× | 73.55 B | 141 | agentic |
| `z-ai/glm-4.6-20251208` | 2.66× | 13.38 B | 376 | conversational |
| `openai/gpt-6.2-sol-pro-20261117` | 2.59× | 120.03 B | 32 | agentic |
| `deepseek/deepseek-v4.1-flash-20260910` | 2.20× | 41.61 B | 100 | output_heavy |
| `bytedance-seed/seed-2.0-mini-20260224` | 2.01× | 17.76 B | 296 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `scaledown/extract-20260928` | 0.04× | 22.33 B | 67 | conversational |
| `rekaai/reka-edge-2603` | 0.07× | 716.52 M | 274 | extractive |
| `qwen/qwen3.5-122b-a10b-20260224` | 0.10× | 37.40 B | 297 | conversational |
| `openai/gpt-6.2-astra-pro-20261117` | 0.14× | 106.74 B | 32 | agentic |
| `google/gemini-3.1-flash-lite-20260507` | 0.19× | 32.70 B | 226 | conversational |
| `reflection/beam-1.0-501b-a23b-20261016` | 0.19× | 277.85 B | 64 | agentic |
| `tencent/hy4-20261104` | 0.23× | 4.98 T | 45 | agentic |
| `z-ai/glm-5.3-flashx-legal-20261102` | 0.23× | 82.22 B | 47 | agentic |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$573.1 M per month** across
502 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.3% | 44.3% | 6.10x |
| `openai` | 7.4% | 16.9% | 2.29x |
| `google` | 4.3% | 15.7% | 3.62x |
| `deepseek` | 49.1% | 10.3% | 0.21x |
| `z-ai` | 7.6% | 2.9% | 0.38x |
| `moonshotai` | 2.6% | 1.6% | 0.63x |
| `nvidia` | 3.2% | 1.3% | 0.41x |
| `tencent` | 6.9% | 1.2% | 0.18x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,274**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **54.0%** of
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
**6.40%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.37% |
| **extractive** | 1.72% |
| **conversational** | 1.46% |
| **output_heavy** | 1.33% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,258 endpoints serving multi-provider models,
**879 are dominated** (69.9%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 49 tok/s | DeepInfra | 49 |
| `deepseek/deepseek-v4.1-flash-20261214` | Alibaba | $1.20 | 112 tok/s | Relace | 46 |
| `~deepseek/deepseek-flash-latest` | Alibaba | $1.20 | 112 tok/s | Relace | 46 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 86 tok/s | DeepInfra | 43 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 30 tok/s | Fireworks | 42 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 30 tok/s | Fireworks | 42 |
| `z-ai/glm-5.3-flash-20260826` | Baidu | $0.50 | 31 tok/s | Fireworks | 37 |
| `~z-ai/glm-flash-latest` | Baidu | $0.50 | 31 tok/s | Fireworks | 37 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-18` and `2026-12-19`,
**1.92%** of 626 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.62 | -1.00 to -0.24 | 0.232 | 108 | yes |
| **all** | request weighted | -0.27 | -0.63 to +0.09 | 0.020 | 482 | no |
| **conversational** | request weighted | -0.22 | -0.50 to +0.07 | 0.018 | 289 | no |
| **extractive** | request weighted | +0.00 | -1.07 to +1.08 | 0.000 | 25 | no |
| **output_heavy** | request weighted | -0.48 | -0.79 to -0.16 | 0.265 | 60 | yes |
| **agentic** | unweighted | -0.32 | -0.64 to -0.01 | 0.035 | 108 | yes |
| **all** | unweighted | -0.56 | -0.77 to -0.34 | 0.049 | 482 | yes |
| **conversational** | unweighted | -0.64 | -0.86 to -0.43 | 0.103 | 289 | yes |
| **extractive** | unweighted | -0.02 | -0.81 to +0.78 | 0.000 | 25 | no |
| **output_heavy** | unweighted | +0.01 | -0.89 to +0.91 | 0.000 | 60 | no |

**Agentic traffic, both ways.** Counting models equally, the elasticity is
-0.32 (-0.64 to -0.01); weighting by requests it is
**-0.62** (-1.00 to -0.24). The reversal this section
looks for, models indifferent to price while their volume is not, needs the first
interval to straddle zero and the second to clear it. In this capture
both clear zero.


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
| ≥2 days silent | 80 | 429 | 90.1% | 87.5% |
| ≥3 days silent | 74 | 435 | 91.2% | 88.6% |
| ≥7 days silent | 65 | 444 | 92.7% | 90.1% |
| ≥14 days silent | 52 | 457 | 94.3% | 92.2% |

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
