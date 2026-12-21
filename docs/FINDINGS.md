# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-21` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 845 model-variants, 1099.99 T
tokens and 48.63 B requests over the trailing 30 days.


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
| **agentic** | 115 | 903.59 T | 82.1% | 58.0 | 45,956 | large contexts, terse output, very large interactions |
| **conversational** | 320 | 168.82 T | 15.3% | 9.9 | 4,127 | moderate context per output token, human-sized interactions |
| **extractive** | 56 | 19.58 T | 1.8% | 46.8 | 4,520 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 213 | 7.74 T | 0.7% | — | 28 | insufficient data to classify |
| **output_heavy** | 141 | 264.46 B | 0.0% | 0.3 | 4,133 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **82.1% of all tokens**
while being 115 of 845 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
15.3%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,177.0 | 11,186 | 27.28 B | extractive |
| `upstage/solar-decide-20260928` | 1,648.5 | 4,025 | 5.28 B | extractive |
| `nvidia/nemotron-3.5-decision-8b-20261208` | 1,502.1 | 4,525 | 8.63 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,417.8 | 4,739 | 122.13 B | extractive |
| `baseten/elephant-1-20261021` | 1,199.7 | 2,657 | 36.99 B | extractive |
| `baseten/joey-1-20261029` | 708.4 | 1,355 | 15.83 B | extractive |
| `scaledown/toolcall-20261201` | 655.8 | 116,946 | 1.58 T | agentic |
| `baseten/mammoth-1-20261021` | 635.2 | 1,866 | 25.24 B | extractive |
| `perplexity/guardian-1-decider-20261216` | 553.4 | 2,469 | 7.35 B | extractive |
| `baseten/bison-1-20261120` | 532.0 | 1,417 | 25.75 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,177.0 tokens of context per token written, but its interactions
average only 11,186 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 655.8 tokens of context per token
written, in interactions averaging 116,946 tokens, which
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


Across 253 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.75** with a p25–p75 range of 0.52–0.92.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 14 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.62×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261214` | 6.04× | 82.94 B | 7 | conversational |
| `z-ai/glm-5.3-20260816` | 5.42× | 88.32 B | 125 | conversational |
| `openai/gpt-4o-2024-11-20` | 3.66× | 5.73 B | 761 | extractive |
| `minimax/minimax-m4-20261203` | 3.13× | 2.57 T | 18 | agentic |
| `meta/muse-ember-1.1-20261208` | 3.09× | 3.69 T | 13 | agentic |
| `openai/gpt-oss-20b` | 3.01× | 4.58 B | 503 | conversational |
| `openai/gpt-5.4-mini-20260317` | 2.76× | 397.86 B | 279 | extractive |
| `openai/gpt-5.6-sol-20260709` | 1.96× | 495.09 B | 165 | agentic |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `nvidia/nemotron-3-ultra-550b-a55b-20260604` | 0.00× | 16.82 T | 200 | agentic |
| `deepseek/deepseek-v4-flash-20260731` | 0.05× | 95.25 B | 143 | agentic |
| `scaledown/extract-20260928` | 0.05× | 22.02 B | 69 | conversational |
| `google/gemini-3.6-flash-20260721` | 0.08× | 1.60 B | 153 | conversational |
| `z-ai/glm-5.3-flash-20260826` | 0.08× | 70.10 B | 117 | conversational |
| `rekaai/reka-edge-2603` | 0.13× | 600.25 M | 276 | conversational |
| `google/gemini-3.1-flash-lite-20260507` | 0.14× | 31.79 B | 228 | conversational |
| `bytedance-seed/seed-2.0-lite-20260309` | 0.14× | 49.95 B | 286 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$564.2 M per month** across
502 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.1% | 44.7% | 6.27x |
| `openai` | 7.2% | 17.4% | 2.41x |
| `google` | 4.2% | 15.6% | 3.68x |
| `deepseek` | 49.9% | 9.3% | 0.19x |
| `z-ai` | 7.3% | 3.0% | 0.41x |
| `moonshotai` | 2.6% | 1.8% | 0.70x |
| `nvidia` | 3.1% | 1.3% | 0.42x |
| `tencent` | 6.9% | 1.2% | 0.18x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,268**, past the 2,500 mark competition authorities treat as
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
**6.63%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.54% |
| **extractive** | 1.66% |
| **conversational** | 1.43% |
| **output_heavy** | 1.20% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,356 endpoints serving multi-provider models,
**955 are dominated** (70.4%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 66 tok/s | Cohere | 47 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 70 tok/s | Cohere | 46 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 33 tok/s | Fireworks | 42 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 33 tok/s | Fireworks | 42 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 39 tok/s | Fireworks | 40 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 41 tok/s | Fireworks | 40 |
| `z-ai/glm-5.3-flash-20260826` | Baidu | $0.50 | 26 tok/s | Fireworks | 38 |
| `~z-ai/glm-flash-latest` | Baidu | $0.50 | 26 tok/s | Fireworks | 38 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-20` and `2026-12-21`,
**2.06%** of 632 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.70 | -1.12 to -0.27 | 0.320 | 106 | yes |
| **all** | request weighted | -0.33 | -0.80 to +0.13 | 0.031 | 484 | no |
| **conversational** | request weighted | -0.22 | -0.53 to +0.08 | 0.017 | 294 | no |
| **extractive** | request weighted | -0.26 | -0.62 to +0.11 | 0.049 | 29 | no |
| **output_heavy** | request weighted | -0.25 | -0.51 to +0.00 | 0.061 | 55 | no |
| **agentic** | unweighted | -0.28 | -0.60 to +0.04 | 0.028 | 106 | no |
| **all** | unweighted | -0.58 | -0.79 to -0.36 | 0.055 | 484 | yes |
| **conversational** | unweighted | -0.61 | -0.82 to -0.40 | 0.093 | 294 | yes |
| **extractive** | unweighted | -0.90 | -1.93 to +0.13 | 0.089 | 29 | no |
| **output_heavy** | unweighted | +0.15 | -0.86 to +1.15 | 0.002 | 55 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.28, interval
-0.60 to +0.04, straddling zero). Weighting by requests, the
elasticity is **-0.70** (-1.12 to -0.27) and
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
| ≥2 days silent | 78 | 428 | 91.7% | 88.4% |
| ≥3 days silent | 67 | 439 | 92.3% | 90.3% |
| ≥7 days silent | 59 | 447 | 93.3% | 91.3% |
| ≥14 days silent | 47 | 459 | 94.9% | 93.5% |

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
