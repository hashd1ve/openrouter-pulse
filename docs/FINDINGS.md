# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-11-29` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 764 model-variants, 869.19 T
tokens and 43.60 B requests over the trailing 30 days.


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
| **agentic** | 101 | 704.91 T | 81.1% | 61.0 | 51,732 | large contexts, terse output, very large interactions |
| **conversational** | 310 | 115.68 T | 13.3% | 10.3 | 3,898 | moderate context per output token, human-sized interactions |
| **extractive** | 50 | 42.73 T | 4.9% | 56.3 | 5,826 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 179 | 5.55 T | 0.6% | — | 34 | insufficient data to classify |
| **output_heavy** | 124 | 321.47 B | 0.0% | 0.3 | 4,427 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **81.1% of all tokens**
while being 101 of 764 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
13.3%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 4,634.4 | 10,696 | 31.99 B | extractive |
| `upstage/solar-decide-20260928` | 1,559.1 | 3,712 | 6.14 B | extractive |
| `upstage/solar-decide-flash-20261008` | 1,428.3 | 2,961 | 4.16 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,039.3 | 3,545 | 153.81 B | extractive |
| `perplexity/pplx-decider-v1.2-20261016` | 459.4 | 1,968 | 1.89 T | extractive |
| `baseten/joey-1-20261029` | 451.0 | 518 | 31.48 B | extractive |
| `baseten/groundhog-1-20261120` | 446.4 | 1,421 | 2.44 B | extractive |
| `cloudflare/clairic-20261029` | 445.4 | 2,212 | 4.26 B | extractive |
| `baseten/mammoth-1-20261021` | 440.3 | 858 | 34.21 B | extractive |
| `baseten/bison-1-20261120` | 427.4 | 1,580 | 5.49 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
4,634.4 tokens of context per token written, but its interactions
average only 10,696 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `thinkingmachines/inkling-small-20260730`: 178.3 tokens of context per token
written, in interactions averaging 67,086 tokens, which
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
median of **0.71** with a p25–p75 range of 0.50–0.94.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 16 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.58×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `nvidia/nemotron-3-ultra-550b-a55b-20260604` | 8.45× | 164.08 B | 178 | conversational |
| `google/gemini-3-flash-preview-20251217` | 3.68× | 515.47 M | 347 | conversational |
| `openai/gpt-6.1-terra-20261026` | 3.54× | 6.97 B | 34 | conversational |
| `anthropic/claude-sonnet-5.5-20260928` | 3.34× | 23.88 B | 62 | conversational |
| `google/gemini-4-neon-20261118` | 3.06× | 2.98 T | 11 | agentic |
| `meta/muse-wonder-20261012` | 2.64× | 444.96 B | 48 | agentic |
| `particle-ai/particle-1-20261027` | 2.59× | 1.60 T | 32 | agentic |
| `mistralai/ministral-8b-2512` | 2.46× | 18.00 B | 362 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `anthropic/claude-opus-5-20260723` | 0.00× | 152.66 M | 128 | conversational |
| `stepfun/step-5-preview-20261008` | 0.01× | 412.74 B | 52 | extractive |
| `moonshotai/kimi-k2` | 0.03× | 37.51 B | 506 | agentic |
| `google/gemini-3.1-flash-lite-20260507` | 0.05× | 25.21 B | 206 | conversational |
| `tencent/hy4-preview-20260827` | 0.06× | 3.11 T | 93 | agentic |
| `scaledown/extract-20260928` | 0.07× | 23.03 B | 47 | conversational |
| `upstage/solar-mini4-20260922` | 0.08× | 1.38 T | 67 | agentic |
| `openai/gpt-oss-20b` | 0.09× | 4.15 B | 481 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$427.8 M per month** across
489 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.3% | 44.7% | 6.15x |
| `openai` | 9.1% | 18.0% | 1.98x |
| `deepseek` | 45.3% | 12.5% | 0.28x |
| `google` | 4.2% | 10.3% | 2.49x |
| `z-ai` | 8.9% | 2.8% | 0.31x |
| `nvidia` | 4.1% | 2.4% | 0.59x |
| `moonshotai` | 2.8% | 2.0% | 0.72x |
| `tencent` | 6.2% | 1.6% | 0.25x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,369**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **55.1%** of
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
**5.65%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 5.93% |
| **extractive** | 1.65% |
| **conversational** | 1.50% |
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

Of 1,172 endpoints serving multi-provider models,
**824 are dominated** (70.3%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 107 tok/s | Sail Research | 35 |
| `~deepseek/deepseek-flash-latest` | Google | $1.20 | 108 tok/s | Sail Research | 35 |
| `z-ai/glm-5.3-flash-20260826` | Parasail | $0.62 | 21 tok/s | Relace | 33 |
| `~z-ai/glm-flash-latest` | Parasail | $0.62 | 20 tok/s | Relace | 33 |
| `deepseek/deepseek-v4.1-flash-20260910` | SiliconFlow | $1.20 | 44 tok/s | Baidu | 32 |
| `z-ai/glm-5.3-20260816` | Alibaba | $5.28 | 72 tok/s | Wafer | 31 |
| `~z-ai/glm-latest` | Alibaba | $5.28 | 72 tok/s | Wafer | 31 |
| `z-ai/glm-5.3-20260816` | Fireworks | $4.40 | 73 tok/s | Wafer | 28 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-11-28` and `2026-11-29`,
**0.85%** of 585 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.59 | -0.93 to -0.24 | 0.195 | 95 | yes |
| **all** | request weighted | -0.22 | -0.50 to +0.06 | 0.014 | 470 | no |
| **conversational** | request weighted | -0.25 | -0.54 to +0.03 | 0.037 | 290 | no |
| **extractive** | request weighted | -1.18 | -1.61 to -0.74 | 0.404 | 30 | yes |
| **output_heavy** | request weighted | -0.55 | -1.08 to -0.03 | 0.224 | 55 | yes |
| **agentic** | unweighted | -0.23 | -0.55 to +0.09 | 0.020 | 95 | no |
| **all** | unweighted | -0.44 | -0.65 to -0.22 | 0.033 | 470 | yes |
| **conversational** | unweighted | -0.57 | -0.80 to -0.34 | 0.074 | 290 | yes |
| **extractive** | unweighted | -0.19 | -1.04 to +0.65 | 0.005 | 30 | no |
| **output_heavy** | unweighted | -0.33 | -0.87 to +0.22 | 0.021 | 55 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.23, interval
-0.55 to +0.09, straddling zero). Weighting by requests, the
elasticity is **-0.59** (-0.93 to -0.24) and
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
| ≥2 days silent | 65 | 426 | 91.6% | 85.3% |
| ≥3 days silent | 63 | 428 | 91.8% | 85.5% |
| ≥7 days silent | 52 | 439 | 93.0% | 87.4% |
| ≥14 days silent | 39 | 452 | 94.9% | 89.9% |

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
