# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-22` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 861 model-variants, 1102.82 T
tokens and 48.97 B requests over the trailing 30 days.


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
| **agentic** | 119 | 905.32 T | 82.1% | 57.1 | 46,006 | large contexts, terse output, very large interactions |
| **conversational** | 327 | 169.54 T | 15.4% | 10.0 | 4,222 | moderate context per output token, human-sized interactions |
| **extractive** | 51 | 19.90 T | 1.8% | 56.1 | 3,918 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 220 | 7.80 T | 0.7% | — | 29 | insufficient data to classify |
| **output_heavy** | 144 | 268.46 B | 0.0% | 0.3 | 3,847 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **82.1% of all tokens**
while being 119 of 861 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
15.4%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,163.4 | 11,110 | 26.89 B | extractive |
| `upstage/solar-decide-20260928` | 1,636.9 | 4,008 | 5.30 B | extractive |
| `nvidia/nemotron-3.5-decision-8b-20261208` | 1,475.6 | 4,413 | 9.05 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,375.2 | 4,752 | 122.71 B | extractive |
| `baseten/elephant-1-20261021` | 1,191.4 | 2,640 | 36.76 B | extractive |
| `baseten/joey-1-20261029` | 705.0 | 1,348 | 15.86 B | extractive |
| `scaledown/toolcall-20261201` | 650.7 | 116,679 | 1.69 T | agentic |
| `baseten/mammoth-1-20261021` | 611.3 | 1,850 | 23.96 B | extractive |
| `perplexity/guardian-1-decider-20261216` | 545.9 | 2,350 | 8.13 B | extractive |
| `baseten/bison-1-20261120` | 536.8 | 1,410 | 26.16 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,163.4 tokens of context per token written, but its interactions
average only 11,110 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 650.7 tokens of context per token
written, in interactions averaging 116,679 tokens, which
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


Across 255 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.88** with a p25–p75 range of 0.63–1.07.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 15 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.58×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `z-ai/glm-5.3-20260816` | 7.72× | 106.70 B | 126 | conversational |
| `mistralai/voxtral-small-24b-2507` | 3.02× | 624.69 M | 418 | conversational |
| `meta/muse-ember-1.1-20261208` | 2.96× | 4.61 T | 14 | agentic |
| `openai/gpt-oss-20b` | 2.71× | 5.07 B | 504 | conversational |
| `qwen/qwen3.8-omni-flash-20260918` | 2.39× | 145.68 B | 92 | conversational |
| `deepseek/deepseek-v4.1-flash-20261017` | 2.28× | 211.83 B | 66 | conversational |
| `deepseek/deepseek-v4.1-flash-20261214` | 2.22× | 144.30 B | 8 | conversational |
| `minimax/minimax-m4-20261203` | 2.02× | 3.00 T | 19 | agentic |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `particle-ai/particle-1-20261027` | 0.00× | 1.01 T | 55 | agentic |
| `deepseek/deepseek-v4-flash-20260731` | 0.03× | 95.35 B | 144 | agentic |
| `scaledown/extract-20260928` | 0.07× | 22.00 B | 70 | conversational |
| `thinkingmachines/inkling-small-20260730` | 0.18× | 19.56 B | 145 | conversational |
| `bytedance-seed/seed-2.0-lite-20260309` | 0.19× | 49.67 B | 287 | agentic |
| `google/gemini-3.1-flash-lite-20260507` | 0.19× | 31.39 B | 229 | conversational |
| `openai/gpt-6.2-astra-pro-20261117` | 0.20× | 95.13 B | 35 | agentic |
| `google/gemini-3-flash-preview-20251217` | 0.21× | 1.57 B | 370 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$574.6 M per month** across
507 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.2% | 44.4% | 6.17x |
| `openai` | 7.3% | 17.4% | 2.40x |
| `google` | 4.2% | 15.3% | 3.60x |
| `deepseek` | 50.7% | 9.1% | 0.18x |
| `z-ai` | 7.2% | 3.7% | 0.51x |
| `moonshotai` | 2.6% | 1.8% | 0.69x |
| `nvidia` | 3.1% | 1.3% | 0.41x |
| `amazon` | 0.7% | 1.2% | 1.87x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,266**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **53.9%** of
the value against 17.2% of the tokens.

The Gini coefficient across models is **0.935** by tokens
and **0.940** by value. Both are extreme; a
national income distribution above 0.6 is considered severe.


### The sticker price is not the price

Traffic is overwhelmingly prompt-heavy, and prompt tokens cost less than
completions. Blended across each model's real token mix, the price actually paid
per token is a median **0.33x** the headline output price, so the
sticker overstates unit cost by about **3.1x**.

Anyone comparing models on `$/M output` is getting this wrong.


## 5. The context window arms race is mostly unused

Dividing mean tokens per request by the advertised context length asks how much
of the window the traffic actually touches. Token-weighted across the market:
**6.50%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.56% |
| **extractive** | 1.59% |
| **conversational** | 1.43% |
| **output_heavy** | 1.25% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,371 endpoints serving multi-provider models,
**964 are dominated** (70.3%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 45 tok/s | DeepInfra | 47 |
| `~deepseek/deepseek-flash-latest` | Featherless | $0.60 | 90 tok/s | Relace | 45 |
| `deepseek/deepseek-v4.1-flash-20261214` | Featherless | $0.60 | 86 tok/s | Relace | 44 |
| `deepseek/deepseek-v4.1-flash-20261214` | Alibaba | $1.20 | 123 tok/s | Relace | 44 |
| `~deepseek/deepseek-flash-latest` | Alibaba | $1.20 | 120 tok/s | Relace | 44 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 98 tok/s | DeepInfra | 43 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 29 tok/s | Fireworks | 42 |
| `deepseek/deepseek-v4.1-flash-20261017` | Confidential AI | $1.20 | 102 tok/s | Cohere | 41 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-21` and `2026-12-22`,
**1.90%** of 631 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.80 | -1.26 to -0.35 | 0.375 | 110 | yes |
| **all** | request weighted | -0.30 | -0.82 to +0.21 | 0.025 | 489 | no |
| **conversational** | request weighted | -0.23 | -0.54 to +0.08 | 0.018 | 300 | no |
| **extractive** | request weighted | -0.28 | -0.63 to +0.07 | 0.064 | 25 | no |
| **output_heavy** | request weighted | -0.24 | -0.50 to +0.02 | 0.056 | 54 | no |
| **agentic** | unweighted | -0.30 | -0.61 to +0.02 | 0.032 | 110 | no |
| **all** | unweighted | -0.56 | -0.77 to -0.35 | 0.052 | 489 | yes |
| **conversational** | unweighted | -0.64 | -0.86 to -0.43 | 0.097 | 300 | yes |
| **extractive** | unweighted | -0.81 | -1.82 to +0.21 | 0.077 | 25 | no |
| **output_heavy** | unweighted | +0.15 | -0.86 to +1.15 | 0.002 | 54 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.30, interval
-0.61 to +0.02, straddling zero). Weighting by requests, the
elasticity is **-0.80** (-1.26 to -0.35) and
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
| ≥2 days silent | 75 | 434 | 92.8% | 88.3% |
| ≥3 days silent | 71 | 438 | 92.8% | 90.0% |
| ≥7 days silent | 58 | 451 | 93.6% | 91.6% |
| ≥14 days silent | 49 | 460 | 94.7% | 92.7% |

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
