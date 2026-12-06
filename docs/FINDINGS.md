# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-06` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 779 model-variants, 928.79 T
tokens and 45.47 B requests over the trailing 30 days.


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
| **agentic** | 101 | 753.86 T | 81.2% | 60.9 | 52,372 | large contexts, terse output, very large interactions |
| **conversational** | 318 | 151.36 T | 16.3% | 10.0 | 4,413 | moderate context per output token, human-sized interactions |
| **extractive** | 43 | 16.96 T | 1.8% | 60.1 | 4,518 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 186 | 6.33 T | 0.7% | — | 35 | insufficient data to classify |
| **output_heavy** | 131 | 268.66 B | 0.0% | 0.3 | 4,368 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **81.2% of all tokens**
while being 101 of 779 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
16.3%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,002.3 | 10,455 | 27.40 B | extractive |
| `upstage/solar-decide-20260928` | 1,653.2 | 4,027 | 5.52 B | extractive |
| `upstage/solar-decide-flash-20261008` | 1,610.9 | 3,484 | 3.68 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,014.0 | 4,239 | 154.31 B | extractive |
| `scaledown/toolcall-20261201` | 757.8 | 117,007 | 380.32 B | agentic |
| `baseten/joey-1-20261029` | 528.7 | 644 | 26.72 B | extractive |
| `baseten/mammoth-1-20261021` | 518.0 | 1,251 | 35.03 B | extractive |
| `baseten/bison-1-20261120` | 451.9 | 1,344 | 11.87 B | extractive |
| `togethercomputer/tev1-4b-experimental-20260923` | 446.6 | 1,915 | 2.24 B | extractive |
| `baseten/elephant-1-20261021` | 428.0 | 654 | 23.48 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,002.3 tokens of context per token written, but its interactions
average only 10,455 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 757.8 tokens of context per token
written, in interactions averaging 117,007 tokens, which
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


Across 248 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.70** with a p25–p75 range of 0.48–0.92.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 14 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.50×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `google/gemini-3-flash-preview-20251217` | 6.04× | 790.49 M | 354 | conversational |
| `anthropic/claude-4.5-sonnet-20250929` | 4.48× | 289.84 B | 433 | conversational |
| `upstage/solar-mini-4-5-20261125` | 3.76× | 872.14 B | 12 | agentic |
| `google/gemini-4-argon-20261013` | 2.88× | 9.12 B | 54 | conversational |
| `qwen/qwen3-14b-04-28` | 2.84× | 17.00 B | 587 | conversational |
| `thinkingmachines/inkling-2-small-20261107` | 2.67× | 2.64 T | 27 | agentic |
| `upstage/solar-pro4-20260810` | 2.54× | 708.69 B | 118 | agentic |
| `qwen/qwen3.5-122b-a10b-20260224` | 2.35× | 32.68 B | 284 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `ricursiveai/ripple-65b-preview-20261104` | 0.01× | 32.86 B | 32 | conversational |
| `openai/gpt-3.5-turbo-0613` | 0.01× | 701.91 M | 1,046 | conversational |
| `nvidia/nemotron-3.5-super-vl-20261015` | 0.06× | 1.77 T | 52 | conversational |
| `google/gemini-3.1-flash-lite-20260507` | 0.09× | 25.94 B | 213 | conversational |
| `scaledown/extract-20260928` | 0.11× | 23.03 B | 54 | conversational |
| `thinkingmachines/inkling-small-20260730` | 0.13× | 39.45 B | 129 | conversational |
| `bytedance-seed/seed-2-1-turbo-20260810` | 0.14× | 25.72 B | 116 | conversational |
| `google/gemini-3.7-flash-20260813` | 0.15× | 1.70 B | 115 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$452.9 M per month** across
492 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.3% | 46.3% | 6.35x |
| `openai` | 8.3% | 18.2% | 2.19x |
| `google` | 4.4% | 16.7% | 3.77x |
| `deepseek` | 46.4% | 3.6% | 0.08x |
| `z-ai` | 8.2% | 2.7% | 0.33x |
| `nvidia` | 3.9% | 2.5% | 0.62x |
| `tencent` | 6.9% | 2.2% | 0.32x |
| `moonshotai` | 2.6% | 1.9% | 0.72x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,336**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **54.6%** of
the value against 17.2% of the tokens.

The Gini coefficient across models is **0.935** by tokens
and **0.939** by value. Both are extreme; a
national income distribution above 0.6 is considered severe.


### The sticker price is not the price

Traffic is overwhelmingly prompt-heavy, and prompt tokens cost less than
completions. Blended across each model's real token mix, the price actually paid
per token is a median **0.34x** the headline output price, so the
sticker overstates unit cost by about **2.9x**.

Anyone comparing models on `$/M output` is getting this wrong.


## 5. The context window arms race is mostly unused

Dividing mean tokens per request by the advertised context length asks how much
of the window the traffic actually touches. Token-weighted across the market:
**6.03%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.74% |
| **extractive** | 1.75% |
| **conversational** | 1.58% |
| **output_heavy** | 1.42% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,153 endpoints serving multi-provider models,
**797 are dominated** (69.1%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `~deepseek/deepseek-flash-latest` | Near AI | $1.20 | 52 tok/s | DeepInfra | 43 |
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 52 tok/s | DeepInfra | 42 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 21 tok/s | Relace | 35 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 21 tok/s | Relace | 35 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 102 tok/s | DeepInfra | 35 |
| `~deepseek/deepseek-flash-latest` | Google | $1.20 | 102 tok/s | DeepInfra | 34 |
| `z-ai/glm-5.3-flash-20260826` | Baidu | $0.50 | 37 tok/s | Pareto Inference | 30 |
| `~z-ai/glm-flash-latest` | Baidu | $0.50 | 37 tok/s | Pareto Inference | 30 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-05` and `2026-12-06`,
**1.18%** of 592 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.83 | -1.24 to -0.41 | 0.476 | 91 | yes |
| **all** | request weighted | -0.52 | -1.10 to +0.06 | 0.080 | 468 | no |
| **conversational** | request weighted | -0.30 | -0.58 to -0.02 | 0.037 | 295 | yes |
| **extractive** | request weighted | +0.19 | -0.56 to +0.94 | 0.013 | 24 | no |
| **output_heavy** | request weighted | -0.15 | -0.50 to +0.20 | 0.029 | 58 | no |
| **agentic** | unweighted | -0.30 | -0.64 to +0.04 | 0.032 | 91 | no |
| **all** | unweighted | -0.48 | -0.71 to -0.26 | 0.039 | 468 | yes |
| **conversational** | unweighted | -0.57 | -0.80 to -0.33 | 0.070 | 295 | yes |
| **extractive** | unweighted | -0.32 | -1.46 to +0.82 | 0.019 | 24 | no |
| **output_heavy** | unweighted | -0.44 | -1.10 to +0.22 | 0.033 | 58 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.30, interval
-0.64 to +0.04, straddling zero). Weighting by requests, the
elasticity is **-0.83** (-1.24 to -0.41) and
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
| ≥2 days silent | 83 | 410 | 88.8% | 83.5% |
| ≥3 days silent | 76 | 417 | 89.8% | 84.5% |
| ≥7 days silent | 47 | 446 | 92.7% | 88.6% |
| ≥14 days silent | 31 | 462 | 95.1% | 91.7% |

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
