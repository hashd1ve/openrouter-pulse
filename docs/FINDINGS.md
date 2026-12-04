# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-04` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 782 model-variants, 926.20 T
tokens and 45.19 B requests over the trailing 30 days.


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
| **agentic** | 102 | 752.28 T | 81.2% | 60.3 | 53,384 | large contexts, terse output, very large interactions |
| **conversational** | 323 | 149.65 T | 16.2% | 10.2 | 4,367 | moderate context per output token, human-sized interactions |
| **extractive** | 45 | 17.86 T | 1.9% | 61.0 | 4,777 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 187 | 6.17 T | 0.7% | — | 31 | insufficient data to classify |
| **output_heavy** | 125 | 246.16 B | 0.0% | 0.3 | 4,404 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **81.2% of all tokens**
while being 102 of 782 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
16.2%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 4,703.8 | 10,362 | 27.84 B | extractive |
| `upstage/solar-decide-20260928` | 1,602.6 | 3,742 | 5.58 B | extractive |
| `upstage/solar-decide-flash-20261008` | 1,522.6 | 2,913 | 4.30 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,030.8 | 4,076 | 163.70 B | extractive |
| `scaledown/toolcall-20261201` | 886.3 | 128,172 | 229.14 B | agentic |
| `baseten/mammoth-1-20261021` | 481.1 | 1,034 | 36.77 B | extractive |
| `baseten/joey-1-20261029` | 480.8 | 570 | 29.20 B | extractive |
| `baseten/bison-1-20261120` | 440.5 | 1,296 | 9.71 B | extractive |
| `baseten/groundhog-1-20261120` | 423.8 | 1,152 | 4.36 B | extractive |
| `togethercomputer/tev1-4b-experimental-20260923` | 422.9 | 1,764 | 2.30 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
4,703.8 tokens of context per token written, but its interactions
average only 10,362 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 886.3 tokens of context per token
written, in interactions averaging 128,172 tokens, which
is 12× larger.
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


Across 254 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.94** with a p25–p75 range of 0.70–1.21.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 16 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.52×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `z-ai/glm-5.3-flash-20260826` | 6.01× | 41.96 B | 100 | conversational |
| `upstage/solar-mini-4-5-20261125` | 5.97× | 349.14 B | 10 | agentic |
| `inclusionai/ling-3.1-flash-20261002` | 4.38× | 340.46 B | 63 | conversational |
| `reflection/beam-1.0-501b-a23b-20261016` | 4.23× | 317.04 B | 49 | agentic |
| `deepseek/deepseek-v4.1-flash-20261017` | 3.69× | 111.14 B | 48 | conversational |
| `google/gemini-3.1-flash-lite-20260507` | 3.55× | 24.87 B | 211 | conversational |
| `upstage/solar-pro4-20260810` | 2.93× | 623.38 B | 116 | extractive |
| `qwen/qwen3.6-27b-20260422` | 2.93× | 60.50 B | 221 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `bytedance-seed/seed-2.0-lite-20260309` | 0.08× | 50.88 B | 269 | conversational |
| `scaledown/extract-20260928` | 0.12× | 22.96 B | 52 | conversational |
| `thinkingmachines/inkling-small-20260730` | 0.12× | 41.38 B | 127 | conversational |
| `openai/gpt-oss-120b` | 0.13× | 2.47 B | 486 | conversational |
| `particle-ai/particle-1-20261027` | 0.14× | 1.95 T | 37 | agentic |
| `openai/gpt-3.5-turbo-0613` | 0.14× | 725.09 M | 1,044 | conversational |
| `ricursiveai/ripple-65b-preview-20261104` | 0.14× | 33.97 B | 30 | conversational |
| `tencent/hy-mt2-30b-a3b-20260521` | 0.15× | 5.13 B | 106 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$445.3 M per month** across
494 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.3% | 46.5% | 6.40x |
| `openai` | 8.4% | 18.5% | 2.21x |
| `google` | 4.4% | 16.5% | 3.79x |
| `deepseek` | 46.7% | 3.7% | 0.08x |
| `z-ai` | 8.3% | 2.7% | 0.32x |
| `nvidia` | 4.0% | 2.5% | 0.62x |
| `moonshotai` | 2.6% | 1.9% | 0.74x |
| `tencent` | 6.7% | 1.6% | 0.24x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,360**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **54.8%** of
the value against 17.2% of the tokens.

The Gini coefficient across models is **0.935** by tokens
and **0.939** by value. Both are extreme; a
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
**5.98%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.72% |
| **extractive** | 1.79% |
| **output_heavy** | 1.67% |
| **conversational** | 1.54% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,241 endpoints serving multi-provider models,
**856 are dominated** (69.0%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 58 tok/s | Sail Research | 44 |
| `~deepseek/deepseek-flash-latest` | Near AI | $1.20 | 58 tok/s | Sail Research | 44 |
| `deepseek/deepseek-v4.1-flash-20261017` | Venice | $1.20 | 95 tok/s | DeepInfra | 34 |
| `~deepseek/deepseek-flash-latest` | Venice | $1.20 | 95 tok/s | DeepInfra | 34 |
| `deepseek/deepseek-v4.1-flash-20261017` | Chutes | $1.07 | 52 tok/s | Sail Research | 34 |
| `~deepseek/deepseek-flash-latest` | Chutes | $1.07 | 52 tok/s | Sail Research | 34 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 97 tok/s | DeepInfra | 32 |
| `~deepseek/deepseek-flash-latest` | Google | $1.20 | 97 tok/s | DeepInfra | 32 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-03` and `2026-12-04`,
**1.69%** of 591 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.83 | -1.22 to -0.44 | 0.507 | 93 | yes |
| **all** | request weighted | -0.55 | -1.16 to +0.05 | 0.089 | 471 | no |
| **conversational** | request weighted | -0.33 | -0.63 to -0.03 | 0.041 | 299 | yes |
| **extractive** | request weighted | +0.15 | -0.47 to +0.78 | 0.010 | 26 | no |
| **output_heavy** | request weighted | -0.16 | -0.40 to +0.08 | 0.032 | 53 | no |
| **agentic** | unweighted | -0.27 | -0.63 to +0.10 | 0.022 | 93 | no |
| **all** | unweighted | -0.43 | -0.65 to -0.21 | 0.032 | 471 | yes |
| **conversational** | unweighted | -0.61 | -0.84 to -0.38 | 0.085 | 299 | yes |
| **extractive** | unweighted | -0.25 | -1.24 to +0.73 | 0.013 | 26 | no |
| **output_heavy** | unweighted | -0.02 | -0.68 to +0.64 | 0.000 | 53 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.27, interval
-0.63 to +0.10, straddling zero). Weighting by requests, the
elasticity is **-0.83** (-1.22 to -0.44) and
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
| ≥2 days silent | 80 | 416 | 89.4% | 83.3% |
| ≥3 days silent | 72 | 424 | 90.1% | 84.2% |
| ≥7 days silent | 50 | 446 | 92.8% | 87.7% |
| ≥14 days silent | 35 | 461 | 95.3% | 90.8% |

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
