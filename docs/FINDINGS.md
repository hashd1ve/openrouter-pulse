# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-16` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 820 model-variants, 1033.75 T
tokens and 48.76 B requests over the trailing 30 days.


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
| **agentic** | 114 | 835.73 T | 80.8% | 59.6 | 47,533 | large contexts, terse output, very large interactions |
| **conversational** | 309 | 171.38 T | 16.6% | 10.2 | 4,171 | moderate context per output token, human-sized interactions |
| **extractive** | 44 | 18.68 T | 1.8% | 60.9 | 4,959 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 203 | 7.65 T | 0.7% | — | 31 | insufficient data to classify |
| **output_heavy** | 150 | 306.88 B | 0.0% | 0.3 | 4,242 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **80.8% of all tokens**
while being 114 of 820 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
16.6%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,101.2 | 11,195 | 27.89 B | extractive |
| `upstage/solar-decide-20260928` | 1,661.3 | 4,476 | 5.93 B | extractive |
| `baseten/elephant-1-20261021` | 1,070.2 | 2,271 | 34.83 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,060.6 | 4,405 | 123.61 B | extractive |
| `scaledown/toolcall-20261201` | 654.8 | 114,653 | 1.11 T | agentic |
| `baseten/joey-1-20261029` | 653.5 | 1,124 | 17.80 B | extractive |
| `baseten/mammoth-1-20261021` | 557.1 | 1,744 | 28.23 B | extractive |
| `baseten/bison-1-20261120` | 511.1 | 1,412 | 20.99 B | extractive |
| `microsoft/microsoft-decision-1.1-20261117` | 398.8 | 1,122 | 169.27 B | extractive |
| `baseten/groundhog-1-20261120` | 397.4 | 1,157 | 6.54 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,101.2 tokens of context per token written, but its interactions
average only 11,195 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 654.8 tokens of context per token
written, in interactions averaging 114,653 tokens, which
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
median of **0.93** with a p25–p75 range of 0.71–1.15.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 17 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.88×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `nvidia/nemotron-3-ultra-550b-a55b-20260604` | 4.34× | 247.43 B | 195 | extractive |
| `google/gemini-3.6-flash-20260721` | 4.03× | 1.51 B | 148 | conversational |
| `deepseek/deepseek-v4-flash-20260731` | 3.80× | 3.88 B | 138 | output_heavy |
| `mistralai/voxtral-small-24b-2507` | 3.39× | 610.73 M | 412 | conversational |
| `openai/gpt-6-luna-20260922` | 3.27× | 320.06 B | 85 | conversational |
| `deepseek/deepseek-v4.1-flash-20261017` | 2.82× | 187.25 B | 60 | conversational |
| `google/gemini-3.5-flash-lite-20260721` | 2.58× | 21.16 B | 148 | conversational |
| `qwen/qwen3.5-122b-a10b-20260224` | 2.55× | 36.50 B | 294 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `inclusionai/ling-3.0-flash-vl-20260910` | 0.03× | 14.15 B | 97 | conversational |
| `google/gemini-3-flash-preview-20251217` | 0.06× | 1.43 B | 364 | conversational |
| `inclusionai/ling-3.1-flash-20261002` | 0.10× | 294.99 B | 75 | conversational |
| `scaledown/extract-20260928` | 0.10× | 22.59 B | 64 | conversational |
| `google/gemini-3.1-flash-lite-20260507` | 0.17× | 23.86 B | 223 | conversational |
| `rekaai/reka-edge-2603` | 0.19× | 850.17 M | 271 | extractive |
| `stepfun/step-5-20261130` | 0.22× | 185.66 B | 16 | agentic |
| `ibm-granite/granite-4.2-8b-20260831` | 0.24× | 28.89 B | 107 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$538.3 M per month** across
496 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.6% | 46.5% | 6.14x |
| `openai` | 7.7% | 16.8% | 2.19x |
| `google` | 4.5% | 16.6% | 3.67x |
| `deepseek` | 45.5% | 5.6% | 0.12x |
| `z-ai` | 7.9% | 2.7% | 0.35x |
| `nvidia` | 3.4% | 2.1% | 0.62x |
| `moonshotai` | 2.8% | 1.8% | 0.63x |
| `tencent` | 7.1% | 1.3% | 0.19x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,294**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **54.2%** of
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
**6.03%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.57% |
| **extractive** | 1.75% |
| **conversational** | 1.45% |
| **output_heavy** | 1.44% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,267 endpoints serving multi-provider models,
**903 are dominated** (71.3%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 27 tok/s | Relace | 51 |
| `deepseek/deepseek-v4.1-flash-20261017` | Fireworks | $1.20 | 92 tok/s | Relace | 46 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 93 tok/s | Relace | 45 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 15 tok/s | Fireworks | 38 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 15 tok/s | Fireworks | 37 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 35 tok/s | Fireworks | 36 |
| `deepseek/deepseek-v4.1-flash-20261017` | Modal | $1.00 | 99 tok/s | Relace | 36 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 35 tok/s | Fireworks | 35 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-15` and `2026-12-16`,
**1.64%** of 610 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.65 | -1.00 to -0.30 | 0.240 | 105 | yes |
| **all** | request weighted | -0.24 | -0.57 to +0.09 | 0.016 | 475 | no |
| **conversational** | request weighted | -0.25 | -0.54 to +0.05 | 0.024 | 282 | no |
| **extractive** | request weighted | +0.07 | -0.37 to +0.50 | 0.003 | 24 | no |
| **output_heavy** | request weighted | -0.36 | -0.68 to -0.03 | 0.154 | 64 | yes |
| **agentic** | unweighted | -0.34 | -0.70 to +0.01 | 0.035 | 105 | no |
| **all** | unweighted | -0.48 | -0.70 to -0.27 | 0.039 | 475 | yes |
| **conversational** | unweighted | -0.64 | -0.85 to -0.43 | 0.103 | 282 | yes |
| **extractive** | unweighted | -0.44 | -1.48 to +0.60 | 0.029 | 24 | no |
| **output_heavy** | unweighted | -0.02 | -0.75 to +0.71 | 0.000 | 64 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.34, interval
-0.70 to +0.01, straddling zero). Weighting by requests, the
elasticity is **-0.65** (-1.00 to -0.30) and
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
| ≥2 days silent | 82 | 416 | 90.1% | 86.2% |
| ≥3 days silent | 70 | 428 | 92.3% | 88.3% |
| ≥7 days silent | 62 | 436 | 92.8% | 89.2% |
| ≥14 days silent | 40 | 458 | 94.7% | 92.6% |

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
