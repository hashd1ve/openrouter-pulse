# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-15` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 811 model-variants, 1010.21 T
tokens and 48.06 B requests over the trailing 30 days.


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
| **agentic** | 111 | 818.86 T | 81.1% | 61.0 | 47,541 | large contexts, terse output, very large interactions |
| **conversational** | 308 | 165.25 T | 16.4% | 9.8 | 3,991 | moderate context per output token, human-sized interactions |
| **extractive** | 44 | 18.27 T | 1.8% | 47.6 | 5,260 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 198 | 7.53 T | 0.7% | — | 31 | insufficient data to classify |
| **output_heavy** | 150 | 301.59 B | 0.0% | 0.3 | 3,647 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **81.1% of all tokens**
while being 111 of 811 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
16.4%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,079.3 | 11,123 | 27.83 B | extractive |
| `upstage/solar-decide-20260928` | 1,555.5 | 4,161 | 5.49 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,172.4 | 4,581 | 138.03 B | extractive |
| `baseten/elephant-1-20261021` | 996.7 | 1,988 | 34.36 B | extractive |
| `scaledown/toolcall-20261201` | 647.8 | 112,850 | 1.01 T | agentic |
| `baseten/joey-1-20261029` | 583.3 | 914 | 18.23 B | extractive |
| `baseten/mammoth-1-20261021` | 545.5 | 1,691 | 28.20 B | extractive |
| `baseten/bison-1-20261120` | 507.3 | 1,398 | 20.03 B | extractive |
| `microsoft/microsoft-decision-1.1-20261117` | 399.9 | 1,120 | 161.85 B | extractive |
| `baseten/groundhog-1-20261120` | 395.3 | 1,165 | 6.29 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,079.3 tokens of context per token written, but its interactions
average only 11,123 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 647.8 tokens of context per token
written, in interactions averaging 112,850 tokens, which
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
median of **0.89** with a p25–p75 range of 0.68–1.10.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 19 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.43×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `google/gemini-3.6-flash-20260721` | 5.63× | 1.33 B | 147 | conversational |
| `z-ai/glm-5.3-flash-20260826` | 3.27× | 65.37 B | 111 | conversational |
| `nvidia/nemotron-3-super-120b-a12b-20230311` | 3.20× | 54.91 B | 279 | conversational |
| `google/gemini-3.5-flash-lite-20260721` | 2.85× | 19.38 B | 147 | conversational |
| `qwen/qwen-2.5-72b-instruct` | 2.73× | 10.72 B | 817 | conversational |
| `mistralai/voxtral-small-24b-2507` | 2.30× | 563.17 M | 411 | conversational |
| `google/gemma-3-27b-it` | 2.15× | 80.15 B | 643 | conversational |
| `openai/gpt-audio-mini` | 2.03× | 2.17 B | 330 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `rekaai/reka-edge-2603` | 0.06× | 856.56 M | 270 | extractive |
| `inclusionai/ling-3.1-flash-20261002` | 0.06× | 300.02 B | 74 | conversational |
| `scaledown/extract-20260928` | 0.10× | 22.57 B | 63 | conversational |
| `reflection/beam-1.0-501b-a23b-20261016` | 0.13× | 296.82 B | 60 | agentic |
| `google/gemini-3-flash-preview-20251217` | 0.16× | 1.44 B | 363 | conversational |
| `anthropic/claude-opus-5.5-20260921` | 0.17× | 37.41 B | 84 | conversational |
| `stepfun/step-5-20261130` | 0.18× | 183.37 B | 15 | agentic |
| `thinkingmachines/inkling-small-20260730` | 0.21× | 23.12 B | 138 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$522.1 M per month** across
494 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.6% | 47.1% | 6.19x |
| `google` | 4.6% | 16.9% | 3.69x |
| `openai` | 7.7% | 16.8% | 2.18x |
| `deepseek` | 45.3% | 4.6% | 0.10x |
| `moonshotai` | 2.8% | 2.5% | 0.91x |
| `z-ai` | 8.0% | 2.4% | 0.30x |
| `nvidia` | 3.5% | 1.4% | 0.41x |
| `tencent` | 7.2% | 1.4% | 0.19x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,222**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **53.6%** of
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
**6.01%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.57% |
| **extractive** | 1.75% |
| **conversational** | 1.47% |
| **output_heavy** | 1.12% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,215 endpoints serving multi-provider models,
**868 are dominated** (71.4%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 50 tok/s | Relace | 48 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 29 tok/s | Relace | 42 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 29 tok/s | Relace | 42 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 34 tok/s | Relace | 40 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 34 tok/s | Relace | 40 |
| `z-ai/glm-5.3-flash-20260826` | Near AI | $0.50 | 30 tok/s | Relace | 36 |
| `~z-ai/glm-flash-latest` | Near AI | $0.50 | 30 tok/s | Relace | 36 |
| `z-ai/glm-5.3-flash-20260826` | Baidu | $0.50 | 35 tok/s | Relace | 35 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-13` and `2026-12-15`,
**2.30%** of 610 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.60 | -0.93 to -0.26 | 0.214 | 104 | yes |
| **all** | request weighted | -0.26 | -0.59 to +0.07 | 0.018 | 475 | no |
| **conversational** | request weighted | -0.25 | -0.55 to +0.04 | 0.024 | 282 | no |
| **extractive** | request weighted | +0.09 | -0.45 to +0.63 | 0.004 | 25 | no |
| **output_heavy** | request weighted | -0.34 | -0.67 to -0.00 | 0.134 | 64 | yes |
| **agentic** | unweighted | -0.36 | -0.71 to -0.01 | 0.040 | 104 | yes |
| **all** | unweighted | -0.48 | -0.69 to -0.26 | 0.037 | 475 | yes |
| **conversational** | unweighted | -0.60 | -0.81 to -0.38 | 0.083 | 282 | yes |
| **extractive** | unweighted | -0.61 | -1.62 to +0.40 | 0.076 | 25 | no |
| **output_heavy** | unweighted | -0.08 | -0.82 to +0.66 | 0.001 | 64 | no |

**Agentic traffic, both ways.** Counting models equally, the elasticity is
-0.36 (-0.71 to -0.01); weighting by requests it is
**-0.60** (-0.93 to -0.26). The reversal this section
looks for, models indifferent to price while their volume is not, needs the first
interval to straddle zero and the second to clear it. In this capture
both clear zero.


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
| ≥2 days silent | 78 | 417 | 92.3% | 86.5% |
| ≥3 days silent | 75 | 420 | 92.3% | 87.9% |
| ≥7 days silent | 66 | 429 | 93.1% | 88.6% |
| ≥14 days silent | 40 | 455 | 95.2% | 92.1% |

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
