# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-13` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 815 model-variants, 992.84 T
tokens and 47.56 B requests over the trailing 30 days.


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
| **agentic** | 110 | 810.30 T | 81.6% | 60.3 | 48,006 | large contexts, terse output, very large interactions |
| **conversational** | 311 | 158.55 T | 16.0% | 9.8 | 4,174 | moderate context per output token, human-sized interactions |
| **extractive** | 44 | 16.35 T | 1.6% | 48.3 | 4,875 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 199 | 7.34 T | 0.7% | — | 31 | insufficient data to classify |
| **output_heavy** | 151 | 300.03 B | 0.0% | 0.3 | 3,529 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **81.6% of all tokens**
while being 110 of 815 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
16.0%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,084.5 | 11,025 | 27.78 B | extractive |
| `upstage/solar-decide-20260928` | 1,586.0 | 4,249 | 5.76 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,224.7 | 4,571 | 148.09 B | extractive |
| `baseten/elephant-1-20261021` | 873.3 | 1,604 | 33.72 B | extractive |
| `scaledown/toolcall-20261201` | 637.7 | 109,947 | 818.72 B | agentic |
| `baseten/mammoth-1-20261021` | 521.7 | 1,510 | 29.35 B | extractive |
| `baseten/bison-1-20261120` | 494.8 | 1,394 | 18.10 B | extractive |
| `baseten/joey-1-20261029` | 485.4 | 680 | 19.22 B | extractive |
| `microsoft/microsoft-decision-1.1-20261117` | 402.9 | 1,089 | 143.52 B | extractive |
| `baseten/groundhog-1-20261120` | 399.4 | 1,177 | 5.90 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,084.5 tokens of context per token written, but its interactions
average only 11,025 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 637.7 tokens of context per token
written, in interactions averaging 109,947 tokens, which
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
median of **0.67** with a p25–p75 range of 0.44–0.90.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 17 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.36×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `google/gemini-3-flash-preview-20251217` | 15.44× | 953.27 M | 361 | conversational |
| `microsoft/phi-4` | 5.67× | 4.91 B | 702 | conversational |
| `google/gemini-3.5-flash-lite-20260721` | 5.57× | 15.80 B | 145 | conversational |
| `qwen/qwen-2.5-72b-instruct` | 3.79× | 9.02 B | 815 | conversational |
| `venice/uncensored` | 2.75× | 7.74 B | 522 | conversational |
| `cohere/command-a-plus-05-2026` | 2.30× | 8.64 B | 82 | conversational |
| `google/gemma-3-4b-it` | 1.93× | 11.57 B | 640 | conversational |
| `mistralai/mistral-small-2603` | 1.92× | 85.59 B | 272 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `ricursiveai/ripple-65b-preview-20261104` | 0.02× | 15.26 B | 39 | conversational |
| `rekaai/reka-edge-2603` | 0.06× | 892.46 M | 268 | extractive |
| `openai/gpt-oss-20b` | 0.07× | 3.56 B | 495 | conversational |
| `scaledown/extract-20260928` | 0.10× | 22.49 B | 61 | conversational |
| `stepfun/step-5-20261130` | 0.10× | 179.63 B | 13 | agentic |
| `google/gemini-3.1-flash-lite-20260507` | 0.13× | 24.49 B | 220 | conversational |
| `openai/gpt-6.2-sol-20261117` | 0.13× | 16.19 B | 26 | conversational |
| `nvidia/nemotron-3.5-super-vl-20261015` | 0.14× | 1.11 T | 59 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$561.1 M per month** across
498 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.6% | 43.2% | 5.64x |
| `google` | 4.6% | 15.5% | 3.37x |
| `openai` | 7.8% | 15.2% | 1.94x |
| `deepseek` | 45.4% | 12.3% | 0.27x |
| `moonshotai` | 2.8% | 2.6% | 0.90x |
| `z-ai` | 8.0% | 2.4% | 0.30x |
| `nvidia` | 3.6% | 1.3% | 0.37x |
| `tencent` | 7.1% | 1.3% | 0.18x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,174**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **53.0%** of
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
**6.02%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.61% |
| **extractive** | 1.74% |
| **conversational** | 1.52% |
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

Of 1,200 endpoints serving multi-provider models,
**838 are dominated** (69.8%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 36 tok/s | Relace | 53 |
| `~deepseek/deepseek-flash-latest` | Near AI | $1.20 | 36 tok/s | Relace | 53 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 80 tok/s | Relace | 49 |
| `~deepseek/deepseek-flash-latest` | Google | $1.20 | 83 tok/s | Relace | 48 |
| `deepseek/deepseek-v4.1-flash-20261017` | Parasail | $1.20 | 89 tok/s | Relace | 44 |
| `~deepseek/deepseek-flash-latest` | Parasail | $1.20 | 88 tok/s | Relace | 44 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 15 tok/s | Relace | 41 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 15 tok/s | Relace | 41 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-12` and `2026-12-13`,
**1.30%** of 616 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.53 | -0.79 to -0.27 | 0.159 | 102 | yes |
| **all** | request weighted | -0.21 | -0.51 to +0.09 | 0.012 | 477 | no |
| **conversational** | request weighted | -0.27 | -0.56 to +0.02 | 0.028 | 284 | no |
| **extractive** | request weighted | +0.33 | -0.72 to +1.38 | 0.024 | 26 | no |
| **output_heavy** | request weighted | -0.32 | -0.65 to +0.01 | 0.123 | 65 | no |
| **agentic** | unweighted | -0.31 | -0.66 to +0.04 | 0.033 | 102 | no |
| **all** | unweighted | -0.44 | -0.65 to -0.22 | 0.032 | 477 | yes |
| **conversational** | unweighted | -0.60 | -0.82 to -0.39 | 0.084 | 284 | yes |
| **extractive** | unweighted | -0.65 | -1.74 to +0.44 | 0.074 | 26 | no |
| **output_heavy** | unweighted | +0.05 | -0.62 to +0.72 | 0.000 | 65 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.31, interval
-0.66 to +0.04, straddling zero). Weighting by requests, the
elasticity is **-0.53** (-0.79 to -0.27) and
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
| ≥2 days silent | 82 | 417 | 90.7% | 86.3% |
| ≥3 days silent | 74 | 425 | 91.2% | 86.8% |
| ≥7 days silent | 65 | 434 | 92.8% | 89.2% |
| ≥14 days silent | 31 | 468 | 95.5% | 93.4% |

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
