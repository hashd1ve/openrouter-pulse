# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-29` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 864 model-variants, 1147.37 T
tokens and 50.14 B requests over the trailing 30 days.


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
| **agentic** | 119 | 943.59 T | 82.2% | 59.3 | 48,775 | large contexts, terse output, very large interactions |
| **conversational** | 337 | 168.03 T | 14.6% | 9.6 | 3,921 | moderate context per output token, human-sized interactions |
| **extractive** | 54 | 27.91 T | 2.4% | 58.8 | 4,326 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 219 | 7.56 T | 0.7% | — | 27 | insufficient data to classify |
| **output_heavy** | 135 | 279.61 B | 0.0% | 0.3 | 3,822 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **82.2% of all tokens**
while being 119 of 864 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
14.6%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `upstage/solar-decide-20260928` | 1,688.8 | 4,052 | 5.41 B | extractive |
| `nvidia/nemotron-3.5-decision-8b-20261208` | 1,354.1 | 3,759 | 17.05 B | extractive |
| `baseten/elephant-1-20261021` | 1,289.3 | 2,791 | 37.37 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 878.1 | 3,432 | 75.91 B | extractive |
| `scaledown/toolcall-20261201` | 620.6 | 116,603 | 2.00 T | agentic |
| `baseten/bison-1-20261120` | 580.0 | 1,395 | 27.14 B | extractive |
| `baseten/mammoth-1-20261021` | 553.2 | 1,661 | 20.62 B | extractive |
| `baseten/joey-1-20261029` | 418.1 | 1,194 | 6.99 B | extractive |
| `microsoft/microsoft-decision-1.1-20261117` | 411.4 | 1,189 | 221.04 B | extractive |
| `baseten/groundhog-1-20261120` | 351.4 | 1,326 | 7.97 B | extractive |

**Why both axes.** The top of this ranking is `upstage/solar-decide-20260928` at
1,688.8 tokens of context per token written, but its interactions
average only 4,052 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 620.6 tokens of context per token
written, in interactions averaging 116,603 tokens, which
is 29× larger.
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


Across 265 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.80** with a p25–p75 range of 0.57–1.05.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 23 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **2.00×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `qwen/qwen4-35b-a3b-20261203` | 12.61× | 63.44 B | 25 | agentic |
| `google/gemma-4-26b-a4b-it-20260403` | 6.84× | 4.24 B | 270 | conversational |
| `minimax/minimax-m4-20261203` | 4.66× | 5.49 T | 26 | agentic |
| `deepseek/deepseek-v4.1-flash-20261214` | 4.47× | 288.45 B | 15 | agentic |
| `z-ai/glm-5.3-20260816` | 4.23× | 566.18 B | 133 | agentic |
| `particle-ai/particle-1-20261027` | 3.52× | 779.52 B | 62 | agentic |
| `inclusionai/lingsante-3.1-air-vl-20261126` | 2.98× | 9.68 B | 33 | conversational |
| `openai/gpt-5.4-mini-20260317` | 2.82× | 399.17 B | 287 | extractive |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `nvidia/nemotron-3-ultra-550b-a55b-20260604` | 0.00× | 12.57 T | 208 | agentic |
| `google/gemini-3.1-flash-lite-preview-20260303` | 0.00× | 330.92 B | 301 | conversational |
| `deepseek/deepseek-v4-flash-20260731` | 0.00× | 100.08 B | 151 | agentic |
| `openai/gpt-oss-120b` | 0.01× | 5.68 B | 511 | conversational |
| `openai/gpt-oss-20b` | 0.03× | 4.18 B | 511 | conversational |
| `google/gemini-3-flash-preview-20251217` | 0.04× | 1.41 B | 377 | conversational |
| `tencent/hy4-flash-20261116` | 0.05× | 30.15 T | 43 | agentic |
| `google/gemini-3.1-flash-lite-20260507` | 0.08× | 24.29 B | 236 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$544.7 M per month** across
509 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 6.8% | 46.0% | 6.76x |
| `openai` | 6.9% | 19.0% | 2.75x |
| `google` | 4.0% | 15.2% | 3.82x |
| `deepseek` | 53.8% | 4.8% | 0.09x |
| `z-ai` | 6.3% | 4.4% | 0.70x |
| `moonshotai` | 2.7% | 2.3% | 0.85x |
| `minimax` | 2.1% | 1.4% | 0.67x |
| `amazon` | 0.7% | 1.4% | 2.05x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,245**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **53.6%** of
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
**6.25%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 5.75% |
| **extractive** | 1.71% |
| **conversational** | 1.36% |
| **output_heavy** | 1.29% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,388 endpoints serving multi-provider models,
**977 are dominated** (70.4%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261214` | Chutes | $3.35 | 91 tok/s | Baidu | 65 |
| `~deepseek/deepseek-flash-latest` | Chutes | $3.35 | 93 tok/s | Baidu | 65 |
| `deepseek/deepseek-v4.1-flash-20261214` | Confidential AI | $1.10 | 34 tok/s | Baidu | 59 |
| `~deepseek/deepseek-flash-latest` | Confidential AI | $1.10 | 36 tok/s | Baidu | 59 |
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 48 tok/s | Relace | 45 |
| `deepseek/deepseek-v4.1-flash-20261214` | Featherless | $0.60 | 101 tok/s | Baidu | 43 |
| `deepseek/deepseek-v4.1-flash-20261214` | Doubleword | $0.72 | 112 tok/s | Baidu | 41 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 32 tok/s | Fireworks | 40 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-28` and `2026-12-29`,
**1.24%** of 645 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.66 | -0.84 to -0.48 | 0.403 | 111 | yes |
| **all** | request weighted | -0.50 | -0.95 to -0.06 | 0.084 | 493 | yes |
| **conversational** | request weighted | -0.14 | -0.43 to +0.15 | 0.007 | 309 | no |
| **extractive** | request weighted | -0.40 | -0.73 to -0.07 | 0.204 | 24 | yes |
| **output_heavy** | request weighted | -0.16 | -0.51 to +0.20 | 0.021 | 49 | no |
| **agentic** | unweighted | -0.27 | -0.59 to +0.05 | 0.026 | 111 | no |
| **all** | unweighted | -0.50 | -0.71 to -0.29 | 0.043 | 493 | yes |
| **conversational** | unweighted | -0.58 | -0.79 to -0.36 | 0.081 | 309 | yes |
| **extractive** | unweighted | -0.63 | -1.54 to +0.29 | 0.055 | 24 | no |
| **output_heavy** | unweighted | +0.22 | -0.80 to +1.23 | 0.006 | 49 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.27, interval
-0.59 to +0.05, straddling zero). Weighting by requests, the
elasticity is **-0.66** (-0.84 to -0.48) and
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
| ≥2 days silent | 68 | 441 | 93.0% | 90.1% |
| ≥3 days silent | 68 | 441 | 93.0% | 90.1% |
| ≥7 days silent | 61 | 448 | 94.2% | 92.1% |
| ≥14 days silent | 46 | 463 | 95.1% | 93.9% |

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
