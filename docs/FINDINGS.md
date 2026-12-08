# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-08` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 806 model-variants, 936.21 T
tokens and 45.92 B requests over the trailing 30 days.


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
| **agentic** | 103 | 762.07 T | 81.4% | 60.7 | 48,057 | large contexts, terse output, very large interactions |
| **conversational** | 324 | 149.98 T | 16.0% | 9.8 | 4,265 | moderate context per output token, human-sized interactions |
| **extractive** | 45 | 17.26 T | 1.8% | 55.4 | 4,968 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 205 | 6.61 T | 0.7% | — | 33 | insufficient data to classify |
| **output_heavy** | 129 | 272.71 B | 0.0% | 0.3 | 4,356 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **81.4% of all tokens**
while being 103 of 806 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
16.0%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,049.5 | 10,765 | 27.96 B | extractive |
| `upstage/solar-decide-flash-20261008` | 1,625.4 | 3,608 | 3.71 B | extractive |
| `upstage/solar-decide-20260928` | 1,600.0 | 3,920 | 5.56 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,064.8 | 4,493 | 153.65 B | extractive |
| `scaledown/toolcall-20261201` | 666.7 | 109,406 | 495.59 B | agentic |
| `baseten/elephant-1-20261021` | 587.6 | 955 | 29.71 B | extractive |
| `baseten/joey-1-20261029` | 533.5 | 656 | 25.92 B | extractive |
| `baseten/mammoth-1-20261021` | 492.3 | 1,157 | 29.99 B | extractive |
| `togethercomputer/tev1-4b-experimental-20260923` | 476.6 | 2,102 | 2.34 B | extractive |
| `baseten/bison-1-20261120` | 475.4 | 1,387 | 13.70 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,049.5 tokens of context per token written, but its interactions
average only 10,765 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 666.7 tokens of context per token
written, in interactions averaging 109,406 tokens, which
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
median of **0.95** with a p25–p75 range of 0.72–1.21.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 17 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.43×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `google/gemini-3.5-flash-lite-20260721` | 8.96× | 5.13 B | 140 | conversational |
| `anthropic/claude-4.5-sonnet-20250929` | 8.21× | 346.99 B | 435 | conversational |
| `z-ai/glm-4.7-flash-20260119` | 6.37× | 37.11 B | 323 | conversational |
| `google/gemini-3.6-flash-20260721` | 5.66× | 859.80 M | 140 | conversational |
| `anthropic/claude-4.7-opus-20260416` | 4.82× | 89.06 B | 236 | conversational |
| `z-ai/glm-4.5-air` | 3.80× | 12.86 B | 501 | conversational |
| `google/gemini-4-hydrogen-20261112` | 3.54× | 2.01 T | 26 | conversational |
| `z-ai/glm-5.3-flash-20260826` | 2.15× | 52.63 B | 104 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `bytedance-seed/seed-1.6-flash-20250625` | 0.00× | 1.50 B | 350 | conversational |
| `ricursiveai/ripple-65b-preview-20261104` | 0.01× | 30.36 B | 34 | conversational |
| `google/gemini-3-flash-preview-20251217` | 0.02× | 949.60 M | 356 | conversational |
| `rekaai/reka-edge-2603` | 0.06× | 988.68 M | 263 | extractive |
| `anthropic/claude-opus-5.5-20260921` | 0.10× | 38.97 B | 77 | conversational |
| `tencent/hy4-preview-20260827` | 0.12× | 412.81 B | 102 | agentic |
| `scaledown/extract-20260928` | 0.12× | 22.98 B | 56 | conversational |
| `particle-ai/particle-1-20261027` | 0.16× | 2.06 T | 41 | agentic |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$456.6 M per month** across
497 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.4% | 47.4% | 6.38x |
| `openai` | 8.2% | 18.1% | 2.21x |
| `google` | 4.5% | 17.2% | 3.80x |
| `deepseek` | 46.1% | 3.5% | 0.08x |
| `tencent` | 7.1% | 2.2% | 0.31x |
| `moonshotai` | 2.6% | 1.9% | 0.73x |
| `z-ai` | 8.3% | 1.6% | 0.19x |
| `nvidia` | 3.9% | 1.5% | 0.39x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,487**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **55.9%** of
the value against 17.2% of the tokens.

The Gini coefficient across models is **0.935** by tokens
and **0.940** by value. Both are extreme; a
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
**5.99%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.54% |
| **extractive** | 1.81% |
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

Of 1,244 endpoints serving multi-provider models,
**877 are dominated** (70.5%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 43 tok/s | Sail Research | 46 |
| `~deepseek/deepseek-flash-latest` | Near AI | $1.20 | 43 tok/s | Sail Research | 46 |
| `~deepseek/deepseek-flash-latest` | Google | $1.20 | 88 tok/s | DeepInfra | 35 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 95 tok/s | DeepInfra | 34 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 33 tok/s | Relace | 33 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 34 tok/s | Relace | 33 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 39 tok/s | Relace | 31 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 40 tok/s | Relace | 31 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-06` and `2026-12-08`,
**2.87%** of 593 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.65 | -1.06 to -0.25 | 0.373 | 94 | yes |
| **all** | request weighted | -0.54 | -1.04 to -0.04 | 0.096 | 475 | yes |
| **conversational** | request weighted | -0.25 | -0.53 to +0.03 | 0.024 | 301 | no |
| **extractive** | request weighted | +0.13 | -0.50 to +0.76 | 0.009 | 26 | no |
| **output_heavy** | request weighted | -0.24 | -0.53 to +0.05 | 0.075 | 54 | no |
| **agentic** | unweighted | -0.24 | -0.59 to +0.12 | 0.020 | 94 | no |
| **all** | unweighted | -0.46 | -0.69 to -0.23 | 0.035 | 475 | yes |
| **conversational** | unweighted | -0.57 | -0.80 to -0.34 | 0.065 | 301 | yes |
| **extractive** | unweighted | -0.16 | -1.19 to +0.87 | 0.005 | 26 | no |
| **output_heavy** | unweighted | -0.52 | -1.20 to +0.15 | 0.050 | 54 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.24, interval
-0.59 to +0.12, straddling zero). Weighting by requests, the
elasticity is **-0.65** (-1.06 to -0.25) and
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
| ≥2 days silent | 77 | 427 | 91.5% | 86.5% |
| ≥3 days silent | 76 | 428 | 91.5% | 86.5% |
| ≥7 days silent | 57 | 447 | 92.4% | 87.9% |
| ≥14 days silent | 34 | 470 | 95.4% | 91.8% |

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
