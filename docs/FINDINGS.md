# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-17` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 830 model-variants, 1058.35 T
tokens and 49.20 B requests over the trailing 30 days.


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
| **agentic** | 111 | 855.00 T | 80.8% | 59.9 | 47,786 | large contexts, terse output, very large interactions |
| **conversational** | 315 | 176.72 T | 16.7% | 9.9 | 4,284 | moderate context per output token, human-sized interactions |
| **extractive** | 49 | 18.53 T | 1.8% | 62.5 | 5,402 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 206 | 7.80 T | 0.7% | — | 31 | insufficient data to classify |
| **output_heavy** | 149 | 305.00 B | 0.0% | 0.3 | 4,283 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **80.8% of all tokens**
while being 111 of 830 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
16.7%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,085.8 | 11,224 | 27.85 B | extractive |
| `upstage/solar-decide-20260928` | 1,709.1 | 4,674 | 6.23 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,191.3 | 4,512 | 122.10 B | extractive |
| `baseten/elephant-1-20261021` | 1,133.8 | 2,583 | 35.29 B | extractive |
| `baseten/joey-1-20261029` | 737.9 | 1,414 | 17.42 B | extractive |
| `scaledown/toolcall-20261201` | 657.2 | 115,200 | 1.20 T | agentic |
| `baseten/mammoth-1-20261021` | 565.6 | 1,808 | 27.62 B | extractive |
| `baseten/bison-1-20261120` | 511.4 | 1,433 | 22.11 B | extractive |
| `microsoft/microsoft-decision-1.1-20261117` | 396.5 | 1,132 | 178.41 B | extractive |
| `perplexity/pplx-decider-flash-v1.3-20261112` | 378.8 | 4,131 | 139.24 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,085.8 tokens of context per token written, but its interactions
average only 11,224 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 657.2 tokens of context per token
written, in interactions averaging 115,200 tokens, which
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
median of **0.92** with a p25–p75 range of 0.67–1.19.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 12 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.94×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `meta/muse-ember-1.1-20261208` | 15.17× | 410.08 B | 9 | agentic |
| `deepseek/deepseek-v4-flash-20260731` | 12.88× | 22.68 B | 139 | conversational |
| `nvidia/nemotron-3-ultra-550b-a55b-20260604` | 6.42× | 251.74 B | 196 | agentic |
| `google/gemini-3.5-flash-lite-20260721` | 4.06× | 24.33 B | 149 | conversational |
| `z-ai/glm-5.4-20261202` | 3.80× | 4.97 T | 15 | agentic |
| `bytedance-seed/seed-2.0-mini-20260224` | 2.41× | 16.67 B | 294 | conversational |
| `openai/gpt-4.1-nano-2025-04-14` | 2.06× | 74.19 B | 612 | conversational |
| `openai/gpt-5.4-mini-20260317` | 2.06× | 328.78 B | 275 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `scaledown/extract-20260928` | 0.04× | 22.49 B | 65 | conversational |
| `meta/muse-spark-1.3-contributor-20260902` | 0.05× | 13.38 T | 106 | agentic |
| `rekaai/reka-edge-2603` | 0.06× | 829.03 M | 272 | extractive |
| `google/gemini-3.6-flash-20260721` | 0.09× | 1.56 B | 149 | conversational |
| `meta/muse-spark-1.2-contributor-20260805` | 0.11× | 120.00 B | 118 | conversational |
| `inclusionai/ling-3.1-flash-20261002` | 0.17× | 291.27 B | 76 | conversational |
| `thinkingmachines/inkling-small-20260730` | 0.22× | 20.73 B | 140 | conversational |
| `amazon/ergo-1.0-20261201` | 0.22× | 6.44 T | 16 | agentic |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$538.8 M per month** across
497 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.4% | 46.6% | 6.28x |
| `openai` | 7.6% | 17.3% | 2.28x |
| `google` | 4.4% | 16.6% | 3.74x |
| `deepseek` | 46.4% | 5.2% | 0.11x |
| `z-ai` | 7.8% | 3.0% | 0.39x |
| `moonshotai` | 2.7% | 1.7% | 0.65x |
| `nvidia` | 3.3% | 1.4% | 0.42x |
| `tencent` | 7.0% | 1.3% | 0.19x |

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
**6.10%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.89% |
| **extractive** | 1.80% |
| **conversational** | 1.46% |
| **output_heavy** | 1.38% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,292 endpoints serving multi-provider models,
**933 are dominated** (72.2%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 50 tok/s | Ambient | 46 |
| `deepseek/deepseek-v4.1-flash-20261017` | Crusoe | $2.40 | 110 tok/s | DeepInfra | 42 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 74 tok/s | ModelRun | 41 |
| `z-ai/glm-5.3-20260816` | Doubleword | $6.60 | 60 tok/s | Ionstream | 41 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 37 tok/s | Fireworks | 38 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 37 tok/s | Fireworks | 38 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 40 tok/s | Fireworks | 37 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 40 tok/s | Fireworks | 37 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-16` and `2026-12-17`,
**2.92%** of 617 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.77 | -1.19 to -0.34 | 0.397 | 104 | yes |
| **all** | request weighted | -0.46 | -1.00 to +0.08 | 0.058 | 477 | no |
| **conversational** | request weighted | -0.26 | -0.56 to +0.05 | 0.025 | 289 | no |
| **extractive** | request weighted | +0.04 | -0.49 to +0.57 | 0.001 | 22 | no |
| **output_heavy** | request weighted | -0.40 | -0.73 to -0.08 | 0.179 | 62 | yes |
| **agentic** | unweighted | -0.37 | -0.72 to -0.02 | 0.043 | 104 | yes |
| **all** | unweighted | -0.51 | -0.73 to -0.30 | 0.045 | 477 | yes |
| **conversational** | unweighted | -0.67 | -0.88 to -0.46 | 0.110 | 289 | yes |
| **extractive** | unweighted | +0.06 | -0.62 to +0.74 | 0.001 | 22 | no |
| **output_heavy** | unweighted | +0.07 | -0.77 to +0.90 | 0.001 | 62 | no |

**Agentic traffic, both ways.** Counting models equally, the elasticity is
-0.37 (-0.72 to -0.02); weighting by requests it is
**-0.77** (-1.19 to -0.34). The reversal this section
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
| ≥2 days silent | 73 | 426 | 91.8% | 88.5% |
| ≥3 days silent | 70 | 429 | 92.1% | 88.7% |
| ≥7 days silent | 61 | 438 | 92.6% | 89.6% |
| ≥14 days silent | 41 | 458 | 94.2% | 92.7% |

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
