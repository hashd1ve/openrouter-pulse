# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-18` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 836 model-variants, 1072.39 T
tokens and 49.10 B requests over the trailing 30 days.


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
| **agentic** | 112 | 868.98 T | 81.0% | 58.3 | 47,850 | large contexts, terse output, very large interactions |
| **conversational** | 313 | 176.07 T | 16.4% | 9.9 | 4,239 | moderate context per output token, human-sized interactions |
| **extractive** | 52 | 19.16 T | 1.8% | 68.3 | 4,836 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 210 | 7.88 T | 0.7% | — | 29 | insufficient data to classify |
| **output_heavy** | 149 | 305.85 B | 0.0% | 0.3 | 4,245 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **81.0% of all tokens**
while being 112 of 836 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
16.4%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,048.9 | 11,146 | 27.56 B | extractive |
| `upstage/solar-decide-20260928` | 1,649.4 | 4,378 | 6.02 B | extractive |
| `nvidia/nemotron-3.5-decision-8b-20261208` | 1,616.2 | 5,086 | 5.95 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,200.2 | 4,585 | 122.83 B | extractive |
| `baseten/elephant-1-20261021` | 1,154.0 | 2,598 | 35.92 B | extractive |
| `baseten/joey-1-20261029` | 688.5 | 1,360 | 15.55 B | extractive |
| `scaledown/toolcall-20261201` | 658.7 | 115,537 | 1.28 T | agentic |
| `baseten/mammoth-1-20261021` | 584.1 | 1,797 | 27.72 B | extractive |
| `baseten/bison-1-20261120` | 517.1 | 1,432 | 23.09 B | extractive |
| `perplexity/guardian-1-decider-20261216` | 471.0 | 2,297 | 4.42 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,048.9 tokens of context per token written, but its interactions
average only 11,146 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 658.7 tokens of context per token
written, in interactions averaging 115,537 tokens, which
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


Across 251 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.90** with a p25–p75 range of 0.71–1.14.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 12 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.88×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `deepseek/deepseek-v4-flash-20260731` | 17.78× | 50.52 B | 140 | agentic |
| `z-ai/glm-5.3-20260816` | 8.92× | 38.37 B | 122 | conversational |
| `google/gemini-3.1-flash-lite-20260507` | 8.51× | 34.15 B | 225 | conversational |
| `meta/muse-ember-1.1-20261208` | 6.80× | 1.19 T | 10 | agentic |
| `google/gemini-3.5-flash-lite-20260721` | 3.93× | 26.79 B | 150 | conversational |
| `openai/gpt-5.6-luna-20260709` | 3.35× | 25.67 B | 162 | extractive |
| `z-ai/glm-4.6-20251208` | 2.83× | 12.04 B | 375 | conversational |
| `mistralai/ministral-8b-2512` | 2.77× | 22.01 B | 381 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `rekaai/reka-edge-2603` | 0.06× | 780.82 M | 273 | extractive |
| `scaledown/extract-20260928` | 0.07× | 22.37 B | 66 | conversational |
| `google/gemini-3-flash-preview-20251217` | 0.08× | 1.51 B | 366 | conversational |
| `openai/gpt-6.2-astra-pro-20261117` | 0.13× | 110.12 B | 31 | agentic |
| `thinkingmachines/inkling-small-20260730` | 0.17× | 20.63 B | 141 | conversational |
| `inclusionai/ling-3.1-flash-20261002` | 0.17× | 280.71 B | 77 | conversational |
| `openai/gpt-6-luna-20260922` | 0.19× | 312.63 B | 87 | conversational |
| `amazon/ergo-1.0-20261201` | 0.24× | 6.52 T | 17 | agentic |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$558.9 M per month** across
497 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.4% | 45.2% | 6.14x |
| `openai` | 7.5% | 17.1% | 2.27x |
| `google` | 4.4% | 15.9% | 3.63x |
| `deepseek` | 48.3% | 8.7% | 0.18x |
| `z-ai` | 7.7% | 2.8% | 0.37x |
| `moonshotai` | 2.7% | 1.7% | 0.63x |
| `nvidia` | 3.3% | 1.4% | 0.41x |
| `tencent` | 6.9% | 1.3% | 0.18x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,252**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **53.8%** of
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
**6.23%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.71% |
| **extractive** | 1.86% |
| **conversational** | 1.45% |
| **output_heavy** | 1.35% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,328 endpoints serving multi-provider models,
**956 are dominated** (72.0%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `~deepseek/deepseek-flash-latest` | Chutes | $1.40 | 58 tok/s | Tenstorrent | 57 |
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 51 tok/s | DeepInfra | 47 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 24 tok/s | Fireworks | 41 |
| `deepseek/deepseek-v4.1-flash-20261017` | Crusoe | $2.40 | 116 tok/s | Hyperbolic | 41 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 80 tok/s | DeepInfra | 41 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 24 tok/s | Fireworks | 40 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 34 tok/s | Fireworks | 39 |
| `~deepseek/deepseek-flash-latest` | Alibaba | $1.20 | 132 tok/s | Together | 38 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-17` and `2026-12-18`,
**2.10%** of 620 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.65 | -1.03 to -0.27 | 0.272 | 103 | yes |
| **all** | request weighted | -0.30 | -0.67 to +0.08 | 0.025 | 477 | no |
| **conversational** | request weighted | -0.23 | -0.52 to +0.05 | 0.021 | 286 | no |
| **extractive** | request weighted | -0.12 | -0.83 to +0.59 | 0.005 | 26 | no |
| **output_heavy** | request weighted | -0.44 | -0.76 to -0.13 | 0.220 | 62 | yes |
| **agentic** | unweighted | -0.31 | -0.64 to +0.02 | 0.033 | 103 | no |
| **all** | unweighted | -0.52 | -0.73 to -0.31 | 0.045 | 477 | yes |
| **conversational** | unweighted | -0.63 | -0.85 to -0.42 | 0.098 | 286 | yes |
| **extractive** | unweighted | +0.04 | -0.57 to +0.65 | 0.000 | 26 | no |
| **output_heavy** | unweighted | -0.00 | -0.87 to +0.87 | 0.000 | 62 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.31, interval
-0.64 to +0.02, straddling zero). Weighting by requests, the
elasticity is **-0.65** (-1.03 to -0.27) and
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
| ≥2 days silent | 83 | 418 | 90.5% | 87.1% |
| ≥3 days silent | 73 | 428 | 91.8% | 88.5% |
| ≥7 days silent | 67 | 434 | 92.3% | 89.3% |
| ≥14 days silent | 41 | 460 | 94.2% | 92.7% |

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
