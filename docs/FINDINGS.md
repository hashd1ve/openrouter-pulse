# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-02` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 767 model-variants, 912.05 T
tokens and 44.63 B requests over the trailing 30 days.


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
| **agentic** | 99 | 737.91 T | 80.9% | 60.3 | 51,558 | large contexts, terse output, very large interactions |
| **conversational** | 316 | 149.35 T | 16.4% | 10.3 | 4,158 | moderate context per output token, human-sized interactions |
| **extractive** | 46 | 18.58 T | 2.0% | 56.2 | 5,444 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 179 | 5.88 T | 0.6% | — | 33 | insufficient data to classify |
| **output_heavy** | 127 | 336.59 B | 0.0% | 0.3 | 4,421 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **80.9% of all tokens**
while being 99 of 767 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
16.4%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,124.3 | 11,115 | 31.38 B | extractive |
| `upstage/solar-decide-20260928` | 1,601.2 | 3,776 | 6.07 B | extractive |
| `upstage/solar-decide-flash-20261008` | 1,510.8 | 2,918 | 4.26 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,030.4 | 3,838 | 152.75 B | extractive |
| `baseten/mammoth-1-20261021` | 472.9 | 937 | 35.66 B | extractive |
| `baseten/joey-1-20261029` | 461.0 | 528 | 29.71 B | extractive |
| `baseten/groundhog-1-20261120` | 456.6 | 1,318 | 3.48 B | extractive |
| `baseten/bison-1-20261120` | 434.0 | 1,420 | 7.68 B | extractive |
| `perplexity/pplx-decider-v1.2-20261016` | 429.7 | 1,965 | 1.95 T | extractive |
| `togethercomputer/tev1-4b-experimental-20260923` | 419.3 | 2,022 | 2.92 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,124.3 tokens of context per token written, but its interactions
average only 11,115 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `thinkingmachines/inkling-small-20260730`: 182.7 tokens of context per token
written, in interactions averaging 67,368 tokens, which
is 6× larger.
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


Across 260 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **1.00** with a p25–p75 range of 0.76–1.28.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 17 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.36×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `openai/gpt-6-sol-20260922` | 15.18× | 1.68 B | 71 | conversational |
| `mistralai/mistral-medium-3.5-20260430` | 8.76× | 19.58 B | 216 | conversational |
| `google/gemini-3.5-flash-lite-20260721` | 3.55× | 3.23 B | 134 | conversational |
| `z-ai/glm-5.3-flash-20260826` | 3.48× | 30.41 B | 98 | conversational |
| `qwen/qwen3.6-27b-20260422` | 3.37× | 55.73 B | 219 | conversational |
| `mistralai/ministral-3b-2512` | 3.30× | 25.11 B | 365 | conversational |
| `google/gemini-3-flash-preview-20251217` | 2.95× | 624.07 M | 350 | conversational |
| `inclusionai/ling-3.0-flash-vl-20260910` | 2.70× | 15.60 B | 83 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `stepfun/step-5-preview-20261008` | 0.01× | 401.86 B | 55 | extractive |
| `ricursiveai/ripple-65b-preview-20261104` | 0.06× | 33.47 B | 28 | conversational |
| `tencent/hy4-preview-20260827` | 0.07× | 1.88 T | 96 | agentic |
| `openai/gpt-6-luna-20260922` | 0.09× | 281.29 B | 71 | conversational |
| `thinkingmachines/inkling-small-20260730` | 0.18× | 41.03 B | 125 | conversational |
| `tencent/hy-mt2-30b-a3b-20260521` | 0.20× | 5.55 B | 104 | conversational |
| `moonshotai/kimi-k2-0905` | 0.22× | 10.95 B | 454 | conversational |
| `openai/gpt-5.6-luna-20260709` | 0.27× | 36.98 B | 146 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$430.5 M per month** across
490 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.2% | 46.6% | 6.49x |
| `openai` | 8.5% | 18.7% | 2.20x |
| `google` | 4.2% | 15.9% | 3.76x |
| `deepseek` | 46.7% | 3.8% | 0.08x |
| `z-ai` | 8.5% | 2.7% | 0.32x |
| `nvidia` | 4.0% | 2.5% | 0.62x |
| `moonshotai` | 2.7% | 2.0% | 0.75x |
| `tencent` | 6.6% | 1.8% | 0.28x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,370**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **54.9%** of
the value against 17.2% of the tokens.

The Gini coefficient across models is **0.935** by tokens
and **0.939** by value. Both are extreme; a
national income distribution above 0.6 is considered severe.


### The sticker price is not the price

Traffic is overwhelmingly prompt-heavy, and prompt tokens cost less than
completions. Blended across each model's real token mix, the price actually paid
per token is a median **0.34x** the headline output price, so the
sticker overstates unit cost by about **3.0x**.

Anyone comparing models on `$/M output` is getting this wrong.


## 5. The context window arms race is mostly unused

Dividing mean tokens per request by the advertised context length asks how much
of the window the traffic actually touches. Token-weighted across the market:
**5.84%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 5.90% |
| **extractive** | 1.84% |
| **conversational** | 1.57% |
| **output_heavy** | 1.50% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,223 endpoints serving multi-provider models,
**870 are dominated** (71.1%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Nebius | $1.20 | 71 tok/s | DeepInfra | 40 |
| `~deepseek/deepseek-flash-latest` | Nebius | $1.20 | 68 tok/s | DeepInfra | 39 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 10 tok/s | Relace | 35 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 10 tok/s | Relace | 35 |
| `z-ai/glm-5.3-20260816` | SambaNova | $4.40 | 25 tok/s | Relace | 35 |
| `~z-ai/glm-latest` | SambaNova | $4.40 | 27 tok/s | Relace | 35 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 11 tok/s | Relace | 34 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 10 tok/s | Relace | 34 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-11-30` and `2026-12-02`,
**3.62%** of 580 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.83 | -1.22 to -0.45 | 0.510 | 91 | yes |
| **all** | request weighted | -0.52 | -1.11 to +0.08 | 0.080 | 469 | no |
| **conversational** | request weighted | -0.31 | -0.60 to -0.02 | 0.037 | 293 | yes |
| **extractive** | request weighted | -0.05 | -0.66 to +0.55 | 0.001 | 27 | no |
| **output_heavy** | request weighted | -0.59 | -0.92 to -0.27 | 0.426 | 58 | yes |
| **agentic** | unweighted | -0.32 | -0.66 to +0.03 | 0.033 | 91 | no |
| **all** | unweighted | -0.44 | -0.66 to -0.22 | 0.033 | 469 | yes |
| **conversational** | unweighted | -0.62 | -0.86 to -0.39 | 0.087 | 293 | yes |
| **extractive** | unweighted | -0.24 | -1.16 to +0.68 | 0.012 | 27 | no |
| **output_heavy** | unweighted | -0.22 | -0.79 to +0.34 | 0.009 | 58 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.32, interval
-0.66 to +0.03, straddling zero). Weighting by requests, the
elasticity is **-0.83** (-1.22 to -0.45) and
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
| ≥2 days silent | 74 | 418 | 89.0% | 83.6% |
| ≥3 days silent | 61 | 431 | 91.0% | 86.1% |
| ≥7 days silent | 49 | 443 | 93.0% | 87.9% |
| ≥14 days silent | 30 | 462 | 96.1% | 92.4% |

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
