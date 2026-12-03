# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-03` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 774 model-variants, 919.63 T
tokens and 44.91 B requests over the trailing 30 days.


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
| **agentic** | 100 | 746.01 T | 81.1% | 59.9 | 52,867 | large contexts, terse output, very large interactions |
| **conversational** | 316 | 149.62 T | 16.3% | 10.3 | 4,392 | moderate context per output token, human-sized interactions |
| **extractive** | 47 | 17.64 T | 1.9% | 63.4 | 4,988 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 183 | 6.02 T | 0.7% | — | 33 | insufficient data to classify |
| **output_heavy** | 128 | 340.47 B | 0.0% | 0.3 | 4,395 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **81.1% of all tokens**
while being 100 of 774 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
16.3%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,036.8 | 11,066 | 30.50 B | extractive |
| `upstage/solar-decide-flash-20261008` | 1,517.6 | 2,899 | 4.34 B | extractive |
| `upstage/solar-decide-20260928` | 1,511.4 | 3,551 | 5.70 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 986.9 | 3,926 | 159.62 B | extractive |
| `scaledown/toolcall-20261201` | 914.0 | 137,133 | 156.44 B | agentic |
| `baseten/joey-1-20261029` | 483.1 | 555 | 29.23 B | extractive |
| `baseten/mammoth-1-20261021` | 482.6 | 991 | 36.41 B | extractive |
| `baseten/bison-1-20261120` | 439.1 | 1,291 | 8.79 B | extractive |
| `baseten/groundhog-1-20261120` | 435.0 | 1,219 | 4.04 B | extractive |
| `perplexity/pplx-decider-v1.2-20261016` | 410.1 | 1,951 | 1.99 T | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,036.8 tokens of context per token written, but its interactions
average only 11,066 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 914.0 tokens of context per token
written, in interactions averaging 137,133 tokens, which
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


Across 260 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.98** with a p25–p75 range of 0.73–1.26.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 18 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.37×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `openai/gpt-6-sol-20260922` | 14.88× | 3.38 B | 72 | conversational |
| `openai/gpt-6.2-astra-pro-20261117` | 6.60× | 67.76 B | 16 | agentic |
| `openai/gpt-oss-120b` | 5.49× | 2.22 B | 485 | output_heavy |
| `inclusionai/ling-3.1-flash-20261002` | 3.65× | 282.87 B | 62 | conversational |
| `qwen/qwen3-14b-04-28` | 3.14× | 15.92 B | 584 | conversational |
| `qwen/qwen3.6-35b-a3b-20260415` | 3.05× | 1.60 T | 220 | conversational |
| `qwen/qwen3-coder-30b-a3b-instruct` | 2.87× | 38.48 B | 490 | conversational |
| `thinkingmachines/inkling-20260715` | 2.72× | 54.69 B | 139 | agentic |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `google/gemini-2.5-flash` | 0.00× | 1.02 T | 534 | conversational |
| `stepfun/step-5-preview-20261008` | 0.01× | 392.93 B | 56 | extractive |
| `particle-ai/particle-1-20261027` | 0.01× | 1.95 T | 36 | agentic |
| `scaledown/extract-20260928` | 0.06× | 23.09 B | 51 | conversational |
| `moonshotai/kimi-k2-0905` | 0.13× | 10.70 B | 455 | conversational |
| `google/gemma-2-27b-it` | 0.18× | 345.91 M | 873 | conversational |
| `google/gemma-3-4b-it` | 0.20× | 17.48 B | 630 | conversational |
| `ricursiveai/ripple-65b-preview-20261104` | 0.21× | 33.73 B | 29 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$439.7 M per month** across
492 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.2% | 46.3% | 6.42x |
| `openai` | 8.4% | 18.5% | 2.21x |
| `google` | 4.3% | 16.3% | 3.77x |
| `deepseek` | 46.8% | 4.0% | 0.09x |
| `z-ai` | 8.4% | 2.6% | 0.32x |
| `nvidia` | 4.0% | 2.5% | 0.62x |
| `moonshotai` | 2.7% | 2.0% | 0.74x |
| `tencent` | 6.7% | 1.7% | 0.26x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,349**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **54.7%** of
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
**5.87%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.15% |
| **extractive** | 1.88% |
| **conversational** | 1.56% |
| **output_heavy** | 1.41% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,210 endpoints serving multi-provider models,
**865 are dominated** (71.5%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `z-ai/glm-5.3-20260816` | SambaNova | $4.40 | 18 tok/s | Relace | 37 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 18 tok/s | Relace | 33 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 12 tok/s | Relace | 33 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 104 tok/s | DeepInfra | 33 |
| `~deepseek/deepseek-flash-latest` | Google | $1.20 | 106 tok/s | DeepInfra | 33 |
| `z-ai/glm-5.3-20260816` | Reka | $4.40 | 56 tok/s | Relace | 32 |
| `z-ai/glm-5.3-20260816` | Z.AI | $4.40 | 57 tok/s | Relace | 31 |
| `z-ai/glm-5.3-flash-20260826` | Baidu | $0.50 | 34 tok/s | Relace | 30 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-02` and `2026-12-03`,
**1.20%** of 585 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.83 | -1.22 to -0.44 | 0.508 | 92 | yes |
| **all** | request weighted | -0.54 | -1.13 to +0.05 | 0.086 | 470 | no |
| **conversational** | request weighted | -0.33 | -0.63 to -0.04 | 0.043 | 292 | yes |
| **extractive** | request weighted | +0.13 | -0.45 to +0.72 | 0.008 | 28 | no |
| **output_heavy** | request weighted | -0.60 | -0.93 to -0.28 | 0.430 | 58 | yes |
| **agentic** | unweighted | -0.23 | -0.63 to +0.17 | 0.015 | 92 | no |
| **all** | unweighted | -0.42 | -0.64 to -0.21 | 0.031 | 470 | yes |
| **conversational** | unweighted | -0.60 | -0.83 to -0.37 | 0.083 | 292 | yes |
| **extractive** | unweighted | -0.19 | -1.15 to +0.76 | 0.007 | 28 | no |
| **output_heavy** | unweighted | -0.22 | -0.79 to +0.35 | 0.009 | 58 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.23, interval
-0.63 to +0.17, straddling zero). Weighting by requests, the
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
| ≥2 days silent | 76 | 418 | 89.0% | 83.2% |
| ≥3 days silent | 65 | 430 | 89.8% | 84.4% |
| ≥7 days silent | 48 | 447 | 93.0% | 87.9% |
| ≥14 days silent | 31 | 464 | 95.9% | 91.8% |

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
