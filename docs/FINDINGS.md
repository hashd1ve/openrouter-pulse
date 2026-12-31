# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-31` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 854 model-variants, 1160.87 T
tokens and 50.77 B requests over the trailing 30 days.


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
| **agentic** | 117 | 955.72 T | 82.3% | 60.2 | 49,006 | large contexts, terse output, very large interactions |
| **conversational** | 333 | 167.81 T | 14.5% | 9.8 | 3,920 | moderate context per output token, human-sized interactions |
| **extractive** | 54 | 29.64 T | 2.6% | 69.8 | 4,434 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 219 | 7.41 T | 0.6% | — | 26 | insufficient data to classify |
| **output_heavy** | 131 | 288.58 B | 0.0% | 0.2 | 4,114 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **82.3% of all tokens**
while being 117 of 854 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
14.5%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `upstage/solar-decide-20260928` | 1,712.1 | 4,211 | 5.59 B | extractive |
| `nvidia/nemotron-3.5-decision-8b-20261208` | 1,309.4 | 3,648 | 18.90 B | extractive |
| `baseten/elephant-1-20261021` | 1,213.5 | 2,769 | 36.58 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 735.4 | 3,077 | 64.36 B | extractive |
| `scaledown/toolcall-20261201` | 611.7 | 116,151 | 2.14 T | agentic |
| `baseten/bison-1-20261120` | 584.6 | 1,422 | 27.74 B | extractive |
| `baseten/mammoth-1-20261021` | 502.2 | 1,811 | 22.69 B | extractive |
| `microsoft/microsoft-decision-1.1-20261117` | 408.0 | 1,188 | 229.56 B | extractive |
| `baseten/joey-1-20261029` | 383.4 | 1,215 | 7.14 B | extractive |
| `perplexity/pplx-decider-v1.2-20261016` | 348.9 | 1,909 | 2.11 T | extractive |

**Why both axes.** The top of this ranking is `upstage/solar-decide-20260928` at
1,712.1 tokens of context per token written, but its interactions
average only 4,211 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 611.7 tokens of context per token
written, in interactions averaging 116,151 tokens, which
is 28× larger.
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


Across 264 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.76** with a p25–p75 range of 0.56–1.01.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 22 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.76×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `qwen/qwen4-35b-a3b-20261203` | 15.49× | 2.89 B | 27 | conversational |
| `particle-ai/particle-1-20261027` | 5.49× | 775.25 B | 64 | agentic |
| `openai/gpt-oss-120b` | 4.31× | 5.61 B | 513 | conversational |
| `openai/gpt-6-astra-20260903` | 4.29× | 441.43 B | 118 | agentic |
| `qwen/qwen4-35b-a3b-20261203` | 4.01× | 105.66 B | 27 | agentic |
| `google/gemma-4-26b-a4b-it-20260403` | 3.98× | 6.56 B | 272 | conversational |
| `ibm-granite/granite-4.2-8b-20260831` | 3.74× | 21.87 B | 122 | conversational |
| `minimax/minimax-m4-20261203` | 3.23× | 7.65 T | 28 | agentic |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `deepseek/deepseek-v4-flash-20260731` | 0.00× | 100.12 B | 153 | agentic |
| `google/gemini-3-flash-preview-20251217` | 0.03× | 1.24 B | 379 | conversational |
| `tencent/hy4-flash-20261116` | 0.04× | 24.55 T | 45 | agentic |
| `amazon/ergo-1.0-20261201` | 0.09× | 7.37 T | 30 | agentic |
| `inclusionai/ling-3.1-flash-20261002` | 0.10× | 213.09 B | 90 | conversational |
| `scaledown/summarize-20260928` | 0.14× | 42.59 B | 79 | extractive |
| `prime-intellect/intellect-4-20261218` | 0.14× | 243.10 B | 12 | agentic |
| `anthropic/claude-opus-5.5-20260921` | 0.17× | 35.39 B | 100 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$577.3 M per month** across
499 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 6.7% | 43.0% | 6.40x |
| `openai` | 6.8% | 18.1% | 2.65x |
| `google` | 3.9% | 13.9% | 3.57x |
| `deepseek` | 54.0% | 11.5% | 0.21x |
| `z-ai` | 6.1% | 3.2% | 0.52x |
| `moonshotai` | 2.8% | 2.2% | 0.80x |
| `minimax` | 2.2% | 1.6% | 0.74x |
| `amazon` | 0.7% | 1.3% | 1.96x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,299**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **54.0%** of
the value against 17.2% of the tokens.

The Gini coefficient across models is **0.935** by tokens
and **0.941** by value. Both are extreme; a
national income distribution above 0.6 is considered severe.


### The sticker price is not the price

Traffic is overwhelmingly prompt-heavy, and prompt tokens cost less than
completions. Blended across each model's real token mix, the price actually paid
per token is a median **0.32x** the headline output price, so the
sticker overstates unit cost by about **3.1x**.

Anyone comparing models on `$/M output` is getting this wrong.


## 5. The context window arms race is mostly unused

Dividing mean tokens per request by the advertised context length asks how much
of the window the traffic actually touches. Token-weighted across the market:
**6.18%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 5.63% |
| **extractive** | 1.77% |
| **conversational** | 1.35% |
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

Of 1,390 endpoints serving multi-provider models,
**1,006 are dominated** (72.4%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261214` | Confidential AI | $1.10 | 36 tok/s | Morph | 58 |
| `~deepseek/deepseek-flash-latest` | Confidential AI | $1.10 | 36 tok/s | Morph | 58 |
| `deepseek/deepseek-v4.1-flash-20261214` | Featherless | $0.60 | 122 tok/s | Morph | 41 |
| `~deepseek/deepseek-flash-latest` | Featherless | $0.60 | 122 tok/s | Morph | 41 |
| `deepseek/deepseek-v4.1-flash-20261214` | Modal | $0.50 | 99 tok/s | Morph | 39 |
| `~deepseek/deepseek-flash-latest` | Modal | $0.50 | 99 tok/s | Morph | 39 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 39 tok/s | Fireworks | 37 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 39 tok/s | Fireworks | 37 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-30` and `2026-12-31`,
**0.31%** of 635 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.63 | -0.93 to -0.32 | 0.249 | 109 | yes |
| **all** | request weighted | -0.22 | -0.60 to +0.15 | 0.014 | 483 | no |
| **conversational** | request weighted | -0.13 | -0.42 to +0.17 | 0.006 | 305 | no |
| **extractive** | request weighted | -0.41 | -0.75 to -0.08 | 0.237 | 25 | yes |
| **output_heavy** | request weighted | -0.18 | -0.59 to +0.24 | 0.025 | 44 | no |
| **agentic** | unweighted | -0.30 | -0.61 to +0.02 | 0.030 | 109 | no |
| **all** | unweighted | -0.52 | -0.73 to -0.31 | 0.046 | 483 | yes |
| **conversational** | unweighted | -0.66 | -0.87 to -0.45 | 0.105 | 305 | yes |
| **extractive** | unweighted | -0.58 | -1.42 to +0.27 | 0.055 | 25 | no |
| **output_heavy** | unweighted | +0.54 | -0.72 to +1.79 | 0.031 | 44 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.30, interval
-0.61 to +0.02, straddling zero). Weighting by requests, the
elasticity is **-0.63** (-0.93 to -0.32) and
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
| ≥2 days silent | 62 | 437 | 95.4% | 90.5% |
| ≥3 days silent | 58 | 441 | 95.4% | 92.3% |
| ≥7 days silent | 53 | 446 | 95.7% | 93.6% |
| ≥14 days silent | 39 | 460 | 96.8% | 95.5% |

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
